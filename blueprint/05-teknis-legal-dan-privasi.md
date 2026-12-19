# 05 — Teknis, Legal, SEO & Privasi (OPSEC)

Dokumen ini merangkum kesiapan teknis produksi, batasan hukum, SEO, serta standar anonimitas (*OPSEC*) penulis untuk **Black Swan**.

## 1. Domain, DNS & Hosting

- **Domain kustom:** `[REVISI / PUTUSKAN]` — tentukan nama domain utama (mis. `.id`, `.org`, `.com`, atau `.press`) dan siapkan cadangan registrar yang mendukung **WHOIS privacy** penuh.
- **Hosting statis (keputusan final):** **Cloudflare Pages** (gratis, CDN global cepat, mudah dipadukan dengan Cloudflare DNS & Cloudflare Web Analytics tanpa cookie).
- **Keamanan dasar domain:**
  - [ ] Aktifkan HTTPS/SSL otomatis (*Always Use HTTPS*).
  - [ ] Pasang *security headers* standar (`X-Content-Type-Options`, `Referrer-Policy`, `Content-Security-Policy` dasar, `Permissions-Policy`) melalui file `_headers` (Cloudflare Pages) atau `vercel.json`.
  - [ ] Aktifkan 2FA (TOTP/Passkey) pada akun registrar domain, GitHub, dan hosting.

## 2. Kesiapan SEO & Indeksasi

Kondisi repo saat ini: halaman [index.html](../index.html) masih memiliki `<meta name="robots" content="noindex, nofollow">` (sesuai untuk halaman *coming soon*).

Saat migrasi ke situs penuh & siap rilis:
- [ ] Ganti/hapus `noindex, nofollow` pada halaman publik (sisakan `noindex` hanya untuk halaman *draft* atau pencarian internal jika ada).
- [ ] Pasang `<link rel="canonical">` di setiap halaman.
- [ ] Sediakan `sitemap.xml` otomatis (via `@astrojs/sitemap`) dan `robots.txt` produksi.
- [ ] Lengkapi meta **Open Graph** & **Twitter Card** (`og:title`, `og:description`, `og:url`, `og:image` 1200×630 px, `og:type: article` untuk halaman tulisan).
- [ ] Tambahkan *structured data* **JSON-LD** (`WebSite` di beranda, `Article` di halaman analisis).
- [ ] Sediakan `/rss.xml` otomatis (`@astrojs/rss`).
- [ ] Daftarkan domain ke **Google Search Console** dan **Bing Webmaster Tools** hanya setelah *launch* (pakai akun email khusus proyek).

## 3. Analitik & Privasi Pengunjung

- **Prinsip:** Tanpa pelacakan invasif, tanpa banner cookie yang mengganggu pembaca.
- **Rekomendasi:** **Cloudflare Web Analytics** (*cookieless*, ringan, cukup untuk melihat halaman paling dibaca dan sumber rujukan).
- **Font:** *Self-host* via `@fontsource` agar browser pembaca tidak mengirim permintaan ke server pihak ketiga (Google Fonts).
- **Newsletter (Fase 2):** Bila form *briefing* diaktifkan (menggantikan simulasi `handleSubscribe` di `index-2.html`), pilih penyedia ramah privasi seperti **Buttondown** atau **Resend** dan cantumkan pernyataan singkat bahwa email hanya dipakai untuk mengirim *briefing*.

## 4. Legal & Batasan Kajian (*Disclaimer*)

Wajib tampil jelas di halaman `/disclaimer/` dan diringkas 2 kalimat di footer:
- [ ] **Kajian independen pribadi:** Seluruh tulisan merupakan analisis berbasis sumber terbuka (*open-source*) dan tidak mewakili institusi, pemerintah, korporasi, atau partai politik mana pun.
- [ ] **Bukan nasihat profesional:** Konten bukan nasihat investasi, keuangan, hukum, keamanan operasional, atau rekomendasi resmi kebijakan.
- [ ] **Batas akurasi & pembaruan:** Analisis menyertakan tingkat keyakinan (*Confidence Level*) dan dapat direvisi melalui *Log Revisi / Post-Mortem* bila fakta baru muncul.
- [ ] **Hak cipta & sitasi:** Tentukan apakah kutipan/reproduksi ulang diizinkan dengan atribusi (mis. CC BY-NC-SA 4.0) atau semua hak dilindungi.
- [ ] **Sumber & kutipan:** Selalu tautkan sumber terbuka yang bisa diverifikasi dan hindari mengunggah dokumen bocoran/terklasifikasi.

## 5. OPSEC & Anonimitas Penulis (*The Unseen Analyst*)

- **Identitas Git saat ini:** Commit lokal tercatat menggunakan `blackswan-id <blackswan.site@gmail.com>`.
  - [ ] **Keputusan final:** Beralih ke email `noreply` bawaan GitHub (`ID+blackswan-id@users.noreply.github.com`) pada konfigurasi lokal repositori agar alamat email proyek tidak terekspos di riwayat commit publik berikutnya. *(Ambil alamat persisnya dari GitHub → Settings → Emails.)*
- **Email kontak proyek (bila ada):** Gunakan email terenkripsi terpisah (mis. Proton Mail / Tuta) yang tidak pernah dihubungkan ke nomor HP atau email pribadi.
- **Metadata file aset:** Sebelum mengunggah gambar/PDF buatan sendiri ke repositori publik, bersihkan metadata **EXIF / Author / GPS** dari file tersebut.
- **Pemisahan akun:** Gunakan browser/profil terpisah untuk login ke GitHub `blackswan-id`, registrar domain, dan platform hosting.
- **Gaya penulisan:** Hindari menyisipkan detail pengalaman pribadi, jadwal rutin, atau lokasi spesifik yang bisa mengungkap identitas (*doxxing*).

## 6. Kesiapan Bank Konten Awal (Pra-Launch)

- [ ] Siapkan **3–5 artikel perdana** yang mencakup minimal 3 pilar berbeda agar situs tidak terlihat kosong saat pertama kali dibuka.
- [ ] Pastikan minimal 1 artikel berstatus `featured: true` (ditampilkan di hero/unggulan beranda).
- [ ] Verifikasi seluruh tautan sumber eksternal dan ejaan istilah sebelum mengubah `draft: true` menjadi `draft: false`.
