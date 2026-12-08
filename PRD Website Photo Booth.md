# PRD MyBooth

Dec 8, 2026 · @Albar

## Ringkasan

MyBooth adalah photo booth online gratis: pengguna berfoto langsung dari browser, memilih frame, lalu mengunduh hasilnya tanpa memasang aplikasi.

**Masalah:** photo booth fisik mengharuskan orang datang ke lokasi dan membayar per sesi. Aplikasi edit foto perlu dipasang dan langkahnya lebih panjang.

**Keputusan dan asumsi:**

- Pasar utama Indonesia, mayoritas diakses lewat HP.
- Gratis sepenuhnya, tanpa iklan, tanpa frame berbayar, dan tanpa login.
- Foto diproses di perangkat pengguna dan tidak diunggah ke server.
- Dikerjakan oleh AI agent, dengan target rilis secepatnya.

## Tujuan dan pengguna

Tujuan utama: pengguna bisa mendapatkan photo strip siap bagikan dalam waktu kurang dari 2 menit.

| Metrik (usulan target) | Target 3 bulan setelah rilis |
| --- | --- |
| Sesi yang berakhir dengan unduhan | minimal 60% |
| Waktu dari buka web sampai unduh (median) | di bawah 2 menit |
| Pengguna aktif bulanan | 5.000 |
| Sesi gagal karena kamera | di bawah 5% |

| Target pengguna | Kebutuhan |
| --- | --- |
| Remaja dan mahasiswa | Frame lucu atau estetik untuk dibagikan ke media sosial |
| Pasangan dan teman | Foto kenang-kenangan yang cepat dibuat |
| Penyelenggara acara (fase lanjutan) | Frame khusus dengan nama atau logo acara |

## Fitur

Versi pertama (MVP) hanya memuat fitur P0; P1 dan P2 menyusul setelah alur dasar terbukti dipakai.

| Prioritas | Fitur | Kriteria selesai |
| --- | --- | --- |
| P0 | Akses kamera | Izin diminta dengan penjelasan; bisa ganti kamera depan dan belakang |
| P0 | Hitung mundur dan jepret otomatis | Pilihan 3, 5, atau 10 detik |
| P0 | Pilihan layout | Strip 3 foto, strip 4 foto, grid 2×2 |
| P0 | Foto ulang | Bisa mengulang satu foto atau semuanya |
| P0 | Frame dan filter | Minimal 8 frame dan 5 filter dengan pratinjau langsung |
| P0 | Unduh hasil | PNG atau JPG resolusi tinggi |
| P1 | Unggah foto dari galeri | Alternatif jika kamera tidak bisa dipakai |
| P1 | Stiker dan teks | Bisa digeser, diperbesar, dan dihapus |
| P1 | Bagikan | Tombol berbagi bawaan HP |
| P1 | GIF | Animasi dari foto dalam satu sesi |
| P2 | QR untuk unduh | Tautan sementara; perlu penyimpanan server dan persetujuan pengguna |
| P2 | Frame acara | Frame khusus dengan nama atau logo acara, gratis |
| P2 | Panel admin | Tambah frame tanpa mengubah kode |

**Di luar cakupan MVP:** akun pengguna, galeri publik, aplikasi Android/iOS, dan cetak fisik.

## Alur pengguna dan halaman

Pengguna menyelesaikan satu sesi tanpa membuat akun.

&#91;embedded content: alur pengguna · 6 langkah\]

| Halaman | Isi |
| --- | --- |
| Beranda | Penjelasan singkat, contoh hasil, tombol Mulai |
| Booth | Pilihan layout, pratinjau kamera, hitung mundur |
| Editor | Frame, filter, stiker, foto ulang |
| Hasil | Pratinjau akhir, unduh, bagikan, mulai lagi |
| Privasi dan bantuan | Cara foto diproses, panduan izin kamera |

## Gaya visual

Arah yang diusulkan adalah "retro pop": ceria seperti photo booth klasik, dengan sentuhan Y2K yang cocok untuk dibagikan.

| Elemen | Ketentuan |
| --- | --- |
| Warna utama | Pink #FF5FA2 untuk tombol dan aksen |
| Latar | Krem #FFF6E9 |
| Teks | Ungu gelap #2B1B3D |
| Aksen tambahan | Kuning #FFD84D dan biru #7CC8FF |
| Font | Fredoka untuk judul, Plus Jakarta Sans untuk isi |
| Bentuk | Sudut membulat, garis tepi tebal, bayangan padat |
| Animasi | Hitung mundur membesar, kilat saat jepret, strip foto keluar seperti dicetak |
| Beranda | Judul besar, contoh photo strip miring, satu tombol "Mulai Foto" |
| Frame awal | Polos, retro film, Y2K, pastel, bunga, bintang, koran, ulang tahun |

## Kebutuhan non-fungsional dan teknologi

MVP cukup berupa website statis, sehingga tidak butuh backend maupun database.

- **Performa:** halaman awal tampil di bawah 3 detik pada jaringan 4G.
- **Kompatibilitas:** Chrome di Android, Safari di iOS, dan browser desktop modern.
- **Privasi:** foto tetap di perangkat; analitik tidak memuat gambar. Jika kelak foto disimpan di server, patuhi UU Pelindungan Data Pribadi (UU 27/2022).
- **Aksesibilitas:** tombol besar, kontras jelas, bisa dipakai satu tangan.

| Komponen | Usulan |
| --- | --- |
| Frontend | React dengan Vite, TypeScript, Tailwind CSS |
| Kamera | getUserMedia (wajib HTTPS) |
| Penggabungan foto dan frame | Canvas API |
| Hosting | Vercel, Netlify, atau Cloudflare Pages |
| Analitik | Umami atau Google Analytics |
| Fase lanjutan | Supabase untuk database dan penyimpanan |

## Roadmap

MVP dikerjakan AI agent per tahap, dan tahap berikutnya dimulai setelah tahap sebelumnya lolos uji. Manusia tetap perlu menguji di HP asli dan menyiapkan akun hosting.

1. **Fondasi:** setup proyek, gaya visual, dan beranda. Lolos jika tampilan rapi di HP dan desktop.
2. **Kamera:** izin, pilihan layout, hitung mundur, jepret. Lolos jika berjalan di Android dan iPhone asli.
3. **Editor:** 8 frame, 5 filter, foto ulang. Lolos jika pratinjau sama dengan hasil akhir.
4. **Hasil:** unduh PNG atau JPG. Lolos jika file tersimpan di HP.
5. **Rilis:** halaman privasi, analitik, deploy. Lolos jika seluruh alur berjalan di alamat publik.
6. **Setelah rilis:** fitur P1, lalu P2 sesuai data pemakaian.

## Risiko

| Risiko | Mitigasi |
| --- | --- |
| Kamera diblokir di browser dalam aplikasi (Instagram, TikTok) | Deteksi dan arahkan ke Chrome atau Safari |
| Pengguna menolak izin kamera | Panduan mengaktifkan izin dan opsi unggah foto |
| Hasil berbeda antar perangkat | Uji di HP kelas bawah dan iPhone sejak tahap kamera |
| Frame melanggar hak cipta | Pakai desain sendiri atau yang berlisensi |

## Instruksi untuk AI agent

- Bangun hanya fitur P0, ikuti urutan tahap di Roadmap.
- Ikuti warna, font, dan bentuk di bagian Gaya visual.
- Rancang untuk layar HP terlebih dahulu.
- Jangan mengunggah atau menyimpan foto pengguna di server.
- Buat frame sebagai aset sendiri, jangan memakai karakter atau merek pihak lain.
- Simpan daftar frame dalam satu file konfigurasi agar mudah ditambah.
- Di akhir tiap tahap, laporkan apa yang selesai, cara mengujinya, dan kendalanya.
