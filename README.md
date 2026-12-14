# ReservIn

ReservIn adalah aplikasi Android untuk pengelola reservasi ruangan dan gedung.
Aplikasi ini dibuat sebagai proyek capstone untuk membantu admin memantau
transaksi pemesanan, melihat data pengguna, dan mengelola data ruangan.

## Fitur

| Peran | Fitur |
| --- | --- |
| Admin | Dashboard, riwayat transaksi, serta daftar dan detail pengguna. |
| Superadmin | Fitur admin, ditambah pengelolaan akun admin dan data ruangan. |

## Teknologi

- **Kotlin dan Jetpack Compose** untuk antarmuka aplikasi.
- **Navigation Compose dan ViewModel** untuk navigasi dan pengelolaan state.
- **Retrofit, OkHttp, dan Gson** untuk integrasi REST API.
- **Hilt** untuk dependency injection.

## Menjalankan proyek

1. Clone repo dan buka folder proyek di Android Studio.

   ```bash
   git clone https://github.com/raffighifariii/capstone-project.git
   ```

2. Gunakan **JDK 17** untuk Gradle dan pasang **Android SDK Platform 35**.
3. Tambahkan properti berikut ke `local.properties` di folder utama proyek.
   Nilai contoh ini memenuhi konfigurasi build untuk mencoba layar login.

   ```properties
   api.access_token=demo-placeholder
   ```

4. Jalankan **Sync Project with Gradle Files**. Pilih konfigurasi **app** dan
   emulator Android API 35, kemudian klik **Run**.

## Status integrasi API

Aplikasi berhasil dibuka hingga layar login pada pengujian lokal di emulator
Android API 35. Alamat API lama saat ini tidak dapat diakses. Pengujian login
dan fitur yang mengambil data memerlukan backend ReservIn yang kompatibel,
token API, dan akun admin uji.

Alamat backend diatur melalui
[`BASE_URL` di `Constants.kt`](app/src/main/java/com/example/capstoneproject/util/Constants.kt).

## Kontribusi

**Muhammad Raffi Ghifari** mengerjakan aplikasi Android, termasuk antarmuka,
navigasi, dan integrasi REST API. Backend dan API asli dikembangkan oleh rekan
satu tim.
