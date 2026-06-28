---
title: "Chapter 8: Concentrated Liquidity (CLMM): Revolusi Efisiensi Modal"
description: "Mengapa Uniswap V3 mengubah cara Liquidity Provider menyediakan likuiditas."
difficulty: Intermediate
reading_time: 80 minutes
prerequisites:
  - Chapter 1–7
version: 1.0
---

# Chapter 8

# Concentrated Liquidity (CLMM)

## Mengapa AMM Klasik Tidak Efisien?

> "AMM membuat DeFi menjadi mungkin.
>
> CLMM membuat modal bekerja jauh lebih efisien."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Menjelaskan kelemahan AMM klasik

✅ Memahami Capital Efficiency

✅ Memahami Price Range

✅ Menjelaskan Active Liquidity

✅ Memahami mengapa CLMM meningkatkan pendapatan LP

---

# Pendahuluan

Pada Chapter 4 kita belajar bahwa AMM klasik menggunakan rumus:

```
x × y = k
```

Rumus ini sangat elegan.

Namun ada satu masalah besar.

Bayangkan harga SOL hari ini adalah:

```
150 USDC
```

Tetapi pool tetap menyediakan likuiditas untuk harga:

```
1 USDC

↓

10 USDC

↓

50 USDC

↓

500 USDC

↓

1.000 USDC

↓

10.000 USDC
```

Padahal hampir semua transaksi terjadi di sekitar harga **150 USDC**.

Artinya, sebagian besar modal di pool sebenarnya **tidak sedang digunakan**.

---

# Analogi Minimarket

Bayangkan kamu membuka minimarket.

Tetapi kamu menaruh stok susu di:

- Jakarta
- Surabaya
- Medan
- Jayapura
- Tokyo
- London

Padahal semua pelangganmu tinggal di Tangerang.

Apakah efisien?

Tidak.

Kamu memiliki stok,

tetapi stok tersebut tidak berada di tempat pelanggan berbelanja.

AMM klasik bekerja dengan cara yang mirip.

---

# Liquidity dari 0 hingga Tak Terhingga

Pada AMM klasik, likuiditas tersebar di seluruh kurva harga.

Secara konseptual:

```
Harga

0 ---------------------------------------- ∞

██████████████████████████████████████████
```

Artinya modalmu "berjaga-jaga" untuk semua kemungkinan harga.

Masalahnya, sebagian besar waktu harga hanya bergerak dalam rentang yang relatif sempit.

---

# Capital Efficiency

Capital Efficiency berarti:

> Seberapa efektif modal menghasilkan fee.

Misalnya.

Dua LP sama-sama menyetor:

```
10.000 USDC
```

LP A memperoleh:

```
100 USDC/hari
```

LP B memperoleh:

```
20 USDC/hari
```

Modal sama.

Pendapatan berbeda.

LP A memiliki Capital Efficiency lebih tinggi.

---

# Ide Besar CLMM

Lalu muncul pertanyaan.

> Mengapa tidak menaruh likuiditas hanya di area harga yang kemungkinan besar akan diperdagangkan?

Misalnya harga SOL sekarang:

```
150 USDC
```

Kamu memilih hanya menyediakan likuiditas pada rentang:

```
140

↓

160
```

Bukan dari:

```
0

↓

∞
```

---

# Visualisasi

AMM klasik:

```
0 ------------------------------------------------ ∞

██████████████████████████████████████████████████
```

CLMM:

```
0 ------------------------------------------------ ∞

                ███████████
                140 - 160
```

Likuiditas menjadi jauh lebih terkonsentrasi.

---

# Mengapa Pendapatan Bisa Naik?

Karena seluruh modalmu bekerja di area yang memang sering digunakan trader.

Bayangkan ada 100 transaksi.

Jika semuanya terjadi di rentang:

```
145 - 155
```

Maka seluruh modalmu ikut melayani transaksi tersebut.

Tidak ada modal yang "menganggur" di harga 5 USDC atau 5.000 USDC.

---

# Engineer Insight

CLMM **tidak menciptakan fee baru**.

CLMM hanya membuat modal yang sama menghasilkan fee lebih banyak karena digunakan pada area harga yang lebih relevan.

---

# Active Range

Selama harga berada di dalam rentang yang kamu pilih:

```
140

↓

160
```

Likuiditasmu disebut:

```
Active
```

Artinya:

- asetmu dipakai trader
- memperoleh trading fee
- berkontribusi pada swap

---

# Out of Range

Misalkan harga SOL naik menjadi:

```
170
```

Padahal rentangmu hanya sampai:

```
160
```

Apa yang terjadi?

Likuiditasmu tidak lagi digunakan.

```
140 -------- 160      170

███████████      X
```

Kamu tidak lagi memperoleh fee sampai harga kembali masuk ke rentangmu, atau sampai kamu memindahkan rentang tersebut.

---

# Trade-off CLMM

CLMM meningkatkan efisiensi modal.

Tetapi ada konsekuensinya.

Semakin sempit rentang:

- potensi fee lebih tinggi
- lebih cepat keluar dari rentang

Semakin lebar rentang:

- lebih stabil
- fee per modal biasanya lebih rendah

Tidak ada pilihan yang selalu benar.

Strategi bergantung pada karakter aset dan tujuan LP.

---

# Analogi Memancing

Bayangkan sungai.

Kalau kamu tahu ikan berkumpul di satu titik,

lebih baik melempar jaring di sana.

Tetapi jika ikan berpindah,

kamu harus ikut berpindah.

CLMM bekerja seperti itu.

---

# Mengapa Tidak Semua Orang Memilih Rentang Sangat Sempit?

Karena risiko.

Misalnya.

Harga sekarang:

```
150
```

Rentangmu:

```
149

↓

151
```

Fee bisa sangat tinggi selama harga tetap di situ.

Tetapi jika harga bergerak ke:

```
152
```

Likuiditasmu menjadi tidak aktif.

Kamu berhenti memperoleh fee.

---

# Tantangan Baru

CLMM berhasil meningkatkan Capital Efficiency.

Namun muncul masalah baru.

LP harus terus:

- memantau harga
- mengubah rentang
- menghitung strategi

Bagi banyak pengguna, ini menjadi pekerjaan yang cukup aktif.

---

# Dari CLMM ke DLMM

Di sinilah Meteora mengambil langkah berikutnya.

Alih-alih menggunakan rentang kontinu dengan konsep tick seperti CLMM,

Meteora membagi harga menjadi **bin-bin diskret**.

Setiap bin mewakili rentang harga kecil.

Konsep ini memungkinkan pengelolaan likuiditas yang lebih fleksibel dan membuka jalan bagi fitur seperti **Dynamic Fee**.

Kita akan membahasnya secara bertahap pada bab-bab berikutnya.

---

# Kesalahan Umum

❌ Rentang sempit selalu terbaik.

✔ Tidak.

Rentang sempit memberikan potensi fee lebih tinggi, tetapi juga lebih mudah menjadi tidak aktif.

---

❌ Rentang lebar selalu aman.

✔ Tidak selalu.

Rentang yang terlalu lebar dapat menurunkan efisiensi modal.

---

❌ CLMM menghilangkan Impermanent Loss.

✔ Tidak.

CLMM mengubah distribusi likuiditas, bukan menghilangkan risiko perubahan harga.

---

# Ringkasan

Hari ini kita belajar:

✔ AMM klasik menyebarkan likuiditas ke seluruh kurva harga.

✔ Sebagian besar modal sering tidak aktif.

✔ CLMM memungkinkan LP memilih rentang harga.

✔ Capital Efficiency meningkat.

✔ Likuiditas hanya menghasilkan fee saat berada dalam rentang aktif.

✔ CLMM menjadi fondasi bagi desain DLMM.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| CLMM | Concentrated Liquidity Market Maker |
| Capital Efficiency | Efektivitas modal menghasilkan fee |
| Price Range | Rentang harga tempat likuiditas aktif |
| Active Liquidity | Likuiditas yang sedang digunakan |
| Out of Range | Likuiditas di luar rentang aktif |

---

# Worksheet

## Simulasi 1

Harga SOL saat ini:

```
150 USDC
```

Buat tiga strategi rentang:

- 145–155
- 130–170
- 100–200

Untuk masing-masing strategi, tuliskan:

- Potensi fee
- Risiko keluar dari rentang
- Tingkat pengelolaan yang diperlukan

---

## Simulasi 2

Bayangkan kamu adalah LP yang tidak bisa memantau pasar setiap hari.

Apakah kamu akan memilih:

- rentang sempit,
- rentang sedang,
- atau rentang lebar?

Jelaskan alasanmu.

---

# LP Insight

Banyak LP pemula bertanya:

> "Rentang mana yang menghasilkan APR tertinggi?"

LP berpengalaman bertanya:

> "Berapa lama rentang ini kemungkinan tetap aktif?"

Rentang dengan APR tinggi tetapi hanya aktif beberapa jam bisa menghasilkan pendapatan lebih rendah dibanding rentang yang sedikit lebih lebar namun aktif selama berminggu-minggu.

---

# Preview Chapter Berikutnya

Bab berikutnya akan menjadi awal pembahasan **Meteora DLMM**.

Kita akan mempelajari konsep yang membedakan Meteora dari hampir semua DEX lain:

# Bin

Kita akan membahas:

- Apa itu Bin.
- Mengapa Bin berbeda dengan Tick.
- Bagaimana harga berpindah antar Bin.
- Mengapa pendekatan ini membuat strategi LP lebih fleksibel.

Mulai bab tersebut, kita akan benar-benar memasuki dunia DLMM.