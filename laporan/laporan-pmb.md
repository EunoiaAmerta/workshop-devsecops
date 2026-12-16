# STUDI KASUS PMB: CENTRALIZED LOGGING PADA SISTEM PENERIMAAN MAHASISWA BARU

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Anugrah Tri Putra (NRP. 3124600013)
**Program Studi:** D4 Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 1. Pendahuluan

### 1.1 Latar Belakang

Dalam arsitektur microservices dan containerized modern, satu transaksi bisnis pengguna melintasi beberapa service independen: portal web API, layanan autentikasi, database transaksional, dan background worker. Ketika terjadi gangguan transaksi, mengandalkan pemeriksaan lokal per container (`docker logs`) sangat tidak efektif, memakan waktu, dan rentan kehilangan data karena container bersifat *ephemeral* — log hilang saat container di-recreate.

Laboratorium Penerimaan Mahasiswa Baru (PMB) ini dirancang sebagai implementasi arsitektur DevSecOps untuk menguji centralized logging pada alur bisnis riil: mahasiswa melakukan autentikasi, mengisi formulir pendaftaran, worker asinkron memverifikasi berkas di background, dan seluruh log operasional maupun keamanan dialirkan dari stdout menuju Fluent Bit lalu disimpan pada database PostgreSQL khusus logging (`log-db`). Seluruh akun, identitas, dan data yang digunakan bersifat sintetis.

### 1.2 Tujuan Praktikum PMB

1. Memahami arsitektur integrasi sistem multi-service dengan pipeline centralized logging.
2. Memisahkan secara tegas database transaksional aplikasi (`app-db`) dari database audit log terpusat (`log-db`).
3. Mengimplementasikan structured logging berbasis JSON yang aman tanpa membocorkan kredensial atau data sensitif (*data minimization* dan *redaction*).
4. Mengorelasikan siklus hidup transaksi lintas service menggunakan identifier terdistribusi (`request_id`).
5. Menganalisis dan merekonstruksi kronologi insiden secara forensik dengan query SQL JSONB.
6. Menguji ketahanan pipeline logging terhadap gangguan konektivitas (*buffering* dan *recovery*).

---

## 2. Dasar Teori dan Prinsip Keamanan DevSecOps

### 2.1 Konsep Centralized Logging

Centralized logging memindahkan rekaman peristiwa dari container lokal menuju repositori terpusat yang terkelola. Dengan pemusatan ini, tim operasi dan keamanan dapat melakukan audit jejak digital secara utuh, mendeteksi pola serangan, mengukur performa transaksi, dan menyusun garis waktu insiden tanpa terpengaruh siklus hidup container.

### 2.2 Structured Logging dan Distributed Tracing

Log berbasis teks bebas menyulitkan otomasi analisis. Pada aplikasi PMB seluruh log dicetak dalam JSON standar dengan metadata esensial: `timestamp` (ISO 8601 UTC), `service`, `severity` (INFO/WARN/ERROR), `event`, dan `request_id`.

`request_id` berformat `REQ-<uuid>` berfungsi sebagai *correlation token*. Header HTTP `X-Request-ID` dibuat pada perimeter web dan diteruskan ke service autentikasi, database pendaftaran, background worker, hingga setiap baris log yang dihasilkan. Melalui `request_id`, investigasi dapat menemukan seluruh aktivitas satu transaksi dalam hitungan detik.

### 2.3 Fluent Bit Buffer dan PostgreSQL JSONB

Fluent Bit berperan sebagai router telemetri. Konfigurasi buffer disk (`storage.type filesystem`) memastikan event tidak langsung dibuang saat backend database tidak dapat diakses, melainkan ditahan pada volume persisten lokal (`flb-storage`) hingga batas 256MB. Di sisi penyimpanan, PostgreSQL memakai tipe `JSONB` — representasi biner terurai dari JSON — dilengkapi indeks GIN untuk mempercepat pencarian field bersarang.

**Prinsip keamanan pada logging.** Log adalah target bernilai tinggi. Jika password atau session token tercatat di log, kebocoran satu berkas log mengompromikan seluruh sistem. Karena itu logging wajib menerapkan *data minimization* dan *automated redaction* sedekat mungkin dengan sumber event.

---

## 3. Lingkungan, Arsitektur, dan Topologi

### 3.1 Spesifikasi Lingkungan

| Komponen | Spesifikasi |
| --- | --- |
| Server host | Ubuntu Linux 64-bit, user laboratorium `student` |
| Direktori proyek | `~/pmb-devsecops-lab` |
| Container platform | Docker Engine v29.9.2, Compose plugin v5.6.1 |
| Base image aplikasi | `python:3.12-slim` (Flask 3.1.3, Gunicorn 26.2.0, Psycopg 3.3.6) |
| Database transaksi | `postgres:16-alpine` (service `app-db`, database `pmbdb`) |
| Database log terpusat | `postgres:16-alpine` (service `log-db`, database `logdb`, schema `logs`) |
| Collector log | `fluent/fluent-bit:4.2.8` (Forward `24224`, metrics `2020`) |
| Topologi akses | SSH tunnel port `8080` dari workstation ke host server |

### 3.2 Diagram Arsitektur

Enam container terisolasi dalam dua segmen jaringan internal (`app-net` dan `logging-net`), keduanya bertipe `internal: true`.

<img src="../assets/pmb/gambar-2.1-arsitektur.png" alt="Arsitektur multi-service PMB" width="900">

*Gambar 1 Topologi dan arsitektur multi-service sistem PMB berbasis DevSecOps.*

### 3.3 Rincian Komponen

- **`registration-api`** — layanan Flask + Gunicorn (2 worker, 2 thread) yang menyajikan portal PMB (`login.html`, `register.html`, `status.html`), menerbitkan dan memverifikasi token CSRF, mengelola session cookie, memvalidasi input, menyematkan `X-Request-ID`, serta mencatat transaksi ke `app-db`. Mengikat `127.0.0.1:8080`.
- **`auth-service`** — microservice autentikasi internal pada port `8081` tanpa published port. Hanya menerima `POST` dari `registration-api` via `app-net`, mencocokkan kredensial dan mengeluarkan `user_ref`.
- **`verification-worker`** — daemon Python yang melakukan polling setiap 2 detik ke tabel `registrations` dan mengklaim transaksi dengan transaksi konkurensi aman:

  ```sql
  SELECT id, public_id, request_id FROM registrations
  WHERE status = 'SUBMITTED'
  FOR UPDATE SKIP LOCKED LIMIT 1;
  ```

  Setelah diklaim, status diubah menjadi `PROCESSING`, berkas disimulasikan, lalu hasilnya `VERIFIED` (normal) atau `FAILED` (mode insiden).
- **`app-db`** — PostgreSQL 16 khusus data transaksional: tabel `registrations` dan `lab_control`. Tidak mempublikasikan port; hanya dapat diakses via `app-net`.
- **`fluent-bit`** — collector yang menerima stream log melalui protokol Forward `24224`, memonitor metrik pada `2020`, dan mengelola buffer filesystem persisten `fluent-bit-buffer` (256MB).
- **`log-db`** — PostgreSQL 16 khusus log audit: schema `logs`, tabel `logs.fluentbit` (`tag`, `time`, `data JSONB` terindeks GIN), terisolasi di `logging-net`.

### 3.4 Mekanisme Keamanan, Enkripsi, dan Kriptografi

Sistem menerapkan *defense-in-depth*:

1. **Password hashing.** `auth-service` tidak pernah menyimpan atau membandingkan password plaintext. Verifikasi memakai PBKDF2-HMAC-SHA256 dengan 310.000 iterasi dan salt kriptografis; pencocokan hash dan username memakai `hmac.compare_digest()` agar waktu eksekusi konstan dan tahan *timing attack*.

   ```python
   hashlib.pbkdf2_hmac("sha256", password.encode("utf-8"), salt, 310_000).hex()
   ```

2. **Pengamanan sesi dan cookie.** Sesi login memakai signed cookie dengan `SESSION_SECRET` acak 24-byte, disertai:
   - `SESSION_COOKIE_HTTPONLY = True` — mencegah JavaScript membaca cookie sesi (mitigasi XSS).
   - `SESSION_COOKIE_SAMESITE = 'Lax'` — membatasi pengiriman cookie lintas situs (mitigasi CSRF).
   - `Cache-Control: no-store` — mencegah browser menyimpan formulir atau data pribadi di cache lokal.

3. **Proteksi anti-CSRF.** Setiap sesi menghasilkan token acak 32-byte (`secrets.token_urlsafe(32)`). Setiap `POST` ke `/login`, `/register`, dan `/logout` wajib menyertakan token pada hidden input, dan diverifikasi dengan `hmac.compare_digest()` sebelum diproses.

4. **Security hardening header.** Setiap respons `registration-api` menyertakan `Content-Security-Policy` (`default-src 'self'; frame-ancestors 'none'`), `X-Frame-Options: DENY`, dan `X-Content-Type-Options: nosniff`.

5. **Sanitasi dan redaksi log.** Fungsi `redact()` pada `app/common.py` memindai kunci data secara rekursif; kunci yang mengandung `authorization`, `cookie`, `password`, `passwd`, `secret`, `session`, atau `token` diganti menjadi `[REDACTED]` sebelum dicetak ke stdout. Pada login gagal, username tidak dicetak mentah melainkan sebagai fingerprint 12 karakter:

   ```python
   hashlib.sha256(username.encode()).hexdigest()[:12]
   ```

6. **Segmentasi jaringan.** `app-net` dan `logging-net` bertipe `internal: true`, sehingga `app-db` dan `log-db` tidak dapat diakses dari jaringan luar.

### 3.5 Siklus Hidup Transaksi Pendaftaran

<img src="../assets/pmb/gambar-2.2-flow.png" alt="Alur transaksi pendaftaran end-to-end" width="800">

*Gambar 2 Alur siklus hidup transaksi pendaftaran dan verifikasi end-to-end.*

1. **Inisiasi** — mahasiswa membuka `http://127.0.0.1:8080/login`; API menyajikan formulir dengan token CSRF.
2. **Pengiriman kredensial** — `POST` dikirim bersama token CSRF dan header `X-Request-ID: REQ-<uuid>`.
3. **Autentikasi internal** — `registration-api` meneruskan payload ke `auth-service:8081`; hashing PBKDF2 310.000 iterasi; jika sah, log `login_success` dengan `user_ref: "USR-LAB-001"` tercatat.
4. **Pembentukan sesi** — `user_ref` disimpan pada cookie sesi terenkripsi, klien di-redirect ke `/register`.
5. **Pengisian formulir** — nama lengkap, email, dan program studi diinput.
6. **Pencatatan transaksi** — API memvalidasi input, membuat `public_id` (UUID), mengeksekusi `INSERT INTO registrations` dengan status `SUBMITTED` dan `request_id` yang sama, mencetak `registration_submitted`, lalu mengalihkan browser ke `/status`.
7. **Status awal** — mahasiswa melihat badge kuning `SUBMITTED`.
8. **Klaim oleh worker** — baris `SUBMITTED` dikunci dengan `FOR UPDATE SKIP LOCKED`, status menjadi `PROCESSING`, log `verification_started` dicetak.
9. **Eksekusi verifikasi** — mode normal: jeda 1 detik lalu `VERIFIED` (`verification_completed`). Mode insiden: hingga 3 kali `verification_retry` lalu `FAILED` dengan kode `VERIFY-TIMEOUT` dan log `dependency_timeout`.
10. **Hasil akhir** — refresh `/status` atau polling `/api/registrations/<public_id>` menampilkan badge `VERIFIED`/`FAILED` beserta timestamp penyelesaian.

### 3.6 Pemisahan Database Transaksional dan Log

| Parameter | `app-db` | `log-db` |
| --- | --- | --- |
| Tujuan utama | State terkini transaksi bisnis | Jejak kronologis (audit trail) yang melahirkan state tersebut |
| Struktur data | Tabel relasional strictly-typed (UUID, VARCHAR, TIMESTAMP, CHECK) | Semi-terstruktur: `tag`, `time`, payload `JSONB` |
| Karakteristik akses | Read, Insert, Update kontinu oleh API dan worker | Append-only (Insert), read-only untuk query forensik |
| Konteks kegagalan | Hanya mencatat status akhir `FAILED` | Menjelaskan mengapa gagal: riwayat retry dan `dependency_timeout` |

---

## 4. Langkah Praktikum, Eksekusi, dan Hasil

### 4.1 Menyiapkan Proyek dan Environment

```bash
cd ~/pmb-devsecops-lab
./scripts/setup.sh
./scripts/validate.sh
```

`setup.sh` membuat `.env` dari `.env.example`, menghasilkan kunci acak 24-byte (`openssl rand -hex 24`) untuk password database transaksi, database log, dan session secret, serta memberi hak eksekusi pada skrip otomasi. `validate.sh` memeriksa sintaks seluruh skrip Bash dan memvalidasi struktur service pada `compose.yaml`.

### 4.2 Menjalankan Stack

```bash
docker compose up -d --build
docker compose ps
```

Keenam service naik: `app-db`, `log-db`, `auth-service`, dan `registration-api` berstatus `healthy`; `fluent-bit` dan `verification-worker` berstatus `Up`.

### 4.3 Mengatasi Kendala Publikasi Port Host

Healthcheck internal seluruh container lolos, tetapi port `8080` dan `2020` tidak dapat dijangkau dari host (`curl http://127.0.0.1:8080/healthz` gagal). Investigasi terhadap Docker daemon menunjukkan bahwa karena kedua network Compose didefinisikan `internal: true`, Docker menonaktifkan aturan DNAT/*port publishing* ke interface host (binding bernilai `null`).

Solusi tanpa mengorbankan isolasi database — membuat network akses host tambahan:

```bash
docker network create pmb-host-access
docker network connect pmb-host-access pmb-lab-fluent-bit-1
docker network connect pmb-host-access pmb-lab-registration-api-1
```

```text
$ curl -fsS http://127.0.0.1:8080/healthz
{"service":"registration-api","status":"ok"}

$ curl -fsS http://127.0.0.1:2020/api/v1/health
{"fluent-bit":{"version":"4.2.8","edition":"Community","status":"ok"}}
```

### 4.4 Mengakses Portal via SSH Tunneling

```bash
ssh -L 8080:127.0.0.1:8080 student@10.252.108.117
```

Karena port `8080` diikat ke loopback server, akses browser dilakukan melalui tunnel SSH agar tidak terekspos publik.

### 4.5 Skenario Alur Normal

```bash
./scripts/demo-normal.sh
```

```text
public_id    : c928427f-94ad-48ae-94a5-673b97b09c53
request_id   : REQ-fd14b1d1331e4375ad05ae76416f68ed
program      : Sarjana Terapan Teknik Informatika
status       : VERIFIED
attempt      : 1
failure_code : (kosong)
```

Registration API mencatat pendaftaran, worker mengambil antrean seketika, dan status berubah menjadi `VERIFIED` pada percobaan pertama.

### 4.6 Verifikasi Integritas Pipeline dan Redaksi Secret

```bash
./scripts/verify.sh
```

```text
[PASS] Fluent Bit siap dan merespons pada port 2020
[PASS] Portal PMB siap dan merespons pada port 8080
[INFO] Total Pendaftaran Bisnis : 1 transaksi
[INFO] Total Record Audit Log  : 264 record tersimpan di PostgreSQL
[PASS] Service sehat, transaksi tersedia, log tersimpan, dan pemeriksaan secret bersih.
```

Tidak ada password, session token, atau kunci rahasia yang bocor ke `logs.fluentbit`; seluruh atribut sensitif tersensor oleh `redact()`.

### 4.7 Simulasi Insiden Timeout

```bash
./scripts/demo-incident.sh
```

```text
public_id    : 412f7dd0-eec0-464f-81ce-7a85f1d703c4
request_id   : REQ-d65de53dc1174b74a573c69e1a863205
status       : FAILED
attempt      : 3
failure_code : VERIFY-TIMEOUT
```

Worker mendeteksi kegagalan dependensi verifikasi, melakukan retry hingga batas maksimal 3 kali, lalu menetapkan status `FAILED`.

### 4.8 Pengujian Pemulihan

```bash
./scripts/set-incident.sh none
./scripts/demo-normal.sh
```

```text
request_id   : REQ-9f86a4881fd646bfb05ac87ca3b7f2fd
status       : VERIFIED
attempt      : 1
failure_code : (kosong)
```

**Temuan kritis:** sistem pulih dan transaksi baru berhasil diverifikasi, tetapi transaksi yang sebelumnya `FAILED` tidak otomatis diproses ulang. Ini perilaku *by-design* — transaksi gagal memerlukan Dead-Letter Queue atau rekonsiliasi manual agar tidak terjadi duplikasi pemrosesan.

### 4.9 Investigasi Forensik dengan SQL dan `request_id`

```bash
docker compose exec -T log-db psql -U "$LOG_DB_NAME" -c "
SELECT time, tag, data->>'service' AS service, data->>'event' AS event,
       data->>'severity' AS severity, left(data->>'log', 120) AS log_preview
FROM logs.fluentbit
WHERE data->>'log' LIKE '%REQ-d65de53dc1174b74a573c69e1a863205%'
ORDER BY time ASC;"
```

| Timestamp UTC | Service | Severity | Event | Analisis |
| --- | --- | --- | --- | --- |
| 04:57:35.655 | registration-api | INFO | `registration_submitted` | Pendaftaran diterima API; formulir lolos validasi awal |
| 04:57:35.656 | registration-api | INFO | `http_request` | `POST /register` selesai, respons HTTP 302 ke `/status` |
| 04:57:36.851 | verification-worker | INFO | `verification_started` | Worker mengklaim antrean; mendeteksi mode timeout |
| 04:57:36.872 | verification-worker | WARN | `verification_retry` | Percobaan ke-1 gagal karena dependensi timeout |
| 04:57:37.889 | verification-worker | WARN | `verification_retry` | Percobaan ke-2 gagal; backoff 1 detik |
| 04:57:38.914 | verification-worker | WARN | `verification_retry` | Percobaan ke-3 (batas maksimal) gagal |
| 04:57:39.940 | verification-worker | ERROR | `dependency_timeout` | Batas retry terlampaui; status `FAILED`, kode `VERIFY-TIMEOUT` |

Tujuh event lintas dua service direkonstruksi secara kronologis presisi hanya dari satu `request_id`.

---

## 5. Analisis Hasil dan Pembahasan

### 5.1 Perbandingan Skenario

| Parameter | Normal | Insiden Timeout | Recovery |
| --- | --- | --- | --- |
| Mode laboratorium | `none` | `timeout` | `none` |
| Status di `app-db` | `VERIFIED` | `FAILED` | `VERIFIED` |
| Attempt | 1 | 3 (exhausted) | 1 |
| Failure code | — | `VERIFY-TIMEOUT` | — |
| Tingkat keparahan log | 100% INFO | INFO → 3× WARN → ERROR | 100% INFO |
| Durasi siklus | ±1,2 detik | ±4,3 detik | ±1,1 detik |

### 5.2 Nilai Centralized Logging Dibanding Log Lokal

Jika tim operasi hanya memeriksa `app-db`, informasi yang tersedia minim: transaksi `FAILED` dengan kode `VERIFY-TIMEOUT`. Database transaksi tidak dapat menjawab apakah kegagalan terjadi di web server atau worker, berapa kali retry dilakukan, dan kapan rentang latensi kegagalan berlangsung. Jika memeriksa `docker compose logs`, log antar service bercampur, sulit disaring per transaksi, dan hilang saat container di-recreate. Melalui centralized logging dengan korelasi `request_id`, seluruh riwayat — penerimaan HTTP, redirect, inisiasi worker, hingga tiga tahap retry — dapat direkonstruksi secara objektif dan terverifikasi.

### 5.3 Kendala, Root Cause, dan Tindakan Korektif

| Kendala | Root cause | Tindakan |
| --- | --- | --- |
| Timeout build image Python | Kegagalan resolusi DNS server laboratorium saat menarik `python:3.12-slim` | Memeriksa gateway dan tabel ARP; menambahkan resolver publik sekunder pada `/etc/resolv.conf` |
| Port `8080` dan `2020` tidak dapat diakses dari host | `internal: true` pada network Compose membuat Docker memblokir binding publikasi host | Diagnosis via `docker inspect`; membuat network perantara `pmb-host-access` |
| `/scripts/demo-incident.sh: No such file` | Path absolut menunjuk root direktori server, bukan subdirektori proyek | Memakai relative path `./scripts/demo-incident.sh` |

### 5.4 Risiko dan Rekomendasi Menuju Produksi

| Risiko | Rekomendasi |
| --- | --- |
| Kehilangan log saat outage panjang (buffer 256MB) | Buffer disk dinamis, alert `buffer_fill_ratio` pada port 2020, dan antrean terdistribusi (Kafka/RabbitMQ) sebagai buffer telemetri |
| Potensi duplikasi log (*at-least-once*) | Sematkan `event_id` UUID per record dan constraint `UNIQUE(event_id, time)` untuk deduplikasi |
| Transaksi `FAILED` tidak diproses ulang | Implementasikan Dead-Letter Queue dan dashboard supervisor untuk trigger ulang manual |
| Secret pada berkas `.env` | Gunakan secret manager enterprise (Vault, AWS Secrets Manager, Docker Secrets) dengan rotasi dan audit |
| Skalabilitas `logs.fluentbit` | Partisi tabel berbasis waktu, migrasi cold storage ke S3/MinIO, atau pindah ke Loki/OpenSearch |

---

## 6. Kesimpulan

1. Arsitektur centralized logging berbasis Fluent Bit dan PostgreSQL berhasil diterapkan pada sistem multi-service PMB.
2. Pemisahan tegas `app-db` (transaksional) dan `log-db` (audit/forensik) membuktikan integritas pemisahan data operasional dari data audit.
3. Korelasi end-to-end dengan `request_id` terbukti ampuh merekonstruksi kronologi insiden dari 7 event yang tersebar di API dan background worker.
4. Mekanisme keamanan DevSecOps — PBKDF2-HMAC-SHA256 310.000 iterasi, sesi HMAC (HttpOnly dan SameSite), validasi token anti-CSRF, serta redaksi otomatis field sensitif — berhasil menjaga log bersih dari kebocoran.
5. Pengujian ketahanan dan pemulihan membuktikan sistem kembali normal pasca-insiden, sementara buffer collector menjaga integritas log selama gangguan downstream.

---

## 7. Bukti Praktikum dan Checklist Verifikasi

- [x] Seluruh container berjalan sehat (`healthy`/`Up`) pada `docker compose ps`.
- [x] Portal web PMB diakses dan dioperasikan melalui SSH tunnel port `8080`.
- [x] Transaksi normal `VERIFIED` dengan `attempt = 1`.
- [x] Simulasi insiden memicu 3× retry dan menghasilkan `FAILED` dengan kode `VERIFY-TIMEOUT`.
- [x] Rekonsiliasi query SQL berbasis `request_id` menampilkan 7 urutan event secara presisi.
- [x] `verify.sh` mengonfirmasi tidak ada secret yang bocor ke database log.

---

## 8. Referensi

1. Ferry Astika Saputra, *Modul Pembelajaran DevSecOps: Bab 6 — Centralized Logging dengan Fluent Bit dan PostgreSQL*, PENS, 2026.
2. Ferry Astika Saputra, *Cheatsheet Praktikum Bab 6: Centralized Logging*, PENS, 2026.
3. Fluent Bit Documentation, *PostgreSQL Output Plugin* dan *Buffering Architecture*: https://docs.fluentbit.io/
4. Docker Documentation, *Fluentd logging driver*: https://docs.docker.com/
5. OWASP, *Logging Cheat Sheet* dan *Data Sanitization Practices*.
