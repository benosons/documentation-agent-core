# Architecture & Engineering

> **Fungsi Dokumen:** Menjelaskan dengan apa dan bagaimana sistem dibangun: teknologi, struktur repositori, komponen dan batasnya, alur data, standar kode dan pengujian, serta cara menjalankan dan merilisnya.
>
> **Status:** `TEMPLATE` *(arti status: [`setup.md`](setup.md))*

---

## 1. Tech Stack
*Satu baris per lapisan yang benar-benar ada di sistem ini; tambah atau hapus baris sesuai kebutuhan.*

| Lapisan | Teknologi / Library | Versi | Alasan Pemilihan |
| :--- | :--- | :--- | :--- |
| `[Bahasa & Runtime]` | `[Contoh: Python / TypeScript + Node.js / Go / Dart]` | `[vX.x]` | `[Alasan]` |
| `[Antarmuka: UI / CLI / API]` | `[Contoh: React / Flutter / framework CLI / framework HTTP]` | `[vX.x]` | `[Alasan]` |
| `[Logika Inti]` | `[Contoh: framework backend, library domain, engine]` | `[vX.x]` | `[Alasan]` |
| `[Penyimpanan Data]` | `[Contoh: database relasional, file lokal, key-value store; hapus baris jika tidak ada]` | `[vX.x]` | `[Alasan]` |
| `[Distribusi]` | `[Contoh: container + server, app store, registry paket, installer]` | `-` | `[Alasan]` |

## 2. Struktur Folder Repositori
*Ganti isi blok dengan struktur proyek sebenarnya. `docs/`, `memory/`, `AGENTS.md`, dan `CLAUDE.md` bawaan kit dipertahankan.*

```text
project-root/
├── [folder kode sumber]    # Contoh: src/, atau apps/web + apps/api untuk monorepo
├── [folder pengujian]      # Contoh: tests/
├── docs/                   # Spesifikasi (sumber kebenaran utama)
├── memory/                 # Konteks aktif lintas sesi
├── AGENTS.md               # Titik masuk AI assistant (CLAUDE.md mengimpornya)
└── README.md
```

## 3. Komponen & Batasnya
*Gunakan Mermaid atau diagram ASCII. Diagram di bawah adalah contoh untuk sistem client-server; ganti seluruhnya sesuai bentuk sistem (satu proses tunggal, pipeline, aplikasi di perangkat, dan lain-lain).*

```mermaid
flowchart LR
    Client[Antarmuka] --> Core[Logika Inti]
    Core --> Store[(Penyimpanan Data)]
    Core --> Ext[Layanan Eksternal]
```

*Satu baris per kotak di diagram. Kolom "Tidak Boleh" menjaga batas antar komponen.*

| Komponen | Tanggung Jawab | Tidak Boleh |
| :--- | :--- | :--- |
| `[Contoh: Antarmuka]` | `[Menampilkan data, menerima input, validasi awal]` | `[Menyimpan aturan bisnis]` |
| `[Contoh: Logika Inti]` | `[Aturan bisnis, otorisasi, pemrosesan data]` | `[Bergantung pada detail tampilan]` |
| `[Contoh: Penyimpanan Data]` | `[Penyimpanan persisten]` | `[Diakses langsung dari antarmuka]` |
| `[Contoh: Integrasi Eksternal]` | `[Komunikasi dengan layanan pihak ketiga]` | `[Membocorkan format pihak ketiga ke logika inti]` |

## 4. Alur Data Kunci
1. **Alur `[Nama Alur Utama]`:** `[Urutan langkah dari pemicu sampai hasil. Contoh: pemakai mengirim input → antarmuka memvalidasi → logika inti memproses → data disimpan → hasil dikembalikan]`
2. **Alur Latar Belakang:** `[Contoh: tugas berat dimasukkan ke antrean → worker mengeksekusi → status diperbarui; atau "Tidak ada"]`
3. **Alur Saat Gagal:** `[Apa yang dilakukan komponen jika komponen lain tidak tersedia. Contoh: coba ulang, antre, batalkan seluruh operasi]`

## 5. Standar Kode & Pengujian
* **Linter & Formatter:** `[Contoh: Ruff untuk Python, ESLint/Prettier untuk JS/TS, gofmt untuk Go]`
* **Penanganan Error & Logging:** `[Pola penanganan kegagalan, format dan tingkatan log]` *(apa yang wajib dan dilarang dicatat ada di `rules.md` bagian 4)*
* **Jenis Pengujian:** `[Apa yang diuji di tiap tingkat. Contoh: unit test untuk logika inti; integration test dengan penyimpanan data sungguhan; end-to-end mengikuti skenario SC-xx di prd.md bagian 5]`
* **Perintah Menjalankan Test:** `[Perintah tunggal yang dipakai developer dan agent untuk menjalankan seluruh test]`

## 6. Lingkungan & Rilis
*Semua pemasangan mengikuti batas isolasi di `rules.md` bagian 1.*

* **Yang Harus Terpasang di Mesin:** `[Alat yang dipasang sekali dan cara memeriksa versinya. Contoh: runtime bahasa, package manager, container runtime]`
* **Pemasangan Dependencies Proyek:** `[Perintah pemasangan yang terisolasi di folder proyek]`
* **Layanan Pendukung Lokal:** `[Cara menjalankan layanan yang dibutuhkan saat pengembangan. Contoh: berkas compose, emulator; atau "Tidak ada"]`
* **Perintah Menjalankan Sistem:** `[Perintah untuk menjalankan sistem di mesin pengembang]`
* **Variabel Konfigurasi:** `[Daftar setiap variabel yang dibaca sistem beserta kegunaannya, lalu salin menjadi file .env.example di root dengan nilai rahasia dikosongkan. Contoh: APP_ENV, APP_SECRET_KEY, URL dan kunci layanan pihak ketiga; atau "Tidak berlaku — alasan"]`

| Lingkungan | Sumber Kode | Lokasi | Penyimpanan Data |
| :--- | :--- | :--- | :--- |
| **Lokal** | `[Contoh: branch kerja]` | `[Contoh: http://localhost:3000, atau mesin pengembang]` | `[Contoh: container lokal]` |
| **Produksi** | `[Contoh: branch main, atau tag rilis]` | `[Contoh: https://domain.com, app store, registry paket]` | `[Contoh: database produksi]` |

*Tambah baris lingkungan lain bila dipakai (contoh: staging).*

* **Pemeriksaan Otomatis Sebelum Digabung:** `[Contoh: lint → test → build; atau "Dijalankan manual"]`
* **Cara Rilis:** `[Contoh: build → migrasi data → restart → pemeriksaan kesehatan; publikasi ke app store atau registry paket; atau "Rilis manual"]`
* **Backup & Pemulihan:** `[Apa yang dicadangkan, seberapa sering, dan cara memulihkannya; atau "Tidak berlaku — alasan"]`

## 7. Keputusan Arsitektur (ADR)
| Tanggal | Keputusan | Alasan Utama | Konsekuensi |
| :--- | :--- | :--- | :--- |
| `[YYYY-MM-DD]` | `[Contoh: satu aplikasi modular untuk fase pertama]` | `[Cepat dikembangkan & mudah dirilis]` | `[Perlu disiplin batas antar modul]` |
