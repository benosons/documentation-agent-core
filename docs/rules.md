# Rules & Security

> **Fungsi Dokumen:** Aturan wajib bagi developer dan AI coding assistant selama pengembangan, termasuk ketentuan keamanan dan privasi yang harus dipenuhi sistem.
>
> **Status:** `TEMPLATE` *(arti status: [`setup.md`](setup.md))*

---

## 1. Isolasi Dependencies
* **Prinsip:** Semua dependencies terpasang di dalam folder proyek dan versinya terkunci (untuk aplikasi: *lockfile* yang ter-commit; untuk library: rentang versi yang dinyatakan eksplisit). Dilarang instalasi global untuk kebutuhan proyek.
* **Layanan Pendukung:** Layanan yang dibutuhkan saat pengembangan (database, cache, dan sejenisnya) dijalankan terisolasi per proyek, bukan dipasang manual di OS host.
* **Cara Konkretnya:** ditulis di `architecture.md` bagian 6; aturan ini hanya menetapkan batasnya.

## 2. Dokumen Dulu, Kode Kemudian
* **Status Dokumen:** Dilarang menulis kode aplikasi selama masih ada dokumen di `docs/` berstatus `TEMPLATE`; selesaikan dulu prosedur di `setup.md`. Perlakuan untuk dokumen `DRAFT` setelah setup diatur di `setup.md` bagian 8.
* **Patuhi Fase Aktif:** Dilarang menulis kode untuk fitur fase berikutnya selama fase aktif belum lulus syaratnya. Isi fase dan cara pindah fase diatur di `plan.md`.
* **Spec-First:** Setiap perubahan kebutuhan, arsitektur, model data, atau kontrak antarmuka wajib memperbarui file terkait di `docs/` sebelum kodenya diubah.
* **Keterlacakan:** Fitur `F-xx` → kebutuhan `FR-xx`/`NFR-xx` → skenario `SC-xx`/`EC-xx`, semuanya di `prd.md`. Sebutkan ID terkait di deskripsi perubahan; kode tanpa `FR` asal berarti spesifikasinya belum ditulis.

## 3. Standar Kode
* **Tanpa Rahasia di Repositori:** Dilarang menulis API key, password, atau token di dalam kode sumber. Simpan di luar kode (contoh: variabel environment, file `.env` yang tidak di-commit, atau *secret manager*).
* **Hormati Batas Komponen:** Kode tidak boleh melanggar kolom "Tidak Boleh" di `architecture.md` bagian 3.
* **Konvensi Riwayat Perubahan:** `[Contoh: Conventional Commits (feat:, fix:, docs:, refactor:, test:, chore:)]`
* **Aturan Khusus Proyek:** `[Aturan yang spesifik untuk proyek ini, atau "Tidak ada"]`

## 4. Keamanan & Privasi
*Bagian yang tidak relevan diisi `Tidak berlaku — alasan`.*

* **Data yang Dikelola:** `[Jenis data dan tingkat sensitivitasnya. Contoh: data pribadi, data keuangan, hanya data publik, atau "Tidak menyimpan data pemakai"]`
* **Regulasi Acuan:** `[Contoh: undang-undang perlindungan data yang berlaku, kebijakan internal organisasi, atau "Tidak ada"]`
* **Retensi & Penghapusan Data:** `[Berapa lama data disimpan dan bagaimana permintaan hapus dilayani]`
* **Siapa yang Boleh Memakai Sistem:** `[Contoh: publik tanpa akun, pemakai terdaftar, hanya karyawan, hanya pemilik perangkat, atau layanan lain]`
* **Mekanisme Autentikasi:** `[Contoh: sesi login, token berumur pendek, SSO, API key, izin level sistem operasi]`
* **Peran & Hak Akses:** *(nama peran sama dengan persona di `prd.md` bagian 2)*

  | Peran | Hak Akses Utama | Batasan |
  | :--- | :--- | :--- |
  | `[Contoh: pemakai]` | `[Akses data miliknya sendiri]` | `[Tidak bisa akses data pemakai lain]` |
  | `[Contoh: admin]` | `[Manajemen konten & laporan]` | `[Aksinya tercatat di audit log]` |

* **Titik Masuk Input Tak Tepercaya:** `[Dari mana data luar masuk. Contoh: endpoint publik, form, file unggahan, argumen CLI, pesan antrean, file konfigurasi, perangkat/sensor]`
* **Validasi & Pembatasan:** `[Contoh: validasi skema di setiap titik masuk, pembatasan laju, batas ukuran file]`
* **Perlindungan Data Saat Dikirim & Disimpan:** `[Contoh: enkripsi seluruh trafik jaringan, hashing password, enkripsi file lokal]`
* **Ancaman Utama & Mitigasinya:** `[Pakai daftar acuan yang sesuai jenis sistem. Contoh: OWASP Top 10 untuk web, injeksi perintah untuk CLI, akses fisik untuk perangkat]`
* **Pemeriksaan Dependencies:** `[Contoh: pemeriksaan kerentanan berkala, hanya sumber paket resmi]`
* **Wajib Dicatat (Audit Log):** `[Contoh: login gagal berulang, perubahan peran, transaksi, ekspor data]`
* **Dilarang Dicatat:** `[Contoh: kredensial, token, data pribadi yang tidak diperlukan]`
* **Jika Rahasia Bocor:** `[Contoh: ganti segera kunci terkait dan periksa log akses]`

## 5. Batasan AI Coding Assistant
* Titik masuk dan urutan baca di setiap sesi ada di `AGENTS.md` (root); jangan menduplikasi aturan ke sana.
* Kerjakan satu tugas kecil dalam satu waktu, dan jangan mengubah file di luar ruang lingkup tugas tanpa konfirmasi.
* Jangan mengubah status dokumen menjadi `FINAL` tanpa persetujuan pemilik proyek.
* Keputusan harian dicatat di `memory/project-vault/active-context.md`. Keputusan yang mengubah arsitektur secara permanen dipindahkan ke tabel ADR di `architecture.md` bagian 7.
