---
title: "Chapter 7: Impermanent Loss (IL)"
description: "Mengapa Liquidity Provider bisa memperoleh fee tetapi tetap kalah dibanding hanya memegang aset."
difficulty: Intermediate
reading_time: 90 minutes
prerequisites:
  - Chapter 1–6
version: 1.0
---

# Chapter 7

# Impermanent Loss (IL)

> "Impermanent Loss bukan berarti kamu kehilangan uang.
>
> IL adalah biaya kesempatan (opportunity cost) karena asetmu bekerja di dalam pool."

---

# Learning Objectives

Setelah menyelesaikan chapter ini kamu mampu:

✅ Menjelaskan apa itu Impermanent Loss

✅ Menjelaskan mengapa IL terjadi

✅ Menghitung IL secara sederhana

✅ Membedakan kerugian riil dan IL

✅ Memahami hubungan Fee vs IL

---

# Pendahuluan

Bayangkan.

Hari ini kamu memiliki

```
1 SOL

+

100 USDC
```

Harga SOL

```
100 USDC
```

Total asetmu

```
200 USDC
```

Kamu berpikir.

> "Daripada menganggur,
> lebih baik saya masukkan ke Liquidity Pool."

Keputusan bagus.

Tetapi...

Beberapa hari kemudian.

SOL naik menjadi

```
200 USDC
```

Kamu senang.

Namun ketika menarik dana dari pool,

ternyata jumlah SOL milikmu berkurang.

Mengapa?

Apakah ada yang mencuri?

Tidak.

Inilah Impermanent Loss.

---

# Apa Itu Impermanent Loss?

Definisi sederhana.

> Impermanent Loss adalah selisih nilai antara:

```
Menyimpan aset

(HODL)

vs

Menjadi Liquidity Provider
```

Perhatikan.

Bukan berarti uangmu hilang.

Yang hilang adalah

potensi keuntungan

dibanding jika kamu hanya menyimpan aset.

---

# Analogi Toko Emas

Bayangkan kamu memiliki

10 batang emas.

Kamu membuka toko.

Setiap hari ada orang membeli emas.

Semakin mahal harga emas,

semakin banyak emasmu terjual.

Ketika harga emas naik dua kali lipat,

stok emasmu tinggal sedikit.

Apakah tokomu rugi?

Tidak.

Tetapi...

Kalau saja kamu tidak menjual emas tadi,

nilai kekayaanmu sekarang akan lebih tinggi.

Itulah konsep dasar IL.

---

# Mari Kita Simulasikan

Awal.

```
1 SOL

100 USDC
```

Harga SOL

```
100
```

Total aset

```
200
```

Masuk ke pool.

---

# Harga Naik

Beberapa hari kemudian.

SOL menjadi

```
200
```

Kalau kamu hanya HOLD

maka asetmu menjadi

```
1 SOL

=

200

+

100 USDC

=

300 USDC
```

---

# Tetapi Di Dalam Pool

AMM harus menjaga keseimbangan.

Karena SOL menjadi lebih mahal,

pool secara otomatis

menjual sebagian SOL milikmu

kepada trader.

Saat keluar dari pool,

misalnya kamu memiliki

```
0,707 SOL

+

141,4 USDC
```

Nilainya sekitar:

```
0,707 × 200

=

141,4

+

141,4

=

282,8 USDC
```

---

# Bandingkan

HOLD

```
300
```

LP

```
282,8
```

Selisih

```
17,2 USDC
```

Inilah

Impermanent Loss.

---

# Engineer Insight

Tidak ada token yang hilang.

Tidak ada biaya tersembunyi.

Yang berubah hanyalah komposisi aset.

Kamu memiliki

lebih sedikit SOL

dan

lebih banyak USDC.

---

# Mengapa Pool Menjual SOL?

Karena trader membeli SOL.

Ingat Chapter 4.

AMM selalu menjaga

```
x × y = k
```

Saat SOL keluar,

USDC masuk.

Rasio berubah.

Harga berubah.

Komposisi aset LP ikut berubah.

---

# Kenapa Disebut "Impermanent"?

Karena

IL belum menjadi permanen

selama kamu

belum menarik dana.

Misalnya.

Harga SOL naik.

↓

IL muncul.

↓

Beberapa minggu kemudian.

Harga SOL kembali

ke harga awal.

↓

IL menghilang.

Karena rasio aset kembali mendekati kondisi awal.

---

# Kapan IL Menjadi Permanen?

Saat kamu menarik likuiditas.

Begitu keluar dari pool,

komposisi asetmu "dikunci".

Jika saat itu nilai LP lebih rendah dibanding HODL,

selisih tersebut menjadi hasil akhir yang benar-benar kamu terima.

---

# Semakin Besar Perubahan Harga...

Semakin besar IL.

Contoh ilustratif.

| Perubahan Harga | IL (≈) |
|----------------:|-------:|
| 1,25× | 0,6% |
| 1,5× | 2,0% |
| 2× | 5,7% |
| 3× | 13,4% |
| 5× | 25,5% |

> Nilai di atas berlaku untuk model Constant Product AMM klasik dan hanya sebagai ilustrasi.

---

# Apakah IL Selalu Buruk?

Tidak.

Karena LP juga memperoleh

```
Trading Fee
```

Misalnya.

IL

```
-5%
```

Tetapi Fee

```
+12%
```

Maka

hasil akhirnya tetap positif.

---

# Rumus Cara Berpikir LP Profesional

LP profesional hampir tidak pernah bertanya:

```
APR berapa?
```

Mereka bertanya:

```
Fee

>

IL ?

```

Jika jawabannya

YA

↓

masuk.

Jika TIDAK

↓

cari pool lain.

---

# Dua Skenario

## Pool A

Fee

```
20%
```

IL

```
5%
```

Profit bersih

```
15%
```

---

## Pool B

Fee

```
15%
```

IL

```
40%
```

Profit bersih

```
-25%
```

APR tinggi tidak otomatis berarti menguntungkan.

---

# IL Hampir Nol

Pool Stablecoin.

Misalnya.

```
USDC

USDT
```

Kedua aset bergerak hampir sama.

Perubahan harga kecil.

IL juga kecil.

Karena itu banyak LP konservatif memilih pool stablecoin.

---

# IL Sangat Besar

Misalnya.

```
BONK

SOL
```

Jika BONK naik 20× dalam waktu singkat,

IL bisa jauh lebih besar daripada fee yang diperoleh.

Inilah mengapa pair yang sangat volatil membutuhkan analisis lebih dalam.

---

# Kesalahan Umum

❌ IL berarti rugi mutlak.

✔ Tidak.

IL adalah perbandingan terhadap strategi HODL.

---

❌ Selama menjadi LP pasti rugi saat harga naik.

✔ Tidak selalu.

Fee bisa mengimbangi atau bahkan melebihi IL.

---

❌ Stablecoin tidak punya risiko.

✔ Tetap ada risiko lain, seperti kegagalan protokol, smart contract, atau kehilangan patokan harga (depeg).

---

# Ringkasan

Hari ini kita belajar:

✔ IL terjadi karena perubahan komposisi aset di dalam pool.

✔ IL bukan kehilangan token.

✔ IL adalah selisih dibanding strategi HODL.

✔ IL membesar ketika harga bergerak semakin jauh.

✔ Fee dapat mengimbangi IL.

✔ LP profesional menganalisis Fee vs IL.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| HODL | Menyimpan aset tanpa menjadi LP |
| Impermanent Loss | Selisih nilai LP dibanding HODL |
| Opportunity Cost | Biaya kesempatan |
| Rebalancing | Perubahan komposisi aset akibat aktivitas pasar |

---

# Worksheet

## Simulasi 1

Modal awal

```
1 SOL

100 USDC
```

Hitung.

Jika harga SOL menjadi:

- 120
- 150
- 200
- 300

Tuliskan:

- Nilai HODL
- Nilai LP (gunakan data simulasi atau kalkulator untuk latihan)
- Selisih (IL)
- Estimasi fee
- Profit bersih

---

## Simulasi 2

Pilih satu pool nyata di Meteora.

Catat:

- TVL
- Volume 24 jam
- Fee APR

Lalu jawab:

> Berapa kira-kira IL yang masih dapat diterima agar posisi ini tetap menguntungkan?

Tidak perlu jawaban tepat. Fokus pada cara berpikir.

---

# LP Insight

Mulai hari ini, ubah cara berpikirmu.

Jangan lagi bertanya:

> "APR pool ini berapa?"

Tetapi bertanya:

> "Jika harga bergerak 2× atau turun 50%, apakah fee yang saya peroleh masih cukup untuk mengimbangi perubahan komposisi aset?"

Pertanyaan kedua jauh lebih dekat dengan cara berpikir LP profesional.

---

# Preview Chapter Berikutnya

Chapter berikutnya akan membahas:

# Concentrated Liquidity

Di sinilah revolusi besar berikutnya dimulai.

Kita akan melihat mengapa AMM klasik dianggap boros modal, lalu mempelajari bagaimana Uniswap V3 memperkenalkan konsep **rentang harga (price range)** sebelum akhirnya kita masuk ke **DLMM Meteora**.