# Jelajah Nusantara — Project UAS Pemrograman Web 1

## Identitas
- **Nama:** Syasya Nadia Herlani
- **NIM:** 241091700343
- **Nomor absensi:** 25
- **Tema:** Website Informasi Wisata Daerah
- **Mata kuliah:** Pemrograman Web 1
- **Program Studi:** Sistem Informasi — Universitas Pamulang Kampus Serang

## Deskripsi
Jelajah Nusantara merupakan website informasi wisata daerah yang membantu pengunjung mengenal destinasi wisata Indonesia, lokasi, perkiraan harga tiket, fasilitas, serta menyimpan rencana kunjungan.

## Fitur
- Navigasi halaman dan tampilan responsif untuk desktop maupun smartphone.
- Kartu informasi lima destinasi: Bali, Bromo, Labuan Bajo, Raja Ampat, dan Yogyakarta.
- Pencarian destinasi dan filter kategori.
- Formulir rencana kunjungan dengan validasi nama, email, nomor telepon, tanggal, dan jumlah pengunjung.
- Data rencana kunjungan dapat ditambah dan dihapus serta disimpan menggunakan `localStorage`.
- Formulir untuk menambah dan menghapus destinasi.
- Pengambilan data JSON menggunakan jQuery `$.getJSON()` melalui AJAX tanpa memuat ulang halaman.
- Manipulasi DOM dan event handling menggunakan JavaScript serta jQuery.
- Efek jQuery: `fadeIn()`, `mouseenter`, `mouseleave`, `dblclick`, `focus`, dan `blur`.

## Teknologi
HTML5, CSS3, JavaScript, jQuery 3.7.1, AJAX, JSON, dan localStorage.

## Struktur folder
```text
Jelajah_Nusantara_UAS/
├── index.html
├── README.md
├── css/
│   └── style.css
├── js/
│   └── script.js
├── data/
│   └── destinasi.json
└── assets/
    └── images/
        ├── bali.webp
        ├── bromo.webp
        ├── labuan-bajo.webp
        ├── raja-ampat.webp
        └── yogyakarta.webp
```

## Cara menjalankan
1. Ekstrak folder project.
2. Buka folder menggunakan Visual Studio Code.
3. Jalankan `index.html` dengan ekstensi Live Server agar permintaan AJAX ke `data/destinasi.json` dapat berjalan.
4. Website juga dapat dipublikasikan melalui GitHub Pages.

## Tautan
- **Website:** Isi setelah website dipublikasikan melalui GitHub Pages.
- **Repository GitHub:** Isi setelah repository dibuat.
- **Video tutorial:** Tempel tautan Google Drive atau YouTube Unlisted setelah video selesai direkam.

## Screenshot
Tambahkan screenshot halaman beranda, daftar destinasi, formulir rencana kunjungan, dan tampilan smartphone setelah website dijalankan.

## Catatan
Harga tiket merupakan perkiraan contoh untuk kebutuhan demonstrasi project, bukan informasi harga resmi terbaru. Periksa kembali harga dan ketentuan pada pengelola destinasi sebelum berkunjung.
