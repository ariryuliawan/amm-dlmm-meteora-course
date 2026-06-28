---
title: "Chapter 24: Context Engineering: Fondasi AI Agent Modern"
description: "Mendesain sistem konteks agar AI selalu menerima informasi yang tepat, pada waktu yang tepat, dengan jumlah yang tepat."
difficulty: Advanced
reading_time: 180 minutes
prerequisites:
  - Chapter 1–23
version: 1.0
---

# Chapter 24

# Context Engineering

## AI Tidak Membutuhkan Lebih Banyak Data

## AI Membutuhkan Data yang Tepat

> "Context adalah bahan bakar penalaran AI."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Memahami Context Engineering

✅ Mendesain Memory Layer

✅ Mendesain Context Builder

✅ Mengurangi Context Noise

✅ Membangun AI yang konsisten

---

# Pendahuluan

Banyak orang berpikir.

Semakin banyak data.

↓

Semakin pintar AI.

Salah.

AI jauh lebih membutuhkan:

```
Data

yang

Relevan
```

dibanding.

```
Semua Data
```

---

# Analogi

Bayangkan seorang analis.

Apakah ia membaca seluruh laporan perusahaan selama lima tahun

setiap kali menjawab satu pertanyaan?

Tidak.

Ia hanya membuka bagian yang relevan.

AI seharusnya bekerja seperti itu.

---

# Evolusi AI

Tahap awal.

```
Prompt
```

↓

Lalu.

```
Prompt

+

Context
```

↓

Sekarang.

```
Prompt

+

Context

+

Tools

+

Memory
```

Prompt hanyalah salah satu komponen.

---

# Arsitektur

```
User

↓

Intent Detection

↓

Context Builder

↓

Memory

↓

Knowledge

↓

Tools

↓

LLM
```

LLM adalah tahap terakhir.

---

# Apa Itu Context?

Context adalah seluruh informasi

yang diberikan kepada AI

untuk menyelesaikan satu tugas.

Bukan semua data yang kita miliki.

---

# Jenis Context

Saya membaginya menjadi lima kelompok.

```
User

Task

Domain

History

Environment
```

---

# User Context

Contoh.

- Preferensi pengguna.
- Tingkat pengalaman.
- Bahasa.
- Tujuan.

Misalnya.

```
Investor Pemula
```

akan membutuhkan penjelasan berbeda dengan.

```
Developer
```

---

# Task Context

Apa yang sedang diminta?

Contoh.

```
Analisis Pool
```

atau.

```
Bandingkan dua pool.
```

Context harus mengikuti tugas.

---

# Domain Context

Informasi tentang dunia yang sedang dibahas.

Misalnya.

- DLMM
- AMM
- Meteora
- Solana

Tidak perlu memasukkan topik yang tidak relevan.

---

# Historical Context

AI sering perlu mengetahui.

```
Kemarin

↓

Hari ini

↓

Trend
```

Bukan hanya snapshot terbaru.

---

# Environment Context

Misalnya.

```
Waktu

Network

Versi Rule

Versi Feature
```

Kadang keputusan bergantung pada lingkungan sistem.

---

# Context Builder

Ini adalah komponen penting.

Tugasnya.

Mengambil.

```
Data

↓

Filter

↓

Gabungkan

↓

LLM
```

LLM tidak mengambil data sendiri.

---

# Context Budget

LLM memiliki batas konteks.

Jangan mengirim:

```
1000 Snapshot
```

Kalau cukup.

```
Ringkasan

+

10 Snapshot Terakhir
```

Context yang ringkas biasanya lebih efektif.

---

# Context Ranking

Jika terlalu banyak informasi.

Urutkan.

Contoh.

1. Rule terbaru.
2. Score terbaru.
3. Feature terbaru.
4. Snapshot terbaru.
5. Riwayat lama.

Semakin relevan,

semakin tinggi prioritas.

---

# Memory Layer

Memory bukan satu jenis.

Gunakan beberapa lapisan.

```
Working Memory

↓

Session Memory

↓

Long-term Memory

↓

Knowledge Base
```

---

# Working Memory

Informasi yang hanya diperlukan

untuk tugas saat ini.

Misalnya.

```
Pool yang sedang dianalisis.
```

Setelah tugas selesai,

boleh dibuang.

---

# Session Memory

Mengingat percakapan

selama sesi berlangsung.

Misalnya.

```
Tadi pengguna memilih

SOL-USDC
```

---

# Long-Term Memory

Informasi yang berguna

untuk interaksi jangka panjang.

Contoh.

```
Pengguna lebih suka
strategi konservatif.
```

Ini berubah jarang.

---

# Knowledge Base

Berisi pengetahuan umum.

Contoh.

- Dokumentasi DLMM.
- Aturan Rule Engine.
- Definisi metrik.

Knowledge Base bukan memori pengguna.

---

# Context Window

Semakin besar Context Window,

bukan berarti semua harus diisi.

Prinsipnya.

```
Minimal

tetapi

Cukup.
```

---

# Engineer Insight

Masalah terbesar AI modern bukan kekurangan model.

Tetapi kelebihan context.

Semakin banyak context yang tidak relevan,

semakin besar kemungkinan AI kehilangan fokus.

---

# Contoh Context

```json
{
  "task":"Analyze Pool",
  "pool":"SOL-USDC",
  "latestScore":89,
  "decision":"WATCH",
  "topReasons":[
    "Volume meningkat",
    "Fee APR stabil"
  ],
  "ruleVersion":"2.0"
}
```

Perhatikan.

Tidak ada 10.000 baris data.

Hanya informasi penting.

---

# Kesalahan Umum

❌ Mengirim seluruh database ke AI.

✔ Kirim hanya data yang relevan.

---

❌ Tidak membedakan memory.

✔ Gunakan beberapa lapisan memory.

---

❌ Semua informasi memiliki prioritas yang sama.

✔ Gunakan Context Ranking.

---

❌ AI mencari data sendiri.

✔ Gunakan Context Builder.

---

# Ringkasan

Hari ini kita belajar:

✔ Context lebih penting daripada jumlah data.

✔ Bangun Context Builder.

✔ Pisahkan jenis memory.

✔ Terapkan Context Budget.

✔ Gunakan Context Ranking.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Context | Informasi yang diberikan ke AI |
| Context Builder | Komponen penyusun konteks |
| Context Budget | Batas informasi yang dikirim |
| Working Memory | Memori sementara |
| Session Memory | Memori selama sesi |
| Long-Term Memory | Memori jangka panjang |
| Knowledge Base | Basis pengetahuan umum |

---

# Worksheet

Rancang Context Builder untuk AI Liquidity Advisor.

Tentukan:

1. Informasi yang selalu dikirim.
2. Informasi yang hanya dikirim saat diperlukan.
3. Informasi yang tidak boleh dikirim.
4. Prioritas setiap jenis context.
5. Ukuran maksimum context yang akan digunakan.

Buat diagram alur dari permintaan pengguna hingga konteks siap dikirim ke model AI.

---

# AI Insight

Sekarang kita bisa melihat keseluruhan arsitektur AI Agent yang telah kita bangun.

```
Collector
        │
        ▼
Database
        │
        ▼
Analytics Engine
        │
        ▼
Feature Store
        │
        ▼
Scoring Engine
        │
        ▼
Rule Engine
        │
        ▼
Context Builder
        │
        ▼
LLM
        │
        ▼
Telegram / Dashboard
```

Perhatikan perubahan penting dibanding arsitektur AI yang sederhana.

Pada sistem modern, **LLM bukan pusat sistem**.

LLM hanyalah salah satu komponen.

Komponen yang paling menentukan kualitas jawaban justru adalah **Context Builder**, karena di sanalah diputuskan informasi apa yang layak diberikan kepada model.

---

# Preview Chapter Berikutnya

# Chapter 25 — Retrieval-Augmented Generation (RAG)

Context Builder menjawab pertanyaan:

> "Informasi apa yang harus diberikan kepada AI?"

Bab berikutnya akan menjawab pertanyaan berikutnya:

> "Dari mana informasi itu diambil?"

Kita akan mempelajari:

- Arsitektur RAG.
- Perbedaan Database, Knowledge Base, dan Vector Database.
- Chunking dan Metadata.
- Retrieval Pipeline.
- Hybrid Search.
- Grounding agar AI tidak berhalusinasi.

Setelah bab ini, AI Liquidity Advisor akan mampu mengambil pengetahuan yang tepat dari dokumentasi, data historis, maupun hasil analisis internal tanpa harus memasukkan semuanya ke dalam prompt.