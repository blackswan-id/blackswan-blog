# 03 — Arsitektur Situs & Daftar Menu

Prinsip navigasi untuk situs analisis: **ramping, jernih, dan langsung mengantar pembaca ke tulisan**.

## 1. Peta Situs (Sitemap)

| Halaman / Route | Fungsi Utama | Prioritas |
| :--- | :--- | :--- |
| `/` (Beranda) | Hero manifesto, 1 artikel unggulan (*featured*), daftar analisis terbaru, ringkasan 5 pilar, kotak misi, & langganan *briefing* | **MVP** |
| `/analisis/` *(EN: `/en/analysis/`)* | Arsip seluruh tulisan dengan filter **Cakupan (`Internasional` / `Nasional`)**, **Pilar**, dan urutan tanggal | **MVP** |
| `/analisis/[slug]/` *(EN: `/en/analysis/[slug]/`)* | Halaman baca satu artikel lengkap dengan *trailingSlash: 'always'* (detail anatomi di `04-anatomi-artikel-dan-template.md`) | **MVP** |
| `/pilar/[nama]/` *(EN: `/en/pillars/[nama]/`)* | Halaman khusus untuk tiap pilar (`sentinel`, `meridian`, `cipher`, `horizon`, `signal`) | **MVP** |
| `/tentang/` | Filosofi *Black Swan* di balik situs, metodologi kajian, dan penjelasan alasan anonimitas | **MVP** |
| `/metodologi/` | Penjelasan arti *Assessment / Confidence Level* (1–5 bar), standar verifikasi sumber terbuka, dan kebijakan koreksi | **MVP** |
| `/disclaimer/` | Batasan hukum: kajian independen pribadi, bukan nasihat investasi/hukum, tidak mewakili institusi mana pun | **MVP** |
| `/glosarium/` | Ensiklopedia ringkas istilah filosofi *Black Swan* (*Extremistan*, *Fat Tails*, *Antifragile*, *Narrative Fallacy*) | Fase 2 |
| `/cari/` | Pencarian artikel statis super cepat menggunakan **Pagefind** (tanpa backend) | Fase 2 |
| `/kontak/` | Saluran kirim pesan anonim (email khusus proyek atau form *Formspree*) | Fase 2 |
| `/rss.xml` | *Feed* RSS otomatis bagi pembaca yang memakai *RSS Reader* | **MVP** |

## 2. Struktur Menu Header (Navigasi Atas)

Di `index-2.html`, header berisi logo + 5 tautan pilar + tombol *dark/light mode*. Ada dua opsi susunan yang bisa kamu pilih:
- **Opsi 1 (Minimalis & Umum):** `Beranda` · `Analisis` · `Pilar ▾` · `Tentang` · `Metodologi` + ikon *Search* + *Theme Toggle*.
- **Opsi 2 (Berbasis Pilar seperti `index-2.html`):** `Sentinel` · `Meridian` · `Cipher` · `Horizon` · `Signal` + `Tentang` + *Theme Toggle*.

- **Keputusan final:** **Opsi 1** — `Beranda` · `Analisis` · `Pilar ▾` · `Tentang` · `Metodologi` + pengalih bahasa **`ID | EN`** + *Theme Toggle* *(ikon Search ditambahkan di Fase 2 saat Pagefind aktif; pada layar HP masuk ke laci / `mobile-nav`).*

## 3. Struktur Footer (Navigasi Bawah)

Sudah sangat rapi di `index-2.html` dengan 4 kolom:
1. **Kolom 1 — Brand:** Logo, *tagline*, dan *disclaimer* ringkas 2 kalimat.
2. **Kolom 2 — Pilar:** Tautan ke 5 pilar (*Sentinel, Meridian, Cipher, Horizon, Signal*).
3. **Kolom 3 — Navigasi:** Beranda, Semua Tulisan, Tentang, Metodologi, *Briefing Strategis* (Newsletter), RSS.
4. **Kolom 4 — Prinsip:** Standar Verifikasi, Tingkat Keyakinan, Disclaimer, Hubungi Secara Anonim.
5. **Baris paling bawah:** Hak cipta `© 2026 Black Swan` + penanda `Identitas Penulis: Terjaga`.

## 4. Fitur Interaktif yang Dibutuhkan

| Fitur | Cara Implementasi Tanpa Backend | Prioritas |
| :--- | :--- | :--- |
| Toggle Dark / Light Mode | CSS custom properties + `localStorage` | **MVP** |
| Filter Pilar & Cakupan (Internasional/Nasional) | Halaman statis Astro atau filter JS ringan di `/analisis/` | **MVP** |
| Langganan Briefing (Newsletter) | Sambungkan ke **Buttondown**, **Resend**, atau **Formspree** | Fase 2 |
| Pencarian Artikel | **Pagefind** (berjalan otomatis saat *build* Astro) | Fase 2 |
| Analitik Pengunjung Ramah Privasi | **Cloudflare Web Analytics** (*tanpa cookie*) | **MVP** |
| Komentar Pembaca | **Tidak diaktifkan** (menjaga kualitas diskusi & privasi) | Keputusan |
