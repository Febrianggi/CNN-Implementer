# Catatan Perubahan

[English](CHANGELOG.md) · **Bahasa Indonesia**

Riwayat perubahan per commit beserta daftar berkas yang berubah di repositori ini (terbaru di atas).

Keterangan status: `A` Ditambahkan · `M` Diubah · `D` Dihapus · `R` Diganti nama

## Daftar Isi

- [2026-12-18: Tunda pemuatan galeri dan inferensi CNN](#2026-12-18-tunda-pemuatan-galeri-dan-inferensi-cnn)
- [`8aae0a2` (2026-12-16): Merapikan lokasi berkas](#8aae0a2-2026-12-16-merapikan-lokasi-berkas)
- [`dad3405` (2026-12-14): Menambahkan Lisensi MIT](#dad3405-2026-12-14-menambahkan-lisensi-mit)
- [`5d05669` (2026-12-12): Melaporkan validasi dan waktu CNN per checkpoint](#5d05669-2026-12-12-melaporkan-validasi-dan-waktu-cnn-per-checkpoint)
- [`f7adfef` · 2026-12-08 — Favicon dan kursor kernel konvolusi](#f7adfef-2026-12-08-favicon-dan-kursor-kernel-konvolusi)
- [`cf4a147` · 2026-12-07 — Menyeragamkan pil kontrol topbar dan memperluas catatan perubahan](#cf4a147-2026-12-07-menyeragamkan-pil-kontrol-topbar-dan-memperluas-catatan-perubahan)
- [`ac47a99` · 2026-12-06 — Menambahkan catatan perubahan dwibahasa per commit dan menautkannya dari README](#ac47a99-2026-12-06-menambahkan-catatan-perubahan-dwibahasa-per-commit-dan-menautkannya-dari-readme)
- [`586bffd` · 2026-11-30 — Menghapus kode dan CSS dashboard tak terpakai, memperbaiki regex build dan penanganan berkas](#586bffd-2026-11-30-menghapus-kode-dan-css-dashboard-tak-terpakai-memperbaiki-regex-build-dan-penanganan-berkas)
- [`cb2969c` · 2026-11-26 — Menambahkan ringkasan temuan utama di bagian atas README dwibahasa](#cb2969c-2026-11-26-menambahkan-ringkasan-temuan-utama-di-bagian-atas-readme-dwibahasa)
- [`7a987dd` · 2026-11-20 — Menambahkan input gambar dan evaluasi dataset kustom](#7a987dd-2026-11-20-menambahkan-input-gambar-dan-evaluasi-dataset-kustom)
- [`9343df9` · 2026-11-19 — Menghapus berkas run dashboard yang tidak terpakai](#9343df9-2026-11-19-menghapus-berkas-run-dashboard-yang-tidak-terpakai)
- [`e774694` · 2026-11-19 — Menambahkan klasifikasi gambar EfficientNetV2B0 di browser](#e774694-2026-11-19-menambahkan-klasifikasi-gambar-efficientnetv2b0-di-browser)
- [`dd537ed` · 2026-11-19 — Mendukung unggah gambar seret-dan-lepas di seluruh halaman](#dd537ed-2026-11-19-mendukung-unggah-gambar-seret-dan-lepas-di-seluruh-halaman)
- [`03e707b` · 2026-11-19 — Menyederhanakan tampilan dataset, model, dan optimizer di dashboard](#03e707b-2026-11-19-menyederhanakan-tampilan-dataset-model-dan-optimizer-di-dashboard)
- [`88b844a` · 2026-11-19 — Membuka perbandingan awal pada hasil EfficientNet dan mendukung build di Windows](#88b844a-2026-11-19-membuka-perbandingan-awal-pada-hasil-efficientnet-dan-mendukung-build-di-windows)
- [`582b580` · 2026-11-19 — Menambahkan EfficientNetV2B0, eksperimen terkontrol MLP dan CNN, pengalih tema, dan drawer sidebar](#582b580-2026-11-19-menambahkan-efficientnetv2b0-eksperimen-terkontrol-mlp-dan-cnn-pengalih-tema-dan-drawer-sidebar)
- [`a3eb6e0` · 2026-11-19 — Menambahkan pengalih model MLP dan CNN, sidebar lipat, dan model terlatih](#a3eb6e0-2026-11-19-menambahkan-pengalih-model-mlp-dan-cnn-sidebar-lipat-dan-model-terlatih)
- [`b56027c` · 2026-11-18 — Memperbarui data ekspor dashboard dan .gitignore](#b56027c-2026-11-18-memperbarui-data-ekspor-dashboard-dan-gitignore)
- [`6f0942b` · 2026-11-18 — Menambahkan pengalih dataset, menata ulang data dashboard, dan menulis ulang README](#6f0942b-2026-11-18-menambahkan-pengalih-dataset-menata-ulang-data-dashboard-dan-menulis-ulang-readme)
- [`82b7015` · 2026-11-17 — Unggahan awal dashboard penjelajah optimizer CNN dan hasil pelatihan](#82b7015-2026-11-17-unggahan-awal-dashboard-penjelajah-optimizer-cnn-dan-hasil-pelatihan)

---

## 2026-12-18: Tunda pemuatan galeri dan inferensi CNN

Peringkat tampil sebelum galeri atau bobot model dibutuhkan. Kedua halaman bahasa dan pembangun versi luring menggunakan piksel yang sama.

### Ringkasan perubahan

- **`dashboard/src/app.js`** Gunakan permintaan bersama, pertahankan perbandingan aktif, dan lepaskan sesi ONNX yang menganggur setelah inferensi.

<details><summary>Berkas berubah (15)</summary>

- `M` `README.md` — Cantumkan berkas galeri tanpa kehilangan piksel.
- `M` `dashboard/data/cifar10/data.json` — Rujuk gallery.png sebagai pengganti Base64 tertanam.
- `A` `dashboard/data/cifar10/gallery.png` — Ekstrak PNG asli tanpa mengodekan ulang.
- `M` `dashboard/data/fashion/data.json` — Rujuk gallery.png sebagai pengganti Base64 tertanam.
- `A` `dashboard/data/fashion/gallery.png` — Ekstrak PNG asli tanpa mengodekan ulang.
- `M` `dashboard/index.html` — Bangun ulang dasbor Inggris dari sumber bersama.
- `M` `dashboard/index.id.html` — Bangun ulang dasbor Indonesia dari sumber bersama.
- `M` `dashboard/src/app.js` — Gunakan permintaan bersama, pertahankan perbandingan aktif, dan lepaskan sesi ONNX yang menganggur setelah inferensi.
- `M` `dashboard/src/build.py` — Tanamkan kembali PNG pada ekspor luring.
- `M` `dashboard/src/lab.js` — Bagikan pengelolaan sesi ONNX untuk prediksi kelompok.
- `M` `docs/README.id.md` — Cantumkan berkas galeri tanpa kehilangan piksel.
- `M` `src/export_dashboard.py` — Ekspor galeri terpisah dari metadata.
- `M` `src/export_effnet_onnx.py` — Baca PNG saat memeriksa piksel acuan.
- `M` `docs/CHANGELOG.md` — Catat perubahan dan tautkan commit sebelumnya.
- `M` `docs/CHANGELOG.id.md` — Catat perubahan dan tautkan commit sebelumnya.

</details>

## `8aae0a2` (2026-12-16): Merapikan lokasi berkas

Memindahkan README bahasa Indonesia dan catatan perubahan dwibahasa ke folder `docs/` serta memperbarui seluruh tautan relatif di dokumentasi.

### Berkas berubah (6)

- `M` `README.md` — Memperbarui tautan relatif dan struktur repositori
- `R` `CHANGELOG.id.md` -> `docs/CHANGELOG.id.md` — Dipindahkan dari `CHANGELOG.id.md` ke `docs/CHANGELOG.id.md`
- `M` `docs/CHANGELOG.id.md` — Mengisi hash commit sebelumnya dan mencatat penataan lokasi berkas
- `R` `CHANGELOG.md` -> `docs/CHANGELOG.md` — Dipindahkan dari `CHANGELOG.md` ke `docs/CHANGELOG.md`
- `M` `docs/CHANGELOG.md` — Mengisi hash commit sebelumnya dan mencatat penataan lokasi berkas
- `R` `README.id.md` -> `docs/README.id.md` — Dipindahkan dari `README.id.md` ke `docs/README.id.md`

---

## `dad3405` (2026-12-14): Menambahkan Lisensi MIT

Menambahkan Lisensi MIT untuk kode, sehingga orang lain boleh memakainya ulang asalkan pemberitahuan hak cipta tetap disertakan. Kedua README kini punya bagian Lisensi, yang juga menyebutkan bahwa data, gambar, dan pustaka dari sumber lain tetap mengikuti ketentuan masing-masing.

### Berkas berubah (5)

- `A` `LICENSE` — Teks Lisensi MIT beserta pemegang hak cipta
- `M` `README.md` — Menambahkan bagian License dan mencantumkan `LICENSE` di struktur repositori
- `M` `README.id.md` — Perubahan yang sama dalam bahasa Indonesia
- `M` `CHANGELOG.md` — Mengisi hash commit sebelumnya dan menambahkan entri ini
- `M` `CHANGELOG.id.md` — Perubahan yang sama dalam bahasa Indonesia

---

## `5d05669` (2026-12-12): Melaporkan validasi dan waktu CNN per checkpoint

Laporan epoch ke-10 hanya memakai sepuluh epoch awal. Prediksi tersimpan dan skor uji tetap.

### Ringkasan perubahan

- **Metode (`src/experiments.py`)** Mencari nilai validasi terbaik dan menjumlahkan durasi hingga checkpoint.
- **Interpretasi (`README.id.md`)** Menggunakan kelas tersimpan ketika probabilitas hasil pembulatan seri.

<details><summary>Berkas berubah (9)</summary>

- `M` `CHANGELOG.id.md` — Mencatat revisi ini dan menautkan commit sebelumnya.
- `M` `CHANGELOG.md` — Mencatat revisi ini dan menautkan commit sebelumnya.
- `M` `README.id.md` — Menggunakan kelas tersimpan ketika probabilitas hasil pembulatan seri.
- `M` `README.md` — Menggunakan kelas tersimpan ketika probabilitas hasil pembulatan seri.
- `M` `dashboard/data/cifar10/experiments.json` — Memperbarui metadata checkpoint tanpa pelatihan ulang.
- `M` `dashboard/data/fashion/experiments.json` — Memperbarui metadata checkpoint tanpa pelatihan ulang.
- `M` `results/controlled_runs.csv` — Memperbarui metadata checkpoint tanpa pelatihan ulang.
- `M` `src/experiments.py` — Mencari nilai validasi terbaik dan menjumlahkan durasi hingga checkpoint.
- `M` `src/export_experiments.py` — Mencari nilai validasi terbaik dan menjumlahkan durasi hingga checkpoint.

</details>

## `f7adfef` (2026-12-08): Favicon dan kursor kernel konvolusi

Mengganti favicon kotak biru polos dengan kernel konvolusi 3 kali 3 dan menambahkan kursor yang serasi, diubah di sumber lalu dibangun ulang dengan `build.py`.

### Ringkasan perubahan

- **Favicon (`dashboard/src/head.html`):** kernel berwarna biru aktivasi di atas warna navy rail.
- **Kursor kustom (`dashboard/src/base.css`, `dashboard/src/lab.css`, `dashboard/src/app.js`):** kursor SVG data-URI dengan varian hover untuk tautan dan tombol; kolom teks tetap memakai kursor teks dan layar sentuh tidak menampilkannya.
- **Build (`dashboard/index.html`, `dashboard/index.id.html`):** dibangun ulang dengan `python dashboard/src/build.py`; halaman yang sudah di-commit lebih dulu dipastikan terbangun ulang identik dari sumber sebelumnya.

### Berkas berubah (8)

- `M` `CHANGELOG.md` — Mengisi hash commit sebelumnya dan menambahkan entri ini
- `M` `CHANGELOG.id.md` — Mengisi hash commit sebelumnya dan menambahkan entri ini (bahasa Indonesia)
- `M` `dashboard/index.html` — Halaman bahasa Inggris dibangun ulang
- `M` `dashboard/index.id.html` — Halaman bahasa Indonesia dibangun ulang
- `M` `dashboard/src/app.js` — Pointer inline memakai variabel kursor
- `M` `dashboard/src/base.css` — Variabel kursor kernel; aturan pointer memakainya
- `M` `dashboard/src/head.html` — Favicon kernel
- `M` `dashboard/src/lab.css` — Aturan pointer memakai variabel kursor

---

## `cf4a147` (2026-12-07): Menyeragamkan pil kontrol topbar dan memperluas catatan perubahan

Mengganti tautan bahasa di sidebar dan tombol tema berlabel teks menjadi satu `.control-pill` topbar bergaya seragam, membangun ulang kedua halaman HTML dashboard, serta merombak catatan perubahan dwibahasa dengan daftar isi dapat diklik, ringkasan terstruktur, dan keterangan per berkas.

### Ringkasan perubahan

- **Pil kontrol topbar terpadu (`dashboard/src/body.html`, `dashboard/src/base.css`):** Menghapus tautan bahasa `.rail-foot` di sidebar dan `.theme-toggle` berlabel teks, lalu menempatkan pil `.lang-item` ID/EN bersama `.theme-btn` bulat beranimasi bulan/matahari di dalam `.control-pill` lengkap dengan dukungan reduced-motion.
- **Status tema dan animasi riak (`dashboard/src/app.js`):** Memperbarui `setTheme()` dan inisialisasi awal untuk melokalkan `aria-label` tombol (`Mode gelap`/`Mode terang` atau `Dark mode`/`Light mode`) serta memicu kelas animasi riak `.is-animating` saat diklik.
- **Alur build dan keluaran (`dashboard/src/build.py`, `dashboard/index.html`, `dashboard/index.id.html`):** Memperbarui pasangan penggantian ID/EN untuk `.lang-item` dan atribut `aria-label` serta membangun ulang kedua berkas HTML dashboard statis.
- **Perombakan catatan perubahan (`CHANGELOG.md`, `CHANGELOG.id.md`):** Melengkapi hash commit `ac47a99`, menambahkan Daftar Isi bertautan `github-slugger`, memperluas ringkasan naratif, dan memberi keterangan pada setiap berkas berubah.

### Berkas berubah (8)

- `M` `CHANGELOG.id.md` — Merombak catatan perubahan Indonesia dengan daftar isi, ringkasan naratif, dan keterangan per berkas
- `M` `CHANGELOG.md` — Merombak catatan perubahan Inggris dengan daftar isi, ringkasan naratif, dan keterangan per berkas
- `M` `dashboard/index.html` — Membangun ulang dashboard Inggris dengan `.control-pill` topbar terpadu
- `M` `dashboard/index.id.html` — Membangun ulang dashboard Indonesia dengan `.control-pill` topbar terpadu
- `M` `dashboard/src/app.js` — Memperbarui lokalisasi aria-label `setTheme()` dan menambah pemicu animasi riak klik pada `#themeBtn`
- `M` `dashboard/src/base.css` — Menghapus aturan footer sidebar `.rail-foot` dan `.theme-btn` yang sudah tidak terpakai
- `M` `dashboard/src/body.html` — Mengganti tautan bahasa sidebar dan tombol tema berlabel teks dengan `.control-pill` topbar (pil ID/EN + `.theme-btn` bulan/matahari)
- `M` `dashboard/src/build.py` — Memperbarui pasangan penggantian ID/EN untuk pil `.lang-item` dan `aria-label` tombol tema

---

## `ac47a99` (2026-12-06): Menambahkan catatan perubahan dwibahasa per commit dan menautkannya dari README

Memperkenalkan catatan perubahan lengkap per commit dalam bahasa Inggris dan bahasa Indonesia yang merangkum riwayat repositori sejak unggahan awal, serta menautkan keduanya dari dokumentasi.

### Ringkasan perubahan

- **Berkas catatan perubahan dwibahasa (`CHANGELOG.md`, `CHANGELOG.id.md`):** Mendokumentasikan 13 commit historis dari `82b7015` hingga `586bffd` beserta daftar lengkap status `A`/`M`/`D`/`R`.
- **Tautan dokumentasi (`README.md`, `README.id.md`):** Menambahkan entri catatan perubahan ke pohon struktur repositori dan tautan langsung di kedua README.

### Berkas berubah (4)

- `A` `CHANGELOG.id.md` — Membuat catatan perubahan Indonesia awal per commit
- `A` `CHANGELOG.md` — Membuat catatan perubahan Inggris awal per commit
- `M` `README.id.md` — Menautkan `CHANGELOG.id.md` pada struktur repositori dan bagian catatan perubahan
- `M` `README.md` — Menautkan `CHANGELOG.md` pada struktur repositori dan bagian catatan perubahan

---

## `586bffd` (2026-11-30): Menghapus kode dan CSS dashboard tak terpakai, memperbaiki regex build dan penanganan berkas

Membersihkan helper unggah usang dan selektor CSS tak terpakai yang tersisa setelah penambahan lab gambar, memperbaiki penanganan regex dan kebocoran file handle di skrip Python, serta membangun ulang kedua halaman HTML dashboard.

### Ringkasan perubahan

- **Penghapusan kode mati frontend (`dashboard/src/app.js`, `dashboard/src/base.css`, `dashboard/src/body.html`, `dashboard/src/lab.css`):** Menghapus alur lama `uploadPx`, `S.uploads`, `S.inv`, dan `handleFile` beserta aturan CSS yang tidak direferensikan.
- **Perapihan build dan terjemahan (`dashboard/src/build.py`, `dashboard/src/strings_en.js`, `dashboard/index.html`, `dashboard/index.id.html`):** Memperbaiki penanganan regex/berkas pada build, menghapus entri string Inggris usang, dan membangun ulang kedua HTML dashboard.
- **Keamanan file handle Python (`src/train.py`, `src/export_dashboard.py`, `src/export_experiments.py`, `notebooks/model_comparison.ipynb`):** Mengganti penulisan JSON/teks agar memakai `with open(..., encoding='utf-8')`.

<details>
<summary>Berkas berubah (12)</summary>

- `M` `dashboard/index.html` — Membangun ulang dashboard Inggris setelah pembersihan kode mati
- `M` `dashboard/index.id.html` — Membangun ulang dashboard Indonesia setelah pembersihan kode mati
- `M` `dashboard/src/app.js` — Menghapus helper unggah lama `uploadPx`, `S.uploads`, `S.inv`, dan `handleFile` yang tidak terpakai
- `M` `dashboard/src/base.css` — Menghapus aturan CSS tak terpakai pada stylesheet dasar
- `M` `dashboard/src/body.html` — Menghapus fragmen HTML/CSS usang dari templat isi dashboard
- `M` `dashboard/src/build.py` — Memperbaiki penanganan regex/penggantian dan context manager berkas di skrip build
- `M` `dashboard/src/lab.css` — Merampingkan gaya tak terpakai pada stylesheet lab gambar
- `M` `dashboard/src/strings_en.js` — Menghapus entri string UI Inggris yang sudah usang
- `M` `notebooks/model_comparison.ipynb` — Merapikan penanganan berkas dan sel minor pada notebook perbandingan
- `M` `src/export_dashboard.py` — Menggunakan `with open(..., encoding='utf-8')` untuk penanganan berkas dan merapikan helper ekspor
- `M` `src/export_experiments.py` — Merapikan encoding penanganan berkas pada pengekspor eksperimen
- `M` `src/train.py` — Menutup berkas JSON riwayat pelatihan secara aman dengan `with open(...)`

</details>

---

## `cb2969c` (2026-11-26): Menambahkan ringkasan temuan utama di bagian atas README dwibahasa

Menambahkan bagian ringkasan temuan utama di bagian awal kedua berkas README yang merangkum hasil eksperimen terkontrol untuk CIFAR-10 dan Fashion-MNIST.

### Ringkasan perubahan

- **Ringkasan temuan utama (`README.md`, `README.id.md`):** Menyoroti keunggulan CNN atas MLP sebesar +20,21 poin pada CIFAR-10 dan +3,23 poin pada Fashion-MNIST, lonjakan 90,51% pada fine-tuning EfficientNetV2B0, serta kesetaraan Adam/AdamW.

### Berkas berubah (2)

- `M` `README.id.md` — Menambahkan bagian ringkasan temuan utama di awal README Indonesia
- `M` `README.md` — Menambahkan bagian ringkasan temuan utama di awal README Inggris

---

## `7a987dd` (2026-11-20): Menambahkan input gambar dan evaluasi dataset kustom

Memperluas dashboard dengan kanvas gambar interaktif, pratinjau prapemrosesan, dan alur evaluasi dataset kustom langsung di browser yang mendukung arsip ZIP, folder, dan berkas label CSV.

### Ringkasan perubahan

- **Lab input gambar (`dashboard/src/lab.js`, `dashboard/src/lab.css`, `dashboard/src/app.js`, `dashboard/src/body.html`):** Menambahkan kanvas gambar, pratinjau prapemrosesan grayscale/inversi/pemusatan/ubah ukuran, dan pemeriksaan lewat `Lihat di Alur jaringan`.
- **Evaluasi dataset kustom (`dashboard/src/lab.js`, `dashboard/src/strings_lab_en.js`, `dashboard/src/build.py`):** Menerapkan pemeriksaan impor ZIP/folder/`labels.csv` di browser (hingga 3.000 gambar), pelaporan akurasi/macro-F1/matriks konfusi, ekspor CSV, serta build ulang kedua HTML dashboard.
- **Dokumentasi dan tangkapan layar (`README.md`, `README.id.md`, `docs/screenshots/`):** Mendokumentasikan alur lab dan evaluasi baru serta menambahkan tangkapan layar `lab.png` dan `evaluation.png` versi Inggris dan Indonesia.

<details>
<summary>Berkas berubah (17)</summary>

- `M` `.gitignore` — Mengabaikan berkas uji dataset kustom lokal
- `M` `README.id.md` — Mendokumentasikan kanvas gambar, prapemrosesan gambar, dan evaluasi dataset kustom
- `M` `README.md` — Mendokumentasikan kanvas gambar, prapemrosesan gambar, dan evaluasi dataset kustom
- `M` `dashboard/index.html` — Membangun ulang dashboard dengan lab gambar dan tab evaluasi dataset kustom
- `M` `dashboard/index.id.html` — Membangun ulang dashboard dengan lab gambar dan tab evaluasi dataset kustom
- `M` `dashboard/src/app.js` — Menghubungkan input lab gambar, pratinjau prapemrosesan, dan alur galeri evaluasi
- `M` `dashboard/src/body.html` — Menambahkan markup panel lab input dan bagian evaluasi dataset kustom
- `M` `dashboard/src/build.py` — Menggabungkan `lab.css`, `lab.js`, dan `strings_lab_en.js` ke build dashboard
- `A` `dashboard/src/lab.css` — Menambahkan gaya untuk kanvas gambar, pratinjau prapemrosesan, dan galeri evaluasi
- `A` `dashboard/src/lab.js` — Menambahkan kanvas gambar, pemeriksaan impor ZIP/folder/CSV, dan evaluasi langsung di browser
- `A` `dashboard/src/strings_lab_en.js` — Menambahkan pasangan string UI Indonesia-Inggris untuk lab gambar dan evaluasi
- `A` `docs/screenshots/en/evaluation.png` — Menambahkan tangkapan layar English untuk tampilan evaluation
- `A` `docs/screenshots/en/lab.png` — Menambahkan tangkapan layar English untuk tampilan lab
- `M` `docs/screenshots/en/mlp.png` — Memperbarui tangkapan layar English untuk tampilan mlp
- `A` `docs/screenshots/id/evaluation.png` — Menambahkan tangkapan layar Indonesian untuk tampilan evaluation
- `A` `docs/screenshots/id/lab.png` — Menambahkan tangkapan layar Indonesian untuk tampilan lab
- `M` `docs/screenshots/id/mlp.png` — Memperbarui tangkapan layar Indonesian untuk tampilan mlp

</details>

---

## `9343df9` (2026-11-19): Menghapus berkas run dashboard yang tidak terpakai

Menghapus berkas JSON run Fashion-MNIST EfficientNet seed 2 dan seed 3 yang tidak terpakai serta memperbarui indeks eksperimen dan skrip ekspor agar selaras dengan desain satu seed EfficientNet.

### Ringkasan perubahan

- **Pemangkasan payload run (`dashboard/data/fashion/runs/`):** Menghapus enam berkas `budget__effnet-*__s2.json` dan `s3.json` yang tidak terpakai untuk Adam, AdamW, dan Nadam.
- **Penyelarasan indeks dan skrip (`dashboard/data/*/experiments.json`, `src/export_experiments.py`, `src/check_experiments.py`):** Menghasilkan ulang indeks kedua dataset dan memperbarui aturan ekspor/pemeriksaan.

<details>
<summary>Berkas berubah (10)</summary>

- `M` `dashboard/data/cifar10/experiments.json` — Memperbarui indeks eksperimen CIFAR-10 agar sesuai dengan run yang dipertahankan
- `M` `dashboard/data/fashion/experiments.json` — Memperbarui indeks eksperimen Fashion-MNIST agar sesuai dengan run yang dipertahankan
- `D` `dashboard/data/fashion/runs/budget__effnet-adam__s2.json` — Menghapus berkas run Fashion-MNIST tak terpakai `budget__effnet-adam__s2`
- `D` `dashboard/data/fashion/runs/budget__effnet-adam__s3.json` — Menghapus berkas run Fashion-MNIST tak terpakai `budget__effnet-adam__s3`
- `D` `dashboard/data/fashion/runs/budget__effnet-adamw__s2.json` — Menghapus berkas run Fashion-MNIST tak terpakai `budget__effnet-adamw__s2`
- `D` `dashboard/data/fashion/runs/budget__effnet-adamw__s3.json` — Menghapus berkas run Fashion-MNIST tak terpakai `budget__effnet-adamw__s3`
- `D` `dashboard/data/fashion/runs/budget__effnet-nadam__s2.json` — Menghapus berkas run Fashion-MNIST tak terpakai `budget__effnet-nadam__s2`
- `D` `dashboard/data/fashion/runs/budget__effnet-nadam__s3.json` — Menghapus berkas run Fashion-MNIST tak terpakai `budget__effnet-nadam__s3`
- `M` `src/check_experiments.py` — Memperbarui skrip verifikasi eksperimen untuk himpunan run yang dipertahankan
- `M` `src/export_experiments.py` — Memperbarui pengekspor eksperimen agar melewati berkas EfficientNet multi-seed tak terpakai

</details>

---

## `e774694` (2026-11-19): Menambahkan klasifikasi gambar EfficientNetV2B0 di browser

Mengaktifkan klasifikasi gambar langsung di browser untuk EfficientNetV2B0 melalui ONNX Runtime Web dengan mengekspor model ONNX untuk CIFAR-10 dan Fashion-MNIST serta memverifikasi kesesuaiannya terhadap 10.000 prediksi uji Python.

### Ringkasan perubahan

- **Ekspor model ONNX dan paritas (`src/export_effnet_onnx.py`, `dashboard/data/*/effnet-*.onnx`, `dashboard/data/effnet_onnx.json`):** Mengonversi checkpoint `effnet-adam` dan `effnet-nadam` ke ONNX untuk kedua dataset serta mencatat kesesuaian prediksi 99,93%–100%.
- **Inferensi ONNX di browser (`dashboard/src/app.js`, `dashboard/src/body.html`, `dashboard/src/strings_en.js`, `dashboard/index*.html`):** Menambahkan pemuatan ONNX Runtime Web sesuai permintaan, atlas uji resmi CIFAR-10, antarmuka probabilitas, dan build ulang kedua HTML dashboard.
- **Dokumentasi dan tangkapan layar (`README.md`, `README.id.md`, `docs/screenshots/`, `.gitattributes`):** Memperbarui dokumentasi dengan catatan inferensi ONNX dan memperbarui tangkapan layar EfficientNet/MLP.

<details>
<summary>Berkas berubah (20)</summary>

- `A` `.gitattributes` — Mengatur atribut Git untuk aset biner/ONNX
- `M` `README.id.md` — Mendokumentasikan inferensi ONNX EfficientNetV2B0 di browser beserta ukuran model
- `M` `README.md` — Mendokumentasikan inferensi ONNX EfficientNetV2B0 di browser beserta ukuran model
- `A` `dashboard/data/cifar10/atlas-official.png` — Menambahkan sprite atlas uji resmi 1.000 gambar CIFAR-10
- `A` `dashboard/data/cifar10/effnet-adam.onnx` — Menambahkan bobot ONNX EfficientNetV2B0 CIFAR-10 (ADAM)
- `A` `dashboard/data/cifar10/effnet-nadam.onnx` — Menambahkan bobot ONNX EfficientNetV2B0 CIFAR-10 (NADAM)
- `A` `dashboard/data/effnet_onnx.json` — Menambahkan metadata kesesuaian prediksi ONNX vs Python pada 10.000 gambar uji
- `A` `dashboard/data/fashion/effnet-adam.onnx` — Menambahkan bobot ONNX EfficientNetV2B0 Fashion-MNIST (ADAM)
- `A` `dashboard/data/fashion/effnet-nadam.onnx` — Menambahkan bobot ONNX EfficientNetV2B0 Fashion-MNIST (NADAM)
- `M` `dashboard/index.html` — Membangun ulang dashboard dengan dukungan inferensi ONNX Runtime Web
- `M` `dashboard/index.id.html` — Membangun ulang dashboard dengan dukungan inferensi ONNX Runtime Web
- `M` `dashboard/src/app.js` — Menambahkan pemuatan sesi ONNX Runtime Web dan prapemrosesan/prediksi EfficientNetV2B0
- `M` `dashboard/src/body.html` — Menambahkan elemen tampilan prediksi EfficientNetV2B0 pada bagian jaringan
- `M` `dashboard/src/build.py` — Memperbarui pasangan build untuk UI inferensi EfficientNetV2B0
- `M` `dashboard/src/strings_en.js` — Menambahkan pasangan terjemahan Inggris untuk pesan status ONNX EfficientNetV2B0
- `M` `docs/screenshots/en/effnet.png` — Memperbarui tangkapan layar English tampilan effnet
- `M` `docs/screenshots/en/mlp.png` — Memperbarui tangkapan layar English tampilan mlp
- `M` `docs/screenshots/id/effnet.png` — Memperbarui tangkapan layar Indonesian tampilan effnet
- `M` `docs/screenshots/id/mlp.png` — Memperbarui tangkapan layar Indonesian tampilan mlp
- `A` `src/export_effnet_onnx.py` — Menambahkan skrip konversi checkpoint Keras EfficientNetV2B0 ke ONNX dan verifikasi kesesuaian

</details>

---

## `dd537ed` (2026-11-19): Mendukung unggah gambar seret-dan-lepas di seluruh halaman

Mengganti target seret-dan-lepas yang sebelumnya hanya pada tombol unggah menjadi overlay di seluruh halaman sehingga pengguna dapat menjatuhkan berkas gambar di area mana saja.

### Ringkasan perubahan

- **Listener seret tingkat dokumen (`dashboard/src/app.js`, `dashboard/src/body.html`):** Menambahkan handler global `dragenter`, `dragover`, `dragleave`, dan `drop` beserta overlay petunjuk jatuh gambar satu layar penuh.
- **Sinkronisasi build (`dashboard/src/build.py`, `dashboard/index.html`, `dashboard/index.id.html`):** Menambahkan pasangan string petunjuk Inggris dan membangun ulang kedua halaman HTML dashboard.

### Berkas berubah (5)

- `M` `dashboard/index.html` — Membangun ulang dashboard Inggris dengan overlay seret-dan-lepas seluruh halaman
- `M` `dashboard/index.id.html` — Membangun ulang dashboard Indonesia dengan overlay seret-dan-lepas seluruh halaman
- `M` `dashboard/src/app.js` — Mengganti handler drop khusus tombol dengan listener dragenter/dragover/drop tingkat dokumen
- `M` `dashboard/src/body.html` — Menambahkan markup dan gaya overlay dropzone seluruh halaman
- `M` `dashboard/src/build.py` — Menambahkan pasangan terjemahan Inggris untuk pesan lepas gambar seluruh halaman

---

## `03e707b` (2026-11-19): Menyederhanakan tampilan dataset, model, dan optimizer di dashboard

Merapikan tata letak pemilih dataset, arsitektur, dan optimizer di bagian atas dashboard, menyederhanakan bagian yang tumpang tindih, memperbarui seluruh tangkapan layar dokumentasi dwibahasa, dan membangun ulang halaman.

### Ringkasan perubahan

- **Pemilih dan tampilan yang diringkas (`dashboard/src/app.js`, `dashboard/src/body.html`, `dashboard/src/strings_en.js`, `dashboard/src/build.py`):** Menyederhanakan alur kontrol dataset, model, dan optimizer serta membangun ulang `dashboard/index.html` dan `dashboard/index.id.html`.
- **Pembaruan tangkapan layar dan README (`README.md`, `README.id.md`, `docs/screenshots/`):** Mengganti tangkapan layar lama (`compare`, `comparison`, `curves`, `dark`, `fashion`, `flow`, `training`) dengan tangkapan layar baru `accuracy`, `detail`, `effnet`, `mlp`, `gallery`, dan `mobile`.

<details>
<summary>Berkas berubah (34)</summary>

- `M` `README.id.md` — Memperbarui dokumentasi dan tautan tangkapan layar untuk kontrol yang disederhanakan
- `M` `README.md` — Memperbarui dokumentasi dan tautan tangkapan layar untuk kontrol yang disederhanakan
- `M` `dashboard/index.html` — Membangun ulang dashboard dengan pemilih dataset, model, dan optimizer yang diringkas
- `M` `dashboard/index.id.html` — Membangun ulang dashboard dengan pemilih dataset, model, dan optimizer yang diringkas
- `M` `dashboard/src/app.js` — Menyederhanakan transisi status dataset/model/optimizer dan perenderan grafik
- `M` `dashboard/src/body.html` — Merampingkan tata letak kontrol dan markup bagian pada isi dashboard
- `M` `dashboard/src/build.py` — Menyelaraskan pasangan terjemahan untuk label dashboard yang diringkas
- `M` `dashboard/src/strings_en.js` — Memperbarui teks UI Inggris untuk kontrol yang disederhanakan
- `A` `docs/screenshots/en/accuracy.png` — Menambahkan tangkapan layar English `accuracy`
- `D` `docs/screenshots/en/compare.png` — Menghapus tangkapan layar English `compare`
- `D` `docs/screenshots/en/comparison.png` — Menghapus tangkapan layar English `comparison`
- `D` `docs/screenshots/en/curves.png` — Menghapus tangkapan layar English `curves`
- `D` `docs/screenshots/en/dark.png` — Menghapus tangkapan layar English `dark`
- `A` `docs/screenshots/en/detail.png` — Menambahkan tangkapan layar English `detail`
- `A` `docs/screenshots/en/effnet.png` — Menambahkan tangkapan layar English `effnet`
- `D` `docs/screenshots/en/fashion.png` — Menghapus tangkapan layar English `fashion`
- `D` `docs/screenshots/en/flow.png` — Menghapus tangkapan layar English `flow`
- `M` `docs/screenshots/en/gallery.png` — Memperbarui tangkapan layar English `gallery`
- `A` `docs/screenshots/en/mlp.png` — Menambahkan tangkapan layar English `mlp`
- `M` `docs/screenshots/en/mobile.png` — Memperbarui tangkapan layar English `mobile`
- `D` `docs/screenshots/en/training.png` — Menghapus tangkapan layar English `training`
- `A` `docs/screenshots/id/accuracy.png` — Menambahkan tangkapan layar Indonesian `accuracy`
- `D` `docs/screenshots/id/compare.png` — Menghapus tangkapan layar Indonesian `compare`
- `D` `docs/screenshots/id/comparison.png` — Menghapus tangkapan layar Indonesian `comparison`
- `D` `docs/screenshots/id/curves.png` — Menghapus tangkapan layar Indonesian `curves`
- `D` `docs/screenshots/id/dark.png` — Menghapus tangkapan layar Indonesian `dark`
- `A` `docs/screenshots/id/detail.png` — Menambahkan tangkapan layar Indonesian `detail`
- `A` `docs/screenshots/id/effnet.png` — Menambahkan tangkapan layar Indonesian `effnet`
- `D` `docs/screenshots/id/fashion.png` — Menghapus tangkapan layar Indonesian `fashion`
- `D` `docs/screenshots/id/flow.png` — Menghapus tangkapan layar Indonesian `flow`
- `M` `docs/screenshots/id/gallery.png` — Memperbarui tangkapan layar Indonesian `gallery`
- `A` `docs/screenshots/id/mlp.png` — Menambahkan tangkapan layar Indonesian `mlp`
- `M` `docs/screenshots/id/mobile.png` — Memperbarui tangkapan layar Indonesian `mobile`
- `D` `docs/screenshots/id/training.png` — Menghapus tangkapan layar Indonesian `training`

</details>

---

## `88b844a` (2026-11-19): Membuka perbandingan awal pada hasil EfficientNet dan mendukung build di Windows

Mengatur tampilan perbandingan arsitektur agar langsung terbuka pada hasil EfficientNetV2B0 dengan tautan dari split penuh, serta memperbaiki penanganan path dan encoding Windows pada skrip Python.

### Ringkasan perubahan

- **Perbandingan awal EfficientNet (`dashboard/src/app.js`, `dashboard/src/strings_en.js`, `dashboard/index*.html`):** Membuka mode perbandingan langsung pada hasil EfficientNet dengan navigasi dari tampilan split penuh.
- **Kompatibilitas Windows (`dashboard/src/build.py`, `src/experiments.py`, `src/export_experiments.py`, `src/check_experiments.py`):** Menormalkan penanganan path dan I/O berkas UTF-8 untuk build dan eksekusi eksperimen di Windows.

### Berkas berubah (8)

- `M` `dashboard/index.html` — Membangun ulang dashboard Inggris yang membuka perbandingan pada hasil EfficientNet
- `M` `dashboard/index.id.html` — Membangun ulang dashboard Indonesia yang membuka perbandingan pada hasil EfficientNet
- `M` `dashboard/src/app.js` — Mengatur panel perbandingan awal ke hasil EfficientNet dengan tautan dari split penuh
- `M` `dashboard/src/build.py` — Memperbaiki penanganan path Windows dan menambah pasangan string perbandingan EfficientNet
- `M` `dashboard/src/strings_en.js` — Menambahkan label Inggris untuk tampilan perbandingan EfficientNet
- `M` `src/check_experiments.py` — Memperbaiki penanganan path Windows pada pemeriksa eksperimen
- `M` `src/experiments.py` — Memperbarui runner eksperimen terkontrol untuk path Windows dan split budget EfficientNet
- `M` `src/export_experiments.py` — Memperbarui pengekspor JSON eksperimen untuk path Windows dan tautan perbandingan

---

## `582b580` (2026-11-19): Menambahkan EfficientNetV2B0, eksperimen terkontrol MLP dan CNN, pengalih tema, dan drawer sidebar

Memperkenalkan tolok ukur eksperimen terkontrol yang membandingkan MLP, CNN, dan EfficientNetV2B0 terpralatih pada split tetap 90/10 dan seed berpasangan, menata ulang dashboard ke berkas modular `dashboard/src/` dengan tema gelap dan drawer sidebar, serta menyertakan seluruh artefak split dan run.

### Ringkasan perubahan

- **Pipeline eksperimen terkontrol (`src/experiments.py`, `src/export_experiments.py`, `src/check_experiments.py`, `notebooks/model_comparison.ipynb`):** Menjalankan eksperimen split tetap, seed berpasangan, dan checkpoint macro-F1 pada CIFAR-10 dan Fashion-MNIST serta mengekspor `results/controlled_*.csv` bersama `dashboard/data/*/experiments.json` dan `runs/*.json`.
- **Arsitektur dashboard modular (`dashboard/src/head.html`, `base.css`, `body.html`, `app.js`, `strings_en.js`, `build.py`):** Membangun drawer sidebar responsif, topbar lengket dengan tombol mode gelap, tampilan perbandingan A/B, serta membangun ulang kedua HTML statis.
- **Dokumentasi dan tangkapan layar (`README.md`, `README.id.md`, `docs/screenshots/`, `.gitignore`):** Menambahkan metodologi dan tabel eksperimen terkontrol serta memperbarui tangkapan layar dwibahasa desktop/seluler.

<details>
<summary>Berkas berubah (338)</summary>

- `M` `.gitignore` — Mengabaikan cache lokal dan berkas artefak sementara
- `M` `README.id.md` — Mendokumentasikan eksperimen terkontrol, hasil EfficientNetV2B0, dan perbandingan A/B
- `M` `README.md` — Mendokumentasikan eksperimen terkontrol, hasil EfficientNetV2B0, dan perbandingan A/B
- `A` `dashboard/data/cifar10/experiments.json` — Menambahkan indeks ringkasan eksperimen terkontrol CIFAR-10
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam-e10__s1.json` — Mengekspor payload run dashboard CIFAR-10 `budget__cnn-adam-e10__s1`
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam-e10__s2.json` — Mengekspor payload run dashboard CIFAR-10 `budget__cnn-adam-e10__s2`
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam-e10__s3.json` — Mengekspor payload run dashboard CIFAR-10 `budget__cnn-adam-e10__s3`
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam__s1.json` — Mengekspor payload run dashboard CIFAR-10 `budget__cnn-adam__s1`
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam__s2.json` — Mengekspor payload run dashboard CIFAR-10 `budget__cnn-adam__s2`
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam__s3.json` — Mengekspor payload run dashboard CIFAR-10 `budget__cnn-adam__s3`
- `A` `dashboard/data/cifar10/runs/budget__effnet-adam__s1.json` — Mengekspor payload run dashboard CIFAR-10 `budget__effnet-adam__s1`
- `A` `dashboard/data/cifar10/runs/budget__effnet-adamw__s1.json` — Mengekspor payload run dashboard CIFAR-10 `budget__effnet-adamw__s1`
- `A` `dashboard/data/cifar10/runs/budget__effnet-nadam__s1.json` — Mengekspor payload run dashboard CIFAR-10 `budget__effnet-nadam__s1`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam-e10__s1.json` — Mengekspor payload run dashboard CIFAR-10 `budget__mlp-adam-e10__s1`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam-e10__s2.json` — Mengekspor payload run dashboard CIFAR-10 `budget__mlp-adam-e10__s2`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam-e10__s3.json` — Mengekspor payload run dashboard CIFAR-10 `budget__mlp-adam-e10__s3`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam__s1.json` — Mengekspor payload run dashboard CIFAR-10 `budget__mlp-adam__s1`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam__s2.json` — Mengekspor payload run dashboard CIFAR-10 `budget__mlp-adam__s2`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam__s3.json` — Mengekspor payload run dashboard CIFAR-10 `budget__mlp-adam__s3`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam-e10__s1.json` — Mengekspor payload run dashboard CIFAR-10 `full__cnn-adam-e10__s1`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam-e10__s2.json` — Mengekspor payload run dashboard CIFAR-10 `full__cnn-adam-e10__s2`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam-e10__s3.json` — Mengekspor payload run dashboard CIFAR-10 `full__cnn-adam-e10__s3`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam__s1.json` — Mengekspor payload run dashboard CIFAR-10 `full__cnn-adam__s1`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam__s2.json` — Mengekspor payload run dashboard CIFAR-10 `full__cnn-adam__s2`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam__s3.json` — Mengekspor payload run dashboard CIFAR-10 `full__cnn-adam__s3`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam-e10__s1.json` — Mengekspor payload run dashboard CIFAR-10 `full__mlp-adam-e10__s1`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam-e10__s2.json` — Mengekspor payload run dashboard CIFAR-10 `full__mlp-adam-e10__s2`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam-e10__s3.json` — Mengekspor payload run dashboard CIFAR-10 `full__mlp-adam-e10__s3`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam__s1.json` — Mengekspor payload run dashboard CIFAR-10 `full__mlp-adam__s1`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam__s2.json` — Mengekspor payload run dashboard CIFAR-10 `full__mlp-adam__s2`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam__s3.json` — Mengekspor payload run dashboard CIFAR-10 `full__mlp-adam__s3`
- `A` `dashboard/data/cifar10/runs/historical__cnn-adadelta__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__cnn-adadelta__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-adagrad__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__cnn-adagrad__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-adam__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__cnn-adam__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-adamw__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__cnn-adamw__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-nadam__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__cnn-nadam__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-rmsprop__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__cnn-rmsprop__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-sgd-momentum__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__cnn-sgd-momentum__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-sgd__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__cnn-sgd__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-adadelta__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__mlp-adadelta__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-adagrad__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__mlp-adagrad__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-adam__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__mlp-adam__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-adamw__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__mlp-adamw__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-nadam__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__mlp-nadam__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-rmsprop__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__mlp-rmsprop__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-sgd-momentum__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__mlp-sgd-momentum__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-sgd__s42.json` — Mengekspor payload run dashboard CIFAR-10 `historical__mlp-sgd__s42`
- `A` `dashboard/data/fashion/experiments.json` — Menambahkan indeks ringkasan eksperimen terkontrol Fashion-MNIST
- `A` `dashboard/data/fashion/runs/budget__cnn-adam-e10__s1.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__cnn-adam-e10__s1`
- `A` `dashboard/data/fashion/runs/budget__cnn-adam-e10__s2.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__cnn-adam-e10__s2`
- `A` `dashboard/data/fashion/runs/budget__cnn-adam-e10__s3.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__cnn-adam-e10__s3`
- `A` `dashboard/data/fashion/runs/budget__cnn-adam__s1.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__cnn-adam__s1`
- `A` `dashboard/data/fashion/runs/budget__cnn-adam__s2.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__cnn-adam__s2`
- `A` `dashboard/data/fashion/runs/budget__cnn-adam__s3.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__cnn-adam__s3`
- `A` `dashboard/data/fashion/runs/budget__effnet-adam__s1.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__effnet-adam__s1`
- `A` `dashboard/data/fashion/runs/budget__effnet-adam__s2.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__effnet-adam__s2`
- `A` `dashboard/data/fashion/runs/budget__effnet-adam__s3.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__effnet-adam__s3`
- `A` `dashboard/data/fashion/runs/budget__effnet-adamw__s1.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__effnet-adamw__s1`
- `A` `dashboard/data/fashion/runs/budget__effnet-adamw__s2.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__effnet-adamw__s2`
- `A` `dashboard/data/fashion/runs/budget__effnet-adamw__s3.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__effnet-adamw__s3`
- `A` `dashboard/data/fashion/runs/budget__effnet-nadam__s1.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__effnet-nadam__s1`
- `A` `dashboard/data/fashion/runs/budget__effnet-nadam__s2.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__effnet-nadam__s2`
- `A` `dashboard/data/fashion/runs/budget__effnet-nadam__s3.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__effnet-nadam__s3`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam-e10__s1.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__mlp-adam-e10__s1`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam-e10__s2.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__mlp-adam-e10__s2`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam-e10__s3.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__mlp-adam-e10__s3`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam__s1.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__mlp-adam__s1`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam__s2.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__mlp-adam__s2`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam__s3.json` — Mengekspor payload run dashboard Fashion-MNIST `budget__mlp-adam__s3`
- `A` `dashboard/data/fashion/runs/full__cnn-adam-e10__s1.json` — Mengekspor payload run dashboard Fashion-MNIST `full__cnn-adam-e10__s1`
- `A` `dashboard/data/fashion/runs/full__cnn-adam-e10__s2.json` — Mengekspor payload run dashboard Fashion-MNIST `full__cnn-adam-e10__s2`
- `A` `dashboard/data/fashion/runs/full__cnn-adam-e10__s3.json` — Mengekspor payload run dashboard Fashion-MNIST `full__cnn-adam-e10__s3`
- `A` `dashboard/data/fashion/runs/full__cnn-adam__s1.json` — Mengekspor payload run dashboard Fashion-MNIST `full__cnn-adam__s1`
- `A` `dashboard/data/fashion/runs/full__cnn-adam__s2.json` — Mengekspor payload run dashboard Fashion-MNIST `full__cnn-adam__s2`
- `A` `dashboard/data/fashion/runs/full__cnn-adam__s3.json` — Mengekspor payload run dashboard Fashion-MNIST `full__cnn-adam__s3`
- `A` `dashboard/data/fashion/runs/full__mlp-adam-e10__s1.json` — Mengekspor payload run dashboard Fashion-MNIST `full__mlp-adam-e10__s1`
- `A` `dashboard/data/fashion/runs/full__mlp-adam-e10__s2.json` — Mengekspor payload run dashboard Fashion-MNIST `full__mlp-adam-e10__s2`
- `A` `dashboard/data/fashion/runs/full__mlp-adam-e10__s3.json` — Mengekspor payload run dashboard Fashion-MNIST `full__mlp-adam-e10__s3`
- `A` `dashboard/data/fashion/runs/full__mlp-adam__s1.json` — Mengekspor payload run dashboard Fashion-MNIST `full__mlp-adam__s1`
- `A` `dashboard/data/fashion/runs/full__mlp-adam__s2.json` — Mengekspor payload run dashboard Fashion-MNIST `full__mlp-adam__s2`
- `A` `dashboard/data/fashion/runs/full__mlp-adam__s3.json` — Mengekspor payload run dashboard Fashion-MNIST `full__mlp-adam__s3`
- `A` `dashboard/data/fashion/runs/historical__cnn-adadelta__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__cnn-adadelta__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-adagrad__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__cnn-adagrad__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-adam__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__cnn-adam__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-adamw__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__cnn-adamw__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-nadam__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__cnn-nadam__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-rmsprop__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__cnn-rmsprop__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-sgd-momentum__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__cnn-sgd-momentum__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-sgd__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__cnn-sgd__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-adadelta__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__mlp-adadelta__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-adagrad__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__mlp-adagrad__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-adam__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__mlp-adam__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-adamw__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__mlp-adamw__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-nadam__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__mlp-nadam__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-rmsprop__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__mlp-rmsprop__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-sgd-momentum__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__mlp-sgd-momentum__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-sgd__s42.json` — Mengekspor payload run dashboard Fashion-MNIST `historical__mlp-sgd__s42`
- `M` `dashboard/index.html` — Membangun ulang dashboard dengan perbandingan eksperimen terkontrol, pengalih tema, dan drawer sidebar
- `M` `dashboard/index.id.html` — Membangun ulang dashboard dengan perbandingan eksperimen terkontrol, pengalih tema, dan drawer sidebar
- `A` `dashboard/src/app.js` — Menambahkan grafik eksperimen terkontrol, perbandingan A/B, pengalih tema, dan logika drawer sidebar
- `A` `dashboard/src/base.css` — Menambahkan variabel tema dasar, grid tata letak responsif, dan gaya sidebar
- `A` `dashboard/src/body.html` — Menambahkan templat HTML terstruktur untuk topbar, drawer sidebar, dan bagian eksperimen
- `A` `dashboard/src/build.py` — Menambahkan builder HTML modular untuk merakit halaman dashboard Indonesia dan Inggris
- `A` `dashboard/src/head.html` — Menambahkan metadata `<head>` HTML dan skrip inisialisasi tema gelap
- `A` `dashboard/src/strings_en.js` — Menambahkan kamus terjemahan Inggris untuk UI eksperimen terkontrol
- `D` `docs/screenshots/en/collapsed.png` — Menghapus tangkapan layar English `collapsed`
- `M` `docs/screenshots/en/compare.png` — Memperbarui tangkapan layar English `compare`
- `A` `docs/screenshots/en/comparison.png` — Menambahkan tangkapan layar English `comparison`
- `A` `docs/screenshots/en/curves.png` — Menambahkan tangkapan layar English `curves`
- `M` `docs/screenshots/en/dark.png` — Memperbarui tangkapan layar English `dark`
- `D` `docs/screenshots/en/detail.png` — Menghapus tangkapan layar English `detail`
- `M` `docs/screenshots/en/fashion.png` — Memperbarui tangkapan layar English `fashion`
- `M` `docs/screenshots/en/flow.png` — Memperbarui tangkapan layar English `flow`
- `M` `docs/screenshots/en/gallery.png` — Memperbarui tangkapan layar English `gallery`
- `D` `docs/screenshots/en/mlp.png` — Menghapus tangkapan layar English `mlp`
- `M` `docs/screenshots/en/mobile.png` — Memperbarui tangkapan layar English `mobile`
- `M` `docs/screenshots/en/training.png` — Memperbarui tangkapan layar English `training`
- `D` `docs/screenshots/id/collapsed.png` — Menghapus tangkapan layar Indonesian `collapsed`
- `M` `docs/screenshots/id/compare.png` — Memperbarui tangkapan layar Indonesian `compare`
- `A` `docs/screenshots/id/comparison.png` — Menambahkan tangkapan layar Indonesian `comparison`
- `A` `docs/screenshots/id/curves.png` — Menambahkan tangkapan layar Indonesian `curves`
- `M` `docs/screenshots/id/dark.png` — Memperbarui tangkapan layar Indonesian `dark`
- `D` `docs/screenshots/id/detail.png` — Menghapus tangkapan layar Indonesian `detail`
- `M` `docs/screenshots/id/fashion.png` — Memperbarui tangkapan layar Indonesian `fashion`
- `M` `docs/screenshots/id/flow.png` — Memperbarui tangkapan layar Indonesian `flow`
- `M` `docs/screenshots/id/gallery.png` — Memperbarui tangkapan layar Indonesian `gallery`
- `D` `docs/screenshots/id/mlp.png` — Menghapus tangkapan layar Indonesian `mlp`
- `M` `docs/screenshots/id/mobile.png` — Memperbarui tangkapan layar Indonesian `mobile`
- `M` `docs/screenshots/id/training.png` — Memperbarui tangkapan layar Indonesian `training`
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/epoch10/metrics.json` — Menyimpan artefak budget cifar10 `epoch10/metrics.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/epoch10/test_predictions.npz` — Menyimpan artefak budget cifar10 `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/history.json` — Menyimpan artefak budget cifar10 `history.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/metrics.json` — Menyimpan artefak budget cifar10 `metrics.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/run.json` — Menyimpan artefak budget cifar10 `run.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/test_predictions.npz` — Menyimpan artefak budget cifar10 `test_predictions.npz` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/epoch10/metrics.json` — Menyimpan artefak budget cifar10 `epoch10/metrics.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/epoch10/test_predictions.npz` — Menyimpan artefak budget cifar10 `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/history.json` — Menyimpan artefak budget cifar10 `history.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/metrics.json` — Menyimpan artefak budget cifar10 `metrics.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/run.json` — Menyimpan artefak budget cifar10 `run.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/test_predictions.npz` — Menyimpan artefak budget cifar10 `test_predictions.npz` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/epoch10/metrics.json` — Menyimpan artefak budget cifar10 `epoch10/metrics.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/epoch10/test_predictions.npz` — Menyimpan artefak budget cifar10 `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/history.json` — Menyimpan artefak budget cifar10 `history.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/metrics.json` — Menyimpan artefak budget cifar10 `metrics.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/run.json` — Menyimpan artefak budget cifar10 `run.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/test_predictions.npz` — Menyimpan artefak budget cifar10 `test_predictions.npz` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/effnet-adam/seed-1/history.json` — Menyimpan artefak budget cifar10 `history.json` untuk `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adam/seed-1/metrics.json` — Menyimpan artefak budget cifar10 `metrics.json` untuk `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adam/seed-1/run.json` — Menyimpan artefak budget cifar10 `run.json` untuk `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adam/seed-1/test_predictions.npz` — Menyimpan artefak budget cifar10 `test_predictions.npz` untuk `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adamw/seed-1/history.json` — Menyimpan artefak budget cifar10 `history.json` untuk `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adamw/seed-1/metrics.json` — Menyimpan artefak budget cifar10 `metrics.json` untuk `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adamw/seed-1/run.json` — Menyimpan artefak budget cifar10 `run.json` untuk `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adamw/seed-1/test_predictions.npz` — Menyimpan artefak budget cifar10 `test_predictions.npz` untuk `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-nadam/seed-1/history.json` — Menyimpan artefak budget cifar10 `history.json` untuk `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-nadam/seed-1/metrics.json` — Menyimpan artefak budget cifar10 `metrics.json` untuk `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-nadam/seed-1/run.json` — Menyimpan artefak budget cifar10 `run.json` untuk `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-nadam/seed-1/test_predictions.npz` — Menyimpan artefak budget cifar10 `test_predictions.npz` untuk `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-warmup/seed-1/history.json` — Menyimpan artefak budget cifar10 `history.json` untuk `effnet-warmup` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-warmup/seed-1/run.json` — Menyimpan artefak budget cifar10 `run.json` untuk `effnet-warmup` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/epoch10/metrics.json` — Menyimpan artefak budget cifar10 `epoch10/metrics.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/epoch10/test_predictions.npz` — Menyimpan artefak budget cifar10 `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/history.json` — Menyimpan artefak budget cifar10 `history.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/metrics.json` — Menyimpan artefak budget cifar10 `metrics.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/run.json` — Menyimpan artefak budget cifar10 `run.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/test_predictions.npz` — Menyimpan artefak budget cifar10 `test_predictions.npz` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/epoch10/metrics.json` — Menyimpan artefak budget cifar10 `epoch10/metrics.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/epoch10/test_predictions.npz` — Menyimpan artefak budget cifar10 `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/history.json` — Menyimpan artefak budget cifar10 `history.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/metrics.json` — Menyimpan artefak budget cifar10 `metrics.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/run.json` — Menyimpan artefak budget cifar10 `run.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/test_predictions.npz` — Menyimpan artefak budget cifar10 `test_predictions.npz` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/epoch10/metrics.json` — Menyimpan artefak budget cifar10 `epoch10/metrics.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/epoch10/test_predictions.npz` — Menyimpan artefak budget cifar10 `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/history.json` — Menyimpan artefak budget cifar10 `history.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/metrics.json` — Menyimpan artefak budget cifar10 `metrics.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/run.json` — Menyimpan artefak budget cifar10 `run.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/test_predictions.npz` — Menyimpan artefak budget cifar10 `test_predictions.npz` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/epoch10/metrics.json` — Menyimpan artefak budget fashion `epoch10/metrics.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/epoch10/test_predictions.npz` — Menyimpan artefak budget fashion `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/history.json` — Menyimpan artefak budget fashion `history.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/run.json` — Menyimpan artefak budget fashion `run.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/epoch10/metrics.json` — Menyimpan artefak budget fashion `epoch10/metrics.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/epoch10/test_predictions.npz` — Menyimpan artefak budget fashion `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/history.json` — Menyimpan artefak budget fashion `history.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/run.json` — Menyimpan artefak budget fashion `run.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/epoch10/metrics.json` — Menyimpan artefak budget fashion `epoch10/metrics.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/epoch10/test_predictions.npz` — Menyimpan artefak budget fashion `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/history.json` — Menyimpan artefak budget fashion `history.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/run.json` — Menyimpan artefak budget fashion `run.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-1/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-1/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-1/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-1/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-2/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-2/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `effnet-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-2/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-2/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `effnet-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-3/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-3/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `effnet-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-3/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-3/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `effnet-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-1/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-1/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-1/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-1/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-2/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-adamw` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-2/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `effnet-adamw` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-2/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-adamw` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-2/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `effnet-adamw` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-3/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-adamw` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-3/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `effnet-adamw` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-3/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-adamw` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-3/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `effnet-adamw` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-1/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-1/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-1/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-1/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-2/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-nadam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-2/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `effnet-nadam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-2/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-nadam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-2/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `effnet-nadam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-3/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-nadam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-3/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `effnet-nadam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-3/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-nadam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-3/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `effnet-nadam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-1/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-warmup` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-1/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-warmup` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-2/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-warmup` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-2/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-warmup` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-3/history.json` — Menyimpan artefak budget fashion `history.json` untuk `effnet-warmup` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-3/run.json` — Menyimpan artefak budget fashion `run.json` untuk `effnet-warmup` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/epoch10/metrics.json` — Menyimpan artefak budget fashion `epoch10/metrics.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/epoch10/test_predictions.npz` — Menyimpan artefak budget fashion `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/history.json` — Menyimpan artefak budget fashion `history.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/run.json` — Menyimpan artefak budget fashion `run.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/epoch10/metrics.json` — Menyimpan artefak budget fashion `epoch10/metrics.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/epoch10/test_predictions.npz` — Menyimpan artefak budget fashion `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/history.json` — Menyimpan artefak budget fashion `history.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/run.json` — Menyimpan artefak budget fashion `run.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/epoch10/metrics.json` — Menyimpan artefak budget fashion `epoch10/metrics.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/epoch10/test_predictions.npz` — Menyimpan artefak budget fashion `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/history.json` — Menyimpan artefak budget fashion `history.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/metrics.json` — Menyimpan artefak budget fashion `metrics.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/run.json` — Menyimpan artefak budget fashion `run.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/test_predictions.npz` — Menyimpan artefak budget fashion `test_predictions.npz` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/epoch10/metrics.json` — Menyimpan artefak full cifar10 `epoch10/metrics.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/epoch10/test_predictions.npz` — Menyimpan artefak full cifar10 `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/history.json` — Menyimpan artefak full cifar10 `history.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/metrics.json` — Menyimpan artefak full cifar10 `metrics.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/run.json` — Menyimpan artefak full cifar10 `run.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/test_predictions.npz` — Menyimpan artefak full cifar10 `test_predictions.npz` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/epoch10/metrics.json` — Menyimpan artefak full cifar10 `epoch10/metrics.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/epoch10/test_predictions.npz` — Menyimpan artefak full cifar10 `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/history.json` — Menyimpan artefak full cifar10 `history.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/metrics.json` — Menyimpan artefak full cifar10 `metrics.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/run.json` — Menyimpan artefak full cifar10 `run.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/test_predictions.npz` — Menyimpan artefak full cifar10 `test_predictions.npz` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/epoch10/metrics.json` — Menyimpan artefak full cifar10 `epoch10/metrics.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/epoch10/test_predictions.npz` — Menyimpan artefak full cifar10 `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/history.json` — Menyimpan artefak full cifar10 `history.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/metrics.json` — Menyimpan artefak full cifar10 `metrics.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/run.json` — Menyimpan artefak full cifar10 `run.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/test_predictions.npz` — Menyimpan artefak full cifar10 `test_predictions.npz` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/epoch10/metrics.json` — Menyimpan artefak full cifar10 `epoch10/metrics.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/epoch10/test_predictions.npz` — Menyimpan artefak full cifar10 `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/history.json` — Menyimpan artefak full cifar10 `history.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/metrics.json` — Menyimpan artefak full cifar10 `metrics.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/run.json` — Menyimpan artefak full cifar10 `run.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/test_predictions.npz` — Menyimpan artefak full cifar10 `test_predictions.npz` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/epoch10/metrics.json` — Menyimpan artefak full cifar10 `epoch10/metrics.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/epoch10/test_predictions.npz` — Menyimpan artefak full cifar10 `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/history.json` — Menyimpan artefak full cifar10 `history.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/metrics.json` — Menyimpan artefak full cifar10 `metrics.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/run.json` — Menyimpan artefak full cifar10 `run.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/test_predictions.npz` — Menyimpan artefak full cifar10 `test_predictions.npz` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/epoch10/metrics.json` — Menyimpan artefak full cifar10 `epoch10/metrics.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/epoch10/test_predictions.npz` — Menyimpan artefak full cifar10 `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/history.json` — Menyimpan artefak full cifar10 `history.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/metrics.json` — Menyimpan artefak full cifar10 `metrics.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/run.json` — Menyimpan artefak full cifar10 `run.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/test_predictions.npz` — Menyimpan artefak full cifar10 `test_predictions.npz` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/epoch10/metrics.json` — Menyimpan artefak full fashion `epoch10/metrics.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/epoch10/test_predictions.npz` — Menyimpan artefak full fashion `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/history.json` — Menyimpan artefak full fashion `history.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/metrics.json` — Menyimpan artefak full fashion `metrics.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/run.json` — Menyimpan artefak full fashion `run.json` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/test_predictions.npz` — Menyimpan artefak full fashion `test_predictions.npz` untuk `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/epoch10/metrics.json` — Menyimpan artefak full fashion `epoch10/metrics.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/epoch10/test_predictions.npz` — Menyimpan artefak full fashion `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/history.json` — Menyimpan artefak full fashion `history.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/metrics.json` — Menyimpan artefak full fashion `metrics.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/run.json` — Menyimpan artefak full fashion `run.json` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/test_predictions.npz` — Menyimpan artefak full fashion `test_predictions.npz` untuk `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/epoch10/metrics.json` — Menyimpan artefak full fashion `epoch10/metrics.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/epoch10/test_predictions.npz` — Menyimpan artefak full fashion `epoch10/test_predictions.npz` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/history.json` — Menyimpan artefak full fashion `history.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/metrics.json` — Menyimpan artefak full fashion `metrics.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/run.json` — Menyimpan artefak full fashion `run.json` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/test_predictions.npz` — Menyimpan artefak full fashion `test_predictions.npz` untuk `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/epoch10/metrics.json` — Menyimpan artefak full fashion `epoch10/metrics.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/epoch10/test_predictions.npz` — Menyimpan artefak full fashion `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/history.json` — Menyimpan artefak full fashion `history.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/metrics.json` — Menyimpan artefak full fashion `metrics.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/run.json` — Menyimpan artefak full fashion `run.json` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/test_predictions.npz` — Menyimpan artefak full fashion `test_predictions.npz` untuk `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/epoch10/metrics.json` — Menyimpan artefak full fashion `epoch10/metrics.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/epoch10/test_predictions.npz` — Menyimpan artefak full fashion `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/history.json` — Menyimpan artefak full fashion `history.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/metrics.json` — Menyimpan artefak full fashion `metrics.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/run.json` — Menyimpan artefak full fashion `run.json` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/test_predictions.npz` — Menyimpan artefak full fashion `test_predictions.npz` untuk `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/epoch10/metrics.json` — Menyimpan artefak full fashion `epoch10/metrics.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/epoch10/test_predictions.npz` — Menyimpan artefak full fashion `epoch10/test_predictions.npz` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/history.json` — Menyimpan artefak full fashion `history.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/metrics.json` — Menyimpan artefak full fashion `metrics.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/run.json` — Menyimpan artefak full fashion `run.json` untuk `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/test_predictions.npz` — Menyimpan artefak full fashion `test_predictions.npz` untuk `mlp-adam` (seed-3)
- `A` `experiments/splits/cifar10.json` — Menambahkan definisi split tetap `cifar10.json`
- `A` `experiments/splits/cifar10_jpeg_to_official.json` — Menambahkan definisi split tetap `cifar10_jpeg_to_official.json`
- `A` `experiments/splits/fashion.json` — Menambahkan definisi split tetap `fashion.json`
- `A` `notebooks/model_comparison.ipynb` — Menambahkan notebook Colab untuk eksperimen terkontrol MLP/CNN/EfficientNetV2B0
- `A` `results/controlled_runs.csv` — Menambahkan CSV metrik run eksperimen terkontrol per seed
- `A` `results/controlled_summary.csv` — Menambahkan CSV ringkasan rata-rata/simpangan baku eksperimen terkontrol
- `A` `src/check_experiments.py` — Menambahkan skrip verifikasi split, identitas warm-up, dan metrik
- `A` `src/experiments.py` — Menambahkan pipeline pelatihan dan evaluasi eksperimen terkontrol
- `A` `src/export_experiments.py` — Menambahkan skrip ekspor run terkontrol ke `dashboard/data/`

</details>

---

## `a3eb6e0` (2026-11-19): Menambahkan pengalih model MLP dan CNN, sidebar lipat, dan model terlatih

Menambahkan pengalih arsitektur langsung di browser antara MLP polos dan CNN 2-blok pada kedelapan optimizer, mengekspor berkas bobot terpisah `w-mlp-*.json` dan `w-cnn-*.json`, serta mengarsipkan seluruh 32 model `.keras` terlatih beserta riwayat pelatihannya.

### Ringkasan perubahan

- **Skrip pelatihan dan ekspor (`src/train.py`, `src/export_dashboard.py`, `notebooks/cnn_optimizers.ipynb`):** Melatih MLP dan CNN pada 8 optimizer di CIFAR-10 dan Fashion-MNIST serta menyimpan 32 checkpoint `.keras` dan `.history.json` di `models/`.
- **Payload dashboard per arsitektur (`dashboard/data/*/w-mlp-*.json`, `w-cnn-*.json`, `data.json`, `summary.json`):** Mengganti berkas `w-*.json` model tunggal menjadi ekspor bobot terpisah untuk MLP dan CNN.
- **UI pengalih model dan dokumentasi (`dashboard/index*.html`, `README*.md`, `docs/screenshots/`, `results/`):** Menambahkan pemilih MLP/CNN, sidebar lipat, pembaruan tabel hasil CSV/JSON, serta memperbarui tangkapan layar.

<details>
<summary>Berkas berubah (146)</summary>

- `M` `.gitignore` — Memperbarui pola pengabaian untuk checkpoint model dan cache
- `M` `README.id.md` — Mendokumentasikan pengalih arsitektur MLP/CNN dan sidebar lipat
- `M` `README.md` — Mendokumentasikan pengalih arsitektur MLP/CNN dan sidebar lipat
- `M` `dashboard/data/cifar10/data.json` — Memperbarui metadata dashboard CIFAR-10 untuk model MLP dan CNN
- `D` `dashboard/data/cifar10/w-adadelta.json` — Menghapus berkas bobot lama arsitektur tunggal CIFAR-10 `w-adadelta`
- `D` `dashboard/data/cifar10/w-adagrad.json` — Menghapus berkas bobot lama arsitektur tunggal CIFAR-10 `w-adagrad`
- `D` `dashboard/data/cifar10/w-adam.json` — Menghapus berkas bobot lama arsitektur tunggal CIFAR-10 `w-adam`
- `D` `dashboard/data/cifar10/w-adamw.json` — Menghapus berkas bobot lama arsitektur tunggal CIFAR-10 `w-adamw`
- `A` `dashboard/data/cifar10/w-cnn-adadelta.json` — Mengekspor bobot 16-bit CIFAR-10 `w-cnn-adadelta`
- `A` `dashboard/data/cifar10/w-cnn-adagrad.json` — Mengekspor bobot 16-bit CIFAR-10 `w-cnn-adagrad`
- `A` `dashboard/data/cifar10/w-cnn-adam.json` — Mengekspor bobot 16-bit CIFAR-10 `w-cnn-adam`
- `A` `dashboard/data/cifar10/w-cnn-adamw.json` — Mengekspor bobot 16-bit CIFAR-10 `w-cnn-adamw`
- `A` `dashboard/data/cifar10/w-cnn-nadam.json` — Mengekspor bobot 16-bit CIFAR-10 `w-cnn-nadam`
- `A` `dashboard/data/cifar10/w-cnn-rmsprop.json` — Mengekspor bobot 16-bit CIFAR-10 `w-cnn-rmsprop`
- `A` `dashboard/data/cifar10/w-cnn-sgd-momentum.json` — Mengekspor bobot 16-bit CIFAR-10 `w-cnn-sgd-momentum`
- `A` `dashboard/data/cifar10/w-cnn-sgd.json` — Mengekspor bobot 16-bit CIFAR-10 `w-cnn-sgd`
- `A` `dashboard/data/cifar10/w-mlp-adadelta.json` — Mengekspor bobot 16-bit CIFAR-10 `w-mlp-adadelta`
- `A` `dashboard/data/cifar10/w-mlp-adagrad.json` — Mengekspor bobot 16-bit CIFAR-10 `w-mlp-adagrad`
- `A` `dashboard/data/cifar10/w-mlp-adam.json` — Mengekspor bobot 16-bit CIFAR-10 `w-mlp-adam`
- `A` `dashboard/data/cifar10/w-mlp-adamw.json` — Mengekspor bobot 16-bit CIFAR-10 `w-mlp-adamw`
- `A` `dashboard/data/cifar10/w-mlp-nadam.json` — Mengekspor bobot 16-bit CIFAR-10 `w-mlp-nadam`
- `A` `dashboard/data/cifar10/w-mlp-rmsprop.json` — Mengekspor bobot 16-bit CIFAR-10 `w-mlp-rmsprop`
- `A` `dashboard/data/cifar10/w-mlp-sgd-momentum.json` — Mengekspor bobot 16-bit CIFAR-10 `w-mlp-sgd-momentum`
- `A` `dashboard/data/cifar10/w-mlp-sgd.json` — Mengekspor bobot 16-bit CIFAR-10 `w-mlp-sgd`
- `D` `dashboard/data/cifar10/w-nadam.json` — Menghapus berkas bobot lama arsitektur tunggal CIFAR-10 `w-nadam`
- `D` `dashboard/data/cifar10/w-rmsprop.json` — Menghapus berkas bobot lama arsitektur tunggal CIFAR-10 `w-rmsprop`
- `D` `dashboard/data/cifar10/w-sgd-momentum.json` — Menghapus berkas bobot lama arsitektur tunggal CIFAR-10 `w-sgd-momentum`
- `D` `dashboard/data/cifar10/w-sgd.json` — Menghapus berkas bobot lama arsitektur tunggal CIFAR-10 `w-sgd`
- `M` `dashboard/data/fashion/data.json` — Memperbarui metadata dashboard Fashion-MNIST untuk model MLP dan CNN
- `D` `dashboard/data/fashion/w-adadelta.json` — Menghapus berkas bobot lama arsitektur tunggal Fashion-MNIST `w-adadelta`
- `D` `dashboard/data/fashion/w-adagrad.json` — Menghapus berkas bobot lama arsitektur tunggal Fashion-MNIST `w-adagrad`
- `D` `dashboard/data/fashion/w-adam.json` — Menghapus berkas bobot lama arsitektur tunggal Fashion-MNIST `w-adam`
- `D` `dashboard/data/fashion/w-adamw.json` — Menghapus berkas bobot lama arsitektur tunggal Fashion-MNIST `w-adamw`
- `A` `dashboard/data/fashion/w-cnn-adadelta.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-cnn-adadelta`
- `A` `dashboard/data/fashion/w-cnn-adagrad.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-cnn-adagrad`
- `A` `dashboard/data/fashion/w-cnn-adam.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-cnn-adam`
- `A` `dashboard/data/fashion/w-cnn-adamw.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-cnn-adamw`
- `A` `dashboard/data/fashion/w-cnn-nadam.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-cnn-nadam`
- `A` `dashboard/data/fashion/w-cnn-rmsprop.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-cnn-rmsprop`
- `A` `dashboard/data/fashion/w-cnn-sgd-momentum.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-cnn-sgd-momentum`
- `A` `dashboard/data/fashion/w-cnn-sgd.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-cnn-sgd`
- `A` `dashboard/data/fashion/w-mlp-adadelta.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-mlp-adadelta`
- `A` `dashboard/data/fashion/w-mlp-adagrad.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-mlp-adagrad`
- `A` `dashboard/data/fashion/w-mlp-adam.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-mlp-adam`
- `A` `dashboard/data/fashion/w-mlp-adamw.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-mlp-adamw`
- `A` `dashboard/data/fashion/w-mlp-nadam.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-mlp-nadam`
- `A` `dashboard/data/fashion/w-mlp-rmsprop.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-mlp-rmsprop`
- `A` `dashboard/data/fashion/w-mlp-sgd-momentum.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-mlp-sgd-momentum`
- `A` `dashboard/data/fashion/w-mlp-sgd.json` — Mengekspor bobot 16-bit Fashion-MNIST `w-mlp-sgd`
- `D` `dashboard/data/fashion/w-nadam.json` — Menghapus berkas bobot lama arsitektur tunggal Fashion-MNIST `w-nadam`
- `D` `dashboard/data/fashion/w-rmsprop.json` — Menghapus berkas bobot lama arsitektur tunggal Fashion-MNIST `w-rmsprop`
- `D` `dashboard/data/fashion/w-sgd-momentum.json` — Menghapus berkas bobot lama arsitektur tunggal Fashion-MNIST `w-sgd-momentum`
- `D` `dashboard/data/fashion/w-sgd.json` — Menghapus berkas bobot lama arsitektur tunggal Fashion-MNIST `w-sgd`
- `M` `dashboard/data/summary.json` — Memperbarui metrik ringkasan lintas dataset untuk MLP dan CNN
- `M` `dashboard/index.html` — Memperbarui dashboard dengan pengalih MLP/CNN dan sidebar lipat
- `M` `dashboard/index.id.html` — Memperbarui dashboard dengan pengalih MLP/CNN dan sidebar lipat
- `A` `docs/screenshots/en/collapsed.png` — Menambahkan tangkapan layar English `collapsed`
- `M` `docs/screenshots/en/compare.png` — Memperbarui tangkapan layar English `compare`
- `M` `docs/screenshots/en/dark.png` — Memperbarui tangkapan layar English `dark`
- `M` `docs/screenshots/en/detail.png` — Memperbarui tangkapan layar English `detail`
- `M` `docs/screenshots/en/fashion.png` — Memperbarui tangkapan layar English `fashion`
- `M` `docs/screenshots/en/flow.png` — Memperbarui tangkapan layar English `flow`
- `M` `docs/screenshots/en/gallery.png` — Memperbarui tangkapan layar English `gallery`
- `A` `docs/screenshots/en/mlp.png` — Menambahkan tangkapan layar English `mlp`
- `M` `docs/screenshots/en/mobile.png` — Memperbarui tangkapan layar English `mobile`
- `M` `docs/screenshots/en/training.png` — Memperbarui tangkapan layar English `training`
- `A` `docs/screenshots/id/collapsed.png` — Menambahkan tangkapan layar Indonesian `collapsed`
- `M` `docs/screenshots/id/compare.png` — Memperbarui tangkapan layar Indonesian `compare`
- `M` `docs/screenshots/id/dark.png` — Memperbarui tangkapan layar Indonesian `dark`
- `M` `docs/screenshots/id/detail.png` — Memperbarui tangkapan layar Indonesian `detail`
- `M` `docs/screenshots/id/fashion.png` — Memperbarui tangkapan layar Indonesian `fashion`
- `M` `docs/screenshots/id/flow.png` — Memperbarui tangkapan layar Indonesian `flow`
- `M` `docs/screenshots/id/gallery.png` — Memperbarui tangkapan layar Indonesian `gallery`
- `A` `docs/screenshots/id/mlp.png` — Menambahkan tangkapan layar Indonesian `mlp`
- `M` `docs/screenshots/id/mobile.png` — Memperbarui tangkapan layar Indonesian `mobile`
- `M` `docs/screenshots/id/training.png` — Memperbarui tangkapan layar Indonesian `training`
- `A` `models/cifar10/cnn-adadelta.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `cnn-adadelta.history.json`
- `A` `models/cifar10/cnn-adadelta.keras` — Menyimpan model Keras terlatih CIFAR-10 `cnn-adadelta.keras`
- `A` `models/cifar10/cnn-adagrad.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `cnn-adagrad.history.json`
- `A` `models/cifar10/cnn-adagrad.keras` — Menyimpan model Keras terlatih CIFAR-10 `cnn-adagrad.keras`
- `A` `models/cifar10/cnn-adam.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `cnn-adam.history.json`
- `A` `models/cifar10/cnn-adam.keras` — Menyimpan model Keras terlatih CIFAR-10 `cnn-adam.keras`
- `A` `models/cifar10/cnn-adamw.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `cnn-adamw.history.json`
- `A` `models/cifar10/cnn-adamw.keras` — Menyimpan model Keras terlatih CIFAR-10 `cnn-adamw.keras`
- `A` `models/cifar10/cnn-nadam.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `cnn-nadam.history.json`
- `A` `models/cifar10/cnn-nadam.keras` — Menyimpan model Keras terlatih CIFAR-10 `cnn-nadam.keras`
- `A` `models/cifar10/cnn-rmsprop.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `cnn-rmsprop.history.json`
- `A` `models/cifar10/cnn-rmsprop.keras` — Menyimpan model Keras terlatih CIFAR-10 `cnn-rmsprop.keras`
- `A` `models/cifar10/cnn-sgd-momentum.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `cnn-sgd-momentum.history.json`
- `A` `models/cifar10/cnn-sgd-momentum.keras` — Menyimpan model Keras terlatih CIFAR-10 `cnn-sgd-momentum.keras`
- `A` `models/cifar10/cnn-sgd.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `cnn-sgd.history.json`
- `A` `models/cifar10/cnn-sgd.keras` — Menyimpan model Keras terlatih CIFAR-10 `cnn-sgd.keras`
- `A` `models/cifar10/mlp-adadelta.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `mlp-adadelta.history.json`
- `A` `models/cifar10/mlp-adadelta.keras` — Menyimpan model Keras terlatih CIFAR-10 `mlp-adadelta.keras`
- `A` `models/cifar10/mlp-adagrad.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `mlp-adagrad.history.json`
- `A` `models/cifar10/mlp-adagrad.keras` — Menyimpan model Keras terlatih CIFAR-10 `mlp-adagrad.keras`
- `A` `models/cifar10/mlp-adam.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `mlp-adam.history.json`
- `A` `models/cifar10/mlp-adam.keras` — Menyimpan model Keras terlatih CIFAR-10 `mlp-adam.keras`
- `A` `models/cifar10/mlp-adamw.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `mlp-adamw.history.json`
- `A` `models/cifar10/mlp-adamw.keras` — Menyimpan model Keras terlatih CIFAR-10 `mlp-adamw.keras`
- `A` `models/cifar10/mlp-nadam.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `mlp-nadam.history.json`
- `A` `models/cifar10/mlp-nadam.keras` — Menyimpan model Keras terlatih CIFAR-10 `mlp-nadam.keras`
- `A` `models/cifar10/mlp-rmsprop.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `mlp-rmsprop.history.json`
- `A` `models/cifar10/mlp-rmsprop.keras` — Menyimpan model Keras terlatih CIFAR-10 `mlp-rmsprop.keras`
- `A` `models/cifar10/mlp-sgd-momentum.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `mlp-sgd-momentum.history.json`
- `A` `models/cifar10/mlp-sgd-momentum.keras` — Menyimpan model Keras terlatih CIFAR-10 `mlp-sgd-momentum.keras`
- `A` `models/cifar10/mlp-sgd.history.json` — Menyimpan riwayat pelatihan CIFAR-10 `mlp-sgd.history.json`
- `A` `models/cifar10/mlp-sgd.keras` — Menyimpan model Keras terlatih CIFAR-10 `mlp-sgd.keras`
- `A` `models/fashion/cnn-adadelta.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `cnn-adadelta.history.json`
- `A` `models/fashion/cnn-adadelta.keras` — Menyimpan model Keras terlatih Fashion-MNIST `cnn-adadelta.keras`
- `A` `models/fashion/cnn-adagrad.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `cnn-adagrad.history.json`
- `A` `models/fashion/cnn-adagrad.keras` — Menyimpan model Keras terlatih Fashion-MNIST `cnn-adagrad.keras`
- `A` `models/fashion/cnn-adam.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `cnn-adam.history.json`
- `A` `models/fashion/cnn-adam.keras` — Menyimpan model Keras terlatih Fashion-MNIST `cnn-adam.keras`
- `A` `models/fashion/cnn-adamw.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `cnn-adamw.history.json`
- `A` `models/fashion/cnn-adamw.keras` — Menyimpan model Keras terlatih Fashion-MNIST `cnn-adamw.keras`
- `A` `models/fashion/cnn-nadam.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `cnn-nadam.history.json`
- `A` `models/fashion/cnn-nadam.keras` — Menyimpan model Keras terlatih Fashion-MNIST `cnn-nadam.keras`
- `A` `models/fashion/cnn-rmsprop.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `cnn-rmsprop.history.json`
- `A` `models/fashion/cnn-rmsprop.keras` — Menyimpan model Keras terlatih Fashion-MNIST `cnn-rmsprop.keras`
- `A` `models/fashion/cnn-sgd-momentum.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `cnn-sgd-momentum.history.json`
- `A` `models/fashion/cnn-sgd-momentum.keras` — Menyimpan model Keras terlatih Fashion-MNIST `cnn-sgd-momentum.keras`
- `A` `models/fashion/cnn-sgd.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `cnn-sgd.history.json`
- `A` `models/fashion/cnn-sgd.keras` — Menyimpan model Keras terlatih Fashion-MNIST `cnn-sgd.keras`
- `A` `models/fashion/mlp-adadelta.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `mlp-adadelta.history.json`
- `A` `models/fashion/mlp-adadelta.keras` — Menyimpan model Keras terlatih Fashion-MNIST `mlp-adadelta.keras`
- `A` `models/fashion/mlp-adagrad.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `mlp-adagrad.history.json`
- `A` `models/fashion/mlp-adagrad.keras` — Menyimpan model Keras terlatih Fashion-MNIST `mlp-adagrad.keras`
- `A` `models/fashion/mlp-adam.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `mlp-adam.history.json`
- `A` `models/fashion/mlp-adam.keras` — Menyimpan model Keras terlatih Fashion-MNIST `mlp-adam.keras`
- `A` `models/fashion/mlp-adamw.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `mlp-adamw.history.json`
- `A` `models/fashion/mlp-adamw.keras` — Menyimpan model Keras terlatih Fashion-MNIST `mlp-adamw.keras`
- `A` `models/fashion/mlp-nadam.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `mlp-nadam.history.json`
- `A` `models/fashion/mlp-nadam.keras` — Menyimpan model Keras terlatih Fashion-MNIST `mlp-nadam.keras`
- `A` `models/fashion/mlp-rmsprop.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `mlp-rmsprop.history.json`
- `A` `models/fashion/mlp-rmsprop.keras` — Menyimpan model Keras terlatih Fashion-MNIST `mlp-rmsprop.keras`
- `A` `models/fashion/mlp-sgd-momentum.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `mlp-sgd-momentum.history.json`
- `A` `models/fashion/mlp-sgd-momentum.keras` — Menyimpan model Keras terlatih Fashion-MNIST `mlp-sgd-momentum.keras`
- `A` `models/fashion/mlp-sgd.history.json` — Menyimpan riwayat pelatihan Fashion-MNIST `mlp-sgd.history.json`
- `A` `models/fashion/mlp-sgd.keras` — Menyimpan model Keras terlatih Fashion-MNIST `mlp-sgd.keras`
- `M` `notebooks/cnn_optimizers.ipynb` — Memperbarui notebook pelatihan untuk melatih MLP dan CNN pada 8 optimizer
- `M` `results/cifar10_results.csv` — Memperbarui tabel hasil CIFAR-10 dengan akurasi MLP dan CNN
- `M` `results/fashion_results.csv` — Memperbarui tabel hasil Fashion-MNIST dengan akurasi MLP dan CNN
- `M` `results/training_history.json` — Memperbarui riwayat pelatihan per epoch gabungan untuk MLP dan CNN
- `M` `src/export_dashboard.py` — Memperbarui pengekspor untuk menghasilkan payload bobot `w-mlp-*.json` dan `w-cnn-*.json`
- `M` `src/train.py` — Memperbarui skrip pelatihan agar mendukung arsitektur MLP dan CNN

</details>

---

## `b56027c` (2026-11-18): Memperbarui data ekspor dashboard dan .gitignore

Menyertakan payload JSON ekspor dashboard per dataset (`data.json`, `w-*.json`, dan `summary.json`) di bawah `dashboard/data/` untuk CIFAR-10 dan Fashion-MNIST serta menyesuaikan `.gitignore` agar artefak data tersebut tetap terlacak.

### Ringkasan perubahan

- **Ekspor JSON per dataset (`dashboard/data/cifar10/`, `dashboard/data/fashion/`, `dashboard/data/summary.json`):** Menambahkan berkas `data.json` dan 8 berkas bobot optimizer per dataset bersama JSON ringkasan gabungan.
- **Konfigurasi ignore (`.gitignore`):** Memperbarui aturan ignore agar berkas data ekspor dashboard tetap terlacak Git.

<details>
<summary>Berkas berubah (20)</summary>

- `M` `.gitignore` — Menyesuaikan aturan ignore untuk direktori data ekspor dashboard
- `A` `dashboard/data/cifar10/data.json` — Menambahkan JSON gambar uji dan metadata run CIFAR-10
- `A` `dashboard/data/cifar10/w-adadelta.json` — Menambahkan bobot ekspor CIFAR-10 untuk `adadelta`
- `A` `dashboard/data/cifar10/w-adagrad.json` — Menambahkan bobot ekspor CIFAR-10 untuk `adagrad`
- `A` `dashboard/data/cifar10/w-adam.json` — Menambahkan bobot ekspor CIFAR-10 untuk `adam`
- `A` `dashboard/data/cifar10/w-adamw.json` — Menambahkan bobot ekspor CIFAR-10 untuk `adamw`
- `A` `dashboard/data/cifar10/w-nadam.json` — Menambahkan bobot ekspor CIFAR-10 untuk `nadam`
- `A` `dashboard/data/cifar10/w-rmsprop.json` — Menambahkan bobot ekspor CIFAR-10 untuk `rmsprop`
- `A` `dashboard/data/cifar10/w-sgd-momentum.json` — Menambahkan bobot ekspor CIFAR-10 untuk `sgd-momentum`
- `A` `dashboard/data/cifar10/w-sgd.json` — Menambahkan bobot ekspor CIFAR-10 untuk `sgd`
- `A` `dashboard/data/fashion/data.json` — Menambahkan JSON gambar uji dan metadata run Fashion-MNIST
- `A` `dashboard/data/fashion/w-adadelta.json` — Menambahkan bobot ekspor Fashion-MNIST untuk `adadelta`
- `A` `dashboard/data/fashion/w-adagrad.json` — Menambahkan bobot ekspor Fashion-MNIST untuk `adagrad`
- `A` `dashboard/data/fashion/w-adam.json` — Menambahkan bobot ekspor Fashion-MNIST untuk `adam`
- `A` `dashboard/data/fashion/w-adamw.json` — Menambahkan bobot ekspor Fashion-MNIST untuk `adamw`
- `A` `dashboard/data/fashion/w-nadam.json` — Menambahkan bobot ekspor Fashion-MNIST untuk `nadam`
- `A` `dashboard/data/fashion/w-rmsprop.json` — Menambahkan bobot ekspor Fashion-MNIST untuk `rmsprop`
- `A` `dashboard/data/fashion/w-sgd-momentum.json` — Menambahkan bobot ekspor Fashion-MNIST untuk `sgd-momentum`
- `A` `dashboard/data/fashion/w-sgd.json` — Menambahkan bobot ekspor Fashion-MNIST untuk `sgd`
- `A` `dashboard/data/summary.json` — Menambahkan JSON ringkasan tolok ukur lintas dataset

</details>

---

## `6f0942b` (2026-11-18): Menambahkan pengalih dataset, menata ulang data dashboard, dan menulis ulang README

Memperluas pipeline pelatihan, ekspor, dan dashboard agar mendukung Fashion-MNIST dan CIFAR-10, menata ulang aset JSON datar keluar dari `dashboard/`, mengganti nama notebook pelatihan, serta menulis ulang README dwibahasa.

### Ringkasan perubahan

- **Pelatihan dan ekspor dua dataset (`src/train.py`, `src/export_dashboard.py`, `notebooks/cnn_optimizers.ipynb`):** Menambahkan dukungan `--dataset` untuk CIFAR-10 dan Fashion-MNIST, mengganti nama notebook, dan mengekspor `results/cifar10_results.csv` serta `results/fashion_results.csv`.
- **Pengalih dataset dashboard (`dashboard/index.html`, `dashboard/index.id.html`):** Menambahkan pengalih dataset di UI dan menghapus berkas lama `dashboard/data.json` serta `dashboard/w-*.json` di akar `dashboard/`.
- **Dokumentasi dan tangkapan layar (`README.md`, `README.id.md`, `docs/screenshots/`, `.gitignore`):** Menulis ulang kedua README untuk alur dua dataset, menambahkan `fashion.png`, dan memperbarui tangkapan layar yang ada.

<details>
<summary>Berkas berubah (37)</summary>

- `A` `.gitignore` — Menambahkan `.gitignore` awal untuk artefak Python/model
- `M` `README.id.md` — Menulis ulang dokumentasi untuk dashboard dua dataset dan alur reproduksi
- `M` `README.md` — Menulis ulang dokumentasi untuk dashboard dua dataset dan alur reproduksi
- `D` `dashboard/data.json` — Menghapus payload dashboard tingkat akar lama `data.json`
- `M` `dashboard/index.html` — Memperbarui dashboard dengan pengalih dataset dan aset modular
- `M` `dashboard/index.id.html` — Memperbarui dashboard dengan pengalih dataset dan aset modular
- `D` `dashboard/w-adadelta.json` — Menghapus payload dashboard tingkat akar lama `w-adadelta.json`
- `D` `dashboard/w-adagrad.json` — Menghapus payload dashboard tingkat akar lama `w-adagrad.json`
- `D` `dashboard/w-adam.json` — Menghapus payload dashboard tingkat akar lama `w-adam.json`
- `D` `dashboard/w-adamw.json` — Menghapus payload dashboard tingkat akar lama `w-adamw.json`
- `D` `dashboard/w-nadam.json` — Menghapus payload dashboard tingkat akar lama `w-nadam.json`
- `D` `dashboard/w-rmsprop.json` — Menghapus payload dashboard tingkat akar lama `w-rmsprop.json`
- `D` `dashboard/w-sgd-momentum.json` — Menghapus payload dashboard tingkat akar lama `w-sgd-momentum.json`
- `D` `dashboard/w-sgd.json` — Menghapus payload dashboard tingkat akar lama `w-sgd.json`
- `M` `docs/screenshots/en/compare.png` — Memperbarui tangkapan layar English `compare`
- `M` `docs/screenshots/en/dark.png` — Memperbarui tangkapan layar English `dark`
- `M` `docs/screenshots/en/detail.png` — Memperbarui tangkapan layar English `detail`
- `A` `docs/screenshots/en/fashion.png` — Menambahkan tangkapan layar English `fashion`
- `M` `docs/screenshots/en/flow.png` — Memperbarui tangkapan layar English `flow`
- `M` `docs/screenshots/en/gallery.png` — Memperbarui tangkapan layar English `gallery`
- `M` `docs/screenshots/en/mobile.png` — Memperbarui tangkapan layar English `mobile`
- `M` `docs/screenshots/en/training.png` — Memperbarui tangkapan layar English `training`
- `M` `docs/screenshots/id/compare.png` — Memperbarui tangkapan layar Indonesian `compare`
- `M` `docs/screenshots/id/dark.png` — Memperbarui tangkapan layar Indonesian `dark`
- `M` `docs/screenshots/id/detail.png` — Memperbarui tangkapan layar Indonesian `detail`
- `A` `docs/screenshots/id/fashion.png` — Menambahkan tangkapan layar Indonesian `fashion`
- `M` `docs/screenshots/id/flow.png` — Memperbarui tangkapan layar Indonesian `flow`
- `M` `docs/screenshots/id/gallery.png` — Memperbarui tangkapan layar Indonesian `gallery`
- `M` `docs/screenshots/id/mobile.png` — Memperbarui tangkapan layar Indonesian `mobile`
- `M` `docs/screenshots/id/training.png` — Memperbarui tangkapan layar Indonesian `training`
- `R` `notebooks/cifar10_cnn_optimizers.ipynb` -> `notebooks/cnn_optimizers.ipynb` — Mengganti nama notebook dari judul khusus CIFAR-10 ke `cnn_optimizers.ipynb` multi-dataset
- `A` `results/cifar10_results.csv` — Menambahkan CSV hasil akurasi optimizer CIFAR-10
- `A` `results/fashion_results.csv` — Menambahkan CSV hasil akurasi optimizer Fashion-MNIST
- `D` `results/optimizer_results.csv` — Menghapus CSV hasil dataset tunggal lama
- `M` `results/training_history.json` — Memperbarui riwayat pelatihan untuk CIFAR-10 dan Fashion-MNIST
- `M` `src/export_dashboard.py` — Memperbarui pengekspor agar menulis ke subfolder per dataset
- `M` `src/train.py` — Memperbarui skrip pelatihan untuk mendukung `--dataset fashion` dan `cifar10`

</details>

---

## `82b7015` (2026-11-17): Unggahan awal dashboard penjelajah optimizer CNN dan hasil pelatihan

Rilis awal repositori yang berisi skrip pelatihan CNN CIFAR-10, pengekspor bobot 16-bit untuk browser, dashboard interaktif dwibahasa mandiri, hasil pelatihan, tangkapan layar, dan dokumentasi dwibahasa.

### Ringkasan perubahan

- **Pelatihan dan ekspor bobot (`src/train.py`, `src/export_dashboard.py`, `notebooks/cifar10_cnn_optimizers.ipynb`, `requirements.txt`):** Melatih 8 optimizer dari bobot awal identik dan mengekspor `dashboard/data.json` serta `dashboard/w-*.json`.
- **Dashboard interaktif dwibahasa (`dashboard/index.html`, `dashboard/index.id.html`, `index.html`):** Membangun visualisasi forward pass langsung, peta fitur, kurva pelatihan, dan galeri uji dalam bahasa Inggris dan Indonesia.
- **Hasil dan dokumentasi (`results/`, `docs/screenshots/`, `README.md`, `README.id.md`):** Menerbitkan hasil CSV/JSON akurasi optimizer, 14 tangkapan layar dwibahasa, dan README proyek.

<details>
<summary>Berkas berubah (34)</summary>

- `A` `README.id.md` — README dwibahasa awal yang mendokumentasikan penjelajah optimizer CNN
- `A` `README.md` — README dwibahasa awal yang mendokumentasikan penjelajah optimizer CNN
- `A` `dashboard/data.json` — Payload metadata dashboard dan sampel uji CIFAR-10 awal
- `A` `dashboard/index.html` — Halaman dashboard interaktif mandiri awal
- `A` `dashboard/index.id.html` — Halaman dashboard interaktif mandiri awal
- `A` `dashboard/w-adadelta.json` — Bobot CNN CIFAR-10 ekspor awal untuk `adadelta`
- `A` `dashboard/w-adagrad.json` — Bobot CNN CIFAR-10 ekspor awal untuk `adagrad`
- `A` `dashboard/w-adam.json` — Bobot CNN CIFAR-10 ekspor awal untuk `adam`
- `A` `dashboard/w-adamw.json` — Bobot CNN CIFAR-10 ekspor awal untuk `adamw`
- `A` `dashboard/w-nadam.json` — Bobot CNN CIFAR-10 ekspor awal untuk `nadam`
- `A` `dashboard/w-rmsprop.json` — Bobot CNN CIFAR-10 ekspor awal untuk `rmsprop`
- `A` `dashboard/w-sgd-momentum.json` — Bobot CNN CIFAR-10 ekspor awal untuk `sgd-momentum`
- `A` `dashboard/w-sgd.json` — Bobot CNN CIFAR-10 ekspor awal untuk `sgd`
- `A` `docs/screenshots/en/compare.png` — Tangkapan layar awal English tampilan compare
- `A` `docs/screenshots/en/dark.png` — Tangkapan layar awal English tampilan dark
- `A` `docs/screenshots/en/detail.png` — Tangkapan layar awal English tampilan detail
- `A` `docs/screenshots/en/flow.png` — Tangkapan layar awal English tampilan flow
- `A` `docs/screenshots/en/gallery.png` — Tangkapan layar awal English tampilan gallery
- `A` `docs/screenshots/en/mobile.png` — Tangkapan layar awal English tampilan mobile
- `A` `docs/screenshots/en/training.png` — Tangkapan layar awal English tampilan training
- `A` `docs/screenshots/id/compare.png` — Tangkapan layar awal Indonesian tampilan compare
- `A` `docs/screenshots/id/dark.png` — Tangkapan layar awal Indonesian tampilan dark
- `A` `docs/screenshots/id/detail.png` — Tangkapan layar awal Indonesian tampilan detail
- `A` `docs/screenshots/id/flow.png` — Tangkapan layar awal Indonesian tampilan flow
- `A` `docs/screenshots/id/gallery.png` — Tangkapan layar awal Indonesian tampilan gallery
- `A` `docs/screenshots/id/mobile.png` — Tangkapan layar awal Indonesian tampilan mobile
- `A` `docs/screenshots/id/training.png` — Tangkapan layar awal Indonesian tampilan training
- `A` `index.html` — Halaman pengalihan akar menuju `dashboard/`
- `A` `notebooks/cifar10_cnn_optimizers.ipynb` — Notebook pelatihan Colab awal untuk optimizer CIFAR-10
- `A` `requirements.txt` — Daftar dependensi Python awal
- `A` `results/optimizer_results.csv` — Tabel akurasi optimizer CIFAR-10 awal
- `A` `results/training_history.json` — JSON riwayat pelatihan per epoch awal
- `A` `src/export_dashboard.py` — Skrip awal pengekspor bobot `.keras` dan ubin uji untuk browser
- `A` `src/train.py` — Skrip pelatihan awal untuk 8 optimizer CNN

</details>
