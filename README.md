# Laporan Praktikum Workshop DevSecOps

**Politeknik Elektronika Negeri Surabaya (PENS)**
D4 Teknik Informatika
Disusun oleh: Anugrah Tri Putra (NRP. 3124600013)

---

## Daftar Laporan

| No. | Materi | Dokumentasi |
| ---: | --- | --- |
| 1 | Fondasi Teoretis dan Kerangka Kerja DevSecOps | [Buka Laporan](laporan/laporan-bab01.md) |
| 2 | Konsep Container dan Instalasi Docker | [Buka Laporan](laporan/laporan-bab02.md) |
| 3 | Docker Network, Volume, Bind Mount, tmpfs, dan Compose | [Buka Laporan](laporan/laporan-bab03.md) |
| 4 | Nginx, Apache, Flask, dan TLS dengan Docker Compose | [Buka Laporan](laporan/laporan-bab04.md) |
| 5 | PostgreSQL, pgAdmin, Volume, Backup, dan Restore | [Buka Laporan](laporan/laporan-bab05.md) |
| 6 | Centralized Logging dengan Fluent Bit dan PostgreSQL | [Buka Laporan](laporan/laporan-bab06.md) |
| 6B | Studi Kasus: Centralized Logging pada Sistem PMB | [Buka Laporan](laporan/laporan-pmb.md) |
| 7 | Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana | [Buka Laporan](laporan/laporan-bab07.md) |
| 8 | Docker Security: Hardening, Secrets, Trivy, dan Private Registry | [Buka Laporan](laporan/laporan-bab08.md) |
| 9 | IAM, OIDC, PKCE, dan RBAC dengan Keycloak | [Buka Laporan](laporan/laporan-bab09.md) |

---

## Struktur Repositori

```text
.
├── README.md
├── laporan/
│   ├── laporan-bab01.md
│   ├── laporan-bab02.md
│   ├── laporan-bab03.md
│   ├── laporan-bab04.md
│   ├── laporan-bab05.md
│   ├── laporan-bab06.md
│   ├── laporan-pmb.md
│   └── laporan-bab07.md
└── assets/
    ├── bab-01/ ... bab-09/
    └── pmb/
```

Setiap laporan memuat langkah praktikum, perintah yang dijalankan, screenshot bukti eksekusi, hasil verifikasi, analisis masalah dan risiko, rekomendasi production-like, evaluasi, serta referensi.

---

## Catatan Keamanan

- Kredensial, password, token, dan secret yang muncul pada konfigurasi atau screenshot bersifat **sintetis untuk laboratorium** dan tidak digunakan pada lingkungan produksi.
- File `.env`, secret aktif, private key, dan arsip image tidak di-commit ke repositori.
- Laporan disusun berdasarkan eksekusi nyata pada lingkungan praktikum. Perbedaan dari materi atau cheatsheet, termasuk masalah yang ditemukan dan cara diagnosisnya, dicatat pada bagian analisis setiap bab.

---

## Referensi Utama

1. Ferry Astika Saputra, repository DevSecOps PENS: https://github.com/ferryas-pens/devsecops
2. Dokumentasi resmi Docker, PostgreSQL, Fluent Bit, Prometheus, Grafana, Nginx, dan Apache.
3. NIST SP 800-218 (SSDF), NIST SP 800-190, OWASP DevSecOps Guideline, dan OWASP Docker Security Cheat Sheet.
