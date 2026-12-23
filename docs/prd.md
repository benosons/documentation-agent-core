# Product & Requirements

> **Fungsi Dokumen:** Menjelaskan apa yang dibangun, untuk siapa, mengapa, dalam batasan apa, dan bagaimana membuktikan hasilnya benar: fitur, kebutuhan terukur, dan skenario ujinya. Tanpa detail implementasi.
>
> **Status:** `TEMPLATE` *(arti status: [`setup.md`](setup.md))*

---

## 1. Ringkasan & Batasan Proyek
* **Nama Produk:** `[Nama produk / sistem]`
* **Jenis Proyek:** `[Produk komersial / Pesanan klien / Sistem internal organisasi / Open source / Riset atau eksperimen]`
* **Pemilik & Pengambil Keputusan:** `[Siapa yang membiayai dan siapa yang memutuskan prioritas]`
* **Masalah:** `[Masalah nyata yang dialami pemakai saat ini]`
* **Solusi:** `[Bagaimana sistem ini menyelesaikannya, dan mengapa tidak memakai solusi yang sudah ada]`
* **Batas Anggaran & Waktu:** `[Batasan yang memengaruhi keputusan teknis. Contoh: tenggat, biaya berjalan maksimum per bulan; atau "Tidak ada"]`
* **Perawatan Setelah Rilis:** `[Siapa yang merawat dan memperbaiki bug]`

## 2. Pemakai (Personas)
| Persona | Deskripsi Singkat | Masalah Utama | Tujuan |
| :--- | :--- | :--- | :--- |
| **Persona 1 (Utama)** | `[Contoh: pengguna akhir / pelanggan / developer pemakai library]` | `[Masalah yang dihadapi]` | `[Apa yang ingin dicapai]` |
| **Persona 2 (Sekunder)** | `[Contoh: admin / operator / mitra; hapus baris ini jika tidak ada]` | `[Masalah yang dihadapi]` | `[Apa yang ingin dicapai]` |

## 3. Ruang Lingkup
### A. Daftar Fitur
*Semua fitur yang akan dibangun, tanpa pembagian waktu; fitur mana dikerjakan di fase mana ditetapkan di `plan.md`. Beri ID unik (`F-01`, `F-02`, dst.).*

* **`F-01` [Nama Fitur 1]:** `[Nilai bagi pemakai dan perilaku utamanya]`
* **`F-02` [Nama Fitur 2]:** `[Nilai bagi pemakai dan perilaku utamanya]`

### B. Di Luar Ruang Lingkup
* `[Hal yang sengaja tidak dibangun, beserta alasannya]`
* `[Hal yang sering dikira termasuk, padahal tidak]`

## 4. Kebutuhan Sistem
* **Platform Target:** `[Web Desktop / Web Mobile / Native Mobile / Desktop / CLI / API / Library / Perangkat]`
* **Lingkungan Minimum:** `[Versi terendah yang didukung. Contoh: browser, sistem operasi, runtime, atau perangkat keras]`
* **Bahasa & Lokalisasi:** `[Contoh: Bahasa Indonesia (default), Inggris (opsional)]`
* **Layanan Pihak Ketiga yang Dibutuhkan:** `[Contoh: pembayaran, pengiriman pesan, penyimpanan file; atau "Tidak ada"]`
* **Asumsi & Batasan Lain:** `[Batasan teknis atau operasional yang harus dipahami sejak awal]`

### A. Kebutuhan Fungsional
*Kolom **Fitur** merujuk ID di bagian 3; kebutuhan tanpa fitur asal patut dipertanyakan. Skala prioritas: `Must Have` (tanpa ini fase tidak lulus), `Should Have` (penting, boleh menyusul), `Could Have` (jika ada waktu).*

| ID | Fitur | Spesifikasi Kebutuhan | Prioritas |
| :--- | :--- | :--- | :--- |
| **FR-01** | `F-01` | `[Contoh: Sistem harus memproses input pemakai dan menyimpan hasilnya]` | Must Have |
| **FR-02** | `F-02` | `[Contoh: Sistem harus dapat mengekspor ringkasan data ke format yang ditentukan]` | Should Have |

### B. Kebutuhan Non-Fungsional
*Setiap target berupa angka atau kondisi yang bisa diuji. Hapus kategori yang tidak relevan; tambah bila perlu (contoh: kompatibilitas, pemakaian sumber daya).*

| ID | Kategori | Target Terukur |
| :--- | :--- | :--- |
| `NFR-01` | **Performa** | `[Contoh: 95% operasi utama selesai < 300 ms pada perangkat target]` |
| `NFR-02` | **Keandalan** | `[Contoh: tersedia minimal 99,5% per bulan; atau tidak pernah merusak data saat gagal]` |
| `NFR-03` | **Ketahanan Gangguan** | `[Contoh: input pemakai tidak hilang saat koneksi atau proses terputus sementara]` |
| `NFR-04` | **Kemudahan Pakai** | `[Contoh: memenuhi standar aksesibilitas yang berlaku; pesan bantuan tersedia di setiap perintah]` |

## 5. Skenario Uji
*Setiap kebutuhan `Must Have` punya minimal satu skenario. Baris **Menguji** merujuk ID di bagian 4.*

### SC-01: `[Nama alur utama. Contoh: dari masuk pertama kali sampai hasil pertama]`
* **Menguji:** `[FR-01]`
* **Given (Kondisi Awal):** `[Contoh: pemakai baru pertama kali membuka sistem]`
* **When (Aksi):** `[Contoh: pemakai memberi input yang valid dan menjalankan aksi utama]`
* **Then (Hasil Diharapkan):** `[Contoh: hasil tersimpan dan konfirmasi sukses muncul]`

### Kasus Khusus & Kegagalan
| ID | Menguji | Kondisi | Perilaku yang Diharapkan |
| :--- | :--- | :--- | :--- |
| **EC-01** | `[FR-01]` | `[Contoh: input tidak valid atau melewati batas]` | `[Contoh: ditolak dengan pesan jelas, input lain yang benar tidak hilang]` |
| **EC-02** | `[NFR-03]` | `[Contoh: koneksi atau proses terputus di tengah pekerjaan]` | `[Contoh: pekerjaan dilanjutkan saat pulih, tanpa data ganda]` |

## 6. Metrik Keberhasilan
| Metrik | Target | Cara Pengukuran |
| :--- | :--- | :--- |
| `[Contoh: persentase pemakai yang menyelesaikan alur utama; waktu yang dihemat per tugas]` | `[Contoh: >= 75%]` | `[Contoh: pencatatan kejadian, query data, survei]` |
