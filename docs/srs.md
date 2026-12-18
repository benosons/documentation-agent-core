# Software Requirements Specification (SRS)

> **Fungsi Dokumen:** Menerjemahkan kebutuhan bisnis dari `prd.md` menjadi spesifikasi sistem yang rinci, terukur, dan dapat diuji (Fungsional & Non-Fungsional).
>
> **Status:** `TEMPLATE` *(arti status: [`setup.md`](setup.md))*

---

## 1. Gambaran Sistem & Batasan Platform
* **Platform Target:** `[Web Desktop / Web Mobile / Native Mobile / PWA / Desktop / CLI / API / Library]`
* **Lingkungan Minimum:** `[Versi terendah yang didukung. Contoh: browser, sistem operasi, runtime, atau perangkat keras]`
* **Bahasa & Lokalisasi:** `[Contoh: Bahasa Indonesia (default), Inggris (opsional)]`

## 2. Kebutuhan Fungsional (Functional Requirements)
*Gunakan kode ID unik (`FR-01`, `FR-02`, dst.) agar mudah dirujuk saat testing. Kolom **Fitur PRD** merujuk ID fitur di `prd.md`; kebutuhan tanpa fitur asal patut dipertanyakan. Skala prioritas: `Must Have` (tanpa ini fase tidak lulus), `Should Have` (penting, boleh menyusul), `Could Have` (jika ada waktu).*

| ID | Fitur PRD | Modul | Spesifikasi Kebutuhan | Prioritas |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | `F-01` | `[Contoh: Akses]` | `[Contoh: Sistem harus memungkinkan pengguna yang berhak untuk masuk]` | Must Have |
| **FR-02** | `F-02` | `[Contoh: Fitur Inti]` | `[Contoh: Sistem harus memproses input pengguna dan menyimpan hasilnya]` | Must Have |
| **FR-03** | `F-03` | `[Contoh: Keluaran]` | `[Contoh: Sistem harus dapat mengekspor ringkasan data ke format yang ditentukan]` | Should Have |

## 3. Kebutuhan Non-Fungsional (Non-Functional Requirements)
*Setiap target harus berupa angka atau kondisi yang bisa diuji. Hapus kategori yang tidak relevan; tambah kategori lain bila perlu (contoh: keamanan, kompatibilitas, pemakaian sumber daya).*

| Kategori | ID | Target / Standar Terukur |
| :--- | :--- | :--- |
| **Performa** | `NFR-01` | `[Contoh: waktu mulai atau muat awal < 2,5 detik pada perangkat target]` |
| **Waktu Respons** | `NFR-02` | `[Contoh: 95% operasi utama selesai < 300 ms]` |
| **Keandalan** | `NFR-03` | `[Contoh: tersedia minimal 99,5% per bulan; atau tidak pernah merusak data saat gagal]` |
| **Ketahanan Gangguan** | `NFR-04` | `[Contoh: input pengguna tidak hilang saat koneksi atau proses terputus sementara]` |
| **Kemudahan Pakai** | `NFR-05` | `[Contoh: memenuhi standar aksesibilitas yang berlaku; pesan bantuan tersedia di setiap perintah]` |

## 4. Integrasi Eksternal & Ketergantungan
* **Layanan Pihak Ketiga:** `[Contoh: pembayaran, pengiriman pesan, penyimpanan file, analitik; atau "Tidak ada"]`
* **Asumsi & Batasan:** `[Tuliskan batasan teknis atau operasional yang harus dipahami sejak awal]`
