# User, Test & Content Scenarios

> **Fungsi Dokumen:** Menyimpan daftar skenario penggunaan nyata (*happy path*, *edge cases*), skenario pengujian perilaku (*Given-When-Then*), atau bank data/konten terstruktur yang terpisah dari kode program.
>
> **Status:** `TEMPLATE` *(pilihan: `TEMPLATE` · `DRAFT` · `FINAL` · `N/A`; arti dan prosedurnya di [`setup.md`](setup.md))*

---

## 1. Skenario Alur Utama (Happy Path)
### SC-01: `[Nama Alur. Contoh: dari masuk pertama kali sampai hasil pertama]`
* **Menguji:** `[FR-01, FR-02]` *(ID kebutuhan di `srs.md`)*
* **Given (Kondisi Awal):** `[Contoh: pengguna baru pertama kali membuka sistem]`
* **When (Aksi):** `[Contoh: pengguna memberi input yang valid dan menjalankan aksi utama]`
* **Then (Hasil Diharapkan):** `[Contoh: hasil tersimpan, konfirmasi sukses muncul, pengguna melihat keluarannya]`

## 2. Skenario Kasus Khusus (Edge Cases & Error Handling)
| ID | Menguji | Kondisi / Edge Case | Perilaku Sistem yang Diharapkan |
| :--- | :--- | :--- | :--- |
| **EC-01** | `[FR-02]` | `[Contoh: aksi yang sama dikirim dua kali berturut-turut]` | `[Contoh: hanya diproses sekali, tanpa data ganda]` |
| **EC-02** | `[NFR-04]` | `[Contoh: koneksi atau proses terputus di tengah pekerjaan]` | `[Contoh: pekerjaan tersimpan sementara dan dilanjutkan saat pulih]` |
| **EC-03** | `[FR-02]` | `[Contoh: input tidak valid atau melewati batas]` | `[Contoh: ditolak dengan pesan jelas, input lain yang benar tidak hilang]` |

## 3. Bank Konten / Data Seed (Opsional)
*Gunakan bagian ini jika aplikasi memiliki konten terstruktur (misal: daftar pertanyaan, kategori awal, template notifikasi, atau data referensi).*

```json
{
  "version": "1.0",
  "items": [
    {
      "id": "ITEM-01",
      "category": "[Kategori]",
      "title": "[Judul/Prompt]",
      "metadata": {}
    }
  ]
}
```
