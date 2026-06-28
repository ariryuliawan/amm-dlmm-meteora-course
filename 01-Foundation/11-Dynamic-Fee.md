---
title: "Chapter 11: Dynamic Fee: Mengapa Fee Tidak Selalu Tetap?"
description: "Memahami mekanisme Dynamic Fee pada Meteora DLMM."
difficulty: Intermediate
reading_time: 90 minutes
prerequisites:
  - Chapter 10 - Bin Step
version: 1.0
---

# Chapter 11

# Dynamic Fee

## Mengapa Fee Tidak Selalu Tetap?

> "Pada AMM lama, fee bersifat statis.
>
> Pada DLMM, fee dapat berubah mengikuti kondisi pasar."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Menjelaskan Static Fee

✅ Menjelaskan Dynamic Fee

✅ Memahami hubungan volatilitas dan fee

✅ Memahami manfaat Dynamic Fee untuk LP

✅ Memahami dampaknya bagi trader

---

# Pendahuluan

Bayangkan kamu memiliki minimarket.

Hari biasa.

Ada:

```
20 pelanggan.
```

Hari Lebaran.

Ada:

```
2.000 pelanggan.
```

Apakah harga parkir masih sama?

Belum tentu.

Karena kondisi berubah.

DLMM menggunakan filosofi yang serupa.

---

# Static Fee

AMM klasik biasanya menggunakan fee tetap.

Misalnya

```
0.30%
```

Artinya.

Hari ini.

Besok.

Minggu depan.

Tetap

```
0.30%
```

Tidak peduli pasar sedang tenang atau sangat sibuk.

---

# Masalah Static Fee

Bayangkan pasar sedang sangat volatil.

Trader melakukan swap besar.

Likuiditas berpindah dengan cepat.

Tetapi fee tetap.

```
0.30%
```

Apakah ini selalu adil?

Belum tentu.

Karena risiko LP pada kondisi tersebut juga meningkat.

---

# Analogi Jalan Tol

Hari biasa.

```
100 mobil
```

Hari libur.

```
20.000 mobil
```

Kalau tarif sama,

kemacetan meningkat,

biaya operasional meningkat,

tetapi pendapatan per risiko tidak berubah.

Dynamic Fee mencoba menyesuaikan kondisi tersebut.

---

# Ide Besar Dynamic Fee

Daripada menggunakan

```
Fee Tetap
```

DLMM menggunakan

```
Fee Dasar

+

Komponen Dinamis
```

Saat aktivitas pasar meningkat,

komponen dinamis dapat ikut meningkat.

---

# Kapan Fee Cenderung Naik?

Secara umum, ketika:

- volatilitas meningkat,
- perpindahan antar bin lebih sering,
- aktivitas swap meningkat.

Semua ini merupakan indikasi bahwa kondisi pasar sedang lebih aktif dibanding biasanya.

> Catatan: Mekanisme detail ditentukan oleh desain protokol dan parameter pool.

---

# Mengapa LP Menyukainya?

Ingat Chapter 7.

LP memiliki musuh utama.

```
Impermanent Loss
```

Ketika pasar bergerak sangat cepat,

potensi IL juga meningkat.

Dynamic Fee membantu meningkatkan pendapatan fee pada kondisi seperti ini,

sehingga dalam beberapa situasi dapat membantu mengimbangi risiko tambahan yang ditanggung LP.

Perlu diingat: **tidak ada jaminan fee selalu menutupi IL.**

---

# Contoh Sederhana

Misalkan.

Hari tenang.

Fee efektif:

```
0.10%
```

Hari sangat aktif.

Fee efektif meningkat menjadi:

```
0.40%
```

Trader membayar lebih banyak,

tetapi LP juga memperoleh kompensasi yang lebih besar.

---

# Trader View

Apakah trader dirugikan?

Tidak selalu.

Trader memang mungkin membayar fee lebih tinggi.

Namun sebagai imbalannya mereka tetap dapat mengakses likuiditas ketika pasar bergerak cepat.

Jika fee terlalu rendah saat kondisi sangat aktif, LP mungkin enggan menyediakan likuiditas atau risiko mereka menjadi tidak sebanding.

Dynamic Fee bertujuan menjaga keseimbangan kedua pihak.

---

# Protocol View

Mengapa protokol memilih Dynamic Fee?

Karena tujuan protokol bukan hanya:

```
Swap Murah
```

Tetapi juga:

```
Likuiditas Tetap Tersedia
```

Tanpa LP,

DEX tidak dapat berfungsi.

---

# Hubungan dengan Bin

Ingat Active Bin.

Saat harga bergerak cepat.

```
Bin 100

↓

101

↓

102

↓

103

↓

104
```

Aktivitas meningkat.

Dynamic Fee dapat menyesuaikan kondisi tersebut sesuai aturan protokol.

Artinya, perpindahan antar bin bukan hanya memengaruhi posisi LP, tetapi juga dapat memengaruhi struktur fee.

---

# Engineer Insight

Dynamic Fee **bukan tombol "profit lebih besar".**

Ia adalah mekanisme manajemen risiko.

Tujuannya:

- memberi insentif yang lebih sesuai bagi LP saat pasar aktif,
- tetap menjaga pengalaman trader,
- membantu menjaga likuiditas di dalam pool.

---

# Kesalahan Umum

❌ Dynamic Fee berarti fee selalu tinggi.

✔ Salah.

Pada kondisi pasar tenang, fee dapat tetap rendah.

---

❌ Dynamic Fee menjamin keuntungan LP.

✔ Salah.

Pendapatan LP tetap dipengaruhi oleh volume, distribusi likuiditas, perubahan harga, dan strategi yang dipilih.

---

❌ Dynamic Fee selalu buruk untuk trader.

✔ Salah.

Trader memperoleh manfaat jika mekanisme ini membantu menjaga likuiditas tetap tersedia dan mengurangi gangguan saat pasar bergerak cepat.

---

# Ringkasan

Hari ini kita belajar:

✔ Static Fee selalu sama.

✔ Dynamic Fee menyesuaikan kondisi pasar.

✔ Volatilitas dan aktivitas swap dapat memengaruhi fee.

✔ Dynamic Fee membantu menyeimbangkan kepentingan LP dan trader.

✔ Dynamic Fee adalah salah satu inovasi utama DLMM.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Static Fee | Fee tetap |
| Dynamic Fee | Fee yang dapat berubah mengikuti kondisi |
| Base Fee | Komponen fee dasar |
| Effective Fee | Fee aktual yang dikenakan pada transaksi |
| Volatility | Tingkat perubahan harga |

---

# Worksheet

## Latihan 1

Bayangkan dua kondisi:

### Hari A

- Pasar tenang
- Volume rendah
- Harga stabil

Menurutmu, apakah Dynamic Fee sebaiknya tinggi atau rendah? Mengapa?

---

### Hari B

- Pasar sangat aktif
- Harga bergerak cepat
- Banyak swap

Apakah logis jika fee lebih tinggi? Jelaskan dari sudut pandang:

- Trader
- LP
- Protokol

---

# AI Insight

Jika nanti kita membuat AI Agent untuk menganalisis pool Meteora,

AI sebaiknya tidak hanya melihat:

- APR
- TVL
- Volume

Tetapi juga:

- perubahan fee dari waktu ke waktu,
- perubahan volatilitas,
- frekuensi perpindahan Active Bin,
- hubungan antara volume dan fee efektif.

Dengan begitu AI tidak hanya melihat **hasil**, tetapi juga memahami **dinamika** pool.

---

# Preview Chapter Berikutnya

Pada bab selanjutnya kita akan mulai membangun cara berpikir seorang analis pool.

# Membaca Dashboard Meteora

Kita akan mempelajari arti sebenarnya dari metrik seperti:

- TVL
- Volume 24 Jam
- Fee APR
- Total APR
- Active Bin
- Bin Step
- Dynamic Fee

Setelah bab tersebut, kamu akan mampu membuka dashboard Meteora dan memahami hampir semua angka yang ditampilkan, bukan hanya melihatnya sebagai statistik.