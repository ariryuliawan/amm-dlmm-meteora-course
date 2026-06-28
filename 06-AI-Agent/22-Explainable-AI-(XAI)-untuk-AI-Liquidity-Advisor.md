---
title: "Chapter 22: Explainable AI (XAI) untuk AI Liquidity Advisor"
description: "Merancang AI yang tidak hanya memberikan rekomendasi, tetapi juga mampu menjelaskan alasan, bukti, dan tingkat keyakinannya."
difficulty: Advanced
reading_time: 150 minutes
prerequisites:
  - Chapter 1–21
version: 1.0
---

# Chapter 22

# Explainable AI (XAI)

## AI yang Tidak Hanya Menjawab, Tetapi Menjelaskan

> "Rekomendasi tanpa alasan adalah opini.
>
> Rekomendasi dengan bukti adalah analisis."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Mendesain AI yang explainable

✅ Memisahkan fakta dan opini

✅ Menampilkan alasan di balik rekomendasi

✅ Mendesain Confidence Score

✅ Membuat AI yang dapat diaudit

---

# Pendahuluan

Bayangkan dua AI.

AI pertama berkata.

```
Masuk ke Pool SOL-USDC
```

AI kedua berkata.

```
Saya merekomendasikan
SOL-USDC

karena:

Volume naik 18%

Fee APR stabil

Reward hanya 12%

Risk Score 82

Trend naik selama 5 hari
```

Mana yang lebih kamu percaya?

Hampir semua orang akan memilih AI kedua.

---

# Prinsip XAI

Setiap rekomendasi harus memiliki:

```
Decision

↓

Evidence

↓

Reason

↓

Confidence
```

Jangan pernah hanya memberikan keputusan.

---

# Evidence

Evidence adalah fakta.

Contoh.

```
Volume

24M
```

```
TVL

8M
```

```
Fee APR

28%
```

Evidence berasal dari data.

Bukan interpretasi.

---

# Reason

Reason adalah hubungan antar fakta.

Misalnya.

```
Volume tinggi

dibanding

TVL
```

atau.

```
Reward kecil

tetapi

Fee tinggi
```

Reason adalah hasil analisis.

---

# Decision

Decision adalah kesimpulan.

Misalnya.

```
WATCH
```

atau.

```
HIGH PRIORITY
```

Decision tidak boleh muncul tanpa Reason.

---

# Confidence

Confidence bukan berarti:

```
AI yakin akan profit.
```

Itu keliru.

Confidence berarti:

> Seberapa yakin sistem bahwa **data dan aturan yang digunakan mendukung rekomendasi tersebut**.

Contoh.

```
Confidence

87%
```

Artinya.

Data yang tersedia cukup konsisten dengan Rule Engine.

Bukan jaminan masa depan.

---

# Struktur Penjelasan

Saya menyarankan format tetap.

```
Apa

↓

Mengapa

↓

Bukti

↓

Risiko

↓

Yang perlu dipantau
```

---

# Contoh

## Apa

```
WATCH
```

---

## Mengapa

```
Activity tinggi

Trend naik

Yield sehat
```

---

## Bukti

```
Volume

+15%

TVL

+4%

Fee APR

27%
```

---

## Risiko

```
Active Bin
sering bergeser
```

---

## Pantau

```
Volume besok

Reward Program

Perubahan TVL
```

---

# Confidence Score

Contoh sederhana.

| Faktor | Nilai |
|---------|------:|
| Data Lengkap | 25 |
| Rule Konsisten | 20 |
| Trend Stabil | 25 |
| Tidak Ada Anomali | 15 |
| Sumber Data Terverifikasi | 15 |

```
Total

100
```

Semakin tinggi nilainya,

semakin tinggi confidence.

Ini adalah contoh kerangka penilaian, bukan standar baku.

---

# Jangan Menyembunyikan Ketidakpastian

AI boleh berkata.

```
Data belum cukup.

Perlu observasi
24 jam lagi.
```

Jawaban seperti ini lebih baik daripada memberikan rekomendasi yang terlalu percaya diri.

---

# Explainability JSON

```json
{
  "decision":"WATCH",
  "confidence":0.84,
  "reason":[
    "Activity meningkat",
    "Fee APR stabil"
  ],
  "evidence":{
    "volumeGrowth":"18%",
    "tvlGrowth":"5%"
  },
  "risk":[
    "Volatilitas aset meningkat"
  ],
  "monitor":[
    "Reward APR",
    "Perubahan Active Bin"
  ]
}
```

---

# AI Prompt

AI tidak menerima data mentah.

AI menerima.

```
Decision

Reason

Evidence

Risk

Confidence
```

Lalu AI menyusun narasi.

---

# Engineer Insight

Semakin sedikit AI menghitung.

Semakin mudah AI dijelaskan.

Biarkan AI fokus pada komunikasi.

Perhitungan tetap berada di Analytics dan Rule Engine.

---

# Kesalahan Umum

❌ Confidence = peluang profit.

✔ Tidak.

Confidence = tingkat keyakinan terhadap analisis berdasarkan data yang tersedia.

---

❌ AI menjelaskan sesuatu yang tidak didukung data.

✔ Semua penjelasan harus dapat ditelusuri ke evidence.

---

❌ Menghilangkan risiko dari jawaban.

✔ Rekomendasi harus selalu menyebutkan risiko utama.

---

# Ringkasan

Hari ini kita belajar:

✔ Pisahkan fakta, analisis, dan keputusan.

✔ Gunakan struktur penjelasan yang konsisten.

✔ Confidence bukan prediksi masa depan.

✔ Semua rekomendasi harus memiliki evidence.

✔ AI harus jujur ketika data belum cukup.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Explainable AI | AI yang dapat menjelaskan alasannya |
| Evidence | Fakta yang mendukung analisis |
| Reason | Penalaran berdasarkan fakta |
| Confidence | Tingkat keyakinan terhadap analisis |
| Transparency | Keterbukaan proses pengambilan keputusan |

---

# Worksheet

Ambil satu pool DLMM.

Buat laporan dengan format berikut:

## Decision

...

## Confidence

...

## Evidence

- ...
- ...
- ...

## Reason

- ...
- ...
- ...

## Risk

- ...
- ...
- ...

## Yang Perlu Dipantau

- ...
- ...
- ...

Pastikan setiap alasan memiliki evidence yang mendukung.

---

# AI Insight

Pada titik ini arsitektur kita sudah lengkap.

```
Collector

↓

Database

↓

Analytics

↓

Feature Store

↓

Scoring Engine

↓

Rule Engine

↓

Explainable AI

↓

Telegram / Dashboard
```

Perhatikan perubahan besar dibanding banyak proyek AI.

AI **tidak pernah menjadi sumber kebenaran**.

AI adalah **penerjemah**.

Semua fakta berasal dari data.

Semua keputusan berasal dari Rule Engine.

AI bertugas mengubah keputusan tersebut menjadi penjelasan yang mudah dipahami oleh manusia.

Pendekatan ini membuat sistem lebih mudah diaudit, diuji, dan dikembangkan.

---

# Preview Chapter Berikutnya

# Chapter 23 — Multi-Agent Collaboration

Selama ini sistem kita terlihat seperti satu aplikasi.

Padahal dalam implementasi nyata, jauh lebih efektif jika setiap komponen dijalankan oleh agent yang berbeda.

Pada bab berikutnya kita akan membangun arsitektur multi-agent yang terdiri dari:

- **Collector Agent**
- **Analytics Agent**
- **Scoring Agent**
- **Rule Agent**
- **Explainable AI Agent**
- **Notification Agent**

Kita juga akan membahas bagaimana agent-agent tersebut saling bertukar konteks tanpa saling bergantung secara langsung, sehingga sistem tetap modular dan mudah dikembangkan.