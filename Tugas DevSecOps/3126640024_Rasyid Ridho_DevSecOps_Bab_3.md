## BAB 3 : DOCKER NETWORK, VOLUME, BIND MOUNT, TMPFS, DAN LAPORAN WORKSHOP DEVOPS COMPOSE

## Rasyid Ridho (3126640024) Oleh:

## Dr. Ferry Astika Saputra, ST, M.Sc Dosen Pengajar:

## PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA INFORMATIKA 2026


## PRAKTIKUM 3

- 1. Membuat network bernama lab-net dengan ip subnet 172.20.0.0/16 dan menggunakan driver bridge

- 2. Menjalankan 2 kontainer dengan nama server-a dan server-b dengan menggunakan image nginx:alpine


- 3. Membuat volume, menjalan kontainer sementara, dan menyimpan catatan untuk volume yang didapatkan

```
\$ docker volume create data-vol
data-vol
8 $ docker volume ls
DRIVER VOLUME NAME
local data-vol
$ docker run -d --name writer -v data-vol:/app/data alpine:3.20 sh -c "while true;
date >> /app/data/log. txt; sleep 5; done”
$ sleep 15
$ docker rm -f writer
ter
$ docker run --rm -v data-vol:/data alpine:3.20 cat /data/log.txt
Sep 12 02:53:08 2026
Sep 12 02 2026
Sep 12 02 2026
Sep 12 02:53: 2026
Sep 12 02: 2026
Sep 12 02:53: 2026
Sep 12 2026
Sep 12 H 3 2026
$ docker run --rm -v data-vol:/source:ro -v $(pwd):/backup alpine:3.20 tar czf /ba
ckup/data-vol-backup. tar.gz -C /source .
1s
compose.yaml tar.gz nginx. conf
```

- 4. Membuat compose yaml

```
: nginx:alpine
- "127.0.0.1:8080:80" : labdb
labuser
conf:ro . labpass123 - conf: /etc/nginx/conf.d/default.
- ./html:/usr/share/nginx/html:ro ta
- frontend - pg-data:/var/lib/postgresql/data
- app backend
- CMD-SHELL
- pg_isready -U labuser -d labdb
5s
55
: labpass123
- frontend
- backend
service_healthy
```

- 5. Membuat aplikasi Flask


## 6. Membuat App.py

## 7. Membuat Dockerfile aplikasi

## 8. Membuat konfigurasi nginx


## 9. Membuat halaman tampilan statis

## 10. Verifikasi compose config

```
~/docker-1lab/bab-3\$ doc compose confi
app:
build
DB_HOST:
DB_NAVE:
labuser
backend: null
: null
POSTGRES_DB: labdk
6 WORD:
SHELL
y -U labuser -d 1
16-alpine
```

## 11. Cek services yang akan dibuat


- 12. Jalankan docker compose dan uji aplikasi

- 13. Log Aplikasi


## ANALISIS

## 1. Permasalahan yang muncul

Permasalahan yang dihadapi saat mencoba praktikum ini adalah terdapat ketidak sinkronan

antara file html yang ingin ditampilkan dengan yang dikonfigurasi dalam file nginx.conf. File yang dibuat bernama index.html dan terdapat dalam folder /html. Namun, pada file nginx.config bagian location yang dituliskan pada konfigurasi tersebut adalah static.html yang terdapat pada folder /html. Ketidaksinkronan ini menjadi masalah yang membuat saat url diakses akan mengembalikan not found karena file yang dituju tidak pernah ada. Cara mengatasi permasalahan ini adalah dengan menyesuaikan penamaan yang ada pada file konfigurasi dengan nama file tampilan yang ada sehingga url yang dituju dapat menampilkan file yang sesuai.

## 2. Analisis Risiko

Pada file compose.yaml, kredensial basis data seperti password masih ditulis secara teks di dalam env. Hal ini membuat celah keamanan yang dapat dimanfaatkan untuk dapat melihat kredensial tersebut melalui docker inspect apabila terdapat akses atau apabila file konfigurasi ini terupload ke docker hub.

## 3. Rekomendasi

Mengatasi risiko yang ada, rekomendasi yang dapat diberikan adalah dengan mengganti penggunaan env biasa dengan dengan mekanisme docker secrets. Dengan menggunakan docker secrets, kata sandi tidak akan dituliskan didalam compose tapi akan langsung diinject ke RAM kontainer (/run/secrets/) sehingga tidak digital dalam docker inspect.
