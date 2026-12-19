# 02 — Design System & Identitas Visual

Seluruh token visual di bawah ini diekstrak langsung dari `index-2.html` dengan arah seni **Dark Editorial Think-Tank** (ruang bernapas lega, otoritas hitam-emas, fokus pada keterbacaan esai panjang).

## 1. Logo & Aset Grafis

Identitas logo final menggunakan konsep **A2 — *The Threshold* (*Via Negativa*)**: siluet angsa kaligrafi tanpa mata menghadap ke kanan (proyeksi masa depan), disusun dari kontur leher–dasar dan satu sayap pena tajam yang terpisah ruang negatif (*The Unseen Analyst*), berdiri di atas garis cakrawala dengan dua gema garis tipis di bawah permukaan (*"Between the visible and the inevitable"*), menggunakan tinta datar `#c9a84c` tanpa gradien metalik.

Saat ini di root repositori terdapat:
- `blackswan-blog.svg` (~1.5 KB — `viewBox="0 0 120 120"`, vektor murni datar `#c9a84c`, transparan, siap dipakai sebagai *logomark* utama).
- `favicon.svg` (~1.2 KB — `viewBox="0 0 64 64"`, *logomark* `#c9a84c` di atas kotak membulat obsidian `#070707` dengan garis tepi emas tipis).
- `apple-touch-icon.png` (180×180 px, ~16 KB — latar penuh `#070707` untuk iOS home screen).
- `og-default.png` (1200×630 px, ~181 KB — *thumbnail* standar Open Graph untuk WhatsApp, X, LinkedIn).
- *(Versi SVG lama 748 KB tetap tersimpan aman di riwayat Git.)*

**Status variasi aset:**
- [x] **Logomark (simbol angsa *The Threshold*)** — `blackswan-blog.svg` vektor bersih berukuran **1.5 KB (< 5 KB)**.
- [ ] **Wordmark** — teks `BLACK SWAN` dengan *Cormorant Garamond*, `letter-spacing: 0.18em–0.22em` (diimplementasikan di komponen *Header* Astro).
- [x] **Favicon SVG ringan + Apple Touch Icon** — `favicon.svg` (**1.2 KB**) + `apple-touch-icon.png` (180×180 px, **16 KB**).
- [x] **Default OG Image (1200×630 px)** — `og-default.png` (**181 KB**).

## 2. Palet Warna (Sudah Terdefinisi di `index-2.html`)

### Mode Gelap (Default — `data-theme="dark"`)
| Token CSS | Hex | Fungsi |
| :--- | :--- | :--- |
| `--color-bg` | `#070707` | Latar belakang utama halaman |
| `--color-surface` | `#0e0e0e` | Latar kartu artikel, *mission section*, *footer* |
| `--color-surface-2` | `#141414` | Latar *hover* kartu |
| `--color-divider` | `#272727` | Garis pemisah antar seksi |
| `--color-border` | `#313131` | Garis tepi kartu & *input* |
| `--color-text` | `#ddd9d4` | Teks utama (hangat, tidak menyilaukan seperti `#ffffff`) |
| `--color-text-muted` | `#888480` | Ringkasan, metadata sekunder |
| `--color-text-faint` | `#484440` | Label sangat halus *(cek kontras di layar terang agar tetap terbaca)* |
| `--color-primary` | `#c9a84c` | Aksen emas utama (*gold authority*) |

### Mode Terang (`data-theme="light"`)
- Latar `#f8f6f1` (*warm parchment/paper*), permukaan kartu `#ffffff`, teks utama `#1a1714`, aksen emas gelap `#8a6820`.

### Warna 5 Pilar Kajian
| Pilar | Token | Hex | Cakupan Saat Ini |
| :--- | :--- | :--- | :--- |
| **Sentinel** | `--sentinel` | `#e05252` | Keamanan, Pertahanan & Risiko Strategis *(global & nasional)* |
| **Meridian** | `--meridian` | `#5285e0` | Geopolitik & Hubungan Internasional |
| **Cipher** | `--cipher` | `#9b59b6` | Kebijakan, Regulasi & Tata Kelola |
| **Horizon** | `--horizon` | `#c9a84c` | Proyeksi, Filosofi & Skenario (*Black Swan*) |
| **Signal** | `--signal` | `#3dbf7a` | Data & Riset Terbuka |

- **Keputusan final:** Kelima pilar dipertahankan; cakupan **Sentinel** diperluas dari sekadar militer menjadi **Keamanan, Pertahanan & Risiko Strategis** agar selaras dengan dimensi internasional & nasional.

## 3. Tipografi

- **Display / Heading:** `Cormorant Garamond`, Georgia, serif — bobot `300`, `400`, `600`, `italic` (untuk judul besar, *tagline*, dan kutipan).
- **Body / UI:** `Inter`, sans-serif — bobot `300`, `400`, `500`, `600` (untuk isi artikel, tombol, navigasi).
- **Monospace (rekomendasi tambahan):** `JetBrains Mono` atau `IBM Plex Mono` — khusus untuk nomor edisi, kode pilar, tanggal, dan tabel data.
- **Panjang baris ideal baca:** `max-width: 65ch–72ch` (sudah diterapkan di `index-2.html`).
- **Optimasi:** Saat migrasi ke Astro, pertimbangkan meng-*host* font secara lokal (*self-hosted* via `@fontsource`) agar tidak memanggil Google Fonts eksternal (lebih cepat & lebih ramah privasi).

## 4. Art Direction (Gaya Gambar & Visual Artikel)

Di draf `index-2.html`, gambar masih memakai *placeholder* `picsum.photos`. **Keputusan standar visual:** kombinasi **Opsi A + Opsi C** (tanpa foto stok):
- [x] **Opsi A — Tipografi & Minimalis (default semua artikel):** Kartu artikel fokus pada judul serif, kode pilar, cakupan, dan ringkasan (paling cepat, paling tahan lama, tanpa isu hak cipta gambar).
- [ ] **Opsi B — Monokrom / Duotone Editorial:** *(Tidak dipilih untuk MVP.)*
- [x] **Opsi C — Grafik & Diagram Data Kustom (pendukung):** Khusus untuk artikel yang membutuhkan visualisasi (terutama *Signal* dan *Horizon*), tampilkan peta/grafik/diagram buatan sendiri dalam format SVG/PNG bersih.

## 5. Checklist Aksesibilitas & Kualitas Visual

- [ ] Pastikan kontras warna teks `--color-text-muted` dan `--color-text-faint` tetap nyaman dibaca di mode gelap maupun terang.
- [ ] Pastikan ukuran teks isi di layar HP minimal `16px`.
- [ ] Hormati preferensi `prefers-reduced-motion` (sudah ada di `index-2.html`).
- [ ] Uji tampilan di lebar layar HP (375 px), tablet (768 px), dan desktop (1280–1440 px).
