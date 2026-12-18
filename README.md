# 💰 Catatan Kewangan

Aplikasi pencatat kewangan peribadi dalam **Bahasa Melayu** dengan dashboard spending yang berwarna-warni. Ditulis dalam **satu fail HTML** tanpa pelayan atau pemasangan.

![Pratonton Catatan Kewangan](images/preview.svg)

*Gambar ilustrasi dengan data contoh.*

## Ciri-ciri

- **Dashboard**: kad ringkasan (baki, pendapatan, perbelanjaan, purata belanja sehari), carta donut belanja ikut kategori dan carta bar belanja harian.
- **Tambah transaksi**: rekod belanja atau pendapatan dalam RM dengan kategori, tarikh dan nota.
- **Scan resit dengan AI**: ambil gambar resit dan jumlah, kategori, tarikh serta nama kedai diisi secara automatik (perlu disemak sebelum disimpan).
- **Bajet bulanan**: bar kemajuan yang bertukar kuning pada 80% dan merah apabila melebihi bajet.
- **Rekod**: senarai transaksi dengan tapisan kategori, carian nota dan butang padam.
- **Navigasi bawah** dengan tiga tab: Dashboard, Tambah dan Rekod.
- Reka bentuk responsif untuk telefon, serta sokong mod terang dan gelap.

## Cara guna

1. Buka `index.html` dalam pelayar, atau layari versi GitHub Pages.
2. Pergi ke tab **Tambah** dan masukkan transaksi.
3. Lihat ringkasan di tab **Dashboard** dan tukar bulan di bahagian atas.

## Penyimpanan data

Semua data disimpan dalam **localStorage** pelayar pada peranti anda sendiri. Data tidak dihantar ke mana-mana pelayan, tetapi tidak dipindahkan antara peranti atau pelayar.

## Nota tentang scan resit

Ciri scan resit AI hanya berfungsi apabila aplikasi dibuka melalui pautan Claude (claude.ai) kerana ia menggunakan akses AI di sana. Di GitHub Pages atau fail tempatan, kad scan disembunyikan dan bahagian lain berfungsi seperti biasa.

## Teknologi

HTML, CSS dan JavaScript asli. Carta dilukis dengan SVG, tanpa pustaka luar.
