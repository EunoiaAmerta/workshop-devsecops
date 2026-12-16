# BAB VII: MONITORING RESOURCE DENGAN PROMETHEUS, CADVISOR, NODE EXPORTER, DAN GRAFANA

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Anugrah Tri Putra (NRP. 3124600013)
**Program Studi:** D4 Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 7.1 Tujuan dan Konsep Praktikum

Praktikum Bab 7 membangun observability berbasis time-series. Node Exporter mengekspos metrik host (CPU, memori, filesystem, jaringan), cAdvisor mengekspos metrik container, Prometheus melakukan scrape setiap 15 detik dan menyimpan sampel, lalu Grafana memvisualisasikan data melalui dashboard yang di-provision otomatis. Monitoring memberi gambaran kuantitatif kondisi sistem, sedangkan logging Bab 6 menyimpan detail peristiwa — keduanya saling melengkapi.

```text
Node Exporter (metrik host) ─┐
cAdvisor      (metrik container) ─┴─▶ Prometheus (scrape 15s, PromQL, recording & alert rules)
                                              │
                                              ▼
                                         Grafana (panel dashboard)
```

| Komponen | Image / fungsi |
| --- | --- |
| Prometheus | `prom/prometheus:v3.14.0` — time-series database dan rule engine |
| Grafana | `grafana/grafana:13.1.4` — panel visualisasi |
| Node Exporter | `prom/node-exporter:v1.12.1` — metrik host |
| cAdvisor | `ghcr.io/google/cadvisor:v0.60.5` — metrik container |
| Host | Ubuntu 24.04.3 LTS, Docker Engine 29.x, direktori `~/docker-lab/bab-7` |
| Port | `127.0.0.1:9090` (Prometheus), `127.0.0.1:3000` (Grafana) |
| Network | `bab7-monitoring-net` |
| Volume | `bab-7_prom-data`, `bab-7_grafana-data` |

Kedua port dipublikasikan hanya ke loopback. Endpoint exporter (`9100`, `8080`) tidak dipublikasikan ke host sama sekali — Prometheus menjangkaunya melalui DNS service internal network Compose.

---

## 7.2 Tahapan Pembuatan Berkas dan Fungsinya

### 7.2.1 Struktur Direktori

```bash
mkdir -p ~/docker-lab/bab-7/{prometheus/rules,prometheus/tests,grafana/provisioning/datasources,grafana/provisioning/dashboards,grafana/dashboards,scripts,reports}
cd ~/docker-lab/bab-7
```

Direktori dipisahkan menurut fungsi: konfigurasi Prometheus dan unit test rule, provisioning Grafana, dashboard, skrip, serta laporan. `mkdir -p` aman dijalankan berulang saat direktori sudah ada.

### 7.2.2 `.env` dan `.gitignore`

```bash
cat << 'EOF' > .env
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=<redacted>
GRAFANA_DB_USER=grafana_reader
GRAFANA_DB_PASSWORD=<redacted>
POSTGRES_DB=labdb
EOF
chmod 600 .env
```

`.env` menyimpan parameter runtime dan kredensial laboratorium; `chmod 600` membatasi pembacaan hanya oleh pemilik. `.gitignore` mengecualikan `.env`, berkas log, dan isi direktori laporan dari commit.

```text
.env
reports/*
!reports/.gitkeep
*.log
```

<img src="../assets/bab-07/gambar-7.6-env-permission.png" alt="Permission .env" width="800">

*Gambar 7.1 Verifikasi permission `.env` dan struktur direktori kerja.*

Pada transkrip, penulisan `.gitignore` pertama terganggu oleh teks paste dan `Ctrl+C`, lalu diulang dengan heredoc yang benar. Kejadian ini dicatat sebagai bagian dari analisis paste heredoc pada subbab 7.5.

### 7.2.3 `compose.yaml`

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.14.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=7d
    ports:
      - "127.0.0.1:9090:9090"
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prom-data:/prometheus
    networks: [monitoring-net]
    security_opt: [no-new-privileges:true]
    restart: unless-stopped

  grafana:
    image: grafana/grafana:13.1.4
    environment:
      GF_SECURITY_ADMIN_USER: ${GRAFANA_ADMIN_USER}
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD}
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_AUTH_ANONYMOUS_ENABLED: "false"
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
    networks: [monitoring-net]
    depends_on: [prometheus]
    security_opt: [no-new-privileges:true]
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:v1.12.1
    pid: host
    volumes:
      - /:/host:ro,rslave
    networks: [monitoring-net]

  cadvisor:
    image: ghcr.io/google/cadvisor:v0.60.5
    privileged: true
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker:/var/lib/docker:ro
    networks: [monitoring-net]

volumes:
  prom-data:
  grafana-data:

networks:
  monitoring-net:
    driver: bridge
```

Node Exporter memerlukan `pid: host` dan mount root filesystem dengan propagasi `rslave` agar metrik proses host terbaca. cAdvisor memerlukan `privileged: true` untuk membaca metadata runtime container — kebutuhan yang sekaligus menjadi risiko keamanan yang dibahas pada subbab 7.4.

### 7.2.4 `prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s
  external_labels:
    environment: lab
    chapter: "7"

rule_files:
  - /etc/prometheus/rules/recording-rules.yml
  - /etc/prometheus/rules/alert-rules.yml

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: [prometheus:9090]
  - job_name: node-exporter
    static_configs:
      - targets: [node-exporter:9100]
  - job_name: cadvisor
    static_configs:
      - targets: [cadvisor:8080]
```

Target diakses melalui DNS service internal network Compose. `evaluation_interval` menentukan seberapa sering rule dievaluasi, terpisah dari interval scrape.

### 7.2.5 `recording-rules.yml`

Lima rule yang menyimpan hasil PromQL turunan agar panel tidak menghitung ulang data mentah setiap refresh:

```yaml
- record: instance:node_cpu_utilisation:ratio_rate5m
  expr: 1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))

- record: instance:node_memory_utilisation:ratio
  expr: 1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)

- record: instance:node_filesystem_avail:ratio
  expr: node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs|nsfs"}
        / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs|nsfs"}

- record: container:cpu_usage_cores:rate1m
  expr: sum by (name) (rate(container_cpu_usage_seconds_total{name!=""}[1m]))

- record: container:memory_working_set_bytes:sum
  expr: sum by (name) (container_memory_working_set_bytes{name!=""})
```

CPU dihitung dari laju counter `idle`, memori dari rasio `MemAvailable`/`MemTotal`, dan metrik container diagregasi per nama service.

### 7.2.6 `alert-rules.yml`

```yaml
- alert: TargetDown
  expr: up == 0
  for: 1m
  labels: { severity: warning, category: availability }

- alert: HostHighCPU
  expr: instance:node_cpu_utilisation:ratio_rate5m > 0.90
  for: 5m

- alert: HostLowAvailableMemory
  expr: instance:node_memory_utilisation:ratio > 0.90
  for: 5m

- alert: ContainerHighCPU
  expr: container:cpu_usage_cores:rate1m > 0.30
  for: 1m

- alert: PrometheusRuleEvaluationFailure
  expr: increase(prometheus_rule_evaluation_failures_total[5m]) > 0
```

Durasi `for` mencegah alert berdering karena spike sesaat. Pada transkrip terlihat tanda paste rusak di akhir berkas (baris terakhir menyisipkan fragmen anotasi ke luar struktur YAML); keabsahan rule seharusnya dikonfirmasi dengan `promtool`, dan pengujian tersebut tidak tercatat pada transkrip.

### 7.2.7 `tests/rules.test.yml`

```yaml
rule_files:
  - /etc/prometheus/rules/alert-rules.yml
evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      - series: 'up{job="node-exporter",instance="node-exporter:9100"}'
        values: '1 0 0 0'
    alert_rule_test:
      - eval_time: 2m
        alertname: TargetDown
        exp_alerts:
          - exp_labels:
              job: node-exporter
              instance: node-exporter:9100
              severity: warning
              category: availability
```

Unit test ini dirancang untuk membuktikan alert `TargetDown` muncul dengan label dan anotasi yang benar. Berkas ditulis, tetapi `promtool test rules` tidak tercatat dijalankan pada transkrip.

### 7.2.8 `datasources.yml` dan `provider.yml`

```yaml
apiVersion: 1
datasources:
  - name: Prometheus Bab 7
    uid: prometheus-bab7
    type: prometheus
    url: http://prometheus:9090
    isDefault: true
    jsonData:
      httpMethod: POST
      timeInterval: 15s

  - name: PostgreSQL Logs Bab 6
    uid: postgres-logs-bab6
    type: postgres
    url: postgres-db:5432
    user: ${GRAFANA_DB_USER}
    secureJsonData:
      password: ${GRAFANA_DB_PASSWORD}
```

`provider.yml` memuat dashboard dari `/var/lib/grafana/dashboards` secara otomatis dengan `updateIntervalSeconds: 30`. Entri PostgreSQL hanyalah deklarasi koneksi: tanpa network bersama dan role read-only yang benar, datasource tersebut belum tentu dapat dipakai.

### 7.2.9 `bab-7-overview.json`

Dashboard-as-code berisi panel `sum(up)`, utilisasi CPU host, utilisasi RAM host, serta top 5 CPU dan top 5 RAM container. Validasi `python3 -m json.tool` lolos, tetapi itu hanya membuktikan sintaks JSON benar — bukan bahwa panel sudah menampilkan metrik.

---

## 7.3 Eksekusi dan Interpretasi Output Terminal

| Urutan / perintah | Output nyata dan interpretasi |
| --- | --- |
| `python3 -m json.tool ... >/dev/null` | Tanpa error; sintaks JSON dapat diparse. |
| `docker compose config --quiet` | Tanpa error; Compose dapat dirender. |
| `docker compose pull` | Empat image berhasil diunduh (`prometheus`, `grafana`, `node-exporter`, `cadvisor`). |
| `docker compose up -d` | Network `bab7-monitoring-net` dan dua volume dibuat; empat container `Started`. |
| `docker compose ps` | Prometheus, Grafana, Node Exporter `Up`; cAdvisor `Up (healthy)`. |
| `ssh -L 9090:... -L 3000:... student@10.252.108.117` | Login SSH berhasil, tetapi kedua bind port lokal gagal: `Address already in use`. |
| `docker compose exec grafana grafana-cli admin reset-admin-password ...` | Gagal: `grafana-cli` tidak ada pada `PATH` image yang dipakai. |
| `docker log` | Gagal: subcommand tidak valid; yang benar `docker logs <container>` atau `docker compose logs <service>`. |
| `docker compose down -v; docker volume prune -f; docker compose up -d` | Stack direset dua kali; `volume prune` melaporkan `0B`; empat container kembali `Up`, cAdvisor `healthy`. |

<img src="../assets/bab-07/gambar-7.2-pull-up.png" alt="docker compose pull dan up -d" width="800">

*Gambar 7.2 Pengunduhan image dan pembuatan stack monitoring.*

<img src="../assets/bab-07/gambar-7.1-docker-compose-ps.png" alt="docker compose ps empat service" width="800">

*Gambar 7.3 Status empat service setelah `docker compose up -d`.*

<img src="../assets/bab-07/gambar-7.3-ssh-port-conflict.png" alt="SSH port forwarding bentrok" width="800">

*Gambar 7.4 Kegagalan bind port lokal pada SSH port forwarding.*

<img src="../assets/bab-07/gambar-7.4-grafana-cli-missing.png" alt="grafana-cli tidak ditemukan" width="800">

*Gambar 7.5 `grafana-cli` tidak tersedia pada image Grafana yang digunakan.*

<img src="../assets/bab-07/gambar-7.5-reset-recovery.png" alt="Reset stack dan pemulihan" width="800">

*Gambar 7.6 Reset volume dan pemulihan stack hingga keempat container `Up`.*

---

## 7.4 Analisis Troubleshooting

### 7.4.1 Port SSH Forwarding Bentrok

Perintah `ssh -L` mencoba memakai port lokal `9090` dan `3000` yang ternyata sudah dipakai. Karena koneksi SSH tetap masuk, keberhasilan login **tidak** sama dengan keberhasilan tunneling. Bila perintah dijalankan dari mesin yang juga menjalankan stack (atau dari sesi sebelumnya yang masih aktif), port lokal tersebut dapat sudah terpakai.

Solusi: gunakan port lokal berbeda di sisi klien.

```bash
ssh -N -L 19090:127.0.0.1:9090 -L 13000:127.0.0.1:3000 student@<IP-server>
```

Pemakaian port diverifikasi dengan `ss -lntp`. Kata sandi tidak boleh ditempel langsung ke perintah yang terekam pada history shell.

### 7.4.2 Reset Grafana dan Risiko Kehilangan Data

`grafana-cli` tidak ditemukan pada image yang digunakan, sehingga reset password melalui CLI gagal. Perintah yang tepat bergantung versi image; ketersediaan executable diperiksa lebih dahulu.

```bash
docker compose exec grafana sh -c "command -v grafana || command -v grafana-cli"
```

`docker compose down -v` menghapus volume Grafana dan Prometheus: dashboard lokal, settings, dan time-series yang tersimpan di volume ikut hilang. Bila hanya perlu restart, gunakan `docker compose restart` atau `down` tanpa `-v`. Pada praktikum ini reset ditempuh karena kredensial admin tidak dapat dipulihkan lewat CLI, dan dampaknya adalah seluruh state laboratorium harus dibangun ulang.

### 7.4.3 Heredoc Terpotong Saat Penulisan Berkas

Transkrip memperlihatkan beberapa penulisan heredoc yang terganggu oleh paste sebagian dan `Ctrl+C`: `.gitignore` tertulis dua kali, `compose.yaml` menampilkan fragmen baris tergabung, `alert-rules.yml` menyisipkan fragmen anotasi di luar struktur YAML, dan `bab-7-overview.json` terlihat terpotong. Namun `docker compose config --quiet` dan `python3 -m json.tool` kemudian lolos, yang berarti berkas di disk utuh — yang rusak adalah tampilan paste pada transkrip, bukan berkasnya. Validasi sintaks tetap wajib dijalankan setelah penulisan heredoc panjang, karena tampilan terminal bukan bukti isi berkas.

### 7.4.4 Validasi Belum Sama dengan Monitoring Berhasil

`docker compose ps` membuktikan proses berjalan, bukan bahwa endpoint metrics sudah terscrape, rule tidak error, atau panel sudah menampilkan data. Bukti tambahan yang diperlukan: `/api/v1/targets`, query `up` dan recording rule, `/api/health` Grafana, screenshot panel, serta `promtool check/test rules`.

---

## 7.5 Checklist Capaian Berbasis Rekaman

| Item | Status | Keterangan |
| --- | --- | --- |
| Empat image tertarik dan empat container aktif | TERBUKTI | `docker compose pull` dan `ps` |
| Validasi Compose dan JSON | TERBUKTI | Tanpa error |
| cAdvisor sehat | TERBUKTI | Status `healthy` |
| Tiga target Prometheus `UP` | BELUM TERVERIFIKASI | Tidak ada hasil `/api/v1/targets` atau query `up` |
| Recording dan alert rule valid | BELUM TERVERIFIKASI | `promtool` belum dijalankan |
| Dashboard Grafana berisi data | BELUM TERVERIFIKASI | Belum ada screenshot panel |
| Alert beban dan `TargetDown` | BELUM DIUJI | Tidak ada uji beban atau penghentian exporter |
| Integrasi PostgreSQL Bab 6 | BELUM TERVERIFIKASI | Container Bab 6 hidup, tetapi koneksi Grafana belum dibuktikan |

---

## 7.6 Jawaban Evaluasi Bab 7

**1. Mengapa Prometheus menggunakan model scrape dan bukan hanya push?**

Model pull membuat Prometheus mengendalikan interval pengambilan, mendeteksi target yang tidak dapat dijangkau melalui `up == 0`, dan mudah diaudit lewat daftar target. Model push berguna untuk job berdurasi singkat (misalnya batch atau CI job) melalui Pushgateway, tetapi menambah komponen dan tidak menggantikan model scrape: Prometheus tetap menjadi pengendali evaluasi dan retensi.

**2. Apa dampak `scrape_interval` yang terlalu kecil?**

Jumlah request HTTP dan sampel per detik meningkat, sehingga beban CPU, jaringan, RAM, dan disk Prometheus ikut naik. Perubahan singkat lebih mudah terlihat, tetapi biaya penyimpanan dan cardinality harus dikelola. Interval juga harus lebih kecil dari resolusi query yang diinginkan, namun tidak perlu lebih rapat dari kebutuhan deteksi.

**3. Mengapa `rate` diperlukan untuk `node_cpu_seconds_total`?**

Counter total detik CPU terus bertambah dan bisa reset saat restart. Nilai mentah tidak mengukur tingkat pemakaian saat ini. `rate(...[5m])` mengestimasi pertambahan per detik dan menangani reset counter; utilisasi dihitung sebagai `1 - rata-rata rate mode idle`.

**4. Apa indikator awal container mengalami memory pressure?**

Working set mendekati batas memory cgroup, kenaikan RSS/working set yang konsisten, penurunan memori tersedia pada host, lonjakan reclaim atau major page fault, dan akhirnya OOM kill atau restart container. Nilai `memory_usage` perlu dibandingkan dengan limit dan cache agar tidak salah interpretasi.

**5. Bagaimana menghubungkan alert metrics dengan pencarian log?**

Ambil label target/container dan timestamp alert dari Prometheus, lalu cari log pada PostgreSQL Bab 6 dengan identitas layanan dan jendela waktu yang sama (melalui Grafana). `request_id` sangat membantu bila tersedia. Korelasi waktu adalah petunjuk, bukan bukti kausalitas.

---

## 7.7 Jawaban Latihan Mandiri Cheatsheet Bab 7

**1. CPU tanpa recording rule.**

```promql
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
```

Bandingkan dengan `instance:node_cpu_utilisation:ratio_rate5m * 100`; keduanya seharusnya sejalan bila label dan rule benar. Recording rule menyimpan hasil evaluasi periodik, sedangkan query langsung menghitung dari metrik mentah setiap kali diminta. Biaya query aktual belum diukur pada host praktikum.

**2. `scrape_interval` 5 detik versus 30 detik.**

Pada target tunggal: 12 sampel/menit (5s) versus 2 sampel/menit (30s), belum termasuk data yang hilang. Interval 5 detik mendeteksi perubahan lebih rapat, tetapi menghasilkan sekitar 6× sampel. Pengujian yang benar adalah mengubah nilai, lalu mengukur pertumbuhan storage, jumlah sampel, dan perilaku spike pada panel — belum dieksekusi.

**3. Alert disk < 10% beserta unit test.**

```promql
(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs|nsfs"}
 / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs|nsfs"}) < 0.10
```

Tambahkan `for: 5m` dan label `severity`. Uji dengan `promtool` menggunakan series sintetis `avail=9, size=100` selama lebih dari 5 menit, lalu pastikan alert `firing`. Belum dijalankan.

**4. Cardinality cAdvisor.**

```promql
count by (__name__) ({job="cadvisor"})
count by (name) (container_memory_working_set_bytes)
```

Untuk menemukan label dengan cardinality tertinggi, bandingkan `count(count by (label) (...))` untuk label seperti `id`, `name`, dan `image`. Pertahankan identitas layanan yang stabil dan hindari label unik per request atau per pengguna. Angka aktual perlu observasi pada server.

**5. Panel receive/transmit jaringan.**

```promql
sum by (instance) (rate(node_network_receive_bytes_total{device!="lo"}[5m]))
sum by (instance) (rate(node_network_transmit_bytes_total{device!="lo"}[5m]))
```

Satuan `bytes/sec`. Interface virtual disaring sesuai topologi. Panel ini belum ditambahkan ke dashboard yang terbukti pada transkrip.

**6. Hubungan kenaikan CPU dengan log Bab 6.**

Selaraskan waktu dan zona waktu antara series CPU Prometheus dan log PostgreSQL, lalu cari event error/retry di sekitar spike. Ini belum membuktikan kausalitas: workload lain, buffering, retry, atau faktor host dapat berpengaruh. Diperlukan eksperimen terkontrol dan tracing tambahan.

**7. SLI/SLO dan mengapa CPU bukan availability.**

SLI contoh: persentase request HTTP sukses = `successful_requests / total_requests`. SLO contoh: ≥ 99,9% request berhasil dalam 30 hari, dapat ditambah target latensi. CPU rendah tidak menjamin endpoint tersedia, dan CPU tinggi belum tentu berarti pengguna gagal mengakses layanan. Availability harus diukur dari sisi pengguna, bukan dari utilisasi resource.

---

## 7.8 Rekomendasi Verifikasi Lanjutan

```bash
docker compose ps
docker compose logs --tail 100 prometheus grafana node-exporter cadvisor
curl -fsS http://127.0.0.1:9090/-/ready
curl -fsS http://127.0.0.1:3000/api/health
curl -fsS http://127.0.0.1:9090/api/v1/targets
docker compose exec -T prometheus promtool check config /etc/prometheus/prometheus.yml
docker compose exec -T prometheus promtool check rules /etc/prometheus/rules/alert-rules.yml
```

Setelah seluruh pemeriksaan lolos, jalankan uji negatif `TargetDown` (hentikan node-exporter), uji beban sesuai cheatsheet, dan simpan screenshot beserta timestamp. Integrasi ke PostgreSQL Bab 6 dijalankan hanya setelah network bersama, role read-only, dan keamanan kredensial diperiksa.

Catatan keamanan: cAdvisor berjalan `privileged: true` dan me-mount direktori host, sementara Grafana memakai kredensial laboratorium. Pada lingkungan nyata, cAdvisor harus dibatasi pada metrik yang diperlukan, root filesystem container dibuat read-only, dan kredensial dipindahkan ke secret manager.

---

## 7.9 Kesimpulan

Praktikum Bab 7 berhasil pada tahap persiapan konfigurasi dan deployment empat komponen monitoring: Prometheus, Grafana, Node Exporter, dan cAdvisor berjalan, dengan cAdvisor dilaporkan `healthy`. Kendala yang terekam adalah konflik port SSH forwarding, `grafana-cli` yang tidak tersedia pada image Grafana 13.x, dan salah subcommand Docker, disertai dua kali reset volume. Rekaman yang ada **belum** cukup untuk menyatakan dashboard, query PromQL, recording rule, alerting, atau integrasi log Bab 6 terverifikasi secara fungsional. Tahap lanjutan memerlukan bukti status target, hasil `promtool`, query yang dijalankan, dan pengujian alert sebelum bab ini dinyatakan selesai sepenuhnya.

---

## 7.10 Referensi

1. Ferry Astika Saputra, "Bab 7 — Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana," repository DevSecOps PENS.
2. Prometheus Documentation, *Configuration*, *Recording Rules*, *Alerting Rules*, dan *Unit Testing Rules*.
3. Grafana Documentation, *Provisioning datasources* dan *Provisioning dashboards*.
4. cAdvisor Documentation, *Runtime options*.
