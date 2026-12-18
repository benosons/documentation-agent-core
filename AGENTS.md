# Instruksi untuk AI Coding Assistant

File ini dibaca otomatis oleh AI assistant di awal sesi. Isinya hanya penunjuk; aturan lengkap ada di `docs/`.

## Langkah pertama di setiap sesi: periksa status dokumen
Jalankan `grep -rn "^> \*\*Status:\*\*" docs/`.

* **Masih ada `TEMPLATE` atau `DRAFT`:** proyek belum selesai disiapkan. Jalankan prosedur di [`docs/setup.md`](docs/setup.md) dan jangan menulis kode aplikasi.
* **Semua `FINAL` atau `N/A`:** lanjut ke bagian di bawah.

## Wajib dibaca sebelum mengedit kode
1. [`docs/rules.md`](docs/rules.md) — aturan wajib & batasan.
2. [`docs/plan.md`](docs/plan.md) — fase aktif dan apa yang dilarang dikerjakan di fase ini.
3. [`memory/project-vault/active-context.md`](memory/project-vault/active-context.md) — status terakhir & langkah berikutnya.

Dokumen lain di `docs/` dibaca sesuai tugas; petanya ada di [`README.md`](README.md). Dokumen berstatus `N/A` diabaikan.

## Saat bekerja
* Perubahan arsitektur, skema database, atau kontrak antarmuka: perbarui dokumen di `docs/` dulu, baru kode.
* Jika isi `docs/` bertentangan dengan kode atau permintaan, berhenti dan tanyakan; jangan memilih sendiri.

## Sebelum menutup sesi
* Perbarui `memory/project-vault/active-context.md`: apa yang selesai, keputusan baru, langkah berikutnya.
