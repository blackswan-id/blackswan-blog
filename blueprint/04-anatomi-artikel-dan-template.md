# 04 — Anatomi Halaman Artikel & Template Konten

Setiap tulisan akan disimpan sebagai file **Markdown (`.md`)** di dalam Git (misalnya `src/content/analisis/judul-tulisan.md`). Dengan standar yang jelas, semua artikel otomatis tampil konsisten.

## 1. Anatomi Halaman Baca Artikel

Urutan elemen dari atas ke bawah:
1. **Breadcrumb & Meta Atas:** `Analisis / [Pilar] / [Internasional atau Nasional]`.
2. **Judul & Subjudul (Lead):** Font *Cormorant Garamond* besar, tajam, maksimal 2 baris.
3. **Baris Metadata:** Tanggal terbit, tanggal pembaruan terakhir (jika ada revisi), estimasi waktu baca, dan **Assessment / Confidence Level** (skala 1–5 bar seperti di `index-2.html`).
4. **Kotak Ringkasan Eksekutif (*Key Thesis*):** 2–3 kalimat inti argumen bagi pembaca sibuk.
5. **Daftar Isi Otomatis (*Table of Contents*):** Mengambil heading `##` dan `###` (melayang di sisi layar pada desktop).
6. **Isi Utama Analisis:** Teks esai, *blockquote* kutipan sumber, tabel perbandingan, dan catatan kaki (*footnotes*).
7. **Lensa Black Swan / Skenario:** Sub-bagian khusus yang merangkum bias yang diabaikan, faktor pemicu (*trigger*), atau implikasi jangka panjang.
8. **Log Revisi / Post-Mortem (Opsional):** Jika di kemudian hari kejadian nyata berkembang berbeda, catat pembaruannya di sini tanpa menghapus argumen awal (membuktikan integritas analisis).
9. **Daftar Sumber & Referensi:** Tautan sumber terbuka yang bisa diverifikasi publik.
10. **Artikel Terkait:** 2–3 tulisan lain dari pilar atau tag filosofi yang sama.

## 2. Standar Skema Tingkat Keyakinan (`confidence`)

| Skor | Label | Warna | Definisi |
| :--- | :--- | :--- | :--- |
| `5` | `SANGAT KUAT` | Hijau (`--signal`) | Didukung data primer ganda/dokumen resmi yang konsisten |
| `4` | `KUAT` | Hijau (`--signal`) | Bukti terbuka memadai dengan asumsi minor yang jelas |
| `3` | `SEDANG` | Emas (`--horizon`) | Terdapat indikator kuat, namun masih ada celah data penting |
| `2` | `RENDAH` | Merah (`--sentinel`) | Hipotesis awal / sinyal lemah (*early warning*) |
| `1` | `SPEKULATIF` | Merah (`--sentinel`) | Eksplorasi skenario ekstrem (*wild card / tail risk*) |

## 3. Standar Frontmatter YAML (Untuk Astro Content Collections)

Salin blok ini di bagian paling atas setiap artikel Markdown baru:

```yaml
---
title: "Judul Analisis yang Tajam dan Presisi"
subtitle: "Satu kalimat penjelas yang memancing pertanyaan struktural."
date: 2026-12-20
updated: 2026-12-20
scope: "internasional" # pilihan: "internasional" | "nasional" | "keduanya"
pillar: "horizon"      # pilihan: "sentinel" | "meridian" | "cipher" | "horizon" | "signal"
confidence: 3          # skala 1 sampai 5
confidenceLabel: "SEDANG"
tags: ["black-swan", "extremistan", "geopolitik"]
featured: false
draft: true            # ubah ke false saat siap dipublikasikan
sourcesCount: 5
readingTime: 10
---
```

## 4. Template Isi Artikel (Siap Pakai)

```markdown
> **Key Thesis:** Ringkas argumen utamamu dalam 2–3 kalimat tegas di sini. Apa yang dilihat mayoritas orang, dan apa titik buta struktural yang mereka lewatkan?

## Konteks & Konsensus Saat Ini
Jelaskan fakta dasar dari peristiwa internasional/nasional yang dibahas dan narasi arus utama yang beredar.

## Lensa Filosofi Black Swan
Bedah masalahnya menggunakan 1–2 lensa kerangka Taleb yang paling relevan:
- **Extremistan vs Mediocristan:** apakah risikonya linear/normal atau *fat-tailed*?
- **Antifragility:** apakah sistem/kebijakan menjadi rapuh, *robust*, atau menguat dari guncangan?
- **Skin in the Game:** siapa yang mengambil keputusan, dan siapa yang menanggung risikonya?
- **Via Negativa:** hal apa yang perlu dikurangi/dihilangkan agar kerapuhan menurun?
- *(Pendukung)* **Narrative Fallacy / Lindy Effect:** bias narasi pasca-kejadian atau uji daya tahan historis.

## Implikasi Strategis (Orde Pertama & Kedua)
- **Dampak Langsung:** ...
- **Dampak Jangka Menengah/Panjang:** ...
- **Implikasi bagi Konteks Nasional / Indonesia:** ...

## Skenario & Indikator Pemantau
Uraikan 2–3 kemungkinan arah perkembangan beserta indikator nyata (*tripwire*) yang patut dipantau.

## Catatan Revisi (Post-Mortem)
*(Kosongkan saat rilis pertama; isi hanya jika ada pembaruan data atau koreksi di kemudian hari.)*

## Sumber & Referensi
1. [Nama Dokumen / Sumber Primer](https://contoh.com) — keterangan singkat tahun/data.
```
