# Development Rules & Guardrails

> **Fungsi Dokumen:** Aturan main wajib yang harus dipatuhi oleh seluruh *developer* maupun *AI coding assistant* selama pengembangan berlangsung.
>
> **Status:** `TEMPLATE` *(arti status: [`setup.md`](setup.md))*

---

## 1. Isolasi Dependencies (Dilarang Instalasi Global)
* **Prinsip:** Semua dependencies terpasang di dalam folder proyek dan versinya terkunci (untuk aplikasi: *lockfile* yang ter-commit; untuk library: rentang versi yang dinyatakan eksplisit). Dilarang instalasi global untuk kebutuhan proyek.
* **Layanan Pendukung:** Layanan yang dibutuhkan saat pengembangan (database, cache, dan sejenisnya) dijalankan terisolasi per proyek, bukan dipasang manual di OS host.
* **Cara Konkretnya:** Alat, perintah pemasangan, dan cara menjalankan layanan ditulis di `docs/environment.md` bagian 1; aturan ini hanya menetapkan batasnya.

## 2. Aturan Phase-Gating & Single Source of Truth
* **Dokumen Dulu, Kode Kemudian:** Dilarang menulis kode aplikasi selama masih ada dokumen di `docs/` berstatus `TEMPLATE`; selesaikan dulu prosedur di `docs/setup.md`. Perlakuan untuk dokumen `DRAFT` setelah setup diatur di `docs/setup.md` bagian 8.
* **Patuhi Fase Aktif:** Dilarang menulis kode untuk fitur fase berikutnya selama fase aktif belum lulus *exit criteria*. Isi fase dan cara pindah fase diatur di `docs/plan.md`.
* **Spec-First:** Setiap perubahan arsitektur, skema database, atau kontrak antarmuka wajib memperbarui file terkait di `docs/` terlebih dahulu sebelum implementasi kode.
* **Keterlacakan (Traceability):** Fitur `F-xx` (`prd.md`) → kebutuhan `FR-xx`/`NFR-xx` (`srs.md`) → skenario `SC-xx`/`EC-xx` (`scenario.md`). Sebutkan ID terkait di deskripsi commit/PR; kode tanpa `FR` asal berarti spesifikasinya belum ditulis.

## 3. Standar Kualitas & Keamanan Kode
* **Tanpa Rahasia di Git:** Dilarang keras melakukan *hardcode* API key, password, atau token di dalam kode sumber. Simpan di luar kode (contoh: variabel environment, file `.env` yang tidak di-commit, atau *secret manager*).
* **Hormati Batas Komponen:** Kode tidak boleh melanggar kolom "Tidak Boleh" di `docs/architecture.md` bagian 2 (misalnya logika inti yang bergantung pada tampilan).
* **Konvensi Riwayat Perubahan:** `[Contoh: Conventional Commits (feat:, fix:, docs:, refactor:, test:, chore:) di Git]`
* **Aturan Khusus Proyek:** `[Tambahkan aturan yang spesifik untuk proyek ini, atau tulis "Tidak ada"]`

## 4. Batasan Khusus AI Coding Assistant
* Ikuti ritual mulai dan tutup sesi di `docs/memory.md` bagian 4.
* Jangan mengubah file di luar ruang lingkup tugas yang diminta tanpa konfirmasi.
* Jangan mengubah status dokumen menjadi `FINAL` tanpa persetujuan pemilik proyek.
* Titik masuk otomatis untuk AI ada di `AGENTS.md` (root); `CLAUDE.md` hanya mengimpornya. Jangan menduplikasi aturan ke sana.
