# System Architecture

> **Fungsi Dokumen:** Cetak biru tingkat tinggi (*high-level*) mengenai komponen sistem, komunikasi antar komponen, dan alur data *end-to-end*.
>
> **Status:** `TEMPLATE` *(pilihan: `TEMPLATE` · `DRAFT` · `FINAL` · `N/A`; arti dan prosedurnya di [`setup.md`](setup.md))*

---

## 1. Diagram Arsitektur Tingkat Tinggi
*Gunakan Mermaid atau ASCII diagram agar mudah dibaca langsung sebagai teks. Diagram di bawah adalah contoh untuk sistem client-server; ganti seluruhnya sesuai bentuk sistem yang dibangun (satu proses tunggal, pipeline, aplikasi di perangkat, dan lain-lain).*

```mermaid
flowchart LR
    Client[Web / Mobile Client] -->|HTTPS| Gateway[Reverse Proxy]
    Gateway --> API[Backend API Server]
    API --> DB[(Primary Database)]
    API --> Cache[(Cache / Queue)]
    API --> Storage[(Object Storage)]
```

## 2. Pemisahan Tanggung Jawab Komponen
*Satu baris per kotak di diagram. Kolom "Tidak Boleh" menjaga batas antar komponen.*

| Komponen | Tanggung Jawab | Tidak Boleh |
| :--- | :--- | :--- |
| `[Contoh: Antarmuka / Client]` | `[Menampilkan data, menerima input, validasi awal]` | `[Menyimpan aturan bisnis]` |
| `[Contoh: Logika Inti / Service]` | `[Aturan bisnis, otorisasi, pemrosesan data]` | `[Bergantung pada detail tampilan]` |
| `[Contoh: Penyimpanan Data]` | `[Penyimpanan persisten]` | `[Diakses langsung dari antarmuka]` |
| `[Contoh: Integrasi Eksternal]` | `[Komunikasi dengan layanan pihak ketiga]` | `[Membocorkan format pihak ketiga ke logika inti]` |

## 3. Alur Data Kunci (Key Data Flows)
1. **Alur `[Nama Alur Utama]`:** `[Urutan langkah dari pemicu sampai hasil. Contoh: pengguna mengirim input → antarmuka memvalidasi → logika inti memproses → data disimpan → hasil dikembalikan]`
2. **Alur Latar Belakang / Asinkron:** `[Contoh: tugas berat dimasukkan ke antrean → worker mengeksekusi → status diperbarui; atau "Tidak ada"]`
3. **Alur Saat Gagal:** `[Apa yang terjadi jika satu komponen tidak tersedia. Contoh: coba ulang, antre, tampilkan pesan, batalkan seluruh operasi]`

## 4. Keputusan Arsitektur (Architecture Decision Records / ADR)
| Tanggal | Keputusan | Alasan Utama | Konsekuensi / Trade-off |
| :--- | :--- | :--- | :--- |
| `[YYYY-MM-DD]` | `[Contoh: Modular Monolith untuk fase pertama]` | `[Cepat dikembangkan & mudah dirilis]` | `[Perlu disiplin batas antar modul]` |
