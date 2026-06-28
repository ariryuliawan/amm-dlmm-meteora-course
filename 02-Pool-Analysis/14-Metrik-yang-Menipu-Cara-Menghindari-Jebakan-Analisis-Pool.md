---
title: "Chapter 14: Metrik yang Menipu: Cara Menghindari Jebakan Analisis Pool"
description: "Belajar mengenali metrik yang terlihat menarik tetapi dapat menghasilkan keputusan yang buruk."
difficulty: Intermediate
reading_time: 100 minutes
prerequisites:
  - Chapter 1–13
version: 1.0
---

# Chapter 14

# Metrik yang Menipu

> "Data tidak pernah berbohong.
>
> Tetapi cara kita menafsirkan data sering kali salah."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Mengenali metrik yang sering menyesatkan

✅ Memahami hubungan antar metrik

✅ Menghindari FOMO terhadap APR tinggi

✅ Menilai kualitas aktivitas sebuah pool

---

# Pendahuluan

Misalkan ada dua pool.

Pool A

```
APR

320%
```

Pool B

```
APR

58%
```

Sebagian besar LP baru memilih Pool A.

LP profesional justru bertanya:

> "APR itu berasal dari mana?"

Pertanyaan ini terdengar sederhana.

Tetapi bisa menyelamatkan modalmu.

---

# Jebakan 1

## APR Tinggi

APR adalah hasil.

Bukan penyebab.

APR tinggi dapat muncul karena:

- volume memang sangat tinggi,
- TVL sangat kecil,
- reward sedang besar,
- aktivitas sementara.

Tanpa mengetahui penyebabnya,

APR hampir tidak memiliki makna.

---

# Contoh

Pool Alpha

```
Fee APR

220%

Reward

0%
```

Pool Beta

```
Fee APR

8%

Reward

212%
```

Keduanya memiliki APR yang mirip.

Tetapi sumbernya sangat berbeda.

Pool Alpha didorong oleh aktivitas trading.

Pool Beta sangat bergantung pada insentif.

---

# Jebakan 2

## TVL Besar

TVL besar sering dianggap aman.

Belum tentu.

Misalkan.

Pool A

```
TVL

100 juta

Volume

5 juta
```

Pool B

```
TVL

8 juta

Volume

24 juta
```

Pool B memiliki aktivitas yang jauh lebih tinggi relatif terhadap ukuran pool.

TVL harus selalu dibaca bersama Volume.

---

# Jebakan 3

## Volume Tinggi Satu Hari

Bayangkan.

Hari Senin

```
Volume

40 juta
```

Hari Selasa

```
2 juta
```

Hari Rabu

```
1 juta
```

Hari Kamis

```
900 ribu
```

Apakah volume 40 juta mewakili kondisi normal?

Belum tentu.

Selalu lihat tren beberapa hari atau beberapa minggu, bukan hanya satu hari.

---

# Jebakan 4

## Reward Besar

Reward adalah bonus.

Bukan mesin utama.

Jika sebuah pool memperoleh:

```
Fee APR

5%

Reward APR

180%
```

Maka pertanyaan berikutnya adalah:

> "Kapan program reward ini berakhir?"

Strategi yang hanya mengandalkan insentif perlu dipantau lebih sering.

---

# Jebakan 5

## Volume Tidak Selalu Berarti Profit

Misalnya.

Volume

```
100 juta
```

Kedengarannya luar biasa.

Tetapi jika:

- TVL sangat besar,
- banyak LP berbagi fee,
- distribusi likuiditas sangat padat,

maka bagian fee yang diterima setiap LP bisa tetap kecil.

Volume tinggi adalah syarat penting, tetapi bukan satu-satunya faktor.

---

# Jebakan 6

## Pair Token

Dua pool memiliki Fee APR yang sama.

Pool A

```
USDC / USDT
```

Pool B

```
MEME / SOL
```

Secara angka mungkin mirip.

Namun profil risikonya berbeda.

Volatilitas aset memengaruhi peluang dan risiko LP.

---

# Jebakan 7

## Pool Baru

Pool baru sering menawarkan APR tinggi.

Hal yang perlu diperiksa:

- apakah token sudah memiliki pasar yang cukup aktif?
- apakah volume berasal dari pengguna nyata?
- apakah likuiditas cukup dalam?
- apakah ada ketergantungan besar pada insentif?

Pool baru bukan berarti buruk, tetapi memerlukan analisis tambahan.

---

# Engineer Insight

Semakin sedikit data historis,

semakin besar ketidakpastian.

Ketidakpastian bukan berarti harus dihindari.

Tetapi berarti keputusan memerlukan margin keamanan yang lebih besar.

---

# Hubungan Antar Metrik

Kesalahan paling umum adalah membaca metrik secara terpisah.

Padahal metrik saling berkaitan.

Contoh sederhana:

```
Volume
      ↓
Trading Fee
      ↓
Fee APR
      ↓
Potensi Pendapatan
```

Sedangkan:

```
TVL
      ↓
Jumlah LP Berbagi Fee
      ↓
Pendapatan per LP
```

Melihat satu angka tanpa konteks dapat menghasilkan kesimpulan yang keliru.

---

# Cara Membaca Dashboard

Urutan yang saya sarankan:

1. Pair Token
2. Volume
3. TVL
4. Volume/TVL
5. Fee APR
6. Reward APR
7. Bin Step
8. Distribusi Likuiditas
9. Dynamic Fee
10. Riwayat Aktivitas

APR saya letakkan setelah Volume dan TVL karena APR adalah konsekuensi dari aktivitas pool.

---

# Checklist Anti-FOMO

Sebelum masuk ke pool, tanyakan:

- Apakah saya memahami sumber APR?
- Apakah volume terlihat konsisten?
- Apakah saya memahami risiko pasangan token?
- Apakah saya memiliki alasan selain "APR tinggi"?

Jika jawaban terakhir adalah "tidak", sebaiknya lanjutkan analisis sebelum mengambil keputusan.

---

# Kesalahan Umum

❌ APR tinggi = pasti lebih baik.

✔ Belum tentu.

---

❌ TVL besar = selalu aman.

✔ Tidak selalu.

---

❌ Reward = keuntungan permanen.

✔ Tidak.

---

❌ Volume satu hari mewakili kondisi normal.

✔ Belum tentu.

---

# Ringkasan

Hari ini kita belajar:

✔ Jangan membaca satu metrik secara terpisah.

✔ APR harus dipahami sumbernya.

✔ Volume perlu dilihat trennya.

✔ TVL harus dibandingkan dengan Volume.

✔ Reward bukan pengganti aktivitas trading.

✔ Risiko aset tetap menjadi bagian penting dari analisis.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| False Signal | Sinyal yang tampak menarik tetapi menyesatkan |
| Incentive APR | APR dari insentif |
| Sustainable Yield | Pendapatan yang lebih berkelanjutan |
| Historical Trend | Pola data dari waktu ke waktu |

---

# Worksheet

Pilih dua pool dengan Total APR yang hampir sama.

Isi tabel berikut:

| Metrik | Pool A | Pool B |
|--------|-------:|-------:|
| TVL | | |
| Volume | | |
| Fee APR | | |
| Reward APR | | |
| Volume/TVL | | |
| Karakter Aset | | |
| Kesimpulan | | |

Kemudian jawab:

1. Pool mana yang lebih bergantung pada insentif?
2. Pool mana yang lebih banyak menghasilkan fee dari aktivitas trading?
3. Jika reward dihentikan besok, bagaimana pendapatmu terhadap masing-masing pool?

---

# AI Insight

Bab ini sangat penting untuk AI.

Mengapa?

Karena AI yang hanya mengurutkan berdasarkan APR akan menghasilkan rekomendasi yang buruk.

AI perlu mampu membedakan:

- sinyal yang kuat,
- sinyal yang lemah,
- dan sinyal yang menyesatkan.

Salah satu pendekatan adalah memberikan **penalti** pada metrik yang bergantung pada kondisi sementara, misalnya ketika porsi Reward APR jauh lebih besar daripada Fee APR atau ketika volume melonjak secara tidak biasa tanpa pola yang konsisten.

---

# Preview Chapter Berikutnya

# Chapter 15 — Pool Scoring Engine v1

Di bab ini kita akan mulai membangun sistem penilaian numerik.

Kita akan:

- menentukan bobot setiap metrik,
- menghitung skor kualitas pool,
- menghitung skor risiko,
- menghasilkan skor akhir yang dapat digunakan oleh manusia maupun AI.

Inilah awal dari **AI Pool Analyzer** yang sesungguhnya.