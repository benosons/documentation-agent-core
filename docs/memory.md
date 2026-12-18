# Memory & Context Management Strategy

> **Fungsi Dokumen:** Mengatur cara penyimpanan memori, catatan pengembangan, dan konteks kode agar tetap ringan, terstruktur, dan efisien saat bekerja lintas sesi (baik manual maupun dengan AI Assistant).
>
> **Status:** `FINAL` *(pilihan: `TEMPLATE` · `DRAFT` · `FINAL` · `N/A`; arti dan prosedurnya di [`setup.md`](setup.md))*

---

## 1. Arsitektur 3 Lapisan Konteks
*Yang diatur di sini adalah lokasi dan isi tiap lapisan, bukan alatnya. Alat yang disebut hanyalah contoh; tanpa alat khusus pun ketiga lapisan tetap berjalan.*

| Lapisan | Lokasi | Jenis Informasi | Frekuensi Update | Contoh Alat (opsional) |
| :--- | :--- | :--- | :--- | :--- |
| **Lapisan 1: Static Spec** | `docs/` | Spesifikasi produk, arsitektur, DB, & aturan tetap. | Jarang (saat ada perubahan desain) | Editor teks apa pun |
| **Lapisan 2: Dynamic Memory** | `memory/project-vault/` | Konteks aktif harian, log sesi, catatan riset, & keputusan terbaru. | Setiap sesi kerja | Obsidian, Logseq, atau editor teks biasa |
| **Lapisan 3: Code Context** | Indeks lokal milik alat (di luar Git) | Peta relasi fungsi, dependensi file, & pemanggilan simbol kode. | Otomatis saat kode berubah | CodeGraph, LSP/indeks IDE, atau pencarian teks biasa |

---

## 2. Catatan Memori (Lapisan 2)
* **Lokasi:** `memory/project-vault/` *(nama folder tetap; `AGENTS.md` dan `docs/rules.md` merujuk path ini)*.
* **Format:** Markdown polos, agar terbaca oleh manusia, agent, dan alat catatan apa pun tanpa konversi.
* **Struktur Folder:**
  ```text
  memory/project-vault/
  ├── active-context.md    # Ringkasan status saat ini (maks. 1 halaman)
  ├── sessions/            # Log singkat harian (YYYY-MM-DD-topik.md)
  └── archive/             # Catatan fase lama yang sudah selesai
  ```
* **Aturan Git:** File catatan `.md` di-commit ke Git. File state milik alat catatan (tata letak jendela, cache; contoh: `.obsidian/workspace.json`) diabaikan lewat `.gitignore`.

## 3. Konteks Kode (Lapisan 3)
* **Tujuan:** Menghindari pembacaan seluruh repositori secara mentah. Ambil hanya file dan simbol yang relevan dengan tugas aktif.
* **Cara:** Jika tersedia alat pengindeks kode (contoh: CodeGraph), pakai itu lebih dulu. Jika tidak, cari berdasarkan nama simbol atau file, lalu baca hanya bagian yang terkait.
* **Aturan Git:** Folder indeks buatan alat (contoh: `.codegraph/`) masuk `.gitignore` karena bisa dibangun ulang dan membebani ukuran repositori.

## 4. Ritual Kerja Harian (Workflow Efisien)
1. **Mulai Sesi:** Baca `active-context.md` + cek fase di `docs/plan.md` + petakan file target lewat konteks kode (Lapisan 3).
2. **Eksekusi:** Kerjakan 1 tugas kecil secara terfokus sesuai `docs/rules.md`.
3. **Tutup Sesi (2 Menit):** Perbarui `active-context.md` (apa yang selesai, keputusan baru, dan langkah berikutnya).

**Ke mana keputusan dicatat:** keputusan harian masuk ke `active-context.md`. Jika keputusan itu mengubah arsitektur dan berlaku permanen, pindahkan ke tabel ADR di `docs/architecture.md`; `active-context.md` cukup menyimpan yang masih baru.
