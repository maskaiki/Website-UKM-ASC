# Panduan Kontribusi & SOP Website UKM ASC UM

Panduan ini disiapkan agar seluruh pengurus, tim media/IT, maupun *AI assistant* pada generasi berikutnya memiliki standar kerja yang seragam, rapi, aman dari blokir firewall WordPress, dan siap tayang sebagai cadangan di **GitHub Pages (`github.io`)**.

> Rujukan aturan teknis lengkap untuk AI *coding agent* tersimpan di [`asc_design_system.md`](asc_design_system.md).

---

## 1. Aturan Versi (`vYYYY.MM.CC`) — Opsi 1 (Folder Aktif Tetap per Tahun/Kabinet)

- **Folder Produksi Aktif Tetap di Root:**
  - Root repositori hanya menyimpan **1 folder aktif** per tahun/periode kepengurusan (saat ini [`v2026.12/`](../../v2026.12/), tahun berikutnya cukup buat **`v2027/`** dan pakai selama satu tahun penuh).
  - Jangan mengganti nama folder aktif setiap kali *commit* harian agar tautan [`index.html`](../../index.html), [`build.py`](../../build.py), dan GitHub Pages (`github.io`) tidak terputus.
- **Folder Arsip (`archive/`):**
  - Saat ganti tahun/periode kepengurusan (atau saat ingin menyimpan snapshot penting), salin/pindahkan versi sebelumnya ke dalam folder [`archive/`](../../archive/) (contoh: [`archive/v1/`](../../archive/v1/), kelak `archive/v2026.12.07/`), lalu perbarui target folder di `index.html`, `build.py`, dan `README.md`.
- **Format Rilis Bulanan (`vYYYY.MM.CC`) untuk Git Tag, GitHub Release, Badge, & `CHANGELOG.md`:**
  - `YYYY` = tahun 4 digit (`2027`)
  - `MM` = bulan 2 digit (`01`–`12`, selalu diawali angka nol)
  - `CC` = nomor urut *commit* GitHub pada periode bulan tersebut (`01`, `02`, `31`, ... — **reset kembali ke `01`** setiap ganti bulan).
  - Contoh baca: **`v2027.02.31`** = rilis tahun **2027**, bulan **Februari**, *commit* ke-**31** di bulan Februari.
- **Cara Menghitung `CC` Bulan Berjalan:**
  ```bash
  # Ganti rentang tanggal sesuai bulan yang sedang dirilis (akhir eksklusif bulan berikutnya)
  git rev-list --count --since="2027-02-01" --before="2027-03-01" HEAD
  ```
- **Menandai Rilis Bulanan (Git Tag) & Update Catatan:**
  1. Catat ringkasan pembaruan pada [`CHANGELOG.md`](CHANGELOG.md) dengan judul `## vYYYY.MM.CC`.
  2. Perbarui badge `Release` di [`README.md`](../../README.md).
  3. Buat Git Tag setelah *commit* terakhir bulan itu agar GitHub otomatis membuat cadangan ZIP di tab **Releases**:
     ```bash
     git tag v2027.02.31
     git push origin main --tags
     ```

---

## 2. Format Pesan Commit

Gunakan awalan tag modul dalam kurung siku agar riwayat perubahan di GitHub mudah dilacak:

```text
[kode_section] ringkasan singkat perubahan
```

**Contoh pesan commit yang baik:**
- `[05a_prestasi] tambah 6 data prestasi MTQ nasional`
- `[03_pembinaan] perbarui jadwal dan tautan Instagram`
- `[06_kabinet] ganti foto Departemen Syiar tahun 2027`
- `[00_header] rapikan menu navigasi mobile`
- `chore(release): rilis v2027.02.31 dan perbarui changelog`

---

## 3. Aturan Penamaan & Urutan File Modul

Urutan file di dalam folder aktif wajib konsisten agar tampil berurutan di Explorer VS Code dan GitHub:

1. `00_header.html`
2. `01_profil.html`
3. `02a_scroll_asc.html` & `02b_visi_misi.html`
4. `03_pembinaan.html`
5. `04_struktur_organisasi.html`
6. `05a_prestasi.html` & `05b_prestasi_input.html` *(pakai akhiran `a`/`b`, jangan `05_nama` + `05_nama_tambahan` agar tidak terbalik di Explorer)*
7. `06_kabinet.html`
8. `07_link_medsos.html`
9. `index.html` *(pemuat pratinjau lokal & `github.io`)*

---

## 4. Standar Kode Divi WordPress, Media, & Bahasa (KBBI VI / EYD V)

- **Mandiri 1 File per Section:** Setiap file `.html` (`00`–`07`) harus mandiri (HTML + CSS + JS dalam satu file) dan langsung siap *copy-paste* ke module **Code / Fullwidth Code** Divi Builder.
- **Anti-Blokir Firewall (WAF ModSecurity):**
  - Dilarang menulis `window.location` atau `document.body.appendChild` di dalam file modul `00`–`07`.
  - Gunakan `<a target="_blank" rel="noopener noreferrer">` untuk tautan eksternal dan `document.head.appendChild` untuk loader font `#asc-fonts`.
- **Kebersihan Repo & Media Foto:**
  - **Jangan mengunggah foto kegiatan, PDF, DOCX, CSV, atau video `.mp4` ke GitHub** (hanya [`branding/`](../../branding/) berisi `readme-header.png` dan `readme-footer.png` untuk `README.md`).
  - Semua foto pada modul HTML wajib menggunakan tautan Google Drive (`https://drive.google.com/thumbnail?id=<ID>&sz=w1000` dengan fallback `https://lh3.googleusercontent.com/d/<ID>=w1000`), pastikan izin berbagi Google Drive disetel ke *Anyone with the link / Viewer*.
  - File dokumentasi dan video mentah disimpan di arsip Google Drive terpisah (`.gitignore` sudah mengecualikan `*.zip`, `docs/`, `*.mp4`, dan `realese video/`).
- **Kaidah Bahasa (KBBI VI & EYD V):**
  - Gunakan apostrof lengkung `’` (`Al-Qur’an`, `Qur’ani`, `Khudama’`, `Ta’aruf`, `Muroja’ah`).
  - Gunakan kata baku (`Nonakademik`, `nonformal`, `standardisasi`, `sahih`, `fikih`, `formulir`, `di sini`).
  - Istilah asing/Arab belum terserap wajib memakai `<em>...</em>` yang dirender aman lewat helper `safeRich()`, dan dibersihkan via `plainText()` sebelum masuk atribut `alt`, `aria-label`, atau `data-*`.

---

## 5. Syarat Wajib Sebelum `git push`

Setiap kali selesai mengedit kode, **wajib** menjalankan kedua perintah berikut dari root folder proyek:

```bash
python build.py --build-only
python build.py --check
```

Pastikan:
1. `index.standalone.html` berhasil dikompilasi ulang.
2. Hasil pemeriksaan menunjukkan **`0 error, 0 warning`**.
3. Pratinjau lokal (`python build.py --serve`) berjalan normal sebelum di-*push* ke GitHub atau disalin ke WordPress Divi.

---

## 6. Alur Fork Resmi, Hak Akses Tim, & Serah Terima (`maskaiki` → `ukmasc`)

- **Pemisahan Repo Induk vs Repo Aktif Organisasi:**
  - `https://github.com/maskaiki/Website-UKM-ASC` dipertahankan sebagai repositori asal (*upstream*) rilis perdana `v2026.12` (status tetap **Public** dan jangan dihapus agar histori *fork* tetap utuh).
  - Akun resmi organisasi melakukan **1x Fork** ke **`https://github.com/ukmasc/Website-UKM-ASC`** serta mengaktifkan **GitHub Pages** (`Settings → Pages → Branch: main / root`).
  - Mulai periode 2027 dan seterusnya, seluruh aktivitas adik tingkat (`git clone`, buat *branch*, `pull`, `push`) **wajib memakai remote `https://github.com/ukmasc/Website-UKM-ASC.git`**, melanjutkan dari kondisi final `v2026.12`.
- **Cara Mengatur Pengurus & Kontributor di `ukmasc/Website-UKM-ASC`:**
  1. **Cara Utama (Sederhana — Collaborator per Periode):** Tambahkan akun GitHub Tim Media/IT periode berjalan lewat **Settings → Collaborators**. Saat pergantian pengurus tahun berikutnya, cukup hapus akses periode lama lalu undang pengurus baru.
  2. **Cara Alternatif (Tanpa Menumpuk Collaborator — *Fork & Pull Request*):** Anggota/kontributor lain dapat meng-*fork* `ukmasc/Website-UKM-ASC` ke akun pribadi, mengubah kode, lalu mengajukan **Pull Request** agar admin `ukmasc` tinggal menyetujui (*Merge*). **Penting:** sebelum klik *Create Pull Request*, pastikan **Base Repository** mengarah ke **`ukmasc/Website-UKM-ASC` (`base: main`)**, bukan ke `maskaiki`.
- **Tips Memindahkan Koneksi Laptop Lama Tanpa Menghapus Folder:**
  - Jangan menghapus folder proyek lokal atau mengulang `git clone` supaya berkas ter-ignore `.gitignore` (seperti arsip `.zip` untuk Google Drive dan folder `realese video/`) tidak hilang. Cukup ganti alamat *remote*:
    ```powershell
    git remote set-url origin https://github.com/ukmasc/Website-UKM-ASC.git
    git remote -v
    ```
