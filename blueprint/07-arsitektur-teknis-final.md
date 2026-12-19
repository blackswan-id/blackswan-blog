# 07 — Arsitektur Teknis Final (Jalur A Hybrid · Enterprise)

Dokumen ini mengunci seluruh keputusan bahasa pemrograman, *tooling* berbasis Rust, strategi dwibahasa (`id` & `en`), skema URL, keamanan, QA otomatis, dan operasional kelas enterprise untuk **Black Swan**.

---

## 1. Keputusan Stack Utama (Jalur A Hybrid)

| Lapisan | Teknologi / Bahasa | Alasan |
| :--- | :--- | :--- |
| **Engine & UI** | **Astro + TypeScript (`strict: true`)** | Output 100% HTML/CSS statis (*zero-JS by default*), aman, sangat cepat, SEO matang |
| **Package Manager** | **`pnpm`** (dikunci lewat `packageManager` & `engines`) | Isolasi dependensi ketat (*no phantom deps*), cepat, *lockfile* terverifikasi |
| **Runtime** | **Node.js 24 LTS** (dikunci lewat `.nvmrc`) | Terpasang di sistem lokal (`/opt/homebrew/bin/node`) |
| **Lint & Format (TS/JS/JSON/CSS)** | **Biome** *(Rust)* | Pengganti ESLint + Prettier yang sangat cepat dengan 1 konfigurasi ketat |
| **Check & Format (`.astro`)** | **`astro check`** + **Prettier (`prettier-plugin-astro`)** | Menangani sintaks template `.astro` secara resmi tanpa konflik dengan Biome |
| **CSS Pipeline** | **LightningCSS** *(Rust)* + design tokens | *Bundling*, *minifying*, dan *transpiling* CSS modern sesuai `browserslist` |
| **Search (Fase 2)** | **Pagefind** *(Rust → WASM)* | Pencarian statis instan tanpa backend/server, mendukung indeks per bahasa (`id` & `en`) |
| **OG Image Dinamis (Fase 2)** | **Resvg** *(Rust)* + template SVG | Generator `og:image` otomatis per artikel (memerlukan file font `.ttf`/`.otf` lokal, bukan `.woff2`) |
| **Broken Link Checker (CI)** | **Lychee** *(Rust)* | Validasi tautan internal & eksternal otomatis di GitHub Actions |
| **Testing** | **Vitest** (unit) + **Playwright** (E2E & visual smoke) | Memastikan logika data, filter, tema, dan responsivitas tidak regresi |
| **Hosting & Edge** | **Cloudflare Pages** + Web Analytics (*cookieless*) | CDN global, HTTPS/DNSSEC, *preview deploy* per PR, rollback 1-klik |
| **Backend Masa Depan** *(opsional)* | **Rust (`Axum`)** atau Cloudflare Workers | Hanya bila suatu hari dibutuhkan API privat, *paywall*, atau dashboard data dinamis |

---

## 2. Strategi Dwibahasa (`id` & `en`)

- **Bahasa default:** **`id` (Bahasa Indonesia)** — tanpa prefix URL (`prefixDefaultLocale: false`).
- **Bahasa kedua:** **`en` (English)** — dengan prefix `/en/`.
- **Struktur folder konten:**
  ```text
  src/content/analisis/
    id/   # artikel Bahasa Indonesia
    en/   # terjemahan atau artikel Bahasa Inggris
  ```
- **Relasi terjemahan:** setiap artikel menggunakan field opsional `translationKey` di *frontmatter* YAML agar tombol ganti bahasa (`ID | EN`), tag `<link rel="alternate" hreflang="...">`, dan `x-default` otomatis terhubung dengan akurat.
- **Kamus UI terpusat:** `src/i18n/ui.ts` menyimpan seluruh label navigasi, tombol, pesan 404, label *Confidence Level*, dan footer untuk `id` dan `en` (tanpa teks *hardcoded* di komponen).
- **Fallback jujur:** bila sebuah artikel belum tersedia dalam bahasa lain, tombol bahasa tetap berfungsi menuju halaman indeks bahasa tersebut atau menampilkan penanda ringan `"Belum tersedia dalam bahasa ini"`.

---

## 3. Skema URL, Trailing Slash & Redirect

- **`trailingSlash: 'always'`** (dikunci di `astro.config.mjs` dan konsisten pada `<link rel="canonical">`, sitemap, dan RSS).
- **Pola URL datar** (aman jika pilar/kategori artikel suatu saat dikoreksi):
  - Indonesia (default):
    - `/`
    - `/analisis/`
    - `/analisis/[slug]/`
    - `/pilar/[nama]/`
    - `/tentang/`, `/metodologi/`, `/disclaimer/`
    - `/rss.xml`
  - English:
    - `/en/`
    - `/en/analysis/`
    - `/en/analysis/[slug]/`
    - `/en/pillars/[nama]/`
    - `/en/about/`, `/en/methodology/`, `/en/disclaimer/`
    - `/en/rss.xml`
- **Redirect permanen (301):** seluruh perubahan slug lama atau kanonisasi host dikelola lewat `public/_redirects`.

---

## 4. Skema Data, Zona Waktu & Editorial Lifecycle

- **Registry pilar tunggal:** `src/lib/pillars.ts` (satu sumber kebenaran untuk warna, label `id`/`en`, deskripsi, dan urutan).
- **Zona waktu konsisten:** seluruh tanggal publikasi & pembaruan disimpan dan diformat secara eksplisit memakai **ISO 8601 / `Asia/Jakarta` (`+07:00`)** agar tidak bergeser sehari karena UTC.
- **Field tambahan di skema Zod:**
  - `lang: "id" | "en"`
  - `translationKey?: string`
  - `status: "draft" | "published" | "archived"`
  - `series?: string` *(opsional untuk dossier bersambung)*
  - `sources`: array terstruktur `{ title, url, publisher?, accessedDate?, archiveUrl? }` *(opsional `archiveUrl` untuk anti link-rot)*
- **Catatan font Resvg:** simpan `.ttf`/`.otf` (*Cormorant Garamond* & *Inter*, lisensi **SIL OFL**) di `src/assets/fonts/` khusus untuk generator OG image, sementara web tetap memakai `@fontsource` (`.woff2`).

---

## 5. Keamanan, Headers, AI Crawler Policy & Standar Web Platform

### `public/_headers` (Cloudflare Pages)
- **`Content-Security-Policy` (CSP):** ketat (`default-src 'self'`, `script-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`).
  - *Anti-FOUC Theme Toggle:* gunakan file eksternal super kecil `public/theme-init.js` (agar lolos `script-src 'self'` tanpa `'unsafe-inline'`) atau SHA-256 hash eksplisit.
- **`Strict-Transport-Security`:** `max-age=31536000; includeSubDomains; preload`
- **`X-Content-Type-Options`:** `nosniff`
- **`X-Frame-Options`:** `DENY`
- **`Referrer-Policy`:** `strict-origin-when-cross-origin`
- **`Permissions-Policy`:** matikan kamera, mikrofon, geolokasi, pembayaran.
- **Caching:** `/_astro/*` dan font → `public, max-age=31536000, immutable`; HTML → `public, max-age=0, must-revalidate`.

### `public/robots.txt` (Kebijakan Crawler)
- **Izinkan** mesin pencari reguler (Googlebot, Bingbot, DuckDuckBot, dll.) + cantumkan `Sitemap:`.
- **Blokir bot *training* AI:** `GPTBot`, `ClaudeBot`, `anthropic-ai`, `CCBot`, `Google-Extended`, `Applebot-Extended`, `Bytespider`, `Meta-ExternalAgent`.

### File Standar Tambahan
- `public/manifest.webmanifest` (metadata ikon & `theme_color`).
- `public/.well-known/security.txt` (standar pelaporan kerentanan).
- `.env.example` (template variabel lingkungan; URL `site` memakai *env var* agar staging tidak salah mengarah ke domain produksi).
- `ARCHITECTURE.md`, `CHANGELOG.md`, dan `docs/adr/` (*Architecture Decision Records*).

---

## 6. Design System, Aksesibilitas & Print

- **Perbaikan kontras Mode Terang:** naikkan kontras `--color-text-faint` di atas `#f8f6f1` agar seluruh teks memenuhi **WCAG 2.1 AA** (target AAA untuk paragraf baca utama).
- **Tipografi data & elemen kompleks:** tambahkan `JetBrains Mono` / `IBM Plex Mono`, `font-variant-numeric: tabular-nums` pada tabel/tanggal, scroll horizontal halus untuk tabel lebar di HP, *footnotes* dua arah, dan `prefers-reduced-motion`.
- **CSS modern fallback:** tetapkan `browserslist` eksplisit untuk **LightningCSS** serta *fallback* untuk `color-mix(in oklch, ...)` dan `animation-timeline: scroll()`.
- **Print stylesheet (`@media print`):** sembunyikan navigasi/header/footer interaktif, gunakan teks hitam di atas putih, tampilkan URL sumber secara rapi untuk kebutuhan *Save as PDF*.

---

## 7. Quality Gates & Pipeline CI/CD (GitHub Actions)

Setiap Push/PR otomatis menjalankan:
1. `pnpm install --frozen-lockfile`
2. `pnpm run check` (`astro check` + TypeScript strict)
3. `pnpm run lint` (`biome check` + Prettier untuk `.astro`)
4. `pnpm run test` (Vitest unit test)
5. `pnpm run build` (Astro build + LightningCSS + sitemap + RSS)
6. **Lychee** (broken link checker)
7. **Playwright** smoke & visual check (`375px`, `768px`, `1280px`, `1440px`, dark/light mode, switch `ID/EN`)
8. **Lighthouse CI** budget: `Performance ≥ 95`, `Accessibility ≥ 98`, `Best Practices ≥ 98`, `SEO = 100`

*(Preview environment otomatis berjalan per Pull Request di Cloudflare Pages; merge ke `main` memicu deploy produksi immutable dengan rollback 1-klik.)*

---

## 8. Catatan OPSEC Sebelum Push Berikutnya

- [ ] Ganti `git config user.email` lokal dari `blackswan.site@gmail.com` ke alamat GitHub `noreply` resmi sebelum membuat commit produksi.
- [ ] Nonaktifkan *source maps* publik di build produksi.
- [ ] Pastikan `pnpm audit` bebas kerentanan *high/critical* dan aktifkan Dependabot/Renovate.
