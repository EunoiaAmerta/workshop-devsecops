# BAB V: POSTGRESQL, PGADMIN, VOLUME, BACKUP, DAN RESTORE

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Anugrah Tri Putra (NRP. 3124600013)
**Program Studi:** D4 Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 5.1 Tujuan dan Lingkungan Kerja

Praktikum Bab 5 menguji persistensi data pada stack database: PostgreSQL sebagai database, pgAdmin sebagai antarmuka administratif, named volume untuk data, serta perbandingan tiga cara penyimpanan kredensial — berkas `.env`, Docker Secrets, dan HashiCorp Vault. Bagian akhir praktikum membuktikan bahwa backup hanya bermakna jika proses restore benar-benar diuji, dan bahwa `docker compose down -v` menghapus data secara permanen.

| Komponen | Keterangan |
| --- | --- |
| Sistem operasi | Ubuntu 24.04 LTS |
| Pengguna eksekusi | `student` (non-root, grup `docker`) |
| Service | `postgres-db` (PostgreSQL 16-alpine), `pgadmin` (pgAdmin 4), `vault` |
| Volume | `bab-5_pg-data`, `bab-5_pgadmin-data` |
| Port host | `127.0.0.1:5432` (PostgreSQL), `127.0.0.1:5050` (pgAdmin), `127.0.0.1:8200` (Vault) |
| Direktori kerja | `~/docker-lab/bab-5` |

---

## 5.2 Langkah Kerja dan Hasil Implementasi

### 5.2.1 Struktur Proyek dan Variabel Lingkungan

```bash
mkdir -p ~/docker-lab/bab-5/{init,secrets,backup}
cd ~/docker-lab/bab-5
cat > .env << 'EOF'
POSTGRES_DB=labdb
POSTGRES_USER=labadmin
POSTGRES_PASSWORD=labadminpass123
PGADMIN_DEFAULT_EMAIL=admin@pens.ac.id
PGADMIN_DEFAULT_PASSWORD=pgadminpass123
EOF
chmod 600 .env
```

Nilai di atas bersifat sintetis untuk laboratorium. Hak akses `600` membatasi pembacaan berkas hanya oleh pemilik.

### 5.2.2 Konfigurasi Compose dengan Tiga Metode Kredensial

```yaml
services:
  postgres-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes:
      - pg-data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    ports:
      - "127.0.0.1:5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 5s
      retries: 10

  pgadmin:
    image: dpage/pgadmin4:latest
    environment:
      PGADMIN_DEFAULT_EMAIL: ${PGADMIN_DEFAULT_EMAIL}
      PGADMIN_DEFAULT_PASSWORD_FILE: /run/secrets/pgadmin_password
    secrets: [pgadmin_password]
    ports:
      - "127.0.0.1:5050:80"
    volumes:
      - pgadmin-data:/var/lib/pgadmin
    depends_on:
      postgres-db:
        condition: service_healthy

  vault:
    image: hashicorp/vault:1.15.2
    environment:
      VAULT_DEV_ROOT_TOKEN_ID: "vault_root_token_123"
    ports:
      - "127.0.0.1:8200:8200"
    cap_add: [IPC_LOCK]

secrets:
  db_password:
    file: ./secrets/db_password.txt
  pgadmin_password:
    file: ./secrets/pgadmin_password.txt

volumes:
  pg-data:
  pgadmin-data:
```

### 5.2.3 Menjalankan Stack dan Memeriksa Status

```bash
docker compose up -d
docker compose ps
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

<img src="../assets/bab-05/bab-05-ss-docker-compose-ps.png" alt="docker compose ps stack Bab 5" width="800">

*Gambar 5.1 Status service stack Bab 5 setelah startup.*

<img src="../assets/bab-05/bab-05-ss-docker-ps.png" alt="docker ps dengan mapping port loopback" width="800">

*Gambar 5.2 Pemetaan port yang seluruhnya dibatasi ke loopback host.*

### 5.2.4 Verifikasi pgAdmin dan Query Data

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:5050/
docker compose exec -T postgres-db psql -U labadmin -d labdb -c '\dt'
```

pgAdmin merespons dengan redirect `302` ke halaman login, menandakan antarmuka web berjalan. Query `\dt` membuktikan koneksi database dan pembacaan skema berhasil.

<img src="../assets/bab-05/bab-05-ss-curl-pgadmin-302.png" alt="Verifikasi HTTP pgAdmin" width="800">

*Gambar 5.3 Verifikasi respons HTTP pgAdmin.*

<img src="../assets/bab-05/bab-05-ss-psql-query.png" alt="Query psql pada database" width="800">

*Gambar 5.4 Query `psql` sebagai bukti database menerima koneksi dan menyimpan tabel.*

### 5.2.5 Bukti Data pada Antarmuka pgAdmin

<img src="../assets/bab-05/bab-05-ss-pgadmin-query.png" alt="Query melalui pgAdmin" width="800">

*Gambar 5.5 Hasil query melalui pgAdmin 4 pada database laboratorium.*

### 5.2.6 Uji Backup dan Restore

```bash
docker compose exec -T postgres-db pg_dump -U labadmin -d labdb -Fc > backup/labdb.dump
docker compose exec -T postgres-db psql -U labadmin -d postgres -c 'CREATE DATABASE labdb_restore;'
docker compose exec -T postgres-db pg_restore -U labadmin -d labdb_restore < backup/labdb.dump
docker compose exec -T postgres-db psql -U labadmin -d labdb_restore -c 'SELECT count(*) FROM information_schema.tables;'
```

Restore diuji ke database terpisah, bukan ke database asal, sehingga kerusakan akibat kesalahan prosedur tidak menghapus sumber data.

### 5.2.7 Perbandingan Tiga Metode Penyimpanan Kredensial

**Metode 1 — `.env` (plaintext).**

<img src="../assets/bab-05/bab-05-ss-secret-env-plain.png" alt="Kredensial .env terbaca plaintext" width="800">

*Gambar 5.6 Kredensial pada `.env` terbaca plaintext melalui inspeksi container.*

**Metode 2 — Docker Secrets (berkas di tmpfs).**

<img src="../assets/bab-05/bab-05-ss-secrets-file.png" alt="Docker Secrets hanya menampilkan path" width="800">

*Gambar 5.7 Docker Secrets: `docker inspect` hanya menampilkan path berkas, bukan nilainya.*

**Metode 3 — HashiCorp Vault.**

<img src="../assets/bab-05/bab-05-ss-vault-noenv.png" alt="Vault menyimpan kredensial di luar container" width="800">

*Gambar 5.8 Kredensial diambil dari Vault; tidak ada nilai rahasia pada environment container.*

| Parameter | Metode 1: `.env` | Metode 2: Docker Secrets | Metode 3: HashiCorp Vault |
| --- | --- | --- | --- |
| Lokasi penyimpanan | Plaintext di disk server | Berkas terisolasi pada mount tmpfs | Penyimpanan terenkripsi |
| Akses metadata (`inspect`) | Terekspos plaintext | Aman (hanya path berkas) | Sangat aman (hanya token/endpoint) |
| Audit logging | Tidak ada | Terbatas pada log OS/Docker | Lengkap (who, when, what) |
| Rotasi otomatis | Manual | Perlu restart container | Otomatis dan dinamis |
| Kompleksitas setup | Sangat mudah | Mudah (bawaan Docker) | Sedang–tinggi |

---

## 5.3 Analisis Masalah, Risiko, dan Rekomendasi

### 5.3.1 Masalah: pgAdmin CrashLoopBackOff

**Gejala.** Container `bab-5-pgadmin-1` terus berstatus `Restarting (1)` dan tidak pernah mencapai state stabil.

**Diagnosis.**

1. `docker compose ps` menunjukkan status `Restarting`, bukan `Up`.
2. `docker compose logs pgadmin --tail 100` menampilkan pesan validasi email: `'admin@example.local' does not appear to be a valid email address`, dengan keterangan bahwa domain setelah tanda `@` merupakan nama khusus/tercadang yang tidak sah untuk email.
3. Penyebabnya bukan masalah jaringan atau volume, melainkan validasi internal pgAdmin 4 terhadap `PGADMIN_DEFAULT_EMAIL`.

**Solusi.** Nilai `PGADMIN_DEFAULT_EMAIL` pada `.env` diubah menjadi domain valid (`admin@pens.ac.id`), lalu container dibuat ulang dengan `docker compose up -d --force-recreate pgadmin`. Container berhasil mencapai state stabil.

**Pelajaran.** Kegagalan restart berulang tidak selalu berarti masalah infrastruktur; langkah pertama tetap membaca log container, karena entrypoint sering menolak konfigurasi yang tidak lolos validasi aplikasi.

### 5.3.2 Risiko Keamanan dan Operasional

**Keamanan.**

- Kredensial pada variabel lingkungan masih dapat terbaca melalui `docker inspect` dan `docker compose config`; `.env` hanya melindungi berkas di disk, bukan runtime.
- Vault dijalankan pada mode dev dengan `VAULT_DEV_ROOT_TOKEN_ID` hardcoded dan tanpa TLS (`http://127.0.0.1:8200`). Mode ini menyimpan data di memori tanpa enkripsi yang layak dan tidak boleh dipakai di luar laboratorium.

**Operasional.**

- Healthcheck yang membaca berkas rahasia bergantung pada kesiapan mount Docker Secrets; bila mount gagal, healthcheck ikut gagal dan `depends_on: service_healthy` menahan service lain.
- pgAdmin dan Vault dipublikasikan ke loopback sehingga akses dari luar host memerlukan tunnel SSH — aman, tetapi menambah langkah operasional.

### 5.3.3 Rekomendasi Production-Like

1. **Vault mode production:** aktifkan TLS, auto-unseal, AppRole/Role-based policy, dan batasi token root; jangan gunakan `VAULT_DEV_ROOT_TOKEN_ID`.
2. **Dynamic secrets:** gunakan database secrets engine Vault agar kredensial bersifat *short-lived* dan otomatis dirotasi, alih-alih berkas statis.
3. **Native orchestrator secrets:** pada Swarm/Kubernetes gunakan secrets bawaan yang terenkripsi saat disimpan (etcd/raft).
4. **Jaringan:** jangan mempublikasikan port 5432 ke host bila tidak diperlukan; biarkan komunikasi berjalan pada network internal, dan pasang reverse proxy ber-TLS untuk pgAdmin.
5. **Backup teruji:** jadwalkan `pg_dump`, simpan hasil di luar host, dan uji restore secara berkala — backup yang belum pernah direstore belum terbukti.

---

## 5.4 Evaluasi dan Latihan Mandiri

**1. Mengapa init script tidak dijalankan ulang saat volume lama masih ada?**

Skrip pada `/docker-entrypoint-initdb.d` hanya dieksekusi oleh entrypoint image PostgreSQL ketika direktori data (`/var/lib/postgresql/data`) masih kosong. Jika volume lama masih terpasang dan sudah berisi cluster PostgreSQL, entrypoint menganggap inisialisasi selesai dan melewati seluruh berkas `.sql`/`.sh`. Untuk menjalankan ulang inisialisasi, volume harus dihapus (`docker compose down -v`) atau skrip dijalankan manual.

**2. Apa risiko menaruh password database pada `docker-compose.yml`?**

- **Kebocoran melalui version control:** nilai ikut tersimpan pada riwayat Git dan sulit dihapus sepenuhnya.
- **Inspeksi runtime:** terbaca plaintext melalui `docker inspect` maupun `docker compose config`.
- **Kebocoran sistem:** variabel lingkungan dapat terbaca dari `/proc/<pid>/environ` atau tercatat pada log.

**3. Bagaimana cara membuktikan backup dapat dipulihkan?**

1. Siapkan database atau container PostgreSQL terisolasi sebagai target.
2. Jalankan proses restore (`psql -f backup.sql` atau `pg_restore -d targetdb backup.dump`).
3. Verifikasi integritas: jumlah baris, struktur skema, indeks, dan relasi antar tabel.
4. Pastikan proses selesai tanpa error fatal, dan catat waktu pemulihan sebagai bagian dari RTO.

**4. Apa bedanya logical backup `pg_dump` dan backup filesystem volume mentah?**

- **Logical (`pg_dump`):** berisi instruksi SQL atau arsip kustom; independen terhadap arsitektur CPU dan versi minor PostgreSQL; mendukung pemulihan per objek; ukuran lebih kecil tetapi restore lebih lambat karena harus mengeksekusi ulang SQL.
- **Physical/raw volume:** salinan langsung direktori data; terikat pada versi PostgreSQL dan arsitektur yang sama; harus dilakukan saat database berhenti atau dengan WAL agar konsisten; ukuran lebih besar tetapi recovery jauh lebih cepat.

**5. Apa dampak `docker compose down -v` terhadap database?**

Opsi `-v` menghapus named volume yang dideklarasikan pada Compose — dalam praktikum ini `bab-5_pg-data` dan `bab-5_pgadmin-data`. Seluruh data transaksi, tabel, serta konfigurasi PostgreSQL dan pgAdmin hilang permanen. Perintah ini hanya aman digunakan pada lingkungan laboratorium yang memang ingin direset, dan tidak boleh dijalankan pada lingkungan dengan data yang belum dibackup.

---

## 5.5 Kesimpulan

Praktikum Bab 5 membuktikan tiga hal. Pertama, persistensi bergantung pada named volume, dan `down -v` menghapusnya secara permanen. Kedua, kredensial memiliki spektrum keamanan yang jelas: `.env` mudah tetapi terekspos, Docker Secrets menutup kebocoran metadata, dan Vault menyediakan audit serta rotasi dengan biaya kompleksitas. Ketiga, kegagalan pgAdmin berupa crash loop diselesaikan dengan membaca log dan memperbaiki nilai yang ditolak validasi aplikasi — bukan dengan menambah resource. Backup juga terbukti hanya sah apabila proses restore berhasil diverifikasi.

---

## 5.6 Referensi

1. Ferry Astika Saputra, "Bab 5 — PostgreSQL, pgAdmin, Volume, Backup, dan Restore," repository DevSecOps PENS.
2. PostgreSQL Documentation, *Backup and Restore*.
3. HashiCorp Vault Documentation, *Database Secrets Engine*.
4. Docker Documentation, *Manage sensitive data with Docker secrets*.
