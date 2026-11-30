# Lab8Web
# Praktikum 8 – PHP dan Database MySQL

**Mata Kuliah:** Pemrograman Web

**Nama Praktikum:** Praktikum 8 – PHP dan Database MySQL

## A. Tujuan Praktikum

1. Memahami konsep dasar Database.
2. Memahami konsep dasar CRUD menggunakan PHP.
3. Membuat program CRUD sederhana menggunakan PHP.

## B. Persiapan

Pada praktikum ini, aplikasi dibuat menggunakan beberapa perangkat lunak berikut:

- XAMPP sebagai web server dan database server.
- Apache dan MySQL sebagai layanan server.
- phpMyAdmin untuk mengelola database.
- Visual Studio Code sebagai text editor.
- PHP sebagai bahasa pemrograman.
- MySQL sebagai sistem manajemen database.

## C. Langkah-Langkah Praktikum

### 1. Menjalankan XAMPP

Langkah pertama adalah menjalankan XAMPP Control Panel, kemudian mengaktifkan Apache dan MySQL dengan menekan tombol Start.

Setelah kedua layanan berjalan, phpMyAdmin dapat diakses melalui browser menggunakan alamat `http://localhost/phpmyadmin/`.

![Menjalankan XAMPP](dokumentasi/xampp.jpg)

### 2. Membuat Database dan Tabel

Membuat database dengan nama `latihan1` melalui phpMyAdmin menggunakan perintah SQL:

```sql
CREATE DATABASE latihan1;
```

Selanjutnya membuat tabel `data_barang` dengan struktur sebagai berikut:

```sql
CREATE TABLE data_barang (
    id_barang INT(10) AUTO_INCREMENT PRIMARY KEY,
    kategori VARCHAR(30),
    nama VARCHAR(30),
    gambar VARCHAR(100),
    harga_beli DECIMAL(10,0),
    harga_jual DECIMAL(10,0),
    stok INT(4)
);
```

Tabel tersebut terdiri dari tujuh kolom, yaitu id_barang, kategori, nama, gambar, harga_beli, harga_jual, dan stok.

![Membuat Database dan Tabel](dokumentasi/database.jpg)

### 3. Menambahkan Data Awal

Menambahkan tiga data barang ke dalam tabel `data_barang` menggunakan perintah INSERT, yaitu:

- HP Samsung Android
- HP Xiaomi Android
- HP OPPO Android

![Data Barang di Database](dokumentasi/data-barang.jpg)

### 4. Membuat Koneksi Database

Membuat file `koneksi.php` untuk menghubungkan aplikasi PHP dengan database MySQL.

Koneksi menggunakan fungsi `mysqli_connect()` dengan database `latihan1`.

Pengujian dilakukan melalui browser dan berhasil menampilkan pesan "Koneksi berhasil".

![Pengujian Koneksi Database](dokumentasi/koneksi.jpg)

### 5. Menampilkan Data Barang (Read)

Membuat file `index.php` untuk menampilkan seluruh data barang dari database.

Proses pengambilan data menggunakan perintah SELECT dan fungsi `mysqli_query()`.

Data ditampilkan dalam bentuk tabel yang berisi gambar, nama barang, kategori, harga jual, harga beli, stok, dan aksi.

![Tampilan Data Barang](dokumentasi/index.jpg)

### 6. Menambahkan Data Barang (Create)

Membuat file `tambah.php` untuk menambahkan data barang baru.

Form tambah barang terdiri dari:

- Nama Barang
- Kategori
- Harga Jual
- Harga Beli
- Stok
- File Gambar

Data yang dimasukkan akan disimpan ke database menggunakan perintah INSERT.

![Form Tambah Barang](dokumentasi/tambah.jpg)

Pengujian dilakukan dengan menambahkan data Laptop Lenovo dengan kategori Komputer, harga jual Rp7.500.000, harga beli Rp6.500.000, dan stok 10.

Data berhasil disimpan dan ditampilkan pada halaman Data Barang.

![Hasil Penambahan Data](dokumentasi/create.jpg)

### 7. Mengubah Data Barang (Update)

Membuat file `ubah.php` untuk mengubah data barang yang sudah tersimpan di database.

Data barang ditampilkan kembali berdasarkan `id_barang`, kemudian dapat diperbarui melalui form.

Proses perubahan data menggunakan perintah UPDATE.

![Form Ubah Barang](dokumentasi/ubah.jpg)

Pengujian dilakukan dengan mengubah stok Laptop Lenovo dari 10 menjadi 12.

Perubahan berhasil disimpan ke database.

![Hasil Update Data](dokumentasi/update.jpg)

### 8. Menghapus Data Barang (Delete)

Membuat file `hapus.php` untuk menghapus data barang berdasarkan `id_barang`.

Proses penghapusan menggunakan perintah DELETE.

Pengujian dilakukan dengan menghapus data Laptop Lenovo yang sebelumnya ditambahkan.

Data berhasil dihapus dari database dan tidak lagi ditampilkan pada halaman Data Barang.

![Hasil Penghapusan Data](dokumentasi/delete.jpg)

### 9. Membuat Tampilan dengan CSS

Membuat file `style.css` untuk mengatur tampilan aplikasi agar lebih rapi dan menarik.

Pengaturan CSS meliputi:

- Background halaman.
- Container utama.
- Judul halaman.
- Tombol tambah barang.
- Tampilan tabel.
- Form input.
- Tombol simpan.

![Tampilan Aplikasi dengan CSS](dokumentasi/css.jpg)

## D. Hasil Praktikum

Berdasarkan praktikum yang telah dilakukan, aplikasi CRUD sederhana menggunakan PHP dan MySQL berhasil dibuat dan dijalankan.

Seluruh fitur utama CRUD berhasil diuji, yaitu:

1. Create: Menambahkan data barang.
2. Read: Menampilkan data barang.
3. Update: Mengubah data barang.
4. Delete: Menghapus data barang.

Aplikasi berhasil terhubung dengan database MySQL dan dapat melakukan pengelolaan data barang melalui browser.

## E. Struktur File Project

```text
lab8_php_database/
│
├── dokumentasi/
├── gambar/
├── koneksi.php
├── index.php
├── tambah.php
├── ubah.php
├── hapus.php
├── style.css
└── README.md
```

## F. Kesimpulan

Melalui Praktikum 8 ini, mahasiswa dapat memahami cara menghubungkan PHP dengan database MySQL serta menerapkan operasi CRUD dalam sebuah aplikasi sederhana.

Praktikum ini memberikan pemahaman mengenai proses menambahkan, menampilkan, mengubah, dan menghapus data menggunakan PHP dan MySQL.