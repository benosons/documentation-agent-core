# Documentation Agent Core

Starter kit dokumentasi untuk membangun aplikasi atau sistem apa pun bersama agent AI.

Kit ini berisi kerangka spesifikasi yang masih kosong beserta prosedur mengisinya. Salin ke proyek baru, isi bersama agent (diwawancarai atau menulis sendiri), dan agent baru menulis kode setelah spesifikasinya Anda setujui. Isinya tidak terikat pada bahasa pemrograman, framework, atau jenis sistem tertentu.

## Untuk Siapa

* Developer atau tim yang membangun perangkat lunak dengan bantuan AI coding assistant dan ingin agent bekerja dari spesifikasi tertulis, bukan dari tebakan.
* Proyek jenis apa pun: web, mobile, desktop, CLI, library, layanan backend, sistem internal.

## Cara Kerjanya

* **Status dokumen.** Setiap dokumen di `docs/` berstatus `TEMPLATE`, `DRAFT`, `FINAL`, atau `N/A`. Agent memeriksa status ini di awal setiap sesi dan tidak menulis kode selama spesifikasi belum disetujui.
* **Dua cara mengisi.** Agent mewawancarai Anda dan menulis dokumennya, atau Anda menulis sendiri lalu agent memeriksanya.
* **Keterlacakan.** Fitur (`F-xx`) diturunkan menjadi kebutuhan (`FR-xx`), lalu menjadi skenario uji (`SC-xx`), sehingga setiap baris kode bisa dilacak ke alasan bisnisnya.
* **Pengerjaan bertahap.** Fase dan syarat lulusnya ditulis di depan, sehingga agent tidak mengerjakan fitur yang belum waktunya.
* **Memori lintas sesi.** Satu file konteks aktif diperbarui di akhir setiap sesi, sehingga sesi berikutnya tidak mulai dari nol.

## Memulai

1. Salin isi repositori ini sebagai folder proyek baru, tanpa folder `.git`-nya, lalu buat repositori sendiri bila memakai Git.
2. Buka folder itu di AI coding assistant dan kirim pesan: **"Mulai setup proyek."** Assistant membaca [`AGENTS.md`](AGENTS.md), mendapati dokumen masih berstatus `TEMPLATE`, lalu menjalankan [`docs/setup.md`](docs/setup.md).
   * `AGENTS.md` dibaca otomatis oleh banyak assistant; `CLAUDE.md` membuat Claude Code ikut membacanya. Jika assistant Anda tidak membaca keduanya, awali pesan dengan: "Baca AGENTS.md dan ikuti."
3. Pilih cara mengisi, boleh dicampur per dokumen:
   * **Diwawancarai agent:** jawab pertanyaannya; agent yang menulis dokumen.
   * **Mengisi sendiri:** ganti placeholder di dokumen, ubah baris statusnya dari `TEMPLATE` menjadi `DRAFT`, lalu minta agent memeriksa.
4. Setujui tiap dokumen agar statusnya menjadi `FINAL`. Setelah semua `FINAL` atau `N/A`, agent menutup setup: mengganti README ini dengan README proyek Anda, menyingkirkan file milik kit, lalu mulai mengerjakan Fase 1.

## Isi Kit

| Lokasi | Isi |
| :--- | :--- |
| [`AGENTS.md`](AGENTS.md), [`CLAUDE.md`](CLAUDE.md) | Titik masuk agent AI. |
| [`docs/setup.md`](docs/setup.md) | Prosedur mengisi kit, arti status, dan pembagian topik antar dokumen. |
| `docs/` lainnya | Enam kerangka spesifikasi: produk & kebutuhan, desain, arsitektur, data, aturan & keamanan, dan rencana. Petanya ada di [`README.template.md`](README.template.md). |
| [`README.template.md`](README.template.md) | Kerangka README untuk proyek Anda; menggantikan file ini saat setup ditutup. |
| `memory/project-vault/` | Catatan konteks aktif lintas sesi. |

File `LICENSE`, `CONTRIBUTING.md`, `CHANGELOG.md`, dan folder `.github/` adalah milik kit, bukan bagian dari proyek Anda; semuanya disingkirkan saat setup ditutup.

## Berkontribusi

Laporan pemakaian adalah kontribusi yang paling berharga: jenis proyek yang Anda bangun, bagian setup yang membingungkan, dan placeholder yang tidak cocok. Lihat [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Lisensi

[MIT](LICENSE). Dokumen yang Anda hasilkan dengan mengisi kit ini sepenuhnya milik Anda, dan tidak perlu mencantumkan lisensi atau atribusi kit.
