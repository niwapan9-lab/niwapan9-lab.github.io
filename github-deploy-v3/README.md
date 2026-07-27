# Production & Inventory Management — Bakery

Aplikasi manajemen produksi &amp; inventory bakery (Resep Adonan/BOM, Fresh &amp; Frozen Dough,
Produk Jadi + komposisi bahan tambahannya, Mixing dengan No. Batch otomatis, Produksi Harian,
Pembelian Bahan, Riwayat yang bisa diedit, Dashboard) dalam satu file HTML statis.

Versi ini memakai **Firebase Realtime Database** (gratis) sebagai database bersama, supaya
semua karyawan yang membuka link websitenya — dari HP atau komputer masing-masing — melihat
data stok, resep, dan riwayat yang **sama** (bukan tersimpan sendiri-sendiri per perangkat).

## Langkah 1 — Buat Project Firebase (gratis)

1. Buka https://console.firebase.google.com, login dengan akun Google.
2. Klik **Add project**, beri nama bebas (mis. `bakery-inventory`), lanjutkan (Google
   Analytics boleh dimatikan, tidak diperlukan).
3. Setelah project dibuat, di sidebar kiri klik **Build → Realtime Database**.
4. Klik **Create Database**, pilih lokasi server (mis. Singapore/asia-southeast1),
   lalu pilih **Start in test mode** (agar bisa langsung dipakai; nanti amankan di Langkah 3).
5. Setelah database dibuat, klik ikon **⚙️ (Project settings)** di sidebar kiri atas.
6. Scroll ke bagian **Your apps**, klik ikon **`</>`** (Web) untuk mendaftarkan aplikasi web.
7. Beri nama app bebas, klik **Register app** — Firebase akan menampilkan blok kode berisi
   `firebaseConfig = { apiKey: ..., authDomain: ..., ... }`.

## Langkah 2 — Masukkan Config ke `index.html`

1. Buka file `index.html` di folder ini dengan text editor apa pun.
2. Cari bagian:
   ```js
   const FIREBASE_CONFIG = {
     apiKey: "GANTI_DENGAN_API_KEY_ANDA",
     authDomain: "GANTI.firebaseapp.com",
     databaseURL: "https://GANTI-default-rtdb.asia-southeast1.firebasedatabase.app",
     projectId: "GANTI",
     storageBucket: "GANTI.appspot.com",
     messagingSenderId: "GANTI",
     appId: "GANTI"
   };
   ```
3. Ganti semua nilai di atas dengan nilai `firebaseConfig` yang Anda salin dari Firebase
   (Langkah 1.7). Pastikan `databaseURL` juga diisi (kadang tidak otomatis muncul di
   config web — cek juga di halaman Realtime Database, ada di bagian atas, formatnya
   `https://NAMA-PROJECT-default-rtdb.REGION.firebasedatabase.app`).
4. Simpan file.

Selama `apiKey` masih bertuliskan `GANTI_DENGAN_API_KEY_ANDA`, aplikasi otomatis memakai
`localStorage` browser sebagai cadangan (data tidak sinkron antar device) — jadi aman
dicoba dulu sebelum config Firebase diisi.

## Langkah 3 — Amankan Rules Database (penting!)

Mode "test" Firebase membuat siapa pun bisa baca/tulis data selama 30 hari lalu terkunci
otomatis. Sebelum itu, buka **Realtime Database → Rules**, lalu ganti dengan:

```json
{
  "rules": {
    "pim": {
      ".read": true,
      ".write": true
    }
  }
}
```

Ini masih rules dasar (siapa pun yang tahu URL bisa membaca/menulis data) — cukup untuk
tim kecil yang mempercayai satu sama lain, tapi **tidak** menggantikan sistem login di
aplikasi ini (login username/password di aplikasi ini hanya mengatur tampilan menu, bukan
keamanan data di database). Kalau ingin lebih aman (mis. rules yang mengharuskan Firebase
Authentication), beri tahu saya kapan-kapan dan saya bantu upgrade rules-nya.

## Langkah 4 — Deploy ke GitHub Pages (gratis)

1. Buat repository baru di GitHub (harus **public** untuk Pages gratis, kecuali punya
   GitHub Pro/Team/Enterprise).
2. Upload file `index.html` (yang sudah berisi config Firebase Anda) ke root repository:
   ```
   git init
   git add index.html
   git commit -m "Deploy Production & Inventory Management"
   git branch -M main
   git remote add origin https://github.com/USERNAME/NAMA-REPO.git
   git push -u origin main
   ```
   (atau lewat web: **Add file → Upload files**)
3. Di repository, buka **Settings → Pages**.
4. Pada **Source**, pilih branch `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit. GitHub akan memberi URL seperti:
   `https://USERNAME.github.io/NAMA-REPO/`
6. Bagikan URL itu ke karyawan — semua yang membuka URL ini akan melihat data yang sama
   dari database Firebase yang sama.

## Akun Demo (di dalam aplikasi, bukan akun Firebase)

- Manager: `manager` / `manager123`
- Karyawan: `karyawan` / `karyawan123`

**Setelah online, segera login sebagai manager dan ganti password demo di menu
Pengaturan.**

## Catatan Sinkronisasi

- Data tersimpan di Firebase secara real-time saat disimpan (setiap transaksi
  langsung terkirim ke database bersama).
- Karyawan lain yang sudah membuka halaman **sebelum** ada perubahan baru perlu
  **refresh halaman** untuk melihat data terbaru (aplikasi ini mengambil data saat
  dibuka, belum memakai live-update otomatis tanpa refresh). Kalau nanti butuh update
  otomatis tanpa refresh (live sync), beri tahu saya — bisa ditambahkan.
- Jika `FIREBASE_CONFIG` belum diisi atau salah, aplikasi otomatis jatuh ke `localStorage`
  (data hanya tersimpan di browser masing-masing perangkat, tidak sinkron).

## Struktur File

- `index.html` — seluruh aplikasi (HTML, CSS, JavaScript, dan koneksi Firebase dalam satu file).
- Tidak ada proses build/npm — cukup file statis + Firebase project gratis.

## Mengembalikan ke Desain Sebelumnya

Dua desain sebelumnya (sebelum fitur Fresh/Frozen Dough, dan versi Fresh/Frozen Dough
tanpa komposisi produk jadi + No. Batch otomatis) tetap disimpan oleh Claude di
percakapan — tinggal minta untuk dikirim ulang kalau ingin kembali ke salah satunya.
