# 06 — Alur Kerja Tools (Antigravity, Git, Astro & Hosting)

Panduan praktis tentang peran setiap *tool* dan alur kerja harian dari pengembangan awal sampai rilis dan pemeliharaan **Black Swan**.

## 1. Peran Masing-Masing Tool

| Tool | Peran Utama | Kapan Dipakai |
| :--- | :--- | :--- |
| **Antigravity** | Asisten perancangan, *coding*, migrasi Astro, pembuatan komponen UI, review kualitas, dan penyuntingan artikel | Saat merancang arsitektur, membangun/mengubah kode, audit SEO/aksesibilitas, dan merapikan Markdown |
| **Git (lokal)** | Menyimpan riwayat setiap perubahan kode & tulisan, memudahkan *rollback* bila ada kesalahan | Setiap selesai satu perubahan bermakna (1 topik = 1 commit rapi) |
| **GitHub (`blackswan-id/blackswan-blog`)** | Penyimpanan cadangan *remote*, pusat sinkronisasi, dan pemicu *auto-deploy* ke hosting | Setelah commit lokal stabil (`git push`) atau lewat branch + Pull Request |
| **Astro** | *Static Site Generator* yang mengubah file Markdown + komponen UI menjadi HTML/CSS statis super cepat | Saat *build* lokal (`npm run build`), *preview* (`npm run dev`), dan otomatis saat deploy |
| **Cloudflare Pages / Vercel** | Membangun situs otomatis dari GitHub dan menayangkannya ke domain publik lewat CDN + HTTPS | Otomatis setiap kali branch `main` diperbarui di GitHub |

## 2. Status Awal Repositori Lokal Saat Ini

- **Node.js:** v24.22.0 sudah terpasang di `/opt/homebrew/bin/node` (siap dipakai untuk Astro).
- **Remote Git:** `origin` mengarah ke `https://github.com/blackswan-id/blackswan-blog.git`.
- **Sinkronisasi:** branch `main` lokal saat ini **3 commit di depan `origin/main`** (belum di-*push*).
- **Yang perlu dirapikan sebelum mulai kode Astro:**
  - [x] Tambahkan file `.gitignore` (minimal abaikan `node_modules/`, `dist/`, `.astro/`, `.env`, dan `.DS_Store`).
  - [x] Optimasi/ganti `blackswan-blog.svg` (2.3 KB) dan `favicon.svg` (1.8 KB), serta buat `apple-touch-icon.png` dan `og-default.png`.
  - [ ] Sinkronkan commit blueprint & aset ke GitHub (`git push origin main`).

## 3. Alur Tahap Awal — Dari Blueprint ke MVP Astro

1. **Kunci blueprint (`01`–`06`)** — pastikan seluruh poin `[REVISI / PUTUSKAN]` sudah diputuskan.
2. **Inisialisasi Astro di repo** — gunakan *blueprint* folder ini sebagai konteks utama di **Antigravity** untuk membuat struktur:
   ```text
   src/
     components/      # Header, Footer, ArticleCard, ConfidenceMeter, TableOfContents
     content/
       config.ts      # Validasi skema YAML (Zod)
       analisis/      # File artikel Markdown (.md)
     layouts/         # BaseLayout, ArticleLayout
     pages/           # /, /analisis/, /pilar/[nama]/, /tentang/, /metodologi/, /disclaimer/, /rss.xml, 404
     styles/          # tokens.css & global.css (migrasi dari index-2.html)
   public/            # favicon.svg ringan, apple-touch-icon.png, og-default.png, robots.txt
   ```
3. **Arsipkan draf lama** — setelah desain termigrasi penuh, pindahkan `index.html` & `index-2.html` ke arsip atau hapus dari *root* agar tidak bentrok dengan halaman Astro.
4. **Build & uji lokal** — jalankan `npm run dev` untuk pratinjau langsung, lalu `npm run build` dan `npm run preview` untuk memastikan tidak ada error build, tautan rusak, atau masalah tampilan HP/desktop.
5. **Hubungkan hosting** — sambungkan repositori GitHub ke Cloudflare Pages atau Vercel dengan:
   - Build command: `npm run build`
   - Output directory: `dist`
6. **Sambungkan domain & cek pra-rilis** — aktifkan HTTPS, hapus `noindex`, cek `sitemap.xml`, `robots.txt`, `/rss.xml`, dan tampilan `og:image`.

## 4. Alur Harian — Menulis & Menerbitkan Artikel Baru

1. **Buat draf baru:** salin template dari [04-anatomi-artikel-dan-template.md](./04-anatomi-artikel-dan-template.md) ke `src/content/analisis/judul-artikel.md` dengan `draft: true`.
2. **Tulis & periksa sumber:** pastikan seluruh klaim faktual memiliki rujukan terbuka, pilih `pillar`, `scope`, `confidence`, dan lensa Taleb yang relevan.
3. **Pratinjau lokal:** cek tampilan di `npm run dev` (judul 2 baris, daftar isi otomatis, tabel, *Key Thesis*, mode gelap & terang).
4. **Terbitkan:** ubah `draft: false`, lalu simpan dan kirim ke GitHub:
   - `git add src/content/analisis/judul-artikel.md`
   - `git commit -m "content: terbitkan analisis <judul-ringkas>"`
   - `git push origin main`
5. **Deploy otomatis:** Cloudflare Pages / Vercel akan mem-build ulang situs dalam ±1 menit.

## 5. Alur Revisi / *Post-Mortem*

Saat perkembangan nyata menuntut pembaruan analisis:
1. Jangan menghapus argumen awal.
2. Perbarui field `updated:` di *frontmatter* YAML.
3. Tambahkan entri bertanggal di bagian `## Catatan Revisi (Post-Mortem)`.
4. Commit dengan awalan `content:` atau `fix:` (mis. `content: tambah post-mortem analisis <judul>`).

## 6. Konvensi Pesan Commit (Ringkas)

- `docs:` — perubahan dokumen blueprint, README, atau panduan.
- `feat:` — penambahan halaman atau fitur baru (mis. filter, pencarian, RSS).
- `fix:` — perbaikan bug tampilan, kontras, tautan rusak, atau typo kode.
- `content:` — artikel baru atau revisi/*post-mortem* artikel.
- `chore:` — pembaruan dependensi, `.gitignore`, optimasi aset, atau konfigurasi build.
