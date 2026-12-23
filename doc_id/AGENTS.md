# Instruksi untuk AI Coding Assistant

File ini dibaca otomatis oleh AI assistant di awal sesi. Isinya hanya penunjuk; aturan lengkap ada di `docs/`.

## Langkah pertama di setiap sesi: periksa status dokumen
Cari baris yang diawali `> **Status:**` di semua file `docs/` (contoh: `grep -rn "^> \*\*Status:\*\*" docs/`).

* **Masih ada `TEMPLATE`:** proyek belum selesai disiapkan. Jalankan prosedur di [`docs/setup.md`](docs/setup.md) dan jangan menulis kode aplikasi.
* **Tidak ada `TEMPLATE`, tetapi ada `DRAFT`:** ada perubahan spesifikasi yang menunggu persetujuan pengguna. Selesaikan dokumen itu dulu (lihat `docs/setup.md` bagian 8); jangan menulis kode yang bergantung padanya.
* **Semua `FINAL` atau `N/A`:** lanjut ke bagian di bawah.

## Wajib dibaca sebelum mengedit kode
1. [`docs/rules.md`](docs/rules.md) — aturan wajib & batasan.
2. [`docs/plan.md`](docs/plan.md) — fase aktif dan apa yang dilarang dikerjakan di fase ini.
3. [`memory/project-vault/active-context.md`](memory/project-vault/active-context.md) — status terakhir & langkah berikutnya.

Dokumen lain di `docs/` dibaca sesuai tugas; petanya ada di [`README.md`](README.md) (selama setup belum ditutup: `README.template.md`). Dokumen berstatus `N/A` diabaikan.

## Saat bekerja
* Jika permintaan atau kode bertentangan dengan isi `docs/`, berhenti dan tanyakan kepada pengguna mana yang benar; jangan memilih sendiri.
* Jika jawabannya mengubah spesifikasi (arsitektur, model data, kontrak antarmuka, atau kebutuhan): perbarui dokumen di `docs/` dulu, minta persetujuan, baru ubah kodenya.

## Sebelum menutup sesi
* Perbarui `memory/project-vault/active-context.md`: apa yang selesai, keputusan baru, langkah berikutnya.
