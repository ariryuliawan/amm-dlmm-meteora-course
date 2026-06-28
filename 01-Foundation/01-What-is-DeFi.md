---
title: "Chapter 1: What is DeFi?"
description: "Memahami alasan lahirnya Decentralized Finance dan fondasi seluruh ekosistem AMM."
difficulty: Beginner
reading_time: 35 minutes
prerequisites: None
version: 1.0
---

# Chapter 1
# Apa itu DeFi?

> "Jika kamu memahami mengapa DeFi diciptakan, maka seluruh konsep AMM, Liquidity Pool, hingga DLMM Meteora akan terasa masuk akal."

---

# Learning Objectives

Setelah menyelesaikan chapter ini kamu mampu menjelaskan:

- Apa itu Finance
- Apa itu Centralized Finance (CeFi)
- Mengapa DeFi muncul
- Perbedaan Bank, Exchange dan DEX
- Mengapa Liquidity Pool dibutuhkan
- Mengapa AMM ditemukan
- Kenapa DLMM adalah evolusi berikutnya

---

# Siapa Target Chapter Ini?

| Kamu... | Keterangan |
|---------|------------|
| Baru mendengar istilah DeFi, AMM, Liquidity Pool? | ✅ Mulai dari sini |
| Sudah pernah trading di Binance atau exchange lain? | ✅ Tetap relevan — kita bedah perbedaannya |
| Ingin paham dari akar sebelum memberikan likuiditas? | ✅ Tepat — course ini dibangun untukmu |
| Sudah expert di DeFi dan AMM? | ⏭ Lewati — lanjut ke bab 8+ |

> **Tidak perlu latar belakang teknis** — hanya perlu rasa ingin tahu.

## Cara Belajar Chapter Ini

1. Baca pelan-pelan, jangan terburu
2. Pahami analogi, jangan hafal rumus
3. Catat istilah baru — atau buka **GLOSSARY.md** di folder utama
4. Kerjakan **Worksheet** di akhir bab
5. Kalau buntu, lanjut dulu — konsep akan diulang di bab berikutnya

---

# Sebelum Memulai

Sebelum belajar AMM, kita harus memahami satu pertanyaan sederhana.

> Kenapa Liquidity Pool diciptakan?

Kalau kamu belum bisa menjawab pertanyaan ini, maka seluruh konsep setelahnya akan terasa seperti menghafal.

---

# Dunia Sebelum Blockchain

Mari kembali ke tahun 1990.

Misalkan kamu ingin menukar uang.

```
USD

↓

EUR
```

Kamu pergi ke bank.

Bank memiliki persediaan mata uang.

Kamu membeli Euro.

Transaksi selesai.

Yang menentukan harga?

```
Bank
```

Yang menyimpan uang?

```
Bank
```

Yang mencatat transaksi?

```
Bank
```

Yang boleh menolak transaksi?

```
Bank
```

Seluruh sistem bergantung kepada satu pihak.

Disebut

> Trusted Third Party

---

# Centralized Finance (CeFi)

Model tersebut disebut

```
Centralized Finance
```

atau

```
CeFi
```

Diagramnya sederhana.

```
             BANK

          /    |    \

       Alice Bob Charlie

```

Semua orang harus percaya kepada bank.

Jika bank tutup

↓

semua orang berhenti bertransaksi.

Jika bank salah

↓

semua ikut terkena dampaknya.

Jika server bank mati

↓

seluruh layanan berhenti.

---

# Kenapa Sistem Ini Tidak Selalu Ideal?

Bayangkan.

Alice ingin mengirim uang kepada Bob.

```
Alice

↓

Bank

↓

Bob
```

Selalu ada perantara.

Perantara memiliki kekuasaan.

Misalnya

- menolak transaksi
- membekukan rekening
- membatasi jumlah transfer
- menentukan biaya administrasi

Pada banyak situasi, sistem ini bekerja dengan baik.

Namun, untuk transaksi global, lintas negara, atau aplikasi terbuka, ketergantungan pada satu pihak menjadi keterbatasan.

---

# Munculnya Blockchain

Blockchain mengubah cara berpikir.

Bukan

```
Saya percaya Bank.
```

melainkan

```
Saya percaya matematika.
```

Yang menjaga sistem bukan pegawai.

Melainkan ribuan komputer.

```
Node

Node

Node

Node

Node

Node
```

Semuanya memiliki salinan data yang sama.

Jika satu node mati

↓

jaringan tetap hidup.

---

# Apa itu DeFi?

DeFi adalah singkatan dari

```
Decentralized Finance
```

Artinya

> Sistem keuangan yang berjalan di atas blockchain tanpa memerlukan lembaga pusat untuk menjalankan aturan dan pencatatan transaksi.

Perhatikan kata

```
Decentralized
```

Bukan berarti

"Tidak ada aturan"

Tetapi

"Tidak ada satu pihak yang memiliki kontrol penuh."

---

# Analogi Sederhana

Bayangkan sebuah lapangan futsal.

Cara lama.

```
Wasit

↓

Menentukan semua keputusan.
```

Cara blockchain.

Semua kamera

↓

merekam pertandingan

↓

semua penonton memiliki rekaman yang sama

↓

jika terjadi protes

↓

siapa pun bisa mengecek.

Tidak perlu percaya kepada satu orang.

---

# Lalu Muncul Masalah Baru

Blockchain bisa menyimpan aset.

Blockchain bisa mengirim aset.

Tetapi...

Bagaimana cara menukar aset?

Misalnya

```
SOL

↓

USDC
```

Siapa yang mau menjadi lawan transaksi?

Inilah awal lahirnya DEX.

---

# Apa itu DEX?

DEX

```
Decentralized Exchange
```

adalah tempat pertukaran aset yang berjalan menggunakan smart contract.

Tidak ada perusahaan yang memegang dana pengguna.

Tidak ada pegawai yang mencocokkan transaksi.

Semuanya dijalankan oleh kode.

---

# Masalah DEX Generasi Pertama

Misalkan.

Alice ingin membeli SOL.

Bob ingin menjual SOL.

Kalau jumlahnya sama.

Tidak ada masalah.

```
Alice

⇄

Bob
```

Tetapi bagaimana jika

Alice ingin membeli sekarang

sedangkan

Bob baru ingin menjual besok?

Transaksi gagal.

---

# Solusi Bursa Tradisional

Bursa saham menggunakan

```
Order Book
```

Diagram.

```
BUY

100

99

98


SELL

101

102

103
```

Mesin akan mencocokkan

Buyer

dan

Seller.

Masalahnya.

Order Book membutuhkan

- Market Maker
- Infrastruktur cepat
- Matching Engine

Semuanya mahal jika dijalankan sepenuhnya di blockchain.

---

# Lahirnya Automatic Market Maker

Sekitar tahun 2018–2020, muncul ide yang mengubah DeFi.

Bagaimana jika

kita

tidak mencari lawan transaksi?

Tetapi

selalu menyediakan aset di dalam sebuah kolam?

```
SOL

+

USDC

↓

Liquidity Pool
```

Trader membeli dari pool.

Trader menjual ke pool.

Tidak perlu menunggu orang lain.

Konsep inilah yang dikenal sebagai

```
Automatic Market Maker

(AMM)
```

AMM menjadi fondasi bagi banyak DEX modern.

---

# Mengapa Orang Mau Menyediakan Aset?

Pertanyaan bagus.

Jika kamu memasukkan

```
100 SOL

+

15.000 USDC
```

ke dalam Liquidity Pool,

apa keuntunganmu?

Jawabannya sederhana.

```
Trading Fee
```

Setiap kali ada orang melakukan swap,

mereka membayar fee.

Fee tersebut dibagikan kepada seluruh penyedia likuiditas.

Kamu menjadi seperti pemilik jalan tol.

Semakin banyak kendaraan lewat,

semakin besar pendapatanmu.

---

# Evolusi DeFi

```
Bank

↓

Exchange

↓

Blockchain

↓

DEX

↓

AMM

↓

Concentrated Liquidity

↓

DLMM
```

Buku ini akan membahas seluruh perjalanan tersebut.

---

# Mengapa AMM Belum Sempurna?

Walaupun revolusioner,

AMM klasik memiliki kelemahan.

Misalnya.

Pool

```
SOL

USDC
```

harus menyediakan likuiditas

dari harga

```
0

hingga

∞
```

Padahal hampir semua transaksi hanya terjadi di sekitar harga saat ini.

Artinya.

Sebagian besar modal sebenarnya menganggur.

Masalah inilah yang melahirkan

Concentrated Liquidity

dan kemudian

DLMM.

Namun, kita akan mempelajarinya nanti.

---

# Ringkasan Chapter

Hari ini kita belajar bahwa:

✔ CeFi bergantung pada pihak ketiga.

✔ Blockchain menghilangkan kebutuhan untuk mempercayai satu pihak.

✔ DEX memungkinkan pertukaran aset secara langsung melalui smart contract.

✔ Order Book tidak selalu efisien di blockchain.

✔ AMM menggunakan Liquidity Pool sebagai pengganti order book.

✔ DLMM merupakan evolusi berikutnya untuk meningkatkan efisiensi modal.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| CeFi | Centralized Finance |
| DeFi | Decentralized Finance |
| DEX | Decentralized Exchange |
| CEX | Centralized Exchange |
| Smart Contract | Program yang berjalan di blockchain |
| Liquidity | Ketersediaan aset untuk diperdagangkan |
| Liquidity Pool | Kumpulan aset yang digunakan untuk swap |
| LP | Liquidity Provider |
| AMM | Automatic Market Maker |

---

# Latihan

## Soal 1

Mengapa blockchain tidak memerlukan bank untuk mencatat transaksi?

---

## Soal 2

Mengapa Order Book kurang efisien di blockchain?

---

## Soal 3

Jelaskan dengan bahasamu sendiri mengapa Liquidity Pool diciptakan.

---

## Soal 4

Apa keuntungan menjadi Liquidity Provider?

---

# Preview Chapter Berikutnya

Chapter berikutnya akan membahas fondasi paling penting dalam seluruh DeFi:

# Blockchain, Wallet, Private Key, dan Smart Contract

Setelah chapter berikutnya, kamu akan memahami bagaimana aset benar-benar disimpan, dipindahkan, dan dikendalikan di jaringan blockchain sebelum kita masuk ke matematika AMM.