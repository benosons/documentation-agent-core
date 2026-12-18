# Master Execution Plan & Roadmap

> **Fungsi Dokumen:** Menjadi peta jalan eksekusi bertahap lengkap dengan **Phase-Gate Rules** (syarat lulus pindah fase) untuk mencegah *scope creep*.
>
> **Status:** `TEMPLATE` *(arti status: [`setup.md`](setup.md))*

---

## 1. Peta Fase Pengerjaan
*Jumlah dan nama fase bebas; tiga fase di bawah adalah pola umum (inti → perluasan → skala). Status yang sah: `Planned`, `In Progress`, `Done`. Hanya satu fase yang boleh `In Progress`.*

| Fase | Nama Fase | Fokus Utama | Target Selesai | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Fase 1** | `[Contoh: Inti / MVP]` | `[Membangun alur inti dan memvalidasinya ke pengguna awal]` | `[Target Tanggal/Minggu]` | `Planned` |
| **Fase 2** | `[Contoh: Perluasan]` | `[Fitur pelengkap yang ditunda dari Fase 1]` | `[Target Tanggal/Minggu]` | `Planned` |
| **Fase 3** | `[Contoh: Skala]` | `[Optimasi performa, integrasi baru, ekspansi]` | `[Target Tanggal/Minggu]` | `Planned` |

---

## 2. Rincian Fase & Phase-Gate Rules
*Setiap butir pekerjaan merujuk ID fitur atau kebutuhan (`F-xx` / `FR-xx`) agar bisa dilacak ke `prd.md` dan `srs.md`.*

### Fase 1: `[Nama Fase]`
* **Yang Dikerjakan (In-Scope):**
  - [ ] `[Contoh: Setup repositori, lingkungan terisolasi, dan infrastruktur lokal]`
  - [ ] `[Contoh: F-01 — implementasi alur inti (FR-01, FR-02)]`
  - [ ] `[Contoh: Uji coba ke pengguna awal]`
* **Yang Dilarang Dikerjakan di Fase Ini (Anti Scope-Creep):**
  * `[Contoh: F-03 dan seluruh fitur yang belum dibutuhkan untuk memvalidasi alur inti]`
* **Kriteria Lulus ke Fase 2 (Exit Criteria):**
  * `[Kriteria terukur. Contoh: seluruh skenario SC/EC untuk FR Fase 1 lulus tanpa bug kritis]`

### Fase 2: `[Nama Fase]`
* **Yang Dikerjakan (In-Scope):**
  - [ ] `[Butir pekerjaan + ID terkait]`
* **Yang Dilarang Dikerjakan di Fase Ini:**
  * `[Butir yang ditunda ke Fase 3]`
* **Kriteria Lulus ke Fase 3 (Exit Criteria):**
  * `[Kriteria terukur]`

### Fase 3: `[Nama Fase]`
* **Yang Dikerjakan (In-Scope):**
  - [ ] `[Butir pekerjaan + ID terkait]`
* **Kriteria Selesai (Exit Criteria):**
  * `[Kriteria terukur]`

## 3. Aturan Pindah Fase
1. Agent mengusulkan pindah fase dengan menunjukkan bukti tiap butir *exit criteria*; pemilik proyek yang memutuskan.
2. Setelah disetujui: ubah status fase lama menjadi `Done` dan fase berikutnya menjadi `In Progress` di tabel bagian 1.
3. Dokumen ini adalah acuan fase aktif. Perbarui `README.md` dan `memory/project-vault/active-context.md` agar sama dengannya.
4. Setelah fase terakhir `Done`, pekerjaan baru memerlukan fase baru di dokumen ini lebih dulu.
