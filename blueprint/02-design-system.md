# 02 — Design System & Identitas Visual

Seluruh token visual di bawah ini diekstrak langsung dari `index-2.html` dengan arah seni **Dark Editorial Think-Tank** (ruang bernapas lega, otoritas hitam-emas, fokus pada keterbacaan esai panjang).

## 1. Logo & Aset Grafis

Saat ini di root repositori terdapat:
- `blackswan-blog.svg` (~748 KB)
- `favicon.svg` (~748 KB)
- Ikon SVG *inline* angsa hitam minimalis di `index.html` dan `index-2.html` (`viewBox="0 0 60 60"`).

**Variasi yang perlu disiapkan:**
- [ ] **Logomark (simbol angsa saja)** — pakai SVG vektor bersih berukuran **< 5 KB** untuk *header* dan *favicon*.
- [ ] **Wordmark** — teks `BLACK SWAN` dengan *Cormorant Garamond*, `letter-spacing: 0.18em–0.22em`.
- [ ] **Favicon PNG/ICO + Apple Touch Icon** — ganti `favicon.svg` 748 KB dengan SVG ringan + `apple-touch-icon.png` (180×180 px).
- [ ] **Default OG Image (1200×630 px)** — *thumbnail* standar saat tautan website dibagikan ke WhatsApp, X, atau LinkedIn.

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
| **Sentinel** | `--sentinel` | `#e05252` | Pertahanan & Militer |
| **Meridian** | `--meridian` | `#5285e0` | Geopolitik & HI |
| **Cipher** | `--cipher` | `#9b59b6` | Kebijakan & Regulasi |
| **Horizon** | `--horizon` | `#c9a84c` | Proyeksi & Skenario (*Black Swan*) |
| **Signal** | `--signal` | `#3dbf7a` | Data & Riset Terbuka |

- **[REVISI / PUTUSKAN]:** Di file `index-2.html`, `Sentinel` masih berfokus sangat kuat pada militer/pertahanan. Pastikan apakah kelima pilar ini sudah pas untuk filosofi *Black Swan* internasional & nasional, atau ada pilar yang ingin diganti namanya (misalnya menambah unsur ekonomi/teknologi atau filosofi).

## 3. Tipografi

- **Display / Heading:** `Cormorant Garamond`, Georgia, serif — bobot `300`, `400`, `600`, `italic` (untuk judul besar, *tagline*, dan kutipan).
- **Body / UI:** `Inter`, sans-serif — bobot `300`, `400`, `500`, `600` (untuk isi artikel, tombol, navigasi).
- **Monospace (rekomendasi tambahan):** `JetBrains Mono` atau `IBM Plex Mono` — khusus untuk nomor edisi, kode pilar, tanggal, dan tabel data.
- **Panjang baris ideal baca:** `max-width: 65ch–72ch` (sudah diterapkan di `index-2.html`).
- **Optimasi:** Saat migrasi ke Astro, pertimbangkan meng-*host* font secara lokal (*self-hosted* via `@fontsource`) agar tidak memanggil Google Fonts eksternal (lebih cepat & lebih ramah privasi).

## 4. Art Direction (Gaya Gambar & Visual Artikel)

Di draf `index-2.html`, gambar masih memakai *placeholder* `picsum.photos`. Sebelum *launch*, putuskan satu standar visual yang seragam:
- [ ] **Opsi A — Tipografi & Minimalis (tanpa foto):** Kartu artikel fokus pada judul serif, kode pilar, dan ringkasan (paling cepat, paling tahan lama, tanpa isu hak cipta gambar).
- [ ] **Opsi B — Monokrom / Duotone Editorial:** Semua foto atau ilustrasi diberi filter hitam-putih gelap + *tint* emas tipis agar menyatu dengan tema situs.
- [ ] **Opsi C — Grafik & Diagram Data Kustom:** Khusus untuk artikel *Signal* dan *Horizon*, tampilkan peta/grafik buatan sendiri (SVG/PNG bersih).

## 5. Checklist Aksesibilitas & Kualitas Visual

- [ ] Pastikan kontras warna teks `--color-text-muted` dan `--color-text-faint` tetap nyaman dibaca di mode gelap maupun terang.
- [ ] Pastikan ukuran teks isi di layar HP minimal `16px`.
- [ ] Hormati preferensi `prefers-reduced-motion` (sudah ada di `index-2.html`).
- [ ] Uji tampilan di lebar layar HP (375 px), tablet (768 px), dan desktop (1280–1440 px).
