# BAB VIII: HARDENING CONTAINER, SECRETS, TRIVY, DAN PRIVATE REGISTRY

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Anugrah Tri Putra (NRP. 3124600013)
**Program Studi:** D4 Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 8.1 Tujuan dan Lingkungan Kerja

Praktikum Bab 8 menguji rantai pasok artefak dari build sampai distribusi: image dibangun dengan user non-root, dijalankan dengan rootfs read-only, capability kosong, dan batas resource; image dipindai Trivy lalu diletakkan di balik *security gate*; image hanya dipromosikan ke private registry bila gate menyatakan `PASS` dan identitas image tidak berubah.

```text
app/ + Dockerfile ──build──▶ pens-web:1.0 ──save──▶ Trivy (vuln, secret, config, SBOM)
                                   │                        │
                                   │                   HIGH/CRITICAL?
                                   │                    ├─ ya  ─▶ BLOCKED (remediasi, build ulang)
                                   │                    └─ tidak ─▶ PASS
                                   ▼                        │
                        Compose hardening (UID 10001,   ◀───┘
                        read-only, cap_drop ALL, limit)
                                   │
                                   ▼
                    registry TLS + htpasswd ──push──▶ digest ──pull──▶ identitas sama
```

| Komponen | Keterangan |
| --- | --- |
| Host eksekusi | kratos (Linux, Docker Engine 29.7.2, Docker Compose v5) |
| Direktori kerja | `/home/kratos/Documents/Kuliah_Semester_5/DevOps/praktikum/bab-8` |
| Base image | `python:3.11.18-slim` (multi-stage: builder + runtime) |
| Image aplikasi | `pens-web:1.0` (UID/GID `10001`) |
| Registry | `registry:3.1.1`, TLS + htpasswd bcrypt, `127.0.0.1:5000` |
| Scanner | `aquasec/trivy:0.74.0`, profil `tools`, tanpa Docker socket |
| Port aplikasi | `127.0.0.1:8088:8080` |
| Network | `app-net`, `registry-net` (bukan `internal: true`, agar port publishing bekerja) |

Network aplikasi dan registry sengaja **tidak** memakai `internal: true`. Pada revisi November 2026 cheatsheet dinyatakan bahwa Docker tidak memasang aturan publikasi port untuk container yang hanya terhubung ke network internal; isolasi tetap dijaga dengan binding ke `127.0.0.1` dan pemisahan network antara aplikasi dan registry.

---

## 8.2 Langkah Kerja dan Hasil Implementasi

### 8.2.1 Struktur Direktori dan Proteksi Awal

Direktori `secrets/` dan `registry/` dikunci `0700` sebelum ada secret apa pun, sehingga akun lain di host tidak dapat menelusuri isinya. Mode file di dalamnya diatur pada langkah berikutnya.

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep
```

<img src="../assets/bab-08/bab-08-ss-direktori-lab.png" alt="Struktur direktori dan mode 0700" width="900">

*Gambar 8.1 Struktur direktori laboratorium dan mode `0700` pada direktori rahasia.*

### 8.2.2 Dua Belas Berkas Kotak Script

Seluruh kontrol ditulis lebih dahulu sebagai kode: `.env.example`, `.gitignore`, `.dockerignore`, `app/requirements.txt`, `app/app.py`, `app/Dockerfile` (multi-stage, UID 10001), `secrets/app_secret.txt.example`, `compose.yaml` yang diperkeras, serta empat skrip otomasi (`generate-registry-assets.sh`, `scan-image.sh`, `push-registry.sh`, `verify-hardening.sh`).

### 8.2.3 Validasi Statis

```bash
chmod +x scripts/*.sh
for f in scripts/*.sh; do bash -n "$f"; done
python3 -m py_compile app/app.py
docker compose config --quiet
```

<img src="../assets/bab-08/bab-08-ss-validasi-statis.png" alt="Validasi statis skrip dan Compose" width="900">

*Gambar 8.2 Validasi sintaks empat skrip, `py_compile`, dan `docker compose config`.*

### 8.2.4 Secret, Sertifikat TLS, dan Akun Registry

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
./scripts/generate-registry-assets.sh
stat -c '%a %n' secrets secrets/app_secret.txt registry/certs/* registry/auth/*
```

Hasil: direktori `700`, `app_secret.txt` `444`, `domain.crt` `644`, `domain.key` dan `htpasswd` `444`. Sertifikat RSA 3072 berlaku 16 Desember 2026 – 16 Desember 2027 dengan SAN `DNS:localhost, IP Address:127.0.0.1`, dan `htpasswd` berisi satu entri bcrypt untuk user `labpublisher`.

<img src="../assets/bab-08/bab-08-ss-secret-sertifikat-htpasswd.png" alt="Mode file, masa berlaku sertifikat, dan hash bcrypt" width="900">

*Gambar 8.3 Mode file hasil `stat`, masa berlaku/SAN sertifikat, dan verifikasi hash bcrypt.*

File dibuat `444` — bukan `600` — karena registry berjalan tanpa capability `DAC_OVERRIDE` dan tidak dapat membaca file milik akun host; keamanan tetap dijaga oleh direktori induk `0700`.

### 8.2.5 Batas Validasi TLS pada Docker Engine

```bash
docker info --format '{{json .RegistryConfig.InsecureRegistryCIDRs}}'
```

Keluaran memuat `127.0.0.0/8`, artinya Docker Engine menganggap alamat loopback sebagai *insecure registry* dan mengabaikan galat sertifikat. Karena itu keberhasilan `docker push` ke `localhost:5000` **bukan** bukti validasi TLS; bukti sesungguhnya diperoleh dari `curl --cacert` (Gambar 8.8).

<img src="../assets/bab-08/bab-08-ss-insecure-registry-cidr.png" alt="InsecureRegistryCIDRs Docker Engine" width="900">

*Gambar 8.4 `RegistryConfig.InsecureRegistryCIDRs` pada Docker Engine laboratorium.*

### 8.2.6 Build dan Runtime yang Diperkeras

```bash
docker compose build --pull app
docker compose up -d app registry
docker compose ps
curl -fsS http://127.0.0.1:8088/ | python3 -m json.tool
```

Aplikasi dan registry berjalan; aplikasi dilaporkan `healthy` setelah healthcheck membaca secret. Respons aplikasi:

```json
{"gid": 10001, "secret_ready": true, "service": "pens-web", "status": "running", "uid": 10001}
```

<img src="../assets/bab-08/bab-08-ss-build-runtime.png" alt="Build image, status container, dan respons aplikasi" width="900">

*Gambar 8.5 Build `pens-web:1.0`, status container, dan respons JSON aplikasi (UID 10001, `secret_ready: true`).*

### 8.2.7 Negative Test Hardening

```bash
./scripts/verify-hardening.sh
docker inspect "$(docker compose ps -q app)" --format '{{json .HostConfig}}' > reports/app-hostconfig.json
docker image inspect pens-web:1.0 --format '{{json .Config}}' > reports/app-image-config.json
```

Seluruh kontrol utama lolos (13 baris `[PASS]`): proses UID 10001, penulisan rootfs ditolak, `/tmp` tmpfs dapat ditulis, `CapEff` kosong, `NoNewPrivs` aktif, seccomp mode filter, secret terbaca aplikasi tetapi tidak muncul sebagai environment, Docker socket tidak tersedia, limit memory/swap/CPU/PID aktif, health endpoint merespons, registry menolak akses anonim (401), dan klien tanpa CA gagal (exit 60).

<img src="../assets/bab-08/bab-08-ss-negative-test-hardening.png" alt="Negative test hardening dan evidence HostConfig" width="900">

*Gambar 8.6 Negative test hardening: 13 kontrol PASS dan penyimpanan evidence `HostConfig`.*

### 8.2.8 Trivy, SBOM, dan Security Gate

```bash
./scripts/scan-image.sh
cat reports/gate-status.txt reports/trivy-version.txt reports/scanned-image-id.txt
sha256sum --check reports/SHA256SUMS
```

Trivy 0.74.0 memindai arsip image (`--input`) sehingga container scanner tidak memerlukan `/var/run/docker.sock`. Gate memblokir hanya temuan HIGH/CRITICAL yang sudah tersedia perbaikannya (`--ignore-unfixed`). Hasil akhir: `gate-status.txt` berisi `PASS`, SBOM CycloneDX dan laporan lengkap tersimpan, dan seluruh checksum `OK`.

<img src="../assets/bab-08/bab-08-ss-trivy-gate.png" alt="Gate PASS, ringkasan temuan, dan checksum" width="900">

*Gambar 8.7 Security gate `PASS`, versi scanner, image ID yang dikunci, dan verifikasi checksum.*

Gate sempat dua kali `BLOCKED`; akar masalah dan remediasinya dijelaskan pada subbab 8.3.1.

### 8.2.9 Registry Privat: TLS, Push, dan Identitas Image

```bash
curl -s -o /dev/null -w 'HTTP %{http_code}\n' --cacert registry/certs/domain.crt https://localhost:5000/v2/
./scripts/push-registry.sh
```

`curl` dengan CA lab menghasilkan `HTTP 401` (TLS tervalidasi, registry meminta autentikasi), sedangkan `curl` tanpa CA menghasilkan `HTTP 000`/`exit 60` karena sertifikat ditolak. Setelah login `--password-stdin`, lima layer di-push, tag lokal dihapus, image di-pull ulang, dan ID hasil pull identik dengan ID yang dipindai. Digest tercatat `sha256:61b48bcf…01ad3f4f` (size 2203) beserta katalog dan daftar tag.

<img src="../assets/bab-08/bab-08-ss-registry-push-digest.png" alt="Uji TLS registry, push lima layer, dan digest" width="900">

*Gambar 8.8 Uji TLS registry, push lima layer, pull ulang, katalog/tag, dan digest image.*

### 8.2.10 Membuktikan Secret Tidak Tertanam

```bash
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt
grep -qF -f secrets/app_secret.txt reports/docker-history.txt && echo FAIL || echo PASS
docker run --rm -i --network none --entrypoint sh pens-web:1.0 \
  -c 'read -r s; grep -rqsF -- "$s" /app /opt /etc /usr/local && echo FAIL || echo PASS' \
  < secrets/app_secret.txt
```

Kedua pemeriksaan menghasilkan `PASS`: nilai secret tidak muncul pada history image maupun pada filesystem image. Nilai dikirim melalui stdin agar tidak terlihat pada argumen proses.

<img src="../assets/bab-08/bab-08-ss-secret-tidak-tertanam.png" alt="Pemeriksaan secret pada history dan filesystem image" width="900">

*Gambar 8.9 Pemeriksaan secret pada `docker history` dan filesystem image (keduanya PASS).*

### 8.2.11 Cleanup

```bash
docker compose --profile tools down --remove-orphans
```

Container aplikasi, registry, dan container scanner dihentikan; data registry tetap tersimpan pada volume `registry-data`, dan `reports/` tetap di host sebagai evidence.

<img src="../assets/bab-08/bab-08-ss-cleanup.png" alt="Cleanup stack dan daftar evidence" width="900">

*Gambar 8.10 Cleanup stack tanpa menghapus volume registry.*

---

## 8.3 Analisis Masalah, Risiko, dan Rekomendasi

### 8.3.1 Masalah: Gate `BLOCKED` karena Metadata Pipa di Dalam Image

**Gejala.** `scan-image.sh` melaporkan `[BLOCKED] Temuan HIGH/CRITICAL yang dapat diperbaiki terdeteksi` meskipun base image sudah ditarik ulang dan dependency sudah di-upgrade. Satu temuan yang tersisa: `CVE-2025-47273` pada `setuptools 70.3.0` → `78.1.1` dengan target `Python` tanpa path berkas.

**Diagnosis.** Penelusuran dilakukan berlapis:

1. Filesystem image diperiksa: `find / -name "setuptools-*.dist-info"` hanya menemukan `setuptools-84.2.1` di `/opt/venv` dan `/usr/local/lib`, dan `pip --version` di dalam container menunjuk `pip 26.3.1`.
2. Layer tar image dibongkar (`docker image save` → ekstrak `manifest.json` + `blobs/`) dan setiap berkas dicari yang memuat string `70.3.0`. Ditemukan dua berkas: `opt/venv/lib/python3.11/site-packages/pip/_vendor/bom.cdx.json` dan `.../pip/_vendor/vendor.txt`.
3. Keduanya adalah **SBOM bawaan pip** yang mendeklarasikan versi vendored `setuptools 70.3.0`. Trivy membaca deklarasi itu sebagai paket terpasang, sehingga versi yang sebenarnya sudah tidak ada pun tetap dilaporkan.

**Solusi.** Runtime tidak membutuhkan pip sama sekali (gunicorn dijalankan dari venv). Pada tahap builder, pip dihapus setelah dependency terpasang; pada tahap runtime, Debian di-upgrade dan `pip`, `setuptools`, `wheel`, serta bundel `ensurepip` dibuang:

```dockerfile
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir --upgrade pip setuptools wheel \
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt \
    && rm -rf /opt/venv/lib/python3.11/site-packages/pip \
              /opt/venv/lib/python3.11/site-packages/pip-*.dist-info

RUN apt-get update \
    && apt-get -y --no-install-recommends upgrade \
    && rm -rf /var/lib/apt/lists/* \
    && rm -rf /usr/local/lib/python3.11/ensurepip \
              /usr/local/lib/python3.11/site-packages/pip* \
              /usr/local/lib/python3.11/site-packages/setuptools* \
              /usr/local/lib/python3.11/site-packages/wheel*
```

Setelah build ulang (`--no-cache --pull`) dan pemindaian ulang, `gate-status.txt` berubah menjadi `PASS` dengan 0 temuan HIGH/CRITICAL yang dapat diperbaiki. Status gate **tidak** diubah manual pada titik mana pun.

### 8.3.2 Masalah Pendukung

- **Trivy gagal mengunduh database.** Container scanner memiliki `tmpfs /tmp` 64 MB sementara database Trivy sekitar 148 MB, sehingga muncul `no space left on device`. Solusi: `TMPDIR=/root/.cache` dan `TRIVY_CACHE_DIR=/root/.cache` diarahkan ke volume cache persisten.
- **`curl` tepat setelah `up -d` gagal.** Healthcheck masih `starting` sehingga muncul `Connection reset by peer`. Solusi: menunggu status `healthy` sebelum meminta endpoint, bukan menambah `sleep` tetap.

### 8.3.3 Risiko yang Menyertai Praktikum

- **Registry privat tidak otomatis terpercaya.** TLS + htpasswd hanya menjawab autentikasi; otorisasi per-repositori, audit, retensi, dan backup belum diuji. `REGISTRY_STORAGE_DELETE_ENABLED: "false"` mencegah penghapusan tidak sengaja, tetapi juga berarti pembersihan artefak harus direncanakan.
- **Gate berbasis scanner bukan jaminan.** Gate hanya membaca vulnerability yang dikenal database Trivy pada saat pemindaian. Temuan LOW/MEDIUM (puluhan pada laporan lengkap), zero-day, dan salah konfigurasi Compose tidak tercakup; karena itu `verify-hardening.sh` menguji konfigurasi efektif, bukan hanya mengandalkan scan.
- **`444` pada private key dan htpasswd** merupakan kompromi: file harus terbaca oleh registry yang berjalan tanpa `DAC_OVERRIDE`. Perlindungan bertumpu pada direktori `0700` dan pada kenyataan bahwa registry hanya mendengarkan di loopback.
- **Image `pens-web:1.0` adalah tag yang dapat dipindahkan.** Gate mengunci *image ID* pada `scanned-image-id.txt` dan `push-registry.sh` menolak push bila ID berubah; untuk produksi, promosi antar-environment sebaiknya memakai digest, bukan tag.

### 8.3.4 Rekomendasi Production-Like

1. **Tandatangani dan verifikasi artefak:** tambahkan Cosign/sigstore beserta attestation provenance; gate menerima image hanya bila signature dan provenance cocok.
2. **Registry dengan policy:** pasang admission policy (mis. Kyverno/Connaisseur) agar image tanpa signature atau dengan temuan HIGH tidak dapat dijalankan di kluster.
3. **Secret manager:** ganti secret berbasis file dengan Vault/Secrets Manager; rotasi dan audit akses wajib, bukan opsional.
4. **Scan berkala dan rebuild:** advisori baru terbit setelah rilis; jadwalkan `trivy` ulang dan rebuild base image, lalu ukur umur base image sebagai metrik program.
5. **Perketat runtime:** tambahkan AppArmor/SELinux profile, `read_only` pada seluruh service, dan network policy yang membatasi egress registry.
6. **Simpan evidence bertanda tangan:** `SHA256SUMS` hari ini hanya integritas lokal; pada pipeline nyata checksum dan laporan harus disimpan pada storage immutable.

---

## 8.4 Evaluasi dan Latihan Mandiri

**1. Mengapa root di dalam container tetap berbahaya meskipun bukan selalu root host?**

Root di container memiliki UID 0 pada namespace yang sama dengan kernel host. Bila container memakai `--privileged`, me-mount Docker socket, atau menulis ke bind mount host, UID 0 di dalam container dapat memodifikasi berkas host, memuat modul kernel, atau mengendalikan daemon. Bahkan tanpa itu, root di container dapat menulis ke seluruh filesystem container, memasang paket, dan mengubah konfigurasi aplikasi ketika dieksploitasi. Karena itu `USER` non-root, `cap_drop`, `no-new-privileges`, dan rootfs read-only diterapkan berlapis.

**2. Apa kelemahan menyimpan secret pada environment variable?**

Environment variable mudah dibaca dari dalam container (`/proc/self/environ`, `printenv`, crash dump), muncul pada `docker inspect` dan `docker compose config`, serta sering ikut tercatat pada log diagnostik. Nilainya juga diwariskan ke seluruh proses anak. Secret berbasis file pada `/run/secrets` mengurangi kebocoran metadata, meski keduanya tetap kalah dari secret manager yang memiliki audit dan rotasi.

**3. Bagaimana menentukan CVE harus segera diperbaiki atau dapat ditoleransi sementara?**

Triase mempertimbangkan: apakah komponen benar-benar dipakai dan terjangkau dari input penyerang, apakah jalur rentan dapat dicapai (mis. `setuptools` di image yang tidak menjalankan pip tidak dapat dieksploitasi lewat build), ketersediaan perbaikan, ada tidaknya compensating control (rootfs read-only, non-root, tanpa jaringan keluar), serta eksposur layanan. Keputusan toleransi harus tercatat sebagai exception dengan owner, alasan, dan tanggal kedaluwarsa.

**4. Apa perbedaan registry privat biasa dan registry dengan policy scanning gate?**

Registry privat biasa hanya menyimpan dan mendistribusikan image; ia tidak menghalangi image rentan masuk. Registry dengan policy gate menolak push atau menolak pull/deploy berdasarkan hasil pemindaian, signature, dan provenance, sehingga artefak buruk tidak dapat menyebar. Gate pada praktikum ini diterapkan di sisi klien (`scan-image.sh` + `push-registry.sh`), bukan di registry; pada produksi kontrol serupa harus ditegakkan di sisi registry/admission agar tidak dapat dilewati.

**5. Mengapa Docker socket setara dengan akses administratif ke Docker host?**

Docker daemon berjalan sebagai root. Siapa pun yang dapat mengirim permintaan ke `/var/run/docker.sock` dapat membuat container dengan `--privileged`, me-mount `/` host, atau menjalankan image arbitrer, sehingga efektif memegang kendali host. Karena itu container scanner pada praktikum ini sengaja tidak diberi socket dan memindai arsip image (`--input`) sebagai gantinya.

---

## 8.5 Kesimpulan

Rantai pasok Bab 8 berjalan end-to-end: image dibangun multi-stage dengan UID 10001, dijalankan dengan rootfs read-only, `cap_drop: ALL`, `no-new-privileges`, dan batas memory/CPU/PID; 13 kontrol runtime terbukti lewat negative test; Trivy memindai vulnerability, secret, konfigurasi, dan menghasilkan SBOM; gate menolak promosi sampai remediasi dilakukan; dan registry TLS + htpasswd menerima push, lalu melayani pull dengan identitas image identik.

Nilai terbesar praktikum ini ada pada dua kegagalan yang terdokumentasi. Gate `BLOCKED` bukan karena CVE nyata pada runtime, melainkan karena SBOM bawaan `pip` mendeklarasikan `setuptools 70.3.0`; temuan itu hanya dapat dijelaskan dengan membongkar layer image, dan diselesaikan dengan menghapus tooling yang tidak dibutuhkan runtime. Kedua, Trivy sempat gagal total karena `tmpfs` 64 MB, yang menunjukkan bahwa batas resource yang baik pun dapat menggagalkan tooling keamanan bila tidak diukur. Keduanya memperkuat kesimpulan bahwa kriteria `PASS` harus mengukur konfigurasi efektif dan dapat diuji ulang, bukan sekadar kumpulan flag.

---

## 8.6 Referensi

1. Ferry Astika Saputra, "Bab 8 — Docker Security: Hardening, Secrets, Trivy, dan Private Registry," repository DevSecOps PENS, beserta `cheatsheets/bab-08-cs.md` (revisi November 2026).
2. NIST SP 800-190, *Application Container Security Guide*.
3. NIST SP 800-218, *Secure Software Development Framework (SSDF) 1.1*.
4. OWASP, *Docker Security Cheat Sheet*.
5. Aqua Security, *Trivy Documentation* — image, config, secret scanning, dan SBOM CycloneDX.
6. Docker Documentation, *Docker secrets*, *Registry configuration*, dan *Insecure registries*.
