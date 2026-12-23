# Catatan Perubahan

Perubahan penting pada kit dicatat di sini. Format mengikuti [Keep a Changelog](https://keepachangelog.com/id-ID/1.1.0/), dan penomoran versi mengikuti [Semantic Versioning](https://semver.org/lang/id/).

Proyek yang sudah menyalin kit tidak ikut berubah saat kit diperbarui; catatan ini membantu memutuskan perubahan mana yang layak dibawa ke proyek tersebut.

## Belum Dirilis

*Belum ada perubahan sejak versi terakhir.*

## 0.2.0 — 2026-12-23

### Diubah
* Dokumen di `docs/` diringkas dari tiga belas menjadi tujuh: `prd.md` kini memuat kebutuhan (`FR`/`NFR`), skenario uji (`SC`/`EC`), dan batasan proyek; `architecture.md` memuat tech stack, standar kode, pengujian, lingkungan, dan rilis; `rules.md` memuat keamanan dan privasi.
* Dokumen wajib `FINAL` menjadi `prd.md`, `architecture.md`, `rules.md`, `plan.md`; `design.md` dan `database.md` boleh `N/A`.
* `plan.md` memakai satu blok rincian yang diulang per fase.

### Dihapus
* `business.md`, `srs.md`, `scenario.md`, `technical.md`, `environment.md`, `security.md`, dan `memory.md` (isinya yang masih dipakai dilebur ke dokumen di atas; ritual sesi ada di `AGENTS.md`).
* Matriks harga, strategi adopsi dan retensi, user stories, bank konten, dan folder `memory/project-vault/sessions/` serta `archive/`.

**Bagi proyek yang sudah memakai 0.1.0:** tidak perlu pindah; perubahan ini hanya memengaruhi salinan kit yang baru.

## 0.1.0 — 2026-12-18

Versi awal.

### Ditambahkan
* Dua belas kerangka spesifikasi netral di `docs/` dan satu dokumen strategi memori.
* Prosedur setup (`docs/setup.md`) dengan dua jalur pengisian: wawancara oleh agent atau isi manual yang diperiksa agent.
* Status dokumen (`TEMPLATE`, `DRAFT`, `FINAL`, `N/A`) yang diperiksa agent di awal setiap sesi.
* Rantai keterlacakan fitur → kebutuhan → skenario (`F-xx` → `FR-xx` → `SC-xx`).
* Titik masuk agent (`AGENTS.md`, `CLAUDE.md`) dan catatan konteks aktif lintas sesi.
* Aturan "satu fakta, satu tempat" beserta pembagian topik antar dokumen.
* Mekanisme menambah dokumen khusus domain.
* README khusus kit, terpisah dari kerangka README proyek (`README.template.md`).
* Lisensi MIT, panduan kontribusi, serta template issue dan pull request.
* Langkah penutupan setup untuk mengganti README kit dan menyingkirkan file milik kit.
