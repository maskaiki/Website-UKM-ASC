# Aturan Kerja, Desain, & Versioning Website UKM ASC UM

Dokumen ini menjadi pedoman wajib bagi **seluruh AI *coding agent*** maupun **developer/pengurus generasi berikutnya** yang mengembangkan atau memelihara repositori Website UKM Al-Qur’an Study Club (ASC) Universitas Negeri Malang.

---

## 1. Aturan Versi, Struktur Folder, & Arsip (`Opsi 1 — vYYYY.MM.CC`)

- **Folder Produksi Tetap per Tahun/Periode di Root:** Root repositori hanya memuat **1 folder rilis aktif** per tahun/kabinet (saat ini `v2026.12/`, periode kepengurusan berikutnya `v2027/`). Jangan mengganti nama folder aktif setiap *commit* harian/bulanan agar tautan `index.html`, `build.py`, dan cadangan GitHub Pages (`github.io`) selalu stabil.
- **Folder Arsip Bertumpuk (`archive/`):** Seluruh versi periode/tahun terdahulu disimpan rapi di `archive/` (contoh: `archive/v1/`, kelak `archive/v2026.12.07/`, `archive/v2027.12.XX/`).
- **Format Versi Resmi `vYYYY.MM.CC` (untuk Git Tag, GitHub Release, `CHANGELOG.md`, & Badge `README.md`):**
  - `YYYY` = Tahun kalender 4 digit (`2026`, `2027`, dst.).
  - `MM` = Bulan 2 digit (`01`–`12`, selalu pakai nol di depan).
  - `CC` = Urutan/jumlah *commit* GitHub selama periode bulan tersebut (`01`, `02`, ..., `31`, ..., reset ke `01` tiap ganti bulan).
  - Contoh baca: **`v2027.02.31`** = rilis tahun **2027** bulan **Februari** pada *commit* ke-**31** di bulan itu.
- **Menghitung Angka Commit Bulan Berjalan:**
  ```bash
  git rev-list --count --since="YYYY-MM-01" --before="YYYY-MM-NEXT-01" HEAD
  ```
- **Prosedur Rilis Bulanan & Ganti Periode/Tahun (lihat juga `.agents/rules/CONTRIBUTING.md`):**
  1. **Tutup Bulan (Git Tag & Changelog):** Hitung `CC` bulan berjalan, catat ringkasan perubahan di `.agents/rules/CHANGELOG.md`, perbarui badge di `README.md`, lalu buat Git Tag `vYYYY.MM.CC` agar GitHub otomatis menyimpan snapshot ZIP di tab **Releases**.
  2. **Ganti Tahun / Periode Kabinet:** Arsipkan folder aktif yang selesai ke `archive/vYYYY.MM.CC/` (mis. `archive/v2026.12.07/`), buat folder aktif baru `vYYYY/` (mis. `v2027/`), lalu perbarui path di `index.html`, `build.py` (`SECTIONS_DIR`), `.agents/rules/CONTRIBUTING.md`, dan `README.md`.
  3. **Format Commit:** Gunakan `[kode_section] ringkasan singkat` (misal `[05a_prestasi] tambah 6 data prestasi MTQ`).
  4. **Urutan File:** Pertahankan `00_header.html`, `01_profil.html`, `02a_...`, `02b_...`, `03_...`, `04_...`, `05a_...`, `05b_...`, `06_...`, `07_...` (pakai sufiks `a`/`b`, tanpa celah nomor).

---

## 2. Sistem Desain & Tipografi

- **Konsep Visual:** Editorial *White-First* (bersih, kontras tinggi) dipadukan blok aksen gelap *Obsidian–Emerald*.
- **Tipografi:** `Plus Jakarta Sans` (UI, body, metrik) dan `Geist` (heading raksasa & *display*), dimuat secara idempoten melalui `<link id="asc-fonts">` di `document.head`.
- **Palet Warna Resmi:**
  - Latar terang: `#f6f5f0` (alabaster) dan `#ffffff` (kartu)
  - Teks utama & sekunder: `#09131c`, `#1e2d3b`, `#273545`
  - Latar gelap: `#091f17`, `#07140f`, `#063726`
  - Aksen hijau & emas: `#0d5c3f` (`--emerald-700`), `#127852`, `#10b981`; emas `#e5c166` (latar gelap) dan `#b8860b` (latar terang)
- **Geometri Konsisten:** Radius `16px` untuk kartu/kontainer besar, `8px` untuk tombol/`pill`/lencana, serta garis batas `1px–1.5px solid rgba(9, 19, 28, 0.12)`.

---

## 3. Standar WordPress (Divi / Elementor) & Firewall WAF

- **Mandiri 1 File per Modul:** Setiap komponen `00`–`07` di folder aktif harus lengkap (CSS terlingkup `#section-id` + HTML + `<script>` IIFE `'use strict'`) dan siap *copy-paste* ke modul **Code**/**Fullwidth Code** Divi Builder atau widget **HTML** Elementor.
- **Penjagaan Warna Divi:** Tambahkan prefiks `#section-id` dan `!important` pada properti `color` untuk tag `h1–h6`, `p`, dan `a` di atas latar gelap agar tidak tertimpa gaya global tema Divi.
- **Penjagaan Fixed & Sticky Divi:** Elemen header `fixed` atau trek `position: sticky` wajib membebaskan kontainer leluhur Divi (`.et_pb_section`, `.et_pb_row`, `.et_pb_column`, `.et_pb_module`, `.et_pb_code_inner`) dengan `overflow: visible !important` dan reset `transform` seperlunya.
- **Aturan Anti-Blokir Cloudflare/ModSecurity WAF:**
  - **Dilarang** menulis `window.location` atau `document.body.appendChild` di dalam file modul aktif (`00`–`07`).
  - Gunakan `<a target="_blank" rel="noopener noreferrer">` untuk tautan eksternal dan `document.head.appendChild` untuk loader font.
- **Keamanan `<em>` di Konten Dinamis:** Gunakan helper ter-*escape* (`safeRich()`) untuk merender tag `<em>...</em>` dan `plainText()` sebelum mengisi atribut `alt`, `title`, `aria-label`, atau `data-*`. Hindari menempatkan `<em>` langsung sebagai *child* elemen `display: inline-flex` tanpa pembungkus `<span>`.

---

## 4. Kaidah Kebahasaan Wajib (KBBI VI & EYD V)

- Gunakan apostrof lengkung `’` (`Al-Qur’an`, `Qur’ani`, `Khudama’`, `Muroja’ah`, `Ta’aruf`), bukan apostrof lurus `'`.
- Utamakan kata baku & bentuk terikat sesuai KBBI VI: `Nonakademik` (bukan `Non-Akademik`), `nonformal`, `standardisasi`, `sahih`, `fikih`, `problematika`, `formulir`, `di sini` (dipisah), `kerja sama` (dipisah).
- Istilah asing/Arab yang belum terserap KBBI wajib dimiringkan dengan `<em>...</em>` (`<em>khidmah</em>`, `<em>Khudama’</em>`, `<em>fashohah</em>`, `<em>Public Speaking</em>`). Nama kitab suci (`Al-Qur’an`), kata serapan KBBI (`musabaqah`, `dakwah`, `tafsir`, `fikih`, `presenter`, `khat`), serta nama diri lembaga/acara ditulis tegak.
- Tanda pisah *en dash* `–` tanpa spasi untuk rentang waktu/wilayah (`16.00–17.00 WIB`, `Sukun–Klojen`); garis miring `/` tanpa spasi (`Juara 1/Emas`, `Peringkat/Penghargaan`).

---

## 5. Kebijakan Kebersihan GitHub & Media Aset

- **Bebas Berkas Berat di GitHub:** Dilarang menyimpan foto kegiatan, tangkapan layar, PDF, DOCX, CSV, ZIP, atau video (`.mp4`) ke repositori GitHub. Semua gambar konten di modul HTML wajib menggunakan tautan Google Drive (`https://drive.google.com/thumbnail?id=<ID>&sz=w1000` dengan fallback `https://lh3.googleusercontent.com/d/<ID>=w1000`).
- **Aset Resmi `branding/`:** Hanya gambar *header* dan *footer* di `branding/` (`readme-header.png`, `readme-footer.png`) yang disimpan untuk tampilan `README.md`.
- **Dokumentasi & Video:** Arsip dokumen kepengurusan disimpan di paket Drive terpisah (`.gitignore` mengecualikan `*.zip`, `docs/`, `*.mp4`, dan `realese video/`).

---

## 6. Checklist Validasi & Backup GitHub Pages (`github.io`)

- Sebelum melakukan *commit* atau *push*, wajib menjalankan:
  ```bash
  python build.py --build-only
  python build.py --check
  ```
  Pastikan keluaran menunjukkan **`0 error, 0 warning`**, lalu pastikan tidak ada file JS/HTML rusak dan `index.html` serta `index.standalone.html` tetap sinkron dengan folder aktif untuk pratinjau cadangan di `github.io`.
- Dalam `build.py`, semua tanda `{` dan `}` pada CSS/JS di dalam Python *f-string* wajib digandakan (`{{` dan `}}`).
- **Standar Tata Kelola Repo (`maskaiki` → `ukmasc`):** Repo asal `maskaiki/Website-UKM-ASC` tetap dibiarkan **Public** sebagai induk, sementara pengembangan aktif periode 2027+ dijalankan pada salinan **1x Fork resmi `ukmasc/Website-UKM-ASC`** (menggunakan Collaborator per periode atau Pull Request dengan target base `ukmasc/Website-UKM-ASC`).
