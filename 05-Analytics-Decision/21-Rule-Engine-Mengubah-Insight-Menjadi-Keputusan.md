---
title: "Chapter 21: Rule Engine: Mengubah Insight Menjadi Keputusan"
description: "Membangun Rule Engine yang dapat menghasilkan keputusan objektif, konsisten, dan explainable."
difficulty: Advanced
reading_time: 150 minutes
prerequisites:
  - Chapter 1–20
version: 1.0
---

# Chapter 21

# Rule Engine

## Dari Data Menjadi Keputusan

> "AI yang baik dapat menjelaskan.
>
> Rule Engine yang baik dapat dipertanggungjawabkan."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Mendesain Rule Engine

✅ Menyusun aturan yang modular

✅ Menghindari konflik antar aturan

✅ Menghasilkan keputusan yang dapat dijelaskan

---

# Pendahuluan

Analytics Engine menghasilkan:

```json
{
  "activityScore": 91,
  "riskScore": 68,
  "yieldQuality": 83,
  "trend": "UP"
}
```

Tetapi sistem belum tahu apa yang harus dilakukan.

Di sinilah Rule Engine bekerja.

---

# Filosofi

Data

↓

Feature

↓

Score

↓

Rule

↓

Decision

↓

AI Explanation

AI berada di tahap terakhir.

---

# Apa Itu Rule?

Rule adalah aturan yang dapat diuji.

Contoh.

```
IF

Activity > 80

AND

Risk > 70

THEN

Candidate
```

Rule harus sederhana.

---

# Hindari Rule Kompleks

Jangan membuat satu rule seperti ini.

```
IF

A

AND

B

AND

C

AND

D

AND

E

AND

F
```

Sulit dipahami.

Sulit diuji.

Lebih baik dipecah.

---

# Rule Modular

Contoh.

Rule 1.

```
Volume sehat
```

Rule 2.

```
Yield sehat
```

Rule 3.

```
Risk dapat diterima
```

Rule 4.

```
Trend positif
```

Rule terakhir.

```
Semua lolos

↓

Recommend
```

---

# Contoh Rule

## Rule Activity

```
Activity Score ≥ 80

↓

PASS
```

---

## Rule Yield

```
Fee Ratio ≥ 60%

↓

PASS
```

---

## Rule Risk

```
Risk Score ≥ 70

↓

PASS
```

---

## Rule Trend

```
Trend

=

UP

↓

PASS
```

---

# Decision Matrix

| Activity | Yield | Risk | Trend | Keputusan |
|-----------|--------|------|-------|-----------|
| PASS | PASS | PASS | PASS | Strong Buy Candidate |
| PASS | PASS | PASS | FAIL | Watch |
| PASS | FAIL | PASS | PASS | Review |
| FAIL | PASS | PASS | PASS | Skip |

Perhatikan bahwa ini bukan sinyal "beli pasti untung", melainkan contoh klasifikasi prioritas untuk dianalisis lebih lanjut.

---

# Priority

Tidak semua Rule memiliki bobot sama.

Misalnya.

```
Risk

lebih penting

daripada

Reward
```

Jika Risk gagal,

mungkin keputusan langsung berubah menjadi:

```
Reject
```

walaupun metrik lain terlihat baik.

---

# Conflict Resolution

Kadang Rule saling bertentangan.

Misalnya.

```
Volume

Naik
```

tetapi.

```
TVL

Turun
```

Apa keputusan?

Gunakan aturan prioritas.

Atau.

Gunakan sistem skor.

---

# Explainability

Keputusan harus dapat dijelaskan.

Bukan hanya.

```
Reject
```

Tetapi.

```
Reject

karena

Risk terlalu tinggi

dan

Volume menurun
```

Inilah yang nanti dibaca AI.

---

# Rule Version

Rule juga berkembang.

```
Rule v1
```

↓

```
Rule v2
```

↓

```
Rule v3
```

Simpan semua versi.

Dengan begitu hasil lama tetap dapat direproduksi.

---

# JSON Output

```json
{
  "decision":"WATCH",
  "reason":[
    "Activity Score tinggi",
    "Risk Score sedang",
    "Trend belum stabil"
  ],
  "ruleVersion":"1.0"
}
```

---

# Rule Chain

```
Activity

↓

Yield

↓

Risk

↓

Trend

↓

Decision
```

Setiap tahap memiliki tanggung jawab yang jelas.

---

# Engineer Insight

Rule Engine harus bersifat deterministik.

Input sama

↓

Output sama.

Kalau tidak,

Backtesting akan sulit dilakukan.

---

# Kesalahan Umum

❌ AI menentukan semua keputusan sendiri.

✔ AI menjelaskan hasil Rule Engine.

---

❌ Semua logika ditulis dalam Prompt AI.

✔ Simpan logika di Rule Engine.

---

❌ Rule tidak memiliki versi.

✔ Gunakan versioning.

---

❌ Rule tidak memiliki alasan.

✔ Setiap keputusan harus menyertakan penjelasan.

---

# Ringkasan

Hari ini kita belajar:

✔ Rule Engine mengubah skor menjadi keputusan.

✔ Gunakan Rule yang modular.

✔ Siapkan mekanisme penyelesaian konflik.

✔ Simpan versi Rule.

✔ Hasil Rule harus explainable.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Rule Engine | Mesin pengambil keputusan berbasis aturan |
| Decision Matrix | Matriks keputusan |
| Conflict Resolution | Penyelesaian konflik antar aturan |
| Explainability | Kemampuan menjelaskan alasan keputusan |
| Deterministic | Input sama menghasilkan output sama |

---

# Worksheet

Buat minimal 10 Rule.

Kelompokkan menjadi:

- Activity Rules
- Yield Rules
- Risk Rules
- Trend Rules

Untuk setiap Rule, tuliskan:

- Nama Rule
- Kondisi
- Prioritas
- Alasan
- Dampak terhadap keputusan

Kemudian buat Decision Matrix sederhana yang menggabungkan seluruh Rule tersebut.

---

# AI Insight

Sekarang bayangkan arsitektur lengkap sistemmu.

```
Collector

↓

Database

↓

Analytics Engine

↓

Feature Store

↓

Scoring Engine

↓

Rule Engine

↓

AI Agent

↓

Telegram
```

Perhatikan satu hal penting.

AI **bukan** komponen yang menentukan keputusan.

AI adalah **komponen komunikasi**.

Misalnya.

Rule Engine menghasilkan:

```json
{
  "decision":"WATCH",
  "reason":[
    "Volume meningkat 12%",
    "Fee APR stabil",
    "Risk Score menurun"
  ]
}
```

Lalu AI mengubahnya menjadi:

> "Pool ini layak dipantau. Aktivitas perdagangan meningkat, tetapi skor risiko belum cukup tinggi untuk masuk ke kategori prioritas. Jika tren volume bertahan dan risiko membaik, statusnya dapat berubah pada evaluasi berikutnya."

Dengan pendekatan ini:

- Rule Engine dapat diuji menggunakan backtesting.
- AI dapat diganti modelnya tanpa mengubah logika keputusan.
- Pengguna memperoleh rekomendasi yang konsisten sekaligus mudah dipahami.

---

# Preview Chapter Berikutnya

# Chapter 22 — Explainable AI (XAI)

Selama ini AI hanya menerima hasil keputusan.

Pada bab berikutnya kita akan membangun **Explainable AI**, yaitu AI yang mampu menjawab pertanyaan seperti:

- Mengapa pool ini direkomendasikan?
- Mengapa skor turun dibanding kemarin?
- Faktor apa yang paling berpengaruh?
- Apa risiko terbesar saat ini?
- Data apa yang mendukung kesimpulan tersebut?

Tujuannya adalah membuat AI yang tidak hanya memberikan jawaban, tetapi juga mampu menunjukkan proses penalarannya berdasarkan data yang tersedia, tanpa mengklaim kepastian terhadap hasil di masa depan.