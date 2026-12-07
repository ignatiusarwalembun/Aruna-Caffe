# ARUNA Cold Brew ☕
### Responsive Product Landing Page — RADIOOS Portfolio / Project 001

**ARUNA V3.0 · Full-Screen Responsive Edition**

ARUNA adalah konsep landing page untuk brand cold brew fiktif, dikembangkan sebagai proyek portofolio RADIOOS. Website ini dirancang untuk memperkenalkan produk F&B secara visual, membangun identitas merek, dan mengarahkan pengunjung dari pengenalan produk menuju simulasi pemesanan.

> Project ini merupakan demonstrasi front-end, bukan toko yang menerima pesanan atau pembayaran sungguhan.

## Preview website

Screenshot berikut dihasilkan dari source code website ini menggunakan Chromium pada resolusi desktop dan smartphone. Proses capture dapat direproduksi melalui GitHub Actions pada repository ini.

### Desktop — Hero (1366 × 768)

![ARUNA desktop hero](screenshots/desktop-hero.png)

### Desktop — Koleksi produk

![ARUNA desktop collection](screenshots/desktop-collection.png)

### Mobile — Hero dan koleksi (390 × 844)

<p align="center">
  <img src="screenshots/mobile-hero.png" alt="ARUNA mobile hero" width="320">
  <img src="screenshots/mobile-collection.png" alt="ARUNA mobile collection" width="320">
</p>

## Tujuan project

- Membuat landing page promosi produk dengan identitas visual premium dan konsisten.
- Memberikan pengalaman yang nyaman pada laptop, tablet, dan smartphone.
- Menyusun alur konversi yang jelas: pengenalan produk, pilihan varian, cerita brand, FAQ, dan CTA pemesanan.
- Menjaga deployment tetap sederhana tanpa build tool atau database.

## Fitur utama

| Fitur | Deskripsi |
| --- | --- |
| Hero section | Headline promosi dan ilustrasi produk SVG custom. |
| Product collection | Tiga varian cold brew, carousel responsif, dan pilihan varian yang terhubung ke form. |
| Brand story | Penjelasan konsep dan karakter produk. |
| FAQ | Accordion untuk menjawab pertanyaan pengunjung. |
| Simulasi pemesanan | Pemilihan paket dan formulir lokal; tidak mengirim transaksi. |
| Responsive viewport | Lima section menyesuaikan area layar dengan mempertimbangkan navigasi sticky. |
| Mobile navigation | Menu ringkas, floating CTA kontekstual dan dukungan tombol Escape. |
| Animasi | AOS, transisi interaktif, scroll progress, dan dukungan reduced motion. |
| Offline fallback | Navigasi, carousel native dan formulir tetap berfungsi jika CDN gagal. |

## Technology stack

| Teknologi | Kegunaan |
| --- | --- |
| HTML5 | Struktur semantik dan formulir |
| CSS3 | Grid, Flexbox, clamp(), viewport units, media queries |
| Vanilla JavaScript | Interaksi, carousel fallback, scroll progress, dan simulasi form |
| SVG | Ilustrasi produk tertanam dalam HTML |
| [AOS 2.3.4](https://github.com/michalsnik/aos) | Animasi saat scrolling (MIT) |
| [Swiper 11.2.10](https://github.com/nolimits4web/swiper) | Carousel responsif (MIT) |
| [Lucide 0.468.0](https://github.com/lucide-icons/lucide) | Ikon SVG (ISC) |
| ResizeObserver | Pengukuran tinggi navigasi dan penyesuaian viewport |

Library dimuat melalui CDN dengan versi yang dikunci. Seluruh komponen inti, CSS, JavaScript, dan ilustrasi website berada dalam satu file HTML.

## Responsive design

Layout menggunakan tinggi viewport yang tersedia, bukan tinggi tetap dalam piksel. Section boleh bertambah tinggi pada layar kecil atau ketika FAQ dibuka agar konten tidak terpotong. Carousel menyesuaikan jumlah slide dengan lebar perangkat.

Pengujian V3 dilakukan menggunakan Chromium dengan CDN diblokir, pada ukuran berikut:

| Viewport | Kategori |
| --- | --- |
| 1366 × 768 | Laptop |
| 1280 × 720 | Laptop |
| 1024 × 600 | Laptop kecil |
| 768 × 1024 | Tablet |
| 390 × 844 | Mobile |
| 360 × 640 | Mobile kecil |
| 320 × 568 | Mobile compact |
| 844 × 390 | Mobile landscape |

Pengujian tersebut tidak menemukan horizontal overflow pada dokumen maupun error JavaScript. Menu mobile, carousel fallback, pemilihan paket, dan simulasi form juga diuji pada 390 × 844. Perangkat fisik dan jalur CDN aktif belum diuji langsung.

## Cara menjalankan

### Lokal

1. Clone repository:

```bash
git clone https://github.com/ignatiusarwalembun/Aruna-Caffe.git
cd Aruna-Caffe
```

2. Buka `index.html` dengan browser. Tidak perlu Node.js, PHP, database, maupun instalasi dependency untuk penggunaan website.

Alternatif server lokal (jika Python tersedia):

```bash
python -m http.server 8000
```

Buka http://localhost:8000.

### Hostinger

1. Masuk ke File Manager.
2. Upload `index.html` ke folder `public_html` pada domain yang dituju.
3. Buka domain melalui browser.

### GitHub Pages (opsional)

Buka Settings → Pages → Deploy from a branch, pilih `main` dan `/ (root)`, lalu simpan. GitHub Pages belum diaktifkan oleh project ini.

## Struktur repository

```text
Aruna-Caffe/
├── index.html
├── README.md
├── screenshots/
│   ├── desktop-hero.png
│   ├── desktop-collection.png
│   ├── mobile-hero.png
│   └── mobile-collection.png
└── .github/workflows/portfolio-previews.yml
```

Folder screenshots dibuat otomatis oleh workflow capture. Workflow dapat dijalankan kembali dari tab Actions ketika source code diperbarui.

## Kustomisasi

- Ubah nama brand, copywriting, serta CTA di markup HTML.
- Ubah warna, typography, spacing, dan breakpoint pada blok CSS.
- Ubah nama dan deskripsi produk pada data varian di JavaScript.
- Ganti form simulasi dengan layanan pemesanan atau backend sesuai kebutuhan client jika diterapkan pada bisnis nyata.

## Riwayat pengembangan

- **V1:** landing page single-file, identitas visual dan ilustrasi produk.
- **V2:** AOS, Swiper, Lucide, sticky navigation dan interaksi tambahan.
- **V3:** full-screen responsive layout, penyesuaian viewport dan fallback.

## Credits

**Developed for RADIOOS — Web Development Portfolio.**

ARUNA Cold Brew adalah brand fiktif untuk demonstrasi. Nama, harga, produk, dan transaksi pada website bukan penawaran bisnis nyata. Lisensi masing-masing library pihak ketiga tetap berlaku; repository ini tidak menetapkan lisensi baru untuk source code utama.

