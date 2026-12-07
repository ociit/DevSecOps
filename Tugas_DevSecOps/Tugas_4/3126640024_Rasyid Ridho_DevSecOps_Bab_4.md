# LAPORAN PRAKTIKUM WORKSHOP DEVOPS BAB 4: WEB SERVICE CONTAINER, REVERSE PROXY, DAN ENKRIPSI TLS (APACHE, NGINX, DAN FLASK API)

Oleh: 
- Rasyid Ridho (3126640024) 
- Zhulva Priya Abhipraya (3126640034)
- M. Bagas Prayogi (3126640057)

Dosen Pengajar: Dr. Ferry Astika Saputra, ST, M.Sc 

PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA 2026

##

## 1. PENDAHULUAN DAN TUJUAN PRAKTIKUM

### 1.1 Latar Belakang dan Konsep Boundary Aplikasi 

Web service dalam arsitektur terkontainerisasi bertindak sebagai titik batas (application boundary) yang menghubungkan pengguna eksternal dengan logika bisnis internal. Pada arsitektur modern berbasis DevSecOps, penataan web service tidak hanya berfokus pada penyajian konten, melainkan pada pembatasan permukaan serangan (attack surface reduction). Menggunakan Nginx sebagai Reverse Proxy di garis depan memungkinkan pemisahan peran secara tegas: Nginx menangani terminasi TLS, pemfilteran request, dan pengalihan trafik (routing), sedangkan layanan backend seperti Apache HTTP Server dan Flask API beroperasi di jaringan tertutup tanpa eksposur port publik secara langsung. 

### 1.2 Perbandingan Arsitektur Nginx vs Apache HTTPD

Dalam pengelolaan web service, memahami perbedaan arsitektur antara Apache HTTPD dan Nginx sangat penting untuk menentukan komponen yang tepat sesuai dengan kebutuhan layanan: 

|**Aspek**|**Apache HTTPD**|**Nginx**|
|---|---|---|
|Arsitektur|Process/thread per request|Event-driven asynchronous|
|Direktori config|/usr/local/apache2/conf|/etc/nginx|
|Document root|/usr/local/apache2/htdocs|/usr/share/nginx/html|
|Reverse proxy|mod_proxy|proxy_pass built-in|
|Use case lab|Virtual host dan<br>kompatibilitas .htaccess|Reverse proxy, static file, TLS<br>termination|

### 1.3 Konsep Event-Driven Asynchronous pada Nginx 

Berbeda dari model tradisional Apache yang menahan satu thread untuk setiap request HTTP yang masuk, Nginx menerapkan arsitektur Event-Driven Asynchronous berbasis Event Loop. Ketika request HTTP diterima, Nginx mendaftarkannya sebagai event I/O non-blocking. Worker process Nginx tidak duduk diam menunggu backend (Flask/Apache) memproses data, melainkan langsung kembali melayani request dari klien lain. Saat backend selesai memproses respons, OS mengirimkan sinyal pemicu (event trigger/data ready), dan Nginx meneruskan respons HTTP tersebut ke klien. Mekanisme ini memecahkan masalah C10K (Concurrent 10,000 connections) dengan konsumsi CPU dan RAM yang sangat efisien. 

### 1.4 HTTP, Routing, dan Header Terpercaya

![gambar4_111](assets/gambar4_111.png)

*Gambar4_1. Peta Konsep Reverse Proxy pada arsitektur web service*

Berikut adalah arsitektur web service dimana reverse proxy bertindak sebagai batas keamanan utama (boundary) antara klien dan jaringan internal. Proksi menerima permintaan HTTP dari klien yang sah dan meneruskannya ke backend dengan menyematkan header spesifik seperti X-Forwarded-Proto dan X-Forwarded-For. Header ini krusial untuk mempertahankan konteks koneksi asli. Keberadaan proxy juga berfungsi sebagai lapisan mitigasi terhadap manipulasi lalu lintas jaringan. Terdapat skenario ancaman di mana penyerang (Attacker) mencoba mengeksploitasi sistem dengan menyisipkan _Fake Header_ secara langsung. Namun, alur tersebut menunjukkan bahwa injeksi ini ditolak atau tidak akan berhasil apabila konfigurasi proksi untuk X-Forwarded header diterapkan secara presisi. Konfigurasi ini memastikan bahwa aplikasi internal hanya memproses header yang telah disanitasi dan diteruskan oleh proksi yang sah. 

Pada lapisan terdalam, layanan backend melengkapi arsitektur ini dengan menerapkan kontrol pertahanan berbasis validasi dan normalisasi. Backend secara eksplisit dikonfigurasi dengan aturan Only Trust ke Host Proxy, menolak interaksi langsung dari luar jaringan internal. Setelah menerima permintaan, backend melakukan normalisasi path untuk menyamarkan format URL, yang kemudian dipecah menjadi dua penanganan: memblokir path yang tidak sesuai dan merutekan anomali ke Control Failure Path. Penanganan kegagalan secara terkendali ini mengembalikan kode status standar (seperti 404, 405, 413, atau 5xx), sehingga sistem dapat menolak permintaan yang berbahaya tanpa membocorkan struktur internal aplikasi. 

### 1.5 Mekanisme Penyimpanan dan Pengamanan Private Key TLS/SSL

Private key TLS (seperti lab.key) merupakan rahasia kriptografi paling krusial yang digunakan untuk mendekripsi trafik HTTPS. Berdasarkan prinsip DevSecOps, pengamanan private key mengikuti aturan ketat berikut: 

1. Larangan Embedding dalam Image/Git: Private key tidak boleh dimasukkan ke dalam Dockerfile, image container, maupun komit repositori Git. 

2. Runtime Secret / Read-Only Mount: Key dipasang saat runtime menggunakan bind mount berstatus read-only (:ro) atau Docker Secrets. 

3. Minimum File Permission: Mengatur izin akses berkas secara ketat menggunakan chmod 600 certs/lab.key di host, sehingga hanya pemilik/proses berwenang yang dapat membaca file tersebut. 

##

## 2. ARSITEKTUR LABORATORIUM DAN LINGKUNGAN PRAKTIKUM 

### 2.1 Spesifikasi Lingkungan Kerja 

Seluruh rangkaian eksekusi praktikum dijalankan pada lingkungan terisolasi Windows Subsystem for Linux 2 (WSL 2) distro Ubuntu 22.04 LTS di bawah akun pengguna non-root ```devopsabhi@ASUS```. Hal ini menjamin penerapan prinsip least privilege pada sistem operasi host. 

|**Sistem Operasi Host**|Windows 11 Home / WSL 2 (Ubuntu 22.04 LTS)|
|---|---|
|Pengguna / Hostname Linux|```devopsabhi@ASUS``` (Non-root user)|
|Direktori Kerja Utama|```~/docker-lab/bab-4```|
|Engine & Orchestrator|Docker Desktop WSL 2 Integration (Docker Engine 26.x, Compose v2)|
|Port Mappings Host|```127.0.0.1:8084``` (HTTP Redirect) & ```127.0.0.1:8443``` (HTTPS TLS)|
|Internal Bridge Network|```web-net``` (Driver: bridge, Isolated backend)|


### 2.2 Arsitektur Multi-Container dan Topologi Jaringan 

Arsitektur Bab 4 terdiri dari 3 service utama yang saling terhubung dalam jaringan internal web-net. Nginx bertindak sebagai satu-satunya pintu masuk (Single Point of Entry) yang menerima request publik, melakukan verifikasi TLS, lalu membaginya berdasarkan URI path: 

1. Routing Web Statis (/): Path / dialihkan ke service apache-web pada port internal 80 untuk menyajikan halaman HTML statis. 
2. Routing API Dinamis (/api/): Path /api/ dialihkan ke service flask-app pada port internal 5000 untuk menyajikan respons JSON dinamis. 

##

## 3. LANGKAH-LANGKAH PRAKTIKUM DAN EKSEKUSI TEKNIS 

### 3.1 Inisialisasi Struktur Direktori Kerja 

Langkah awal diawali dengan pembuatan struktur folder terorganisir di bawah direktori ```~/docker-lab/bab-4``` sebagai berikut: 

![gambar4_2](assets/gambar4_2.png)

### 3.2 Generasi Sertifikat Digital TLS Self-Signed 

Sertifikat kriptografi TLS dibuat menggunakan OpenSSL dengan kunci RSA 2048-bit dan masa berlaku 365 hari. Sertifikat dilengkapi ekstensi Subject Alternative Name (SAN) agar dikenali valid untuk localhost dan IP ```127.0.0.1```: 

![gambar4_3](assets/gambar4_3.png)

### 3.3 Pengembangan Service Backend (Apache & Flask Gunicorn Non-Root)

Aplikasi web statis disiapkan pada ```apache/sites/index.html``` dengan konten HTML kustom: 

![gambar4_6](assets/gambar4_6.png)

Selanjutnya, dikembangkan aplikasi Flask API dinamis pada ```app/app.py``` beserta berkas ```app/requirements.txt``` : 

![gambar4_8](assets/gambar4_8.png)

![gambar4_7](assets/gambar4_7.png)

### 3.4 Konfigurasi Nginx Reverse Proxy dan Redireksi HTTPS 

Konfigurasi Nginx ditulis pada ```nginx/conf/default.conf``` untuk menangani TLS termination, redireksi HTTP 301, pencatatan header terpercaya, serta pengalihan lokasi URI: 

![gambar4_4](assets/gambar4_4.png)

### 3.5 Orkestrasi Multi-Container via Docker Compose (compose.yaml) 

Seluruh komponen diorkestrasikan secara deklaratif dalam berkas ```compose.yaml```. Terjadi penyesuaian pemetaan port host dari ```8080``` menjadi ```8084``` untuk menghindari port collision pada sistem Windows/WSL2: 

![gambar4_9](assets/gambar4_9.png)

##

## 4. ANALISIS HASIL DAN TROUBLESHOOTING KENDALA OPERASIONAL 

### 4.1 Verifikasi Status Stack dan Pengujian Konektivitas 

Setelah mengeksekusi docker compose up -d --build, status kontainer diperiksa melalui docker compose ps: 

![gambar4_10](assets/gambar4_10.png)

Selanjutnya dilakukan tiga tahap pengujian konektivitas menggunakan curl: 

  a. Pengujian Redireksi HTTP ke HTTPS (```Port 8084```)
  
  Mengembalikan respons ```HTTP/1.1 301 Moved Permanently``` yang mengarahkan trafik ke lokasi ```https://localhost:8443/```. 
  
  b. Pengujian Akses HTTPS Apache (```Port 8443```) 
  
  Mengembalikan respons ```HTTP/1.1 200 OK``` beserta seluruh Security Headers dan konten HTML Apache statis. 

![gambar4_11](assets/gambar4_11.png)

  c. Pengujian Akses Routing Flask API (```/api/```)
  
  Mengembalikan respons JSON dari Flask API yang mengonfirmasi penerimaan header ```X-Forwarded-Proto: https```. 

### 4.2 Problem Solving Kendala Operasional Real-World 

Selama eksekusi praktikum, terjadi dua kendala teknis utama yang berhasil dianalisis dan diselesaikan secara sistematis: 

1. Masalah Port Collision & Socket Permission (```Port 8080``` -> ```8084```)

Saat menjalankan ```docker compose up -d``` pertama kali, muncul pesan error ```Ports are not available: listen tcp 127.0.0.1:8080: bind: An attempt was made to access a socket in a way forbidden by its access permissions```. 

Secara teknis, hal ini disebabkan oleh ```port 8080``` host yang termasuk dalam reserved port range oleh sistem Hyper-V / WinNAT Windows. Solusi dilakukan dengan mengubah pemetaan port HTTP pada compose.yaml menjadi ```127.0.0.1:8084:80```. Setelah perubahan port, kontainer proxy dapat melakukan socket binding secara sempurna. 

2. Masalah Terputusnya WSL 2 Integration Docker Desktop:

Terjadi pesan kesalahan ```The command docker could not be found in this WSL 2 distro```. Hal ini disebabkan oleh terputusnya integrasi daemon pasca restart WSL. Solusi dilakukan dengan membuka ```Docker Desktop Settings -> Resources -> WSL Integration, mengaktifkan sakelar toggle untuk distro Ubuntu, lalu mengeksekusi Apply & restart```. 

## 5. EVALUASI KEAMANAN (DEVSECOPS) DAN KESIMPULAN 

### 5.1 Evaluasi Keamanan Infrastruktur Web

Implementasi praktikum Bab 4 telah memenuhi pilar dasar keamanan DevSecOps: 

**1. Hardening Pengguna Kontainer:** Penggunaan pengguna non-root (appuser, UID 10001) pada kontainer Flask mencegah potensi privilege escalation ke host jika terjadi kerentanan pada aplikasi. 

**2. Immutable Volume Mount:** Penggunaan instruksi :ro (read-only) pada volume konfigurasi Nginx dan situs Apache mencegah modifikasi berkas oleh pihak tidak berwenang saat runtime. 

**3. HTTP Security Headers:** Pemasangan header X-Content-Type-Options, X-Frame-Options, dan Referrer-Policy secara konsisten melindungi klien dari serangan MIME-sniffing dan Clickjacking. 

### 5.2 Kesimpulan Praktikum 

Berdasarkan seluruh hasil eksperimen dan pengujian yang dilakukan, dapat disimpulkan bahwa: 

1. Nginx berhasil diimplementasikan sebagai Reverse Proxy tunggal yang mengendalikan lalu lintas HTTP/HTTPS dan membaginya secara tepat ke backend Apache (statis) dan Flask (dinamis). 

2. Penerapan TLS termination pada Nginx terbukti mampu mengamankan komunikasi data dari luar (HTTPS) tanpa membebani pemrosesan pada aplikasi backend. 

3. Penggunaan Docker Compose dengan fitur healthcheck dan kustomisasi port binding (8084) mampu menghadirkan infrastruktur mikroservis yang tangguh, terisolasi, dan mudah dikelola. 

