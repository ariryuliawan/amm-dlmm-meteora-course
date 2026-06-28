---
title: "Chapter 20: Analytics Engine: Mengubah Data Menjadi Insight"
description: "Membangun mesin analitik untuk mengolah snapshot menjadi indikator, tren, dan skor."
difficulty: Advanced
reading_time: 150 minutes
prerequisites:
  - Chapter 1–19
version: 1.0
---

# Chapter 20

# Analytics Engine

## Mengubah Data Menjadi Insight

> "Data menjawab 'apa yang terjadi'.
>
> Analytics menjawab 'apa artinya'."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Mendesain Analytics Engine

✅ Menghitung indikator turunan

✅ Menghasilkan Feature Store

✅ Memisahkan Analytics dan AI

✅ Mendesain pipeline analitik

---

# Pendahuluan

Collector menghasilkan data seperti berikut.

```
08:00

TVL = 10M

Volume = 20M
```

```
08:05

TVL = 10.3M

Volume = 21M
```

```
08:10

TVL = 10.5M

Volume = 22M
```

Bagi AI,

angka tersebut belum memiliki arti.

Analytics Engine mengubahnya menjadi informasi.

---

# Filosofi

Raw Data

↓

Feature

↓

Insight

↓

Decision

Analytics hanya bertanggung jawab sampai Feature dan Insight.

---

# Apa Itu Feature?

Feature adalah nilai baru

yang dihitung

dari data mentah.

Misalnya.

```
Volume/TVL

```

atau

```
Pertumbuhan TVL
```

atau

```
Rata-rata Volume 24 Jam
```

Feature jauh lebih berguna daripada angka mentah.

---

# Contoh

Raw Data.

```
TVL

10M

↓

12M
```

Analytics.

```
Growth

20%
```

AI lebih mudah memahami

20%

daripada membandingkan dua angka besar.

---

# Feature Store

Semua Feature

disimpan

di satu tempat.

Misalnya.

```
Pool

↓

Feature

↓

Score
```

Contoh.

```json
{
  "pool":"SOL-USDC",
  "volumeTVLRatio":2.7,
  "tvlGrowth24h":8.4,
  "volumeGrowth24h":15.2,
  "feeRatio":0.82
}
```

---

# Kelompok Feature

Saya membagi Feature menjadi lima kelompok.

```
Activity

Liquidity

Yield

Risk

Trend
```

---

# Activity Feature

Contoh.

- Volume 24H
- Volume Growth
- Transaction Count
- Active Bin Changes

---

# Liquidity Feature

Contoh.

- TVL
- TVL Growth
- Liquidity Concentration
- Active Liquidity %

---

# Yield Feature

Contoh.

- Fee APR
- Reward APR
- Fee / Total APR
- Dynamic Fee Average

---

# Risk Feature

Contoh.

- Volatilitas harga
- Pergeseran Active Bin
- Konsentrasi likuiditas
- Variasi volume

---

# Trend Feature

Contoh.

- Moving Average 24H
- Moving Average 7D
- Momentum Volume
- Momentum TVL

Analytics Engine mulai melihat pola, bukan hanya angka.

---

# Pipeline

```
Snapshot

↓

Feature Calculation

↓

Validation

↓

Store Feature

↓

Score Engine
```

Perhatikan.

Belum ada AI.

---

# Validation

Misalnya.

```
Volume Growth

=

5000%
```

Apakah masuk akal?

Analytics harus mampu mendeteksi anomali sebelum Feature digunakan.

---

# Feature Versioning

Rumus bisa berubah.

Misalnya.

```
Feature v1

↓

Volume/TVL
```

Kemudian.

```
Feature v2

↓

Volume/TVL

+

Moving Average
```

Jangan menimpa versi lama.

Simpan versi Feature agar hasil lama tetap dapat direproduksi.

---

# Caching

Tidak semua Feature perlu dihitung setiap saat.

Contoh.

```
Moving Average 30 Hari
```

cukup dihitung secara berkala.

Sedangkan.

```
Volume 5 Menit
```

perlu diperbarui lebih sering.

---

# Engineer Insight

Analytics Engine sebaiknya bersifat deterministik.

Artinya:

Input yang sama

↓

menghasilkan

Output yang sama.

Ini penting agar hasil mudah diuji dan diaudit.

---

# Output

Contoh.

```json
{
  "pool":"SOL-USDC",
  "features":{
    "volumeTVLRatio":2.8,
    "feeRatio":0.81,
    "volumeTrend":"UP",
    "tvlTrend":"STABLE",
    "risk":"MEDIUM"
  }
}
```

AI membaca hasil ini,

bukan menghitung ulang.

---

# Kesalahan Umum

❌ AI menghitung semua indikator.

✔ Analytics Engine yang menghitung.

---

❌ Tidak menyimpan Feature.

✔ Feature adalah aset yang dapat digunakan ulang.

---

❌ Mengubah rumus tanpa versi.

✔ Gunakan versioning.

---

❌ Semua Feature dihitung setiap menit.

✔ Sesuaikan frekuensi dengan kebutuhan.

---

# Ringkasan

Hari ini kita belajar:

✔ Analytics Engine mengubah data mentah menjadi Feature.

✔ Feature lebih mudah digunakan AI.

✔ Simpan Feature dalam Feature Store.

✔ Gunakan validation dan versioning.

✔ Pisahkan Analytics dari AI.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Feature | Nilai turunan dari data mentah |
| Feature Store | Tempat menyimpan hasil perhitungan |
| Analytics Engine | Mesin pengolah data |
| Deterministic | Input sama menghasilkan output sama |
| Versioning | Menyimpan evolusi rumus secara terpisah |

---

# Worksheet

Rancang Feature Store milikmu.

Kelompokkan minimal 20 Feature ke dalam kategori:

- Activity
- Liquidity
- Yield
- Risk
- Trend

Untuk setiap Feature, tuliskan:

- Nama
- Rumus
- Frekuensi pembaruan
- Sumber data
- Tujuan penggunaan

---

# AI Insight

Pada tahap ini, AI belum perlu mengetahui bagaimana setiap Feature dihitung.

Yang dibutuhkan AI adalah kontrak data yang stabil, misalnya:

```json
{
  "pool": "...",
  "activityScore": 91,
  "riskScore": 68,
  "trend": "UP",
  "confidence": 0.87
}
```

Dengan kontrak data seperti ini:

- Analytics Team dapat menyempurnakan rumus tanpa mengubah AI.
- AI Team dapat meningkatkan kualitas penjelasan tanpa menyentuh perhitungan.
- Keduanya dapat berkembang secara independen.

---

# Preview Chapter Berikutnya

# Chapter 21 — Rule Engine

Selama ini kita menghasilkan data dan indikator.

Pada bab berikutnya kita akan membangun **Rule Engine**, yaitu komponen yang mengubah Feature menjadi keputusan operasional.

Kita akan membahas:

- Rule-based Decision.
- Threshold dan kondisi.
- Prioritas aturan.
- Conflict Resolution.
- Explainable Decision.

Setelah bab ini, sistem akan mampu menghasilkan rekomendasi seperti:

- **Masuk ke pool.**
- **Pantau dulu.**
- **Rebalance posisi.**
- **Keluar dari pool.**

...beserta alasan yang dapat dijelaskan kepada pengguna.
