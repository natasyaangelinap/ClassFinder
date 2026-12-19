# ClassFinder — Vercel Ready

Aplikasi web ClassFinder Campus Space, dibangun ulang dari proyek Streamlit menjadi React + Vite agar dapat di-deploy ke Vercel.

## Fitur
- Pencarian dan filter jadwal berdasarkan kata kunci, hari, ruang, kelompok
- Direktori ruang dan kelompok
- Penelusuran teks ekstraksi PDF dan unduh PDF sumber
- Pelaporan dugaan ruang kosong dengan tanggal/jam dan validasi duplikasi sederhana
- Status laporan dan simulasi review admin (Mode Admin demo)
- Responsive desktop dan mobile

## Menjalankan lokal
```bash
npm install
npm run dev
```
Buka URL lokal yang ditampilkan Vite.

## Deploy ke Vercel
1. Ekstrak ZIP dan push seluruh folder ke repository GitHub.
2. Masuk https://vercel.com/ dan import repository tersebut.
3. Framework Preset: **Vite** (atau Other).
4. Build Command: `npm run build`
5. Output Directory: `dist`
6. Klik Deploy. Tidak perlu Environment Variables untuk demo ini.

## Penting tentang penyimpanan laporan
Versi ini menyimpan laporan ruang di `localStorage` browser agar alur demo bisa dicoba tanpa backend. Artinya laporan tidak tersinkron antar pengguna/perangkat dan bisa hilang jika data browser dibersihkan. Mode Admin demo hanya simulasi review di browser yang sama, bukan autentikasi admin sungguhan. Untuk sistem produksi, hubungkan ke database/backend (misalnya Supabase) dan tambahkan login/otorisasi.

## Data sumber
Jadwal dan indeks halaman PDF berasal dari data proyek ClassFinder yang disertakan. Data hasil ekstraksi otomatis; cocokkan PDF asli jika butuh kepastian.
