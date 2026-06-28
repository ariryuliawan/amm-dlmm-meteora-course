---
title: "Chapter 12: Cara Membaca Dashboard Pool Meteora"
description: "Belajar membaca setiap metrik pada halaman pool DLMM seperti seorang analis profesional."
difficulty: Intermediate
reading_time: 90 minutes
prerequisites:
  - Chapter 1-11
version: 1.0
---

# Chapter 12

# Cara Membaca Dashboard Pool Meteora

> "Dashboard bukan sekadar kumpulan angka.
> Dashboard adalah laporan kesehatan sebuah pool."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Membaca halaman Pool Meteora

✅ Memahami arti setiap metrik

✅ Menentukan apakah sebuah pool sehat

✅ Menentukan risiko pool

✅ Menentukan apakah pool layak dianalisis lebih lanjut

---

# Pendahuluan

Misalkan kamu membuka sebuah Pool DLMM.

Yang kamu lihat biasanya adalah angka seperti berikut.

```
TVL

$8.2M

Volume 24H

$25.6M

Fee APR

84%

Bin Step

20

Active Bin

845231

Protocol Fee

...

Dynamic Fee

...

```

Sebagian besar orang hanya melihat

```
APR
```

Padahal justru APR adalah salah satu angka yang paling mudah menyesatkan.

Mari kita bahas satu per satu.

---

# TVL

Total Value Locked.

Misalnya.

```
TVL

10.000.000 USD
```

Artinya

seluruh LP

secara bersama-sama

menyetorkan

aset senilai

10 juta USD.

---

## Apa arti TVL?

TVL besar biasanya berarti

- pool dipercaya banyak orang
- likuiditas lebih dalam
- slippage lebih kecil

Tetapi...

TVL besar

tidak otomatis

berarti profit besar.

---

# Engineer Insight

TVL hanyalah

```
Ukuran Gudang
```

Bukan

```
Pendapatan Gudang.
```

Gudang besar

belum tentu ramai.

---

# Volume 24 Jam

Ini adalah metrik

yang paling saya sukai.

Contoh.

```
Volume

24M USD
```

Artinya

dalam

24 jam terakhir

terjadi swap

senilai

24 juta USD.

---

## Mengapa Volume Sangat Penting?

Karena

fee berasal dari volume.

Tidak ada volume

↓

Tidak ada fee.

Sesederhana itu.

---

# LP View

Sebagai LP

pertanyaan pertama

bukanlah

```
APR berapa?
```

Tetapi

```
Volume berapa?
```

---

# APR

Misalnya.

```
Fee APR

75%
```

Apa artinya?

Bukan berarti

kamu pasti mendapat

75%.

APR adalah

estimasi

berdasarkan kondisi saat ini.

Jika besok volume turun,

APR juga turun.

---

# Total APR

Kadang kita melihat.

```
Trading Fee APR

↓

Reward APR

↓

Total APR
```

Contoh.

```
Fee

20%

Reward

80%

Total

100%
```

Artinya.

Sebagian besar keuntungan

berasal

bukan dari trader.

Melainkan

dari insentif.

---

# Engineer Insight

APR yang berasal dari reward

biasanya lebih sulit dipertahankan dalam jangka panjang dibanding APR yang berasal dari aktivitas trading.

Saat program insentif berakhir,

APR dapat berubah secara signifikan.

---

# Active Bin

Misalnya.

```
Active Bin

12054
```

Ini menunjukkan

Bin

yang sedang digunakan

untuk swap.

Sebagai LP

kamu ingin memastikan

likuiditasmu

berada

di sekitar

Active Bin.

---

# Bin Distribution

Pada dashboard

sering terlihat grafik

mirip berikut.

```
█

██

████

██████

███████

████

██

█
```

Grafik ini menunjukkan

di mana

likuiditas berada.

---

# Apa yang Harus Dilihat?

Apakah

likuiditas

menumpuk

di satu bin?

Atau

tersebar

merata?

Distribusi ini dapat memberikan gambaran mengenai strategi LP lain dan tingkat kompetisi di sekitar harga saat ini.

---

# Dynamic Fee

Dashboard juga menampilkan

Dynamic Fee.

Jangan hanya melihat nilainya.

Perhatikan juga:

- apakah sering berubah,
- apakah meningkat saat volatilitas naik,
- bagaimana hubungannya dengan volume.

Ini membantu memahami karakter pool.

---

# Bin Step

Misalnya.

```
Bin Step

20
```

Jangan langsung menilai.

Pertanyaan yang benar adalah.

> Apakah Bin Step ini sesuai dengan karakter aset?

Stablecoin

↓

Bin Step kecil

lebih umum.

Meme Coin

↓

mungkin membutuhkan konfigurasi berbeda.

---

# Fee APR vs TVL

Misalnya.

Pool A

```
TVL

50 juta

APR

10%
```

Pool B

```
TVL

3 juta

APR

40%
```

Mana lebih baik?

Belum bisa disimpulkan.

Kita perlu melihat

Volume.

---

# Rasio Favorit

Saya selalu menghitung

```
Volume

/

TVL
```

Contoh.

Pool A

```
Volume

30 juta

TVL

10 juta

=

3
```

Pool B

```
Volume

8 juta

TVL

20 juta

=

0,4
```

Pool A

lebih aktif

dibanding ukuran modalnya.

Rasio ini bukan satu-satunya indikator, tetapi sering menjadi titik awal analisis yang baik.

---

# Dashboard Seorang LP

Saya pribadi

selalu membaca

dashboard

dengan urutan berikut.

```
1

Volume

↓

2

TVL

↓

3

Volume/TVL

↓

4

Fee APR

↓

5

Reward APR

↓

6

Bin Step

↓

7

Dynamic Fee

↓

8

Distribusi Likuiditas
```

Urutan ini membantuku memahami **penyebab** sebelum melihat **hasil**.

---

# Kesalahan Umum

❌ APR paling tinggi = pool terbaik

✔ Salah.

APR bisa tinggi karena:

- reward sementara
- TVL kecil
- lonjakan volume sesaat

---

❌ TVL besar selalu bagus

✔ Tidak selalu.

TVL besar dengan volume rendah

dapat menghasilkan fee yang relatif kecil per LP.

---

❌ Volume tinggi selalu aman

✔ Tidak selalu.

Periksa juga:

- volatilitas
- jenis aset
- distribusi likuiditas
- keberlanjutan aktivitas

---

# Ringkasan

Hari ini kita belajar.

✔ TVL menunjukkan ukuran likuiditas.

✔ Volume menunjukkan aktivitas.

✔ Fee berasal dari volume.

✔ APR adalah estimasi, bukan jaminan.

✔ Reward APR berbeda dengan Fee APR.

✔ Active Bin penting untuk LP.

✔ Volume/TVL adalah salah satu metrik yang sangat berguna.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| TVL | Total Value Locked |
| Volume | Total nilai swap |
| Fee APR | APR dari trading fee |
| Reward APR | APR dari insentif |
| Total APR | Fee APR + Reward APR |
| Active Bin | Bin yang sedang digunakan untuk swap |
| Bin Distribution | Sebaran likuiditas antar bin |

---

# Worksheet

Pilih satu pool DLMM di Meteora.

Catat:

- Pair Token
- TVL
- Volume 24H
- Fee APR
- Reward APR
- Total APR
- Bin Step
- Active Bin

Kemudian jawab:

1. Apakah Fee APR atau Reward APR yang lebih dominan?
2. Berapa rasio Volume/TVL?
3. Apakah menurutmu aktivitas pool berasal dari penggunaan nyata atau lebih banyak didorong oleh insentif?
4. Apa tiga risiko utama pool tersebut?

---

# AI Insight

Jika kita membangun AI Pool Analyzer,

setiap pool bisa direpresentasikan sebagai:

```json
{
  "pool": "...",
  "tvl": 0,
  "volume24h": 0,
  "feeAPR": 0,
  "rewardAPR": 0,
  "binStep": 0,
  "activeBin": 0,
  "volumeTVLRatio": 0,
  "dynamicFee": 0
}
```

Ini baru lapisan pertama.

Pada bab berikutnya kita akan mulai mengubah data ini menjadi **skor kualitas pool**.

---

# Preview Chapter Berikutnya

# Chapter 13

## Framework Memilih Pool DLMM

Kita akan membangun sistem penilaian seperti yang digunakan analis profesional.

Bukan lagi:

> "Pool mana APR tertinggi?"

Tetapi:

> "Pool mana yang memiliki probabilitas profit terbaik setelah mempertimbangkan volume, TVL, volatilitas, fee, distribusi likuiditas, dan risiko."

Inilah awal dari pembangunan **AI Pool Scoring Engine**.