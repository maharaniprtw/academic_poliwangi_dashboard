# Laporan Praktikum Modul 02: Declarative UI & Responsive Layout

- **Nama**: Maharani Mutya Eka Pratiwi
- **NIM**: 362558302136
- **Kelas / Prodi**: 2A / Sarjana Terapan TRPL
- **Mata Kuliah**: Pemrograman Perangkat Bergerak (Semester 3)

---

## 1. Ringkasan Implementasi
[Jelaskan bagaimana Anda merancang antarmuka pemesanan KopiKita dengan LayoutBuilder responsif, filter kategori Wrap & ChoiceChip, Stack & Positioned untuk badge promo/rating, dan tema Material 3]

## 2. Bukti Tangkapan Layar (Running App)
| Mode Portrait (Light) | Mode Dark Theme | Mode Landscape / Tablet (2 Kolom) |
|---|---|---|
| ![Portrait](./screenshots/running_portrait_light.png) | ![Dark](./screenshots/running_portrait_dark.png) | ![Wide](./screenshots/running_tablet_wide.png) |

## 3. Kendala Layout yang Dihadapi & Solusinya
- **Kendala**: [Contoh: Terjadi RenderFlex overflow pada kartu produk saat deskripsi menu terlalu panjang]
- **Solusi**: [Contoh: Membungkus Text dengan Expanded dan menambahkan maxLines: 2 serta TextOverflow.ellipsis]

## 4. Jawaban Pertanyaan Refleksi
1. **Efisiensi Single-pass BoxConstraints**: [...]
2. **Kriteria Modularisasi Widget**: [...]
3. **Manfaat M3 ThemeData Terpusat**: [...]