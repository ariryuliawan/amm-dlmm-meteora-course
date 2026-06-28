---
title: "Chapter 23: Multi-Agent Collaboration untuk AI Liquidity Advisor"
description: "Merancang arsitektur multi-agent yang modular, scalable, dan explainable."
difficulty: Advanced
reading_time: 170 minutes
prerequisites:
  - Chapter 1–22
version: 1.0
---

# Chapter 23

# Multi-Agent Collaboration

## Satu AI Pintar vs Tim AI yang Bekerja Sama

> "Kompleksitas sistem tidak dikurangi dengan AI yang lebih besar.
>
> Kompleksitas dikurangi dengan pembagian tanggung jawab."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Memahami konsep Multi-Agent

✅ Mendesain pembagian tanggung jawab

✅ Mendesain komunikasi antar Agent

✅ Menghindari Agent yang terlalu besar

---

# Pendahuluan

Bayangkan kita memiliki satu AI.

```
AI

↓

Fetch API

↓

Database

↓

Analytics

↓

Scoring

↓

Rule

↓

Telegram
```

Apakah bisa?

Bisa.

Tetapi semakin besar sistem,

semakin sulit dipelihara.

---

# Filosofi

Alih-alih satu AI besar.

Buat beberapa Agent kecil.

```
Collector

↓

Analytics

↓

Rule

↓

AI

↓

Notification
```

Setiap Agent memiliki tugas yang jelas.

---

# Prinsip Single Responsibility

Satu Agent.

Satu tanggung jawab.

Contoh.

Collector.

```
Mengambil data.
```

Tidak lebih.

---

Analytics.

```
Menghitung indikator.
```

---

Rule.

```
Menghasilkan keputusan.
```

---

AI.

```
Menjelaskan.
```

---

Notification.

```
Mengirim laporan.
```

---

# Mengapa Dipisah?

Misalnya.

Analytics mengalami bug.

Apakah Telegram harus berhenti?

Tidak.

Agent lain tetap dapat bekerja sesuai fungsinya.

Pemisahan ini meningkatkan ketahanan sistem.

---

# Komunikasi Antar Agent

Hindari.

```
Agent A

↓

langsung

↓

Database

↓

Agent B

↓

API

↓

Agent C
```

Lebih baik gunakan kontrak data yang jelas.

Contoh.

```json
{
  "pool":"SOL-USDC",
  "overallScore":89,
  "decision":"WATCH"
}
```

Agent tidak perlu mengetahui cara perhitungan.

Ia hanya perlu memahami format data.

---

# Event-Driven

Daripada bertanya terus-menerus.

Gunakan event.

```
Snapshot Baru

↓

Analytics

↓

Score Baru

↓

Rule

↓

Decision Baru

↓

AI

↓

Telegram
```

Agent bekerja ketika ada perubahan.

---

# Message Queue

Pada sistem besar,

gunakan antrean pesan.

```
Collector

↓

Queue

↓

Analytics
```

↓

```
Queue

↓

Rule
```

↓

```
Queue

↓

AI
```

Jika satu Agent lambat,

Agent lain tetap dapat melanjutkan pekerjaannya.

---

# Kontrak Data

Setiap Agent harus memiliki kontrak.

Contoh.

```json
{
  "pool":"SOL-USDC",
  "timestamp":"...",
  "activityScore":91
}
```

Jangan mengubah struktur tanpa versioning.

---

# Agent Registry

Semakin banyak Agent,

semakin penting mengetahui:

- Nama Agent
- Tanggung jawab
- Input
- Output
- Versi

Contoh.

| Agent | Input | Output |
|--------|-------|--------|
| Collector | API | Snapshot |
| Analytics | Snapshot | Feature |
| Score | Feature | Score |
| Rule | Score | Decision |
| AI | Decision | Explanation |
| Notification | Explanation | Telegram |

---

# Retry Antar Agent

Misalnya.

Analytics gagal.

Jangan ulangi Collector.

Ulangi hanya Analytics.

Dengan begitu sistem menjadi lebih efisien.

---

# Stateless vs Stateful

Sebagian besar Agent sebaiknya bersifat:

```
Stateless
```

Artinya.

Semua informasi penting disimpan di database atau message queue.

Jika Agent mati,

ia bisa dijalankan kembali tanpa kehilangan konteks.

---

# Engineer Insight

Semakin sedikit Agent menyimpan state internal,

semakin mudah sistem diskalakan ke banyak server.

---

# Contoh Workflow

```
Collector

↓

Snapshot

↓

Analytics

↓

Feature

↓

Score

↓

Rule

↓

Decision

↓

Explainable AI

↓

Telegram
```

Setiap langkah dapat diuji secara terpisah.

---

# Kesalahan Umum

❌ Satu Agent melakukan semua pekerjaan.

✔ Bagi menjadi beberapa Agent sesuai tanggung jawab.

---

❌ Tidak memiliki kontrak data.

✔ Definisikan input dan output setiap Agent.

---

❌ Agent saling mengetahui implementasi internal.

✔ Gunakan antarmuka yang stabil.

---

❌ Mengulang seluruh pipeline saat satu langkah gagal.

✔ Ulangi hanya langkah yang bermasalah jika memungkinkan.

---

# Ringkasan

Hari ini kita belajar:

✔ Multi-Agent membagi tanggung jawab.

✔ Gunakan komunikasi berbasis kontrak data.

✔ Pertimbangkan pendekatan event-driven.

✔ Gunakan message queue untuk sistem yang lebih besar.

✔ Usahakan Agent tetap stateless.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Multi-Agent | Sekumpulan agent dengan peran berbeda |
| Single Responsibility | Satu komponen memiliki satu tugas utama |
| Event-Driven | Pemrosesan dipicu oleh suatu peristiwa |
| Message Queue | Antrean pesan antar komponen |
| Stateless | Tidak bergantung pada state internal yang persisten |

---

# Worksheet

Rancang minimal enam Agent untuk sistemmu.

Untuk setiap Agent tuliskan:

- Nama
- Tanggung jawab
- Input
- Output
- Frekuensi berjalan
- Kondisi gagal
- Cara pemulihan

Kemudian buat diagram aliran data antar Agent.

---

# AI Insight

Kalau kita gunakan nama agent yang pernah kita diskusikan, arsitekturnya bisa terlihat seperti ini:

| Agent | Peran |
|--------|--------|
| **Hermes** | Mengumpulkan data dari API dan memvalidasinya. |
| **Athena** *(opsional)* | Menghitung feature dan metrik analitik. |
| **Argus** *(opsional)* | Menjalankan Pool Scoring Engine dan Rule Engine. |
| **Luna** | Menyusun laporan, menjawab pertanyaan, dan menjelaskan hasil analisis. |
| **Aspro** | Menggabungkan hasil DLMM dengan konteks bisnis, target, atau sistem lain yang kamu miliki. |

Perhatikan bahwa pembagian ini hanyalah salah satu contoh. Dalam implementasi nyata, kamu bisa menggabungkan atau memisahkan peran sesuai kebutuhan sistem.

---

# Preview Chapter Berikutnya

# Chapter 24 — Memory dan Context Engineering

Agent yang baik bukan hanya bisa berbicara.

Agent yang baik juga tahu:

- Informasi apa yang harus diingat.
- Informasi apa yang harus dilupakan.
- Kapan menggunakan data historis.
- Kapan hanya menggunakan data terbaru.

Kita akan membahas:

- Working Memory.
- Long-Term Memory.
- Session Context.
- Retrieval-Augmented Generation (RAG).
- Context Engineering.

Bab ini akan menjadi jembatan menuju AI Agent yang mampu mempertahankan konteks dan memberikan jawaban yang lebih konsisten tanpa harus memuat seluruh riwayat data ke dalam prompt.