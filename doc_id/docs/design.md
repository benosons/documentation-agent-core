# Interface & Interaction Design

> **Fungsi Dokumen:** Panduan pengalaman pemakai: jenis antarmuka, alur interaksi langkah demi langkah, dan perilaku sistem saat merespons, sebelum masuk ke implementasi. Berlaku untuk antarmuka apa pun yang dipakai manusia, baik layar, perintah, maupun API yang dipakai developer. Dokumen ini memuat pengalaman dari sisi pemakai; kontrak persisnya (nama operasi, argumen, format hasil, kode error) ada di `database.md` bagian 3.
>
> **Status:** `TEMPLATE` *(arti status: [`setup.md`](setup.md))*

---

## 1. Bentuk Interaksi & Prinsip Desain
* **Bentuk Interaksi:** `[Bagaimana pemakai berinteraksi pada platform target di prd.md bagian 4. Contoh: layar sentuh, layar dengan mouse/keyboard, perintah teks, pemanggilan dari kode, suara]`
* **Karakter / Tone:** `[Contoh: bersih dan ringkas, ramah, formal, playful]`
* **Identitas Visual:** *(isi `Tidak berlaku — alasan` untuk antarmuka non-visual)*
  * Warna Utama & Kegunaannya: `[Contoh: primary, aksen, latar, status sukses/peringatan/error]`
  * Tipografi: `[Font judul & font isi]`
* **Tautan Rancangan:** `[URL wireframe / mockup / contoh keluaran, atau "Tidak ada"]`

## 2. Alur Interaksi Langkah demi Langkah (End-to-End)
*Satu baris per langkah yang dialami pemakai: layar, perintah, atau pemanggilan.*

| No | Langkah (Layar / Perintah / Pemanggilan) | Aktor | Input & Aksi Utama | Hasil / Langkah Berikutnya |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `[Contoh: titik masuk pertama]` | `[Contoh: pengguna baru]` | `[Apa yang dilihat/diketik/dikirim]` | `[Apa yang terjadi lalu ke mana]` |
| **2** | `[Contoh: tampilan utama]` | `[Contoh: pengguna]` | `[Aksi utama yang tersedia]` | `[Hasil & langkah lanjut]` |
| **3** | `[Contoh: alur inti]` | `[Contoh: pengguna]` | `[Input data, interaksi utama]` | `[Konfirmasi / keluaran akhir]` |

## 3. Spesifikasi Interaksi
* **Konteks Pemakaian & Perbedaannya:** `[Di mana dan dengan apa sistem dipakai, serta apa yang berbeda di tiap konteks. Contoh: desktop dengan mouse/keyboard vs ponsel dengan sentuhan; terminal interaktif vs dipanggil dari skrip]`
* **Umpan Balik Sistem:** `[Bagaimana pemakai tahu sistem sedang bekerja, berhasil, atau menunggu. Contoh: indikator proses, pesan konfirmasi, keadaan kosong]`
* **Cara Memenuhi Target Kemudahan Pakai:** `[Rancangan yang dipakai untuk memenuhi NFR terkait di prd.md bagian 4. Contoh: kontras warna, ukuran area sentuh, navigasi keyboard, teks bantuan, keluaran yang bisa dibaca mesin]`

## 4. Penanganan Error di Antarmuka
* **Prinsip Pesan Error:** `[Contoh: jelas, sopan, tanpa kode teknis mentah, menyebut apa yang bisa dilakukan pemakai]`
* **Kondisi Terganggu:** `[Perilaku saat koneksi putus, lambat, atau proses terhenti. Contoh: pemberitahuan status, coba ulang otomatis, lanjutkan dari titik terakhir]`
