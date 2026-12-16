# BAB IV: NGINX, APACHE, FLASK, DAN TLS DENGAN DOCKER COMPOSE

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Anugrah Tri Putra (NRP. 3124600013)
**Program Studi:** D4 Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 4.1 Tujuan dan Lingkungan Kerja

Praktikum Bab 4 membangun arsitektur dua lapis: Nginx sebagai reverse proxy yang menangani TLS, dan dua backend berbeda — Apache sebagai penyaji berkas statis serta Flask (Gunicorn) sebagai penyaji API. Tujuannya bukan sekadar membuat situs dapat diakses melalui HTTPS, tetapi menunjukkan bahwa backend di balik proxy kehilangan informasi tentang request asli, sehingga header `X-Forwarded-Proto` harus diteruskan secara eksplisit.

| Komponen | Keterangan |
| --- | --- |
| Sistem operasi | Ubuntu 24.04 LTS |
| Pengguna eksekusi | `student` (non-root, grup `docker`) |
| Service | `proxy` (Nginx), `apache-web`, `flask-app` |
| Network | `web-net` (internal) |
| Port host | `8080` (HTTP), `8443` (HTTPS) |
| Sertifikat | self-signed `openssl req -x509` |
| Direktori kerja | `~/docker-lab/bab-4` |

Backend `apache-web` dan `flask-app` tidak mempublikasikan port ke host. Hanya `proxy` yang mengekspos port, sehingga seluruh trafik dari host maupun jaringan luar wajib melewati Nginx.

---

## 4.2 Langkah Kerja dan Hasil Implementasi

### 4.2.1 Struktur Proyek dan Sertifikat

```bash
mkdir -p ~/docker-lab/bab-4/{nginx/conf,certs,app,html}
cd ~/docker-lab/bab-4
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/lab.key -out certs/lab.crt \
  -subj "/CN=lab.local"
chmod 600 certs/lab.key
```

Sertifikat dibuat mandiri karena laboratorium tidak memiliki domain publik. Konsekuensinya, klien akan menerima peringatan *untrusted certificate*; pada pengujian digunakan `curl -k`.

### 4.2.2 Konfigurasi Compose

```yaml
services:
  proxy:
    image: nginx:alpine
    ports:
      - "8080:80"
      - "8443:443"
    volumes:
      - ./nginx/conf:/etc/nginx/conf.d:ro
      - ./certs:/etc/nginx/certs:ro
    networks: [web-net]
    depends_on: [apache-web, flask-app]

  apache-web:
    image: httpd:2.4-alpine
    volumes:
      - ./html:/usr/local/apache2/htdocs:ro
    networks: [web-net]

  flask-app:
    build: ./app
    networks: [web-net]

networks:
  web-net:
    driver: bridge
```

### 4.2.3 Konfigurasi Reverse Proxy

```nginx
server {
    listen 80;
    server_name _;
    return 301 https://$host:8443$request_uri;
}

server {
    listen 443 ssl;
    ssl_certificate     /etc/nginx/certs/lab.crt;
    ssl_certificate_key /etc/nginx/certs/lab.key;

    location /static/ {
        proxy_pass http://apache-web/;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api/ {
        proxy_pass http://flask-app:5000/;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

`proxy_set_header X-Forwarded-Proto $scheme` adalah bagian yang paling menentukan: tanpa header ini, backend hanya melihat koneksi HTTP biasa dari Nginx dan tidak tahu bahwa klien sebenarnya memakai HTTPS.

### 4.2.4 Menjalankan Stack dan Memeriksa Status

```bash
docker compose up -d --build
docker compose ps
```

<img src="../assets/bab-04/bab-04-ss-docker-compose-ps.png" alt="docker compose ps tiga service" width="800">

*Gambar 4.1 Status service `proxy`, `apache-web`, dan `flask-app`.*

### 4.2.5 Verifikasi HTTPS, Konten Statis, dan API

```bash
curl -k -i https://localhost:8443/
curl -k https://localhost:8443/static/index.html
curl -k https://localhost:8443/api/
```

<img src="../assets/bab-04/bab-04-ss-curl-https.png" alt="Verifikasi HTTPS dan konten statis" width="800">

*Gambar 4.2 Verifikasi terminasi TLS dan penyajian konten statis melalui proxy.*

<img src="../assets/bab-04/bab-04-ss-curl-api-forwarded.png" alt="Respons API dengan forwarded_proto" width="800">

*Gambar 4.3 Respons API Flask yang menampilkan nilai `forwarded_proto`.*

### 4.2.6 Bukti Log Proxy

```bash
docker compose logs --tail 25 proxy
```

<img src="../assets/bab-04/bab-04-ss-compose-logs.png" alt="Log Nginx proxy" width="800">

*Gambar 4.4 Log Nginx yang mencatat request masuk beserta status dan upstream.*

---

## 4.3 Analisis Masalah, Risiko, dan Rekomendasi

### 4.3.1 Masalah: Backend Tidak Mengetahui Protokol Asli

**Gejala.** Backend Flask menerima request melalui Nginx, tetapi menganggapnya sebagai HTTP biasa karena koneksi Nginx ke `flask-app:5000` memang berjalan tanpa TLS. Pada aplikasi nyata, kondisi ini memicu *infinite redirect loop* (backend mengalihkan ke HTTPS terus-menerus) atau URL yang salah pada payload respons.

**Diagnosis dan solusi.**

1. `nginx/conf/default.conf` diperiksa dan ditemukan hanya meneruskan `Host` serta `X-Forwarded-For`, tanpa informasi skema.
2. Ditambahkan `proxy_set_header X-Forwarded-Proto $scheme;` pada kedua blok `location`.
3. `app/app.py` disesuaikan untuk membaca `request.headers.get("X-Forwarded-Proto")` dan mengembalikannya pada JSON respons.
4. `curl -k https://localhost:8443/api/` mengembalikan `"forwarded_proto": "https"`, membuktikan header sampai ke backend dengan benar.

### 4.3.2 Risiko Keamanan dan Operasional

- **Private key pada bind mount:** `certs/lab.key` tersimpan di filesystem host. Siapa pun dengan akses baca ke direktori tersebut dapat mencuri kunci, dan risiko bertambah bila direktori ikut ter-commit ke repositori.
- **Self-signed certificate:** tidak ada rantai kepercayaan; klien menampilkan peringatan dan pengguna terbiasa mengabaikannya — kebiasaan yang berbahaya di lingkungan nyata.
- **Trafik internal tanpa enkripsi:** dengan TLS termination di Nginx, segmen Nginx→backend berjalan sebagai HTTP polos di `web-net`. Container lain yang terkompromi pada network yang sama dapat menyadap trafik tersebut.
- **Port terbuka ke semua antarmuka:** `8080:80` dan `8443:443` tanpa prefiks `127.0.0.1` membuat proxy dapat dijangkau dari jaringan luar host.

### 4.3.3 Rekomendasi Production-Like

1. **Secret management:** ganti bind mount kunci dengan Docker Secrets, Vault, atau secret manager cloud agar kunci tidak berada sebagai berkas biasa di host.
2. **Sertifikat dari CA tepercaya:** gunakan Let's Encrypt atau cert-manager (Kubernetes) sehingga klien tidak perlu `-k`.
3. **End-to-end TLS / mTLS:** pertahankan enkripsi hingga backend, atau gunakan service mesh (Istio/Linkerd) untuk mTLS antar-container.
4. **Least privilege dan resource limit:** hapus port backend yang tidak perlu, batasi publikasi ke loopback, dan tetapkan limit CPU/memori per container.
5. **Security header:** tambahkan `X-Frame-Options`, `Content-Security-Policy`, dan `Strict-Transport-Security` pada respons proxy.

---

## 4.4 Evaluasi dan Latihan Mandiri

**1. Mengapa reverse proxy tidak seharusnya menjalankan semua logic aplikasi?**

- **Melanggar Single Responsibility Principle:** mencampur routing/TLS dengan logika bisnis membuat konfigurasi sulit dipelihara.
- **Degradasi performa:** pemrosesan logika aplikasi yang intensif CPU akan mengurangi kapasitas proxy dalam menangani request masuk secara bersamaan.
- **Skala terpisah:** proxy dan aplikasi memiliki pola scaling berbeda; menggabungkannya memaksa keduanya diskalakan bersama.

**2. Apa perbedaan TLS termination dan end-to-end TLS?**

- **TLS termination:** enkripsi berakhir di Nginx. Trafik Nginx→backend dikirim sebagai HTTP polos pada network internal. Lebih sederhana dan hemat CPU backend, tetapi rentan terhadap *insider threat* dan penyadapan di segmen internal.
- **End-to-end TLS:** enkripsi dipertahankan hingga backend, baik melalui pass-through (stream proxy) maupun re-encryption. Data tetap terenkripsi sepanjang jalur, dengan biaya komputasi dan kompleksitas sertifikat yang lebih tinggi.

**3. Bagaimana cara mengisolasi backend agar tidak langsung diakses dari host?**

- Hapus blok `ports:` pada `apache-web` dan `flask-app`; keduanya hanya terhubung ke `web-net`.
- Hanya service proxy yang mendefinisikan publikasi port, sehingga semua akses wajib melewati Nginx (yang juga menjadi titik penerapan rate limit dan TLS).

**4. Apa konsekuensi menyimpan private key TLS di bind mount?**

- **Akses filesystem host:** siapa pun yang dapat membaca direktori `./certs` dapat mencuri `lab.key`.
- **Kebocoran melalui repositori:** tanpa `.gitignore`, kunci dapat ter-commit dan terekspos publik; kunci yang bocor harus dianggap kompromi dan segera dirotasi.
- **Ketergantungan pada permission OS:** keamanan kunci bergantung penuh pada `chmod`/kepemilikan berkas di host, bukan pada kontrol container.

**5. Bandingkan log Nginx dan log Apache dari sisi format dan kegunaan debugging.**

| Parameter | Nginx (`access.log`) | Apache (`access.log` / `error.log`) |
| --- | --- | --- |
| Format standar | Combined Log Format atau custom JSON; fokus pada upstream latency, status, IP klien, forwarded header | Common/Combined Log Format; `error.log` mencatat level modul, thread, dan PID |
| Kegunaan debugging | Sangat efektif untuk melacak alur routing, redirect 301/200, dan kesehatan koneksi ke upstream | Sangat efektif untuk mendiagnosis kesalahan internal web server, kegagalan pemrosesan berkas statis, dan masalah konfigurasi modul |

---

## 4.5 Kesimpulan

Praktikum Bab 4 berhasil membangun arsitektur reverse proxy dengan terminasi TLS, dua backend terisolasi, dan forwarding informasi protokol. Temuan utama adalah bahwa proxy memutus rantai informasi klien: tanpa `X-Forwarded-Proto`, backend tidak dapat membedakan HTTP dan HTTPS, yang pada aplikasi produksi berujung pada redirect loop. Isolasi backend terbukti berjalan — hanya proxy yang terekspos ke host. Risiko yang tersisa, yaitu private key pada bind mount, sertifikat self-signed, dan trafik internal tanpa enkripsi, sudah dipetakan beserta rekomendasi perbaikannya.

---

## 4.6 Referensi

1. Ferry Astika Saputra, "Bab 4 — Nginx, Apache, Flask, dan TLS dengan Docker Compose," repository DevSecOps PENS.
2. Nginx Documentation, *Reverse Proxy* dan *SSL/TLS Termination*.
3. OWASP, *Transport Layer Security Cheat Sheet*.
