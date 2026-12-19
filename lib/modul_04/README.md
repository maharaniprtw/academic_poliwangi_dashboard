# LAPORAN PRAKTIKUM MODUL 04

## HTTP dan API pada Flutter

### 1. Pendahuluan

Pada praktikum Modul 04 dilakukan penerapan HTTP dan API pada aplikasi Flutter. API digunakan untuk mengambil data dari server sehingga aplikasi tidak hanya menggunakan data yang dibuat secara langsung di dalam aplikasi. Pada praktikum ini digunakan package `http` untuk melakukan request ke API dan mengolah data JSON menjadi model yang dapat ditampilkan pada aplikasi.

### 2. Tujuan

Tujuan dari praktikum ini adalah:

1. Memahami penggunaan HTTP pada Flutter.
2. Mengetahui cara mengambil data dari API.
3. Memahami proses JSON menjadi object/model Flutter.
4. Menampilkan data API ke dalam tampilan aplikasi.
5. Menangani kondisi loading dan error saat mengambil data.


### 3. Langkah-Langkah Praktikum

#### 3.1 Menambahkan Package HTTP

Package `http` ditambahkan melalui terminal dengan perintah:

```bash
flutter pub add http
```

Setelah package berhasil ditambahkan, package tersebut dapat digunakan untuk melakukan HTTP request pada aplikasi Flutter.

#### 3.2 Membuat Model Announcement

Model digunakan untuk menampung data pengumuman yang diperoleh dari API. Data JSON diubah menjadi object `Announcement` menggunakan `fromJson()`.

Beberapa data yang digunakan yaitu:

* id
* title
* content
* author
* category
* date
* readCount

#### 3.3 Membuat Service API

File `announcement_api.dart` digunakan untuk melakukan request ke API menggunakan `http.get()`.

Request dilakukan ke endpoint:

```text
https://jsonplaceholder.typicode.com/posts
```

Data hasil request kemudian diubah dari JSON menjadi daftar object `Announcement`.

#### 3.4 Menampilkan Data

Data yang telah diperoleh dari API ditampilkan pada halaman `AnnouncementScreen`.

Pada halaman tersebut terdapat:

* Judul pengumuman
* Isi pengumuman
* Nomor pengumuman
* Tombol refresh
* Loading indicator
* Pesan error apabila request gagal

### 4. Hasil dan Pembahasan

Setelah aplikasi dijalankan, aplikasi berhasil melakukan request ke API dan mengambil data dari server. Data JSON yang diterima kemudian diproses menjadi object `Announcement`.

Data tersebut ditampilkan dalam bentuk beberapa card pada halaman Pengumuman TRPL.

Proses utama yang dilakukan adalah:

```text
Aplikasi Flutter
       ↓
HTTP GET Request
       ↓
API Server
       ↓
Data JSON
       ↓
Announcement.fromJson()
       ↓
List<Announcement>
       ↓
Ditampilkan pada aplikasi
```

Pada proses pengambilan data juga digunakan kondisi loading agar pengguna mengetahui bahwa aplikasi sedang mengambil data. Jika terjadi kesalahan dalam request, aplikasi menampilkan pesan error dan menyediakan tombol untuk mencoba kembali.

### 5. IMAGE
Screenshot Modul 04
![Screenshot Modul 04](../../screenshots/modul04.png)

#### 6. Kendala dan Solusi


**Kendala:**
Pada saat menjalankan aplikasi, data dari API tidak dapat ditampilkan apabila koneksi internet bermasalah.

**Solusi:**
Memastikan perangkat terhubung ke internet dan menambahkan penanganan error pada proses request. Tombol refresh juga digunakan untuk melakukan request ulang apabila pengambilan data gagal.

**Kendala lainnya:**
Data dari API berbentuk JSON sehingga tidak dapat langsung digunakan sebagai object Flutter.

**Solusi:**
Membuat model `Announcement` dan menggunakan fungsi `fromJson()` untuk mengubah data JSON menjadi object yang dapat digunakan oleh aplikasi.

#### 7. Kesimpulan

Berdasarkan praktikum Modul 04, dapat disimpulkan bahwa Flutter dapat digunakan untuk mengambil data dari API menggunakan package `http`. Data yang diterima dalam bentuk JSON dapat diubah menjadi object menggunakan model `fromJson()`, kemudian ditampilkan pada halaman aplikasi. Praktikum ini membantu memahami dasar komunikasi antara aplikasi Flutter dengan server melalui API.
