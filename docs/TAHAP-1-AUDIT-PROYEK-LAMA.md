# FAMILY COLONY — TAHAP 1 AUDIT PROYEK LAMA

Tanggal audit: 2026-12-05

## Tujuan
Mendata fitur, struktur aplikasi, jalur login, penyimpanan data, dan komponen Android yang dapat dipakai kembali untuk aplikasi FAMILY COLONY baru berbasis template visual referensi. Audit ini tidak mengubah proyek produksi dan tidak memindahkan atau menghapus data.

## Sumber yang diperiksa

### Repositori produksi
- Repo: `itok1234/FAMILY-COLONY`
- Default branch: `main`
- Android WebView HTML: `app/src/main/assets/index.html`
- Package Android yang ditemukan pada main: `com.cdl.familycolonyv5d`
- SHA HTML main saat audit: `e9f0fd672521f0d0b187a7b37837ad2d96408686`

### Cabang fitur yang lebih lengkap
- Cabang sumber fitur utama: `feature/home-2-5d-premium-visual`
- SHA HTML saat audit: `8adee741fb95647ce65ab808815a74f4613424eb`
- Ukuran HTML: 356,542 byte
- Inventaris kode: 326 fungsi JavaScript dan 158 elemen dengan ID.
- Cabang `feature/family-colony-integrated-overhaul` dan `feature/guest-premium-access` juga memiliki versi HTML lebih lengkap daripada `main`.
- Perbandingan Git menunjukkan cabang fitur bercabang jauh dari `main` (343 commit lebih maju dan 13 commit tertinggal pada hasil compare). Karena riwayat bercabang, jangan merge seluruh cabang secara langsung. Ambil komponen secara selektif setelah pemeriksaan.

## 1. Inventaris fitur yang ditemukan

### Akun dan akses
- Login anggota memakai username dan password melalui endpoint Supabase Edge Function `fc-member-auth`.
- Aktivasi anggota memakai kode aktivasi.
- Login Developer melalui PIN 6 digit pada server.
- Alur rekomendasi/pengunjung (guest recommendation login).
- Refresh sesi anggota dan logout.
- Role yang tampak dalam aturan UI: Developer, Kepsuk, Deputi, Admin, Member, dan Guest.

Catatan: implementasi cabang fitur menampilkan panel Developer ketika username `edrick` dimasukkan. Mekanisme ketuk logo lebah 5 kali yang diinginkan untuk versi baru belum ditemukan pada cabang sumber yang diperiksa; perlu dibuat saat integrasi UI.

### Profil dan identitas
- Profil anggota.
- Avatar/karakter.
- Unggah dan pengelolaan foto profil dari galeri.
- Bingkai avatar.
- Informasi keanggotaan dan identitas kerajaan.

### Komunitas
- Group Chat.
- Room Chat dan pembuatan room.
- Chat pribadi.
- Pesan teks, gambar, emoji, voice message.
- Fitur gift/transfer yang muncul di antarmuka chat.

Catatan: kode halaman Group Chat menyatakan pesan/gift/transaksi pada implementasi ini tersimpan lokal dan belum realtime lintas perangkat. Jangan menyebutnya sebagai chat online penuh sebelum backend dan sinkronisasi diverifikasi.

### Musik dan hiburan
- Music Hall.
- Pemutar MP3 dari file perangkat.
- Pemutar YouTube.

Catatan: playlist MP3 berasal dari perangkat pengguna dan tidak otomatis diunggah atau dibagikan.

### Permainan
Kode memuat beberapa modul permainan/hiburan, termasuk:
- GUESS WHO? / Mystery Member.
- Royal Bomb / Honey Blast.
- Royal Murder Mystery.
- Royal Dice.
- Full Battle.
- Card Collection / Royal Card Store dan event kartu.

Sebagian data permainan, skor, dan hadiah masih terkait penyimpanan lokal. Validasi server untuk hadiah/ekonomi belum boleh diasumsikan.

### Ekonomi, progres, dan hadiah
- Royal Wallet.
- Coins dan Honey.
- XP dan level.
- Transfer antaranggota.
- Riwayat/ledger transaksi pada sisi aplikasi.
- Daily Reward dan Reward Center.
- Daily Mission, Weekly Mission, Special Mission.
- Mission History.
- Achievement Center.
- Honey Challenge dan leaderboard.

Catatan: README pada `main` menyatakan saldo wallet, transaksi, role, dan hadiah game belum server-authoritative. Anggap ini sebagai batasan sampai jalur backend terverifikasi.

### Administrasi dan informasi
- Pengumuman koloni.
- Manajemen roster/aktivasi anggota.
- Developer Control Center.
- Cloud Integration/diagnostik.
- Finance module pada cabang fitur.

## 2. Peta penyimpanan dan backend

### Penyimpanan lokal browser/WebView
- Kunci data aplikasi: `fc_bee_kingdom_premium_v1` di `localStorage`.
- Kunci sesi: `fc_session` di `sessionStorage`.
- Struktur default lokal mencakup members, requests, gameQuestions, announcements, activity, config, avatar, profilePhotos, profileFrames, achievements, dan economy.
- Fungsi `resetData()` dapat menghapus data lokal. Fungsi ini tidak boleh dijalankan selama proses migrasi atau audit.
- Data lokal pada browser/HP tidak otomatis sama dengan data akun di server dan tidak otomatis berpindah ke aplikasi baru.

### Jalur server yang ditemukan dalam kode
- URL Supabase project ditulis dalam HTML.
- Login/aktivasi anggota dan Developer PIN memanggil `/functions/v1/fc-member-auth`.
- Cabang fitur berisi sumber Edge Function `supabase/functions/fc-member-auth/index.ts`.
- Cabang fitur juga berisi migration SQL, termasuk mekanisme PIN Developer yang disimpan sebagai hash dan pembatasan percobaan.
- Kode tersebut membuktikan adanya implementasi sumber, tetapi audit GitHub saja tidak membuktikan Edge Function sudah ter-deploy, tabel produksi tersedia, RLS benar, atau login saat ini berhasil. Status live harus diuji secara terpisah sebelum pemindahan.

### Batas keamanan
- Jangan menyalin service-role key, bootstrap secret, password, PIN, token sesi, atau data pribadi anggota ke HTML/template.
- Jangan menganggap konfigurasi URL publik sebagai bukti backend aktif.
- Jangan mengubah schema, role, auth mapping, atau kebijakan database lama tanpa rencana migrasi dan persetujuan.

## 3. Android wrapper yang ditemukan

### Wrapper pada `main`
- Android WebView membuka `file:///android_asset/index.html`.
- JavaScript dan DOM storage aktif.
- Ada bridge izin mikrofon dan file chooser.
- Package ID saat ini `com.cdl.familycolonyv5d`; debug build memakai suffix `.onlinetest2`.
- README menyebut wrapper sebagai debug/demo dan menyatakan belum siap produksi.

### Cabang fitur
- Gradle cabang fitur menambahkan Godot 4.4.1, WorldActivity, dan paket proyek dunia 3D.
- Karena arah baru adalah template visual 2D/2.5D berbasis referensi, Godot dan WorldActivity tidak perlu dibawa ke fondasi aplikasi baru kecuali ada kebutuhan terpisah yang kelak disetujui.

## 4. Keputusan teknis untuk aplikasi baru

1. Gunakan `feature/home-2-5d-premium-visual` sebagai sumber inventaris fitur, bukan menyalin seluruh cabang ke `main`.
2. Gunakan fondasi Android WebView ringan; jangan memasukkan engine Godot ke build baru.
3. Buat template visual baru yang mengikuti susunan referensi: header, profil, total anggota, area kerajaan ilustratif, bangunan fitur, statistik, pengumuman, shortcut, dan navigasi bawah.
4. Template harus menjadi komponen UI, bukan satu gambar datar. Teks, foto profil, angka, menu, dan tombol harus diisi data dan fungsi.
5. Ambil fungsi lama secara selektif per modul dan hubungkan ke halaman baru.
6. Pisahkan data server dan data lokal secara eksplisit. Jangan melakukan reset atau migrasi otomatis.
7. Jangan menampilkan angka contoh seperti 728/48/98% sebagai statistik nyata; gunakan data server setelah sumbernya diverifikasi.
8. Dunia 3D/joystick tidak menjadi tampilan Beranda dan tidak dibawa ke jalur utama aplikasi baru.

## 5. Pekerjaan yang masih wajib sebelum fitur dipindahkan
- Uji endpoint autentikasi Supabase secara aman dan pastikan login anggota yang sudah ada tetap berlaku.
- Verifikasi tabel anggota, role, status, RLS, Edge Function deployment, dan session refresh.
- Tentukan data mana yang tetap lokal dan mana yang perlu sinkronisasi server (chat, room, profil, ekonomi, misi, hadiah).
- Rancang backup dan migrasi tanpa menghapus sumber data.
- Periksa izin mikrofon, galeri/file chooser, audio, dan navigasi Android.
- Uji tampilan responsif serta semua interaksi pada Redmi Note 8 Pro.
- Pastikan tombol Developer memakai pola ketuk logo 5 kali sesuai kebutuhan baru.

## Status Tahap 1

**Audit sumber kode dan inventaris fitur: SELESAI.**

**Koneksi backend live, isi data anggota produksi, dan sinkronisasi lintas perangkat: BELUM DIVERIFIKASI.** Audit ini tidak mengklaim data tersebut sudah tersedia atau aman dipindahkan.

**Tidak ada file pada repositori produksi yang diubah dalam Tahap 1. Tidak ada data yang dihapus atau di-reset.**
