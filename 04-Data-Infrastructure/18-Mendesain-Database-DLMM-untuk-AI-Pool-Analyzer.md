---
title: "Chapter 18: Mendesain Database DLMM untuk AI Pool Analyzer"
description: "Merancang database yang efisien, scalable, dan siap digunakan untuk analisis serta AI Agent."
difficulty: Advanced
reading_time: 150 minutes
prerequisites:
  - Chapter 1–17
version: 1.0
---

# Chapter 18

# Mendesain Database DLMM

## Fondasi AI Dimulai dari Database

> "AI hanya sebaik kualitas data yang disimpannya."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Mendesain database untuk DLMM

✅ Memisahkan Master Data dan Time Series

✅ Mendesain struktur snapshot

✅ Mendesain struktur scoring

✅ Mendesain database yang siap menangani jutaan record

---

# Pendahuluan

Misalkan kamu memonitor:

```
350 Pool
```

Setiap

```
5 menit
```

Berarti dalam sehari:

```
350 × 288

=

100.800 snapshot
```

Dalam satu tahun:

```
36 juta lebih snapshot
```

Kalau desain database salah,

AI akan menjadi lambat.

---

# Filosofi Database

Pisahkan data menjadi tiga kelompok.

```
Master Data

↓

Snapshot

↓

Analytics
```

Jangan dicampur.

---

# Layer 1

# Master Data

Data yang jarang berubah.

Contoh.

Pool.

Token.

DEX.

Chain.

---

## Tabel Pool

| Kolom | Tipe | Keterangan |
|--------|------|------------|
| pool_id | UUID | Primary Key |
| address | TEXT | Address Pool |
| token_a | TEXT | Mint Token A |
| token_b | TEXT | Mint Token B |
| bin_step | INTEGER | Konfigurasi Bin Step |
| created_at | TIMESTAMP | Waktu dibuat |

---

## Tabel Token

| Kolom | Keterangan |
|--------|------------|
| mint | Mint Address |
| symbol | Simbol |
| name | Nama |
| decimals | Decimal |
| logo | URL Logo |

Token hanya disimpan satu kali.

Pool cukup menyimpan referensinya.

---

# Layer 2

# Snapshot

Data yang berubah terus.

Contoh.

```
TVL

Volume

APR

Bin

Price
```

Semuanya masuk ke Snapshot.

---

## Tabel Snapshot

| Kolom | Tipe |
|--------|------|
| snapshot_id | BIGINT |
| pool_id | UUID |
| timestamp | TIMESTAMP |
| tvl | DECIMAL |
| volume24h | DECIMAL |
| fee_apr | FLOAT |
| reward_apr | FLOAT |
| active_bin | INTEGER |
| dynamic_fee | FLOAT |

Snapshot bisa bertambah jutaan baris.

---

# Mengapa Tidak Menggunakan UPDATE?

Karena kita ingin mengetahui sejarah.

Misalnya.

Jam 08.00

```
TVL

10M
```

Jam 08.05

```
TVL

11M
```

Kalau menggunakan UPDATE,

data jam 08.00 hilang.

Padahal riwayat sangat penting untuk analisis.

---

# Layer 3

# Analytics

Hasil perhitungan.

Misalnya.

```
Activity Score

↓

Yield Score

↓

Risk Score

↓

Overall Score
```

---

## Tabel Score

| Kolom | Tipe |
|--------|------|
| pool_id | UUID |
| timestamp | TIMESTAMP |
| activity_score | FLOAT |
| efficiency_score | FLOAT |
| risk_score | FLOAT |
| sustainability_score | FLOAT |
| overall_score | FLOAT |

---

# Layer 4

# Recommendation

Output AI.

Misalnya.

```
Top 10 Pool
```

Disimpan terpisah.

---

## Recommendation

| Kolom | Keterangan |
|--------|------------|
| created_at | Timestamp |
| pool_id | Pool |
| score | Nilai |
| rank | Ranking |
| explanation | Ringkasan AI |

---

# Relasi Database

```
Token

↓

Pool

↓

Snapshot

↓

Analytics

↓

Recommendation
```

Semakin ke bawah,

semakin sedikit proses manual.

---

# Normalisasi

Jangan simpan data yang sama berkali-kali.

Contoh buruk.

```
Snapshot

↓

Token Symbol

↓

Token Name

↓

Decimal
```

Semuanya diulang jutaan kali.

Lebih baik.

```
Snapshot

↓

Pool ID

↓

Token diambil dari Master
```

Ini menghemat ruang penyimpanan dan menjaga konsistensi data.

---

# Index

Index yang wajib.

```
pool_id

timestamp
```

Gabungan keduanya akan mempercepat query riwayat sebuah pool.

---

# Partisi Data

Misalnya.

Snapshot.

```
2026

↓

Januari

↓

Februari

↓

Maret
```

Data dapat dipartisi berdasarkan waktu.

Manfaat.

- Query lebih cepat.
- Backup lebih mudah.
- Penghapusan data lama lebih aman.

---

# Retensi Data

Tidak semua data perlu disimpan selamanya.

Contoh.

```
5 menit

↓

Simpan 90 hari

↓

Agregasi menjadi 1 jam

↓

Simpan 2 tahun
```

Strategi ini menghemat ruang tanpa kehilangan tren jangka panjang.

---

# Engineer Insight

Banyak sistem gagal bukan karena AI.

Tetapi karena database tidak dirancang untuk pertumbuhan data.

Desain database yang baik membuat sistem tetap cepat meskipun jumlah snapshot terus bertambah.

---

# JSON Output

Contoh hasil akhir.

```json
{
  "pool":"SOL-USDC",
  "snapshot":"2026-06-27T10:00:00Z",
  "tvl":10500000,
  "volume24h":28400000,
  "overallScore":89.3,
  "rank":2
}
```

AI tinggal membaca.

---

# Kesalahan Umum

❌ Semua data dimasukkan ke satu tabel.

✔ Pisahkan berdasarkan fungsi.

---

❌ Selalu UPDATE.

✔ Gunakan INSERT untuk data historis.

---

❌ Tidak menggunakan index.

✔ Query akan semakin lambat saat data bertambah.

---

❌ Tidak memiliki strategi retensi.

✔ Database akan tumbuh tanpa kendali.

---

# Ringkasan

Hari ini kita belajar:

✔ Pisahkan Master, Snapshot, Analytics, dan Recommendation.

✔ Snapshot sebaiknya bersifat historis (INSERT).

✔ Gunakan relasi dan normalisasi.

✔ Siapkan index sejak awal.

✔ Rancang retensi data.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Master Data | Data yang jarang berubah |
| Snapshot | Rekaman kondisi pada satu waktu |
| Analytics Table | Hasil perhitungan |
| Recommendation | Output sistem |
| Normalisasi | Mengurangi duplikasi data |
| Index | Struktur untuk mempercepat pencarian |
| Partisi | Membagi tabel besar menjadi bagian yang lebih kecil |

---

# Worksheet

Rancang database versimu sendiri.

Minimal buat:

- Tabel Token
- Tabel Pool
- Tabel Snapshot
- Tabel Score
- Tabel Recommendation

Untuk setiap tabel, tentukan:

- Primary Key
- Foreign Key
- Kolom yang sering digunakan untuk pencarian
- Strategi retensi data

Tambahkan alasan mengapa kamu memilih desain tersebut.

---

# AI Insight

Kalau kita melihat proyek AI milikmu (**Aspro**, **Luna**, dan **Hermes**), menurut saya arsitektur database sebaiknya dipisah menjadi tiga zona:

## Operational Database

Digunakan oleh collector untuk menyimpan snapshot mentah.

## Analytics Database

Digunakan untuk menghitung indikator, tren, dan skor.

## AI Knowledge Layer

Berisi ringkasan, insight, penjelasan, dan rekomendasi yang sudah siap dibaca AI.

Dengan pemisahan ini, AI tidak perlu menghitung ulang setiap kali pengguna bertanya. AI cukup membaca hasil analisis terbaru dan fokus pada penalaran serta penjelasan.

---

# Preview Chapter Berikutnya

# Chapter 19 — Mengumpulkan Data dari API Meteora

Pada bab berikutnya kita akan mulai menghubungkan teori dengan implementasi.

Kita akan membahas:

- API apa saja yang diperlukan.
- Cara mengambil data pool secara berkala.
- Strategi menghadapi rate limit dan kegagalan jaringan.
- Validasi data sebelum disimpan.
- Arsitektur collector yang andal untuk berjalan 24/7.

Di sinilah kita mulai membangun sistem yang benar-benar hidup, bukan hanya rancangan di atas kertas.