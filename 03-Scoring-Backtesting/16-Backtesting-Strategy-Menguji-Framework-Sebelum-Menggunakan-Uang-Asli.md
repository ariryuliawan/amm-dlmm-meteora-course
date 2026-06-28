---
title: "Chapter 16: Backtesting Strategy: Menguji Framework Sebelum Menggunakan Uang Asli"
description: "Belajar menguji Pool Scoring Engine menggunakan data historis agar keputusan tidak hanya berdasarkan asumsi."
difficulty: Advanced
reading_time: 120 minutes
prerequisites:
  - Chapter 1–15
version: 1.0
---

# Chapter 16

# Backtesting Strategy

## Menguji Strategi Sebelum Menggunakan Uang Asli

> "Backtesting tidak membuktikan bahwa strategi akan selalu berhasil.
>
> Tetapi backtesting dapat menunjukkan apakah strategi memiliki dasar yang layak."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Memahami konsep Backtesting

✅ Mendesain eksperimen yang adil

✅ Menghindari bias umum dalam pengujian

✅ Mengukur kualitas Pool Scoring Engine

---

# Pendahuluan

Bayangkan kamu membuat AI yang memilih pool terbaik.

Pertanyaannya:

Apakah AI tersebut benar-benar lebih baik daripada memilih secara acak?

Kalau tidak diuji,

kita tidak akan pernah tahu.

Di sinilah Backtesting digunakan.

---

# Apa Itu Backtesting?

Backtesting adalah proses menjalankan strategi menggunakan data masa lalu.

Contoh sederhana.

Misalnya kita memiliki data:

```
1 Januari

↓

2 Januari

↓

3 Januari

↓

...

↓

30 Juni
```

Setiap hari kita berpura-pura berada pada hari tersebut.

AI hanya boleh menggunakan informasi yang tersedia sampai hari itu, lalu membuat keputusan.

Kita kemudian melihat apa yang terjadi setelahnya.

---

# Analogi Ujian

Bayangkan seorang siswa berkata:

> "Saya pasti mendapat nilai 100."

Guru menjawab:

> "Kerjakan dulu soal ujiannya."

Backtesting adalah ujian untuk strategi.

---

# Data yang Dibutuhkan

Idealnya kita memiliki:

- TVL harian
- Volume harian
- Fee APR
- Reward APR
- Harga token
- Active Bin
- Bin Step
- Dynamic Fee (jika tersedia)
- Timestamp

Semakin lengkap data, semakin baik evaluasi yang bisa dilakukan.

---

# Langkah Backtesting

## Langkah 1

Hitung Score.

Misalnya.

```
Pool A

88

Pool B

75

Pool C

64
```

---

## Langkah 2

Pilih Top Pool.

```
Top 5
```

---

## Langkah 3

Catat hasil.

Misalnya selama tujuh hari.

---

## Langkah 4

Bandingkan.

Apakah Top Pool

benar-benar menghasilkan fee lebih baik?

Apakah risikonya sesuai dengan yang diperkirakan?

---

# Jangan Menggunakan Data Masa Depan

Kesalahan paling umum adalah:

```
Melihat data bulan Juni

↓

Menggunakan data Juli

↓

Membuat keputusan untuk bulan Juni
```

Ini disebut **look-ahead bias**.

Dalam dunia nyata, informasi masa depan belum tersedia.

---

# Contoh yang Benar

Tanggal:

```
10 Mei
```

AI hanya boleh melihat:

```
≤ 10 Mei
```

Lalu memutuskan.

Hasil dievaluasi setelah tanggal tersebut berlalu.

---

# Metrik Evaluasi

Selain profit, ukur juga:

- Stabilitas hasil
- Frekuensi pergantian pool
- Drawdown
- Konsistensi rekomendasi

Dengan begitu kita tidak hanya mengejar hasil tinggi, tetapi juga kualitas strategi.

---

# Win Rate

Misalnya.

100 rekomendasi.

```
70 berhasil

30 kurang berhasil
```

Win Rate

```
70%
```

Namun Win Rate saja tidak cukup.

---

# Average Return

Contoh.

```
Rata-rata

3%
```

Per minggu.

Ini memberi gambaran hasil rata-rata setiap keputusan.

---

# Maximum Drawdown

Misalnya.

Modal naik.

```
100

↓

120

↓

118

↓

90

↓

130
```

Penurunan terbesar dari puncak ke titik terendah disebut **Maximum Drawdown**.

Strategi dengan hasil tinggi tetapi drawdown yang sangat besar mungkin tidak cocok untuk semua orang.

---

# Engineer Insight

Strategi yang menghasilkan 25% per tahun dengan drawdown kecil bisa lebih menarik daripada strategi 40% per tahun dengan drawdown ekstrem.

Kesesuaian bergantung pada toleransi risiko.

---

# Bandingkan dengan Baseline

Selalu gunakan pembanding.

Contoh:

1. Pilih pool secara acak.
2. Pilih berdasarkan APR tertinggi.
3. Pilih berdasarkan Pool Scoring Engine.

Jika framework tidak mengungguli pembanding secara konsisten, berarti masih perlu diperbaiki.

---

# Dokumentasikan Hasil

Simpan setiap eksperimen.

Contoh.

| Tanggal | Pool | Score | Keputusan | Hasil |
|----------|------|------:|----------|------:|
| 1 Mei | SOL-USDC | 89 | Masuk | Positif |
| 2 Mei | BONK-SOL | 64 | Lewati | - |
| 3 Mei | JUP-USDC | 85 | Masuk | Positif |

Dengan dokumentasi, kita bisa mengevaluasi pola keberhasilan dan kegagalan.

---

# Kesalahan Umum

❌ Menguji hanya satu minggu.

✔ Gunakan periode yang cukup panjang dan mencakup berbagai kondisi pasar.

---

❌ Mengubah aturan setiap kali hasil buruk.

✔ Tetapkan aturan terlebih dahulu, lalu uji secara konsisten.

---

❌ Menghapus hasil yang tidak sesuai harapan.

✔ Semua hasil harus dicatat agar evaluasi tetap objektif.

---

# Ringkasan

Hari ini kita belajar:

✔ Backtesting menguji strategi menggunakan data historis.

✔ Hindari look-ahead bias.

✔ Bandingkan dengan strategi sederhana sebagai pembanding.

✔ Ukur lebih dari sekadar profit.

✔ Dokumentasikan seluruh hasil pengujian.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Backtesting | Menguji strategi menggunakan data historis |
| Baseline | Strategi pembanding |
| Look-ahead Bias | Menggunakan informasi dari masa depan |
| Win Rate | Persentase keputusan yang berhasil |
| Maximum Drawdown | Penurunan terbesar dari puncak modal |

---

# Worksheet

Rancang eksperimen sederhana.

Periode:

```
30 Hari
```

Bandingkan tiga pendekatan:

- Memilih APR tertinggi.
- Memilih secara acak.
- Menggunakan Pool Scoring Engine.

Catat:

- Jumlah keputusan.
- Rata-rata hasil.
- Drawdown.
- Konsistensi.

Tuliskan kesimpulanmu.

---

# AI Insight

Backtesting adalah "laboratorium" bagi AI.

Sebelum AI diberi wewenang memberikan rekomendasi, ia harus mampu membuktikan bahwa metodenya:

- lebih konsisten,
- dapat dijelaskan,
- dan memberikan hasil yang lebih baik dibanding pendekatan sederhana.

Transparansi ini penting agar pengguna memahami alasan di balik rekomendasi AI, bukan hanya menerima sebuah angka.

---

# Preview Chapter Berikutnya

# Chapter 17 — Membangun Data Pipeline

Pool Scoring Engine memerlukan data yang terus diperbarui.

Pada bab berikutnya kita akan membahas:

- Dari mana data diambil.
- Bagaimana mengumpulkannya secara otomatis.
- Bagaimana menyimpan riwayat data.
- Bagaimana menyiapkan fondasi untuk dashboard dan AI Agent.

Di sinilah kita mulai membangun sistem analisis DLMM yang berjalan secara berkelanjutan, bukan hanya analisis manual.