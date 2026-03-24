# Tugas Docker Compose: WordPress, MySQL & Redis Stack

---
Nama : Rizqie Adri Ananto

NIM  : A11.2023.15187

##  Langkah-langkah Menjalankan Stack

1.  **Persiapan Folder** Pastikan file `docker-compose.yml` berada di dalam folder project Anda.
2.  **Menjalankan Services** Buka terminal/command prompt pada direktori tersebut, lalu jalankan:
    ```bash
    docker-compose up -d
    ```
3.  **Akses WordPress** Buka browser dan akses [http://localhost:8000](http://localhost:8000).
4.  **Proses Instalasi** Selesaikan instalasi WordPress (pilih bahasa, isi judul situs, dan buat akun admin).
5.  **Konfigurasi Redis (Bonus)** Masuk ke Dashboard -> Plugins -> Add New. Cari "Redis Object Cache", Install, lalu klik **Enable Object Cache**.

---

## 📸 Dokumentasi & Verifikasi

### 1. Screenshot WordPress Installation Page
![Installation](dokumentasi/instalasiwordpress.png)

### 2. Screenshot WordPress Dashboard
![Dashboard](dokumentasi/dashboardwordpress.png)

### 3. Screenshot `docker ps` (3 Containers Running)
![Docker PS](dokumentasi/dockerps.png)

### 4. Screenshot Redis CLI Ping Test

![Redis Ping](dokumentasi/pong.png)

---

## Jawaban Pertanyaan

**1. Kenapa perlu volume untuk MySQL?** Container secara default bersifat *ephemeral*, artinya semua data di dalamnya akan terhapus jika container di-stop atau dihapus. Volume digunakan untuk memetakan direktori `/var/lib/mysql` di dalam container ke storage permanen di host (laptop), sehingga database tetap aman meskipun container di-restart.

**2. Apa fungsi `depends_on`?** `depends_on` berfungsi untuk mengatur urutan *startup* layanan. Dalam kasus ini, WordPress harus menunggu MySQL dan Redis siap terlebih dahulu sebelum mencoba melakukan koneksi database agar tidak terjadi error *Connection Refused*.

**3. Bagaimana cara WordPress container connect ke MySQL?** WordPress terhubung menggunakan fitur **Docker DNS**. Di dalam file `docker-compose.yml`, kita mendefinisikan service database dengan nama `db`. WordPress cukup memanggil host `db` tersebut untuk berkomunikasi melalui network internal yang dibuat oleh Docker Compose.

**4. Apa keuntungan pakai Redis untuk WordPress?** Redis berfungsi sebagai *Object Cache*. Keuntungannya adalah mempercepat waktu loading halaman karena query database yang sering dipanggil akan disimpan di dalam RAM (memori cepat), sehingga beban kerja MySQL berkurang secara signifikan.

---
# tugas-dockerize-wordpress
# tugas-dockerize-wordpress
