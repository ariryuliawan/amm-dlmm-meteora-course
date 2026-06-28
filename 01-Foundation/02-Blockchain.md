---
title: "Chapter 2: Blockchain, Wallet, dan Smart Contract"
description: "Memahami mesin yang menjalankan seluruh ekosistem DeFi."
difficulty: Beginner
reading_time: 45 minutes
prerequisites:
  - Chapter 1 - What is DeFi
version: 1.0
---

# Chapter 2
# Blockchain, Wallet, dan Smart Contract

> "Sebelum memahami bagaimana uang diperdagangkan, kita harus memahami bagaimana uang itu disimpan."

---

# Learning Objectives

Setelah menyelesaikan chapter ini kamu mampu menjelaskan:

- Apa itu Blockchain
- Bagaimana blockchain menyimpan data
- Apa itu Block
- Apa itu Hash
- Apa itu Wallet
- Apa itu Private Key
- Apa itu Public Key
- Apa itu Smart Contract
- Mengapa Smart Contract menjadi "mesin" DeFi

---

# Pendahuluan

Pada chapter sebelumnya kita belajar bahwa DeFi tidak membutuhkan bank.

Pertanyaan berikutnya adalah:

> Kalau tidak ada bank...

Siapa yang menyimpan uang kita?

Jawabannya mungkin mengejutkan.

**Tidak ada yang menyimpan uangmu.**

Asetmu tersimpan di blockchain, dan hanya dapat dikendalikan menggunakan **private key** yang kamu miliki.

Memahami konsep ini adalah langkah pertama untuk memahami seluruh ekosistem DeFi.

---

# Apa Itu Blockchain?

Secara sederhana:

> Blockchain adalah buku besar (ledger) digital yang disalin ke ribuan komputer dan diperbarui secara bersama-sama.

Bayangkan sebuah buku kas.

```
+-----------------------------+
|  Buku Kas                   |
|-----------------------------|
| Alice -> Bob : 5 SOL        |
| Bob -> Charlie : 2 SOL      |
| Charlie -> Dave : 1 SOL     |
+-----------------------------+
```

Bedanya dengan buku kas biasa?

Buku kas ini dimiliki oleh ribuan komputer sekaligus.

```
Node A
    │
Node B
    │
Node C
    │
Node D
    │
Node E
```

Semua menyimpan salinan yang sama.

Jika satu komputer mati...

Tidak ada data yang hilang.

---

# Apa Itu Block?

Blockchain terdiri dari banyak **Block**.

```
Genesis Block

↓

Block 1

↓

Block 2

↓

Block 3

↓

Block 4
```

Setiap block berisi:

- daftar transaksi
- waktu
- hash block sebelumnya
- hash block sekarang

Karena setiap block saling terhubung, maka terbentuklah **chain**.

Itulah asal nama:

```
Blockchain
```

---

# Analogi Lego

Bayangkan menyusun lego.

```
🧱
↓

🧱

↓

🧱

↓

🧱
```

Kalau satu lego di tengah dilepas...

Semua susunan di atasnya ikut rusak.

Blockchain bekerja dengan prinsip serupa.

Mengubah satu block berarti harus mengubah seluruh block setelahnya.

Pada jaringan yang memiliki ribuan node, hal ini menjadi sangat sulit.

---

# Apa Itu Hash?

Hash adalah "sidik jari digital".

Misalnya data:

```
Alice mengirim Bob 1 SOL
```

Diubah menjadi:

```
3a1f9b7d...
```

Jika datanya berubah sedikit saja:

```
Alice mengirim Bob 2 SOL
```

Hash akan berubah total.

```
91ab83ce...
```

Karena itu hash digunakan untuk memastikan data tidak diubah.

---

# Apa Itu Wallet?

Kesalahan terbesar pemula adalah menganggap wallet menyimpan koin.

Sebenarnya tidak.

Wallet **tidak menyimpan SOL, USDC, atau BTC**.

Wallet hanya menyimpan **kunci**.

Analogi rumah.

```
Rumah

↓

Blockchain

Kunci

↓

Wallet
```

Aset selalu berada di blockchain.

Wallet hanyalah alat untuk membuka akses.

---

# Public Key

Public Key mirip nomor rekening.

Contoh:

```
8FJm...A2Kq
```

Public Key boleh dibagikan.

Orang lain membutuhkannya untuk mengirim aset kepadamu.

---

# Private Key

Private Key adalah kunci utama.

Contoh:

```
4Q8w...
9Ks2...
mP31...
```

Dengan private key seseorang dapat:

- mengirim aset
- menandatangani transaksi
- mengakses seluruh isi wallet

Karena itu:

> Jangan pernah membagikan private key kepada siapa pun.

---

# Seed Phrase

Sebagian besar wallet modern menggunakan **Seed Phrase**.

Misalnya:

```
apple
banana
glass
river
stone
...
```

Biasanya terdiri dari:

- 12 kata
- 24 kata

Seed Phrase dapat menghasilkan seluruh private key milik wallet.

Siapa pun yang mengetahui seed phrase dapat mengambil seluruh asetmu.

---

# Bagaimana Transaksi Terjadi?

Misalkan Alice mengirim 1 SOL kepada Bob.

Langkah-langkahnya:

```
Alice membuat transaksi
        │
        ▼
Wallet menandatangani transaksi
        │
        ▼
Transaksi dikirim ke jaringan
        │
        ▼
Validator memverifikasi
        │
        ▼
Masuk ke Block
        │
        ▼
Saldo blockchain diperbarui
```

Perhatikan bahwa tidak ada pegawai bank yang memeriksa transaksi.

Yang bekerja adalah jaringan blockchain.

---

# Apa Itu Smart Contract?

Blockchain awal hanya bisa menyimpan transaksi.

Kemudian muncul ide:

> Bagaimana jika blockchain juga dapat menjalankan program?

Program inilah yang disebut **Smart Contract**.

```
IF
Alice mengirim 100 USDC

THEN

Kirim 1 SOL
```

Atau:

```
IF

Trader melakukan swap

THEN

Hitung fee

Bagikan fee

Perbarui saldo pool
```

Semua aturan tertulis dalam kode.

---

# Mengapa Smart Contract Penting?

Tanpa Smart Contract:

```
Trader
    │
    ▼
Operator Exchange
    │
    ▼
Konfirmasi Manual
```

Dengan Smart Contract:

```
Trader
    │
    ▼
Smart Contract
    │
    ▼
Transaksi Otomatis
```

Tidak perlu meminta izin.

Tidak perlu jam kerja.

Tidak perlu operator.

---

# Smart Contract di Dunia Nyata

Beberapa contoh penggunaan:

### Swap Token

```
USDC

↓

SOL
```

### Lending

```
Deposit

↓

Pinjaman
```

### Staking

```
Token

↓

Reward
```

### Liquidity Pool

```
SOL

+

USDC

↓

Pool
```

Semuanya berjalan menggunakan Smart Contract.

---

# Mengapa DeFi Bisa Berjalan 24 Jam?

Karena Smart Contract tidak tidur.

Tidak ada:

- hari libur
- jam istirahat
- tutup kantor

Selama blockchain berjalan...

DeFi tetap berjalan.

---

# Hubungan Blockchain, Wallet, dan Smart Contract

Diagram sederhana:

```
          Blockchain
               │
    ┌──────────┴──────────┐
    │                     │
 Wallet             Smart Contract
    │                     │
    └──────────┬──────────┘
               │
            DeFi Apps
```

Wallet digunakan untuk membuktikan bahwa kamu adalah pemilik aset.

Smart Contract menjalankan aturan.

Blockchain menyimpan hasilnya.

---

# Studi Kasus

Bayangkan kamu membuka aplikasi Meteora.

Kamu ingin menambahkan likuiditas ke pool SOL/USDC.

Apa yang sebenarnya terjadi?

1. Wallet-mu membuat transaksi.
2. Wallet menandatangani transaksi dengan private key.
3. Transaksi dikirim ke jaringan Solana.
4. Program (smart contract) Meteora menerima instruksi tersebut.
5. Smart contract menambahkan asetmu ke liquidity pool.
6. Kamu menerima bukti kepemilikan posisi LP.

Semua langkah di atas terjadi dalam hitungan detik tanpa campur tangan manusia.

---

# Kesalahan Umum Pemula

❌ Mengira wallet menyimpan koin.

✔ Wallet menyimpan kunci.

---

❌ Mengira blockchain adalah server.

✔ Blockchain adalah jaringan komputer.

---

❌ Mengira Smart Contract adalah AI.

✔ Smart Contract hanyalah program dengan aturan yang telah ditentukan.

---

# Ringkasan

Hari ini kita belajar:

- Blockchain adalah buku besar yang didistribusikan.
- Block saling terhubung menggunakan hash.
- Wallet menyimpan private key, bukan aset.
- Public key boleh dibagikan.
- Private key dan seed phrase harus dijaga.
- Smart Contract adalah program yang menjalankan aturan DeFi.
- DeFi berjalan otomatis karena Smart Contract.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Blockchain | Buku besar terdistribusi |
| Block | Kumpulan transaksi |
| Hash | Sidik jari digital |
| Node | Komputer yang menjalankan blockchain |
| Wallet | Penyimpan kunci kriptografi |
| Public Key | Alamat yang dapat dibagikan |
| Private Key | Kunci untuk mengendalikan aset |
| Seed Phrase | Kata pemulihan wallet |
| Smart Contract | Program yang berjalan di blockchain |

---

# Latihan

## Soal 1

Mengapa wallet sebenarnya tidak menyimpan aset?

---

## Soal 2

Apa fungsi hash dalam blockchain?

---

## Soal 3

Jelaskan hubungan antara blockchain, wallet, dan smart contract.

---

## Soal 4

Mengapa seed phrase jauh lebih penting daripada password akun media sosial?

---

# Preview Chapter Berikutnya

Pada chapter berikutnya kita akan mulai masuk ke dunia pertukaran aset.

Kita akan menjawab pertanyaan:

> Mengapa DEX tidak menggunakan sistem seperti Bursa Efek?

Kita akan membandingkan secara mendalam:

- Order Book
- Market Maker
- AMM

Bab ini akan menjadi jembatan menuju rumus terkenal:

**x × y = k**

yang merupakan fondasi dari hampir semua Automated Market Maker modern.