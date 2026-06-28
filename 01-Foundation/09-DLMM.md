---
title: "Chapter 9: DLMM: Bin, Active Bin, dan Cara Meteora Mengubah AMM"
description: "Memahami fondasi Dynamic Liquidity Market Maker (DLMM)."
difficulty: Intermediate
reading_time: 90 minutes
prerequisites:
  - Chapter 1–8
version: 1.0
---

# Chapter 9

# Dynamic Liquidity Market Maker (DLMM)

## Mengenal Bin

> "Kalau CLMM menggunakan garis panjang, DLMM menggunakan ribuan kotak kecil."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Menjelaskan apa itu DLMM

✅ Menjelaskan apa itu Bin

✅ Menjelaskan Active Bin

✅ Memahami perpindahan harga antar Bin

✅ Menjelaskan mengapa DLMM lebih fleksibel dibanding CLMM

---

# Pendahuluan

Pada chapter sebelumnya kita belajar bahwa CLMM membuat LP memilih rentang harga.

Misalnya.

```
140

↓

160
```

Semua likuiditas berada pada rentang tersebut.

Tetapi muncul masalah baru.

Bagaimana jika kita ingin memberikan likuiditas yang berbeda-beda pada setiap bagian rentang?

Misalnya.

```
145

↓

146

↓

147

↓

148

↓

149

↓

150
```

Bagaimana jika setiap harga tersebut memiliki strategi yang berbeda?

Inilah alasan DLMM lahir.

---

# Dari Garis Menjadi Kotak

CLMM melihat harga sebagai sebuah rentang.

```
140 ------------------------ 160
```

DLMM memecah rentang itu menjadi banyak bagian kecil.

```
140

[ ]

141

[ ]

142

[ ]

143

[ ]

144

[ ]

145

[ ]

146

[ ]

147

[ ]

148

[ ]

149

[ ]

150

[ ]
```

Setiap kotak disebut

```
BIN
```

---

# Apa Itu Bin?

Bin adalah

> Sebuah interval harga kecil tempat likuiditas ditempatkan.

Bayangkan rak supermarket.

```
Rak 1

Rak 2

Rak 3

Rak 4

Rak 5
```

Setiap rak menyimpan barang berbeda.

Bin bekerja seperti rak tersebut.

Likuiditas tidak lagi dianggap satu kumpulan besar.

Tetapi dibagi menjadi banyak lokasi.

---

# Mengapa Dibagi Menjadi Bin?

Karena LP mungkin memiliki pandangan berbeda.

Misalnya.

Harga sekarang

```
150
```

Kamu yakin harga akan naik sedikit.

Maka kamu bisa menaruh:

```
20%

di Bin 150

30%

di Bin 151

50%

di Bin 152
```

LP lain mungkin justru memilih distribusi yang berbeda.

DLMM memberikan fleksibilitas tersebut.

---

# Active Bin

Misalkan.

Harga sekarang berada pada

```
Bin 150
```

Diagram.

```
147

148

149

▶ 150 ◀

151

152

153
```

Bin yang sedang digunakan trader disebut

```
Active Bin
```

Semua swap terjadi pada bin aktif hingga likuiditas di bin tersebut habis atau harga bergerak ke bin berikutnya.

---

# Bagaimana Harga Bergerak?

Misalnya.

Harga naik.

```
148

149

150

151

152
```

Awalnya.

```
▶150◀
```

Kemudian.

```
▶151◀
```

Lalu.

```
▶152◀
```

Harga tidak lagi dianggap bergerak secara kontinu.

Tetapi berpindah

dari satu bin

ke bin berikutnya.

---

# Analogi Lift

Bayangkan lift.

Lift tidak berhenti

di

```
Lantai 3,27
```

Tetapi

```
3

↓

4

↓

5

↓

6
```

DLMM bekerja mirip.

Harga bergerak antar "lantai" (bin), bukan berada di semua titik secara bersamaan.

---

# Engineer Insight

Perlu dipahami bahwa harga pasar tetap bersifat kontinu.

Konsep "meloncat antar bin" adalah cara DLMM mengelompokkan harga untuk mengelola likuiditas.

Semakin kecil ukuran bin, semakin halus perpindahan tersebut.

---

# Distribusi Likuiditas

Misalnya kamu memiliki modal

```
10.000 USDC
```

Strategi A.

```
Semua

↓

Bin 150
```

Strategi B.

```
2.000

↓

149

3.000

↓

150

3.000

↓

151

2.000

↓

152
```

Keduanya sah.

Namun profil risiko dan peluang fee berbeda.

---

# Mengapa Ini Penting?

Karena trader tidak selalu melakukan swap dalam jumlah yang sama.

Dengan membagi modal ke beberapa bin,

LP dapat mengatur bagaimana modalnya digunakan ketika harga bergerak.

Ini adalah salah satu kekuatan utama DLMM.

---

# Active Liquidity

Likuiditas yang berada di:

```
Bin Aktif
```

akan digunakan untuk swap dan berhak memperoleh fee.

Likuiditas di bin lain tetap menjadi bagian dari posisi LP,

tetapi tidak selalu ikut melayani transaksi saat itu.

---

# Perbedaan CLMM dan DLMM

| CLMM | DLMM |
|------|------|
| Menggunakan rentang harga | Menggunakan kumpulan bin |
| Likuiditas tersebar di dalam rentang | Likuiditas dapat diatur per bin |
| Konsep Tick | Konsep Bin |
| Penyesuaian lebih bersifat rentang | Penyesuaian lebih granular |

Perlu diingat bahwa implementasi teknis keduanya berbeda, tetapi tujuan utamanya sama: meningkatkan efisiensi modal.

---

# Mengapa Disebut Dynamic?

Karena perilaku pool dapat berubah mengikuti kondisi pasar.

Pada Meteora, konsep "dynamic" tidak hanya berkaitan dengan posisi likuiditas, tetapi juga fitur seperti **Dynamic Fee**, yang akan kita pelajari pada bab berikutnya.

---

# Kesalahan Umum

❌ Bin adalah token.

✔ Salah.

Bin hanyalah interval harga.

---

❌ Semua bin selalu menghasilkan fee.

✔ Salah.

Fee terutama dihasilkan oleh likuiditas yang sedang digunakan dalam proses swap.

---

❌ DLMM menghilangkan risiko.

✔ Salah.

DLMM memberikan alat yang lebih fleksibel, tetapi tetap memiliki risiko seperti perubahan harga dan strategi penempatan likuiditas.

---

# Ringkasan

Hari ini kita belajar:

✔ DLMM membagi harga menjadi banyak bin.

✔ Bin adalah interval harga kecil.

✔ Harga berpindah dari satu bin ke bin berikutnya.

✔ Active Bin adalah bin tempat swap sedang terjadi.

✔ LP dapat mendistribusikan modal ke berbagai bin sesuai strategi.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| DLMM | Dynamic Liquidity Market Maker |
| Bin | Interval harga kecil |
| Active Bin | Bin tempat swap sedang berlangsung |
| Bin Distribution | Cara membagi likuiditas ke beberapa bin |

---

# Worksheet

## Latihan 1

Harga saat ini berada di Bin 500.

Bagaimana kamu akan mendistribusikan modal jika:

- yakin harga akan naik,
- yakin harga akan turun,
- yakin harga akan bergerak sideways?

Tuliskan alasanmu.

---

## Latihan 2

Mengapa membagi modal ke lima bin bisa menghasilkan profil risiko yang berbeda dibanding menaruh seluruh modal pada satu bin?

---

# AI Insight

Jika suatu hari kita membangun AI Agent untuk memilih strategi DLMM, AI tidak cukup hanya melihat:

- APR
- TVL

AI juga perlu memahami:

- Active Bin
- Distribusi likuiditas
- Volume swap per bin
- Pergerakan harga
- Frekuensi perpindahan antar bin

Dengan kata lain, **bin menjadi unit analisis utama**, bukan lagi pool secara keseluruhan.

---

# Preview Chapter Berikutnya

Bab berikutnya akan membahas salah satu inovasi terbesar Meteora:

# Dynamic Fee

Kita akan mempelajari:

- Mengapa fee tidak selalu tetap.
- Bagaimana volatilitas memengaruhi fee.
- Mengapa LP bisa memperoleh fee lebih tinggi saat pasar bergerak cepat.
- Kapan Dynamic Fee menguntungkan, dan kapan justru tidak banyak membantu.

Di sinilah kita mulai memahami mengapa banyak LP memilih Meteora dibanding model AMM tradisional.