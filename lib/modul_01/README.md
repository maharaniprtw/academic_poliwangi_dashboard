# Laporan Praktikum Modul 01: Mobile Ecosystem, Flutter Setup & Profile App

- **Nama**: Maharani Mutya Eka Pratiwi
- **NIM**: 362558302136
- **Kelas / Prodi**: 2A / Sarjana Terapan TRPL
- **Mata Kuliah**: Pemrograman Perangkat Bergerak (Semester 3)

---

## 1. Ringkasan Aktivitas
Pada praktikum Modul 01, kegiatan diawali dengan mempelajari gambaran umum ekosistem pengembangan aplikasi mobile. Setelah itu, fokus bergeser ke penyiapan environment kerja, mulai dari menginstal dan mengonfigurasi Flutter SDK, menyiapkan editor di Android Studio/VS Code, hingga menghubungkan HP Samsung Galaxy A13 via USB Debugging sebagai media pengujian langsung.

Setelah seluruh environment siap, praktikum dilanjutkan dengan membuat proyek Profile App sederhana menggunakan Flutter. Di tahap ini, dipelajari struktur folder bawaan Flutter, cara menggunakan stateless widget, serta penyusunan tata letak UI memanfaatkan komponen seperti Column, Row, Container, dan CircleAvatar. Selain itu, dipelajari juga cara menampilkan aset gambar lokal serta langkah-langkah dasar mengelola versi kode program menggunakan Git.

## 2. Bukti Tangkapan Layar (Running App)
[Sertakan minimal 2 screenshot bukti aplikasi profil berjalan di emulator atau HP fisik Anda]

![Screenshot Running 1](../../screenshots/running_01.png)
![Screenshot Running 2](../../screenshots/running_02.png)

## 3. Kendala yang Dihadapi & Solusinya
- **Kendala**: Proses first-build atau running aplikasi ke perangkat fisik/emulator memakan waktu sangat lama (stuck di  Running Gradle task 'assembleDebug').

- **Solusi**: Menjalankan koneksi internet yang stabil untuk unduhan dependensi Gradle pertama kali, atau mengonfigurasi pengaturan alokasi memori RAM Gradle pada file gradle.properties.

## 4. Jawaban Pertanyaan Refleksi
1. **Pilihan Native vs Flutter**: Penggunaan Flutter jauh lebih efisien karena bisa menghasilkan aplikasi Android dan iOS dari satu codebase saja. Proses slicing UI juga terasa jauh lebih cepat berkat fitur Hot Reload, jadi tidak perlu menunggu build time yang lama seperti di Native.

2. **Prinsip UI = f(state)**: Tampilan UI murni ditentukan oleh data (state) yang sedang aktif. Kita tidak perlu mengubah komponen UI satu per satu secara manual. Begitu nilai state berubah, Flutter otomatis me-render ulang tampilan sesuai kondisi data terbaru.

3. **Pentingnya Conventional Commits**: Format commit yang rapi (seperti feat: atau fix:) membuat riwayat Git lebih gampang dibaca. Ini membantu tim memahami riwayat perubahan kode dengan cepat, mempermudah code review, dan memudahkan pembuatan changelog otomatis.