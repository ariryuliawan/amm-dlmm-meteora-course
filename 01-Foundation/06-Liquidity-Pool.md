---
title: "Chapter 6: Trading Fee, APR, APY, dan Cara LP Menghasilkan Uang"
description: "Memahami sumber keuntungan Liquidity Provider."
difficulty: Beginner → Intermediate
reading_time: 70 minutes
prerequisites:
  - Chapter 1–5
version: 1.0
---

# Chapter 6

# Trading Fee, APR, APY, dan Cara LP Menghasilkan Uang

> "LP tidak dibayar karena menyimpan token.
>
> LP dibayar karena menyediakan likuiditas yang digunakan trader."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Menjelaskan dari mana keuntungan LP berasal

✅ Menghitung Trading Fee

✅ Memahami APR

✅ Memahami APY

✅ Menjelaskan hubungan TVL dan Volume

✅ Memahami mengapa APR selalu berubah

---

# Pendahuluan

Mari bayangkan sebuah jalan tol.

Ada dua orang.

Orang pertama.

Membangun jalan.

Orang kedua.

Menggunakan jalan.

```
Pemilik Jalan

↓

Mendapat Tarif Tol

↑

Pengguna Jalan
```

Liquidity Pool bekerja hampir sama.

LP membangun "jalan".

Trader menggunakan jalan tersebut.

Setiap kali trader lewat...

Trader membayar fee.

Fee tersebut diberikan kepada LP.

---

# Apa Itu Trading Fee?

Misalnya.

Pool memiliki fee

```
0,30%
```

Seorang trader melakukan swap

```
10.000 USDC
```

Fee yang dibayar

```
10.000 × 0,003

=

30 USDC
```

Trader menerima token hasil swap.

Sedangkan

30 USDC

masuk ke Liquidity Pool.

---

# Siapa yang Mendapat Fee?

Jawaban singkatnya:

```
Liquidity Provider
```

Tetapi...

tidak semuanya.

Fee dibagi berdasarkan

proporsi kepemilikan pool.

---

# Contoh

Pool memiliki

```
1.000.000 USDC
```

Kamu menyetor

```
100.000 USDC
```

Artinya

kamu memiliki

```
10%
```

pool.

Jika hari itu pool menghasilkan

```
2.000 USDC
```

trading fee.

Maka

```
10%

×

2.000

=

200 USDC
```

menjadi hakmu.

---

# Engineer Insight

Banyak orang mengira:

> "Semakin besar modal, semakin besar APR."

Ini salah.

APR tidak bergantung pada modalmu.

APR bergantung pada **kinerja pool**.

Modal hanya menentukan bagian fee yang kamu terima.

---

# Dari Mana Fee Berasal?

Mari ikuti satu transaksi.

```
Trader

↓

Swap

↓

Smart Contract

↓

Potong Fee

↓

Pool

↓

LP
```

Tidak ada perusahaan yang membayar LP.

LP dibayar langsung oleh trader.

---

# Semakin Banyak Trader...

Semakin banyak transaksi

↓

semakin banyak fee

↓

semakin besar pendapatan LP.

Inilah mengapa metrik paling penting sebenarnya adalah

```
Volume
```

bukan

```
APR
```

APR hanyalah hasil akhir dari volume tersebut.

---

# Contoh Dua Pool

## Pool A

TVL

```
1 juta USD
```

Volume

```
10 juta USD
```

Fee

```
0,30%
```

---

## Pool B

TVL

```
20 juta USD
```

Volume

```
2 juta USD
```

Fee

```
0,30%
```

Mana yang lebih menarik?

Banyak pemula memilih Pool B karena TVL besar.

Padahal Pool A menghasilkan fee jauh lebih banyak karena volume transaksinya jauh lebih tinggi.

---

# APR

APR adalah

```
Annual Percentage Rate
```

atau

estimasi keuntungan tahunan

tanpa memperhitungkan hasil yang diinvestasikan kembali.

Misalnya.

Hari ini kamu memperoleh

```
0,1%
```

Jika kondisi ini bertahan selama setahun

maka

APR sekitar

```
36,5%
```

(0,1% × 365)

Ini hanya ilustrasi sederhana.

---

# APY

APY adalah

```
Annual Percentage Yield
```

Perbedaannya?

Keuntungan setiap hari

langsung diinvestasikan kembali.

Artinya

hari kedua

keuntungan dihitung dari modal yang sedikit lebih besar.

Ini disebut

```
Compounding
```

---

# Analogi Bunga Bank

Misalnya.

Kamu memiliki

```
100 juta rupiah.
```

Bank memberi bunga

```
10%
```

Jika bunga tidak ditambahkan ke saldo

↓

APR.

Jika bunga otomatis ditambahkan

↓

APY.

---

# Engineer Insight

Di DeFi,

APR dan APY sering berubah setiap hari.

Mengapa?

Karena:

- Volume berubah.
- TVL berubah.
- Fee berubah.
- Jumlah LP berubah.

Tidak ada jaminan APR hari ini akan sama besok.

---

# Hubungan TVL dan Volume

Pendapatan LP dipengaruhi oleh dua angka utama:

```
Volume

dan

TVL
```

Mengapa?

Karena fee berasal dari volume.

Tetapi fee dibagi kepada seluruh TVL.

Semakin besar TVL,

semakin banyak "pemilik jalan" yang harus berbagi pendapatan.

---

# Rasio Penting

Salah satu metrik favorit saya adalah:

```
Volume / TVL
```

Contoh.

Pool A

```
TVL

1 juta

Volume

8 juta
```

Rasio

```
8
```

Pool B

```
TVL

10 juta

Volume

5 juta
```

Rasio

```
0,5
```

Pool A menghasilkan aktivitas yang jauh lebih tinggi dibanding ukuran likuiditasnya.

Namun, rasio tinggi juga perlu dianalisis lebih lanjut. Bisa jadi volume tersebut berasal dari aktivitas alami, atau bisa juga dipengaruhi oleh insentif sementara.

---

# Mengapa APR Bisa Turun Drastis?

Misalnya.

Hari ini

hanya ada

10 LP.

Besok

100 LP masuk.

Fee tetap sama.

Tetapi sekarang

harus dibagi kepada lebih banyak orang.

APR turun.

---

# Kesalahan Umum

❌ APR tinggi berarti aman.

✔ Salah.

APR tinggi bisa saja berasal dari:

- token baru
- volume sesaat
- volatilitas ekstrem
- insentif sementara

---

❌ TVL besar pasti lebih menguntungkan.

✔ Tidak selalu.

TVL besar dengan volume kecil

berarti fee per LP bisa lebih rendah.

---

❌ APY selalu lebih baik dari APR.

✔ Tidak selalu.

APY mengasumsikan hasil dapat terus diinvestasikan kembali dengan kondisi yang serupa, padahal di DeFi APR dan APY dapat berubah setiap saat.

---

# Ringkasan

Hari ini kita belajar:

✔ LP memperoleh pendapatan dari trading fee.

✔ Fee dibayar oleh trader.

✔ APR adalah estimasi tahunan tanpa compounding.

✔ APY memperhitungkan compounding.

✔ Volume adalah sumber utama fee.

✔ TVL menentukan bagaimana fee dibagi.

✔ Rasio Volume/TVL sering lebih informatif daripada melihat APR saja.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Trading Fee | Biaya yang dibayar trader |
| LP | Liquidity Provider |
| APR | Annual Percentage Rate |
| APY | Annual Percentage Yield |
| Compounding | Menginvestasikan kembali hasil |
| Volume | Total nilai transaksi |
| TVL | Total Value Locked |
| Volume/TVL | Rasio aktivitas terhadap likuiditas |

---

# Latihan

## Soal 1

Pool memiliki:

- TVL = 5.000.000 USDC
- Volume = 25.000.000 USDC
- Fee = 0,3%

Berapa total trading fee yang dihasilkan hari itu?

---

## Soal 2

Jika kamu memiliki 2% dari pool tersebut, berapa bagian fee yang menjadi hakmu?

---

## Soal 3

Mengapa volume lebih penting daripada APR saat mengevaluasi sebuah pool?

---

## Soal 4

Sebutkan tiga alasan mengapa APR bisa berubah setiap hari.

---

# LP Insight

Saat mulai menganalisis pool Meteora nanti, biasakan bertanya dalam urutan berikut:

1. **Berapa Volume 24 jam?**
2. **Berapa TVL?**
3. **Berapa rasio Volume/TVL?**
4. **Bagaimana distribusi fee?**
5. **Baru lihat APR dan APY.**

Dengan cara berpikir ini, kamu akan lebih fokus pada **penyebab** pendapatan daripada hanya melihat **angka hasil akhirnya**.

---

# Preview Chapter Berikutnya

Chapter berikutnya adalah salah satu topik yang paling sering membuat calon LP ragu:

# Impermanent Loss (IL)

Kita akan membahas:

- Mengapa IL terjadi.
- Mengapa disebut *impermanent*.
- Cara menghitung IL tanpa kalkulator online.
- Kapan fee dapat mengimbangi IL.
- Mengapa LP profesional selalu menganalisis **Fee vs IL**, bukan hanya APR.

Bab ini akan menjadi jembatan menuju strategi LP yang benar-benar digunakan di protokol seperti Meteora.