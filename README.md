# RuangCetak — Website Fotokopi

Website statis responsif untuk display layanan fotokopi/percetakan dan menerima permintaan pesanan melalui WhatsApp.

## Menjalankan
Buka `index.html` di browser, atau aktifkan GitHub Pages dari **Settings → Pages → Deploy from a branch → main → /(root)**.

## Konfigurasi wajib sebelum dipublikasikan
Buka bagian `<script>` di `index.html` lalu sesuaikan:

- `SHOP.name`: nama usaha.
- `SHOP.whatsapp`: nomor WhatsApp toko dalam format internasional, hanya angka. Contoh Indonesia: `62812xxxxxxxx`.
- `SERVICES`: nama layanan dan harga satuan sesuai daftar harga toko.
- Bagian footer: alamat, jam operasional, dan informasi kontak.

## Catatan alur pemesanan
Formulir membentuk ringkasan pesanan dan membuka WhatsApp toko. File yang dipilih di formulir **tidak otomatis dilampirkan** ke WhatsApp; pelanggan perlu melampirkannya kembali di chat. Harga pada website adalah estimasi awal dan harus dikonfirmasi petugas.

## Batasan versi awal
Versi ini tidak menggunakan backend/database, dashboard admin, atau penyimpanan file. Jangan memasukkan data sensitif pelanggan selain yang diperlukan untuk pemesanan. Untuk pencatatan order, status pesanan, dan upload file otomatis, tambahkan backend/database dan penyimpanan file terkelola.
