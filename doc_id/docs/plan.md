# Execution Plan

> **Fungsi Dokumen:** Peta pengerjaan bertahap beserta syarat lulus tiap fase, untuk mencegah pekerjaan melebar di luar fase aktif.
>
> **Status:** `TEMPLATE` *(arti status: [`setup.md`](setup.md))*

---

## 1. Peta Fase
*Jumlah dan nama fase bebas; proyek kecil boleh satu fase. Status yang sah: `Planned`, `In Progress`, `Done`. Hanya satu fase yang boleh `In Progress`.*

| Fase | Nama Fase | Fokus Utama | Target Selesai | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Fase 1** | `[Contoh: Inti]` | `[Membangun alur inti dan memvalidasinya ke pemakai awal]` | `[Tanggal / minggu, atau "-"]` | `Planned` |
| **Fase 2** | `[Contoh: Perluasan]` | `[Fitur pelengkap yang ditunda dari Fase 1]` | `[Tanggal / minggu, atau "-"]` | `Planned` |

## 2. Rincian Fase
*Ulangi blok di bawah untuk setiap fase. Setiap butir pekerjaan merujuk ID fitur atau kebutuhan di `prd.md`.*

### Fase 1: `[Nama Fase]`
* **Yang Dikerjakan:**
  - [ ] `[Contoh: menyiapkan repositori dan lingkungan terisolasi]`
  - [ ] `[Contoh: F-01 — alur inti (FR-01)]`
* **Yang Dilarang Dikerjakan di Fase Ini:**
  * `[Contoh: F-02 dan seluruh fitur yang belum dibutuhkan untuk memvalidasi alur inti]`
* **Syarat Lulus:**
  * `[Kriteria terukur. Contoh: seluruh skenario SC/EC untuk kebutuhan Fase 1 lulus tanpa bug kritis]`

## 3. Aturan Pindah Fase
1. Agent mengusulkan pindah fase dengan menunjukkan bukti tiap butir syarat lulus; pemilik proyek yang memutuskan.
2. Setelah disetujui: ubah status fase lama menjadi `Done` dan fase berikutnya menjadi `In Progress` di tabel bagian 1.
3. Dokumen ini adalah acuan fase aktif. Perbarui `README.md` dan `memory/project-vault/active-context.md` agar sama dengannya.
4. Setelah fase terakhir `Done`, pekerjaan baru memerlukan fase baru di dokumen ini lebih dulu.
