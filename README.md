# Diary App

Aplikasi jurnal harian berbasis mobile menggunakan Expo/React Native, Express, dan MySQL. Pengguna dapat mendaftar, masuk, serta membuat, melihat, mengubah, dan menghapus catatan diary.

## Identitas

- **Nama:** Gisal Dapa
- **NIM:** 2430511023
- **Kelas:** 5A Teknik Informatika

## Struktur Project

```text
diary-app10/
├── README.md
├── ss/                         # Screenshot aplikasi
├── diary-api10/                # Backend Express dan koneksi MySQL
│   ├── schema.sql              # Database dan tabel
│   ├── package.json
│   └── src/
│       ├── auth.js             # Registrasi dan login
│       ├── db.js               # Koneksi database
│       ├── diaries.js          # Endpoint diary
│       └── server.js           # Server API
├── diary-app10/                # Aplikasi Expo/React Native
│   ├── app/                    # Halaman dan navigasi Expo Router
│   ├── assets/                 # Gambar dan font
│   ├── components/             # Komponen UI
│   ├── src/                    # API, Redux state, dan session
│   └── package.json
└── diary-app10-source/         # Salinan source aplikasi
    ├── app/
    └── src/
```

## Teknologi

- **Mobile:** Expo, React Native, Expo Router, Redux Toolkit
- **Backend:** Node.js, Express 5, JWT
- **Database:** MySQL

## Persiapan

Pastikan sudah terpasang:

- Node.js dan npm
- MySQL
- Expo Go (untuk menjalankan di ponsel), atau Android Studio/iOS Simulator

## Cara Menjalankan Project

### 1. Siapkan database dan backend

Buat database dan tabel dengan menjalankan `diary-api10/schema.sql` melalui MySQL Workbench atau klien MySQL. Schema tersebut membuat database `diary_app10`.

Buat file `diary-api10/.env` dengan konfigurasi berikut, lalu sesuaikan kredensial MySQL:

```env
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=password_mysql_anda
DB_NAME=diary_app10
```

Pasang dependency dan jalankan API:

```bash
cd diary-api10
npm install
npm run dev
```

API berjalan pada port `3000`. Endpoint pemeriksaan server tersedia di `/health`.

### 2. Atur URL API untuk aplikasi

Buat file `diary-app10/.env` dan isi `EXPO_PUBLIC_API_URL` sesuai perangkat yang digunakan:

```env
EXPO_PUBLIC_API_URL=http://localhost:3000
```

Jika menggunakan Android Emulator, gunakan `http://10.0.2.2:3000`. Jika menggunakan ponsel fisik, gunakan alamat IP lokal komputer yang menjalankan backend, misalnya `http://192.168.1.10:3000`. Pastikan ponsel dan komputer terhubung ke jaringan yang sama.

### 3. Jalankan aplikasi mobile

Buka terminal baru dari folder utama project:

```bash
cd diary-app10
npm install
npm start
```

Ikuti instruksi Expo di terminal untuk membuka aplikasi di Expo Go atau emulator. Untuk menjalankan langsung pada platform tertentu, gunakan `npm run android`, `npm run ios`, atau `npm run web`.

## Screenshot

Gambar di bawah ini berasal dari folder [`ss`](ss/).

| Screenshot | Tampilan |
|---|---|
| SS-02 | ![Screenshot SS-02](ss/SS-02.jpg) |
| SS-03 | ![Screenshot SS-03](ss/SS-03.jpg) |
| SS-04 | ![Screenshot SS-04](ss/SS-04.jpg) |
| SS-06 | ![Screenshot SS-06](ss/SS-06.jpg) |
| SS-10 | ![Screenshot SS-10](ss/SS-10.jpg) |
| SS-11 | ![Screenshot SS-11](ss/SS-11.jpg) |
| SS-14 | ![Screenshot SS-14](ss/SS-14.jpg) |
| Tampilan Budi | ![Tampilan Budi](ss/TAMPILAN-BUDI.jpg) |
