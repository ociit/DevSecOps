# BAB 2 : KONSEP CONTAINER DAN INSTALASI DOCKER LAPORAN WORKSHOP DEVOPS

Oleh: Rasyid Ridho (3126640024)

Dosen Pengajar: Dr. Ferry Astika Saputra, ST, M.Sc

PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA INFORMATIKA 2026

##

## PRAKTIKUM 2
### A. Menyiapkan arsitektur Laboratorium dan Prasyarat Lingkungan

1. Membuat direktori docker-lab/bab-2

![gambar2_1](assets/gambar2_1.png)

### B. Instalasi Docker Ubuntu

1. Install Docker

![gambar2_2](assets/gambar2_2.png)

2. Pengaturan Hak Akses

![gambar2_3](assets/gambar2_3.png)

![gambar2_4](assets/gambar2_4.png)

![gambar2_5](assets/gambar2_5.png)

3. Verifikasi Container Berjalan

![gambar2_6](assets/gambar2_6.png)

### C. Container Nginx dan Ubuntu interaktif

1. Mengunduh image web server Nginx versi 1.26 dari docker hub

![gambar2_7](assets/gambar2_7.png)

2. Memberi nama dan menjalankan container dari image web server

![gambar2_8](assets/gambar2_8.png)

3. Observasi catatan log container

![gambar2_9](assets/gambar2_9.png)

4. Mengakses web server

Mengirimkan request menggunakan perintah curl atau langsung membuka browser dengan memasukkan url yang sesuai dengan container yang sedang berjalan yaitu localhost:8080.

![gambar2_10](assets/gambar2_10.png)

![gambar2_11](assets/gambar2_11.png)

5. Menjalankan container berbasis sistem operasi ubuntu 22.04 secara interaktif

![gambar2_12](assets/gambar2_12.png)


### D. Dockerfile Custom Web Statis

1. Membuat direktori

![gambar2_13](assets/gambar2_13.png)

2. Membuat halaman HTML custom

![gambar2_14](assets/gambar2_14.png)

3. Membuat dan menyusun Dockerfile

![gambar2_15](assets/gambar2_15.png)

4. Menjalankan kompilasi image secara utuh

![gambar2_16](assets/gambar2_16.png)

![gambar2_17](assets/gambar2_17.png)

5. Melakukan deployment atau Menjalankan kontainer menggunakan image lokal yang telah berhasil dikompilasi

![gambar2_18](assets/gambar2_18.png)

![gambar2_19](assets/gambar2_19.png)

![gambar2_20](assets/gambar2_20.png)


*Docker Lab PENS (punya ociit)*

Container berhasil berjalan.

##

## ANALISIS

### A. Masalah yang didapati dan dan cara mendiagnosisnya

1. Kesalahan sintaks pada nama base image

![gambar2_21](assets/gambar2_21.png)

kesalahan sintaks pada saat penulisan image yang seharusnya ditulis dengan ```FROM nginx:1.26-alpine``` ditulis menjadi ```FROM nginx.1.26-alpine```.Hal ini membuat terjadinya kesalahan (error) pada saat membangun kontainer dengan image yang terdapat typo tersebut. Penyelesaian yang dilakukan cukup sederhana dengan melakukan overwrite atau menulis ulang image dengan benar. Kesalahan juga mudah diketahui dengan bantuan pesan informasi saat terjadi kesalahan dalam membangun kontainer.

2. Gagal membuat (build) image karena kekurangan argumen tambahan

![gambar2_22](assets/gambar2_22.png)

Permasalahan selanjutnya adalah hilangnya konteks karena kurangnya argumen sehingga kontainer gagal di-build. Perintah build yang dijalankan membutuhkan sebuah argumen tambahan berupa parameter lokasi direktori (build context). Diagnosa didapatkan dengan mudah atas bantuan panduan penggunaan yang diberikan oleh CLI Docker. Masalah terselesaikan dengan menambahkan spasi dan tanda titik ```.``` diakhir perintah untuk merepresentasikan direktori kerja yang sedang digunakan saat ini.

3. Ketiadaan berkas konfigurasi orkestrasi (docker-compose.yml)

![gambar2_23](assets/gambar2_23.png)

Permasalahan selanjutnya didapatkan saat mencoba untuk mengeksplorasi atau menggunakan ```docker compose```. Diagnosa permasalahan dilakukan dengan mencari referensi terkait masalah yang dihadapi dengan modul pembelajaran terkait. Didapatkan bahwa ```docker compose``` memang telah terinstal di dalam sistem operasi namun untuk menjalanakan ```docker compose``` diperlukan berkas konfigurasi bernama ```docker-compose.yml```.

![gambar2_24](assets/gambar2_24.png)

Setelah melakukan percobaan, akhirnya berhasil mencoba untuk menjalankan ```docker compose``` dengan menggunakan konfigurasi yang sederhana.

### B. Risiko Keamanan atau Operasional yang Relevan

1. Risiko Hak Akses

Jika menggunakan instalasi docker berbasis root dan memasukkan pengguna ke dalam grup docker, maka setiap aplikasi atau pengguna dalam sistem dapat memegang kunci kendali penuh atas sistem operasi utama. Hal ini memunculkan risiko apabila seorang hacker berhasil menyusup masuk ke dalam container web yang memiliki celah keamanan, mereka dapat keluar dari container dan mengambil alih seluruh komputer host sebagai root. Ada baiknya menggunakan fitur *Docker rootless* sehingga user non-admin tetap dapat mengakses docker tanpa harus memiliki akses sebagai administrator (sudo).

2. Risiko Penggunaan Image Publik

Menggunakan image mentah dari internet tanpa menentukan atau memindai kerentanan berisiko memasukkan perangkat lunak berbahaya atau kode usang yang memiliki celah keamanan terbuka ke dalam infrastruktur.

### C. Rekomendasi

1. Menggunakan Rootless Mode secara menyeluruh
2. Menerapkan pemindaian/pengecekan image sebelum di-deploy
