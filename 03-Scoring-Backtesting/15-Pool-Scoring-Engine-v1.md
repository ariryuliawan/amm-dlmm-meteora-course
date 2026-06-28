---
title: "Chapter 15: Pool Scoring Engine v1"
description: "Membangun sistem penilaian objektif untuk mengevaluasi pool DLMM."
difficulty: Advanced
reading_time: 120 minutes
prerequisites:
  - Chapter 1–14
version: 1.0
---

# Chapter 15

# Pool Scoring Engine v1

> "Apa yang tidak dapat diukur,
> sulit untuk diperbaiki."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Mendesain sistem scoring

✅ Memberikan bobot pada metrik

✅ Menghasilkan skor pool

✅ Menghasilkan Risk Score

✅ Mendesain dasar AI Recommendation Engine

---

# Pendahuluan

Misalkan ada 150 Pool DLMM.

Apakah kamu akan membuka satu per satu?

Tidak mungkin.

Kita membutuhkan sistem yang mampu mengatakan:

```
Pool A

87

Pool B

74

Pool C

53
```

Lalu kita fokus hanya pada pool terbaik.

---

# Filosofi Scoring

Scoring bukan bertujuan:

"Memprediksi masa depan."

Scoring bertujuan:

"Mengurutkan peluang."

Itu dua hal yang berbeda.

---

# Langkah 1

## Tentukan Faktor

Saya membagi analisis menjadi beberapa kelompok.

```
Aktivitas

Efisiensi

Yield

Risiko

Likuiditas

Keberlanjutan
```

---

# Activity Score

Mengukur:

- Volume 24H
- Konsistensi volume
- Frekuensi transaksi (jika tersedia)

Skala

```
0

↓

100
```

---

Contoh.

```
Volume sangat tinggi

+

stabil

=

95
```

---

# Efficiency Score

Menggunakan

```
Volume

/

TVL
```

Contoh.

```
0,2

↓

20 poin

------

1

↓

60 poin

------

3

↓

90 poin

------

5+

↓

100 poin
```

Ini hanya contoh normalisasi. Dalam implementasi nyata, ambang batas sebaiknya diuji menggunakan data historis.

---

# Yield Quality Score

Mengukur

kualitas APR.

Misalnya.

```
Fee APR

80%

Reward

20%
```

Lebih sehat dibanding.

```
Fee

10%

Reward

90%
```

Karena sebagian besar pendapatan berasal dari aktivitas trading.

---

Contoh Skor

| Fee APR sebagai % dari Total APR | Skor |
|---------------------------------:|-----:|
| >80% | 100 |
| 60–80% | 80 |
| 40–60% | 60 |
| 20–40% | 40 |
| <20% | 20 |

---

# Liquidity Score

Melihat:

- TVL
- Distribusi likuiditas
- Kedalaman pool

Semakin sehat likuiditas,

semakin tinggi skor.

---

# Risk Score

Semakin tinggi skor,

semakin aman.

Contoh sederhana.

Stablecoin

```
90
```

SOL-USDC

```
75
```

MEME-SOL

```
45
```

Angka di atas hanyalah ilustrasi. Penilaian risiko sebaiknya mempertimbangkan volatilitas historis, likuiditas aset, dan faktor lainnya.

---

# Sustainability Score

Pertanyaan.

Apakah kondisi pool

berpotensi bertahan?

Contoh indikator.

- Reward sementara?
- Volume konsisten?
- TVL stabil?
- Aktivitas organik?

---

# Total Score

Sekarang

gabungkan semuanya.

Misalnya.

```
Activity

25%

Efficiency

20%

Yield

20%

Risk

20%

Sustainability

15%
```

Contoh.

```
95

×

0,25

=

23,75
```

Lakukan untuk semua faktor.

Jumlahkan.

---

# Contoh

| Faktor | Skor | Bobot | Nilai |
|---------|------:|------:|------:|
| Activity | 90 | 25% | 22.5 |
| Efficiency | 85 | 20% | 17 |
| Yield | 80 | 20% | 16 |
| Risk | 70 | 20% | 14 |
| Sustainability | 90 | 15% | 13.5 |

```
Total

=

83
```

---

# Interpretasi

| Skor | Interpretasi |
|------:|-------------|
| 90–100 | Sangat Menarik |
| 80–89 | Layak Dipertimbangkan |
| 70–79 | Perlu Analisis Tambahan |
| 60–69 | Berisiko Sedang |
| <60 | Hindari atau Pantau Dulu |

Ini adalah contoh klasifikasi yang bisa kamu modifikasi sesuai strategi.

---

# Engineer Insight

Scoring bukan keputusan.

Scoring adalah

filter.

Keputusan akhir

tetap membutuhkan

analisis manusia

atau AI yang lebih mendalam.

---

# JSON Output

Framework ini mudah diubah

menjadi JSON.

```json
{
  "pool": "SOL-USDC",
  "activityScore": 92,
  "efficiencyScore": 88,
  "yieldQualityScore": 81,
  "riskScore": 74,
  "sustainabilityScore": 90,
  "overallScore": 85
}
```

---

# AI View

Bayangkan

AI membaca

100 Pool.

Kemudian menghasilkan.

```
Top 10

↓

Score

↓

Alasan
```

Contoh.

```
Pool

SOL-USDC

Score

89

Reason

Volume stabil

Fee dominan

TVL sehat

Reward rendah

Risiko sedang
```

AI tidak hanya memberikan angka.

Tetapi juga

penjelasan.

---

# Decision Tree

```
Volume cukup?

↓

Tidak

↓

Skip

↓

Ya

↓

Fee APR sehat?

↓

Tidak

↓

Lihat Reward

↓

Reward dominan?

↓

Ya

↓

Risiko meningkat

↓

Tidak

↓

Hitung Score

↓

Masuk Top Pool
```

---

# Kesalahan Umum

❌ Score tinggi = pasti untung.

✔ Salah.

Score adalah alat bantu.

---

❌ Bobot selalu benar.

✔ Salah.

Bobot dapat berubah sesuai strategi.

---

❌ Semua orang harus memakai rumus yang sama.

✔ Tidak.

Investor konservatif dan agresif mungkin memberi bobot berbeda.

---

# Ringkasan

Hari ini kita belajar:

✔ Mengubah metrik menjadi skor.

✔ Menggabungkan beberapa indikator.

✔ Menghasilkan Overall Score.

✔ Membangun dasar Recommendation Engine.

---

# Worksheet

Ambil lima pool.

Isi tabel berikut.

| Pool | Activity | Efficiency | Yield | Risk | Sustainability | Total |
|------|----------:|-----------:|------:|------:|---------------:|------:|
| A | | | | | | |
| B | | | | | | |
| C | | | | | | |
| D | | | | | | |
| E | | | | | | |

Urutkan hasilnya.

Bandingkan apakah hasil scoring sesuai dengan intuisi awalmu.

Jika berbeda, coba cari tahu metrik mana yang menyebabkan perbedaan tersebut.

---

# AI Insight

Versi pertama Pool Scoring Engine menggunakan pendekatan berbasis aturan (*rule-based*).

Versi berikutnya dapat berkembang menjadi:

- Machine Learning (belajar dari data historis).
- Reinforcement Learning (belajar dari hasil keputusan sebelumnya).
- AI Agent yang menggabungkan data on-chain, harga, berita, dan preferensi pengguna.

Rule-based system bukanlah tahap akhir, tetapi fondasi yang mudah dipahami, diuji, dan diaudit.

---

# Preview Chapter Berikutnya

# Chapter 16 — Backtesting Strategy

Membangun scoring saja belum cukup.

Kita harus mengujinya.

Pada bab berikutnya kita akan mempelajari:

- Apa itu backtesting.
- Mengapa strategi yang terlihat bagus bisa gagal.
- Cara menguji Pool Scoring Engine menggunakan data historis.
- Cara menghitung apakah framework benar-benar memberikan nilai tambah dibanding memilih pool secara acak.

Di sinilah kita mulai berpindah dari **teori** menjadi **evidence-based strategy**.