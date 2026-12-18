# Environment & DevOps Setup

> **Fungsi Dokumen:** Panduan konfigurasi lingkungan kerja (`local`, `staging`, `production`), manajemen rahasia (*secrets*), dan alur *deployment*.
>
> **Status:** `TEMPLATE` *(pilihan: `TEMPLATE` · `DRAFT` · `FINAL` · `N/A`; arti dan prosedurnya di [`setup.md`](setup.md))*

---

## 1. Prasyarat Sistem Lokal
* **Layanan Pendukung Lokal:** `[Cara menjalankan layanan yang dibutuhkan saat pengembangan. Contoh: Docker Compose, emulator, atau "Tidak ada"]`
* **Bahasa & Runtime:** `[Contoh: Python 3.12+, Node.js 20 LTS, Go 1.22+]`
* **Package Manager:** `[Contoh: uv/pip di dalam .venv, pnpm untuk Node.js]`

## 2. Variabel Environment (`.env.example`)
*Daftarkan setiap variabel yang dibaca sistem, dikelompokkan per kebutuhan, lalu salin menjadi file `.env.example` di root. Nilai rahasia dikosongkan. Jangan pernah commit file `.env` asli ke Git. Untuk sistem tanpa konfigurasi lingkungan, isi `Tidak berlaku — alasan`.*

```env
# Aplikasi
APP_ENV=development
APP_SECRET_KEY=change-me-in-production

# [Kelompok lain sesuai sistem. Contoh: penyimpanan data, cache, layanan pihak ketiga]
# CONTOH_URL_LAYANAN=
# CONTOH_API_KEY=
```

## 3. Matriks Lingkungan (Environments)
*Hapus baris lingkungan yang tidak dipakai (misalnya proyek tanpa staging).*

| Lingkungan | Branch Git | Lokasi / URL | Penyimpanan Data | Catatan |
| :--- | :--- | :--- | :--- | :--- |
| **Local** | `[Contoh: feat/*]` | `[Contoh: http://localhost:3000]` | `[Contoh: container lokal]` | `[Contoh: hot-reload aktif]` |
| **Staging** | `[Contoh: develop]` | `[Contoh: https://staging.domain.com]` | `[Contoh: database staging]` | `[Contoh: untuk QA & UAT]` |
| **Production** | `[Contoh: main]` | `[Contoh: https://domain.com]` | `[Contoh: database produksi + backup]` | `[Contoh: proteksi branch ketat]` |

## 4. Alur CI/CD & Backup
* **CI Pipeline (Saat Pull Request):** `[Contoh: Lint → Type Check → Unit/Integration Test → Build Check]`
* **CD / Rilis:** `[Contoh web: build image → migrasi database → restart tanpa downtime → healthcheck. Contoh lain: publikasi ke app store atau registry paket, atau "Rilis manual"]`
* **Strategi Backup & Pemulihan:** `[Apa yang dicadangkan, seberapa sering, disimpan berapa lama, dan cara memulihkannya; atau "Tidak berlaku"]`
