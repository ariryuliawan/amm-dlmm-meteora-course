---
title: "Chapter 17: Data Pipeline: Membangun Pondasi AI Pool Analyzer"
description: "Merancang arsitektur pengumpulan data DLMM agar AI dapat melakukan analisis yang konsisten dan dapat diaudit."
difficulty: Advanced
reading_time: 120 minutes
prerequisites:
  - Chapter 1–16
version: 1.0
---

# Chapter 17: Data Pipeline

## AI Tidak Boleh Bergantung pada Dashboard

> "Dashboard dibuat untuk manusia.
>
> AI membutuhkan data yang terstruktur."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Memahami arsitektur Data Pipeline

✅ Mendesain Data Warehouse DLMM

✅ Memisahkan Raw Data dan Processed Data

✅ Mendesain sistem yang siap digunakan AI

---

# Pendahuluan

Banyak orang berpikir AI bekerja seperti manusia.

Membuka website.

Melihat dashboard.

Membaca angka.

Salah.

AI jauh lebih baik bekerja dengan data yang sudah terstruktur.

Misalnya.

```
Pool

↓

JSON

↓

Database

↓

AI
```

Bukan.

```
Website

↓

Screenshot

↓

AI
```

---

# Analogi

Bayangkan seorang analis.

Setiap pagi dia membuka dashboard.

Lalu menulis Excel.

Setelah itu baru membuat laporan.

AI seharusnya langsung menerima

Excel tersebut.

Bukan melihat dashboard.

---

# Arsitektur

```
Meteora API

↓

Collector

↓

Raw Database

↓

Processor

↓

Analytics Database

↓

Scoring Engine

↓

AI Agent

↓

Telegram
```

Setiap komponen memiliki tugas yang berbeda.

---

# Layer 1

## Data Source

Contoh.

```
Meteora

DEX Screener

CoinGecko

Birdeye

Solana RPC
```

Semakin banyak sumber,

semakin mudah melakukan validasi silang (*cross-check*) terhadap data.

---

# Layer 2

## Collector

Collector bertugas.

```
Mengambil data.

Tidak menganalisis.
```

Contoh.

Setiap

```
5 menit
```

Collector mengambil.

```
TVL

Volume

APR

Bin

Fee

Price
```

Kemudian menyimpannya.

---

# Mengapa Raw Data Penting?

Karena kita mungkin salah membuat rumus.

Kalau hanya menyimpan hasil akhirnya,

kita tidak bisa menghitung ulang.

Raw Data harus selalu disimpan.

---

# Layer 3

## Raw Database

Semua data disimpan apa adanya.

Misalnya.

```json
{
  "timestamp":"2026-06-27T08:00:00Z",
  "pool":"SOL-USDC",
  "volume24h":18000000,
  "tvl":9200000,
  "feeAPR":26.3
}
```

Jangan diubah.

---

# Layer 4

## Processor

Processor mulai bekerja.

Menghasilkan.

```
Volume/TVL

↓

Trend

↓

Moving Average

↓

Growth

↓

Score
```

Di sinilah rumus-rumus kita mulai digunakan.

---

# Layer 5

## Analytics Database

Database ini tidak lagi menyimpan data mentah.

Tetapi hasil analisis.

Misalnya.

```json
{
  "pool":"SOL-USDC",
  "activityScore":91,
  "riskScore":74,
  "overallScore":86
}
```

---

# Layer 6

## AI Agent

AI tidak lagi menghitung.

AI membaca hasil.

Kemudian menjelaskan.

Misalnya.

> **Q:** Mengapa SOL-USDC direkomendasikan?

AI menjawab:

> **A:** Volume naik, TVL stabil, Fee dominan, Reward rendah, Score 86.

AI fokus pada penjelasan dan rekomendasi.

---

# Mengapa Dipisah?

Kesalahan umum.

```
AI

↓

Mengambil API

↓

Menghitung

↓

Menyimpan

↓

Menjelaskan
```

Semuanya dilakukan AI.

Ini sulit dipelihara.

Lebih baik:

```
Collector

↓

Processor

↓

Database

↓

AI
```

Setiap bagian memiliki tanggung jawab yang jelas.

---

# Engineer Insight

Prinsip ini dikenal sebagai **Separation of Concerns**.

Dengan pemisahan tugas:

- Collector mudah diperbaiki jika API berubah.
- Processor dapat diuji secara terpisah.
- AI dapat diganti modelnya tanpa mengubah pipeline data.

---

# Contoh Struktur Database

## Tabel Pool

| Kolom | Deskripsi |
|--------|-----------|
| pool_id | ID Pool |
| token_a | Token pertama |
| token_b | Token kedua |
| bin_step | Konfigurasi Bin Step |
| created_at | Waktu pool dibuat |

---

## Tabel Snapshot

| Kolom | Deskripsi |
|--------|-----------|
| timestamp | Waktu pengambilan data |
| tvl | Total Value Locked |
| volume24h | Volume 24 jam |
| feeAPR | Fee APR |
| rewardAPR | Reward APR |
| active_bin | Active Bin |

---

## Tabel Score

| Kolom | Deskripsi |
|--------|-----------|
| timestamp | Waktu perhitungan |
| activity_score | Skor aktivitas |
| risk_score | Skor risiko |
| yield_score | Skor kualitas hasil |
| overall_score | Skor akhir |

---

# Workflow

```
Cron

↓

Fetch API

↓

Save Raw

↓

Process

↓

Score

↓

AI Summary

↓

Telegram
```

Ini adalah alur dasar yang dapat dikembangkan sesuai kebutuhan.

---

# Kesalahan Umum

❌ AI mengambil data langsung dari dashboard.

✔ Lebih baik AI membaca data yang sudah diproses.

---

❌ Tidak menyimpan Raw Data.

✔ Simpan agar perhitungan dapat diulang dan diaudit.

---

❌ Menggabungkan semua logika ke AI.

✔ Pisahkan pengumpulan data, pemrosesan, dan penjelasan.

---

# Ringkasan

Hari ini kita belajar:

✔ Dashboard bukan sumber data utama untuk AI.

✔ Bangun pipeline yang terdiri dari beberapa lapisan.

✔ Simpan Raw Data.

✔ Pisahkan Processor dan AI.

✔ AI sebaiknya menjelaskan hasil, bukan menjadi satu-satunya tempat semua logika berada.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Data Pipeline | Alur pengumpulan dan pemrosesan data |
| Raw Data | Data mentah tanpa modifikasi |
| Processed Data | Data yang telah diolah |
| Data Warehouse | Tempat penyimpanan data untuk analisis |
| Separation of Concerns | Memisahkan tanggung jawab tiap komponen sistem |

---

# Worksheet

Rancang arsitektur AI Pool Analyzer milikmu.

Tentukan:

1. Sumber data yang akan digunakan.
2. Interval pengambilan data (misalnya setiap 5 atau 15 menit).
3. Struktur tabel untuk Raw Data.
4. Struktur tabel untuk hasil analisis.
5. Informasi apa saja yang akan dikirim ke Telegram setiap hari.

Buat diagram sederhana yang menunjukkan aliran data dari sumber hingga AI.

---

# AI Insight

Karena kita pernah membahas ekosistem agent seperti **Aspro**, **Luna**, dan **Hermes**, arsitektur ini sangat cocok diterapkan dengan pembagian peran:

- **Hermes** → Collector (mengambil data dari API).
- **Processor Service** → Menghitung indikator, skor, dan tren.
- **Luna** → Menganalisis hasil, membuat ringkasan, dan menjawab pertanyaan pengguna.
- **Aspro** → Menggabungkan konteks bisnis, target, dan rekomendasi lintas sistem.

Dengan pembagian seperti ini, setiap agent memiliki tanggung jawab yang jelas dan lebih mudah dikembangkan secara mandiri.

---

# Preview Chapter Berikutnya

## Chapter 18 — Mendesain Database DLMM

Pada bab berikutnya kita akan merancang **database production-ready**.

Kita akan membahas:

- Skema relasional yang efisien.
- Strategi penyimpanan data time-series.
- Indeks yang penting untuk query cepat.
- Riwayat snapshot dan retensi data.
- Desain yang siap menangani ribuan pool dan jutaan snapshot.

Setelah bab ini, kita akan memiliki fondasi backend yang kuat untuk dashboard, API internal, dan AI Agent.