## BAB 2 : KONSEP CONTAINER DAN INSTALASI DOCKER LAPORAN WORKSHOP DEVOPS

## Rasyid Ridho (3126640024) Oleh:

## Dr. Ferry Astika Saputra, ST, M.Sc Dosen Pengajar:

## PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA INFORMATIKA 2026


## PRAKTIKUM 2

- A. Menyiapkan arsitektur Laboratorium dan Prasyarat Lingkungan

- 1. Membuat direktori docker-lab/bab-2

- B. Instalasi Docker Ubuntu

- 1. Install Docker

- 2. Pengaturan Hak Akses

- 3. Verifikasi Container Berjalan

- C. Container Nginx dan Ubuntu interaktif

- 1. Mengunduh image web server Nginx versi 1.26 dari docker hub


- 2. Memberi nama dan menjalankan container dari image web server

- 3. Observasi catatan log container

- 4. Mengakses web server

Mengirimkan request menggunakan perintah curl atau langsung membuka browser dengan memasukkan url yang sesuai dengan container yang sedang berjalan yaitu localhost:8080.

- 5. Menjalankan container berbasis sistem operasi ubuntu 22.04 secara interaktif


- D. Dockerfile Custom Web Statis

- 1. Membuat direktori

- 2. Membuat halaman HTML custom

- 3. Membuat dan menyusun Dockerfile

- 4. Menjalankan kompilasi image secara utuh

- 5. Melakukan deployment atau Menjalankan kontainer menggunakan image lokal yang telah berhasil dikompilasi


*Docker Lab PENS (punya ociit)*

Container berhasil berjalan.

## ANALISIS

## A. Masalah yang didapati dan dan cara mendiagnosisnya

- 1. Kesalahan sintaks pada nama base image

kesalahan sintaks pada saat penulisan image yang seharusnya ditulis dengan FROM

nginx:1.26-alpine => ditulis menjadi FROM nginx.1.26-alpine.Hal ini membuat terjadinya kesalahan (error) pada saat membangun kontainer dengan image yang terdapat typo tersebut. Penyelesaian yang dilakukan cukup sederhana dengan melakukan overwrite atau menulis ulang image dengan benar. Kesalahan juga mudah diketahui dengan bantuan pesan informasi saat terjadi kesalahan dalam membangun kontainer.

- 2. Gagal membuat (build) image karena kekurangan argumen tambahan

Permasalahan selanjutnya adalah hilangnya konteks karena kurangnya argumen sehingga

kontainer gagal di-build. Perintah build yang dijalankan membutuhkan sebuah argumen tambahan berupa parameter lokasi direktori (build context). Diagnosa didapatkan dengan mudah atas bantuan panduan penggunaan yang diberikan oleh CLI Docker. Masalah terselesaikan dengan menambahkan spasi dan tanda titik ( .) diakhir perintah untuk merepresentasikan direktori kerja yang sedang digunakan saat ini.

- 3. Ketiadaan berkas konfigurasi orkestrasi (docker-compose.yml)


Permasalahan selanjutnya didapatkan saat mencoba untuk mengeksplorasi atau

menggunakan docker compose. Diagnosa permasalahan dilakukan dengan mencari referensi terkait masalah yang dihadapi dengan modul pembelajaran terkait. Didapatkan bahwa docker compose memang telah terinstal di dalam sistem operasi namun untuk menjalanakan docker compose diperlukan berkas konfigurasi bernama docker-compose.yml.

Setelah melakukan percobaan, akhirnya berhasil mencoba untuk menjalankan docker

compose dengan menggunakan konfigurasi yang sederhana.

- B. Risiko Keamanan atau Operasional yang Relevan

- 1. Risiko Hak Akses

- Jika menggunakan instalasi docker berbasis root dan memasukkan pengguna ke dalam grup docker, maka setiap aplikasi atau pengguna dalam sistem dapat memegang kunci kendali penuh atas sistem operasi utama. Hal ini memunculkan risiko apabila seorang hacker berhasil menyusup masuk ke dalam container web yang memiliki celah keamanan, mereka dapat keluar dari container dan mengambil alih seluruh komputer host sebagai root. Ada baiknya menggunakan fitur Docker rootless sehingga user non admin tetap dapat mengakses docker tanpa harus memiliki akses sebagai administrator (sudo).

- 2. Risiko Penggunaan Image Publik Menggunakan image mentah dari internet tanpa menentukan atau memindai kerentanan berisiko memasukkan perangkat lunak berbahaya atau kode usang yang memiliki celah keamanan terbuka ke dalam infrastruktur.

- C. Rekomendasi

- 1. Menggunakan Rootless Mode secara menyeluruh

- 2. Menerapkan pemindaian/pengecekan image sebelum di-deploy
