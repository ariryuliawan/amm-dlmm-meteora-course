---
title: "Chapter 10: Bin Step: Resolusi Harga pada DLMM"
description: "Memahami bagaimana ukuran Bin memengaruhi pergerakan harga, risiko, dan potensi fee."
difficulty: Intermediate
reading_time: 75 minutes
prerequisites:
  - Chapter 9 - Bin
version: 1.0
---

# Chapter 10

# Bin Step

## Mengapa Ukuran Bin Sangat Penting?

> "Bin adalah lokasi.
> Bin Step adalah ukuran setiap lokasi."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Menjelaskan apa itu Bin Step

✅ Memahami hubungan Bin Step dengan volatilitas

✅ Menjelaskan pengaruh Bin Step terhadap trader

✅ Menjelaskan pengaruh Bin Step terhadap LP

✅ Memahami mengapa pool berbeda menggunakan Bin Step yang berbeda

---

# Pendahuluan

Pada chapter sebelumnya kita belajar bahwa DLMM membagi harga menjadi banyak Bin.

Sekarang muncul pertanyaan.

> Seberapa besar satu Bin?

Apakah:

```
1%
```

?

Atau:

```
0,01%
```

?

Atau:

```
0,0001%
```

?

Jawabannya adalah:

```
Bin Step
```

---

# Analogi Peta

Bayangkan dua peta.

Peta pertama.

```
1 kotak = 100 km
```

Peta kedua.

```
1 kotak = 1 km
```

Mana yang lebih detail?

Tentu yang kedua.

Bin Step bekerja dengan prinsip yang sama.

Semakin kecil Bin Step, semakin tinggi resolusi harga.

---

# Apa Itu Bin Step?

Secara sederhana.

> Bin Step adalah jarak harga antar dua Bin yang berdekatan.

Misalnya.

```
Bin 100

↓

Bin 101
```

Jika Bin Step adalah:

```
0,10%
```

Maka perpindahan dari Bin 100 ke Bin 101 mewakili perubahan harga sekitar 0,10%.

---

# Visualisasi

Bin Step besar.

```
100

105

110

115

120
```

Bin Step kecil.

```
100

101

102

103

104

105
```

Yang kedua memiliki lebih banyak "anak tangga".

---

# Mengapa Tidak Selalu Dibuat Sangat Kecil?

Pertanyaan bagus.

Karena setiap pilihan memiliki konsekuensi.

Bin Step kecil:

- harga bergerak lebih halus
- lebih presisi
- tetapi lebih banyak perpindahan antar bin

Bin Step besar:

- lebih sederhana
- lebih sedikit perpindahan
- tetapi perubahan harga terasa lebih kasar

Tidak ada ukuran yang selalu terbaik.

---

# Analogi Tangga

Bayangkan naik ke lantai dua.

Tangga A.

```
20 anak tangga
```

Tangga B.

```
200 anak tangga
```

Tangga B lebih halus.

Tetapi kamu harus melewati lebih banyak anak tangga.

Bin Step bekerja dengan cara serupa.

---

# Hubungan dengan Volatilitas

Misalkan ada dua jenis aset.

## Stablecoin

```
USDC

USDT
```

Pergerakan harga sangat kecil.

Maka Bin Step kecil sering kali lebih sesuai.

---

## Meme Coin

```
BONK

SOL
```

Harga dapat bergerak sangat cepat.

Pool dengan Bin Step yang terlalu kecil mungkin akan sering berpindah Active Bin.

Dalam praktiknya, pemilihan Bin Step adalah kompromi antara presisi, aktivitas harga, dan karakter aset.

---

# LP View

Sebagai LP, Bin Step memengaruhi:

- seberapa sering posisi aktif berpindah,
- bagaimana modalmu digunakan,
- dan bagaimana peluang memperoleh fee tersebar.

Memilih pool dengan Bin Step yang sesuai karakter aset sama pentingnya dengan memilih asetnya sendiri.

---

# Trader View

Bagi trader, Bin Step memengaruhi pengalaman swap.

Secara umum:

- Bin Step yang lebih halus dapat membuat perubahan harga lebih bertahap.
- Bin Step yang lebih besar membuat perpindahan harga per bin lebih besar.

Namun hasil akhir swap juga dipengaruhi oleh faktor lain seperti ukuran transaksi dan likuiditas.

---

# Protocol View

Mengapa Meteora tidak memakai satu Bin Step untuk semua pool?

Karena setiap pasangan aset memiliki karakteristik berbeda.

Contohnya:

- Stablecoin cenderung membutuhkan presisi tinggi.
- Token yang sangat volatil membutuhkan desain yang mampu mengakomodasi pergerakan harga yang lebih besar.

Tidak ada konfigurasi universal yang optimal.

---

# Engineer Insight

Salah satu kesalahan umum adalah menganggap:

> Bin Step kecil selalu lebih baik.

Padahal jika terlalu kecil pada aset yang sangat volatil, Active Bin dapat berpindah sangat sering.

Sebaliknya, Bin Step yang terlalu besar pada stablecoin dapat mengurangi efisiensi distribusi likuiditas.

Desain pool selalu merupakan kompromi.

---

# Contoh Sederhana

Bayangkan harga SOL bergerak:

```
100

↓

101

↓

102

↓

103
```

Jika Bin Step kecil, harga mungkin melewati beberapa bin.

Jika Bin Step besar, seluruh pergerakan itu mungkin masih berada pada bin yang sama.

Ini menunjukkan bahwa ukuran Bin Step memengaruhi bagaimana sistem "melihat" perubahan harga.

---

# Kesalahan Umum

❌ Bin Step adalah fee.

✔ Salah.

Bin Step mengatur struktur harga, bukan biaya transaksi.

---

❌ Semua pool memakai Bin Step yang sama.

✔ Salah.

Setiap pool dapat menggunakan konfigurasi yang berbeda.

---

❌ Bin Step kecil selalu menghasilkan profit lebih besar.

✔ Tidak selalu.

Hasil akhirnya tetap dipengaruhi oleh volume, volatilitas, strategi LP, dan distribusi likuiditas.

---

# Ringkasan

Hari ini kita belajar:

✔ Bin Step menentukan ukuran setiap Bin.

✔ Bin Step kecil memberikan resolusi harga lebih tinggi.

✔ Bin Step besar memberikan struktur yang lebih sederhana.

✔ Pemilihan Bin Step bergantung pada karakter aset.

✔ Bin Step menjadi fondasi sebelum memahami Dynamic Fee.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Bin Step | Jarak harga antar bin |
| Price Resolution | Tingkat detail representasi harga |
| Active Bin | Bin tempat swap sedang berlangsung |
| Volatility | Tingkat perubahan harga |

---

# Worksheet

## Latihan 1

Bandingkan dua jenis aset:

- USDC/USDT
- BONK/SOL

Menurutmu, mana yang lebih cocok menggunakan Bin Step kecil? Jelaskan alasannya.

---

## Latihan 2

Jika sebuah aset bergerak sangat cepat, apa risiko menggunakan Bin Step yang terlalu kecil?

---

# AI Insight

Jika kita membangun AI untuk memilih pool DLMM, Bin Step bukan sekadar angka konfigurasi.

AI dapat menggunakannya sebagai salah satu fitur analisis, misalnya bersama:

- volatilitas historis,
- frekuensi perpindahan Active Bin,
- volume transaksi,
- TVL,
- distribusi likuiditas.

Dengan demikian, AI dapat mengidentifikasi apakah konfigurasi pool masih sesuai dengan perilaku pasar saat ini.

---

# Preview Chapter Berikutnya

Bab berikutnya akan membahas salah satu inovasi paling menarik dari Meteora:

# Dynamic Fee

Kita akan mempelajari:

- Mengapa fee bisa berubah secara otomatis.
- Hubungan antara volatilitas dan fee.
- Mengapa LP sering memperoleh fee lebih besar saat pasar bergerak aktif.
- Bagaimana Dynamic Fee membantu menjaga keseimbangan antara trader dan LP.

Setelah bab ini, kamu akan memahami salah satu pembeda utama DLMM dibandingkan AMM dan CLMM tradisional.