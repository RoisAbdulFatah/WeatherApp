# Aplikasi Ramalan Cuaca
 
Aplikasi cuaca berbasis React Native (Expo) dan TypeScript. Data cuaca diambil dari [Open-Meteo API](https://open-meteo.com/) yang gratis dan tanpa API key.
 
## Download APK
 
[![Download APK](https://img.shields.io/badge/Download-APK-green?style=for-the-badge&logo=android)](https://expo.dev/accounts/roisabdulfatah/projects/WeatherApp/builds/8ba8f9f4-5985-4338-9f91-ecf74750c015)
 
Klik tombol di atas, lalu tekan **Install** atau **Download** di halaman Expo. Buka dari HP Android agar bisa langsung dipasang.
 
## Fitur
 
- Pencarian cuaca berdasarkan nama kota
- Menampilkan suhu, kondisi cuaca (ikon dan deskripsi), dan kecepatan angin
- Kota default: Bandung
- Indikator loading dan pesan error jika kota tidak ditemukan
 
## Teknologi
 
- React Native + Expo (Expo Router)
- TypeScript (.tsx)
- Open-Meteo Geocoding API dan Forecast API
- @expo/vector-icons
 
## Struktur Proyek
 
```
WeatherApp/
├── app/
│   └── (tabs)/
│       └── index.tsx        # Tampilan utama
├── services/
│   └── weatherApi.ts        # Pemanggilan API cuaca
├── app.json
├── eas.json                 # Konfigurasi build APK
└── package.json
```
 
## Cara Menjalankan
 
1. Pastikan Node.js LTS sudah terpasang.
2. Clone repositori dan masuk ke folder proyek:
   ```
   git clone https://github.com/RoisAbdulFatah/WeatherApp.git
   cd WeatherApp
   ```
3. Install dependensi:
   ```
   npm install
   ```
4. Jalankan aplikasi:
   ```
   npx expo start
   ```
5. Scan QR code dengan aplikasi **Expo Go** di HP, atau tekan `a` untuk Android Emulator.
 
## Build APK
 
1. Install EAS CLI dan login:
   ```
   npm install -g eas-cli
   eas login
   ```
2. Konfigurasi build:
   ```
   eas build:configure
   ```
3. Pastikan `eas.json` memiliki profil `preview` dengan `buildType` bernilai `apk`.
4. Jalankan build:
   ```
   eas build -p android --profile preview
   ```
5. Unduh APK dari tautan yang muncul di terminal, lalu install di HP Android.
 
## Sumber Data
 
- Geocoding: `https://geocoding-api.open-meteo.com/v1/search`
- Cuaca: `https://api.open-meteo.com/v1/forecast`
 
## Tampilan Aplikasi
 
<p align="center">
  <img src="Screenshots/Tampilan-WeatherApp.jpeg" alt="Tampilan utama" width="260" />
  &nbsp;&nbsp;
  <img src="Screenshots/Pencarian-WeatherApp.jpeg" alt="Pencarian kota" width="260" />
</p>
 
<p align="center">Tampilan utama (kiri) dan hasil pencarian kota (kanan)</p>
 
## Pembuat
 
Nama : Rois Abdul Fatah  
Program Studi : Teknik Informatika  
Universitas : Universitas Langlangbuana
