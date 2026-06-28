---
title: "Chapter 3: Exchange, Order Book, dan Lahirnya AMM"
description: "Mengapa Automated Market Maker menggantikan Order Book pada blockchain."
difficulty: Beginner
reading_time: 55 minutes
prerequisites:
  - Chapter 1 - What is DeFi
  - Chapter 2 - Blockchain, Wallet, dan Smart Contract
version: 1.0
---

# Chapter 3

# Exchange, Order Book, dan Lahirnya AMM

> "AMM bukan ditemukan karena Order Book jelek.
> AMM ditemukan karena Order Book kurang cocok dijalankan di blockchain."

---

# Learning Objectives

Setelah chapter ini kamu mampu menjelaskan:

- Apa itu Exchange
- Bagaimana Order Book bekerja
- Apa itu Bid dan Ask
- Apa itu Spread
- Apa itu Market Maker
- Mengapa Order Book sulit dijalankan di blockchain
- Mengapa AMM menjadi solusi

---

# Pendahuluan

Bayangkan kamu ingin membeli 1 SOL.

Pertanyaan sederhana.

> Kamu membeli dari siapa?

Kalau di bank,

jawabannya:

```
Bank
```

Kalau di Tokopedia,

jawabannya:

```
Seller
```

Kalau di Bursa Saham,

jawabannya:

```
Investor lain
```

Kalau di Binance?

Jawabannya juga sama.

```
Trader lain
```

Lalu...

Bagaimana dengan Uniswap?

Bagaimana dengan Meteora?

Bagaimana dengan Raydium?

Di sinilah cerita AMM dimulai.

---

# Apa itu Exchange?

Exchange adalah tempat mempertemukan

```
Pembeli

↓

Penjual
```

Tujuan Exchange sangat sederhana.

```
Orang A

ingin membeli

↓

Orang B

ingin menjual

↓

Transaksi terjadi
```

---

# Order Book

Order Book hanyalah daftar

orang yang ingin membeli

dan

orang yang ingin menjual.

Contoh.

```
SELL

105

104

103

================

102

101

100

BUY
```

Semakin tinggi harga,

semakin mahal penjual.

Semakin rendah,

semakin murah pembeli.

---

# Bid dan Ask

Istilah pertama.

## Bid

```
Saya ingin membeli.
```

Contoh

```
Saya beli SOL

Rp2.400.000
```

Itu Bid.

---

## Ask

```
Saya ingin menjual.
```

Contoh

```
Saya jual SOL

Rp2.450.000
```

Itu Ask.

---

# Spread

Spread adalah

```
Ask

-

Bid
```

Misalnya

```
Bid

100

Ask

101
```

Spread

```
1
```

Semakin kecil spread,

semakin mudah transaksi terjadi.

---

# Contoh Order Book

```
SELL

104

103

102

-----------

101

100

99

BUY
```

Bayangkan.

Kamu ingin membeli.

Harga termurah adalah

```
102
```

Maka sistem akan langsung membeli

di

```
102
```

---

# Siapa Mengisi Order Book?

Bukan Exchange.

Melainkan trader.

Diagram.

```
Trader A

↓

Order

↓

Order Book

↑

Trader B
```

Exchange hanya menjadi pencatat.

---

# Market Order

Misalnya.

Kamu berkata.

```
Saya tidak peduli harganya.

Pokoknya beli sekarang.
```

Disebut

```
Market Order
```

Sistem akan membeli

harga termurah yang tersedia.

---

# Limit Order

Misalnya.

```
Saya hanya mau membeli

jika SOL turun

ke

95
```

Maka order akan menunggu.

Disebut

```
Limit Order
```

---

# Contoh

Order Book

```
SELL

105

104

103

----------------

102

101

100

BUY
```

Kamu memasang

```
BUY

95
```

Order tidak langsung terjadi.

Ia akan menunggu.

---

# Mengapa Order Book Sangat Bagus?

Karena

harga ditentukan

oleh

permintaan

dan

penawaran.

Benar-benar alami.

Semakin banyak pembeli,

harga naik.

Semakin banyak penjual,

harga turun.

---

# Lalu Kenapa Tidak Dipakai di Blockchain?

Ini pertanyaan yang sangat penting.

Blockchain memiliki karakteristik.

```
Lambat

↓

Mahal

↓

Setiap transaksi harus divalidasi
```

Misalkan.

Ada

100.000 trader.

Masing-masing mengubah order

10 kali per menit.

Berarti

```
1.000.000 update
```

setiap menit.

Blockchain tidak dirancang

untuk itu.

---

# Masalah Kedua

Order Book membutuhkan

```
Matching Engine
```

Diagram.

```
Buyer

↓

Matching Engine

↓

Seller
```

Matching Engine harus

sangat cepat.

Di bursa saham,

matching dilakukan

dalam mikrodetik.

Blockchain?

Jauh lebih lambat.

---

# Masalah Ketiga

Likuiditas

Bayangkan token baru.

Tidak ada yang menjual.

```
BUY

100

99

98

SELL

-

-

-
```

Apa yang terjadi?

Kamu tidak bisa membeli.

Karena

tidak ada lawan transaksi.

---

# Market Maker

Di sinilah muncul

Market Maker.

Market Maker adalah

perusahaan

atau individu

yang selalu memasang

order beli

dan

order jual.

Misalnya.

```
SELL

101

100

99

----------------

98

97

96

BUY
```

Walaupun tidak ada trader,

Market Maker tetap menyediakan

likuiditas.

---

# Market Maker Mendapat Apa?

Mereka memperoleh keuntungan dari

```
Spread
```

Misalnya.

Beli

```
100
```

Jual

```
101
```

Untung

```
1
```

Dikalikan

jutaan transaksi.

---

# Masalah Blockchain Lagi

Menjadi Market Maker

di blockchain

sangat mahal.

Karena harus terus

mengubah order.

Setiap perubahan

berarti transaksi baru.

Setiap transaksi

berarti biaya.

---

# Sebuah Ide Revolusioner

Sekitar tahun 2018,

muncul pertanyaan.

> Bagaimana jika...

kita tidak mencari penjual?

Bagaimana jika

penjualnya

adalah

sebuah Pool?

Diagram.

```
Trader

↓

Liquidity Pool

↓

Trader
```

Pool selalu tersedia.

Tidak pernah tidur.

Tidak perlu mencari lawan transaksi.

---

# Bayangkan Sebuah Mesin Penjual Minuman

Saat membeli minuman dari vending machine,

kamu tidak bertanya:

> "Siapa pemilik botol ini?"

Kamu hanya memasukkan uang.

Mesin mengeluarkan minuman.

AMM bekerja dengan cara yang mirip.

Trader tidak perlu tahu siapa penyedia likuiditas.

Cukup berinteraksi dengan pool.

---

# Lahirnya AMM

Automatic Market Maker

menggantikan

Order Book.

Bukan dengan

```
Buyer

↓

Seller
```

tetapi

```
Buyer

↓

Liquidity Pool

↓

Seller
```

Semua harga dihitung

oleh matematika.

Bukan oleh manusia.

---

# Kenapa Ini Revolusioner?

Sekarang.

Token baru

tidak membutuhkan

Market Maker profesional.

Cukup ada

Liquidity Provider.

Mereka menyetor aset.

Pool siap digunakan.

---

# Evolusi Exchange

```
Pasar Tradisional

↓

Bank

↓

Electronic Exchange

↓

Order Book

↓

Blockchain

↓

AMM

↓

Concentrated Liquidity

↓

DLMM
```

Setiap tahap lahir

karena mencoba menyelesaikan

masalah sebelumnya.

---

# Ringkasan

Hari ini kita belajar:

✔ Exchange mempertemukan pembeli dan penjual.

✔ Order Book berisi daftar Bid dan Ask.

✔ Spread adalah selisih harga beli dan jual.

✔ Market Maker menyediakan likuiditas.

✔ Blockchain kurang cocok untuk Order Book berkecepatan tinggi.

✔ AMM menggantikan lawan transaksi dengan Liquidity Pool.

---

# Istilah Penting

| Istilah | Arti |
|----------|------|
| Exchange | Tempat pertukaran aset |
| Order Book | Daftar order beli dan jual |
| Bid | Harga beli |
| Ask | Harga jual |
| Spread | Selisih Bid dan Ask |
| Market Order | Order yang langsung dieksekusi |
| Limit Order | Order pada harga tertentu |
| Market Maker | Penyedia likuiditas pada Order Book |
| Liquidity Pool | Pengganti Order Book pada AMM |

---

# Latihan

## Soal 1

Mengapa Order Book memerlukan Market Maker?

---

## Soal 2

Mengapa blockchain kurang cocok menjalankan Order Book tradisional?

---

## Soal 3

Apa perbedaan Market Order dan Limit Order?

---

## Soal 4

Jelaskan mengapa AMM dapat menghilangkan kebutuhan mencari lawan transaksi.

---

# Preview Chapter Berikutnya

Chapter berikutnya adalah awal dari matematika DeFi.

Kita akan membahas salah satu rumus paling terkenal di dunia blockchain.

# x × y = k

Di chapter tersebut kita akan membangun AMM dari nol, mulai dari simulasi sederhana menggunakan kelereng hingga memahami bagaimana harga dalam pool berubah secara otomatis saat terjadi transaksi.

Inilah fondasi yang nantinya akan membawamu memahami Uniswap, Raydium, Orca, hingga DLMM Meteora.