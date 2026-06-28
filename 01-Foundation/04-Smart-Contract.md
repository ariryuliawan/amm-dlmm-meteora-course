---
title: "Chapter 4: Automatic Market Maker (AMM) dan Rumus x × y = k"
description: "Memahami bagaimana AMM menentukan harga tanpa Order Book."
difficulty: Beginner → Intermediate
reading_time: 70 minutes
prerequisites:
  - Chapter 1
  - Chapter 2
  - Chapter 3
version: 1.0
---

# Chapter 4

# Automatic Market Maker (AMM)

# Mengapa Rumus x × y = k Mengubah Dunia

> "AMM bukan sekadar algoritma.
> Ia adalah mesin yang mampu menciptakan pasar tanpa membutuhkan penjual maupun pembeli."

---

# Learning Objectives

Setelah menyelesaikan chapter ini kamu mampu:

✔ Menjelaskan cara kerja AMM

✔ Menjelaskan arti rumus

```
x × y = k
```

✔ Menghitung perubahan harga

✔ Menghitung hasil swap

✔ Menjelaskan Price Impact

✔ Menjelaskan kenapa harga selalu berubah

---

# Pendahuluan

Pada chapter sebelumnya kita belajar bahwa

Order Book memiliki banyak masalah
ketika dijalankan di blockchain.

Pertanyaannya sekarang.

Kalau tidak ada Order Book...

Bagaimana harga ditentukan?

Jawabannya hanya dua karakter.

```
×

=
```

Ya.

Perkalian.

---

# Sebuah Analogi

Bayangkan sebuah mangkuk.

Di dalamnya ada

100 bola merah

dan

100 bola biru.

```
🔴 🔴 🔴 🔴 🔴

🔵 🔵 🔵 🔵 🔵
```

Semua orang boleh

mengambil bola merah

asal memasukkan bola biru.

Semakin banyak bola merah yang diambil

↓

bola merah semakin sedikit

↓

bola merah menjadi semakin langka

↓

"harganya" naik.

Tanpa ada orang yang menentukan harga.

---

# Liquidity Pool

Dalam dunia DeFi

bola merah

menjadi

```
SOL
```

bola biru

menjadi

```
USDC
```

Misalnya pool

```
100 SOL

+

10.000 USDC
```

Diagram

```
+----------------------+

100 SOL

10.000 USDC

+----------------------+
```

Pool ini disebut

Liquidity Pool.

---

# Dua Variabel Penting

AMM hanya mengenal dua angka.

```
x

=

jumlah SOL
```

dan

```
y

=

jumlah USDC
```

Tidak lebih.

Tidak kurang.

---

# Rumus Terkenal

Uniswap memperkenalkan rumus

```
x × y = k
```

di mana

```
x

jumlah token pertama

×

y

jumlah token kedua

=

k

konstanta
```

Konstanta ini **harus tetap** (mengabaikan fee untuk sementara).

---

# Contoh Pertama

Pool

```
100 SOL

10.000 USDC
```

Berarti

```
100

×

10.000

=

1.000.000
```

Jadi

```
k

=

1.000.000
```

Selama tidak ada fee,

nilai ini akan selalu dijaga.

---

# Engineer Insight

Mengapa menggunakan perkalian?

Kenapa bukan

```
x+y=k
```

?

Karena jika menggunakan penjumlahan,

harga tidak akan berubah secara alami ketika salah satu aset menjadi langka.

Perkalian menghasilkan kurva yang membuat harga naik semakin cepat saat persediaan berkurang. Ini menciptakan insentif ekonomi yang lebih realistis.

---

# Simulasi Swap

Misalkan.

Seorang trader membeli

```
10 SOL
```

Apa yang terjadi?

Pool sekarang

```
90 SOL
```

Karena

10 SOL keluar.

Agar

```
k
```

tetap

```
1.000.000
```

berapa USDC yang harus ada?

Kita hitung.

```
90 × y = 1.000.000
```

```
y = 11.111,11
```

Pool sekarang menjadi

```
90 SOL

11.111 USDC
```

---

# Apa yang Baru Terjadi?

Trader tadi memasukkan

```
1.111 USDC
```

untuk memperoleh

```
10 SOL
```

Padahal sebelumnya

10 SOL "terlihat" bernilai

1.000 USDC.

Mengapa ia harus membayar lebih?

Karena harga berubah selama transaksi berlangsung.

Inilah yang disebut

**Price Impact**.

---

# Price Impact

Semakin besar transaksi,

semakin besar perubahan harga.

Misalnya.

Membeli

```
1 SOL
```

hampir tidak mengubah harga.

Tetapi membeli

```
70 SOL
```

akan membuat harga melonjak drastis.

AMM secara otomatis melindungi pool dari habisnya likuiditas.

---

# Visualisasi Kurva

Hubungan x dan y bukan garis lurus.

Melainkan kurva.

```
USDC

^

|

|

|       *

|     *

|   *

| *

+-------------------->

            SOL
```

Semakin sedikit SOL yang tersisa,

semakin mahal setiap SOL berikutnya.

---

# Mengapa Harga Naik?

Mari lihat dua kondisi.

## Awal

```
100 SOL

10.000 USDC
```

Harga rata-rata

```
100 USDC
```

per SOL.

---

## Setelah Swap

```
90 SOL

11.111 USDC
```

Harga sekarang

```
123 USDC
```

per SOL.

Tidak ada manusia yang mengubah harga.

Matematika yang melakukannya.

---

# Analogi Pasar Buah

Bayangkan sebuah toko buah.

Pagi hari ada

```
100 apel.
```

Siang hari tinggal

```
10 apel.
```

Kalau permintaan tetap tinggi,

penjual biasanya menaikkan harga.

AMM melakukan hal yang sama,

tetapi secara otomatis dan berdasarkan rumus.

---

# Mengapa k Tidak Berubah?

Karena k adalah aturan dasar pool.

Jika k berubah sembarangan,

harga menjadi tidak konsisten.

Dengan menjaga

```
x × y = k
```

AMM memastikan bahwa setiap swap memiliki harga yang dapat dihitung dan diprediksi.

---

# Apa yang Terjadi Jika Pool Sangat Besar?

Bandingkan dua pool.

Pool A

```
100 SOL

10.000 USDC
```

Pool B

```
10.000 SOL

1.000.000 USDC
```

Swap sebesar

10 SOL

akan jauh lebih memengaruhi Pool A daripada Pool B.

Inilah sebabnya pool dengan TVL besar biasanya memiliki slippage yang lebih kecil.

---

# Engineer Insight

Banyak orang mengira harga token di AMM berasal dari CoinMarketCap atau Binance.

Sebenarnya tidak.

Harga di dalam pool dihitung dari rasio aset di pool itu sendiri.

Harga global muncul karena aktivitas arbitrase yang terus-menerus menyamakan harga antar berbagai bursa.

Kita akan membahas arbitrase pada chapter khusus.

---

# Kesalahan Umum Pemula

❌ Mengira harga ditentukan oleh admin DEX.

✔ Harga ditentukan oleh rasio aset dalam pool.

---

❌ Mengira harga selalu tetap selama swap.

✔ Harga berubah setiap kali jumlah aset di pool berubah.

---

❌ Mengira transaksi besar memiliki harga yang sama dengan transaksi kecil.

✔ Semakin besar transaksi, semakin besar Price Impact.

---

# Ringkasan

Hari ini kita belajar:

✔ AMM menggantikan Order Book dengan Liquidity Pool.

✔ Rumus dasar AMM adalah

```
x × y = k
```

✔ Nilai k dijaga tetap.

✔ Harga muncul dari rasio dua aset.

✔ Swap besar menyebabkan perubahan harga yang lebih besar.

✔ Price Impact adalah konsekuensi alami dari perubahan rasio aset.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| AMM | Automated Market Maker |
| Liquidity Pool | Kumpulan aset untuk swap |
| x | Jumlah token pertama |
| y | Jumlah token kedua |
| k | Konstanta hasil perkalian |
| Price Impact | Perubahan harga akibat transaksi |
| Constant Product | Model AMM yang menjaga x × y = k |

---

# Latihan

## Soal 1

Sebuah pool memiliki:

```
50 SOL

5.000 USDC
```

Berapa nilai k?

---

## Soal 2

Jika jumlah SOL menjadi

40,

berapa USDC yang harus ada agar k tetap?

---

## Soal 3

Mengapa transaksi besar menyebabkan harga naik lebih cepat?

---

## Soal 4

Mengapa AMM menggunakan perkalian, bukan penjumlahan?

---

# Preview Chapter Berikutnya

Pada chapter berikutnya kita akan membahas dua konsep yang sering membingungkan pengguna baru:

- Slippage
- Price Impact

Kita akan membuktikan bahwa keduanya **bukan hal yang sama**, lengkap dengan simulasi angka dan grafik sederhana.

Setelah chapter berikutnya, kamu akan mulai mampu menghitung sendiri berapa banyak token yang akan diterima dari sebuah swap dan mengapa hasilnya bisa berbeda dari harga yang kamu lihat di layar.