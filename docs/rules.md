# Development Rules & Guardrails

> **Fungsi Dokumen:** Aturan main wajib yang harus dipatuhi oleh seluruh *developer* maupun *AI coding assistant* selama pengembangan berlangsung.
>
> **Status:** `TEMPLATE` *(pilihan: `TEMPLATE` · `DRAFT` · `FINAL` · `N/A`; arti dan prosedurnya di [`setup.md`](setup.md))*

---

## 1. Isolasi Dependencies (Dilarang Instalasi Global)
* **Prinsip:** Semua dependencies terpasang di dalam folder proyek dan versinya terkunci lewat *lockfile* yang ter-commit. Dilarang instalasi global untuk kebutuhan proyek.
* **Per Bahasa / Runtime:** `[Contoh: Python → .venv/ lokal, tanpa pip install global · Node.js → node_modules/ lokal via pnpm/npm, tool sekali pakai lewat npx/pnpm dlx · PHP → vendor/ via Composer]`
* **Layanan Infrastruktur:** `[Contoh: database, cache, dan storage dijalankan via docker-compose.yml, bukan instalasi manual di OS host]`

## 2. Aturan Phase-Gating & Single Source of Truth
* **Dokumen Dulu, Kode Kemudian:** Dilarang menulis kode aplikasi selama masih ada dokumen di `docs/` berstatus `TEMPLATE` atau `DRAFT`. Selesaikan dulu prosedur di `docs/setup.md`.
* **Patuhi Fase Aktif:** Dilarang menulis kode untuk fitur fase berikutnya selama fase aktif belum lulus *exit criteria* (lihat `docs/plan.md`).
* **Spec-First:** Setiap perubahan arsitektur, skema database, atau kontrak antarmuka wajib memperbarui file terkait di `docs/` terlebih dahulu sebelum implementasi kode.
* **Keterlacakan (Traceability):** Fitur `F-xx` (`prd.md`) → kebutuhan `FR-xx`/`NFR-xx` (`srs.md`) → skenario `SC-xx`/`EC-xx` (`scenario.md`). Sebutkan ID terkait di deskripsi commit/PR; kode tanpa `FR` asal berarti spesifikasinya belum ditulis.

## 3. Standar Kualitas & Keamanan Kode
* **Tanpa Rahasia di Git:** Dilarang keras melakukan *hardcode* API key, password, atau token di dalam kode sumber. Gunakan variabel environment (`.env`) atau *secret manager*.
* **Pisahkan Logika & Tampilan:** Pisahkan logika bisnis (*service/domain layer*) dari lapisan UI atau *framework* agar mudah diuji dan di-refactor.
* **Konvensi Commit Git:** Gunakan *Conventional Commits* (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
* **Aturan Khusus Proyek:** `[Tambahkan aturan yang spesifik untuk proyek ini, atau tulis "Tidak ada"]`

## 4. Batasan Khusus AI Coding Assistant
* Selalu baca `docs/rules.md`, `docs/plan.md`, dan `memory/project-vault/active-context.md` sebelum mulai mengedit kode.
* Jangan mengubah file di luar ruang lingkup tugas yang diminta tanpa konfirmasi.
* Jangan mengubah status dokumen menjadi `FINAL` tanpa persetujuan pengguna.
* Sebelum menutup sesi, perbarui `memory/project-vault/active-context.md`.
* Titik masuk otomatis untuk AI ada di `AGENTS.md` (root); `CLAUDE.md` hanya mengimpornya. Jangan menduplikasi aturan ke sana.
