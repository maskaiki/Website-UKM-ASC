<div align="center">

  <p align="center">
    <img src="branding/readme-header.png" alt="Header Logo Universitas Negeri Malang & UKM Al-Qur’an Study Club UM" width="460" />
  </p>

  # Al-Qur’an Study Club (`ukmasc`)
  ### **Official GitHub Al-Qur’an Study Club Universitas Negeri Malang**

  <p align="center">
    <em>"Membina Generasi Qur’ani yang Berkarakter, Berprestasi, dan Berkontribusi Nyata."</em>
  </p>

  <p align="center">
    <a href="https://ormawa.um.ac.id/asc-ukm/"><img src="https://img.shields.io/badge/Website%20Resmi-ormawa.um.ac.id-0d5c3f?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website Resmi" /></a>
    <a href="https://github.com/ukmasc"><img src="https://img.shields.io/badge/GitHub-ukmasc-09131c?style=for-the-badge&logo=github&logoColor=white" alt="GitHub ukmasc" /></a>
    <a href="https://www.instagram.com/ukm_asc_um/"><img src="https://img.shields.io/badge/Instagram-@ukm__asc__um-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram UKM ASC UM" /></a>
    <a href="https://www.youtube.com/@AlQuranStudyClub/"><img src="https://img.shields.io/badge/YouTube-@AlQuranStudyClub-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube UKM ASC UM" /></a>
    <a href="https://www.tiktok.com/@ukm_asc_um"><img src="https://img.shields.io/badge/TikTok-@ukm__asc__um-000000?style=for-the-badge&logo=tiktok&logoColor=white" alt="TikTok UKM ASC UM" /></a>
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/Release-v2026.12.09-10b981?style=flat-square" alt="Release v2026.12.09" />
    <img src="https://img.shields.io/badge/WordPress-Divi%20%26%20Elementor%20Ready-21759b?style=flat-square&logo=wordpress&logoColor=white" alt="WordPress Ready" />
    <img src="https://img.shields.io/badge/Tech-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-09131c?style=flat-square" alt="Tech Stack" />
  </p>

</div>

---

## Tentang Proyek

Repositori ini memuat kode sumber resmi untuk **Portal Web UKM Al-Qur’an Study Club (ASC) Universitas Negeri Malang** yang tayang di [ormawa.um.ac.id/asc-ukm](https://ormawa.um.ac.id/asc-ukm/).

Seluruh kode produksi aktif (**Release v2026.12**) dipusatkan di folder [`v2026.12/`](v2026.12/) menggunakan arsitektur **Modular Self-Contained Section**:
1. **WordPress Copy-Paste Ready:** Setiap file di `v2026.12/` bersifat mandiri (HTML + CSS + JS terisolasi dalam satu file), bebas ketergantungan aset lokal (media disajikan lewat Google Drive), dan ramah firewall **ModSecurity Divi/Elementor**.
2. **GitHub Pages (`github.io`) Backup & Local Preview Ready:** [`index.html`](index.html) mengarahkan pengunjung langsung ke rilis aktif [`v2026.12/index.html`](v2026.12/index.html) sebagai *backup mirror* daring, sedangkan [`build.py`](build.py) mengompilasi semuanya menjadi satu berkas utuh [`index.standalone.html`](index.standalone.html).
3. **Repositori Bersih Kode:** Seluruh dokumentasi PDF, DOCX, CSV, notulensi, dan galeri tangkapan layar dipisahkan dari GitHub untuk penyimpanan arsip Google Drive pengurus berikutnya (kecuali aset header & footer di [`branding/`](branding/) khusus tampilan README ini).

---

## Rilis Aktif `v2026.12`

| No | File Komponen | Target ID | Fungsi Utama |
|:---:|:---|:---|:---|
| **00** | [`v2026.12/00_header.html`](v2026.12/00_header.html) | `#asc-hdr` | Header Fixed Editorial, Menu Titik 3, Scroll Spy, & Floating Zoom Hint |
| **01** | [`v2026.12/01_profil.html`](v2026.12/01_profil.html) | `#asc-hero` | Hero Editorial Profil UKM ASC UM |
| **02a** | [`v2026.12/02a_scroll_asc.html`](v2026.12/02a_scroll_asc.html) | `#asc-hero-profil` | Sticky Scroll Reveal Typographic `ASC` |
| **02b** | [`v2026.12/02b_visi_misi.html`](v2026.12/02b_visi_misi.html) | `#asc-vm` | Visi & Misi Kinetic Scroll |
| **03** | [`v2026.12/03_pembinaan.html`](v2026.12/03_pembinaan.html) | `#asc-pb` | 10 Bidang Pembinaan Horizontal Track + Foto & Lightbox Modal |
| **04** | [`v2026.12/04_struktur_organisasi.html`](v2026.12/04_struktur_organisasi.html) | `#asc-struktur` | Bagan Struktur Organisasi & Stepper Departemen |
| **05a** | [`v2026.12/05a_prestasi.html`](v2026.12/05a_prestasi.html) | `#prestasi` | Jejak Prestasi (42 Data): Mode *3D Ribbon*, *Grid* Visual, & Modal Detail |
| **05b** | [`v2026.12/05b_prestasi_input.html`](v2026.12/05b_prestasi_input.html) | `#asc-pr-cta` | Ajakan Pelaporan Prestasi Anggota (Tautan Google Form) |
| **06** | [`v2026.12/06_kabinet.html`](v2026.12/06_kabinet.html) | `#kabinet` | Departemen & Kabinet |
| **07** | [`v2026.12/07_link_medsos.html`](v2026.12/07_link_medsos.html) | `#asc-kontak` | Kanal Media Sosial & Hub Kontak Resmi |

---

## Struktur Direktori

```plaintext
Website-UKM-ASC/
├── v2026.12/                  # [VERSI AKTIF SAAT INI] 10 modul HTML + loader siap Divi & github.io
│   ├── 00_header.html         # Diurutkan konsisten 00..07 (a/b untuk subbagian)
│   ├── ...
│   └── index.html             # Master modular preview loader (media via Google Drive)
├── archive/                   # Arsip versi periode/tahun terdahulu
│   └── v1/                    # Arsip versi awal (v1) & modul nonaktif (07_faq_kontak, 09_footer)
├── branding/                  # Aset header & footer resmi UM × UKM ASC UM (untuk README)
├── .agents/rules/             # Standar kerja, SOP tim, & riwayat rilis AI/Developer
│   ├── asc_design_system.md   # Aturan desain, WordPress/Divi WAF, KBBI/EYD V, & versioning
│   ├── CONTRIBUTING.md        # SOP resmi pengembangan, commit, tag vYYYY.MM.CC, & deploy Divi
│   └── CHANGELOG.md           # Riwayat rilis bulanan resmi (vYYYY.MM.CC)
├── .gitignore                 # Mengecualikan arsip *.zip, docs/, *.mp4, folder video lokal, & cache
├── .nojekyll                  # Konfigurasi statis GitHub Pages (github.io)
├── build.py                   # Compiler index.standalone.html, integrity check, & dev server
├── index.html                 # Entry point GitHub Pages (redirect ke versi aktif v2026.12/)
├── index.standalone.html      # Hasil kompilasi 1 file utuh dari versi aktif
├── preview.bat                # Pintasan server lokal Windows
└── README.md
```

---

## Aturan Versi, Arsip, & Panduan Kerja Tim (`vYYYY.MM.CC`)

Agar pengelolaan lintas generasi pengurus UKM ASC dan bantuan AI selalu konsisten serta siap dijadikan cadangan **GitHub Pages (`github.io`)**, proyek ini memakai **Skema Rilis Tetap per Tahun/Periode + Git Tag Bulanan `vYYYY.MM.CC`**. Rincian SOP lengkap tersedia di [`.agents/rules/CONTRIBUTING.md`](.agents/rules/CONTRIBUTING.md) dan [`.agents/rules/asc_design_system.md`](.agents/rules/asc_design_system.md):

1. **Folder Aktif Tetap (`v2026.12/`, berikutnya `v2027/`) vs [`archive/`](archive/)**:
   - Di root repo **hanya ada 1 folder versi aktif** selama tahun/periode kepengurusan agar tautan `index.html`, `build.py`, dan `github.io` selalu stabil.
   - Setiap pergantian tahun/kabinet (atau snapshot tutup periode), folder aktif lama dipindahkan ke [`archive/`](archive/) (seperti [`archive/v1/`](archive/v1/)) sebelum membuka folder periode baru.
2. **Penomoran Versi Bulanan (`vYYYY.MM.CC`) via Git Tag, Releases, Badge, & [`.agents/rules/CHANGELOG.md`](.agents/rules/CHANGELOG.md)**:
   - `YYYY` = tahun 4 digit, `MM` = bulan 2 digit (`01–12`), `CC` = nomor urut *commit* pada bulan tersebut (`01`, `02`, `31`, dst.; reset ke `01` tiap ganti bulan).
   - Cek jumlah *commit* bulan berjalan & tandai rilis bulanan:
     ```bash
     git rev-list --count --since="2027-02-01" --before="2027-03-01" HEAD
     git tag v2027.02.31
     git push origin main --tags
     ```
3. **Format Commit, Kebersihan Media, Divi WAF, & Bahasa**:
   - Pesan *commit*: `[kode_section] ringkasan singkat` (contoh: `[05a_prestasi] tambah 6 data prestasi MTQ`).
   - Urutan file dijaga rapi (`00`–`07`, sufiks `a`/`b` untuk subbagian), gambar konten wajib memakai tautan **Google Drive** (tanpa foto/PDF/DOCX/MP4 di GitHub), kode lolos WAF Divi, dan teks sesuai **KBBI VI & EYD V**.
   - Wajib lulus `python build.py --build-only` & `python build.py --check` (`0 error, 0 warning`) sebelum `git push`.
4. **Alur Fork Organisasi & Serah Terima (`maskaiki` → `ukmasc`)**:
   - Pengembangan kepengurusan 2027+ dipusatkan di **1x Fork resmi `ukmasc/Website-UKM-ASC`** (menggunakan **Collaborator** per periode atau **Pull Request** dengan *base* `ukmasc`, sementara `maskaiki/Website-UKM-ASC` tetap **Public** sebagai induk awal; lihat detail di [`.agents/rules/CONTRIBUTING.md`](.agents/rules/CONTRIBUTING.md)).

---

## Menjalankan & Memeriksa Secara Lokal

1. **Jalankan server pratinjau lokal:**
   ```bash
   python build.py --serve
   ```
   Lalu buka `http://localhost:8000/v2026.12/index.html` atau `http://localhost:8000/index.standalone.html`.

2. **Kompilasi ulang `index.standalone.html` & cek integritas:**
   ```bash
   python build.py --build-only
   python build.py --check
   ```

---

## Sekretariat, Kontak & Sosial Media Resmi

**Al-Qur’an Study Club (`ukmasc`)** — *Official GitHub Al-Qur’an Study Club Universitas Negeri Malang*

| Kanal | Keterangan / Tautan |
| :--- | :--- |
| **Institusi** | Universitas Negeri Malang |
| **Sekretariat** | Masjid Al-Hikmah UM |
| **Email** | [ukm.asc@um.ac.id](mailto:ukm.asc@um.ac.id) |
| **Website Resmi** | [https://ormawa.um.ac.id/asc-ukm/](https://ormawa.um.ac.id/asc-ukm/) |
| **GitHub** | [https://github.com/ukmasc](https://github.com/ukmasc) |
| **Instagram** | [@ukm_asc_um](https://www.instagram.com/ukm_asc_um/) |
| **YouTube** | [@AlQuranStudyClub](https://www.youtube.com/@AlQuranStudyClub/) |
| **TikTok** | [@ukm_asc_um](https://www.tiktok.com/@ukm_asc_um) |

<br />

<div align="center">
  <a href="https://ormawa.um.ac.id/asc-ukm/">
    <img src="branding/readme-footer.png" alt="Media Sosial & Portal Resmi UKM Al-Qur’an Study Club UM" width="680" />
  </a>
  <br />
  <sub>Dikelola oleh <b>Al-Qur’an Study Club — Universitas Negeri Malang</b> · Masjid Al-Hikmah UM</sub>
</div>
