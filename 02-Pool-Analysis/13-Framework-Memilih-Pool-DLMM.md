---
title: "Chapter 13: Framework Memilih Pool DLMM"
description: "Membangun metode objektif untuk mengevaluasi pool Meteora sebelum menjadi Liquidity Provider."
difficulty: Intermediate
reading_time: 100 minutes
prerequisites:
  - Chapter 1–12
version: 1.0
---

# Chapter 13

# Framework Memilih Pool DLMM

> "LP profesional tidak mencari APR tertinggi.
>
> Mereka mencari rasio risiko dan imbal hasil terbaik."

---

# Learning Objectives

Setelah chapter ini kamu mampu:

✅ Menyusun checklist analisis pool

✅ Membedakan metrik primer dan sekunder

✅ Menghindari jebakan APR tinggi

✅ Memberikan skor awal pada sebuah pool

---

# Pendahuluan

Bayangkan ada tiga pool.

Pool A

```
APR

280%
```

Pool B

```
APR

62%
```

Pool C

```
APR

45%
```

Sebagian besar orang akan memilih

Pool A.

LP profesional justru akan berkata:

> "Saya belum punya cukup data."

---

# Cara Berpikir LP Profesional

Sebelum masuk ke sebuah pool, saya selalu mencoba menjawab lima pertanyaan berikut:

1. Apakah pool ini benar-benar digunakan trader?
2. Apakah APR berasal dari trading fee atau reward?
3. Seberapa besar risiko perubahan harga?
4. Seberapa mudah posisi saya menjadi tidak aktif?
5. Apakah kondisi saat ini kemungkinan bertahan?

Jika lima pertanyaan ini belum terjawab, saya belum mengambil keputusan.

---

# Pilar 1 — Aktivitas Nyata

Pertanyaan pertama:

> Apakah pool hidup?

Indikator utama:

- Volume 24 jam
- Jumlah transaksi (jika tersedia)
- Konsistensi volume beberapa hari

Pool dengan volume tinggi selama satu hari belum tentu menarik jika volume tersebut tidak berulang.

---

# Pilar 2 — Efisiensi Modal

Gunakan rasio:

```
Volume / TVL
```

Contoh:

Pool A

```
Volume = 18M

TVL = 6M

Rasio = 3
```

Pool B

```
Volume = 12M

TVL = 24M

Rasio = 0,5
```

Pool A menunjukkan aktivitas yang lebih tinggi relatif terhadap modal yang terkunci.

---

# Pilar 3 — Sumber APR

Pisahkan APR menjadi dua bagian.

```
Fee APR

+

Reward APR
```

Contoh:

```
Fee APR

18%

Reward APR

120%
```

Apakah angka 138% menarik?

Ya.

Tetapi perlu dipahami bahwa sebagian besar berasal dari insentif, bukan dari aktivitas trading.

Jika insentif berakhir, hasil dapat berubah drastis.

---

# Pilar 4 — Karakter Aset

Tidak semua pasangan token memiliki risiko yang sama.

Contoh sederhana:

Stablecoin

```
USDC / USDT
```

Biasanya:

- volatilitas rendah
- IL relatif kecil

---

Contoh lain:

```
BONK / SOL
```

Potensi:

- volume tinggi
- fee tinggi
- IL juga bisa jauh lebih tinggi

APR tinggi harus selalu dibaca bersama karakter asetnya.

---

# Pilar 5 — Bin Step

Pertanyaan:

> Apakah konfigurasi Bin Step sesuai dengan perilaku aset?

Tidak ada angka universal yang benar.

Yang penting adalah kecocokan antara:

- volatilitas aset,
- aktivitas trader,
- strategi LP.

---

# Pilar 6 — Distribusi Likuiditas

Perhatikan grafik distribusi.

Tanyakan:

- Apakah likuiditas terkonsentrasi hanya pada sedikit bin?
- Apakah ada ruang untuk strategi berbeda?
- Apakah kompetisi fee di sekitar Active Bin sangat padat?

Distribusi ini membantu memahami posisi kita dibanding LP lain.

---

# Pilar 7 — Dynamic Fee

Jangan hanya melihat nilai saat ini.

Lebih penting melihat:

- apakah fee berubah secara wajar,
- apakah meningkat saat aktivitas naik,
- apakah sesuai dengan karakter pool.

---

# Checklist Analisis

Sebelum masuk ke pool, isi checklist berikut.

| Pertanyaan | Ya | Tidak |
|------------|:--:|:------:|
| Volume sehat? | ☐ | ☐ |
| TVL memadai? | ☐ | ☐ |
| Rasio Volume/TVL menarik? | ☐ | ☐ |
| Fee APR dominan? | ☐ | ☐ |
| Reward APR tidak terlalu dominan? | ☐ | ☐ |
| Bin Step sesuai? | ☐ | ☐ |
| Memahami risiko aset? | ☐ | ☐ |
| Memiliki rencana keluar? | ☐ | ☐ |

Semakin banyak jawaban "Ya", semakin layak pool tersebut dianalisis lebih lanjut.

---

# Engineer Insight

Framework ini tidak bertujuan mencari "pool terbaik".

Framework ini bertujuan **mengurangi peluang mengambil keputusan berdasarkan emosi**.

---

# Contoh Analisis

Pool X

```
TVL

8M

Volume

28M

Fee APR

32%

Reward APR

8%
```

Analisis:

✔ Aktivitas tinggi.

✔ Sebagian besar APR berasal dari fee.

✔ Reward hanya pelengkap.

Kesimpulan:

Layak masuk daftar pantauan.

---

Pool Y

```
TVL

900K

Volume

600K

Fee APR

4%

Reward APR

160%
```

Analisis:

Aktivitas trading relatif rendah.

Sebagian besar APR berasal dari reward.

Jika insentif berubah, hasil juga berpotensi berubah.

Kesimpulan:

Perlu kehati-hatian lebih tinggi.

---

# Kesalahan Umum

❌ Hanya melihat APR.

✔ Analisis seluruh struktur pool.

---

❌ Menganggap reward sama dengan trading fee.

✔ Keduanya memiliki karakteristik yang berbeda.

---

❌ Mengabaikan karakter aset.

✔ Risiko pasangan token sama pentingnya dengan metrik pool.

---

# Ringkasan

Hari ini kita belajar:

✔ Gunakan framework, bukan intuisi.

✔ Volume adalah indikator aktivitas.

✔ Fee APR lebih mencerminkan penggunaan nyata dibanding Reward APR.

✔ Volume/TVL membantu mengukur efisiensi.

✔ Risiko aset harus selalu menjadi bagian dari keputusan.

---

# Istilah Penting

| Istilah | Arti |
|---------|------|
| Pool Framework | Kerangka evaluasi pool |
| Fee APR | Pendapatan dari trading |
| Reward APR | Pendapatan dari insentif |
| Opportunity Cost | Biaya kesempatan |
| Volume/TVL | Rasio aktivitas terhadap modal |

---

# Worksheet

Pilih tiga pool DLMM.

Untuk masing-masing, isi tabel berikut.

| Metrik | Pool A | Pool B | Pool C |
|--------|-------:|-------:|-------:|
| TVL | | | |
| Volume 24H | | | |
| Volume/TVL | | | |
| Fee APR | | | |
| Reward APR | | | |
| Bin Step | | | |
| Risiko Aset | Rendah/Sedang/Tinggi | | |
| Kesimpulan | | | |

Setelah itu, urutkan ketiga pool dari yang paling menarik hingga paling tidak menarik, lalu jelaskan alasanmu.

---

# AI Insight

Framework ini bisa diterjemahkan menjadi struktur data sederhana:

```json
{
  "pool": "SOL-USDC",
  "volume_score": 0,
  "tvl_score": 0,
  "fee_quality_score": 0,
  "reward_dependency_score": 0,
  "asset_risk_score": 0,
  "bin_step_score": 0,
  "liquidity_distribution_score": 0,
  "overall_score": 0
}
```

Perhatikan bahwa **`overall_score` bukan input**, tetapi hasil dari kombinasi berbagai metrik.

---

# Preview Chapter Berikutnya

# Chapter 14 — Metrik yang Menipu

Kita akan membahas berbagai jebakan yang sering membuat LP mengambil keputusan yang salah, seperti:

- APR tinggi tetapi profit rendah.
- TVL besar tetapi volume kecil.
- Reward besar yang segera berakhir.
- Volume tinggi akibat aktivitas sesaat.
- Likuiditas terkonsentrasi yang membuat persaingan fee sangat ketat.

Setelah bab ini, kamu akan lebih siap membedakan **pool yang benar-benar menarik** dari pool yang hanya tampak menarik pada pandangan pertama.