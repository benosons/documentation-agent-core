# [Nama Proyek]

> **[Ringkasan 1–2 kalimat tentang produk/aplikasi ini dan masalah utama yang diselesaikan.]**

## Status Proyek
* **Fase Aktif:** `[Fase 1: Nama Fase]` *(acuan resminya `docs/plan.md`)*
* **Versi:** `v0.1.0`
* **Tech Stack Utama:** `[Contoh: Next.js + FastAPI + PostgreSQL + Redis]`

---

## Peta Navigasi Dokumentasi (`docs/`)

Gunakan folder `docs/` sebagai *Single Source of Truth* (sumber kebenaran utama) sebelum menulis kode. AI coding assistant masuk lewat [`AGENTS.md`](AGENTS.md), yang mengarahkannya ke aturan, fase aktif, dan konteks terakhir.

Fitur, kebutuhan, dan skenario saling merujuk lewat ID di `docs/prd.md`: `F-xx` → `FR-xx`/`NFR-xx` → `SC-xx`/`EC-xx`.

| Urutan Baca | Dokumen | Fokus Utama |
| :--- | :--- | :--- |
| **0. Penyiapan** | [`docs/setup.md`](docs/setup.md) | Prosedur mengisi kit ini untuk proyek baru & arti status dokumen. |
| **1. Aturan & Arah** | [`docs/rules.md`](docs/rules.md) | Aturan wajib, isolasi dependencies, keamanan & privasi. |
| | [`docs/plan.md`](docs/plan.md) | Fase pengerjaan & syarat lulus tiap fase. |
| **2. Produk** | [`docs/prd.md`](docs/prd.md) | Masalah, pemakai, fitur, kebutuhan terukur, skenario uji, dan metrik. |
| | [`docs/design.md`](docs/design.md) | Bentuk interaksi, alur langkah demi langkah, dan penanganan error. |
| **3. Sistem** | [`docs/architecture.md`](docs/architecture.md) | Tech stack, struktur folder, komponen, alur data, pengujian, lingkungan & rilis. |
| | [`docs/database.md`](docs/database.md) | Model data dan kontrak antarmuka/API. |

---

## Quick Start (Lokal)

*Langkah di bawah adalah contoh; sesuaikan dengan `docs/architecture.md` bagian 6 saat penutupan setup.*

1. **Clone repositori & masuk ke direktori proyek:**
   ```bash
   git clone [URL_REPO]
   cd [nama-folder-proyek]
   ```
2. **Siapkan konfigurasi lingkungan:**
   ```bash
   [Contoh: cp .env.example .env]
   ```
3. **Jalankan layanan infrastruktur:**
   ```bash
   [Contoh: docker compose up -d]
   ```
4. **Instal dependencies secara terisolasi (lihat `docs/rules.md`) dan jalankan aplikasi:**
   * `[Contoh backend: python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt]`
   * `[Contoh frontend: pnpm install && pnpm dev]`
