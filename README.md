<div align="center">

  <p>
    <img src="docs/branding/logo-um.png" alt="Logo Universitas Negeri Malang" height="72" />
    &nbsp;&nbsp;&nbsp;&nbsp;
    <img src="docs/branding/logo-asc.jpg" alt="Logo UKM Al-Qur'an Study Club UM" height="72" />
  </p>

  # Al-Qur'an Study Club (`ukmasc`)
  ### **Official GitHub Al-Qur'an Study Club Universitas Negeri Malang**

  <p align="center">
    <em>"Membina Generasi Qur'ani yang Berkarakter, Berprestasi, dan Berkontribusi Nyata."</em>
  </p>

  <p align="center">
    <a href="https://ormawa.um.ac.id/asc-ukm/"><img src="https://img.shields.io/badge/Website%20Resmi-ormawa.um.ac.id-0d5c3f?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website Resmi" /></a>
    <a href="https://github.com/ukmasc"><img src="https://img.shields.io/badge/GitHub-ukmasc-09131c?style=for-the-badge&logo=github&logoColor=white" alt="GitHub ukmasc" /></a>
    <a href="https://www.instagram.com/ukm_asc_um/"><img src="https://img.shields.io/badge/Instagram-@ukm__asc__um-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram UKM ASC UM" /></a>
    <a href="https://www.youtube.com/@AlQuranStudyClub/"><img src="https://img.shields.io/badge/YouTube-@AlQuranStudyClub-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube UKM ASC UM" /></a>
    <a href="https://www.tiktok.com/@ukm_asc_um"><img src="https://img.shields.io/badge/TikTok-@ukm__asc__um-000000?style=for-the-badge&logo=tiktok&logoColor=white" alt="TikTok UKM ASC UM" /></a>
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/Release-v1.2%20(sections)-10b981?style=flat-square" alt="Release v1.2" />
    <img src="https://img.shields.io/badge/WordPress-Divi%20%26%20Elementor%20Ready-21759b?style=flat-square&logo=wordpress&logoColor=white" alt="WordPress Ready" />
    <img src="https://img.shields.io/badge/Tech-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-09131c?style=flat-square" alt="Tech Stack" />
  </p>

</div>

---

## Tentang Proyek

Repositori ini memuat kode sumber resmi untuk **Portal Web UKM Al-Qur'an Study Club (ASC) Universitas Negeri Malang** yang tayang di [ormawa.um.ac.id/asc-ukm](https://ormawa.um.ac.id/asc-ukm/).

Seluruh kode produksi aktif (**Release v1.2**) dipusatkan di folder [`sections/`](sections/) menggunakan arsitektur **Modular Self-Contained Section**:
1. **WordPress Copy-Paste Ready:** Setiap file di `sections/` bersifat mandiri (HTML + CSS + JS terisolasi dalam satu file), bebas ketergantungan aset lokal (media disajikan lewat Google Drive), dan ramah firewall **ModSecurity Divi/Elementor**.
2. **GitHub Pages & Local Preview Ready:** [`index.html`](index.html) mengarahkan pratinjau langsung ke [`sections/index.html`](sections/index.html), sedangkan [`build.py`](build.py) mengompilasi semuanya menjadi satu berkas utuh [`index.standalone.html`](index.standalone.html).

---

## Rilis Aktif v1.2 (`sections/`)

| No | File Komponen | Target ID | Fungsi Utama |
|:---:|:---|:---|:---|
| **00** | [`sections/00_header.html`](sections/00_header.html) | `#asc-hdr` | Header Fixed Editorial, Menu Titik 3, Scroll Spy, & Floating Zoom Hint |
| **01** | [`sections/01_profil.html`](sections/01_profil.html) | `#asc-hero` | Hero Editorial Profil UKM ASC UM |
| **02a** | [`sections/02_scroll_asc.html`](sections/02_scroll_asc.html) | `#asc-hero-profil` | Sticky Scroll Reveal Typographic `ASC` |
| **02b** | [`sections/02_visi_misi.html`](sections/02_visi_misi.html) | `#asc-vm` | Visi & Misi Kinetic Scroll |
| **03** | [`sections/03_pembinaan.html`](sections/03_pembinaan.html) | `#asc-pb` | 10 Bidang Pembinaan Horizontal Track + Foto & Lightbox Modal |
| **04** | [`sections/04_struktur_organisasi.html`](sections/04_struktur_organisasi.html) | `#asc-struktur` | Bagan Struktur Organisasi & Stepper Departemen |
| **05a** | [`sections/05_prestasi.html`](sections/05_prestasi.html) | `#prestasi` | Jejak Prestasi (42 Data): Mode 3D Ribbon, Grid Visual, & Modal Detail |
| **05b** | [`sections/05_prestasi_input.html`](sections/05_prestasi_input.html) | `#asc-pr-cta` | Ajakan Pelaporan Prestasi Anggota (Tautan Google Form) |
| **06** | [`sections/06_kabinet.html`](sections/06_kabinet.html) | `#kabinet` | Departemen & Kabinet |
| **07** | [`sections/07_faq_kontak.html`](sections/07_faq_kontak.html) | `#faq` | Pertanyaan Umum & Informasi Pendaftaran |
| **08** | [`sections/08_link_medsos.html`](sections/08_link_medsos.html) | `#asc-kontak` | Kanal Media Sosial & Hub Kontak Resmi |
| **09** | [`sections/09_footer.html`](sections/09_footer.html) | `#asc-footer` | Footer & Jam WIB Langsung |

---

## Struktur Direktori

```plaintext
Website-UKM-ASC/
├── sections/                  # [AKTIF v1.2] Seluruh modul HTML siap Divi Builder & WordPress
│   ├── index.html             # Master modular preview loader (media via Google Drive)
│   ├── 00_header.html         # Komponen 00..09 siap copy-paste mandiri
│   └── ...
├── archive/
│   └── v1/                    # Arsip kode sumber & skrip eksperimen versi awal (v1)
├── docs/
│   ├── branding/              # Logo resmi Universitas Negeri Malang & UKM ASC UM
│   ├── notulensi/             # Notulensi rapat, catatan sejarah, & CSV data prestasi
│   ├── galeri/                # Dokumentasi tangkapan layar pengembangan
│   └── referensi/             # Referensi visual & alternatif desain
├── .gitignore                 # Mengecualikan *.mp4, folder video mentah (realese video/), & cache lokal
├── .nojekyll                  # Konfigurasi statis GitHub Pages
├── build.py                   # Compiler index.standalone.html, integrity check, & dev server
├── index.html                 # Entry point GitHub Pages (redirect ke sections/index.html)
├── index.standalone.html      # Hasil kompilasi 1 file utuh dari sections/
├── preview.bat                # Pintasan server lokal Windows
└── README.md
```

---

## Menjalankan & Memeriksa Secara Lokal

1. **Jalankan server pratinjau lokal:**
   ```bash
   python build.py --serve
   ```
   Lalu buka `http://localhost:8000/sections/index.html` atau `http://localhost:8000/index.standalone.html`.

2. **Kompilasi ulang `index.standalone.html` & cek integritas:**
   ```bash
   python build.py --build-only
   python build.py --check
   ```

---

## Sekretariat, Kontak & Sosial Media Resmi

**Al-Qur'an Study Club (`ukmasc`)** — *Official GitHub Al-Qur'an Study Club Universitas Negeri Malang*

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

<div align="center">
  <sub>Dikelola oleh <b>Al-Qur'an Study Club — Universitas Negeri Malang</b> · Masjid Al-Hikmah UM</sub>
</div>
