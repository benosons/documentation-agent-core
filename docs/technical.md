# Technical Specification & Engineering Standards

> **Fungsi Dokumen:** Panduan implementasi teknis sehari-hari bagi *developer*, mencakup pilihan *tech stack*, struktur repositori, dan strategi pengujian.
>
> **Status:** `TEMPLATE` *(arti status: [`setup.md`](setup.md))*

---

## 1. Tech Stack Terpilih
*Satu baris per lapisan yang benar-benar ada di sistem ini. Tambah atau hapus baris sesuai kebutuhan; lapisan yang tidak ada tidak perlu ditulis.*

| Lapisan | Teknologi / Library | Versi Target | Alasan Pemilihan |
| :--- | :--- | :--- | :--- |
| `[Bahasa & Runtime]` | `[Contoh: Python / TypeScript + Node.js / Go / Dart]` | `[vX.x]` | `[Alasan]` |
| `[Antarmuka: UI / CLI / API]` | `[Contoh: React / Flutter / framework CLI / framework HTTP]` | `[vX.x]` | `[Alasan]` |
| `[Logika Inti / Layanan]` | `[Contoh: framework backend, library domain, engine]` | `[vX.x]` | `[Alasan]` |
| `[Penyimpanan Data]` | `[Contoh: database relasional, file lokal, key-value store, atau "Tidak ada"]` | `[vX.x]` | `[Alasan]` |
| `[Infra / Distribusi]` | `[Contoh: container + server, app store, registry paket, installer]` | `-` | `[Alasan]` |

## 2. Struktur Folder Repositori
*Ganti isi blok di bawah dengan struktur proyek sebenarnya. `docs/`, `memory/`, `AGENTS.md`, dan `CLAUDE.md` bawaan kit dipertahankan.*

```text
project-root/
├── [folder kode sumber]    # Contoh: src/, atau apps/web + apps/api untuk monorepo
├── [folder pengujian]      # Contoh: tests/
├── docs/                   # Dokumentasi spesifikasi (Single Source of Truth)
├── memory/                 # Catatan memori & konteks aktif
├── scripts/                # Skrip utilitas (seeding, backup, rilis)
├── .env.example            # Daftar variabel (lihat docs/environment.md)
├── AGENTS.md               # Titik masuk AI assistant (CLAUDE.md mengimpornya)
└── README.md
```

## 3. Standar Kode & Pola Desain
* **Naming Convention:** `[Contoh: snake_case untuk Python/SQL, camelCase untuk JS/TS, PascalCase untuk komponen]`
* **Linter & Formatter:** `[Contoh: Ruff untuk Python, ESLint/Prettier untuk JS/TS, gofmt untuk Go]`
* **Error Handling & Logging:** `[Cara kode menangani dan mencatat kegagalan. Contoh: pola penanganan error, format dan tingkatan log]` *(apa yang wajib dan dilarang dicatat ada di `security.md` bagian 4)*

## 4. Strategi Pengujian (Testing)
* **Unit Test:** `[Target cakupan untuk logika inti & kalkulasi]`
* **Integration Test:** `[Pengujian antar-komponen. Contoh: antarmuka + penyimpanan data sungguhan dalam lingkungan uji]`
* **End-to-End (E2E) Test:** `[Pengujian alur pengguna utama dari ujung ke ujung, sesuai skenario SC-xx di scenario.md]`
* **Perintah Menjalankan Test:** `[Perintah tunggal yang dipakai developer dan agent untuk menjalankan seluruh test]`
