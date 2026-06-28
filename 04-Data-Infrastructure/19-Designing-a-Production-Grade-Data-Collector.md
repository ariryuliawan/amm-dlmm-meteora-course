---
title: "Chapter 19: Designing a Production-Grade Data Collector"
description: "Membangun Collector Service yang andal untuk mengambil data DLMM dari berbagai sumber."
difficulty: Advanced
reading_time: 120 minutes
prerequisites:
  - Chapter 1–18
version: 1.0
---

# Chapter 19

# Designing a Production-Grade Data Collector

## Jangan Mengikat Sistem pada Satu API

> "API berubah.
>
> Arsitektur yang baik bertahan."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Mendesain Collector Service

✅ Menangani banyak Data Source

✅ Mendesain Retry Mechanism

✅ Mendesain Data Validation

✅ Mendesain Error Handling

---

# Pendahuluan

Kesalahan terbesar engineer pemula adalah membuat sistem seperti ini.

```
AI

↓

Call API

↓

Selesai
```

Terlihat sederhana.

Tetapi ketika API gagal,

seluruh sistem berhenti.

Kita membutuhkan arsitektur yang lebih tangguh.

---

# Filosofi Collector

Collector hanya memiliki satu tugas.

```
Mengambil Data
```

Collector tidak boleh:

- menghitung score,
- membuat rekomendasi,
- mengirim Telegram,
- menjalankan AI.

Semakin sederhana tugas Collector, semakin mudah dipelihara.

---

# Arsitektur

```
Scheduler

↓

Collector

↓

Validator

↓

Raw Database
```

Perhatikan.

Belum ada AI.

Belum ada Analytics.

---

# Scheduler

Scheduler menentukan kapan Collector bekerja.

Misalnya.

```
Pool List

↓

Setiap

5 menit
```

Atau.

```
Top Pool

↓

Setiap

1 menit
```

Frekuensi dapat berbeda untuk setiap jenis data.

---

# Multi Source

Jangan bergantung pada satu sumber.

Contoh.

```
Provider A

↓

Provider B

↓

Provider C
```

Jika Provider A gagal,

Collector dapat mencoba sumber lain.

---

# Adapter Pattern

Daripada menulis kode berbeda di seluruh sistem,

buat Adapter.

```
Meteora Adapter

↓

DEX Adapter

↓

RPC Adapter
```

Semuanya mengembalikan format data yang sama.

Misalnya.

```json
{
  "pool": "...",
  "tvl": 0,
  "volume24h": 0
}
```

Dengan begitu Processor tidak peduli data berasal dari mana.

---

# Validation

Jangan percaya semua data.

Misalnya.

```
TVL

=

-100
```

Jelas salah.

Atau.

```
APR

=

500000%
```

Perlu diverifikasi.

Validation harus dilakukan sebelum data masuk database.

---

# Retry Mechanism

API bisa gagal.

Misalnya.

```
Attempt 1

↓

Timeout
```

Jangan langsung berhenti.

Coba lagi.

```
Attempt 2
```

Jika masih gagal.

```
Attempt 3
```

Setelah batas tertentu, catat kegagalan dan lanjutkan ke tugas berikutnya.

---

# Exponential Backoff

Jangan mencoba ulang setiap detik.

Contoh.

```
1 detik

↓

2 detik

↓

4 detik

↓

8 detik
```

Pendekatan ini mengurangi beban pada server dan meningkatkan peluang keberhasilan ketika gangguan bersifat sementara.

---

# Logging

Catat semua kejadian penting.

Misalnya.

```
08:00

Fetch Success

SOL-USDC
```

```
08:05

Timeout

BONK-SOL
```

```
08:06

Retry Success
```

Log sangat penting untuk proses debugging dan audit.

---

# Monitoring

Selain log,

buat metrik operasional.

Contoh.

- Jumlah request berhasil.
- Jumlah request gagal.
- Waktu respons rata-rata.
- Pool yang gagal diperbarui.

Dengan monitoring, masalah dapat diketahui lebih cepat.

---

# Idempotency

Kadang Scheduler berjalan dua kali.

Pastikan Collector tidak menghasilkan data ganda yang tidak diinginkan.

Gunakan kombinasi:

```
Pool

+

Timestamp
```

sebagai identitas snapshot jika sesuai dengan desain sistemmu.

---

# Data Freshness

Tidak semua data memiliki umur yang sama.

Misalnya.

```
Harga

1 menit
```

```
TVL

5 menit
```

```
Metadata Pool

1 hari
```

Jangan mengambil semua data dengan interval yang sama jika tidak diperlukan.

---

# Engineer Insight

Collector yang baik tidak mengejar kecepatan maksimum.

Collector mengejar:

- Konsistensi.
- Keandalan.
- Kemudahan pemulihan ketika terjadi kegagalan.

---

# Contoh Workflow

```
Scheduler

↓

Fetch Pool List

↓

Loop Pool

↓

Fetch Data

↓

Validate

↓

Save Snapshot

↓

Next Pool
```

Jika satu pool gagal,

pool lain tetap diproses.

---

# Kesalahan Umum

❌ Menghentikan seluruh proses karena satu API gagal.

✔ Lanjutkan memproses pool lainnya dan catat kegagalannya.

---

❌ Tidak memiliki log.

✔ Setiap kegagalan harus dapat ditelusuri.

---

❌ Mengambil semua data dengan frekuensi yang sama.

✔ Sesuaikan interval dengan karakteristik data.

---

❌ Mengikat seluruh sistem pada satu format API.

✔ Gunakan Adapter Pattern agar mudah mengganti penyedia data.

---

# Ringkasan

Hari ini kita belajar:

✔ Collector memiliki satu tanggung jawab.

✔ Gunakan Scheduler.

✔ Siapkan Retry dan Exponential Backoff.

✔ Validasi data sebelum disimpan.

✔ Bangun sistem monitoring dan logging.

✔ Gunakan Adapter Pattern untuk fleksibilitas.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Collector | Komponen pengambil data |
| Scheduler | Penjadwal proses |
| Adapter Pattern | Menyamakan format dari berbagai sumber |
| Retry | Mencoba ulang permintaan yang gagal |
| Exponential Backoff | Jeda retry yang semakin panjang |
| Idempotency | Operasi yang aman dijalankan lebih dari sekali |
| Data Freshness | Tingkat kebaruan data |

---

# Worksheet

Rancang Collector milikmu.

Tentukan:

1. Sumber data utama.
2. Sumber data cadangan.
3. Interval pengambilan untuk:
   - Harga
   - TVL
   - Volume
   - Metadata
4. Aturan validasi.
5. Aturan retry.
6. Informasi apa saja yang akan dicatat dalam log.

Gambarkan alur kerjanya dalam diagram sederhana.

---

# AI Insight

Dalam arsitektur multi-agent yang pernah kita bahas, Collector bukan bagian dari AI.

Pembagian peran yang lebih sehat adalah:

- **Hermes** → Mengambil dan memvalidasi data.
- **Analytics Engine** → Menghitung indikator dan skor.
- **Luna** → Menjelaskan hasil analisis kepada pengguna.
- **Aspro** → Menggabungkan hasil analisis dengan konteks bisnis atau target operasional.

Dengan pembagian ini, jika suatu hari kamu mengganti model AI atau penyedia data, komponen lain tidak perlu diubah.

---

# Preview Chapter Berikutnya

# Chapter 20 — Analytics Engine

Data sudah terkumpul.

Sekarang kita akan membangun "otak matematika" sistem.

Kita akan mempelajari:

- Cara menghitung indikator turunan.
- Cara membuat pipeline perhitungan yang efisien.
- Cara mendeteksi perubahan tren.
- Cara menghasilkan skor yang konsisten.
- Cara memisahkan Rule Engine dari AI.

Setelah bab ini, sistemmu akan mampu mengubah jutaan snapshot menjadi insight yang siap dijelaskan oleh AI.

