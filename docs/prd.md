# Product Requirements Document (PRD)

> **Fungsi Dokumen:** Menjelaskan **"Apa"** dan **"Mengapa"** produk ini dibangun dari sudut pandang bisnis dan pengguna. Hindari detail implementasi teknis di sini.
>
> **Status:** `TEMPLATE` *(pilihan: `TEMPLATE` · `DRAFT` · `FINAL` · `N/A`; arti dan prosedurnya di [`setup.md`](setup.md))*

---

## 1. Ringkasan Eksekutif
* **Nama Produk:** `[Nama Produk/Aplikasi]`
* **Versi Dokumen:** `v1.0`
* **Pemilik Produk (Product Owner):** `[Nama]`
* **Ringkasan Masalah:** `[Jelaskan masalah nyata yang dialami pengguna saat ini]`
* **Solusi yang Ditawarkan:** `[Jelaskan bagaimana aplikasi ini menyelesaikan masalah tersebut secara unik]`

## 2. Target Pengguna (User Personas)
| Persona | Deskripsi Singkat | Masalah Utama (Pain Points) | Tujuan (Goals) |
| :--- | :--- | :--- | :--- |
| **Persona 1 (Utama)** | `[Contoh: Pengguna Akhir / Pelanggan]` | `[Masalah yang dihadapi]` | `[Apa yang ingin dicapai]` |
| **Persona 2 (Sekunder)** | `[Contoh: Admin / Operator / Mitra]` | `[Masalah yang dihadapi]` | `[Apa yang ingin dicapai]` |

## 3. Ruang Lingkup Fitur (Scope)
### A. Fitur Wajib (MVP — Fase 1)
*Beri ID unik (`F-01`, `F-02`, dst.); ID ini dirujuk oleh kebutuhan di `srs.md`.*

* **`F-01` [Nama Fitur 1]:** `[Deskripsi singkat nilai bisnis dan perilaku utamanya]`
* **`F-02` [Nama Fitur 2]:** `[Deskripsi singkat nilai bisnis dan perilaku utamanya]`
* **`F-03` [Nama Fitur 3]:** `[Deskripsi singkat nilai bisnis dan perilaku utamanya]`

### B. Di Luar Ruang Lingkup MVP (Out of Scope / Fase Lanjutan)
* `[Fitur yang sengaja ditunda agar MVP cepat rilis]`
* `[Fitur ekspansi fase berikutnya]`

## 4. User Stories Utama
* (`F-01`) Sebagai `[Persona]`, saya ingin `[melakukan aksi]`, agar saya bisa `[mendapatkan manfaat]`.
* (`F-02`) Sebagai `[Persona]`, saya ingin `[melakukan aksi]`, agar saya bisa `[mendapatkan manfaat]`.

## 5. Metrik Keberhasilan (KPI / Success Metrics)
| Metrik | Target MVP | Cara Pengukuran |
| :--- | :--- | :--- |
| `[Contoh: Completion Rate / Activation Rate]` | `[Misal: >= 75%]` | `[Event analytics / Query DB]` |
| `[Contoh: Retention 30 Hari]` | `[Misal: >= 30%]` | `[Cohort tracking]` |
