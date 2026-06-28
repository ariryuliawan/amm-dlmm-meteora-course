---
title: "Chapter 5: Price Impact dan Slippage"
description: "Dua konsep yang paling sering disalahpahami dalam DeFi."
difficulty: Beginner → Intermediate
reading_time: 60 minutes
prerequisites:
  - Chapter 4 - Automatic Market Maker
version: 1.0
---

# Chapter 5

# Price Impact dan Slippage

> "Price Impact berasal dari matematika AMM.
> Slippage berasal dari perbedaan antara harga yang kamu harapkan dan harga yang akhirnya kamu dapatkan."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Menjelaskan perbedaan Price Impact dan Slippage

✅ Menghitung Price Impact sederhana

✅ Memahami mengapa transaksi besar menjadi mahal

✅ Memahami Slippage Tolerance

✅ Menjelaskan penyebab transaksi gagal

---

# Pendahuluan

Misalnya kamu membuka Meteora.

Kamu ingin membeli

```
100 SOL
```

Di layar tertulis

```
100 USDC / SOL
```

Kamu berpikir

```
100 SOL

×

100

=

10.000 USDC
```

Tetapi ketika transaksi selesai

ternyata kamu membayar

```
10.900 USDC
```

Kamu marah.

"Kok lebih mahal?"

Apakah Meteora menipu?

Tidak.

Yang terjadi adalah

```
Price Impact
```

atau

```
Slippage
```

Atau bahkan keduanya.

---

# Dua Istilah Berbeda

Mari kita bedakan.

## Price Impact

Adalah

> perubahan harga yang **disebabkan oleh transaksi kamu sendiri.**

---

## Slippage

Adalah

> selisih antara harga yang kamu harapkan dengan harga yang akhirnya dieksekusi.

---

Ini terlihat mirip.

Tetapi sebenarnya berbeda.

---

# Contoh Price Impact

Pool

```
100 SOL

10.000 USDC
```

Harga awal

```
100 USDC
```

Kamu membeli

```
1 SOL
```

Pool menjadi

```
99 SOL

10.101 USDC
```

Harga sekarang

sekitar

```
102 USDC
```

Siapa yang menyebabkan harga berubah?

Jawabannya

```
Kamu sendiri.
```

Itulah Price Impact.

---

# Analogi Ember Air

Bayangkan sebuah ember.

```
100 Liter Air
```

Kamu mengambil

```
1 Liter
```

Tidak terasa.

Tetapi jika kamu mengambil

```
80 Liter
```

Air menjadi sangat sedikit.

Semakin sedikit air,

semakin "mahal"

setiap liter berikutnya.

Liquidity Pool bekerja dengan cara yang sama.

---

# Visualisasi

Swap kecil

```
Pool

██████████████
```

Swap besar

```
Pool

███
```

Semakin banyak aset keluar,

harga naik semakin cepat.

---

# Engineer Insight

Price Impact **tidak bisa dihindari**.

Selama menggunakan Constant Product AMM,

Price Impact selalu ada.

Yang bisa dilakukan hanyalah

mengurangi dampaknya

dengan memilih pool yang lebih besar.

---

# Sekarang Mari Bahas Slippage

Misalnya.

Kamu melihat

```
100 USDC
```

Kemudian

kamu menekan tombol

```
Swap
```

Tetapi...

transaksi membutuhkan

```
5 detik
```

Selama 5 detik itu,

ada trader lain

yang membeli SOL.

Harga berubah menjadi

```
101 USDC
```

Ketika transaksimu tiba,

harga sudah berubah.

Inilah Slippage.

---

# Analogi Kasir

Bayangkan.

Kamu melihat

```
Mi Instan

Rp3.000
```

Lalu

mengambil barang.

Antri selama

15 menit.

Saat di kasir

ternyata menjadi

```
Rp3.200
```

Harga berubah

bukan karena kamu,

tetapi karena keadaan berubah

sebelum pembayaran selesai.

Itulah Slippage.

---

# Slippage Bisa Positif

Banyak orang mengira

Slippage selalu buruk.

Tidak.

Misalnya.

Harga awal

```
100
```

Saat transaksi diproses

ternyata turun

menjadi

```
99
```

Kamu justru

mendapat harga lebih murah.

Disebut

```
Positive Slippage
```

Walaupun lebih jarang terjadi.

---

# Slippage Tolerance

Di Meteora

atau Jupiter

biasanya ada pengaturan

```
0.1%

0.5%

1%

2%
```

Disebut

```
Slippage Tolerance
```

Artinya

"Kamu bersedia menerima perubahan harga hingga batas tertentu."

---

# Contoh

Harga

```
100
```

Tolerance

```
1%
```

Berarti

kamu masih mau membeli

hingga

```
101
```

Jika ternyata menjadi

```
102
```

Transaksi akan

```
FAILED
```

---

# Kenapa Transaksi Gagal?

Karena Smart Contract

melindungi kamu.

Lebih baik gagal

daripada membeli

dengan harga jauh lebih mahal.

---

# Price Impact vs Slippage

| Price Impact | Slippage |
|---------------|-----------|
| Disebabkan transaksi kamu | Disebabkan perubahan pasar |
| Selalu ada | Bisa ada atau tidak |
| Bergantung ukuran transaksi | Bergantung waktu & kondisi jaringan |
| Tidak bisa dihilangkan | Bisa dikurangi |

---

# Contoh Dunia Nyata

Misalnya

Pool

```
TVL

500 juta USD
```

Swap

```
100 USD
```

Price Impact

hampir nol.

---

Pool

```
TVL

2.000 USD
```

Swap

```
500 USD
```

Price Impact

sangat besar.

---

# Kenapa LP Menyukai Price Impact?

Karena

Price Impact

berarti

harga bergerak.

Semakin banyak orang

melakukan swap,

semakin banyak fee.

Sebagai LP,

fee adalah sumber pendapatan utama.

Namun,

Price Impact yang terlalu besar

juga bisa membuat trader enggan menggunakan pool tersebut.

---

# Hubungan TVL

Semakin besar TVL

↓

semakin kecil Price Impact

↓

semakin nyaman bagi trader

↓

volume transaksi cenderung meningkat

↓

LP memperoleh fee yang lebih stabil.

Inilah salah satu alasan mengapa TVL menjadi metrik penting.

---

# Kesalahan Umum

❌ Slippage = Price Impact

✔ Salah.

---

❌ Slippage selalu buruk

✔ Salah.

---

❌ Pool kecil selalu lebih menguntungkan

✔ Tidak selalu.

Pool kecil

memberikan fee besar

tetapi juga

Price Impact besar.

---

# Ringkasan

Hari ini kita belajar

✔ Price Impact berasal dari transaksi kita sendiri.

✔ Slippage berasal dari perubahan harga selama transaksi diproses.

✔ Slippage Tolerance melindungi trader.

✔ Pool besar memiliki Price Impact lebih kecil.

✔ TVL memengaruhi pengalaman trader.

---

# Istilah Penting

| Istilah | Arti |
|----------|------|
| Price Impact | Perubahan harga akibat transaksi sendiri |
| Slippage | Perbedaan harga estimasi dan harga eksekusi |
| Slippage Tolerance | Batas perubahan harga yang diterima |
| TVL | Total Value Locked |
| Execution Price | Harga aktual saat transaksi terjadi |

---

# Latihan

## Soal 1

Mengapa transaksi 10 SOL memiliki Price Impact lebih besar dibanding transaksi 1 SOL?

---

## Soal 2

Apakah Slippage bisa menguntungkan?

Jelaskan.

---

## Soal 3

Mengapa Smart Contract membatalkan transaksi jika Slippage melebihi batas?

---

## Soal 4

Jika kamu adalah LP,

apakah kamu ingin TVL sangat kecil atau sangat besar?

Jelaskan alasanmu.

---

# Engineer Insight

Banyak orang memilih pool hanya berdasarkan APR.

Padahal trader memilih pool berdasarkan:

- Slippage rendah
- Likuiditas tinggi
- Harga kompetitif
- Kecepatan transaksi

Semakin banyak trader memilih sebuah pool,

semakin besar fee yang diterima LP.

Artinya,

sebagai LP,

kamu juga perlu berpikir seperti seorang trader.

---

# Preview Chapter Berikutnya

Chapter berikutnya akan menjadi salah satu chapter matematika paling penting.

# Fee

Kita akan membahas:

- Dari mana fee berasal
- Bagaimana fee dibagikan ke LP
- Mengapa APR bisa berubah setiap menit
- Mengapa APY berbeda dengan APR
- Mengapa Dynamic Fee pada Meteora jauh lebih kompleks dibanding AMM biasa

Bab ini akan menjadi fondasi sebelum kita masuk ke **Impermanent Loss** dan akhirnya ke **DLMM Meteora**.