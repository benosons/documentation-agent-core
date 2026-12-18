# [Nama Proyek]

> **[Ringkasan 1–2 kalimat tentang produk/aplikasi ini dan masalah utama yang diselesaikan.]**

## Status Proyek
* **Fase Aktif:** `[Fase 1: Nama Fase]` *(acuan resminya `docs/plan.md`)*
* **Versi:** `v0.1.0`
* **Tech Stack Utama:** `[Contoh: Next.js + FastAPI + PostgreSQL + Redis]`

---

## Memulai dari Kit Ini

Repositori ini berawal dari starter kit dokumentasi untuk membangun aplikasi bersama agent AI. Seluruh isi `docs/` awalnya placeholder dan contoh; kode baru boleh ditulis setelah semuanya diisi dan disetujui.

1. Salin kit ini sebagai folder proyek baru.
2. Buka di AI coding assistant. Assistant membaca [`AGENTS.md`](AGENTS.md), mendapati dokumen masih berstatus `TEMPLATE`, lalu menjalankan [`docs/setup.md`](docs/setup.md).
3. Pilih cara mengisi: **diwawancarai agent**, atau **mengisi sendiri** lalu diperiksa agent. Boleh dicampur per dokumen.
4. Setelah semua dokumen berstatus `FINAL` atau `N/A`, agent mulai mengerjakan Fase 1 di `docs/plan.md`.

*Hapus bagian ini setelah setup selesai.*

---

## Peta Navigasi Dokumentasi (`docs/`)

Gunakan folder `docs/` sebagai *Single Source of Truth* (sumber kebenaran utama) sebelum menulis kode. AI coding assistant masuk lewat [`AGENTS.md`](AGENTS.md), yang mengarahkannya ke aturan, fase aktif, dan konteks terakhir.

Fitur, kebutuhan, dan skenario saling merujuk lewat ID: `F-xx` (`prd.md`) → `FR-xx`/`NFR-xx` (`srs.md`) → `SC-xx`/`EC-xx` (`scenario.md`).

| Urutan Baca | Dokumen | Fokus Utama |
| :--- | :--- | :--- |
| **0. Penyiapan** | [`docs/setup.md`](docs/setup.md) | Prosedur mengisi kit ini untuk proyek baru & arti status dokumen. |
| **1. Aturan & Arah** | [`docs/rules.md`](docs/rules.md) | Aturan wajib coding, isolasi dependencies, & batasan proyek. |
| | [`docs/plan.md`](docs/plan.md) | Roadmap fase pengerjaan & kriteria lulus tiap fase (*Phase-Gate*). |
| **2. Produk & Bisnis** | [`docs/prd.md`](docs/prd.md) | Visi produk, target pengguna, fitur utama, dan KPI. |
| | [`docs/business.md`](docs/business.md) | Nilai proyek, biaya & keberlanjutan, model pendapatan (jika ada), dan strategi adopsi. |
| | [`docs/srs.md`](docs/srs.md) | Spesifikasi kebutuhan fungsional & non-fungsional sistem. |
| **3. Desain & Skenario** | [`docs/design.md`](docs/design.md) | Jenis antarmuka, alur interaksi langkah demi langkah, dan penanganan error. |
| | [`docs/scenario.md`](docs/scenario.md) | Skenario penggunaan (*happy path*, *edge cases*, atau bank konten). |
| **4. Teknis & Sistem** | [`docs/architecture.md`](docs/architecture.md) | Diagram arsitektur, tanggung jawab komponen, & alur data end-to-end. |
| | [`docs/database.md`](docs/database.md) | Model data, struktur entitas, dan kontrak antarmuka/API. |
| | [`docs/technical.md`](docs/technical.md) | Detail tech stack, struktur folder, standar kode, & testing. |
| | [`docs/environment.md`](docs/environment.md) | Prasyarat lokal, variabel lingkungan, matriks lingkungan, dan alur rilis. |
| | [`docs/security.md`](docs/security.md) | Privasi data, kontrol akses, permukaan serangan, & penanganan insiden. |
| **5. Memori & Konteks** | [`docs/memory.md`](docs/memory.md) | Strategi konteks AI: spesifikasi, catatan memori, dan konteks kode. |

---

## Quick Start (Lokal)

*Langkah di bawah adalah contoh; sesuaikan dengan `docs/environment.md` saat penutupan setup.*

1. **Clone repositori & masuk ke direktori proyek:**
   ```bash
   git clone [URL_REPO]
   cd [nama-folder-proyek]
   ```
2. **Salin file environment:**
   ```bash
   cp .env.example .env
   ```
3. **Jalankan layanan infrastruktur:**
   ```bash
   [Contoh: docker compose up -d]
   ```
4. **Instal dependencies secara terisolasi (lihat `docs/rules.md`) dan jalankan aplikasi:**
   * `[Contoh backend: python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt]`
   * `[Contoh frontend: pnpm install && pnpm dev]`
