# Laporan Praktikum Modul 03: Navigation & State Management

- **Nama**: Maharani Mutya Eka Pratiwi
- **NIM**: 362558302136
- **Kelas / Prodi**: 2A / Sarjana Terapan TRPL
- **Mata Kuliah**: Pemrograman Perangkat Bergerak (Semester 3)

---

## 1. Ringkasan Implementasi
- Pada praktikum di kelas, dilakukan pembuatan aplikasi KRS TRPL berdasarkan langkah-langkah yang diberikan oleh dosen. Beberapa halaman aplikasi diatur dan dihubungkan menggunakan GoRouter, kemudian Riverpod diterapkan untuk mengelola data pada aplikasi. Selama proses pengerjaan, terdapat beberapa bagian yang perlu diperbaiki karena mengalami error hingga aplikasi dapat dijalankan dengan baik.

#### 2. Bukti Tangkapan Layar (Running App)
| Layar Daftar KRS (Home) | Formulir Tambah Mata Kuliah | Layar Detail (Error & Retry) |
|---|---|---|
| ![KRS List](../../screenshots/krs_list.png) | ![Add Form](../../screenshots/add_form.png) | ![Detail Error](../../screenshots/detail_error.png) |

## 3. Kendala yang Dihadapi & Solusinya
- **Kendala**: Terjadi error saat ikon pada aplikasi tidak muncul dengan benar karena pengaturan uses-material-design: true belum ada di file pubspec.yaml.
- **Solusi**: Untuk mengatasinya, saya menambahkan pengaturan tersebut pada bagian flutter: di file pubspec.yaml. Setelah itu, saya menjalankan kembali aplikasi agar perubahan konfigurasi diterapkan dan ikon dapat tampil dengan normal.

## 4. Jawaban Pertanyaan Refleksi
1. **Keunggulan Riverpod vs Prop Drilling**: 
    - Riverpod lebih praktis karena data dapat dikelola dalam satu tempat dan digunakan oleh beberapa halaman tanpa harus mengirim data dari widget satu ke widget lainnya. Kode juga menjadi lebih rapi dan mudah dikelola. Sedangkan prop drilling mengharuskan data diteruskan dari widget induk ke widget anak melalui beberapa tingkatan, sehingga jika widget semakin banyak, kode bisa menjadi lebih panjang dan sulit dikelola.

2. **Kapan context.go() vs context.push()**: 
    - context.go() digunakan untuk berpindah ke halaman lain tanpa menyimpan halaman sebelumnya dalam riwayat. Sedangkan context.push() digunakan untuk membuka halaman baru dan tetap menyimpan halaman sebelumnya, sehingga pengguna bisa kembali dengan tombol back.

3. **Pentingnya Pola 4-State**: 
    - Pola 4-state penting agar aplikasi dapat menampilkan kondisi sesuai keadaan data, yaitu loading, success/data, error, dan empty. Dengan begitu, pengguna dapat mengetahui apakah data sedang dimuat, berhasil ditampilkan, terjadi error, atau memang belum ada data.