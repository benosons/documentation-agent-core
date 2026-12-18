# Environment & DevOps Setup

> **Fungsi Dokumen:** Panduan konfigurasi lingkungan kerja (`local`, `staging`, `production`), manajemen rahasia (*secrets*), dan alur *deployment*.
>
> **Status:** `TEMPLATE` *(arti status: [`setup.md`](setup.md))*

---

## 1. Prasyarat Sistem Lokal
*Teknologi dan versinya ditetapkan di `technical.md` bagian 1. Di sini hanya ditulis cara menyiapkannya di mesin pengembang, dalam batas isolasi di `rules.md` bagian 1.*

* **Yang Harus Terpasang:** `[Alat yang dipasang sekali di mesin dan cara memeriksa versinya. Contoh: runtime bahasa, package manager, container runtime]`
* **Pemasangan Dependencies Proyek:** `[Perintah pemasangan yang terisolasi di folder proyek. Contoh: lingkungan virtual lokal, folder dependencies lokal]`
* **Layanan Pendukung Lokal:** `[Cara menjalankan layanan yang dibutuhkan saat pengembangan. Contoh: berkas compose, emulator, atau "Tidak ada"]`

## 2. Variabel Environment (`.env.example`)
*Daftarkan setiap variabel yang dibaca sistem, dikelompokkan per kebutuhan, lalu salin menjadi file `.env.example` di root. Nilai rahasia dikosongkan (larangan menyimpan rahasia di repositori ada di `rules.md` bagian 3). Untuk sistem tanpa konfigurasi lingkungan, isi `Tidak berlaku — alasan`.*

```env
# Aplikasi (contoh; ganti dengan variabel yang benar-benar dibaca sistem)
APP_ENV=development
APP_SECRET_KEY=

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
