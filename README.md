
# Pemodelan dan Simulasi Sistem Dinamik Persediaan Barang di Gudang Menggunakan Python

## 1. Deskripsi Project

Project ini membahas pemodelan dan simulasi sistem dinamik persediaan barang di gudang menggunakan Python dan Google Colab.

Simulasi menggambarkan perubahan jumlah persediaan berdasarkan barang masuk dari pemasok dan barang keluar akibat permintaan pelanggan selama 10 hari.

## 2. Tujuan Project

1. Memahami penerapan sistem dinamik dalam pengelolaan persediaan gudang.
2. Membuat model matematis perubahan persediaan.
3. Melakukan simulasi menggunakan Python.
4. Menampilkan hasil simulasi dalam bentuk tabel dan grafik.
5. Membandingkan hasil simulasi dengan perhitungan manual.

## 3. Persamaan Matematis

dI(t)/dt = R(t) - D(t)

Keterangan:
- I(t): Jumlah persediaan barang.
- R(t): Jumlah barang masuk.
- D(t): Jumlah barang keluar.
- t: Waktu simulasi.

## 4. Parameter Simulasi

| Parameter | Nilai |
|---|---:|
| Persediaan awal | 500 unit |
| Barang masuk | 80 unit/hari |
| Barang keluar awal | 60 unit/hari |
| Barang keluar setelah hari ke-5 | 100 unit/hari |
| Lama simulasi | 10 hari |

## 5. Teknologi yang Digunakan

- Python
- Google Colab
- NumPy
- SciPy (ODEINT)
- Pandas
- Matplotlib

## 6. Metode Pemodelan

Simulasi menggunakan ODEINT dari library SciPy untuk menyelesaikan persamaan diferensial.

Simulasi dibagi menjadi dua kondisi:
- Hari ke-0 sampai hari ke-5: persediaan bertambah 20 unit/hari.
- Hari ke-5 sampai hari ke-10: persediaan berkurang 20 unit/hari.

## 7. Hasil Simulasi

- Persediaan awal: 500 unit.
- Persediaan tertinggi: 600 unit.
- Persediaan terendah: 500 unit.
- Persediaan akhir: 500 unit.
- Total barang masuk: 800 unit.
- Total barang keluar: 800 unit.

Hasil simulasi Python telah divalidasi dengan perhitungan manual dan menghasilkan nilai yang sesuai.

## 8. Cara Menjalankan Project

1. Buka file notebook (.ipynb).
2. Buka menggunakan Google Colab.
3. Jalankan setiap cell secara berurutan.
4. Amati tabel dan grafik hasil simulasi.

## 9. File Project

Simulasi_Sistem_Dinamik_Persediaan_Gudang_Final.ipynb

## 10. Repository

Project ini dibuat sebagai tugas pemodelan dan simulasi sistem dinamik menggunakan Python.
