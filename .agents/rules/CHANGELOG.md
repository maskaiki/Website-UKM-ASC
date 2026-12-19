# Catatan Rilis Website UKM ASC UM (`CHANGELOG`)

Seluruh rilis resmi memakai standar penomoran **CalVer + Commit Bulanan (`vYYYY.MM.CC`)** sesuai panduan di [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## `v2026.12.09` (Finalisasi Rilis Perdana — Desember 2026)
**Folder Aktif:** [`v2026.12/`](../../v2026.12/) · **Tag Git:** `v2026.12.09` · **Status:** Siap *fork* resmi ke `ukmasc/Website-UKM-ASC`

- `[00_header]`: Menyelaraskan teks menu navigasi laci `04` menjadi `Capaian Prestasi (42)`.
- Mengompilasi ulang [`index.standalone.html`](../../index.standalone.html) melalui `build.py` serta memverifikasi integritas (`0 error, 0 warning`).

---

## `v2026.12` (Rilis Produksi Aktif — Desember 2026)
**Folder Aktif:** [`v2026.12/`](../../v2026.12/) · **Status:** Rilis produksi aktif & siap *backup* GitHub Pages (`github.io`)

- **Pembaruan Struktur & Kebersihan Repositori:**
  - Memusatkan 10 modul produksi mandiri siap Divi Builder ke [`v2026.12/`](../../v2026.12/) dengan penamaan berurutan (`00_header.html`, `01_profil.html`, `02a_scroll_asc.html`, `02b_visi_misi.html`, `03_pembinaan.html`, `04_struktur_organisasi.html`, `05a_prestasi.html`, `05b_prestasi_input.html`, `06_kabinet.html`, `07_link_medsos.html`).
  - Mengarsipkan versi awal beserta komponen nonaktif (`07_faq_kontak.html`, `09_footer.html`) ke [`archive/v1/`](../../archive/v1/).
  - Memisahkan aset dokumentasi (`docs/`) keluar dari GitHub agar repositori murni kode sumber ringan dan memasang header/footer resmi di [`branding/`](../../branding/) untuk [`README.md`](../../README.md).
  - Menambahkan aturan baku pengembangan AI/Developer di [`asc_design_system.md`](asc_design_system.md) dan [`CONTRIBUTING.md`](CONTRIBUTING.md).
- **Pembaruan Konten & Kaidah Kebahasaan:**
  - Menyajikan `42` data capaian pada `05a_prestasi.html` beserta formulir ajakan pelaporan pada `05b_prestasi_input.html`, `10` bidang pembinaan pada `03_pembinaan.html`, serta `8` panel kabinet & departemen pada `06_kabinet.html` menggunakan URL media Google Drive.
  - Penyelarasan penuh teks UI, narasi, dan data dengan kaidah **KBBI VI & EYD V** serta pengamanan anti-blokir WAF Divi.

---

## `v1` (Arsip Awal — 2026)
**Lokasi Arsip:** [`archive/v1/`](../../archive/v1/)

- Versi rintisan awal sebelum penyatuan tata letak *White-First Editorial* + *Obsidian–Emerald*, migrasi aset penuh ke Google Drive, dan penyempurnaan kaidah kebahasaan.

---

### Templat Rilis Bulanan Berikutnya (Salin saat tutup bulan)
```markdown
## `v2027.01.CC` — Januari 2027
- [kode_section] ...
```
