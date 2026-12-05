# Katalog Film Interaktif (OMDb Web App)

Aplikasi web katalog film berbasis **Laravel** yang terintegrasi dengan **OMDb REST API** untuk mencari judul film, melihat detail informasi serta sinopsis, dan mengelola daftar film favorit secara personal dengan dukungan antarmuka multi-bahasa.

---

## Fitur Utama

- **Pencarian & Detail Film (OMDb API):** Pencarian judul film secara langsung dari OMDb REST API lengkap dengan poster, tahun rilis, genre, pemeran, sinopsis, dan rating.
- **Autentikasi Pengguna:** Sistem login dan registrasi akun yang terpisah menggunakan layanan autentikasi internal (`AuthService`) dan proteksi rute (`CheckLogin`).
- **Daftar Film Favorit:** Menyimpan, menampilkan, dan menghapus film ke dalam daftar favorit masing-masing pengguna di basis data lokal.
- **Dukungan Multi-Bahasa (Localization):** Pengaturan pergantian bahasa antarmuka dinamis yang dikelola melalui middleware `SetLanguage`.
- **Dashboard & Panel Kontrol:** Antarmuka admin/pengguna yang responsif berbasis template Stisla (Bootstrap).

---

## Tech Stack

- **Backend:** PHP, Laravel, Blade
- **Database:** MySQL (Eloquent ORM)
- **Frontend:** Bootstrap (Stisla UI), JavaScript, HTML5, CSS3
- **External API:** OMDb REST API
- **Tools:** Composer, Laravel Herd / Laragon, Git & GitHub

---

## Arsitektur & Struktur Proyek

Proyek ini menerapkan pola **MVC (Model-View-Controller)** dengan penambahan **Service Layer** dan **Custom Middleware**:

```text
app/
├── Http/
│   ├── Controllers/
│   │   ├── AuthController.php             # Autentikasi pengguna (login & register)
│   │   └── PanelControl/
│   │       ├── DashboardController.php    # Halaman utama panel pengguna
│   │       ├── MovieController.php        # Pencarian & tampilan detail film
│   │       └── FavoriteController.php     # Manajemen daftar film favorit
│   └── Middleware/
│       ├── CheckLogin.php                 # Proteksi akses halaman terautentikasi
│       └── SetLanguage.php                # Pengaturan bahasa antarmuka (lokalisasi)
├── Models/
│   ├── User.php                           # Model pengguna
│   └── Favorite.php                       # Model daftar film favorit
└── Services/
    ├── AuthService.php                    # Logika bisnis autentikasi
    └── MovieService.php                   # Integrasi HTTP client ke OMDb REST API
```

---

## Alur Kerja Data

1. **Lokalisasi:** Middleware `SetLanguage` menerapkan preferensi bahasa pengguna saat halaman dimuat.
2. **Autentikasi:** `AuthController` meneruskan kredensial ke `AuthService` untuk memverifikasi sesi pengguna pada database MySQL, lalu middleware `CheckLogin` membuka akses ke panel utama.
3. **Konsumsi API:** Saat pengguna mencari film, `MovieController` memanggil `MovieService` (menggunakan konfigurasi `config/omdb.php`) untuk meminta data ke OMDb REST API dan merender respons JSON ke tampilan Blade.
4. **Penyimpanan Favorit:** `FavoriteController` mencatat metadata film pilihan pengguna ke tabel `favorites` di MySQL melalui model `Favorite`.

---

## Cara Clone & Menjalankan Proyek

### Prasyarat
- PHP >= 8.2 & Composer
- MySQL (bisa menggunakan **Laragon** atau **Laravel Herd**)
- Git terinstal di komputer
- API Key gratis dari [OMDb API](https://www.omdbapi.com/apikey.aspx)

### Langkah-langkah

1. **Clone repositori ini ke komputer lokal**
   ```bash
   git clone [https://github.com/ZEY00-ai/OMDB_2A.git](https://github.com/ZEY00-ai/OMDB_2A.git)
   cd OMDB_2A
   ```

2. **Instal dependensi PHP**
   ```bash
   composer install
   ```

3. **Salin dan atur file konfigurasi `.env`**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   Buka file `.env`, lalu sesuaikan koneksi database MySQL dan masukkan API Key OMDb Anda:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=omdb_db
   DB_USERNAME=root
   DB_PASSWORD=

   OMDB_API_KEY=masukkan_api_key_anda_di_sini
   ```

4. **Jalankan migrasi tabel database**
   ```bash
   php artisan migrate
   ```

5. **Jalankan aplikasi**
   ```bash
   php artisan serve
   ```
   Buka `http://127.0.0.1:8000` di browser (atau akses melalui virtual host jika menggunakan **Laravel Herd** / **Laragon**).
