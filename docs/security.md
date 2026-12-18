# Security & Privacy Specification

> **Fungsi Dokumen:** Menetapkan standar keamanan aplikasi, perlindungan data pribadi (privasi), kontrol akses, dan mitigasi risiko umum.
>
> **Status:** `TEMPLATE` *(arti status: [`setup.md`](setup.md))*

---

## 1. Prinsip Privasi & Kepatuhan Data
* **Data yang Dikelola:** `[Jenis data dan tingkat sensitivitasnya. Contoh: data pribadi pengguna, data keuangan, hanya data publik, atau "Tidak menyimpan data pengguna"]`
* **Regulasi Acuan:** `[Contoh: UU PDP Indonesia / GDPR / COPPA jika menargetkan anak / kebijakan internal organisasi / "Tidak ada"]`
* **Data Minimization:** `[Hanya kumpulkan data yang benar-benar diperlukan oleh fitur]`
* **Retensi & Penghapusan Data:** `[Berapa lama data disimpan dan bagaimana mekanisme permintaan hapus akun/data]`

## 2. Identitas & Kontrol Akses
* **Siapa yang Boleh Memakai Sistem:** `[Contoh: publik tanpa akun, pengguna terdaftar, hanya karyawan, hanya pemilik perangkat, atau layanan lain (machine-to-machine)]`
* **Mekanisme Autentikasi:** `[Contoh: sesi login, token berumur pendek, OAuth2/SSO, API key, izin level sistem operasi, atau "Tidak berlaku — alasan"]`
* **Peran & Hak Akses:**
  | Peran | Hak Akses Utama | Batasan |
  | :--- | :--- | :--- |
  | `[Contoh: user]` | `[Akses data miliknya sendiri]` | `[Tidak bisa akses data pengguna lain]` |
  | `[Contoh: admin]` | `[Manajemen konten & laporan agregat]` | `[Wajib 2FA & tercatat di audit log]` |

## 3. Permukaan Serangan & Mitigasi
* **Titik Masuk Input Tak Tepercaya:** `[Dari mana data luar masuk ke sistem. Contoh: endpoint publik, form, file unggahan, argumen CLI, pesan antrean, file konfigurasi, perangkat/sensor]`
* **Perlindungan Data Saat Dikirim & Disimpan:** `[Contoh: TLS untuk seluruh trafik jaringan, hashing password dengan algoritma khusus password, enkripsi file/disk lokal]`
* **Validasi Input & Pembatasan Pemakaian:** `[Contoh: validasi skema di setiap titik masuk, rate limiting, pembatasan asal permintaan, batas ukuran file]`
* **Ancaman Utama & Mitigasinya:** `[Pakai daftar acuan yang sesuai jenis sistem. Contoh: OWASP Top 10 untuk web, OWASP API/Mobile Top 10, injeksi perintah untuk CLI, akses fisik untuk perangkat]`
* **Dependencies & Rantai Pasok:** `[Contoh: pemeriksaan kerentanan berkala, hanya sumber paket resmi]` *(penguncian versi diatur di `rules.md` bagian 1)*

## 4. Manajemen Insiden & Audit
* **Audit Log:** `[Aksi sensitif yang wajib dicatat. Contoh: login gagal berulang, perubahan peran, transaksi, ekspor data]`
* **Yang Dilarang Dicatat:** `[Contoh: kredensial, token, data pribadi yang tidak diperlukan]`
* **Prosedur Kebocoran Rahasia:** `[Contoh: rotasi segera kunci/secret terkait dan evaluasi log akses]`
