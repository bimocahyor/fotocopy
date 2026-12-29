# Dinar Jaya — Website Fotokopi

Website statis responsif untuk menampilkan layanan Dinar Jaya dan menerima permintaan pesanan melalui WhatsApp.

## Identitas usaha yang sudah dikonfigurasi

- **Nama:** Dinar Jaya
- **WhatsApp:** 0823-2042-2529
- **Alamat:** Jl. Turangga, No. 45
- **Jam operasional:** Buka 24 jam, tutup setiap Sabtu pukul 22.00 sampai Minggu pukul 12.00.
- **Tema:** Hitam, putih, dan emas.

## Menjalankan website

Buka `index.html` di browser, atau aktifkan GitHub Pages sekali melalui **Settings → Pages → Build and deployment → Source → GitHub Actions**. Setelah sumber dipilih, workflow `.github/workflows/pages.yml` akan otomatis menerbitkan website setiap kali ada push ke branch `main`.

## Mengubah harga layanan

Harga pada daftar layanan masih berupa **harga contoh awal**. Sesuaikan dengan tarif resmi toko melalui array `SERVICES` di bagian `<script>` pada `index.html`. Setiap layanan memiliki properti `price` sebagai harga satuan.

Konfigurasi identitas toko tersedia pada objek `SHOP`:

- `SHOP.name`: nama usaha.
- `SHOP.whatsapp`: nomor WhatsApp dalam format internasional tanpa tanda +, spasi, atau strip.
- `SHOP.address`: alamat toko.
- `SHOP.hours`: keterangan jam operasional.

## Catatan pemesanan

Formulir membentuk ringkasan pesanan dan membuka WhatsApp toko. File yang dipilih di formulir **tidak otomatis dilampirkan** ke WhatsApp; pelanggan perlu melampirkannya kembali di chat. Harga yang tampil adalah estimasi awal dan harus dikonfirmasi petugas.

## Batasan versi awal

Versi ini belum menggunakan backend/database, dashboard admin, atau penyimpanan file. Untuk pencatatan order, status pesanan, dan unggah file otomatis, diperlukan backend/database serta penyimpanan file terkelola.
