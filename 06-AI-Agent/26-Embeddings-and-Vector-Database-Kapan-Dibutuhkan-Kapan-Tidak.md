---
title: "Chapter 26: Embeddings & Vector Database: Kapan Dibutuhkan, Kapan Tidak"
description: "Memahami embedding, vector database, semantic search, dan kapan teknologi tersebut benar-benar memberikan manfaat."
difficulty: Advanced
reading_time: 190 minutes
prerequisites:
  - Chapter 1–25
version: 1.0
---

# Chapter 26

# Embeddings & Vector Database

## Bukan Semua Masalah Harus Diselesaikan dengan Vector Search

> "Gunakan teknologi karena sesuai kebutuhan, bukan karena sedang populer."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Memahami embedding

✅ Memahami vector database

✅ Memahami semantic search

✅ Menentukan kapan vector search diperlukan

✅ Mendesain Hybrid Retrieval

---

# Pendahuluan

Bayangkan tiga pertanyaan.

```
Apa itu DLMM?
```

```
Mengapa Pool A direkomendasikan?
```

```
Cari semua Rule versi 2.
```

Apakah ketiganya memerlukan Vector Database?

Tidak.

Masing-masing memiliki karakteristik pencarian yang berbeda.

---

# Evolusi Pencarian

Tahap pertama.

```
Keyword Search
```

↓

Tahap kedua.

```
Metadata Search
```

↓

Tahap ketiga.

```
Semantic Search
```

Tidak ada yang sepenuhnya menggantikan yang lain.

---

# Keyword Search

Misalnya.

```
DLMM
```

↓

Dokumen yang mengandung kata DLMM.

Cepat.

Sederhana.

Akurat untuk istilah yang spesifik.

---

# Metadata Search

Misalnya.

```
Rule

Version = 2

Type = Risk
```

Tidak perlu embedding.

Database relasional sudah sangat baik untuk kebutuhan ini.

---

# Semantic Search

Misalnya.

Pengguna bertanya.

```
Mengapa pool ini
lebih stabil?
```

Padahal dokumentasi menggunakan kata.

```
Volatilitas rendah.
```

Tidak ada kata yang sama.

Tetapi maknanya berdekatan.

Di sinilah semantic search berguna.

---

# Apa Itu Embedding?

Embedding adalah representasi numerik dari makna suatu teks.

Contoh sederhana.

```
"APR tinggi"

↓

[0.13, -0.42, ...]
```

Model embedding mengubah teks menjadi vektor sehingga dua kalimat yang mirip secara makna akan memiliki posisi yang berdekatan.

---

# Analogi

Bayangkan perpustakaan.

Keyword Search bekerja seperti:

```
Cari buku

yang judulnya sama.
```

Semantic Search bekerja seperti:

```
Cari buku

yang membahas topik serupa.
```

---

# Vector Database

Vector Database menyimpan embedding.

Ketika pertanyaan datang.

```
Pertanyaan

↓

Embedding

↓

Nearest Neighbor Search

↓

Dokumen
```

Yang dicari bukan kata.

Tetapi kemiripan makna.

---

# Similarity

Contoh.

```
"Likuiditas stabil"
```

dan.

```
"TVL relatif konstan"
```

Mungkin tidak memiliki kata yang sama.

Namun embedding dapat menganggap keduanya mirip.

---

# Kapan SQL Lebih Baik?

Misalnya.

```
Pool

=

SOL-USDC
```

atau.

```
Tanggal

>

1 Juni
```

atau.

```
Rule Version

=

3
```

SQL jauh lebih efisien.

Jangan gunakan vector search untuk query seperti ini.

---

# Kapan Vector Search Lebih Baik?

Contoh.

```
Cari artikel

tentang risiko LP

meskipun

tidak menggunakan kata "risiko".
```

Semantic search lebih unggul.

---

# Hybrid Retrieval

Sistem modern biasanya menggabungkan beberapa teknik.

```
Keyword

+

Metadata

+

Semantic

↓

Re-ranking

↓

LLM
```

Setiap teknik memiliki peran.

---

# Re-ranking

Misalnya.

Retriever menemukan 20 dokumen.

Apakah semuanya dikirim ke AI?

Tidak.

Gunakan Re-ranking.

Pilih lima yang paling relevan.

---

# Embedding Tidak Selalu Diperbarui

Misalnya.

Dokumentasi.

Jarang berubah.

Embedding cukup dibuat sekali.

Sedangkan.

Snapshot pasar berubah setiap menit.

Menyimpan embedding untuk setiap snapshot sering kali tidak efisien.

---

# Engineer Insight

Dalam AI Liquidity Advisor.

Saya akan menggunakan:

- SQL untuk Snapshot.
- SQL untuk Rule.
- SQL untuk Feature.
- SQL untuk Metadata.
- Vector Database hanya untuk dokumentasi, panduan, dan artikel.

Pendekatan ini lebih sederhana dan mudah dioperasikan.

---

# Contoh Arsitektur

```
Question
        │
        ▼
Intent Detection
        │
        ├──────────────┐
        ▼              ▼
SQL Search     Semantic Search
        │              │
        └──────┬───────┘
               ▼
           Re-ranking
               ▼
        Context Builder
               ▼
              LLM
```

---

# Kesalahan Umum

❌ Semua data dimasukkan ke Vector Database.

✔ Gunakan hanya untuk data yang memang membutuhkan pencarian berdasarkan makna.

---

❌ Menggunakan semantic search untuk pencarian ID.

✔ Gunakan SQL.

---

❌ Tidak memiliki metadata.

✔ Metadata sering kali menyaring hasil jauh lebih cepat daripada embedding.

---

❌ Mengirim semua hasil retrieval ke AI.

✔ Lakukan re-ranking terlebih dahulu.

---

# Ringkasan

Hari ini kita belajar:

✔ Embedding merepresentasikan makna.

✔ Vector Database menyimpan embedding.

✔ SQL tetap sangat penting.

✔ Gunakan Hybrid Retrieval.

✔ Jangan gunakan semantic search tanpa alasan yang jelas.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Embedding | Representasi numerik dari makna |
| Vector | Deretan angka hasil embedding |
| Vector Database | Basis data untuk menyimpan dan mencari embedding |
| Semantic Search | Pencarian berdasarkan makna |
| Re-ranking | Mengurutkan ulang hasil pencarian |
| Hybrid Retrieval | Kombinasi beberapa metode pencarian |

---

# Worksheet

Buat daftar seluruh sumber data dalam sistemmu.

Untuk setiap sumber, tentukan:

| Sumber Data | SQL | Metadata | Vector | Alasan |
|-------------|-----|----------|--------|--------|
| Snapshot Pool | ✅ | ✅ | ❌ | Data terstruktur dan sering berubah |
| Rule Engine | ✅ | ✅ | ❌ | Dicari berdasarkan versi dan tipe |
| Dokumentasi DLMM | ❌ | ✅ | ✅ | Membutuhkan pencarian semantik |
| FAQ | ❌ | ✅ | ✅ | Pertanyaan dapat menggunakan berbagai istilah |

Tambahkan sumber data lain yang kamu miliki dan jelaskan pilihanmu.

---

# AI Insight

Banyak arsitektur AI terlihat seperti ini.

```
Semua

↓

Vector DB

↓

LLM
```

Saya lebih menyarankan pendekatan yang lebih selektif.

```
Structured Data
        │
        ▼
SQL
        │
        ▼
Analytics
        │
        ▼
Rule Engine

Knowledge
        │
        ▼
Vector Database

───────────────

Retriever
        │
        ▼
Context Builder
        │
        ▼
LLM
```

Dengan pendekatan ini:

- Data operasional tetap berada di sistem yang paling sesuai.
- Dokumentasi memanfaatkan semantic search.
- Query menjadi lebih cepat dan biaya infrastruktur lebih rendah.
- Arsitektur lebih mudah dipelihara dalam jangka panjang.

---

# Preview Selanjutnya

# 🎉 Selamat! Kamu Telah Menyelesaikan Course Ini

Kamu telah menempuh perjalanan panjang:

- **01-Foundation** — Dari "apa itu DeFi" hingga memahami DLMM Meteora
- **02-Pool-Analysis** — Baca dashboard, pilih pool, hindari jebakan metrik
- **03-Scoring-Backtesting** — Bangun scoring engine, uji dengan data historis
- **04-Data-Infrastructure** — Pipeline data, database, data collector
- **05-Analytics-Decision** — Analytics engine, rule engine untuk keputusan
- **06-AI-Agent** — XAI, Multi-Agent, Context, RAG, Embeddings

Lanjut ke bab penutup untuk ringkasan akhir dan langkah selanjutnya:

➡️ **[Chapter 27 — Course Conclusion & Langkah Selanjutnya](../27-Course-Conclusion.md)**