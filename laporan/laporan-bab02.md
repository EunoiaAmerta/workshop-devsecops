# BAB II: KONSEP CONTAINER DAN INSTALASI DOCKER

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Anugrah Tri Putra (NRP. 3124600013)
**Program Studi:** D4 Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 2.1 Tujuan dan Lingkungan Kerja

Praktikum Bab 2 membahas konsep container sebagai isolasi userspace di atas kernel host, arsitektur Docker (daemon, containerd, runc), serta pengujian lifecycle container: menarik image, menjalankan container, memeriksa log, membuat image kustom, dan membersihkan resource. Container dijalankan pada host Ubuntu 24.04 laboratorium.

| Komponen | Keterangan |
| --- | --- |
| Sistem operasi | Ubuntu 24.04 LTS |
| Pengguna eksekusi | `student` (non-root, grup `docker`) |
| Docker Engine | terpasang pada host laboratorium |
| Docker Compose | plugin tersedia |
| Image uji | `hello-world`, `nginx:1.26`, `ubuntu:22.04` |

Keanggotaan grup `docker` memungkinkan perintah Docker dijalankan tanpa `sudo`, tetapi secara efektif memberikan kewenangan setara root melalui Docker socket. Status ini dicatat sebagai bagian dari baseline keamanan, bukan sebagai bukti penerapan least privilege.

---

## 2.2 Langkah Kerja dan Hasil Implementasi

### 2.2.1 Verifikasi Instalasi Docker Engine

Verifikasi dilakukan untuk memastikan client dan daemon saling terhubung serta mencatat versi runtime. Perintah `docker version` menampilkan informasi Client dan Server, termasuk versi containerd, runc, dan docker-init di sisi server. Docker Compose tersedia sebagai plugin.

```bash
docker version
docker compose version
```

### 2.2.2 Menjalankan Container Hello-World

Container `hello-world` dijalankan untuk membuktikan seluruh jalur registry → pull → run → exit bekerja. Container ini menampilkan pesan verifikasi lalu langsung berhenti karena prosesnya selesai.

```bash
docker run hello-world
docker ps -a
```

Hasil `docker ps -a` menunjukkan container `hello-world` berstatus `Exited (0)`, kode keluar yang menandakan proses selesai normal.

### 2.2.3 Menarik Image Nginx

Image `nginx:1.26` ditarik dari registry. Tag versi spesifik dipilih agar base image tidak berubah tanpa kendali — berbeda dengan tag `latest` yang merupakan pointer yang dapat dipindahkan.

```bash
docker pull nginx:1.26
```

### 2.2.3b Menjalankan Stack Image Kustom

Sebelum container dijalankan ulang, image kustom `pens-web:1.0` dibangun dari `nginx:1.26-alpine` dengan tambahan `index.html`. Pengujian pertama gagal karena port host `9090` sudah dipakai proses lain pada host; detail diagnosisnya ada pada subbab 2.4.

```bash
docker build -t pens-web:1.0 .
docker run -d --name pens-app -p 9091:80 pens-web:1.0
docker ps
```

<img src="../assets/bab-02/bab-02-ss-docker-compose-ps.png" alt="docker ps container berjalan" width="800">

*Gambar 2.1 Daftar container aktif setelah image kustom dijalankan pada port alternatif.*

### 2.2.4 Menjalankan Container Nginx dan Verifikasi Log

Container dijalankan dalam mode detached dengan nama `web-public` dan pemetaan port host ke port container. Log container diperiksa untuk memastikan proses utama berjalan dan worker Nginx dimulai.

```bash
docker run -d --name web-public -p 18081:80 nginx:1.26
docker logs --tail 12 web-public
curl -i http://127.0.0.1:18081/
```

<img src="../assets/bab-02/bab-02-ss-curl-app.png" alt="Verifikasi curl container Nginx" width="800">

*Gambar 2.2 Verifikasi respons HTTP dari container Nginx yang dipublikasikan.*

<img src="../assets/bab-02/bab-02-ss-container-log.png" alt="Log startup Nginx" width="800">

*Gambar 2.3 Log startup Nginx sebagai bukti proses utama dan worker berjalan.*

### 2.2.5 Eksplorasi Container Ubuntu

Untuk menunjukkan bahwa container dapat menjalankan distribusi berbeda dari host, dijalankan container `ubuntu:22.04` dan diperiksa isi `/etc/os-release`. Container memakai `--rm` sehingga otomatis dihapus setelah perintah selesai.

```bash
docker run --rm --name ubuntu-test ubuntu:22.04 bash -c 'cat /etc/os-release | head -n 3; uname -m'
```

Hasilnya menunjukkan Ubuntu 22.04 di dalam container, meskipun host menjalankan Ubuntu 24.04. Perbedaan ini dimungkinkan karena container berbagi kernel host, bukan menjalankan kernel sendiri.

### 2.2.6 Cleanup

Container uji dihapus. Penghapusan container juga menghapus writable layer, sehingga perubahan yang hanya disimpan di dalam container hilang.

```bash
docker rm -f web-public
docker ps -a
```

---

## 2.3 Matriks Verifikasi

| Kriteria | Hasil |
| --- | --- |
| `docker version` menampilkan Client dan Server | PASS |
| Container `hello-world` berjalan dan berakhir `Exited (0)` | PASS |
| Container Nginx berjalan dengan port terpublikasi | PASS |
| Log startup Nginx terbaca | PASS |
| Container Ubuntu menjalankan distro berbeda di atas kernel host | PASS |
| Cleanup container uji | PASS |

---

## 2.4 Analisis Hasil

Pada percobaan pertama, container `pens-app` gagal dijalankan dengan pesan `failed to bind host port 0.0.0.0:9090/tcp: address already in use`. Diagnosis dilakukan berurutan: `docker ps` dipakai untuk memastikan tidak ada container aktif yang memakai port tersebut, lalu `sudo ss -tulpn | grep 9090` dipakai untuk memeriksa pemakai port pada level host. Hasilnya port `9090` dipegang proses `prometheus` (PID 1327) yang berjalan native di host. Solusi yang diterapkan adalah memetakan port host ke `9091:80` sehingga layanan Prometheus tidak terganggu. Kasus ini menunjukkan bahwa pemeriksaan konflik port tidak boleh berhenti pada `docker ps`: port host adalah ruang bersama antara container dan proses native.

Docker Engine pada host laboratorium sudah terpasang sehingga fokus praktikum adalah verifikasi dan pengujian lifecycle, bukan instalasi. Container `hello-world` membuktikan jalur penuh dari registry hingga eksekusi; status `Exited (0)` adalah perilaku normal untuk container yang proses utamanya selesai, dan bukan indikasi kegagalan.

Pemetaan port `-p` mempublikasikan port ke seluruh antarmuka host secara default. Untuk prinsip least exposure, pemetaan sebaiknya dibatasi ke loopback, misalnya `-p 127.0.0.1:8080:80`, atau layanan dipublikasikan melalui reverse proxy yang memang dirancang untuk itu. Pada lingkungan produksi, port publik harus melalui firewall dan TLS.

Container berbagi kernel host: distribusi di dalam container (Ubuntu 22.04) dapat berbeda dari host (Ubuntu 24.04) karena yang diisolasi adalah userspace, bukan kernel. Konsekuensi keamanannya, isolasi container lebih lemah daripada mesin virtual; pada lingkungan multi-tenant yang menuntut isolasi kuat, VM tetap diperlukan.

Data yang ditulis di dalam container bersifat sementara dan hilang bersama writable layer saat container dihapus. Untuk data persisten, volume atau bind mount harus digunakan, dan persistensi tersebut tetap bukan pengganti backup.

---

## 2.5 Evaluasi dan Latihan Mandiri

**1. Mengapa penggunaan tag `latest` tidak dianjurkan untuk deployment yang harus reproducible?**

Tag `latest` adalah pointer yang dapat dipindahkan. Image yang ditarik hari ini dapat berbeda dari image yang ditarik minggu depan meskipun perintahnya sama. Akibatnya, build dan deployment tidak reproducible, dependensi dapat berubah, dan perilaku aplikasi antarlingkungan tidak konsisten. Untuk deployment, gunakan tag versi spesifik atau, lebih kuat lagi, digest image (`image@sha256:...`) yang bersifat immutable. Pinning harus tetap disertai proses pembaruan berkala agar patch keamanan tidak tertinggal.

**2. Jelaskan peran `containerd` dan `runc` dalam arsitektur Docker.**

`containerd` adalah high-level runtime daemon yang mengelola lifecycle container: menarik dan menyimpan image, menyiapkan snapshot filesystem, mengelola network dasar, serta memantau proses. `runc` adalah low-level runtime yang mengimplementasikan OCI Runtime Specification. `runc` berinteraksi langsung dengan kernel untuk membuat namespace, menerapkan cgroup, dan menjalankan proses container; setelah proses terbentuk, `runc` keluar. Docker daemon mendelegasikan pekerjaan ke containerd, dan containerd memanggil runc untuk setiap container.

**3. Apa konsekuensi keamanan dari memasukkan user ke group `docker`?**

Anggota grup `docker` dapat mengakses Docker socket, yang pada praktiknya setara dengan akses root tanpa password. Pengguna tersebut dapat menjalankan container privileged, memasang direktori host seperti `/` ke dalam container, atau mengubah konfigurasi daemon. Jika akun atau proses pengguna tersebut dikompromikan, penyerang dapat memperoleh kendali atas host. Karena itu, keanggotaan grup harus dibatasi, diaudit, dan bila memungkinkan diganti dengan rootless Docker atau mekanisme akses yang lebih terbatas.

**4. Kapan sebaiknya memilih VM daripada container?**

VM lebih tepat ketika dibutuhkan isolasi keamanan yang lebih kuat, misalnya pada lingkungan multi-tenant yang tidak boleh berbagi kernel. VM juga diperlukan jika aplikasi membutuhkan sistem operasi atau kernel berbeda dari host, driver perangkat khusus, atau konfigurasi hardware tertentu. Untuk aplikasi legacy yang tidak dapat dipindahkan ke container, VM tetap menjadi pilihan. Sebaliknya, container lebih sesuai untuk layanan stateless, pengujian cepat, CI/CD, dan deployment dengan kepadatan tinggi.

---

## 2.6 Kesimpulan

Praktikum Bab 2 berhasil memverifikasi Docker Engine dan plugin Compose pada host laboratorium. Container `hello-world` membuktikan jalur registry-pull-run bekerja, container Nginx dijalankan dengan pemetaan port dan log-nya diperiksa, dan container Ubuntu menunjukkan isolasi userspace di atas kernel host. Risiko yang dicatat meliputi publikasi port ke seluruh antarmuka dan akses Docker socket yang setara root; keduanya dikelola dengan pembatasan loopback dan pencatatan pada baseline keamanan.

---

## 2.7 Referensi

1. Ferry Astika Saputra, "Bab 2 — Konsep Container dan Instalasi Docker," repository DevSecOps PENS, `bab-02.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-02.md
2. Docker Inc., *Docker Engine Overview* dan *Docker CLI Reference*.
3. Open Container Initiative, *OCI Image Specification* dan *OCI Runtime Specification*.
4. Linux Foundation, *Linux Namespaces* dan *cgroup v2 Documentation*.
