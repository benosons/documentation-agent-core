# Data Model & Interface Contract

> **Fungsi Dokumen:** Mendefinisikan model data (apa yang disimpan dan bagaimana bentuknya), cara data berubah dari waktu ke waktu, serta kontrak antarmuka antar komponen sistem.
>
> **Status:** `TEMPLATE` *(pilihan: `TEMPLATE` · `DRAFT` · `FINAL` · `N/A`; arti dan prosedurnya di [`setup.md`](setup.md))*

---

## 1. Model Data
* **Bentuk Penyimpanan:** `[Contoh: database relasional, database dokumen, key-value, file lokal, hanya di memori, atau "Tidak menyimpan data"]`

*Diagram di bawah adalah contoh untuk penyimpanan relasional; ganti dengan entitas proyek. Untuk bentuk lain, gambarkan struktur yang setara (dokumen bersarang, susunan file, skema pesan). Untuk sistem tanpa penyimpanan data, isi `Tidak berlaku — alasan` pada bagian 1 dan 2.*

```mermaid
erDiagram
    ENTITAS_A ||--o{ ENTITAS_B : memiliki
    ENTITAS_A {
        id id PK
        string nama
        timestamp dibuat_pada
    }
    ENTITAS_B {
        id id PK
        id entitas_a_id FK
        timestamp dibuat_pada
    }
```

## 2. Spesifikasi Struktur Data Utama
*Ulangi blok ini untuk setiap entitas (tabel, koleksi, jenis file, atau jenis pesan).*

### Entitas: `[nama_entitas]`
| Field | Tipe Data | Aturan | Keterangan |
| :--- | :--- | :--- | :--- |
| `[Contoh: id]` | `[Contoh: UUID]` | `[Contoh: unik, wajib]` | `[Identifier unik]` |
| `[Contoh: dibuat_pada]` | `[Contoh: waktu dengan zona]` | `[Contoh: wajib, otomatis]` | `[Waktu pembuatan]` |

* **Akses Cepat / Indeks:** `[Field yang sering dipakai untuk mencari atau mengurutkan]`
* **Perubahan Struktur:** `[Bagaimana struktur data diubah tanpa merusak data lama. Contoh: alat migrasi, penomoran versi skema, konversi saat dibaca]`

---

## 3. Kontrak Antarmuka / API
*Cara komponen lain atau pihak luar memakai sistem ini: endpoint, perintah, pesan, atau fungsi publik.*

* **Jenis Antarmuka:** `[Contoh: REST, GraphQL, event/pesan, perintah CLI, fungsi library]`
* **Alamat Dasar / Titik Masuk:** `[Contoh: /api/v1, nama perintah CLI, atau nama modul publik]`
* **Format Standar Hasil:** `[Bentuk keluaran yang konsisten untuk sukses dan gagal. Contoh: objek berisi status, data, dan error]`

### Daftar Operasi Utama
| Operasi | Alamat / Nama | Akses | Deskripsi Singkat |
| :--- | :--- | :--- | :--- |
| `[Contoh: POST]` | `[Contoh: /auth/login]` | `[Publik]` | `[Autentikasi pengguna dan penerbitan token]` |
| `[Contoh: GET]` | `[Contoh: /resources]` | `[Perlu login]` | `[Mengambil daftar data dengan paginasi]` |
| `[Contoh: POST]` | `[Contoh: /resources]` | `[Perlu login]` | `[Membuat data baru]` |

* **Aturan Idempotency & Kode Error:** `[Bagaimana operasi berulang ditangani dan bagaimana kegagalan dilaporkan. Contoh: header Idempotency-Key dan kode HTTP 400/401/403/404/422/429/500; atau exit code untuk CLI]`
