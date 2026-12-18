# Panduan Kontribusi

Terima kasih sudah ingin memperbaiki kit ini. Panduan ini berlaku untuk repositori kit, bukan untuk proyek yang dibangun dengan kit.

## Cara Berkontribusi

* **Laporan pemakaian.** Anda memakai kit di sebuah proyek dan menemukan bagian yang membingungkan, tidak cocok, atau membuat agent tersesat. Buka issue dengan template "Laporan pemakaian". Ini kontribusi yang paling dibutuhkan, karena kit ini masih baru dan belum banyak diuji di proyek nyata.
* **Usulan perubahan.** Anda punya gagasan perbaikan. Buka issue dengan template "Usulan perubahan" lebih dulu, supaya arahnya disepakati sebelum Anda menulis.
* **Pull request.** Untuk perbaikan kecil (salah ketik, tautan rusak, kalimat ambigu) boleh langsung. Untuk perubahan isi atau prosedur, rujuk issue yang sudah disepakati.

## Alur Pull Request

1. Fork repositori, lalu buat branch dari `main`.
2. Kerjakan satu perubahan per pull request.
3. Jalankan pemeriksaan di bagian "Sebelum Mengirim".
4. Buka pull request ke `main` dan isi templatenya. Perubahan masuk setelah disetujui pemelihara; tidak ada push langsung ke `main`.
5. Tulis pesan commit dengan format Conventional Commits, misalnya `docs: perjelas aturan N/A di setup.md`.

## Prinsip Isi yang Wajib Dijaga

Pull request yang melanggar salah satu prinsip ini tidak akan digabung, sebaik apa pun isinya.

1. **Netral.** Kit harus bisa dipakai untuk proyek jenis apa pun. Nama teknologi, framework, atau bentuk sistem tertentu hanya boleh muncul di dalam placeholder berlabel `Contoh:`. Jangan menambah aturan atau bagian yang hanya masuk akal untuk satu jenis proyek.
2. **Placeholder, bukan isi.** Dokumen di `docs/` adalah kerangka. Jangan mengisinya dengan spesifikasi proyek sungguhan, termasuk sebagai ilustrasi.
3. **Satu fakta, satu tempat.** Setiap hal punya satu dokumen pemilik; dokumen lain merujuknya. Sebelum menambah bagian, periksa tabel pembagian topik di `docs/setup.md` bagian 2. Jika perubahan Anda menggeser kepemilikan sebuah topik, perbarui tabel itu.
4. **Format kepala tetap.** Setiap file di `docs/` (kecuali `setup.md`) diawali judul, baris `> **Fungsi Dokumen:**`, lalu baris `> **Status:**` yang memuat tepat satu nilai status. Agent bergantung pada format ini.
5. **Path dan nama file tetap.** `AGENTS.md`, `docs/setup.md`, `docs/rules.md`, `docs/plan.md`, dan `memory/project-vault/active-context.md` dirujuk dari banyak tempat. Mengganti namanya berarti memperbarui semua rujukan dalam pull request yang sama.
6. **Bisa diikuti secara harfiah.** Instruksi untuk agent ditulis sehingga dua agent berbeda akan melakukan hal yang sama. Hindari kata seperti "seperlunya" atau "bila dirasa perlu" tanpa kriteria.
7. **Ringkas.** Kit ini dibaca agent di setiap sesi. Setiap kalimat tambahan punya biaya; tambahkan hanya yang mengubah perilaku.

## Sebelum Mengirim

* Semua tautan relatif di file yang Anda ubah mengarah ke file yang ada.
* Setiap rujukan bernomor (misalnya "`plan.md` bagian 3") masih menunjuk bagian yang benar.
* Baris status di semua dokumen masih terbaca: `grep -rn "^> \*\*Status:\*\*" docs/` menghasilkan 13 baris, masing-masing dengan satu nilai status.
* Jika Anda mengubah `docs/setup.md` atau `AGENTS.md`: telusuri prosedur setup dari awal untuk minimal satu jenis proyek yang bukan aplikasi web (misalnya alat CLI), dan tulis hasilnya di deskripsi pull request.
* Tambahkan satu baris di `CHANGELOG.md` di bawah "Belum Dirilis".

## Bahasa

Isi kit ditulis dalam Bahasa Indonesia. Istilah teknis yang lazim dipakai dalam bahasa Inggris (misalnya *commit*, *pull request*, *placeholder*) dibiarkan apa adanya.

## Lisensi Kontribusi

Dengan mengirim kontribusi, Anda setuju kontribusi itu dilisensikan di bawah lisensi MIT yang sama dengan repositori ini.
