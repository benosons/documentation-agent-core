# Setup: Mengisi Kit Ini untuk Proyek Baru

> **Fungsi Dokumen:** Prosedur mengubah seluruh placeholder di `docs/` menjadi spesifikasi proyek nyata. Dijalankan sekali di awal proyek, oleh agent AI bersama pengguna. Selama prosedur ini belum selesai, kode aplikasi belum boleh ditulis.
>
> **"Pengguna" di dokumen ini** berarti orang yang bekerja bersama agent dan berhak menyetujui dokumen (pemilik proyek), bukan pengguna akhir produk yang dibangun.

---

## 1. Status Dokumen
Setiap file di `docs/` (kecuali file ini) punya baris `> **Status:**` di kepalanya. Hanya empat nilai yang sah:

| Status | Arti | Boleh jadi dasar kode? |
| :--- | :--- | :--- |
| `TEMPLATE` | Belum diisi; isinya masih placeholder dan contoh bawaan kit. | Tidak |
| `DRAFT` | Sudah diisi, belum disetujui pengguna. | Tidak |
| `FINAL` | Disetujui pengguna. | Ya |
| `N/A` | Tidak relevan untuk proyek ini. Tulis alasannya di baris yang sama: `N/A — alasan`. File tidak dihapus. | Diabaikan |

Cara memeriksa: cari baris yang diawali `> **Status:**` di semua file `docs/`. Contoh di shell POSIX: `grep -rn "^> \*\*Status:\*\*" docs/`; di shell lain pakai pencarian teks yang setara. Baris status hanya memuat satu nilai status, jadi hasilnya bisa dibaca langsung.

Setup selesai jika semua dokumen berstatus `FINAL` atau `N/A`.

**Wajib `FINAL`, tidak boleh `N/A`:** `prd.md`, `srs.md`, `technical.md`, `architecture.md`, `plan.md`, `rules.md`.
**Boleh `N/A`:** sisanya. Contoh: `design.md` untuk proses latar yang tidak dipakai manusia secara langsung, `business.md` untuk eksperimen pribadi. Jika hanya sebagian dokumen yang tidak relevan, isi bagian itu `Tidak berlaku — alasan` dan dokumennya tetap diisi.
**Khusus `database.md`:** hanya boleh `N/A` jika sistem tidak menyimpan data *dan* tidak punya antarmuka yang dipanggil pihak lain. Kontrak persis sebuah antarmuka (endpoint, perintah dan argumen CLI, fungsi publik, kode error) selalu ditulis di `database.md` bagian 3; `design.md` hanya memuat alurnya dari sisi pemakai.

## 2. Aturan Membaca Placeholder
* Teks dalam kurung siku, misalnya `[Nama Fitur]` atau `[Contoh: ...]`, adalah placeholder: ganti seluruhnya, termasuk kurungnya.
* Nama teknologi, diagram, dan baris tabel bawaan kit adalah **contoh**. Ganti atau hapus sesuai bentuk sistem yang dibangun (web, mobile, desktop, CLI, library, layanan data, dan lain-lain).
* **Satu fakta, satu tempat.** Jika suatu hal sudah ditulis di dokumen pemiliknya, dokumen lain cukup merujuk nama file dan ID-nya, tidak menyalin isinya. Topik yang muncul di beberapa dokumen dibagi menurut sudut pandang:

  | Topik | Dokumen dan sudut pandangnya |
  | :--- | :--- |
  | Alur pemakaian | `prd.md` mengapa pemakai membutuhkannya (user story) · `design.md` apa yang dialami pemakai langkah demi langkah · `architecture.md` komponen apa yang bekerja · `scenario.md` cara mengujinya |
  | Perilaku saat gagal | `srs.md` target terukurnya (NFR) · `design.md` apa yang dilihat pemakai · `architecture.md` apa yang dilakukan komponen · `scenario.md` kasus ujinya (EC) |
  | Siapa pemakainya | `prd.md` persona dan kebutuhannya · `security.md` peran dan hak aksesnya, dengan nama yang sama |
  | Layanan pihak ketiga | `srs.md` layanan apa yang dibutuhkan · `architecture.md` batas integrasinya · `business.md` biayanya · `environment.md` variabel konfigurasinya |
  | Teknologi | `technical.md` pilihan dan versinya · `environment.md` cara memasang dan menjalankannya · `rules.md` batas yang tidak boleh dilanggar |
  | Fitur dan waktu | `prd.md` daftar fitur · `plan.md` pembagian ke fase |
  | Keberhasilan | `business.md` nilai bagi penyandang dana · `prd.md` metrik produk (KPI) · `plan.md` syarat lulus fase |
* Judul bagian dan struktur dokumen dipertahankan. Bagian yang tidak relevan diisi `Tidak berlaku — alasan`, bukan dihapus.
* ID (`F-xx`, `FR-xx`, `NFR-xx`, `SC-xx`, `EC-xx`) harus saling merujuk sesuai butir Keterlacakan di `rules.md` bagian 2.

## 3. Langkah Awal (Agent)
1. Periksa status semua dokumen.
2. Jika masih ada `TEMPLATE`, tanyakan kepada pengguna jalur mana yang dipakai:
   * **Jalur A — Wawancara:** agent bertanya, agent yang menulis.
   * **Jalur B — Isi manual:** pengguna yang menulis, agent yang memeriksa.
3. Kedua jalur boleh dicampur per dokumen (misalnya pengguna menulis `prd.md` sendiri, sisanya diwawancarai).
4. Setelah `prd.md` selesai, tentukan bersama pengguna apakah proyek ini butuh dokumen tambahan khusus domain (lihat bagian 9).
5. Setup boleh berlangsung lebih dari satu sesi. Di akhir setiap sesi, catat posisi setup di `memory/project-vault/active-context.md`: dokumen terakhir yang dikerjakan, pertanyaan yang masih terbuka, dan jalur yang dipilih.

## 4. Urutan Pengisian
Dokumen di bawah bergantung pada dokumen di atasnya, jadi kerjakan berurutan.

| No | Dokumen | Menjawab | Bergantung pada |
| :--- | :--- | :--- | :--- |
| 1 | `prd.md` | Apa yang dibangun, untuk siapa, mengapa | — |
| 2 | `business.md` | Bagaimana produk ini menghasilkan nilai/uang | 1 |
| 3 | `srs.md` | Apa yang harus bisa dilakukan sistem, terukur | 1 |
| 4 | `design.md` | Bagaimana pengguna berinteraksi | 1, 3 |
| 5 | `scenario.md` | Bagaimana membuktikan kebutuhan terpenuhi | 3, 4 |
| 6 | `technical.md` | Dibangun dengan apa, standar kodenya | 3 |
| 7 | `architecture.md` | Komponen apa saja dan bagaimana datanya mengalir | 3, 6 |
| 8 | `database.md` | Model data dan kontrak antarmuka | 3, 7 |
| 9 | `security.md` | Apa yang dilindungi dan caranya | 3, 7, 8 |
| 10 | `environment.md` | Cara menjalankan dan merilis | 6, 7 |
| 11 | `plan.md` | Urutan pengerjaan dan syarat pindah fase | 1, 3 |
| 12 | `rules.md` | Aturan wajib selama pengembangan | 6, 10 |

`memory.md` bersifat prosedural, tidak bergantung pada alat tertentu, dan sudah `FINAL` dari kit.

## 5. Jalur A — Wawancara
Untuk setiap dokumen, sesuai urutan di atas:

1. **Tanya relevansi dulu** jika dokumen itu boleh `N/A`. Jika tidak relevan, tandai `N/A — alasan` dan lanjut.
2. **Bertanya dari placeholder.** Placeholder di dokumen itu adalah daftar pertanyaannya. Jangan tanyakan hal yang sudah terjawab oleh dokumen sebelumnya atau oleh jawaban pengguna sebelumnya; turunkan sendiri dan minta konfirmasi.
3. **Sedikit demi sedikit.** Paling banyak tiga pertanyaan per giliran, dengan bahasa pengguna, bukan istilah teknis yang belum mereka pakai.
4. **Jika pengguna tidak tahu atau menyerahkan keputusan,** usulkan satu pilihan konkret beserta alasannya, dan tulis di dokumen dengan awalan `Usulan agent —` sampai disetujui; awalan itu dihapus saat pengguna menyetujui.
5. **Tulis, lalu tandai `DRAFT`.** Tunjukkan ringkasan isi dokumen kepada pengguna.
6. **Setelah pengguna menyetujui, tandai `FINAL`** dan lanjut ke dokumen berikutnya.

Jangan mengarang isi untuk mempercepat. Hal yang belum diputuskan ditulis `Belum diputuskan — [apa yang ditunggu]` dan dokumennya tetap `DRAFT`.

## 6. Jalur B — Isi Manual
Pengguna mengisi dokumen sendiri dan mengubah statusnya menjadi `DRAFT`. Agent lalu memeriksa setiap dokumen `DRAFT`:

1. **Placeholder tersisa.** Cari kurung siku yang belum diganti:
   `grep -rnE --exclude=setup.md '\[[^]x ][^]]*\]([^(]|$)' docs/`
   Perintah ini contoh untuk shell POSIX. Tidak semua hasil adalah placeholder: kurung siku juga sah dipakai di diagram, kode, atau teks biasa (misalnya `perintah [opsi]`); nilai sendiri. Periksa juga `README.md` dan `memory/project-vault/active-context.md` pada penutupan setup.
2. **Contoh bawaan kit yang tertinggal.** Teknologi, tabel, atau endpoint contoh yang tidak cocok dengan isi `technical.md`.
3. **Keterlacakan.** Setiap `F-xx` punya minimal satu `FR-xx`; setiap `FR-xx` berprioritas `Must Have` punya minimal satu skenario.
4. **Pertentangan antar-dokumen.** Misalnya stack di `technical.md` berbeda dengan `environment.md`, atau fitur di `plan.md` tidak ada di `prd.md`.

Laporkan temuan sebagai daftar; jangan memperbaiki diam-diam. Setelah pengguna membereskan atau menyetujui perbaikan agent, tandai `FINAL`.

## 7. Penutupan Setup
Setelah semua dokumen `FINAL` atau `N/A`:

1. Ganti `README.md` milik kit dengan README proyek: timpa `README.md` dengan isi `README.template.md`, hapus `README.template.md`, lalu isi nama proyek, ringkasan, fase aktif, tech stack, dan langkah Quick Start yang sesuai `environment.md`.
2. Singkirkan file milik kit yang bukan bagian proyek: `LICENSE`, `CONTRIBUTING.md`, `CHANGELOG.md`, dan folder `.github/`. Hapus, atau ganti dengan milik proyek jika proyek membutuhkannya (tanyakan lisensi proyek kepada pengguna; jangan mewarisi lisensi kit tanpa keputusan mereka).
3. Sesuaikan `.gitignore` dengan stack di `technical.md`. Jika proyek memakai Git dan repositorinya belum ada, tawarkan kepada pengguna untuk membuatnya.
4. Ubah status Fase 1 di `plan.md` menjadi `In Progress`.
5. Isi `memory/project-vault/active-context.md` dengan fase aktif dan langkah pertama, menggantikan catatan posisi setup.
6. Pastikan tidak ada placeholder tersisa di `README.md` dan `active-context.md`.
7. Mulai pengerjaan sesuai `plan.md`, dengan aturan di `rules.md`.

## 8. Setelah Setup
Dokumen `FINAL` tetap boleh berubah, dengan aturan *spec-first* di `rules.md`: ubah dokumennya dulu, minta persetujuan pengguna, baru ubah kodenya. Selama perubahan belum disetujui, status dokumen kembali ke `DRAFT`.

Dokumen `DRAFT` setelah setup selesai **bukan** tanda untuk mengulang setup. Yang tertahan hanya kode yang bergantung pada perubahan itu; pekerjaan lain boleh berjalan.

## 9. Dokumen Tambahan Khusus Domain
Dua belas dokumen bawaan mencakup kebutuhan umum perangkat lunak. Jika proyek punya aspek penting yang tidak punya tempat di sana, buat dokumen baru di `docs/`; jangan memaksakannya ke dokumen yang tidak cocok.

| Jenis Proyek | Contoh Dokumen Tambahan | Isi |
| :--- | :--- | :--- |
| Data / Machine Learning | `data.md`, `model.md` | Sumber & lisensi dataset, pembagian data, metrik evaluasi, ambang lulus model |
| Embedded / IoT | `hardware.md` | Perangkat target, pin & protokol, batas daya dan memori, cara flashing |
| Game | `game-design.md` | Mekanik inti, aturan, progresi, aset |
| Integrasi / Migrasi | `integration.md` | Sistem asal & tujuan, pemetaan data, rencana cut-over dan rollback |

Aturan dokumen tambahan:

1. Kepala dokumen mengikuti format bawaan: judul, baris `> **Fungsi Dokumen:**`, lalu baris `> **Status:**`, agar ikut terperiksa oleh perintah status.
2. Isinya terukur dan bisa diuji, dengan ID sendiri bila perlu dirujuk (contoh: `DR-01` untuk kebutuhan data).
3. Tambahkan barisnya ke peta navigasi README proyek (`README.template.md` selama setup belum ditutup) dan ke urutan pengisian di bagian 4.
4. Dokumen tambahan tunduk pada aturan yang sama: harus `FINAL` sebelum kode yang bergantung padanya ditulis.
