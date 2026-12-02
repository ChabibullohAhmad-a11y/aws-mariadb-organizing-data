# AWS Lab: Organizing Data in MariaDB

Dokumentasi praktikum dari program **AWS re/Start** mengenai pengelolaan dan pengorganisasian data pada database relasional menggunakan **MariaDB** melalui **AWS Systems Manager (Session Manager)**.

## 🎯 Tujuan Proyek
* Menghubungkan ke instance Amazon EC2 (*Command Host*) secara aman tanpa memerlukan SSH key pair menggunakan **AWS Systems Manager Session Manager**.
* Mengakses server database **MariaDB** dan mengeksekusi perintah SQL untuk menganalisis dataset negara dan populasi dunia.
* Mengorganisasi hasil query menggunakan klausa pengelompokan (`GROUP BY`), fungsi agregasi, dan pengurutan multi-kolom (`ORDER BY`).

## 🛠️ Layanan & Teknologi yang Digunakan
* **Amazon EC2**: Sebagai *Command Host* untuk menjalankan klien database.
* **AWS Systems Manager (Session Manager)**: Akses terminal berbasis browser yang aman.
* **MariaDB / SQL**: Sistem manajemen basis data relasional untuk eksekusi query data.

## 🚀 Ringkasan Pengerjaan
1. **Koneksi Aman ke Server**: Membuka sesi terminal pada instance `Command Host` di region `us-west-2` melalui fitur *Session Manager*.
2. **Akses Database**: Masuk ke konsol interaktif MariaDB untuk memuat database sampel (`world`).
3. **Pengorganisasian Data (SQL Query)**: Menjalankan query untuk mengelompokkan data negara berdasarkan wilayah (*Region*), menghitung peringkat populasi di setiap wilayah, serta mengurutkan data dari populasi terbesar hingga terkecil (menghasilkan 239 baris data terstruktur).

## 📸 Bukti Pengerjaan (Screenshots)

### 1. Hasil Eksekusi Query SQL di MariaDB (via Session Manager)
<img width="1920" height="1030" alt="273" src="https://github.com/user-attachments/assets/fc519039-1cec-43a3-adb7-dabdf62ec3c5" />


### 2. Status Penyelesaian Lab (1/1 Points)
<img width="960" height="1030" alt="Lab 273" src="https://github.com/user-attachments/assets/d4b42f2d-0fe3-41af-b623-5fb944482509" />

