---
title: "Chapter 25: Retrieval-Augmented Generation (RAG): Membangun AI yang Berbasis Fakta"
description: "Merancang sistem RAG modern untuk AI Liquidity Advisor menggunakan data, dokumen, aturan, dan hasil analisis."
difficulty: Advanced
reading_time: 200 minutes
prerequisites:
  - Chapter 1–24
version: 1.0
---

# Chapter 25

# Retrieval-Augmented Generation (RAG)

## AI Harus Mengambil Fakta, Bukan Mengingat Semuanya

> "LLM menghasilkan bahasa.
>
> RAG menyediakan fakta."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Memahami konsep RAG

✅ Membedakan Knowledge Base, Database, dan Vector Database

✅ Mendesain Retrieval Pipeline

✅ Mengurangi Hallucination

✅ Mendesain Evidence-Centric RAG

---

# Pendahuluan

Tanpa RAG.

```
Pertanyaan

↓

LLM

↓

Jawaban
```

Dengan RAG.

```
Pertanyaan

↓

Retriever

↓

Evidence

↓

LLM

↓

Jawaban
```

Perbedaannya adalah:

LLM tidak lagi menjawab sendirian.

---

# Apa Itu RAG?

RAG adalah pola arsitektur.

Tujuannya.

Memberikan informasi yang relevan

sebelum AI mulai menjawab.

RAG bukan model AI.

RAG bukan Vector Database.

RAG adalah sebuah proses.

---

# Komponen RAG

Saya membaginya menjadi lima bagian.

```
Question

↓

Retriever

↓

Evidence

↓

Context Builder

↓

LLM
```

---

# Retriever

Retriever bertugas.

Mencari.

Bukan menjawab.

Contoh.

Pengguna bertanya.

```
Mengapa

SOL-USDC

direkomendasikan?
```

Retriever mencari.

- Score terbaru.
- Rule.
- Evidence.
- Snapshot.
- Dokumentasi.

---

# Evidence

Evidence dapat berasal dari berbagai tempat.

```
Database
```

```
Knowledge Base
```

```
Feature Store
```

```
Rule Engine
```

```
Historical Snapshot
```

Semuanya dapat menjadi sumber fakta.

---

# Knowledge Base

Berisi.

- Dokumentasi.
- Definisi.
- Panduan.

Contoh.

```
Apa itu

Bin Step?
```

Jawabannya berasal dari Knowledge Base.

---

# Operational Database

Berisi.

```
Data Hari Ini
```

Misalnya.

```
TVL

APR

Volume
```

Ini bukan Knowledge Base.

---

# Feature Store

Berisi.

```
Activity Score

Trend

Risk
```

Ini juga dapat digunakan sebagai evidence.

---

# Rule Repository

Berisi.

```
Mengapa

Decision

=

WATCH?
```

Jawaban berasal dari Rule Engine.

---

# Retrieval Pipeline

```
Question

↓

Intent Detection

↓

Retriever

↓

Evidence Ranking

↓

Context Builder

↓

LLM
```

LLM tidak mencari data.

Retriever yang melakukannya.

---

# Hybrid Retrieval

Jangan hanya menggunakan satu metode.

Contoh.

```
Keyword Search
```

+

```
Semantic Search
```

+

```
Metadata Filter
```

Misalnya.

Cari.

```
SOL-USDC

7 Hari Terakhir

Rule Version 2
```

---

# Metadata

Setiap dokumen sebaiknya memiliki metadata.

Contoh.

```json
{
  "type":"rule",
  "version":"2.0",
  "updated":"2026-06-01"
}
```

Metadata membantu Retriever memilih evidence yang tepat.

---

# Chunking

Dokumen besar

jangan diberikan sekaligus.

Pecah menjadi bagian kecil.

Contoh.

```
Bab 1

Bab 2

Bab 3
```

atau.

```
Rule 1

Rule 2

Rule 3
```

Retriever cukup mengambil bagian yang relevan.

---

# Evidence Ranking

Misalnya.

Ada lima evidence.

Mana yang dipilih?

Gunakan prioritas.

1.

Rule terbaru.

2.

Feature terbaru.

3.

Snapshot terbaru.

4.

Dokumentasi.

5.

Riwayat lama.

---

# Grounding

Jawaban AI harus selalu didukung evidence.

Contoh.

AI berkata.

```
Volume naik
```

Harus ada evidence.

```
Volume

18M

↓

24M
```

Tanpa evidence,

AI tidak boleh mengklaim fakta.

---

# Jangan Ambil Semua

Kesalahan terbesar.

```
100 Dokumen

↓

LLM
```

Lebih baik.

```
5 Evidence Terbaik

↓

LLM
```

Semakin sedikit tetapi relevan,

semakin baik.

---

# Engineer Insight

Retriever adalah mesin pencari.

LLM adalah penulis.

Jangan mencampur keduanya.

---

# Evidence Package

Saya menyarankan Context Builder mengirim paket seperti ini.

```json
{
  "question":"Mengapa pool ini direkomendasikan?",
  "decision":"WATCH",
  "evidence":[
    {
      "type":"feature",
      "text":"Volume naik 15%"
    },
    {
      "type":"rule",
      "text":"Activity Score > 80"
    },
    {
      "type":"snapshot",
      "text":"TVL stabil selama 3 hari"
    }
  ]
}
```

---

# Hallucination

AI berhalusinasi

ketika.

```
Jawaban

>

Evidence
```

Solusinya.

Batasi AI.

Jawaban harus berasal dari evidence.

Jika evidence tidak cukup,

AI boleh berkata:

```
Data belum cukup
```

---

# Kesalahan Umum

❌ RAG = Vector Database.

✔ Vector Database hanyalah salah satu alat.

---

❌ Semua dokumen dikirim ke AI.

✔ Gunakan Retriever.

---

❌ Tidak ada metadata.

✔ Metadata mempercepat pencarian.

---

❌ AI boleh menambah fakta sendiri.

✔ Semua fakta harus dapat ditelusuri.

---

# Ringkasan

Hari ini kita belajar:

✔ RAG adalah proses, bukan produk.

✔ Retriever mencari evidence.

✔ Gunakan Hybrid Retrieval.

✔ Grounding mengurangi hallucination.

✔ Evidence lebih penting daripada jumlah dokumen.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| RAG | Retrieval-Augmented Generation |
| Retriever | Komponen pencari informasi |
| Evidence | Fakta yang digunakan AI |
| Grounding | Mengaitkan jawaban dengan fakta |
| Hybrid Retrieval | Menggabungkan beberapa metode pencarian |
| Metadata | Informasi tambahan tentang data |
| Chunking | Memecah dokumen menjadi bagian kecil |

---

# Worksheet

Rancang sistem RAG untuk AI Liquidity Advisor.

Identifikasi:

1. Semua sumber evidence yang tersedia.
2. Metadata yang akan disimpan untuk setiap sumber.
3. Strategi retrieval (keyword, semantic, metadata).
4. Aturan ranking evidence.
5. Batas maksimum jumlah evidence yang dikirim ke LLM.

Buat diagram pipeline dari pertanyaan pengguna hingga jawaban AI.

---

# AI Insight

Sekarang arsitektur kita berkembang menjadi:

```
Collector
        │
        ▼
Operational Database
        │
        ▼
Analytics Engine
        │
        ▼
Feature Store
        │
        ▼
Rule Engine
        │
        ▼
Knowledge Base
        │
        ▼
Retriever
        │
        ▼
Context Builder
        │
        ▼
LLM
        │
        ▼
Dashboard / Telegram
```

Yang menarik adalah **LLM tidak lagi menjadi pusat sistem**.

Pusat sistem justru adalah **Evidence Layer**.

Selama evidence yang diberikan berkualitas, model AI yang berbeda pun cenderung menghasilkan jawaban yang konsisten dan dapat dipertanggungjawabkan.

Inilah alasan saya menyebut pendekatan ini **Evidence-Centric AI**, karena seluruh penalaran berakar pada bukti yang dapat ditelusuri, bukan sekadar kemampuan model menghasilkan teks.

---

# Preview Chapter Berikutnya

# Chapter 26 — Embeddings & Vector Database

Setelah mengetahui apa yang harus diambil oleh Retriever, kita akan membahas bagaimana proses pencarian dilakukan.

Topik yang akan dipelajari:

- Apa itu embedding.
- Mengapa embedding berbeda dari keyword search.
- Vector Database.
- Similarity Search.
- Hybrid Search.
- Re-ranking.
- Kapan **tidak perlu** menggunakan Vector Database.

Bab ini juga akan menjawab pertanyaan yang sering muncul:

> "Apakah semua sistem AI memerlukan Vector Database?"

Jawabannya ternyata **tidak selalu**. Kita akan mempelajari kapan Vector Database benar-benar memberikan manfaat, dan kapan pendekatan yang lebih sederhana justru lebih efektif.