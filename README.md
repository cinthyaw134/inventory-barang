# Data Alat WiFi - Versi File PHP

Versi ini tidak memakai MySQL atau phpMyAdmin. Data disimpan di folder `data/`:
- `items.php`
- `transactions.php`
- `categories.php`
- `users.php`

Pastikan folder `data` dapat ditulis oleh PHP/web server. Untuk XAMPP Windows biasanya sudah bisa. Jalankan dari `http://localhost/inventory-app/`.


## Penyimpanan Data
Data aplikasi tidak menggunakan database dan tidak menggunakan file PHP sebagai database. Semua data disimpan dalam format JSON di file teks `.txt` pada folder `data/`:

- `data/items.txt` - daftar alat dan stok
- `data/transactions.txt` - riwayat stok masuk/keluar
- `data/categories.txt` - kategori
- `data/users.txt` - akun pengguna

PHP membaca dan memperbarui file TXT tersebut. Folder `data/` juga dilindungi `.htaccess` agar isi TXT tidak dapat dibuka langsung melalui browser.
