# Blueprint Persiapan Website — BLACK SWAN

Folder ini berisi rincian lengkap semua hal yang perlu dikunci sebelum mulai membangun kode website berbasis **Git** (misalnya dengan **Astro**). Sebagian keputusan awal sudah diekstrak dari draf `index.html` dan `index-2.html` yang ada di repositori ini agar kamu tinggal meninjau, mengoreksi, atau melengkapinya.

## Daftar Dokumen Blueprint

1. **`01-filosofi-dan-identitas.md`** — Filosofi nama *Black Swan*, *tagline*, *positioning*, target pembaca, *tone of voice*, dan kebijakan anonimitas.
2. **`02-design-system.md`** — Logo & aset SVG, palet warna (*dark* & *light mode*), warna 5 pilar, tipografi, *spacing*, dan *art direction*.
3. **`03-arsitektur-dan-menu.md`** — *Sitemap*, menu *header/footer*, pemetaan halaman MVP vs Fase 2, dan fitur interaktif.
4. **`04-anatomi-artikel-dan-template.md`** — Anatomi halaman baca artikel, sistem *Confidence/Assessment*, skema *frontmatter* YAML, dan template tulisan Markdown.
5. **`05-teknis-legal-dan-privasi.md`** — Domain, *disclaimer* kajian independen, OPSEC/privasi penulis, SEO, dan kesiapan bank konten awal.
6. **`06-alur-tools-antigravity-git.md`** — Panduan kapan menggunakan **Antigravity**, **Git & GitHub**, **Astro**, dan **Cloudflare Pages / Vercel** dari awal sampai *launch*.

## Status Kesiapan Saat Ini

- [x] Nama & konsep dasar (*Black Swan*) sudah ada di `index.html` dan `index-2.html`.
- [x] Palet warna, tipografi, dan 5 pilar kajian sudah terdefinisi di `index-2.html`.
- [x] Repositori Git lokal sudah aktif (`.git`).
- [ ] Tinjau ulang fokus cakupan (Internasional & Nasional) pada deskripsi 5 pilar di `01-filosofi-dan-identitas.md`.
- [ ] Optimasi ukuran file `favicon.svg` dan `blackswan-blog.svg` (saat ini ~748 KB).
- [ ] Kunci daftar menu final & halaman MVP di `03-arsitektur-dan-menu.md`.
- [ ] Siapkan 3–5 artikel perdana memakai template di `04-anatomi-artikel-dan-template.md`.
- [ ] Pilih tech stack (*Astro* direkomendasikan) lalu mulai migrasi di **Antigravity**.

## Cara Menggunakan Folder Ini

1. Buka satu per satu file di atas (bisa di Antigravity atau editor Markdown biasa).
2. Ubah tanda `[ ]` menjadi `[x]` atau edit bagian yang bertanda **`[REVISI / PUTUSKAN]`** sesuai keinginanmu.
3. Simpan perubahan ke Git dengan commit khusus dokumentasi, misalnya: `git commit -m "docs: lengkapi blueprint website black swan"`.
4. Setelah seluruh poin kunci selesai, file-file di folder ini bisa langsung kamu jadikan konteks utama (*prompt*) di **Antigravity** untuk men-generate struktur kode **Astro**.
