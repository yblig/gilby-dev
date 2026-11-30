# gilby.dev

Website portofolio & jasa pembuatan website Gilby. Satu halaman statis (HTML + CSS + JS, tanpa framework), mobile-first, siap deploy di Vercel.

## Kontak

Di `index.html`:

- WhatsApp: `6282135272525` (link `wa.me`) dan `+62 821-3527-2525` (teks tampil)
- Email: `gilbydaniswara2@gmail.com`

## Menambah karya

Salin satu blok `<article class="work">` di bagian `#karya`, ganti gambar (`images/`), judul, deskripsi, tag, dan link. Isi `data-cat` dengan `web` atau `game` buat filter, lalu tambahkan datanya di objek `P` di script (dipakai buat tombol Detail, Main di Sini, dan Cari cepat). Jangan lupa ubah angka di tombol filter.

## File

- `images/01-wordmark.svg`, `02-browser-mark.svg`, `03-hex-badge.svg`: opsi logo
- `images/sdws.jpg`, `images/moonlight.jpg`, `images/nada-tiles.jpg`, `images/balap-kursi-kantor.jpg`: screenshot karya
- `manifest.webmanifest`: biar bisa dipasang di layar utama HP
- `404.html`: halaman kalau link salah
- `favicon.svg`: ikon tab browser
