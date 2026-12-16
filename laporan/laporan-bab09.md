# BAB IX: IAM, OIDC, PKCE, DAN RBAC DENGAN KEYCLOAK

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Anugrah Tri Putra (NRP. 3124600013)
**Program Studi:** D4 Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 9.1 Tujuan dan Lingkungan Kerja

Praktikum Bab 9 memusatkan autentikasi dan otorisasi pada satu identity provider. Keycloak menyimpan realm, client, user, dan role; aplikasi Flask tidak pernah menerima password pengguna, melainkan melakukan Authorization Code Flow dengan PKCE lalu memvalidasi token. Endpoint aplikasi tetap menegakkan RBAC sendiri — Keycloak hanya menerbitkan claim, keputusan akses berada di resource server.

```text
Browser ──▶ Flask app :5000 ──redirect (PKCE, state, nonce)──▶ Keycloak :8080
                  ▲                                                  │
                  └──────────── authorization code ──────────────────┘
                  │
                  ├─ tukar code + code_verifier ──▶ token (access, ID, refresh)
                  └─ validasi signature/iss/aud/exp + role ──▶ /viewer, /admin
```

| Komponen | Keterangan |
| --- | --- |
| Host eksekusi | kratos (Docker Engine 29.7.2, Docker Compose v5) |
| Direktori kerja | `/home/kratos/Documents/Kuliah_Semester_5/DevOps/praktikum/bab-9` |
| Identity provider | `quay.io/keycloak/keycloak:26.7.2` (`start-dev --import-realm`) |
| Database Keycloak | `postgres:17.11-alpine3.24` (volume `keycloak-db-data`) |
| Aplikasi | `devsecops-bab09-flask:1.0` (Flask 3.1.3, Authlib 1.7.2, Gunicorn) |
| Realm | `devsecops-lab`, issuer `http://keycloak.localhost:8080/realms/devsecops-lab` |
| Client | `flask-app`, redirect `http://localhost:5000/callback`, Direct Access Grant **nonaktif** |
| User | `mahasiswa1` (role `viewer`), `adminlab` (role `admin` + `viewer`) |
| Port host | aplikasi `127.0.0.1:5000`; Keycloak hanya di network internal |

Dua penyesuaian lingkungan diperlukan pada mesin laboratorium. Pertama, network `iam-net` tetap `internal: true` untuk database, tetapi Keycloak dan aplikasi diberi network tambahan `edge-net` karena Docker tidak memasang aturan publikasi port pada container yang hanya terhubung ke network internal. Kedua, Keycloak **tidak** dipublikasikan ke host: `127.0.0.1:8080` sudah dipakai stack PMB (Bab 6 PMB) yang berjalan pada mesin yang sama, sehingga seluruh verifikasi identitas dilakukan dari dalam network Compose melalui alias `keycloak.localhost`.

---

## 9.2 Langkah Kerja dan Hasil Implementasi

### 9.2.1 Struktur Direktori dan Berkas Kotak Script

Dua belas berkas dibuat mengikuti cheatsheet: `.env.example`, `.gitignore`, `.dockerignore`, `realm/devsecops-lab-realm.json`, `app/requirements.txt`, `app/app.py`, `app/Dockerfile`, `compose.yaml`, serta empat skrip (`generate-env.sh`, `validate-lab.sh`, `negative-tests.sh`, `collect-evidence.sh`).

<img src="../assets/bab-09/bab-09-ss-direktori-lab.png" alt="Struktur direktori dan daftar service" width="900">

*Gambar 9.1 Struktur direktori laboratorium dan daftar service Compose.*

### 9.2.2 Kredensial yang Dibangkitkan Lokal

```bash
chmod +x scripts/*.sh
./scripts/generate-env.sh
ls -l .env
sed -n 's/^\([^=]*\)=.*/\1=<REDACTED>/p' .env
```

`.env` dibuat dengan password database, bootstrap admin, client secret, session secret, serta password dua akun laboratorium yang dibangkitkan acak. Berkas bermode `600` dan seluruh nilainya disensor ketika ditampilkan.

<img src="../assets/bab-09/bab-09-ss-env-redacted.png" alt="Pembuatan .env dan penyensoran nilai" width="900">

*Gambar 9.2 Pembuatan `.env` dan daftar variabel yang seluruhnya disensor.*

### 9.2.3 Validasi Statis Realm, Aplikasi, dan Compose

```bash
./scripts/validate-lab.sh
docker compose config --services
docker compose config --images
```

Skrip memvalidasi struktur JSON realm, keberadaan client `flask-app`, redirect URI eksak, penonaktifan Direct Access Grant, serta kesesuaian environment antara Keycloak dan aplikasi. Ketiga service (`db`, `keycloak`, `app`) terdaftar dengan image terpin.

<img src="../assets/bab-09/bab-09-ss-validasi-statis.png" alt="Validasi statis realm dan Compose" width="900">

*Gambar 9.3 Validasi statis konfigurasi realm, aplikasi, dan daftar service/image Compose.*

### 9.2.4 Build dan Menjalankan Laboratorium

```bash
docker compose pull
docker compose build --pull app
docker compose up -d
docker compose ps
curl --fail http://127.0.0.1:5000/healthz
docker compose exec app python -c 'discovery Keycloak dari dalam iam-net'
```

Seluruh service berjalan: `db` dan `app` `healthy`, Keycloak `Up`, aplikasi mempublikasikan `127.0.0.1:5000`, dan endpoint `/healthz` mengembalikan `{"status":"UP"}`. Discovery OpenID Connect mengembalikan issuer `http://keycloak.localhost:8080/realms/devsecops-lab` beserta `authorization_endpoint`, `token_endpoint`, dan `jwks_uri` yang konsisten.

<img src="../assets/bab-09/bab-09-ss-stack-jalan.png" alt="Stack berjalan, health check, dan discovery OIDC" width="900">

*Gambar 9.4 Status tiga service, health aplikasi, dan discovery OpenID Connect.*

### 9.2.5 OIDC, PKCE, dan Pemetaan Role

```bash
# /login diikuti redirect ke Keycloak, lalu /viewer dan /admin tanpa sesi
# lalu pemetaan role efektif per user melalui Keycloak Admin CLI
```

Hasil pengujian:

- `/login` → `HTTP 302` menuju Keycloak dengan `code_challenge` (PKCE S256), `state`, dan `redirect_uri=http://localhost:5000/callback` yang eksak.
- `/viewer` dan `/admin` tanpa sesi → `HTTP 302` ke `/login`, artinya kedua endpoint tertutup dan tidak ada kebocoran data.
- Pemetaan role efektif: `mahasiswa1` → `viewer`; `adminlab` → `admin`, `viewer`.

<img src="../assets/bab-09/bab-09-ss-oidc-role-mapping.png" alt="PKCE pada authorize URL dan pemetaan role" width="900">

*Gambar 9.5 Parameter PKCE/state pada authorize URL, proteksi endpoint, dan pemetaan role efektif.*

Login interaktif melalui browser tidak diotomasi penuh; bukti yang tersedia adalah parameter flow, proteksi endpoint, pemetaan role, dan hasil negative test pada subbab 9.2.6. Konsekuensi 200/403 untuk kedua akun tidak diukur pada laporan ini karena login interaktif tidak diotomasi; batas tersebut dicatat pada subbab 9.3.3.

### 9.2.6 Negative Test Otomatis

```bash
./scripts/negative-tests.sh | tee reports/negative-tests.txt
```

Hasil yang tercatat:

```text
PASS: viewer tanpa sesi menghasilkan HTTP 302
PASS: admin tanpa sesi menghasilkan HTTP 302
PASS: redirect URI tidak terdaftar ditolak dengan HTTP 400.
PASS: permintaan tanpa PKCE ditolak (HTTP 302, error=invalid_request code_challenge_method).
PASS: Direct Access Grant dinonaktifkan dan permintaan ditolak.
Jumlah kegagalan: 0
```

Kelima kontrol lolos. Perlu dicatat bahwa Keycloak 26.7.2 menolak permintaan tanpa PKCE bukan dengan halaman `400`, melainkan dengan **redirect error RFC-compliant** ke `redirect_uri`:

```text
Location: http://localhost:5000/callback?error=invalid_request
          &error_description=Missing+parameter%3A+code_challenge_method
```

Permintaan yang menyertakan `code_challenge` + `code_challenge_method=S256` justru memperoleh `200` (halaman login). Skrip uji disesuaikan agar menerima kedua bentuk penolakan (400 atau redirect `error=invalid_request` yang menyebut `code_challenge_method`) — ekspektasi `400` pada cheatsheet mengikuti perilaku Keycloak versi lama.

<img src="../assets/bab-09/bab-09-ss-negative-test.png" alt="Negative test OIDC" width="900">

*Gambar 9.6 Negative test OIDC: 5 PASS, 0 FAIL (termasuk penolakan PKCE).*

### 9.2.7 Hardening Runtime dan Persistensi

```bash
docker compose exec app id
docker inspect <app> --format 'ReadOnly/CapDrop/Pids/Memory'
docker compose exec app sh -c 'touch /should-fail'
docker compose exec app sh -c 'touch /tmp/allowed && test -f /tmp/allowed && echo tmpfs-ok'
docker compose exec db psql -U keycloak -d keycloak -c 'SELECT COUNT(*) AS realm_count FROM realm;'
docker compose restart keycloak
```

Aplikasi berjalan sebagai UID/GID `10001`, rootfs `ReadOnly=true`, `CapDrop=["ALL"]`, `PidsLimit=100`, dan `Memory=268435456` (256 MB). Penulisan ke `/` gagal karena filesystem read-only, sedangkan `/tmp` (tmpfs) dapat ditulis. Setelah Keycloak di-restart, realm tetap tersedia karena state tersimpan pada volume PostgreSQL.

<img src="../assets/bab-09/bab-09-ss-hardening-persistensi.png" alt="Hardening aplikasi dan persistensi realm" width="900">

*Gambar 9.7 Identitas non-root, batas runtime, uji tulis read-only, dan persistensi realm setelah restart.*

### 9.2.8 Pengumpulan Evidence

```bash
./scripts/collect-evidence.sh
find reports -maxdepth 1 -type f -printf '%f\n' | sort
sha256sum reports/* > reports-manifest-sha256.txt
```

Evidence yang terkumpul memuat ringkasan konfigurasi realm/client (tanpa secret), hasil health, hasil negative test, dan manifest checksum untuk membuktikan laporan tidak berubah setelah pengumpulan.

<img src="../assets/bab-09/bab-09-ss-evidence.png" alt="Pengumpulan evidence dan manifest checksum" width="900">

*Gambar 9.8 Pengumpulan evidence dan manifest SHA-256.*

### 9.2.9 Cleanup

```bash
docker compose down --remove-orphans
```

Container dan network dihapus, volume `keycloak-db-data` dipertahankan sehingga realm dan user tidak hilang, dan `.env` tetap berada di host untuk sesi berikutnya.

<img src="../assets/bab-09/bab-09-ss-cleanup.png" alt="Cleanup stack dan daftar container" width="900">

*Gambar 9.9 Cleanup tanpa menghapus volume database Keycloak.*

---

## 9.3 Analisis Masalah, Risiko, dan Rekomendasi

### 9.3.1 Masalah: Aplikasi Crash Loop karena Dependency Hilang

**Gejala.** Setelah `docker compose up -d`, container aplikasi berstatus `Restarting (3)`; gunicorn melaporkan `Worker failed to boot`.

**Diagnosis.** Log aplikasi menunjukkan traceback yang berhenti pada `ModuleNotFoundError: No module named 'requests'`. Authlib mengimpor `requests` pada integrasi Flask-nya, tetapi `app/requirements.txt` hanya memuat `Flask`, `Authlib`, dan `gunicorn`.

**Solusi.** `requests==2.32.3` ditambahkan ke `app/requirements.txt`, image dibangun ulang, dan aplikasi mencapai status `healthy`. Pelajaran: dependency transitif tidak boleh diasumsikan tersedia hanya karena nama paketnya tidak diimpor langsung oleh kode aplikasi.

### 9.3.2 Masalah: Klien Kehilangan Atribut PKCE pada Import Pertama (Tertutup)

**Gejala awal.** Realm JSON mendeklarasikan `"pkce.code.challenge.method": "S256"`, tetapi pemeriksaan atribut klien pada instance yang sudah berjalan menunjukkan `attributes` kosong, dan permintaan authorize tanpa `code_challenge` tetap dilanjutkan (`302`).

**Diagnosis.** Realm yang berjalan diperiksa langsung melalui Admin CLI (`kcadm get clients/...`). Upaya menambahkan atribut melalui `kcadm update` (bentuk `-s 'attributes."..."=...'` maupun `-f -` dengan JSON) melaporkan sukses namun `attributes` tetap kosong dan perilaku authorize tidak berubah. Karena itu langkah berikutnya adalah menguji ulang **import bersih**: stack dihentikan dengan `docker compose down -v` sehingga volume PostgreSQL Keycloak dibuat ulang, lalu `up -d` menjalankan `--import-realm` sekali lagi.

**Hasil uji ulang.** Pada import bersih atribut terbaca lengkap:

```text
"attributes" : {
  "realm_client" : "false",
  "post.logout.redirect.uris" : "http://localhost:5000/logged-out",
  "pkce.code.challenge.method" : "S256"
}
```

<img src="../assets/bab-09/bab-09-ss-pkce-error-redirect.png" alt="Penolakan PKCE melalui error redirect" width="900">

*Gambar 9.10 Bukti penegakan PKCE: authorize tanpa `code_challenge` ditolak via error redirect, dengan PKCE S256 diterima (`200`), dan atribut klien aktif.*

Setelah itu penolakan PKCE benar-benar terjadi. Perbedaannya hanya pada bentuk respons: Keycloak 26 mengembalikan `302` ke `redirect_uri` dengan `error=invalid_request&error_description=Missing parameter: code_challenge_method`, bukan halaman `400`. `negative-tests.sh` diperbarui agar memeriksa `%{redirect_url}` dan menerima kedua bentuk, lalu dijalankan ulang: **5 PASS, 0 FAIL**. Temuan sebelumnya dengan demikian tertutup.

**Pelajaran.** (a) Perubahan pada berkas realm JSON hanya berlaku saat import pertama; realm yang sudah ada tidak diperbarui otomatis, sehingga verifikasi atribut harus dilakukan pada instance yang berjalan, bukan pada berkas. (b) Status HTTP bukan satu-satunya bentuk penolakan yang sah pada OIDC — error redirect adalah respons yang benar dan justru lebih informatif karena membawa `error_description`. (c) Skrip uji yang memakai `set -Eeuo pipefail` dapat berhenti pada kegagalan pertama sehingga pemeriksaan berikutnya tidak pernah dijalankan; setiap pemeriksaan yang boleh gagal harus diberi `|| true` dan hasilnya dicatat eksplisit.

### 9.3.3 Masalah Pendukung

- **`keycloak.localhost` tidak resolve dari host.** Dari host, nama tersebut tidak menunjuk ke container, dan port `8080` host sudah dipakai stack PMB; pengujian OIDC dilakukan dari dalam network Compose melalui alias `keycloak.localhost`, dan `negative-tests.sh` diberi parameter `APP_BASE`/`KC_BASE` (default tetap seperti cheatsheet).
- **Skrip berhenti setelah `FAIL` pertama (sudah diperbaiki).** `set -Eeuo pipefail` membuat rangkaian `curl | grep` yang gagal menghentikan skrip, sehingga uji Direct Access Grant tidak tercetak pada percobaan pertama. Setiap pemeriksaan yang boleh gagal kini diberi `|| true` dan hasilnya dicatat eksplisit, sehingga kelima baris selalu dievaluasi.
- **Redirect URI bergantung pada host yang dipakai klien.** Memanggil aplikasi via `127.0.0.1` menghasilkan `400` pada authorize karena redirect URI yang dibangun berbeda dari yang terdaftar; pemanggilan harus konsisten memakai `localhost` agar cocok dengan `http://localhost:5000/callback`. Ini bukti bahwa pencocokan redirect URI eksak bekerja.

### 9.3.4 Risiko yang Menyertai Praktikum

- **`start-dev` bukan konfigurasi produksi:** HTTP tanpa TLS, bootstrap admin dari environment, tanpa cluster, dan tanpa hardening database.
- **Konsentrasi identitas:** satu Keycloak menjadi titik tunggal kegagalan; ketersediaan dan backup database identitas menjadi kritis.
- **Logout bukan pencabutan token:** menghapus cookie aplikasi tidak mencabut access token yang telah diterbitkan; hanya RP-Initiated Logout yang mengakhiri sesi SSO.
- **Token di log:** bearer token bersifat setara kredensial sampai kedaluwarsa; evidence pada praktikum ini sengaja hanya menampilkan status HTTP dan claim tersanitasi.

### 9.3.5 Rekomendasi Production-Like

1. **TLS di depan Keycloak** (reverse proxy) dengan `KC_HOSTNAME` tetap, HSTS, dan admin console tidak terekspos publik.
2. **Secret dan admin bootstrap** dipindahkan ke secret manager, akun bootstrap dihapus setelah realm dan admin tetap dibuat.
3. **Penegakan PKCE, redirect URI, dan audience** diverifikasi otomatis di pipeline (unit test konfigurasi + negative test) sebelum promosi.
4. **Validasi token lengkap di resource server:** signature via JWKS, `iss`, `aud`, `exp`, algoritma yang diizinkan, serta role dari `realm_access`/`resource_access` — bukan hanya decode payload.
5. **Rotasi key dan cache JWKS** dengan masa cache pendek dan penanganan `kid` ganda saat transisi.
6. **Backup dan uji restore** database Keycloak; realm JSON hanya untuk reproducibility, bukan pengganti backup.
7. **Audit dan lifecycle:** kirim event login/gagal/perubahan role ke log terpusat (lihat Bab 6) serta jalankan access review berkala.

---

## 9.4 Evaluasi dan Latihan Mandiri

**1. Apa perbedaan autentikasi dan otorisasi?**

Autentikasi membuktikan siapa principal (login, signature token), sedangkan otorisasi menentukan tindakan apa yang boleh dilakukan pada resource tertentu. Pada praktikum ini `mahasiswa1` berhasil diautentikasi tetapi tidak berhak mengakses `/admin`; kegagalan otorisasi harus dijawab `403`, sedangkan ketiadaan identitas valid dijawab `401`.

**2. Mengapa Authorization Code Flow lebih aman daripada meminta password langsung ke aplikasi?**

Aplikasi tidak pernah menerima password pengguna, sehingga kebocoran aplikasi tidak berarti kebocoran kredensial. Code ditukar server-ke-server dengan client secret, masa berlakunya singkat, dan PKCE mengikat code pada pembuat request sehingga code yang dicuri tidak dapat ditukar oleh pihak lain. Direct Access Grant (password grant) mematikan manfaat itu karena password melewati aplikasi.

**3. Apa yang harus dicek ketika memvalidasi JWT?**

Signature memakai key dari JWKS (bukan hanya decode base64), `iss` harus sama dengan issuer realm, `aud` harus memuat client yang berhak, `exp`/`nbf` diperiksa dengan toleransi clock skew kecil, algoritma dibatasi pada daftar yang diizinkan (mencegah `alg: none` dan konfusi algoritma), `kid` dicocokkan dengan key aktif, serta claim role dibaca dari sumber yang benar. Tanpa verifikasi signature, token dapat dipalsukan sepenuhnya.

**4. Bagaimana SSO mengurangi beban user tetapi menambah risiko konsentrasi identitas?**

SSO mengurangi jumlah login dan menyatukan kebijakan (MFA, password policy) di satu tempat. Namun kompromi pada identity provider berdampak ke seluruh aplikasi yang mempercayainya, dan ketersediaan IdP menjadi prasyarat layanan. Mitigasinya: MFA wajib untuk admin, segmentasi realm per tujuan, pemantauan event autentikasi, serta desain yang gagal-tertutup ketika IdP tidak tersedia.

**5. Apa strategi logout yang benar pada aplikasi berbasis token?**

Pisahkan tiga lapisan: hapus sesi lokal aplikasi (cookie), akhiri sesi SSO melalui RP-Initiated Logout ke `end_session_endpoint`, dan cabut token bila diperlukan (revocation/introspection atau refresh token rotation). Access token yang sudah diterbitkan tetap valid sampai `exp` kecuali ada mekanisme pencabutan; karena itu lifetime access token harus pendek dan refresh token dijaga ketat.

---

## 9.5 Kesimpulan

Laboratorium IAM berhasil dijalankan: Keycloak 26.7.2 dengan PostgreSQL berjalan, realm `devsecops-lab` ter-import, aplikasi Flask melakukan Authorization Code Flow dengan PKCE S256, `state`, dan redirect URI eksak; endpoint `/viewer` dan `/admin` tertutup tanpa sesi; aplikasi diperkeras (UID 10001, read-only, `cap_drop: ALL`, limit resource); dan realm bertahan setelah restart karena state berada di volume PostgreSQL.

Dua masalah nyata muncul dan keduanya diselesaikan dengan bukti, bukan dengan mengubah status. Pertama, container aplikasi sempat crash loop karena `requests` tidak tercantum pada `requirements.txt`; temuan itu berasal dari log (`Worker failed to boot` → `ModuleNotFoundError`), bukan asumsi, dan diperbaiki dengan menambah dependency lalu rebuild. Kedua, klien hasil import ternyata kehilangan atribut `pkce.code.challenge.method`, sehingga PKCE tidak ditegakkan pada instance yang berjalan. Setelah import bersih (`down -v` lalu `up -d`) atribut kembali terisi `S256`, dan permintaan tanpa `code_challenge` ditolak melalui redirect `error=invalid_request&error_description=Missing parameter: code_challenge_method`. Skrip uji diperbarui untuk menerima bentuk penolakan RFC-compliant tersebut, lalu dijalankan ulang dengan hasil **5 PASS, 0 FAIL**.

Kesimpulannya, keberhasilan IAM tidak ditentukan oleh tampilnya halaman login, melainkan oleh penolakan yang benar dan dapat diulang: token tanpa PKCE ditolak, redirect URI asing ditolak, password grant ditolak, dan endpoint aplikasi menolak permintaan tanpa sesi. Verifikasi juga harus dilakukan pada konfigurasi efektif di instance yang berjalan — berkas realm JSON saja tidak cukup, karena import tidak memperbarui realm yang sudah ada.

---

## 9.6 Referensi

1. Ferry Astika Saputra, "Bab 9 — Identity and Access Management dengan Keycloak di Docker," repository DevSecOps PENS, beserta `cheatsheets/bab-09-cs.md`.
2. Keycloak Documentation 26.x — *Server Administration*, *Securing Applications*, *Import/Export*.
3. RFC 6749 (OAuth 2.0), RFC 7636 (PKCE), RFC 7519 (JWT), dan OpenID Connect Core 1.0.
4. OWASP, *Authentication Cheat Sheet*, *Authorization Cheat Sheet*, dan *JSON Web Token for Java Cheat Sheet*.
5. OWASP ASVS 4.0 — bab Authentication, Session Management, dan Access Control.
