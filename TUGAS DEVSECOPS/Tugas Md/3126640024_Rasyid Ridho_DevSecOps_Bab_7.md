# **LAPORAN WORKSHOP DEVOPS BAB-7: Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana** 



<!-- Start of picture text -->
hs<br>pers<br><!-- End of picture text -->

Oleh: Rasyid Ridho (3126640024) 

Dosen Pengajar: 

Dr. Ferry Astika Saputra, ST, M.Sc 

## **PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA** 

**2026** 

1 

### **BAB 1: TUJUAN PRAKTIKUM** 

Pemantauan sumber daya ( _resource monitoring_ ) sangat dibutuhkan untuk menjawab "apa yang sedang terjadi pada sistem" secara kuantitatif melalui data _time-series_ . Praktikum Bab 7 ini bertujuan untuk: 

1. Membangun _stack_ pemantauan terpadu menggunakan Prometheus, Node Exporter, cAdvisor, dan Grafana di atas Docker Compose. 

2. Memahami arsitektur penarikan metrik ( _pull/scrape model_ ) Prometheus melalui jaringan internal DNS Docker tanpa mengekspos seluruh _exporter_ ke jaringan publik/ host. 

3. Mengumpulkan metrik performa perangkat keras _host_ (CPU, RAM, disk) menggunakan Node Exporter serta metrik spesifik setiap _container_ menggunakan cAdvisor. 

4. Menggunakan fungsi agregasi PromQL seperti `rate()` untuk menganalisis metrik bertipe _counter_ secara akurat, serta memvisualisasikannya ke dalam _dashboard_ Grafana. 

### **BAB 2: LANGKAH KERJA DAN PEMBUKTIAN PRAKTIKUM** 

### **1. Inisialisasi Direktori dan Konfigurasi Target Prometheus (** **`prometheus.yml` )** 

Praktikum diawali dengan membuat direktori kerja khusus `~/docker-lab/bab-7` pada lingkungan WSL 2 Ubuntu. Berkas `prometheus.yml` disusun dengan interval pengambilan data ( `scrape_interval` ) setiap 15 detik untuk menarik metrik dari tiga target utama: `prometheus:9090` , `node-exporter:9100` , dan `cadvisor:8080` . 



<!-- Start of picture text -->
i~$ Ls<br>16 d c la docker-1<br>:~$ cd docker-Lab<br>:~/docker-Lab$ 1s<br>jab-2 bab bab-§ 2 mpos es iston 2mb-devsecops-lal<br>:~/docker-Lab$ mkdir -p ~/docker-lab/bab-7<br>:~/docker-lab$ 1s<br>: »-3 bab-5 ba 7 compo t custom-web pmb-d »ps-L<br>:~/docker-Lab$ cd bab-6<br>:~/docker-la -6$ ls<br>compose.yamL fluent-bit.conf 1<br>:~/docker-la $ cd ..<br>:~/docker-Lab$ cd bab-7<br>:~/docker-la 7$<br><!-- End of picture text -->

2 



<!-- Start of picture text -->
:~/docker-Lab/bab-7/} cat << 0 > prometheus.ym<br>global:<br>scrape_interval: 15s<br>scrape_configs:<br>- job_name: prometheus<br>static_configs:<br>- targets: ["prometheus:9090"]<br>- job_name: node<br>static_configs:<br>- targets: ["node-exporter:9100"]<br>- job_name: cadvisor<br>static_configs:<br>- targets: ["cadvisor:8080"]<br>EOF<br><!-- End of picture text -->



<!-- Start of picture text -->
:~/docker-Lab/bab-7$ cat << 'EOF' > compose.yam<br>services:<br>prometheus:<br>image: prom/prometheus: latest<br>ports: ["9090:9090"]<br>volumes:<br>- ./prometheus.yml:/etc/prometheus/prometheus.yml:ro<br>— prom-data: /prometheus<br>grafana:<br>image: grafana/grafana: latest<br>ports: ["3000:3000"]<br>volumes:<br>- grafana-data:/var/lib/grafana<br>depends_on: [prometheus]<br>node-exporter:<br>image: prom/node-exporter:Latest<br>pid: host<br>cadvisor:<br>image: gcr.io/cadvisor/cadvisor:latest<br>privileged: true<br>ports: ["8082:8080"]<br>volumes:<br>- /:/rootfs:ro<br>- /var/run:/var/run:ro<br>- /sys:/sys:ro<br>- /var/lib/docker/:/var/lib/docker:ro<br>volumes:<br>prom-data:<br>grafana-data:<br>EOF<br><!-- End of picture text -->

3 

### **2. Penulisan Manifes Orkestrasi (** **`compose.yaml` ) dan Aktivasi Layanan** 

Berkas `compose.yaml` dibuat untuk menjalankan empat layanan monitoring beserta _persistent volume_ ( `prom-data` dan `grafana-data` ). Layanan `node-exporter` dijalankan dengan mode `pid: host` tanpa pemetaan port ke _host_ demi keamanan, sedangkan `cadvisor` diberi hak akses `privileged: true` agar dapat membaca statistik _cgroup_ seluruh _container_ pada mesin _host_ . Layanan dijalankan menggunakan perintah `docker compose up -d` . 



<!-- Start of picture text -->
1 $ sudo service docker start<br>[sudo: authenticate] Password<br>* Starting Docker: docker [ ok]<br>1 $ docker compose up -d<br>[+] up 39/39<br>Image prom/prometheus: latest<br>Image pron/node-exporter: latest<br>Image grafana/grafana: latest<br>Network bab-7_default<br>Volume bab-7_pron-data<br>Volume bab-7_grafana-data<br>Container bab-7-cadvisor-1<br>Container bab-7-node-exporter-1<br>Container bab-7-prometheus-1<br>Container bab-7-grafana-1<br><!-- End of picture text -->

### 3. Verifikasi Status Container dan Eksposur Port ( `docker compose ps` & `ss -lntp` ) 

Pemeriksaan status layanan dilakukan dengan `docker compose ps` , yang mengonfirmasi bahwa keempat _container_ aktif berjalan ( `Up` dan `Healthy` ). Pemeriksaan soket jaringan host menggunakan `ss -lntp` membuktikan bahwa port yang terbuka ke _host_ hanya port `3000` (Grafana), `8082` (cAdvisor), dan `9090` (Prometheus), sementara port `9100` milik `nodeexporter` hanya terbuka di jaringan internal `bab-7_default` . 



<!-- Start of picture text -->
aM moe onan SERVICE REATED ATU or<br><!-- End of picture text -->

4. Pengujian Query PromQL pada Prometheus dan Visualisasi Grafana 

Akses dilakukan melalui peramban web menuju antarmuka Prometheus ( `http:// localhost:9090` ) untuk mengeksekusi kueri status `up` (yang menghasilkan nilai `1` untuk semua target). Selanjutnya, Prometheus dihubungkan sebagai _Data Source_ di Grafana ( `http://localhost:3000` ) untuk memvisualisasikan metrik penggunaan CPU _container_ menggunakan fungsi `rate(container_cpu_usage_seconds_total[5m])` . 

4 





<!-- Start of picture text -->
€ SD © httprocathost9090/query?g0.expr=ups (SE SS ut=ThigO,res.type=auto8igOres densityem. Oy Q te | lig fF :<br>Q Prometheus (FENREY) 8 ae sate oem<br>: te<br><!-- End of picture text -->

### **BAB 3: ANALISIS TROUBLE, RISIKO KEAMANAN, DAN REKOMENDASI** 

1. Analisis Masalah dan Diagnosis: Pencegahan Bentrok Port cAdvisor ( `8080` ) 

   - Gejala / Potensi Kendala: Secara bawaan pada modul, layanan cAdvisor memetakan port host `8080:8080` atau `8081:8080` . Pada lingkungan laboratorium WSL ini, port `8080` telah diikat ( _bound_ ) oleh layanan `registration-api` dari skenario praktikum Portal PMB, dan port `8081` digunakan oleh `auth-service` . Jika dipaksakan menggunakan port tersebut, Docker Daemon akan menolak menyalakan cAdvisor dengan galat `Bind for 0.0.0.0:8080 failed: port is already allocated` . 

   - Diagnosis & Solusi: Pengecekan daftar soket aktif melalui perintah `ss -lntp` menunjukkan bahwa `127.0.0.1:8080` sudah berstatus `LISTEN` . Solusinya adalah menggeser _host port binding_ pada layanan `cadvisor` di berkas `compose.yaml` menjadi `"8082:8080"` tanpa mengubah port internal _container_ . Dengan demikian, Prometheus tetap melakukan _scrape_ ke `cadvisor:8080` secara internal, sementara akses web ke cAdvisor dari _host_ dialihkan ke port `8082` . 

5 

2. Analisis Risiko Keamanan dan Operasional 

   1. Penggunaan Mode `privileged: true` pada cAdvisor: cAdvisor memerlukan mode _privileged_ dan _bind mount_ direktori sistem sensitif ( `/` , `/var/run` , `/sys` , `/ var/lib/docker` ) secara _read-only_ untuk membaca metrik _container_ lain. Pada lingkungan _multi-tenant_ atau server produksi bersama, mode ini berisiko tinggi menimbulkan celah _container escape_ yang memungkinkan penyerang mengambil alih kendali penuh atas _host_ utama jika terjadi kerentanan pada _image_ cAdvisor. 

   2. Ketiadaan Autentikasi pada Endpoint Metrik & Prometheus: Antarmuka Prometheus ( `9090` ) dan cAdvisor ( `8082` ) diekspos langsung ke alamat `0.0.0.0` tanpa lapisan autentikasi. Endpoint `/metrics` dapat membocorkan informasi sensitif infrastruktur seperti versi kernel, daftar _container_ yang berjalan, jalur _filesystem_ , hingga pola beban trafik aplikasi. 

3. Rekomendasi Perbaikan untuk Lingkungan Produksi ( _Production-Like_ ) 

   - Pembatasan Eksposur Jaringan: Hapus pemetaan port publik pada `cadvisor` dan `prometheus` di `compose.yaml` , lalu letakkan Grafana di belakang _reverse proxy_ (seperti Nginx atau Traefik) yang dilengkapi sertifikat TLS (HTTPS). 

   - Pengamanan Kredensial & Akses: Nonaktifkan akses anonim di Grafana, ganti kredensial bawaan ( `admin/admin` ) menggunakan manajemen _secrets_ , serta terapkan _basic authentication_ atau pembatasan IP ( _firewall_ ) pada antarmuka administrasi Prometheus. 

### **EVALUASI DAN LATIHAN MANDIRI** 

1. Mengapa Prometheus menggunakan _scrape model_ dan bukan hanya _push model_ ? 

_Jawaban:_ Dengan _scrape (pull) model_ , server Prometheus memiliki kendali penuh atas laju pengambilan data ( _rate control_ ) sehingga tidak mudah kewalahan ( _overloaded_ ) saat terjadi lonjakan trafik. Selain itu, Prometheus dapat langsung mendeteksi status kesehatan target secara otomatis (melalui metrik `up=0` jika target gagal dihubungi) tanpa perlu menunggu laporan mati dari _client_ , serta menyederhanakan konfigurasi aplikasi karena target tidak perlu mengetahui alamat IP server monitoring. 

2. Apa dampak `scrape_interval` terlalu kecil terhadap _storage_ dan _network_ ? 

_Jawaban:_ Interval penarikan yang terlalu singkat (misalnya 1 detik) akan meningkatkan frekuensi permintaan HTTP secara drastis, yang membebani _bandwidth_ jaringan internal dan siklus CPU baik pada server Prometheus maupun pada layanan target. Di sisi penyimpanan, jumlah sampel _time-series_ yang masuk per menit akan membengkak berkali-kali lipat, mempercepat konsumsi kapasitas disk TSDB ( _TimeSeries Database_ ) serta memperlambat proses kueri agregasi historis. 

6 

3. Mengapa `rate()` diperlukan untuk _counter_ seperti 

`node_cpu_seconds_total` ? 

_Jawaban:_ Metrik bertipe _counter_ sifatnya kumulatif dan hanya terus bertambah nilainya sejak sistem menyala (dan akan kembali ke nol jika sistem/container mengalami _restart_ ). Membaca nilai mentah _counter_ hanya menghasilkan garis grafik yang terus menanjak tanpa makna operasional. Fungsi `rate()` menghitung laju kenaikan rata-rata per detik dalam rentang waktu tertentu (misalnya `[5m]` ) sekaligus secara otomatis menangani reset nilai akibat _restart_ , sehingga menghasilkan angka utilisasi atau _throughput_ aktual yang akurat. 

4. Apa indikator awal _container_ mengalami _memory pressure_ ? 

_Jawaban:_ Indikator awalnya terlihat ketika metrik `container_memory_working_set_bytes` terus meningkat mendekati batas alokasi maksimumnya ( `container_spec_memory_limit_bytes` ) tanpa pernah turun saat beban berkurang. Gejala ini biasanya diikuti oleh lonjakan aktivitas _page fault_ ( `container_memory_failures_total` dengan tipe `pgmajfault` ), sebelum akhirnya memicu proses _Out-Of-Memory (OOM) Killer_ dari kernel Linux yang menghentikan ( _restart_ ) _container_ secara paksa. 

5. Bagaimana menghubungkan _alert metrics_ dengan pencarian log? 

_Jawaban:_ Korelasi dilakukan dengan menyamakan dimensi waktu ( _timestamp_ ) dan label identitas layanan ( _service/container name_ ). Saat _alert_ metrik memicu notifikasi pada rentang waktu tertentu (misalnya lonjakan CPU atau _error rate_ pada pukul 14:05), operator menggunakan rentang waktu yang sama ditambah toleransi beberapa menit sebelumnya sebagai filter waktu ( `$_timeFilter(time)` ) serta nama _container_ terkait untuk menelusuri pesan galat spesifik ( `WARN` / `ERROR` ) pada sistem _centralized logging_ di Grafana Explore. 

NB (Pernyataan Penggunaan AI): Dalam penyusunan laporan praktikum ini, saya memanfaatkan teknologi Artificial Intelligence (AI) generatif (sebesar ~15%–20%) untuk membantu merapikan struktur penulisan akademis dan memvalidasi sintaks konfigurasi YAML serta kueri PromQL. Seluruh eksekusi perintah di terminal WSL, konfigurasi stack Docker Compose, serta pengambilan bukti tangkapan layar dilakukan secara mandiri pada lingkungan laboratorium pribadi. 

7 

