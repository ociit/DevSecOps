# BAB 3 : DOCKER NETWORK, VOLUME, BIND MOUNT, TMPFS, DAN LAPORAN WORKSHOP DEVOPS COMPOSE

Oleh: Rasyid Ridho (3126640024)

Dosen Pengajar: Dr. Ferry Astika Saputra, ST, M.Sc

PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA INFORMATIKA 2026

##

## PRAKTIKUM 3
1. Membuat network bernama lab-net dengan ip subnet 172.20.0.0/16 dan menggunakan driver bridge

![gambar3_1](assets/gambar3_1.png)

2. Menjalankan 2 kontainer dengan nama server-a dan server-b dengan menggunakan image nginx:alpine

![gambar3_2](assets/gambar3_2.png)

3. Membuat volume, menjalan kontainer sementara, dan menyimpan catatan untuk volume yang didapatkan

![gambar3_3](assets/gambar3_3.png)

4. Membuat compose yaml

![gambar3_4](assets/gambar3_4.png)

![gambar3_5](assets/gambar3_5.png)

5. Membuat aplikasi Flask

![gambar3_6](assets/gambar3_6.png)

6. Membuat App.py

![gambar3_7](assets/gambar3_7.png)

![gambar3_8](assets/gambar3_8.png)

7. Membuat Dockerfile aplikasi

![gambar3_9](assets/gambar3_9.png)

8. Membuat konfigurasi nginx

![gambar3_10](assets/gambar3_10.png)

9. Membuat halaman tampilan statis

![gambar3_11](assets/gambar3_11.png)

10. Verifikasi compose config

![gambar3_12](assets/gambar3_12.png)

![gambar3_13](assets/gambar3_13.png)

11. Cek services yang akan dibuat

![gambar3_14](assets/gambar3_14.png)

12. Jalankan docker compose dan uji aplikasi

![gambar3_15](assets/gambar3_15.png)

![gambar3_16](assets/gambar3_16.png)

13. Log Aplikasi

![gambar3_17](assets/gambar3_17.png)


##

## ANALISIS

1. Permasalahan yang muncul

Permasalahan yang dihadapi saat mencoba praktikum ini adalah terdapat ketidak sinkronan antara file html yang ingin ditampilkan dengan yang dikonfigurasi dalam file nginx.conf. File yang dibuat bernama index.html dan terdapat dalam folder /html. Namun, pada file nginx.config bagian location yang dituliskan pada konfigurasi tersebut adalah static.html yang terdapat pada folder /html. Ketidaksinkronan ini menjadi masalah yang membuat saat url diakses akan mengembalikan not found karena file yang dituju tidak pernah ada. Cara mengatasi permasalahan ini adalah dengan menyesuaikan penamaan yang ada pada file konfigurasi dengan nama file tampilan yang ada sehingga url yang dituju dapat menampilkan file yang sesuai.

2. Analisis Risiko

Pada file compose.yaml, kredensial basis data seperti password masih ditulis secara teks di dalam env. Hal ini membuat celah keamanan yang dapat dimanfaatkan untuk dapat melihat kredensial tersebut melalui docker inspect apabila terdapat akses atau apabila file konfigurasi ini terupload ke docker hub.

![gambar3_18](assets/gambar3_18.png)


3. Rekomendasi

Mengatasi risiko yang ada, rekomendasi yang dapat diberikan adalah dengan mengganti penggunaan env biasa dengan dengan mekanisme docker secrets. Dengan menggunakan docker secrets, kata sandi tidak akan dituliskan didalam compose tapi akan langsung diinject ke RAM kontainer (/run/secrets/) sehingga tidak digital dalam docker inspect.
