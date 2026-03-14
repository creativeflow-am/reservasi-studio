# PodReserve - Student Studio Network

Aplikasi reservasi studio podcast untuk mahasiswa yang terintegrasi dengan Google Sheets.

## Persiapan Pengembangan Lokal (VS Code)

Jika Anda ingin menjalankan aplikasi ini di komputer lokal menggunakan Visual Studio Code, ikuti langkah-langkah berikut:

### 1. Prasyarat
Pastikan Anda sudah menginstal:
- [Node.js](https://nodejs.org/) (Versi 18 atau lebih baru)
- [Git](https://git-scm.com/)

### 2. Instalasi Dependensi
Buka terminal di VS Code dan jalankan:
```bash
npm install
```

> **Catatan Penting (better-sqlite3):**
> Library `better-sqlite3` adalah library native. Jika Anda menemui error saat instalasi, pastikan Anda memiliki build tools yang diperlukan (seperti Python dan C++ build tools di Windows, atau Xcode di Mac).

### 3. Konfigurasi Environment
Buat file `.env` di root folder jika diperlukan, namun untuk saat ini aplikasi sudah menggunakan konfigurasi default di `server.ts`.

### 4. Menjalankan Aplikasi
Untuk memulai server pengembangan (Full-stack):
```bash
npm run dev
```
Aplikasi akan berjalan di `http://localhost:3000`.

## Struktur Proyek
- `server.ts`: Backend Express dengan integrasi SQLite dan Google Apps Script.
- `src/App.tsx`: Frontend React dengan Tailwind CSS.
- `podcast_studio.db`: Database lokal SQLite (akan dibuat otomatis saat pertama kali dijalankan).
- `uploads/`: Folder penyimpanan sementara untuk file PDF yang diunggah.

## Tips VS Code
- Instal ekstensi **Tailwind CSS IntelliSense** untuk bantuan penulisan class CSS.
- Instal ekstensi **ESLint** dan **Prettier** untuk menjaga kerapian kode.
- Jika `better-sqlite3` menunjukkan error "red squiggles", coba jalankan `npm install` dan restart VS Code.

## Fitur Utama
- **Real-time Sync**: Data disinkronkan langsung dengan Google Sheets.
- **WhatsApp Integration**: Notifikasi otomatis ke Kepala Lab dan tombol hubungi mahasiswa.
- **PDF Upload**: Mahasiswa dapat mengunggah surat permohonan yang akan otomatis terunggah ke Google Drive via Apps Script.
