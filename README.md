Studio Animasi 9:16 Visual — Pakej PWA
======================================

Fail dalam pakej ini:
- index.html            (aplikasi utama + butang Pasang App)
- manifest.webmanifest  (metadata PWA)
- sw.js                 (service worker cache offline)
- icon-192.png          (ikon aplikasi 192x192)
- icon-512.png          (ikon aplikasi 512x512)

Cara pasang sebagai aplikasi (PWA):
1. Muat naik semua fail dalam folder ini ke mana-mana hos HTTPS percuma
   (contoh: GitHub Pages, Netlify, Vercel, atau Cloudflare Pages)
   atau jalankan secara lokal: python3 -m http.server 8080
2. Buka pautan dalam Chrome/Edge (Android/Desktop) atau Safari (iPhone/iPad).
3. Tekan butang "Pasang App" (atau Kongsi -> Tambah ke Skrin Utama di iOS).
