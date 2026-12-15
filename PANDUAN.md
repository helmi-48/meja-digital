# Panduan Pasang Meja Digital (laptop + HP, tersinkron)

Kerjakan langkah A dan B di **laptop** (lebih mudah). Semua gratis dan memakai **akun Google pribadi**.
Perkiraan waktu: 20–30 menit, cukup sekali.

Isi folder ini:

| File | Fungsi |
|---|---|
| index.html | Aplikasinya (3 tema, PC & HP) |
| firebase-config.js | Tempat menempel kunci Firebase Anda (langkah A5) |
| firestore.rules | Aturan keamanan database (langkah A4) |
| manifest.webmanifest, sw.js, icon-*.png | Agar bisa dipasang di HP & menerima Share dari WhatsApp |

---

## A. Siapkan Firebase (database + login)

1. Buka **console.firebase.google.com** → masuk dengan akun Google pribadi → **Create a project**.
   Nama bebas, misalnya `meja-digital`. Google Analytics boleh dimatikan.
2. Menu kiri **Build › Authentication** → **Get started** → tab **Sign-in method** → pilih **Email/Password** → aktifkan → **Save**.
3. Menu kiri **Build › Firestore Database** → **Create database** →
   lokasi **asia-southeast2 (Jakarta)** → pilih **Start in production mode** → **Create**.
4. Masih di Firestore, buka tab **Rules** → hapus semua isinya → tempel isi file `firestore.rules` → **Publish**.
5. Klik ikon **⚙ › Project settings** → bagian **Your apps** → klik ikon **</>** (Web) →
   nama aplikasi `Meja Digital` → **Register app** (jangan centang Firebase Hosting).
   Akan muncul kode berisi `const firebaseConfig = { apiKey: ..., ... }`.
   **Salin bagian `{ ... }`-nya saja** — dipakai di langkah B3.

> Kunci `apiKey` Firebase memang boleh terlihat publik. Data Anda dilindungi oleh login + aturan di langkah A4:
> setiap akun hanya bisa membaca datanya sendiri.

## B. Taruh aplikasinya di internet (GitHub Pages)

1. Buat akun di **github.com** (boleh daftar dengan Google). Klik **+ › New repository** →
   nama `meja-digital` → **Public** → **Create repository**.
2. Klik **uploading an existing file** → seret **semua file dari folder ini** (bukan foldernya) → **Commit changes**.
3. Klik file `firebase-config.js` → ikon pensil (Edit) → ganti `null` pada baris
   `window.FIREBASE_CONFIG = null;` dengan kode `{ ... }` dari langkah A5, sehingga menjadi
   `window.FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", ... };` → **Commit changes**.
4. Buka **Settings › Pages** → Source: **Deploy from a branch** → Branch **main**, folder **/(root)** → **Save**.
   Tunggu 1–2 menit. Alamat aplikasi Anda: **https://NAMA-AKUN-GITHUB.github.io/meja-digital/**

## C. Buat akun & pakai

1. Buka alamat tadi di Chrome laptop → klik **⚙** → bagian **Akun & sinkronisasi** →
   isi email + kata sandi (minimal 6 karakter) → **Daftar akun baru**.
   Indikator di pojok kanan atas berubah hijau: **Sinkron**.
2. Data contoh otomatis hilang setelah masuk. Mulai isi tugas & agenda Anda.

### Laptop – jadikan wallpaper (Lively Wallpaper)
1. Buka Lively → tombol **+** → tempel alamat aplikasi → **Set as wallpaper**.
2. Supaya bisa **diklik**: Lively › Settings › Wallpaper › Interaction → input **Mouse**.
3. Supaya bisa **mengetik** (dibutuhkan sekali untuk login di wallpaper): ubah input ke **Keyboard**,
   lalu login lewat ⚙ di wallpaper. Lively akan menyembunyikan ikon desktop selama mode keyboard aktif;
   setelah login, kembalikan ke mode **Mouse** (ikon desktop: klik kanan desktop › View › Show desktop icons).
   Login tersimpan, jadi cukup sekali.
4. Tema bisa diganti lewat tombol **Tema**. Untuk mengunci tema tertentu, tambahkan di akhir alamat:
   `?tema=kelas`, `?tema=kayu`, atau `?tema=kantor`.

### HP Android – pasang sebagai aplikasi
1. Buka alamat aplikasi di **Chrome HP** → menu **⋮ › Tambahkan ke layar utama / Instal aplikasi**.
2. Buka aplikasinya → **⚙** → **Masuk** dengan email & kata sandi yang sama.
3. **Dari WhatsApp**: tekan lama pesan → **Bagikan (Share)** → pilih **Meja Digital** →
   judul tugas terisi dari baris pertama pesan, isi lengkapnya masuk ke Keterangan → pilih jabatan → **Simpan**.
   Tugas langsung muncul di wallpaper laptop.
   (Pengirim & nama grup tidak ikut terbawa oleh fitur Share Android — tulis manual bila perlu.)

## D. Kalau ada masalah

| Gejala | Penyebab & solusi |
|---|---|
| Indikator abu-abu **Lokal** | `firebase-config.js` masih `null`, atau tersimpan salah. Ulangi B3. |
| Indikator merah **Galat** | Tidak ada internet, atau kode di `firebase-config.js` tidak lengkap. |
| "Metode Email/Password belum diaktifkan" | Ulangi A2. |
| Data tidak muncul di perangkat lain | Pastikan kedua perangkat login dengan **email yang sama** (lihat ⚙). |
| "Sinkron gagal: permission-denied" | Aturan di A4 belum di-*Publish*. |
| Perubahan di GitHub belum terlihat | Tunggu 1–2 menit, lalu muat ulang (di Lively: klik kanan ikon tray › Reload). |

Opsional (lebih aman): setelah akun Anda jadi, matikan pendaftaran akun baru di
Firebase › Authentication › Settings › **User actions** → hapus centang **Enable create (sign-up)**.
