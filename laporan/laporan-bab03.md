# BAB III: DOCKER NETWORK, VOLUME, BIND MOUNT, TMPFS, DAN COMPOSE

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Anugrah Tri Putra (NRP. 3124600013)
**Program Studi:** D4 Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 3.1 Tujuan dan Lingkungan Kerja

Praktikum Bab 3 menyusun aplikasi multi-container dengan Docker Compose: satu service web Nginx yang melayani berkas statis dan satu service aplikasi yang bergantung pada database. Fokus praktikum bukan hanya "stack berjalan", tetapi pemahaman perbedaan network bawaan dan user-defined bridge, perilaku bind mount versus named volume versus tmpfs, serta cara Compose mengurutkan startup melalui `depends_on` dan `healthcheck`.

| Komponen | Keterangan |
| --- | --- |
| Sistem operasi | Ubuntu 24.04 LTS |
| Pengguna eksekusi | `student` (non-root, grup `docker`) |
| Docker Engine | terpasang pada host laboratorium |
| Docker Compose | plugin tersedia |
| Direktori kerja | `~/docker-lab/bab-3` |
| Service | `web` (Nginx), `app` (backend), `db` (PostgreSQL) |
| Port host | `127.0.0.1:8080` |

---

## 3.2 Langkah Kerja dan Hasil Implementasi

### 3.2.1 Struktur Proyek

Direktori dipisahkan menurut peran: `html/` untuk konten yang di-bind mount ke Nginx, `nginx/` untuk konfigurasi server, dan `compose.yaml` sebagai deklarasi topologi.

```bash
mkdir -p ~/docker-lab/bab-3/{html,nginx,app}
cd ~/docker-lab/bab-3
```

### 3.2.2 Definisi Compose

Compose mendeklarasikan tiga service dalam satu user-defined network. Bind mount `./html` dipakai agar perubahan berkas statis langsung terlihat tanpa rebuild, sementara data PostgreSQL disimpan pada named volume supaya bertahan setelah container dihapus.

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks: [bab3-net]

  app:
    build: ./app
    environment:
      DB_HOST: db
      DB_PASS: ${DB_PASS}
    networks: [bab3-net]
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASS}
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks: [bab3-net]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5

volumes:
  pg-data:

networks:
  bab3-net:
    driver: bridge
```

### 3.2.3 Menjalankan Stack dan Memeriksa Status

```bash
docker compose up -d
docker compose ps
```

Ketiga service berjalan; `db` dilaporkan `healthy` sebelum `app` dijalankan, sehingga aplikasi tidak gagal karena database belum siap menerima koneksi.

<img src="../assets/bab-03/bab-03-ss-docker-compose-ps.png" alt="docker compose ps stack Bab 3" width="800">

*Gambar 3.1 Status service stack Bab 3 setelah `docker compose up -d`.*

### 3.2.4 Verifikasi Layanan Web

```bash
curl -i http://127.0.0.1:8080/
```

Nginx merespons `200 OK` dan mengembalikan `index.html` dari direktori `html/` yang di-bind mount.

<img src="../assets/bab-03/bab-03-ss-curl-static.png" alt="Verifikasi curl layanan web" width="800">

*Gambar 3.2 Verifikasi respons HTTP dari service web.*

### 3.2.5 Pemeriksaan Isolasi Jaringan dan Volume

```bash
docker network inspect bab-3_bab3-net --format '{{json .Containers}}'
docker volume ls | grep pg-data
docker exec -it bab-3-db-1 psql -U postgres -c '\l'
```

Hasil inspeksi menunjukkan hanya container stack Bab 3 yang terhubung ke `bab3-net`, dan named volume `pg-data` terpasang pada container database. Container lain di host yang sama tidak dapat menjangkau `db` melalui nama service karena berada pada network berbeda.

<img src="../assets/bab-03/bab-03-ss-network-inspect.png" alt="Inspeksi network dan volume" width="800">

*Gambar 3.3 Inspeksi anggota user-defined network dan volume persisten.*

### 3.2.6 Bukti Log Container

```bash
docker compose logs --tail 20
```

Log Nginx mencatat request yang masuk beserta kode status, sedangkan log PostgreSQL mencatat kesiapan menerima koneksi.

<img src="../assets/bab-03/bab-03-ss-container-log.png" alt="Log container stack Bab 3" width="800">

*Gambar 3.4 Cuplikan log service sebagai bukti sistem bekerja.*

---

## 3.3 Analisis Masalah, Risiko, dan Rekomendasi

### 3.3.1 Masalah: 404 pada `/static.html`

Permintaan ke `http://localhost:8080/static.html` mengembalikan `404 Not Found`.

**Diagnosis:**

1. Respons HTTP diperiksa dengan `curl -i` untuk memastikan kode status berasal dari Nginx, bukan dari aplikasi.
2. Konfigurasi `nginx.conf` diperiksa pada blok `location = /static.html`. Blok tersebut memakai `root /usr/share/nginx/html;`, sehingga Nginx memetakan URI ke berkas `/usr/share/nginx/html/static.html`.
3. Direktori `./html` pada host diperiksa dan ditemukan hanya berisi `index.html` — berkas `static.html` belum pernah dibuat.

**Solusi:** berkas `html/static.html` dibuat agar sesuai dengan rute yang dideklarasikan, lalu diuji ulang dengan `curl`. Karena volume di-bind mount, perubahan langsung terbaca tanpa restart container.

### 3.3.2 Risiko Keamanan dan Operasional

- **Ekspos port ke seluruh antarmuka host:** pemetaan `8080:80` membuka layanan ke seluruh interface jaringan host. Pembatasan ke `127.0.0.1:8080:80` membatasi akses hanya dari host.
- **Hardcoded secret:** kredensial database yang ditulis langsung pada `compose.yaml` ikut masuk ke version control dan terlihat melalui `docker inspect`.
- **Ketergantungan startup:** service `app` tanpa mekanisme retry akan gagal permanen bila `db` belum siap; `depends_on` biasa hanya menjamin container sudah *started*, bukan *ready*.

### 3.3.3 Rekomendasi Production-Like

1. **Manajemen kredensial:** pindahkan seluruh secret ke Docker Secrets atau secret manager (Vault), bukan variabel plaintext pada Compose.
2. **Pengerasan Nginx dan TLS:** tambahkan terminasi HTTPS dengan sertifikat dari CA tepercaya serta security header (`X-Frame-Options`, `Content-Security-Policy`, `Strict-Transport-Security`).
3. **Non-root dan read-only:** jalankan proses container sebagai user non-root dan set `read_only: true` pada root filesystem yang memungkinkan.
4. **Resource limit:** tetapkan `deploy.resources.limits` (CPU/memori) per service agar satu container yang bocor tidak menekan host.
5. **Backup terjadwal:** ganti ketergantungan pada volume mentah dengan `pg_dump` terjadwal yang hasilnya dikirim ke object storage terenkripsi.

---

## 3.4 Evaluasi dan Latihan Mandiri

**1. Mengapa user-defined bridge lebih baik daripada default bridge untuk aplikasi multi-container?**

- **DNS internal otomatis:** user-defined bridge menyediakan embedded DNS, sehingga container dapat saling menjangkau memakai nama service. Pada default bridge, komunikasi harus memakai IP manual atau opsi `--link` yang sudah deprecated.
- **Isolasi lebih baik:** hanya container yang tergabung pada network yang sama dapat berkomunikasi, sehingga blast radius kebocoran satu service lebih kecil.

**2. Apa risiko bind mount terhadap keamanan host?**

- **Eskalasi privilege:** container yang berjalan sebagai root dan me-mount direktori sensitif (`/`, `/etc`, `/var/run/docker.sock`) dapat mengubah berkas sistem host atau mengambil alih kendali penuh host.
- **Kerusakan data host:** kesalahan operasi tulis dari dalam container dapat menghapus atau menimpa berkas penting pada direktori yang di-mount.

**3. Apa perbedaan `docker compose down` dan `docker compose down -v`?**

- `docker compose down` menghentikan dan menghapus container serta network, tetapi **mempertahankan** named volume seperti `pg-data`.
- `docker compose down -v` juga menghapus seluruh named volume, sehingga data persisten hilang permanen.

**4. Kapan `depends_on` dengan healthcheck lebih tepat daripada `depends_on` biasa?**

- `depends_on` biasa hanya menjamin container prasyarat sudah *started*; proses di dalamnya bisa belum siap menerima koneksi (misalnya PostgreSQL masih inisialisasi).
- `depends_on` dengan `condition: service_healthy` menahan service dependen sampai healthcheck prasyarat bernilai `healthy`, sehingga aplikasi tidak gagal koneksi saat awal jalan.

**5. Bagaimana strategi backup volume untuk database produksi?**

- **Dump logis:** jalankan `pg_dump`/`mysqldump` terjadwal, simpan hasilnya di luar host.
- **Snapshot dan PITR:** aktifkan WAL dan lakukan snapshot volume penyimpanan secara berkala untuk point-in-time recovery.
- **Offsite:** salin hasil backup ke object storage terenkripsi di lokasi berbeda; jangan menaruh backup pada host yang sama dengan database.

---

## 3.5 Kesimpulan

Praktikum Bab 3 membuktikan bahwa isolasi jaringan dan persistensi data bukan efek samping otomatis dari "memakai Docker", melainkan hasil deklarasi eksplisit: network yang dipilih, volume yang dipasang, dan urutan startup yang dijamin healthcheck. Kesalahan 404 pada `/static.html` menunjukkan bahwa bind mount mempercepat iterasi tetapi juga menuntut kedisiplinan menyamakan isi direktori host dengan rute yang dikonfigurasi. Seluruh pengujian berhasil direproduksi, dan rekomendasi production-like pada subbab 3.3.3 menjadi daftar kerja untuk bab hardening berikutnya.

---

## 3.6 Referensi

1. Ferry Astika Saputra, "Bab 3 — Docker Network, Volume, Bind Mount, tmpfs, dan Compose," repository DevSecOps PENS.
2. Docker Documentation, *Networking in Compose* dan *Volumes*.
3. OWASP Docker Security Cheat Sheet.
