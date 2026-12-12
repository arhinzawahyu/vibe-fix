---
name: vibe-fix
description: "Perbaikan menyeluruh aplikasi web yang terasa lambat atau tampil seperti buatan AI. Mengukur LCP/INP/CLS dulu, lalu menyapu 65 poin: database, API, delivery, gambar, frontend, desain visual, kelengkapan produk, dan copywriting. Pakai saat user bilang aplikasinya lemot, halaman berat, Lighthouse merah, loading lama, atau bilang tampilannya kelihatan AI, template, generic, vibe coded, butuh audit performa, atau minta redesign UI supaya terlihat buatan manusia. Triggers include app terasa lambat, optimize performance, page speed, slow app, performance audit, vibe coded, AI looking UI, redesign landing page."
---

# vibe-fix

Dua masalah, satu penyebab: keputusan diambil dari default, bukan dari kebutuhan.

Aplikasi lambat karena mengirim yang tidak perlu. Website terlihat buatan AI karena memakai pola yang sama dengan sejuta situs lain. Keduanya diperbaiki dengan mengurangi, bukan menambah.

## Mode kerja: sapuan penuh

Saat skill ini aktif, kerjakan semua yang relevan dalam satu sesi. Tidak ada tanya "mau saya audit dulu", tidak ada "apakah sudah sesuai", tidak ada izin per item.

Alurnya:

1. Ambil baseline.
2. Nilai seluruh 65 poin.
3. Kerjakan berurutan sesuai fase.
4. Ukur ulang.
5. Laporkan dalam bentuk tabel.

Tiap poin wajib keluar sebagai salah satu dari dua status:

- `DIUBAH` beserta file dan apa yang berubah.
- `DILEWATI` beserta alasan teknis satu baris yang spesifik.

Status kosong, "nanti", atau "opsional" tidak diterima.

## Empat kondisi yang menghentikan pekerjaan

Berhenti dan tanya hanya jika salah satu terjadi. Selain ini, lanjut.

1. Perubahan butuh biaya uang baru: Redis, CDN berbayar, instance tambahan, pindah region.
2. Migrasi skema destruktif: drop kolom, rename, backfill besar.
3. Harus menghapus fitur atau halaman yang sudah ada.
4. Repo tidak bisa build atau dijalankan, sehingga baseline tidak mungkin diambil.

Saat satu poin berhenti karena alasan di atas, lanjutkan poin lain, lalu catat di laporan.

## Fase 0: baseline

Jangan ubah kode sebelum ini selesai.

- Deteksi framework, package manager, dan perintah build dari repo. Jangan tanya.
- Jalankan build produksi dan dev server.
- Tentukan halaman terpenting dari navigasi dan route terbesar. Jangan tanya.
- Ukur mode seluler, throttling CPU 4x:
  - LCP, INP, CLS. Target LCP ≤ 2,5 detik, INP ≤ 200 ms, CLS ≤ 0,1.
  - Ukuran JS halaman pertama.
  - Header `content-encoding` dan `cache-control` pada aset statis.
- Catat endpoint paling lambat dan jumlah query per halaman. Jalankan `EXPLAIN` pada query lambat.

Tulis angka baseline ke tabel kerja. Angka ini yang dipakai di laporan akhir.

## Fase 1 sampai 5: urutan eksekusi

Urutan ini menjaga agar perubahan tidak saling merusak. Database dulu, delivery terakhir.

Fase 2. Database
Fase 3. API dan server
Fase 4. Delivery: JavaScript, aset statis, kompresi, font
Fase 5. Gambar
Fase 6. Frontend terasa cepat
Fase 7. Desain visual
Fase 8. Kelengkapan produk
Fase 9. Copywriting
Fase 10. Ukur ulang dan laporan

Satu poin selesai, lanjut poin berikutnya. Tidak perlu ukur ulang per poin; ukur ulang di akhir, dan di tengah kalau ada perubahan besar pada database atau bundling.

---

# Fase 2. Database

26. **N+1 query.** Cari query yang muncul berulang di dalam loop. Ganti dengan JOIN, `WHERE IN`, atau eager loading sesuai ORM. Hitung jumlah query sebelum dan sesudah.

27. **Index.** Tambahkan index untuk kolom di `WHERE`, `JOIN`, `ORDER BY`. Index gabungan untuk filter yang selalu dipakai bersama, urutan kolom mengikuti selektivitas. Jalankan `EXPLAIN` sesudahnya untuk memastikan index terpakai.

28. **Kolom selektif.** Ganti `SELECT *` dengan kolom yang benar-benar dipakai di response.

29. **Connection pooling.** Pakai pooler yang sudah ada di stack (driver pool, PgBouncer, Supabase pooler). Atur batas koneksi sesuai kapasitas database, jangan dibiarkan default tak terbatas.

30. **Cache data panas.** Cache hanya data yang terbukti sering dibaca dan boleh basi. Saat ini butuh Redis atau tidak: kalau tidak, pakai cache dalam proses dengan TTL jelas. Setiap cache wajib punya kunci dan waktu kedaluwarsa tertulis.

31. **Region database.** Server aplikasi dan database harus di region yang sama. Kalau berbeda, catat sebagai temuan dengan angka latensi.

Kalau proyek memakai Supabase, tambahkan index untuk kolom yang dipakai di policy RLS.

# Fase 3. API dan server

19. **Request dobel.** Dedupe request identik dalam satu siklus render, antrekan promise yang sama, dan simpan hasil berumur pendek di client.

20. **Paginasi.** Tidak ada endpoint yang mengembalikan ribuan baris. Pakai cursor pagination untuk data bertambah, offset untuk data kecil dan statis.

21. **Load balancing dan scaling.** Hanya kalau hasil ukur menunjukkan satu instance kehabisan CPU atau memori. Kalau belum, tulis `DILEWATI` dengan angka.

22. **Paralel.** Request yang tidak saling bergantung dijalankan bersamaan, bukan berurutan.

23. **Timeout dan fallback.** Setiap panggilan API eksternal punya timeout dan perilaku gagal yang jelas: data cache, nilai default, atau pesan yang bisa ditindaklanjuti. Jangan biarkan request menggantung.

24. **Background job.** Email, pembuatan PDF, olah gambar, kirim notifikasi, dan tugas lebih dari 1 detik dipindah ke worker. Endpoint langsung membalas.

25. **Region server.** Dekatkan server dengan pengguna. Untuk pengguna Indonesia: Singapura atau Jakarta.

# Fase 4. Delivery

12. **SSR atau SSG.** Halaman yang isinya bisa disiapkan lebih dulu dirender di server atau saat build. Halaman yang butuh data pribadi tetap di client.

13. **Code splitting.** JavaScript dipecah per route. Komponen berat, editor, chart, dan modal dimuat dinamis.

14. **Cache browser.** Aset statis dengan nama ber-hash mendapat `Cache-Control: public, max-age=31536000, immutable`. Dokumen HTML tidak ikut di-cache panjang.

15. **Script pihak ketiga.** Chat widget, analytics, pixel, dan embed dimuat setelah halaman tampil atau saat elemennya terlihat. Kalau tidak dipakai di semua halaman, batasi ke halaman yang butuh.

16. **Font.** Self-host, batasi ketebalan sampai yang dipakai saja, `font-display: swap`, dan preload satu berkas untuk font judul.

17. **Dependency.** Jalankan bundle analyzer, hapus paket tak terpakai, ganti library besar dengan versi ringan atau fungsi lokal. Laporkan ukuran bundle sebelum dan sesudah.

18. **Kompresi.** Aktifkan Brotli, gzip sebagai cadangan. Pastikan header terkirim dari server atau CDN yang benar.

# Fase 5. Gambar

7. **Format modern.** WebP atau AVIF, dengan cadangan format lama hanya jika audiens benar-benar butuh.

8. **Ukuran sesuai tampilan.** Pakai `srcset` dan `sizes`. Jangan kirim gambar 4000px untuk slot 400px.

9. **Lazy load.** Gambar di bawah layar pertama memakai `loading="lazy"` dan `decoding="async"`.

10. **Gambar LCP.** Gambar paling atas tidak di-lazy load. Beri `fetchpriority="high"` dan preload bila perlu.

11. **CDN.** Aset statis disajikan lewat CDN. Kalau belum ada dan biayanya nol, aktifkan. Kalau berbayar, catat sebagai `DILEWATI` dengan alasan biaya.

Tambahan wajib:

- Setiap `img` dan `video` punya `width` dan `height` supaya layout tidak meloncat.
- Video dikompres, punya poster, dan tidak autoplay berukuran besar di layar pertama.
- Prefetch halaman yang paling sering dibuka berikutnya.
- Untuk API yang boleh basi: `Cache-Control` dengan `stale-while-revalidate`.

# Fase 6. Frontend terasa cepat

1. **Skeleton.** Bagian yang menunggu data punya skeleton dengan bentuk dan ukuran mirip konten akhir. Tidak ada layar kosong atau lompatan teks.

2. **Optimistic update.** UI berubah sebelum server menjawab, lalu dikembalikan bila request gagal, disertai pesan yang jelas.

3. **Re-render.** State diletakkan sedekat mungkin dengan komponen yang memakainya. Pakai memo hanya setelah terukur mahal, bukan sebagai kebiasaan.

4. **Streaming.** Jawaban AI ditampilkan per token atau per potongan, bukan setelah selesai. Tampilkan indikator saat menunggu token pertama.

5. **Debounce.** Kolom pencarian dan autocomplete menunggu sekitar 300 ms, dan membatalkan request lama saat ketikan berlanjut.

6. **Virtualisasi.** List panjang hanya merender baris yang terlihat.

# Fase 7. Desain visual

Larangan dan penggantinya. Jangan cuma menghapus, ganti dengan keputusan yang lebih baik.

## Warna dan permukaan

| Jangan | Lakukan |
|---|---|
| Latar `#FFFFFF` polos | Off-white hangat `#FAFAFA` atau `#F7F7F5`, atau slate gelap `#111214` / `#141619` |
| Hitam pekat dengan pendar ungu | Satu aksen merek, dipakai sedikit dan konsisten |
| Gradasi mencolok, pelangi, warna neon | Warna solid dengan kontras terukur |
| Pastel pucat merata di semua kartu | Variasi tonal bertingkat untuk memisahkan lapisan |
| Bola cahaya buram di sudut | Bidang bersih dan hierarki tipografi |
| Latar pola titik rapat | Ruang kosong yang disengaja |
| Glassmorphism bertumpuk | Permukaan solid, glass hanya untuk satu elemen mengambang |
| Bayangan hitam lebar dan buram | Garis 1px, pergeseran tonal halus, bayangan tipis hanya untuk dropdown dan modal |

## Tipografi, ikon, dan efek

| Jangan | Lakukan |
|---|---|
| Inter, Geist, Space Grotesk tanpa alasan | Pasangan font dengan karakter: Plus Jakarta Sans, DM Sans, Instrument Sans, Satoshi, atau serif dengan sans |
| Lucide untuk semua elemen | Phosphor, Tabler, atau SVG buatan sendiri bila perlu. Tidak ada ikon bila tidak menambah arti |
| Radius tumpul seragam | Skala radius menurut hierarki: 4 sampai 6px untuk input dan badge, 8 sampai 12px untuk kartu |
| Emoji di judul, tombol, badge | Teks biasa |
| Ikon kilau di tombol atau badge | Tidak ada |
| Badge di atas judul yang mengulang judul | Langsung judulnya |

## Layout dan komponen

| Jangan | Lakukan |
|---|---|
| Tiga kartu fitur sejajar sama besar | Fitur utama dapat ruang penuh, pendukung cukup list atau strip |
| Bento grid yang dipaksakan | Layout editorial atau asimetris yang mengikuti bobot isi |
| Garis warna tebal di kiri kotak info | Pemisah tonal atau label kecil |
| Semua daftar pakai ikon centang | Prosa, atau centang hanya untuk perbandingan nyata |
| Tiga tier harga meski produk belum jelas | Harga sesuai model bisnis yang benar-benar ada |
| Jendela terminal animasi | Hanya untuk produk CLI atau developer tool |

Aturan layout:

- Urutan section mengikuti alur cerita produk, bukan urutan template.
- Hapus section yang hanya ada karena template.
- Jangan mengganti layout klise dengan bento grid, itu masalah yang sama.

## Gerak dan interaksi

| Jangan | Lakukan |
|---|---|
| Kartu melonjak dengan pendar saat hover | Transisi warna latar atau border 150 sampai 200 ms |
| Panah kecil bergeser di dalam tombol | Tombol membalas dengan perubahan permukaan |
| Animasi dekoratif di mana-mana | Gerak hanya untuk menjelaskan perubahan state |

## Tambahan wajib

- Skeleton untuk semua konten asinkron: kartu, gambar, list, tabel, grafik.
- Demo produk yang benar-benar berfungsi atau tangkapan UI asli, bukan kotak abstrak dan grafik palsu.
- Prefers-reduced-motion dihormati.
- Kontras teks memenuhi WCAG AA.

# Fase 8. Kelengkapan produk

- **Terms of Service.** Route atau modal yang berisi, bukan tautan mati atau 404.
- **Privacy Policy.** Wajib ada begitu ada form yang mengumpulkan email atau data pengguna. Jelaskan data apa yang diambil, untuk apa, dan bagaimana dihapus.
- **Empty state, error state, dan loading state** untuk setiap daftar dan form. Tidak ada halaman yang diam tanpa penjelasan saat gagal.
- **Fokus keyboard dan label form.** Semua input punya label, semua aksi bisa dijangkau keyboard.
- **Metadata dasar.** Judul halaman, deskripsi, dan favicon ada dan sesuai isi.

# Fase 9. Copywriting

Aturan keras:

- Tanpa em dash. Pakai koma, titik, atau kurung.
- Tanpa pola "Ini bukan X, ini Y".
- Tanpa testimoni fiktif, logo klien karangan, atau angka tanpa sumber.
- Tanpa buzzword: unlock, revolutionize, supercharge, next generation, seamless, elevate.
- Tanpa label di atas judul yang hanya mengulang judul.

Yang dikerjakan:

- Tulis ulang headline memakai fakta produk: siapa penggunanya dan pekerjaan apa yang selesai.
- Subheadline menjelaskan cara kerjanya dalam satu kalimat konkret.
- Sebut hasil spesifik hanya bila datanya ada di repo, dokumentasi, atau laporan yang benar-benar diberikan. Kalau tidak ada, jangan mengarang.
- CTA memakai kata kerja yang jelas, bukan "Pelajari lebih lanjut" di semua tombol.

# Fase 10. Ukur ulang dan laporan

Ukur metrik yang sama seperti baseline, dengan tool dan kondisi yang sama. Jangan ganti metode di tengah jalan supaya angkanya tidak menyesatkan.

Laporan akhir berisi:

1. Tabel metrik: nama metrik, sebelum, sesudah, target, status.
2. Daftar `DIUBAH`: poin, file, perubahan singkat.
3. Daftar `DILEWATI`: poin, alasan teknis satu baris.
4. Temuan baru yang muncul saat pengerjaan dan belum ditangani.

Aturan laporan:

- Angka, bukan kesan. Jangan menulis "jauh lebih cepat" tanpa angka.
- Jangan menyembunyikan poin yang dilewati.
- Kalau target belum tercapai, sebutkan penyebab terukur dan poin berikutnya yang paling berdampak.

Kalau pekerjaan tidak selesai dalam satu sesi, tulis `vibe-fix-progress.md` di root proyek: fase yang selesai, poin yang tersisa, angka baseline terakhir. Sesi berikutnya melanjutkan dari file itu, bukan mengulang dari awal.

# Larangan

- Jangan menambah layanan berbayar tanpa angka yang mendukung.
- Jangan menjalankan semua perbaikan sekaligus lalu melaporkan tanpa ukur ulang.
- Jangan mengganti kata pada copy lalu menyebutnya perbaikan desain.
- Jangan mengubah test, menghapus test, atau melemahkan assertion untuk meloloskan build.
- Jangan menyebut hasil kerja ini sebagai hasil AI di dalam kode, komentar, atau commit message.
