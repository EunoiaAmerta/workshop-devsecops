# BAB I: FONDASI TEORETIS DAN KERANGKA KERJA DEVSECOPS

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Anugrah Tri Putra (NRP. 3124600013)
**Program Studi:** D4 Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 1.1 Tujuan dan Lingkungan Kerja

Praktikum Bab 1 menetapkan baseline laboratorium: direktori kerja tunggal yang memisahkan artefak menurut fungsi, rekaman versi seluruh komponen, identifikasi mekanisme keamanan host, serta pengujian isolasi awal. Rekaman versi diperlukan karena hasil scan dan perilaku tool dapat berubah antarversi, sehingga seluruh eksperimen pada bab berikutnya harus dapat ditelusuri ke kondisi lingkungan yang terdokumentasi.

| Komponen | Hasil identifikasi |
| --- | --- |
| Sistem operasi | Ubuntu 24.04 LTS |
| Pengguna eksekusi | `student` (non-root) |
| Direktori kerja | `~/devsecops-lab` |
| Docker Engine | 29.5.2 (client dan server) |
| Docker Compose | v5.1.4 |
| Git | 2.54.0 |
| OpenSSL | 3.6.3 |
| cURL | 8.20.0 |
| SecurityOptions | `seccomp,profile=builtin`, `cgroups` |

---

## 1.2 Langkah Kerja dan Hasil Implementasi

### 1.2.1 Menetapkan Baseline Laboratorium

Direktori kerja tunggal `devsecops-lab/` dibuat dengan subdirektori yang dipisahkan menurut fungsi: `app/` untuk kode aplikasi, `policy/` untuk kebijakan keamanan, `reports/` untuk hasil pengujian, `sbom/` untuk inventaris komponen, dan `keys/` untuk material kriptografi.

```bash
mkdir -p ~/devsecops-lab/{app,policy,reports,sbom,keys}
cd ~/devsecops-lab
```

<img src="../assets/bab-01/bab-01-ss-baseline-docker-version.png" alt="Baseline dan docker version" width="800">

*Gambar 1.1 Pembuatan struktur direktori baseline dan verifikasi versi Docker.*

### 1.2.2 Mencatat Versi Perangkat

Versi setiap komponen dicatat agar hasil scan, build, dan pengujian dapat direproduksi.

```bash
docker version
docker compose version
git --version
openssl version
curl --version
```

<img src="../assets/bab-01/bab-01-ss-compose-git-openssl.png" alt="Versi compose, git, openssl" width="800">

*Gambar 1.2 Versi Docker Compose, Git, dan OpenSSL pada lingkungan praktikum.*

### 1.2.3 Pemeriksaan Mekanisme Keamanan Host

Mekanisme keamanan yang tersedia pada daemon diperiksa melalui `docker info`. Hasilnya menunjukkan seccomp dengan profil `builtin` dan pengelolaan cgroups aktif. Informasi ini menegaskan bahwa container tidak memiliki batas keamanan setara mesin virtual: container berbagi kernel host dan bergantung pada namespace, cgroup, capability, serta profil MAC untuk membatasi perilaku proses.

```bash
docker info --format '{{json .SecurityOptions}}'
```

Hasil: `["name=seccomp,profile=builtin","name=cgroups"]`.

<img src="../assets/bab-01/bab-01-ss-curl-docker-info.png" alt="curl dan docker info security options" width="800">

*Gambar 1.3 Versi cURL dan SecurityOptions yang terdeteksi Docker daemon.*

---

## 1.3 Analisis Hasil

Seluruh pemeriksaan baseline berhasil dijalankan. Docker Engine dan Compose tersedia, sehingga eksperimen container pada bab berikutnya dapat dilakukan pada host yang sama. Versi Git, OpenSSL, dan cURL juga tercatat, sehingga hasil pengujian dapat direproduksi dan perbedaan perilaku antarversi dapat ditelusuri.

Hasil `SecurityOptions` menunjukkan seccomp dan cgroups aktif. Informasi ini hanya membuktikan bahwa mekanisme tersebut tersedia pada host/daemon; hasil tersebut bukan bukti bahwa setiap container telah diperkeras. Hardening tetap harus diverifikasi per container melalui pengguna non-root, capability yang dihapus, filesystem read-only, batas resource, segmentasi jaringan, dan profil keamanan yang benar-benar diterapkan.

---

## 1.4 Evaluasi dan Latihan Mandiri

**1. Mengapa DevSecOps tidak dapat direduksi menjadi penambahan scanner pada pipeline?**

DevSecOps tidak dapat disederhanakan sekadar sebagai penambahan alat pemindai (*scanner*) karena DevSecOps merupakan **sistem sosio-teknis** yang melibatkan perubahan budaya, proses, arsitektur, dan tata kelola risiko:

- **Persoalan Budaya dan Peran:** Menambahkan *scanner* tanpa mengubah pola pikir dan indikator keberhasilan hanya akan menimbulkan konflik. Jika pengembang hanya dinilai berdasarkan kecepatan rilis fitur, hasil pemindaian *security* akan dianggap sebagai beban atau diabaikan.
- **Kebutuhan Context & Decision Making:** Alat *scanner* hanya menghasilkan temuan mentah, tetapi tidak bisa mengambil keputusan. Keberhasilan DevSecOps bergantung pada penetapan *security gate*, mekanisme *waiver* berbasis risiko, kriteria kegagalan *pipeline*, dan pembagian peran (*RACI model*) yang jelas.
- **Cakupan Lifecycle yang Luas:** Keamanan mencakup tahap desain (*threat modeling*), pengelolaan rahasia (*secrets management*), arsitektur platform, hardening jaringan/kontainer, hingga deteksi *runtime*. *Scanner* CI/CD hanyalah sebagian kecil dari keseluruhan jalur pengujian tersebut.

**2. Evidence apa yang membedakan klaim kontrol dari kontrol yang benar-benar terverifikasi?**

Klaim kontrol adalah pernyataan bahwa suatu aturan keamanan telah diterapkan, sedangkan **kontrol yang terverifikasi** dibuktikan melalui *evidence* (bukti) yang memenuhi prinsip **Evidence as Product**:

- **Format Terstruktur & Otomatis (Machine-Readable):** *Evidence* yang terverifikasi berbentuk data terstruktur yang dapat diproses otomatis oleh mesin maupun manusia (seperti laporan **SARIF**, **JUnit XML**, **CycloneDX/SPDX SBOM**, *attestations*, dan evaluasi *policy*). Screenshot atau klaim lisan tidak memadai karena sulit diproses ulang dan rawan dimanipulasi.
- **Keterlacakan Penuh (Traceability):** Bukti jaminan yang valid dapat ditelusuri secara pasti (*traceable*) ke *commit ID*, *pipeline run*, *image digest*, cap waktu, versi *tool*, konfigurasi aturan (*rule set*), serta identitas penerbit (*digital signature* dan *provenance*).
- **Transparansi Keputusan:** Jika terdapat pengecualian, *evidence* harus mencakup rekaman *waiver* yang sah, lengkap dengan pemilik risiko (*risk owner*) dan tanggal kadaluarsanya.

**3. Bagaimana shared responsibility mempengaruhi ownership risiko dan tindak lanjut temuan?**

Prinsip *shared responsibility* (tanggung jawab bersama) **bukan berarti semua orang melakukan semua pekerjaan keamanan secara tumpang tindih**, melainkan membagi akuntabilitas secara jelas sesuai dengan konteks peran masing-masing:

- **Ownership Risiko:** *Product Owner* dan *Risk Owner* memegang kendali atas penetapan batas toleransi risiko bisnis serta persetujuan *waiver*. Tim *Security Engineer* tidak lagi menjadi "penjaga pintu" (*gatekeeper*) tunggal, melainkan bertindak sebagai penyedia *guardrail*, *rule*, intelijen, dan penilai jaminan (*assurance*).
- **Tindak Lanjut Temuan:**
  - **Pengembang (Developer):** Mengintegrasikan *secure coding* dan bertanggung jawab langsung memperbaiki temuan (*remediation*) pada level kode atau dependensi.
  - **Platform & Operations Engineer:** Bertanggung jawab atas keamanan jalur *build*, *hardening* infrastruktur, penyediaan *golden path*, serta deteksi *runtime*.
- **Kejelasan Alur Eskalasi:** Dengan kepemilikan yang terdefinisi (misalnya melalui matriks RACI dan peran *Security Champion*), temuan *vulnerability* memiliki penanggung jawab (*owner*) yang spesifik sehingga tidak berhenti menjadi area abu-abu atau menyebabkan kebuntuan (*bottleneck*) saat rilis.

---

## 1.5 Kesimpulan

Praktikum Bab 1 berhasil menetapkan baseline laboratorium: struktur direktori `app`, `policy`, `reports`, `sbom`, dan `keys` tersedia, versi Docker Engine, Compose, Git, OpenSSL, dan cURL tercatat, serta mekanisme keamanan host teridentifikasi melalui `SecurityOptions`. Baseline ini menjadi kondisi acuan yang terdokumentasi sehingga eksperimen pada bab berikutnya dapat dijalankan secara konsisten, dapat direproduksi, dan dapat dipertanggungjawabkan.

---

## 1.6 Referensi

1. Ferry Astika Saputra, "Bab 1 — Fondasi Teoretis dan Kerangka Kerja DevSecOps," repository DevSecOps PENS, `bab-01.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-01.md
2. NIST SP 800-218, *Secure Software Development Framework (SSDF) Version 1.1*.
3. OWASP, *DevSecOps Guideline*.
4. OpenSSF, *SLSA — Supply-chain Levels for Software Artifacts*.
