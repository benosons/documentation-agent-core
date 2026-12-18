# Setup: Mengisi Kit Ini untuk Proyek Baru

> **Fungsi Dokumen:** Prosedur mengubah seluruh placeholder di `docs/` menjadi spesifikasi proyek nyata. Dijalankan sekali di awal proyek, oleh agent AI bersama pengguna. Selama prosedur ini belum selesai, kode aplikasi belum boleh ditulis.

---

## 1. Status Dokumen
Setiap file di `docs/` (kecuali file ini) punya baris `> **Status:**` di kepalanya. Hanya empat nilai yang sah:

| Status | Arti | Boleh jadi dasar kode? |
| :--- | :--- | :--- |
| `TEMPLATE` | Belum diisi; isinya masih placeholder dan contoh bawaan kit. | Tidak |
| `DRAFT` | Sudah diisi, belum disetujui pengguna. | Tidak |
| `FINAL` | Disetujui pengguna. | Ya |
| `N/A` | Tidak relevan untuk proyek ini. Tulis alasannya di baris yang sama: `N/A — alasan`. File tidak dihapus. | Diabaikan |

Melihat semua status sekaligus: `grep -rn "^> \*\*Status:\*\*" docs/`

Setup selesai jika semua dokumen berstatus `FINAL` atau `N/A`.

**Wajib `FINAL`, tidak boleh `N/A`:** `prd.md`, `srs.md`, `technical.md`, `plan.md`, `rules.md`.
**Boleh `N/A`:** sisanya. Contoh: `design.md` untuk proses latar yang tidak dipakai manusia secara langsung, `business.md` untuk eksperimen pribadi. Jika hanya sebagian dokumen yang tidak relevan, isi bagian itu `Tidak berlaku — alasan` dan dokumennya tetap diisi.

## 2. Aturan Membaca Placeholder
* Teks dalam kurung siku, misalnya `[Nama Fitur]` atau `[Contoh: ...]`, adalah placeholder: ganti seluruhnya, termasuk kurungnya.
* Nama teknologi, diagram, dan baris tabel bawaan kit adalah **contoh**. Ganti atau hapus sesuai bentuk sistem yang dibangun (web, mobile, desktop, CLI, library, layanan data, dan lain-lain).
* Judul bagian dan struktur dokumen dipertahankan. Bagian yang tidak relevan diisi `Tidak berlaku — alasan`, bukan dihapus.
* ID (`F-xx`, `FR-xx`, `NFR-xx`, `SC-xx`, `EC-xx`) harus saling merujuk sesuai `rules.md` bagian Keterlacakan.

## 3. Langkah Awal (Agent)
1. Periksa status semua dokumen.
2. Jika masih ada `TEMPLATE`, tanyakan kepada pengguna jalur mana yang dipakai:
   * **Jalur A — Wawancara:** agent bertanya, agent yang menulis.
   * **Jalur B — Isi manual:** pengguna yang menulis, agent yang memeriksa.
3. Kedua jalur boleh dicampur per dokumen (misalnya pengguna menulis `prd.md` sendiri, sisanya diwawancarai).
4. Setelah `prd.md` selesai, tentukan bersama pengguna apakah proyek ini butuh dokumen tambahan khusus domain (lihat bagian 9).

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
4. **Jika pengguna tidak tahu atau menyerahkan keputusan,** usulkan satu pilihan konkret beserta alasannya, dan catat sebagai usulan agent sampai disetujui.
5. **Tulis, lalu tandai `DRAFT`.** Tunjukkan ringkasan isi dokumen kepada pengguna.
6. **Setelah pengguna menyetujui, tandai `FINAL`** dan lanjut ke dokumen berikutnya.

Jangan mengarang isi untuk mempercepat. Hal yang belum diputuskan ditulis `Belum diputuskan — [apa yang ditunggu]` dan dokumennya tetap `DRAFT`.

## 6. Jalur B — Isi Manual
Pengguna mengisi dokumen sendiri dan mengubah statusnya menjadi `DRAFT`. Agent lalu memeriksa setiap dokumen `DRAFT`:

1. **Placeholder tersisa.** Cari kurung siku yang belum diganti:
   `grep -rnE --exclude=setup.md '\[[^]x ][^]]*\]([^(]|$)' docs/`
   Hasil di dalam blok diagram atau kode bisa jadi sintaks biasa, bukan placeholder; nilai sendiri.
2. **Contoh bawaan kit yang tertinggal.** Teknologi, tabel, atau endpoint contoh yang tidak cocok dengan isi `technical.md`.
3. **Keterlacakan.** Setiap `F-xx` punya minimal satu `FR-xx`; setiap `FR-xx` berprioritas tertinggi punya minimal satu skenario.
4. **Pertentangan antar-dokumen.** Misalnya stack di `technical.md` berbeda dengan `environment.md`, atau fitur di `plan.md` tidak ada di `prd.md`.

Laporkan temuan sebagai daftar; jangan memperbaiki diam-diam. Setelah pengguna membereskan atau menyetujui perbaikan agent, tandai `FINAL`.

## 7. Penutupan Setup
Setelah semua dokumen `FINAL` atau `N/A`:

1. Isi `README.md`: nama proyek, ringkasan, fase aktif, tech stack, dan langkah Quick Start yang sesuai `environment.md`.
2. Isi `memory/project-vault/active-context.md` dengan fase aktif dan langkah pertama.
3. Ubah status Fase 1 di `plan.md` menjadi `In Progress`.
4. Mulai pengerjaan sesuai `plan.md`, dengan aturan di `rules.md`.

## 8. Setelah Setup
Dokumen `FINAL` tetap boleh berubah, dengan aturan *spec-first* di `rules.md`: ubah dokumennya dulu, minta persetujuan pengguna, baru ubah kodenya. Selama perubahan belum disetujui, status dokumen kembali ke `DRAFT`.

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
3. Tambahkan barisnya ke peta navigasi di `README.md` dan ke urutan pengisian di bagian 4.
4. Dokumen tambahan tunduk pada aturan yang sama: harus `FINAL` sebelum kode yang bergantung padanya ditulis.
