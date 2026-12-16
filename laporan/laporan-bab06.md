# BAB VI: CENTRALIZED LOGGING DENGAN FLUENT BIT DAN POSTGRESQL

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Anugrah Tri Putra (NRP. 3124600013)
**Program Studi:** D4 Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 6.1 Tujuan dan Konsep Praktikum

Praktikum Bab 6 membangun pipeline log terpusat: tiga container producer menulis ke stdout, Docker Engine meneruskan event melalui `fluentd` logging driver, Fluent Bit menerima pada port Forward `24224` dengan buffer filesystem, lalu menyimpannya ke PostgreSQL sebagai `JSONB`. Pengujian tidak berhenti pada "log masuk", tetapi mencakup pemeriksaan metrik ingest, query analitis, dan ketahanan pipeline saat PostgreSQL dimatikan.

Alur data:

```text
generator-auth / generator-api / generator-worker   (stdout, JSON satu baris)
        │
        ▼
Docker Engine — logging driver: fluentd (fluentd-async, tag docker.{{.Name}})
        │  127.0.0.1:24224
        ▼
Fluent Bit 4.2.8 — INPUT forward, buffer filesystem, monitoring HTTP :2020
        │
        ▼
PostgreSQL 16 — schema logs, tabel logs.fluentbit (tag, time, data JSONB)
```

<img src="../assets/bab-06/gambar-6.1-diagram-pipeline.png" alt="Diagram pipeline centralized logging" width="900">

*Gambar 6.1 Arsitektur pipeline centralized logging Bab 6.*

Ketiga "generator" bukan aplikasi produksi: masing-masing mencetak event simulasi selama 20 iterasi lalu keluar dengan status `Exited (0)`. Status tersebut adalah kondisi yang diharapkan, bukan kegagalan.

| Komponen | Versi / Keterangan |
| --- | --- |
| Sistem operasi | Ubuntu 24.04 LTS |
| PostgreSQL | `postgres:16-alpine` |
| Fluent Bit | `fluent/fluent-bit:4.2.8` |
| Generator | `alpine:3.20` (auth, api, worker) |
| Port | `127.0.0.1:24224` (Forward), `127.0.0.1:2020` (HTTP monitoring) |
| Network | `logging-net` (internal) |
| Volume | `pg-data`, `flb-storage` |
| Direktori kerja | `~/docker-lab/bab-6` |

---

## 6.2 Pelaksanaan Praktikum Berdasarkan Urutan Terminal

| Tahap / perintah | Tujuan, hasil, dan analisis |
| --- | --- |
| `mkdir -p ~/docker-lab/bab-6/{init,fluent-bit,queries,scripts}` | Membuat struktur direktori modular; prompt berpindah ke `bab-6`. |
| `nano .env.example; cp .env.example .env; chmod 600 .env` | Menyiapkan variabel konfigurasi dan membatasi izin berkas ke pemilik. |
| `nano .gitignore; nano compose.yaml` | Aturan pengabaian secret/artefak dan deklarasi lima service Compose. |
| `nano init/01-init-logging.sh` (dua kali) | Inisialisasi role ingest, schema, tabel, indeks, view, dan privilege PostgreSQL. |
| `nano fluent-bit/fluent-bit.conf` | Konfigurasi Forward input, buffer filesystem, output pgsql, output stdout, dan HTTP monitoring. |
| `curl http://127.0.0.1:2020/api/v1/health` | Gagal `Could not connect` karena collector belum berjalan — kegagalan yang diharapkan pada tahap ini. |
| `HTTP_Server On; HTTP_Port 2020` (diketik ke shell) | Menghasilkan `command not found`. Keduanya adalah *directive konfigurasi* Fluent Bit, bukan perintah Bash. |
| `docker compose logs fluent-bit` | Memeriksa log startup collector untuk memastikan konfigurasi ter-parse. |
| `nano queries/analysis.sql; nano scripts/generate-logs.sh; nano scripts/test-buffering.sh` | Menyiapkan query analitis dan dua skrip pengujian. |
| `chmod +x ...; bash -n ...; docker compose config --quiet` | Memberi izin eksekusi, memvalidasi sintaks Bash tanpa side effect, dan memvalidasi Compose. |
| `docker compose run --rm --no-deps fluent-bit --dry-run --config=...` | Validasi konfigurasi terisolasi; output `configuration test is successful`. |
| `./scripts/generate-logs.sh; sleep 25; docker compose ps --all` | PostgreSQL `healthy`, Fluent Bit `Up`, tiga generator `Exited (0)` setelah 20 event masing-masing. |
| `curl -fsS .../api/v1/health; .../metrics` | Health endpoint merespons versi 4.2.8; `forward.0 records=60`, `pgsql.0 proc_records=60`, error/retry/drop `0`. |
| `source .env; docker compose exec -T postgres-db psql ... < queries/analysis.sql` | Total 60 record, tiga tag masing-masing 20, preview JSON dan filter ERROR tampil. |
| `psql --command "TABLE logs.recent_logs;"` | View menampilkan 60 row lengkap: tag, nama container, source, dan cuplikan log. |
| `./scripts/test-buffering.sh` | Sebelum 60, sesudah pemulihan PostgreSQL 120 — `PASS`, kenaikan 60 event. |

---

## 6.3 Penjelasan Berkas yang Dibuat

### 6.3.1 `.env.example` dan `.env`

Template variabel untuk database dan akun ingest Fluent Bit. Compose membaca `.env` untuk interpolasi `${POSTGRES_DB}` dan `${FLUENTBIT_DB_USER}`.

```bash
POSTGRES_DB=labdb
POSTGRES_USER=labadmin
POSTGRES_PASSWORD=labadminpass123
FLUENTBIT_DB_USER=fluentbit_user
FLUENTBIT_DB_PASSWORD=fluentbitpass123
```

`chmod 600` membatasi akses ke pemilik; `.gitignore` mencegah berkas ikut ter-commit. Tanpa `.env`, interpolasi Compose gagal dan service tidak memperoleh kredensial.

### 6.3.2 `.gitignore`

```text
.env
*.log
reports/
```

Mengabaikan berkas kredensial lokal, artefak log, dan direktori laporan. Catatan penting: `.gitignore` tidak menghapus data yang sudah pernah ter-commit — bila secret terlanjur masuk riwayat Git, secret harus dirotasi.

### 6.3.3 `compose.yaml` — lima service

```yaml
services:
  postgres-db:
    image: postgres:16-alpine
    volumes:
      - pg-data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    networks: [logging-net]

  fluent-bit:
    image: fluent/fluent-bit:4.2.8
    volumes:
      - ./fluent-bit:/fluent-bit/etc:ro
      - flb-storage:/var/log/flb-storage
    ports:
      - "127.0.0.1:24224:24224"
      - "127.0.0.1:2020:2020"
    networks: [logging-net]

  generator-auth:
    image: alpine:3.20
    command: ["/bin/sh","-c","i=1; while [ $i -le 20 ]; do echo '{\"service\":\"auth\",\"event\":\"login_test\",\"severity\":\"INFO\",\"i\":'$i'}'; i=$((i+1)); sleep 1; done"]
    logging:
      driver: fluentd
      options:
        fluentd-address: "127.0.0.1:24224"
        fluentd-async: "true"
        tag: "docker.{{.Name}}"
    depends_on: [fluent-bit]

  generator-api:
    image: alpine:3.20
    # event latency_test, 20 iterasi
  generator-worker:
    image: alpine:3.20
    # event retry_test, severity ERROR, 20 iterasi

volumes:
  pg-data:
  flb-storage:

networks:
  logging-net:
    driver: bridge
```

`fluentd-async: "true"` mencegah kegagalan koneksi awal menggagalkan startup producer, tetapi bukan jaminan bahwa seluruh log tersimpan — event tetap dapat hilang bila buffer penuh atau collector gagal. Tag menyertakan `{{.Name}}` sehingga tiga sumber dapat dipisahkan dengan `GROUP BY tag`.

### 6.3.4 `init/01-init-logging.sh`

Dieksekusi oleh image PostgreSQL saat volume data pertama kali diinisialisasi. `set -Eeuo pipefail` menghentikan skrip pada error, variabel kosong, atau kegagalan pipeline.

```sql
CREATE SCHEMA IF NOT EXISTS logs;

CREATE TABLE IF NOT EXISTS logs.fluentbit (
  tag  TEXT NOT NULL,
  time TIMESTAMP WITHOUT TIME ZONE NOT NULL,
  data JSONB NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_fluentbit_time
  ON logs.fluentbit (time DESC);
```

Kolom `tag` menandai producer, `time` waktu event, dan `data` payload JSON lengkap. Indeks `time` mempercepat pencarian temporal, indeks `tag` mempercepat filter sumber, dan indeks GIN pada `data` mendukung pencarian JSONB. View `logs.recent_logs` meringkas `time`, `tag`, nama container, `source`, dan 200 karakter awal isi log. Skrip inisialisasi **tidak** dijalankan ulang saat container restart dengan volume lama.

### 6.3.5 `fluent-bit/fluent-bit.conf`

```ini
[SERVICE]
    Flush        1
    storage.path /var/log/flb-storage
    HTTP_Server  On
    HTTP_Port    2020

[INPUT]
    Name         forward
    Port         24224
    storage.type filesystem

[OUTPUT]
    Name  pgsql
    Match *
    Host  postgres-db
    Table fluentbit

[OUTPUT]
    Name  stdout
    Match *
```

`storage.total_limit_size` membatasi backlog agar buffer tidak tumbuh tanpa batas. `HTTP_Server On` dan `HTTP_Port 2020` wajib berada **di dalam berkas konfigurasi**, bukan diketik ke terminal.

### 6.3.6 `queries/analysis.sql`

Lima kelompok pemeriksaan: jumlah dan rentang waktu, jumlah per tag, metadata container/source, filter `severity: ERROR`, dan agregasi per menit.

```sql
SELECT tag, count(*) AS total
FROM logs.fluentbit
GROUP BY tag
ORDER BY total DESC, tag;

SELECT time, tag, data ->> 'log' AS log_message
FROM logs.fluentbit
WHERE data ->> 'log' ILIKE '%"severity":"ERROR"%'
ORDER BY time DESC;
```

Hasil nyata: setiap tag berjumlah 20; `worker` memiliki 20 baris `ERROR` karena generator-worker memang mensimulasikan `retry_test` — error yang sengaja dicetak, bukan bukti pipeline gagal.

### 6.3.7 `scripts/generate-logs.sh` dan `scripts/test-buffering.sh`

`generate-logs.sh` memeriksa keberadaan `.env`, menyalakan `postgres-db` dan `fluent-bit`, menunggu `/api/v1/health` responsif, lalu membuat ulang tiga generator agar pengujian dapat diulang.

`test-buffering.sh` menyimpan baseline jumlah row, menghentikan PostgreSQL, menjalankan generator saat database tidak tersedia, menyalakan kembali PostgreSQL, lalu membandingkan jumlah row.

```bash
before=$(count_rows)
docker compose stop postgres-db
docker compose up -d --force-recreate generator-auth generator-api generator-worker
sleep 25
docker compose start postgres-db
# tunggu pg_isready, lalu hitung ulang row
```

Kenaikan 60 → 120 membuktikan data tertahan di buffer collector dan berhasil dikirim setelah database pulih. Ini **bukan** bukti jaminan exactly-once pada segala bentuk outage.

---

## 6.4 Mengapa Setiap Perintah Dijalankan

| Perintah / perilaku | Kegunaan dan interpretasi |
| --- | --- |
| `nano <berkas>` | Membuat/mengedit konfigurasi; membuka editor tidak menjalankan service. |
| `chmod +x init/*.sh scripts/*.sh` | Menambahkan izin eksekusi pada skrip Bash. |
| `bash -n <script>.sh` | Validasi sintaks tanpa side effect (tidak menghentikan database). |
| `docker compose config --quiet` | Memvalidasi struktur dan interpolasi Compose; diam berarti berhasil. |
| `docker compose run --rm --no-deps fluent-bit --dry-run ...` | Uji parsing konfigurasi Fluent Bit tanpa mengaktifkan dependency lain. |
| `docker compose ps --all` | Melihat service termasuk generator yang sudah `Exited (0)`. |
| `curl -fsS .../api/v1/health` | Memeriksa ketersediaan endpoint monitoring. |
| `curl .../api/v1/metrics` | Membaca jumlah record input, output, retry, error, drop. |
| `set -a; source .env; set +a` | Memuat variabel `.env` ke shell agar `psql` memakai kredensial yang benar. |
| `docker compose exec -T ... psql ... < analysis.sql` | Menjalankan seluruh query dari host melalui stdin; `-T` menonaktifkan pseudo-TTY. |
| `sleep 25` | Memberi waktu 20 iterasi generator selesai dan collector mengirim record. |
| `./scripts/test-buffering.sh` | Mensimulasikan outage database dan memverifikasi pemulihan pengiriman. |

---

## 6.5 Bukti Hasil dan Pembahasan

| Pengujian | Bukti dari terminal | Interpretasi |
| --- | --- | --- |
| Validasi konfigurasi | `configuration test is successful` | Fluent Bit menerima konfigurasi yang diuji. |
| Kesehatan container | `postgres-db: Up (healthy)`, `fluent-bit: Up` | Komponen penyimpanan dan collector berjalan. |
| Sumber log | `auth: 20`, `api: 20`, `worker: 20` | Tiga stream teridentifikasi terpisah. |
| Ingest / delivery | `forward.0 records=60`, `pgsql.0 proc_records=60`, `errors=0`, `retries=0`, `dropped_records=0` | 60 event diproses tanpa error yang dilaporkan pada snapshot tersebut. |
| Penyimpanan | `SELECT count(*) = 60`, rentang waktu ±20 detik | Semua event awal masuk ke `logs.fluentbit`. |
| View dan query | `recent_logs` menampilkan service, source, preview log; `ERROR worker 20` | Data dapat ditelusuri per tag/severity/waktu. |
| Recovery | `test-buffering.sh`: 60 → 120 (+60), `PASS` | Pengiriman pulih setelah PostgreSQL tersedia kembali. |

---

## 6.6 Jawaban Evaluasi Bab 6

**1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?**

Docker tidak dapat meneruskan event ke collector. Event hanya tertahan selama kapasitas buffer tersedia, lalu dapat hilang ketika buffer penuh, terjadi restart/crash collector, atau log driver gagal mengirim. Mitigasi: buffer pada disk, batas ukuran dan metrik retry/drop, alert pada `dropped_records`, kapasitas memadai, serta pengujian outage berkala.

**2. Mengapa structured logging lebih mudah dianalisis daripada plain text?**

JSON memiliki field konsisten (`service`, `severity`, `event`, `request_id`, waktu) sehingga dapat difilter, diindeks, diagregasi, dan dikorelasikan antarkomponen. Plain text bergantung pada regex yang rapuh terhadap perubahan format. Catatan pada lab ini: JSON aplikasi masih tersimpan sebagai string di dalam `data.log`, sehingga parsing lanjutan tetap diperlukan.

**3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?**

Ketika ingest sangat tinggi, retensi panjang, kebutuhan full-text search skala besar, atau query real-time lintas miliaran event membuat indeks, storage, dan biaya operasional membengkak. Alternatif yang dievaluasi: Loki, OpenSearch, atau ClickHouse. PostgreSQL tetap memadai untuk skala praktikum.

**4. Apa perbedaan log untuk observability dan forensik?**

Observability mengutamakan troubleshooting, error rate, latensi, dan health. Forensik mengutamakan integritas bukti, siapa melakukan apa-kapan-dari mana, pengendalian perubahan, audit akses, zona waktu, dan retensi yang dapat dipertanggungjawabkan. Sumber log dapat sama, tetapi kontrol datanya berbeda.

**5. Query SQL jumlah log per menit dalam 10 menit terakhir.**

```sql
SELECT date_trunc('minute', time) AS menit, COUNT(*) AS jumlah
FROM logs.fluentbit
WHERE time >= CURRENT_TIMESTAMP - INTERVAL '10 minutes'
GROUP BY 1
ORDER BY 1 DESC;
```

Jendela waktu dinyatakan eksplisit; `LIMIT 10` tidak boleh dipakai karena membatasi baris, bukan rentang waktu.

---

## 6.7 Jawaban Latihan Mandiri (6 Tugas)

**1. Tambahkan `request_id` dan query pelacakan lintas service.**

Rancangan: ketiga generator menyertakan `request_id` yang sama untuk satu alur (misalnya `req-001`) plus `event_id` unik per event. Karena `data.log` masih berupa string JSON, isinya perlu diekstrak ke JSONB lebih dahulu (atau di-parse oleh Fluent Bit).

```sql
SELECT time, tag, data->>'service' AS service, data->>'event' AS event
FROM logs.fluentbit
WHERE data->>'request_id' = 'req-001'
ORDER BY time;
```

Belum diuji pada record lama karena belum memiliki field `request_id`.

**2. Parse isi JSON `data.log` dan uji negatif log non-JSON.**

Rancangan: definisikan `[PARSER] Name app_json, Format json`, lalu tambahkan `[FILTER] Name parser, Match docker.*, Key_Name log, Parser app_json, Reserve_Data On, Preserve_Key On`. Uji positif: `{"service":"auth","severity":"INFO"}` harus terbaca sebagai field. Uji negatif: string `"this is not json"` tidak boleh menghentikan collector atau diam-diam dianggap structured event. Pantau counter parsing failure dan rute dead-letter. Belum dieksekusi dalam bukti.

**3. Canary token sintetis, redaction, dan pembuktian.**

Rancangan: masukkan nilai dummy `TOKEN-CANARY-TEST-123` pada log uji, lakukan redaction sebelum ingest (filter Fluent Bit yang mengganti nilai dengan `[REDACTED]`), lalu verifikasi:

```sql
SELECT COUNT(*) AS bocor FROM logs.fluentbit
WHERE data::text LIKE '%TOKEN-CANARY-TEST-123%';
```

Kriteria PASS adalah `bocor = 0` disertai bukti raw event diterima dan redaction aktif. Credential asli tidak boleh digunakan.

**4. Bandingkan jumlah event generated, collector, dan PostgreSQL.**

Teramati pada uji awal: generated = 3 × 20 = 60, input Fluent Bit = 60, `pgsql.0 proc_records = 60`, rows PostgreSQL = 60 — selisih 0 pada snapshot tersebut. Setelah periode buffering, bertambah 60 row hasil recovery. Untuk pembuktian lebih kuat, tambahkan `event_id` unik dan hitung `COUNT(DISTINCT ...)`, karena `proc_records` sendiri tidak menjamin tidak ada duplikasi.

**5. Kebijakan retensi tujuh hari yang aman.**

Jadwalkan penghapusan bertahap berbasis waktu dengan memanfaatkan indeks `idx_fluentbit_time`; untuk tabel besar, gunakan partisi harian dan `DROP PARTITION` setelah backup dan persetujuan.

```sql
WITH old AS (
  SELECT ctid FROM logs.fluentbit
  WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days'
  ORDER BY time LIMIT 1000
)
DELETE FROM logs.fluentbit t USING old
WHERE t.ctid = old.ctid;
```

Batch kecil dijalankan berulang oleh scheduler terkontrol sambil memantau jumlah row dan durasi lock. Ini masih rancangan; belum ada scheduler retensi aktif pada bukti praktik.

**6. Mengapa PostgreSQL cocok untuk lab tetapi belum tentu untuk telemetry masif?**

Setup SQL sederhana, mendukung JSONB, indeks GIN, view, agregasi, dan transaksi — ideal sebagai sarana pembelajaran. Pada skala besar, beban tulis terus-menerus, indeks yang membesar, VACUUM, storage, dan pencarian lintas periode menjadi bottleneck; sistem log khusus lebih efisien untuk pola beban tersebut.

---

## 6.8 Kesimpulan dan Rekomendasi

Pipeline terbukti berjalan: tiga generator menghasilkan total 60 event, Fluent Bit 4.2.8 menerima dan memproses seluruh record, PostgreSQL menyimpannya, query analitis dan view dapat diakses, dan uji recovery menambah 60 event (60 → 120). Dua kendala utama yang tercatat adalah health endpoint yang belum tersedia sebelum collector berjalan, serta kesalahan memasukkan directive Fluent Bit sebagai perintah shell — keduanya menunjukkan bahwa kegagalan pada tahap awal pipeline sering bersumber dari urutan eksekusi, bukan dari konfigurasi.

Rekomendasi lanjutan: tambahkan `event_id` untuk deteksi duplikasi, aktifkan parser JSON agar field dapat diquery langsung, terapkan redaction dengan canary test, tetapkan retensi berbasis partisi, dan integrasikan alert `dropped_records` dengan sistem notifikasi.

---

## 6.9 Referensi

1. Ferry Astika Saputra, "Bab 6 — Centralized Logging dengan Fluent Bit dan PostgreSQL," repository DevSecOps PENS.
2. Fluent Bit Documentation, *Forward Input*, *PostgreSQL Output*, dan *Buffering and Storage*.
3. Docker Documentation, *Fluentd logging driver*.
4. PostgreSQL Documentation, *JSON Types* dan *GIN Indexes*.
