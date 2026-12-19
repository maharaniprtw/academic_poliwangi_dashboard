# Laporan Praktikum Modul 02: Declarative UI & Responsive Layout

- **Nama**: [Maharani Mutya Eka Pratiwi]
- **NIM**: [362558302136]
- **Kelas / Prodi**: [2A / Sarjana Terapan TRPL]
- **Mata Kuliah**: [Pemrograman Perangkat Bergerak (Semester 3)]

---

## 1. Ringkasan Implementasi
[Antarmuka pemesanan KopiKita menerapkan beberapa fitur Flutter berikut untuk menjaga tampilan tetap konsisten dan menyesuaikan berbagai ukuran layar:
- LayoutBuilder: Mengatur tata letak agar dinamis dan fleksibel mengikuti lebar layar perangkat secara real-time.
- Wrap & ChoiceChip: Menyusun pilihan kategori (Kopi, Non-Kopi, Makanan) secara rapi agar otomatis berpindah baris saat layar menyempit, sekaligus memberikan respons saat opsi dipilih.
- Stack & Positioned: Menempatkan badge promo serta informasi rating di atas gambar produk secara presisi tanpa merusak struktur visual kartu.
- ThemeData (Material 3): Memastikan seluruh komponen seperti Card, ChoiceChip, dan Button memiliki bahasa desain, gaya, serta skema warna yang seragam di seluruh aplikasi.]

## 2. Bukti Tangkapan Layar (Running App)
| Mode Portrait (Light) | Mode Dark Theme | Mode Landscape / Tablet (2 Kolom) |
|---|---|---|
| ![Portrait](../../screenshots/running_portrait_light.png) | ![Dark](../../screenshots/running_portrait_dark.png) | ![Wide](../../screenshots/running_tablet_wide.png) |

## 3. Kendala Layout yang Dihadapi & Solusinya
- **Kendala**: [Saat menjalankan aplikasi pada HP, terjadi error pada proses build Kotlin shared_preferences_android sehingga aplikasi tidak dapat dijalankan.]
- **Solusi**: [Membersihkan cache project dan Gradle, menjalankan kembali flutter pub get, serta menonaktifkan Kotlin incremental compilation melalui gradle.properties. Setelah itu aplikasi dijalankan kembali menggunakan flutter run.]

## 4. Jawaban Pertanyaan Refleksi
1. **Efisiensi Single-pass BoxConstraints**: [Single-pass BoxConstraints membuat Flutter dapat menentukan ukuran dan posisi widget berdasarkan batasan dari parent secara efisien, sehingga layout dapat menyesuaikan ukuran layar tanpa perhitungan yang berulang.]
2. **Kriteria Modularisasi Widget**: [Widget sebaiknya dimodularisasi ketika memiliki fungsi atau tampilan yang jelas, digunakan berulang, dan membuat kode utama lebih mudah dibaca serta dikelola.]
3. **Manfaat M3 ThemeData Terpusat**: [ThemeData pada Material 3 membuat warna, bentuk, dan gaya komponen aplikasi lebih konsisten. Jika ingin mengubah tampilan, pengaturan tema dapat dilakukan dari satu tempat tanpa mengubah setiap widget satu per satu.]