# 📱 Aplikasi Biodata Siswa - Flutter & PHP

Tugas aplikasi biodata siswa menggunakan **Flutter** sebagai Frontend dan **PHP (PDO)** sebagai Backend API dengan database **MySQL**.

## 📸 Tampilan Aplikasi
![Daftar Siswa](screenshots/home.png)
*Tambahkan screenshot lainnya di sini*

## 🛠️ Fitur
* Menampilkan daftar siswa dari database
* Menambah data siswa baru
* Mengubah data siswa yang sudah ada
* Navigasi antar halaman (Home, Create, Edit, Detail)

## 🚀 Cara Instalasi

### 1. Backend (XAMPP)
* Pindahkan folder `backend_php` ke folder `htdocs`
* Import database menggunakan file `database.sql`:
    ```sql
    CREATE TABLE `siswa` (
      `id` int(11) NOT NULL AUTO_INCREMENT,
      `nis` varchar(16) NOT NULL,
      `nama` varchar(50) NOT NULL,
      `tplahir` varchar(50) NOT NULL,
      `tglahir` date NOT NULL,
      `kelamin` varchar(15) NOT NULL,
      `agama` varchar(15) NOT NULL,
      `alamat` varchar(200) NOT NULL,
      PRIMARY KEY (`id`)
    );
    ```

### 2. Frontend (Flutter)
* Pastikan koneksi internet stabil.
* Ubah IP Address pada file `lib/models/api.dart` sesuaikan dengan IP laptop kamu:
    ```dart
    // Contoh: 10.2.16.29
    static String host = "10.2.16.29"; 
    ```
* Jalankan perintah:
    ```bash
    flutter pub get
    flutter run
    ```

## 📂 Struktur Proyek
* `lib/models/`: Model data dan konfigurasi API
* `lib/views/`: Halaman UI (Home, Create, Edit, Detail)
* `backend_php/`: Script PHP untuk akses database

---
**Dibuat oleh:** MUHAMMAD REVAN
