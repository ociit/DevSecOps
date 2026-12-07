# **BAB 6 : CENTRALIZED LOGGING DENGAN FLUENT BIT DAN POSTGRESQL** 

Oleh: Rasyid Ridho (3126640024) 

Dosen Pengajar: Dr. Ferry Astika Saputra, S.T., M.Sc.

PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA 2026 

##

## **LANDASAN TEORI** 

Lingkungan kontainer bersifat sementara ( _ephemeral_ ), apabila kontainer mati, maka log yang ada di dalamnya akan ikut menghilang. Log yang hanya tersimpan pada kontainer lokal akan membuat proses debugging dan audit menjadi sulit. Centralized logging memecahkan masalah ini dengan memindahkan log ke satu storage terpusat sehingga dapat dicari, dianalisis, dan diaudit dengan lebih konsisten. Fluent-bit adalah sebuah agen logging terpusat yang akan menempel langsung pada titik sumber log (seperti di sebelah mesin Docker) untuk mengumpulkan data mentah secara cepat, memberikan sedikit tag, dan segera melempar data tersebut ke luar (ke aggregator atau storage terpusat). Docker logging driver ```fluentd``` akan mengirimkan log dari stdout/stderr kontainer ke ```fluent-bit/fluentd```, lalu output plugin dapat menyimpan data  ke storage seperti PostgreSQL. 

Log yang disimpan pada PostgreSQL dapat disimpan dengan menggunakan tipe data JSONB. JSONB adalah tipe data khusus dari PostgreSQL untuk menyimpan JSON. Pada umumnya, JSON menyimpan dengan menggunakan JSON standar yaitu berupa teks biasa. JSONB mengurai data JSON tersebut kedalam format biner saat disimpan. Perubahan ini akan menghilangkan spasi/indentasi, tetapi akan membuatnya jauh lebih cepat diproses dan mendukung pembuatan Indeks GIN ( _Generalized Inverted Index_ ) sehingga memungkinkan pencarian kata spesifik di dalam dokumen JSON secara instan. 

Perlu diperhatikan juga bahwa database relasional (RDBMS) bukan selalu menjadi pilihan terbaik untuk volume log yang sangat besar. Penggunaan PostgreSQL dengan tipe data JSONB pada arsitektur laboratorium ini terbukti efektif untuk menyimpan dan mengkueri log terstruktur secara dinamis. Namun, sebagai evaluasi untuk implementasi di lingkungan produksi dengan volume data (ingestion rate) yang masif, arsitektur ini berisiko mengalami hambatan performa (bottleneck) akibat beban komputasi RDBMS. Untuk skala enterprise, pangkalan data relasional ini perlu diganti dengan solusi penyimpanan spesifik observabilitas (log-aggregation system) seperti Grafana Loki atau OpenSearch yang secara arsitektural lebih tangguh dalam menangani data append-only berskala besar. 

### **Centralized Logging dan Observability** 

Sistem logging yang baik tidak hanya memindahkan teks dari terminal kontainer (stdout/stderr) ke storage terpusat, akan tetapi harus mempertahankan konteks, urutan waktu, dan integritas data. Log adalah salah satu dari pilar utama dari Observability. Observability merupakan kemampuan dalam memahami kondisi internal suatu sistem dari luar. _Logging_ (rekaman kejadian), _Metrics_ (angka performa seperti CPU/RAM), dan _Traces_ (pelacakan alur fungsi) merupakan tiga pilar utama Observability. Dalam hal ini, Fluent-Bit berperan sebagai agen yang akan membaca input, melakukan parsing dan filtering log, lalu mengirimkan record output yang ditetapkan untuk disimpan. 

### **Struktur Event dan Kualitas Data** 

Structured logging menggunakan field yang konsisten, misalnya timestamp, severity, service, environment, event type, request ID, trace ID, principal, status, duration, dan outcome. JSON digunakan sebagai format utama karena sifatnya yang rapi dan terstruktur, akan tetapi hal yang perlu diperhatikan selanjutnya adalah kualitas dari data tersebut seperti atribut data yang konsisten. JSON hanya membuat data tersusun dengan rapi dan terstruktur, tidak memastikan isi dari data bersifat konsisten. Oleh karena itu, nama field, satuan durasi, zona waktu, dan kategori error harus distandardisasi (seperti waktu UTC, tingkat keparahan, lingkungan). 

Correlation ID merupakan identitas unik (seperti UUID) yang diinject/disuntikkan saat permintaan pertama kali masuk ke gateway, lalu disebarkan ke setiap layanan backend yang merespon permintaan tersebut. Correlation ID memungkinkan penelusuran satu transaksi melalui reverse proxy, API, database, dan pipeline asynchronous. Correlation ID harus diteruskan atau dibuat pada trust boundary yang jelas. Nilai dari client tidak boleh langsung dipercaya tanpa adanya validasi. Selain itu, untuk mendukung kualitas data logging, log juga perlu membedakan kejadian bisnis, kejadian operasional, dan kejadian keamanan. Semakin jelas dan terklasifikasi dengan baik log yang disimpan, maka akan semakin memudahkan analis dalam melihat kejadian yang sebenarnya terjadi dalam sebuah security event. 

### **Pipeline Input, Parser, Filter, dan Output** 

Pipeline pada Fluent Bit terdiri atas pemrosesan penangkapan ( _Input_ ), distrukturkan ( _Parser_ ), dimodifikasi/dibersihkan ( _Filter_ ), dan dikirim ke penyimpanan ( _Output_ ). Input menentukan sumber record. Kemudian proses parser mengubah representasi teks menjadi field. Selanjutnya filter akan menambah, menghapus, dan atau mentransformasi field. Terakhir, output akan mengirim data ke PostgreSQL atau sistem _observability_ lain. 

Minimisasi data merupakan prinsip di mana kita tidak boleh menyimpan data sensitif secara sembarangan. Hal ini memungkinkan hanya field yang diperlukan untuk operasi, keamanan, kepatuhan, atau analisis yang disimpan. Secret, access token, password, session identifier, dan data pribadi tidak boleh dicatat secara default. Kemudian _Redaction_ adalah proses sensor otomatis di tahap Filter, misalnya mengubah kata sandi, token JWT, atau nomor kartu kredit menjadi karakter ```***``` sebelum log tersebut benar-benar menyentuh pangkalan data PostgreSQL. 

### **PostgreSQL sebagai Backend Laboratorium** 

PostgreSQL sangat ideal bagi lingkup laboratorium mahasiswa sebagai pembelajaran skema dan kueri karena kita bisa memanipulasi akses pengguna dan retensi dengan SQL standar. Meskipun demikian, RDBMS bukan merupakan solusi terbaik untuk penanganan log dari sistem produksi berskala besar. RDBMS (seperti PostgreSQL) memiliki keterbatasan berupa penggunaan mekanisme penguncian ( _locking_ ) dan indeks struktural yang memakan biaya komputasi besar saat menyimpan. Pada saat log dari sistem produksi menghasilkan ribuan log per detik, PostgreSQL akan melambat. Solusi yang biasa digunakan untuk kasus seperti ini adalah menggunakan tumpukan NoSQL dioptimalkan untuk log pencarian teks penuh seperti Elasticsearch, OpenSearch, atau Grafana Loki. 

### **Reliability, Backpressure, dan Pengujian** 

Backpressure merupakan kondisi dimana terjadinya penumpukan input yang tidak dapat dilayani oleh database target akibat kecepatan output lebih rendah daripada input. Aplikasi dapat memberikan input (log) sebanyak ribuan per detik, sementara database tujuan terkadang memiliki keterbatasan penerimaan input. Pada kondisi ini, Fluent Bit bertugas sebagai buffer (tempat penyimpanan sementara) untuk menampung tumpukan log yang terlalu cepat. Penggunaan Buffer Memori (RAM) menunjang kecepatan prosesnya, akan tetapi apabila proses berhenti (sistem mati mendadak), maka seluruh log di RAM akan terhapus. Sedangkan Buffer Sistem Berkas (Disk) jauh lebih aman karena tersimpan pada penyimpanan lokal, akan tetapi apabila Backpressure yang terjadi terlalu lama, ruang di Disk bisa habis dan membuat kinerja server terganggu (lumpuh). 

Kebijakan untuk melakukan Retry, Timeout, dan Drop pada permasalahan ini merupakan hal yang krusial untuk dapat dipertimbangkan dan disepakati oleh analis log dan pengelola server. Mekanisme Retry merupakan proses dimana Fluent Bit akan terus mencoba untuk mengirimkan ulang log yang disimpan sementara ke database target. Namun, pada saat database mati, proses ini dapat terjebak ke dalam infinite loop akibat ketiadaan aturan batas yang jelas, yaitu pengaturan maximun retries dan timeout, sehingga dapat membuat performa CPU menjadi drop. Oleh karena itu, harus ada kesepakatan skenario yang jelas, seperti kapan log akan dicoba dikirimkan ulang, dan kapan log terpaksa dibuang (drop) karena sudah melewati batas yang ditentukan demi menjaga performa sistem utama. 

Kesehatan pipeline tidak boleh ditebak-tebak. Pengelola wajib memantau metrik utama melalui dasbor telemetri. Metrik yang dipantau sebagai bukti kesehatan pipeline antara lain adalah jumlah log yang masuk dibandingkan dengan jumlah log yang berhasil terkirim, frekuensi gagal parsing (log yang cacat formatnya), tingkat keterisian kapasitas buffer di disk, serta waktu tunda pengiriman ( _latency_ ). Sistem logging yang dapat dikatakan sehat harus melalui pengujian yang mencakup kondisi ekstrem, seperti teks multi-baris ( _stack trace error_ ), karakter aneh, simulasi database mati mendadak, serta penyensoran ( _redaction_ ) data sensitif. Sistem akan dikatakan lulus (PASS) apabila memenuhi 4 dimensi kualitas berikut ini: 

1. Completeness (Kelengkapan), yaitu tidak ada log yang hilang tanpa alasan jelas saat terjadi kemacetan. 

2. Timeliness (Ketepatan Waktu), yaitu waktu pencatatan presisi (menggunakan zona waktu UTC yang seragam). 

3. Correctness (Keakuratan), yaitu struktur JSON dan field log dapat dikueri dengan valid. 

4. Confidentiality (Kerahasiaan), yaitu token, kata sandi, atau data pribadi otomatis tersensor (masked) sebelum menyentuh database. 

### **Log sebagai Evidence dan Produk Data** 

Log merupakan aset data strategis dan barang bukti forensik yang valid. Tim aplikasi bertanggung jawab untuk mendefinisikan arti dan struktur isi dari log. Tim DevOps bertanggung jawab untuk menjaga jalan dan keandalan pengiriman log. Tim keamanan bertanggung jawab untuk menentukan kejadian apa saja yang wajib dicatat untuk kebutuhan investigasi. 

Log harus dapat digunakan sebagai bukti sah saat terjadi insiden atau audit kepatuhan. Rekaman log harus mampu menjawab 5 pertanyaan tanpa mengumpulkan data pribadi berlebihan ( _Data Minimization_ ). Pertanyaan tersebut meliputi **Who** (siapa pengguna atau sistem yang melakukan aksi), **What** (apa tindakan atau transaksi yang dieksekusi), **Where/Which** (pada resource mana target atau komponen yang diakses), **When** (kapan waktu pasti kejadian secara presisi), **Outcome** (hasil apakah aksi tersebut berhasil atau ditolak oleh sistem). 

Analis keamanan hanya boleh diberi hak akses membaca data log. Mereka tidak boleh memiliki akses untuk mengubah atau menghapus isi tabel log. Setiap kueri yang dijalankan oleh administrator database pada tabel log juga wajib dicatat. Saat ekspor log dilakukan untuk kebutuhan analisis insiden, berkas ekspor wajib dilampirkan bersama rentang waktu, detail kueri, zona waktu, dan nilai checksum. Nilai hash ini menjamin bahwa log tersebut bersifat utuh dan tidak pernah direkayasa sejak diekstrak. 

##

## **PRAKTIKUM** 

### **PRAKTIKUM BAB-6** 

**1. Membuat file .env.example dan menyalinnya ke dalam file .env** 

![gambar6_1](assets/gambar6_1.png)

![gambar6_3](assets/gambar6_3.png)

Jangan lupa untuk membatasi hak akses dari file .env agar hanya dapat dibaca dan ditulis oleh owner. 

![gambar6_2](assets/gambar6_2.png)

**2. Membuat file .gitignore untuk memerintahkan git mengabaikan berkas sensitif yang didefinisikan di dalamnya seperti .env**

![gambar6_4](assets/gambar6_4.png)

Mengabaikan berkas .env, berkas log lokal (*.log), dan folder laporan (reports/) agar kredensial serta artefak temporer tidak tidak sengaja terunggah ke repositori Git. 

**3. File orkestrasi kontainer compose.yaml**

Terdapat 5 kontainer yang didefinisikan yang berada dalam jaringan yang sama logging-net berbasis driver bridge. 

![gambar6_5](assets/gambar6_5.png)

Service pertama adalah ```postgres-db``` yang bertindak sebagai pangkalan data terpusat untuk menerima, memproses, dan menyimpan seluruh rekaman log terstruktur yang dikirimkan oleh Fluent Bit. Kontainer yang digunakan ini dibangun dari image resmi postgreSQL versi 16 dengan berbasis distro Alpine Linux. Kontainer ini juga telah diberi sambungan ke Docker Named Volume ```pg-data``` untuk menyimpan secara permanen data log yang disimpan pada kontainer, serta kontainer juga sudah diberikan perintah untuk dapat membaca dan menjalankan skrip otomatis yang akan berjalan hanya pada fase inisiasi database yaitu dengan fitur resmi postgreSQL ```entrypoint-initdb```. 

Selanjutnya kontainer ini dihubungkan dengan ke segmen jaringan ```logging-net``` agar kontainer fluent bit dapat berkomunikasi dengan kontainer database. Blok healthcheck akan menjalankan perintah di dalam kontainer untuk mengecek apakah layanan di dalam kontainer benar-benar siap dan berfungsi normal, bukan sekadar berstatus " _running_ ". Terakhir, konfigurasi restart diberikan dengan nilai ```unless-stopped``` untuk menjamin kontainer selalu menyala kembali secara otomatis jika terjadi crash atau server yang tiba-tiba mati telah menyala kembali. 

![gambar6_6](assets/gambar6_6.png)

Kontainer fluent-bit bertindak sebagai _telemetry pipeline_ (jembatan telemetri) yang bertugas menangkap log mentah dari Docker Engine, mengurutkan, mengubah format data log tersebut, menampungnya dalam buffer disk, lalu mengirimkannya secara terstruktur ke pangkalan data postgreSQL. Image yang digunakan untuk mesin fluent-bit ini adalah image resmi agen Fluent Bit versi 4.2.8. Selanjutnya pada atribut volumes, diberikan bind mount configuration untuk memasukkan berkas konfigurasi/aturan pipeline log dari host ke lokasi konfigurasi standar yang ada di fluent bit. Volumes juga diberikan penghubung untuk folder internal Fluent Bit ke named volume Docker ```flb-storage```. Named volume ```flb-storage``` digunakan untuk fitur Filesystem Buffering yang apabila container ```postgres-db``` sedang down atau macet (backpressure) maka log yang masuk dari generator tidak akan hilang dari RAM melainkan akan disimpan sementara di dalam harddisk volume ini hingga pangkalan data pulih kembali. 

Pemetaan ```port 24224``` merupakan forward protocol yakni jalur khusus untuk menerima paket log dari Docker Logging Driver pada mesin host. Kemudian ```port 2020``` adalah HTTP Monitoring API yakni jalur akses API HTTP bawaan Fluent Bit untuk melakukan pemeriksaan kesehatan (```/api/v1/health```) dan metrik telemetri (```/api/v1/metrics```). Kedua port tersebut hanya dibuka untuk jaringan internal laptop dan tidak diekspos ke jaringan luar/Wi-Fi karena telah diikat dengan IP lokal ```127.0.0.1```. Secara konfigurasi jaringannya, kontainer ini juga mendengarkan segmen jaringan yang sama dengan ```postgres-db``` yaitu ```logging-net``` sehingga container ini dapat berkomunikasi dengan container ```postgres-db``` secara internal. Blok depends_on berfungsi untuk memastikan urutan startup kontainer berjalan dengan benar. Kontainer Fluent Bit hanya boleh menyala setelah ```postgres-db``` sudah berstatus healthy untuk mencegah adanya galat _connection refused_ . Terakhir, atribut ```security_opt``` menggeser keamanan kontainer dengan menginstruksikan Linux untuk mencegah proses Fluent Bit mendapatkan hak akses melebihi hak awalnya sehingga dampak serangan yang didapat apabila kontainer ini diretas bisa dipersempit. 

![gambar6_7](assets/gambar6_7.png)

![gambar6_8](assets/gambar6_8.png)

![gambar6_9](assets/gambar6_9.png)

Service ```generator-auth```, ```generator-api```, dan ```generator-worker``` mempunyai konfigurasi pencatatan log kontainer yang sama-sama dialihkan dari _driver default_ Docker (json-file) menjadi fluentd, mempunyai parameter pengiriman log yang menempatkan IP:Port dari kontainer Fluent Bit yang terbuka khusus untuk menerima paket data log (yaitu ```127.0.0.1:24224```) dengan mengaktifkan mode pengiriman log yang akan dilakukan secara asinkron serta turut menempelkan label/tag identitas pada setiap baris paket data log yang dikirim, dan memastikan kontainer agen Fluent Bit telah siap mendengarkan 24224 sebelum memulai/menyalakan kontainer generator. 

Perbedaan dari ketiga kontainer generator tersebut ada pada perintah generator yang dijalankan pada kontainer. Kontainer ```generator-auth``` akan menyimulasikan lalu lintas aktivitas pengguna rutin pada sistem otentikasi. Kontainer ```generator-api``` akan menyimulasikan respons API yang mengalami peningkatan waktu tunda (latency). Nilai duration_ms meningkat secara bertahap seiring berjalannya perulangan ```(i * 10)```. Kontainer ```generator-worker``` akan menyimulasikan kegagalan proses latar belakang ( _background job_ ) yang membutuhkan percobaan ulang ( _retry_ ). 

**4. File 01-init-logging.sh pada direktori init/**

![gambar6_10](assets/gambar6_10.png)

```#!/usr/bin/env bash``` merupakan Hashbang/Shebang yang diletakkan diawal skrip untuk menginstruksikan sistem operasi program apa yang harus digunakan untuk menjalankan seluruh baris kode di bawahnya. ```set -Eeuo pipefail``` menetapkan mekanisme Strict Error Handling dengan tiga opsi keamanan Bash. 

- ```-e``` (Exit on Error) akan mengehentikan eksekusi skrip seketika jika ada satu perintah yang gagal. 

- ```-u``` (Unset Variables) akan menganggap penggunaan variabel yang belum dideklarasikan sebagai error fatal. 

- ```-o``` pipefail akan memastikan jika ada perintah dalam pipeline yang gagal, maka seluruh status pipe akan dianggap gagal. 

![gambar6_11](assets/gambar6_11.png)

Selanjutnya adalah blok kode untuk validasi parameter lingkungan. Setiap baris kode tersebut akan memeriksa isi dari variabel lingkungan. Sintaks ```${VAR:?Pesan}``` akan menghentikan skrip dan mencetak pesan apabila variabel VAR kosong atau belum didefinisikan. 

![gambar6_12](assets/gambar6_12.png)

Berikut adalah Blok awal kode SQL untuk menginisiasi pembuatan database. ```--set=ON_ERROR_STOP=1``` Menginstruksikan psql untuk langsung keluar ( _abort_ ) jika ada satu sintaks SQL yang gagal dieksekusi. Kemudian login ke database utama yaitu labdb menggunakan akun superuser admin labadmin. Nilai variabel untuk lingkungan Fluent Bit juga disuntikkan ke dalam variabel internal psql melalui ```--set=fb_user=```. Selanjutnya sebelum menuliskan input untuk psql, harus dibuka dengan Blok Heredoc ```‘SQL’```. Titik awalnya berada pada pembuka blok yaitu sintaks ```<<’SQL’``` dan diakhiri dengan penutup blok Heredoc yaitu sintaks SQL. 

![gambar6_13](assets/gambar6_13.png)

Blok bagian SQL yang pertama adalah terkait dengan pembuatan role untuk fluent bit user. Sintaks SELECT format akan membuat sebuah keluaran berupa teks ```‘CREATE ROLE fluentbit_user LOGIN PASSWORD ‘fluentbitpass123’```. ```%I``` merupakan identifier yang digunakan khusus untuk nama objek database (seperti nama role, nama tabel, atau nama kolom). Kemudian ```%L``` merupakan literal yang digunakan khusus untuk nilai data (seperti password atau teks string) yang akan otomatis membungkus nilai tersebut dengan tanda petik tunggal (‘).  Pengondisian juga diberikan untuk kejadian apabila user tersebut sudah terdaftar maka blok kode format tidak akan menghasilkan apapun. Sintaks ```\gexec``` pada akhir skrip akan menangkap kalimat hasil keluaran dari ```SELECT format()``` menjadi sebuah perintah SQL untuk dijalankan oleh parser psql. 

Berikut adalah hasil dari inisiasi yang dilakukan pada blok pembuatan user role terserbut:

![gambar6_14](assets/gambar6_14.png)


Selanjutnya adalah blok SQL untuk membuat schema logs kemudian membuat tabel untuk penyimpanan log yang diberi nama fluentbit. Struktur kolom yang dibuat untuk digunanakan pada tabel ini adalah: 

- tag (TEXT): untuk menyimpan identitas asal log (contoh: docker.generator-auth) 
- time (TIMESTAMP): waktu pencatatan log ke dalam database 
- data (JSONB): menyimpan payload log mentah yang telah berformat JSON 

![gambar6_15](assets/gambar6_15.png)

Berikut adalah contoh tangkapan/cuplikan dari isi tabel fluentbit pada schema logs (logs.fluentbit):

![gambar6_16](assets/gambar6_16.png)

Selanjutnya adalah membuat beberapa index pada tabel fluentbit. Index idx_fluentbit_time adalah index yang digunakan untuk mengurutkan data log berdasarkan waktu dari yang paling baru ke yang paling lama (Descending). Index idx_fluentbit_tag adalah index yang digunakan untuk mengelompokkan log berdasarkan label/sumber nya. Terakhir, index idx_fluentbit_data-gin adalah index yang menggunakan indeks GIN yang khusus untuk tipe data JSONB sehingga memungkinkan pencarian teks, kunci, atau pasangan nilai pada JSON (contoh query: WHERE data ->> 'status' = 'error') bisa berjalan dengan sangat cepat. 

![gambar6_17](assets/gambar6_17.png)

Indeks GIN (Generalized Inverted Index / Indeks Terbalik yang Digeneralisasi) adalah jenis indeks khusus yang dirancang untuk mempercepat pencarian pada kolom yang berisi data majemuk atau memiliki banyak nilai di dalam satu baris data, seperti tipe data JSONB, Array, atau teks pencarian dokumen. 

![gambar6_18](assets/gambar6_18.png)

Bagian skrip diatas ini akan membuat tampilan terstruktur (VIEW) yang secara otomatis akan mengekstrak elemen-elemen di dalam dokumen JSONB menjadi kolom SQL biasa. VIEW adalah tabel virtual / bayangan yang dibuat berdasarkan hasil dari sebuah perintah SELECT. Nama dari VIEW yang dibuat adalah recent_logs. Sintaks replace(data ->> 'container_name', '/', '') AS container_name akan mengambil name kontainer dari dalam data JSONB. Operator ->> mengekstrak nilai dari kunci JSON sebagai teks biasa. Docker seringkali memberikan tanda garis miring otomatis di depan namanya (misal: /postgres-db), fungsi replace() digunakan untuk membuang tanda ‘/’ tersebut agar tampilannya bersih menjadi postgres-db. Sehingga hasil akhir dari tampilan VIEW recent_logs akan menampilkan kolom untuk time, tag, nama kontainer, source, dan log_preview. 

Berikut adalah contoh tangkapan/cuplikan dari isi tabel virtual dari VIEW recent_logs. 

![gambar6_19](assets/gambar6_19.png)

Selanjutnya blok skrip init yang merupakan langkah pengaturan hak akses di PostgreSQL untuk user Fluent Bit (fb_user) seperti yang terlihat pada blok kode dibawah ini:

![gambar6_20](assets/gambar6_20.png)

Pengaturan hak akses pertama adalah pembentukan perintah (dengan ```SELECT format()```) yang akan memberitahu Potsgres agar “ _khusus untuk user Fluent Bit ini, saat dia masuk ke database ini, atur urutan folder pencariannya ke schema_ **_logs_** _terlebih dahulu, baru kemudian schema_ **_public_** ”. Pengaturan pertama ini memberikan efek praktis kepada kontainer Fluent Bit untuk bisa langsung mengetik perintah pendek seperti ```INSERT INTO fluentbit ...``` tanpa harus menulis lengkap ```INSERT INTO logs.fluentbit ...``` . Postgres akan otomatis tahu bahwa tabel yang dimaksud ada di dalam schema logs. Pengaturan hak akses kedua adalah pembentukan perintah yang akan memberi izin kepada Fluent Bit untuk dapat “masuk” melihat isi dari schema logs serta akses untuk CREATE yang memungkinkan fb_user untuk bisa membuat objek baru di dalam schema tersebut. Pengaturan hak akses ketiga adalah pembentukan perintah yang akan memberikan izin untuk dapat SELECT atau membaca dan INSERT atau memasukkan/menulis data log baru. 

**5. fluent-bit.conf pada direktori fluent-bit/**

Berkas ```fluent-bit.conf``` ini merupakan berkas konfigurasi utama untuk agen Fluent Bit. Berkas ini berfungsi sebagai blueprint dari Log Pipeline yang mengatur bagaimana sebuah log itu ditangkap, ditampung sementara (buffering), dan dikirim ke tujuan akhir (target database). Secara garis besar, arsitektur Fluent Bit bekerja dalam 3 alur utama: 

###

```
INPUT (Penangkapan Log) → SERVICE / BUFFER (Pemrosesan & Penyimpanan) → OUTPUT (Pengiriman Log)
```

###

![gambar6_21](assets/gambar6_21.png)

Blok [SERVICE] mengatur konfigurasi global agen Fluent Bit, performa penyimpanan sementara, dan server pemantauan. Berikut adalah keterangan dari setiap konfigurasi yang digunakan pada praktikum ini: 

- **Flush 1** : Interval waktu untuk Fluent Bit agar mengosongkan buffer dan mengirimkan paket log yang terkumpul ke OUTPUT setiap 1 detik sekali. 

- **Daemon off** : Menjalankan Fluent Bit di foreground (latar depan) agar kontainer Docker agar kontainer tidak langsung mati (exit) setelah dinyalakan. 

- **Log_Level info** : Menentukan tingkat detail log internal milik Fluent Bit sendiri (info, warn, error). 

- **storage.path /var/log/flb-storage** : Menentukan lokasi folder internal tempat Fluent Bit menyimpan data buffer berbasis disk (yang terhubung ke named volume flb-storage). 

- **storage.sync normal** : Metode sinkronisasi penulisan ke disk. Mode normal menggunakan fungsi fsync buffer sistem operasi secara berkala agar tidak memperlambat I/O disk namun tetap aman dari kehilangan data. Sedangkan mode full akan membuat Fluent Bit memaksa OS Linux untuk langsung menulis setiap data log baru ke dalam disk saat itu juga secara instan sehingga walaupun keamanannya dapat sangat dijamin tapi dapat mengurangi performa I/O disk. 

- **storage.checksum on** : Mengaktifkan pengecekan integritas data (CRC32 checksum) pada setiap berkas buffer disk untuk mencegah korupsi data log jika terjadi _power loss_ mendadak. 

- **storage.backlog.mem_limit 10M** : Batas maksimum memori RAM (10 MB) yang dialokasikan Fluent Bit untuk membaca kembali buffer disk lama (backlog) saat proses pemulihan (recovery). 

- **HTTP_Server On, HTTP_Listen 0.0.0.0, dan HTTP_Port 2020** : Menyala antarmuka web HTTP internal pada port 2020 untuk keperluan health check (/api/v1/health) dan metrik telemetri (/api/v1/metrics).

![gambar6_22](assets/gambar6_22.png)

Blok [INPUT] menentukan dari mana log berasal dan bagaimana cara Fluent Bit menerima paket data tersebut. Name forward berarti agen akan menggunakan plugin penerima berprotokol forward yang dirancang khusus untuk mendengarkan kiriman data dari Docker Engine logging.driver: fluentd. Konfigurasi selanjutnya adalah membuka jalur pada port ```24224``` di seluruh antarmuka jaringan internal kontainer untuk menerima aliran data log. Mem_Buf_Limit 10M membatasi konsumsi memori RAM maksimal sebesar 10 MB untuk menampung log yang baru masuk. Terkahir, storage.type filesystem akan mengalihkan mode penyimpanan buffer dari RAM ke Harddisk/Filesystem (storage.path). 

![gambar6_23](assets/gambar6_23.png)

Blok [OUTPUT] mengatur bagaimana log yang sudah ditangkap dan diproses dikirimkan ke pangkalan data terpusat. Pada blok [OUTPUT] pertama mengatur pengiriman ke PostgreSQL. 

- **Name pgsql** untuk agen dapat menggunakan plugin bawaan PostgreSQL yang otomatis memetakan data log menjadi 3 kolom SQL, yaitu tag, time, dan data JSONB. 

- **Match** memberitahukan bahwa aturan ini berlaku untuk semua tag log yang masuk (seperti docker.generator-auth, docker.generator-api, dll). 

- **Host postgres-db** & **Port 5432** merupakan alamat tujuan pengiriman log. Menggunakan nama service Docker **postgres-db** yang diselesaikan via DNS internal **logging-net** . 

- **User** , **Password** , **Database** merupakan kredensial otentikasi dari pangkalan data yang nilainya diambil secara dinamis dari variabel lingkungan .env. 

- **Table fluentbit** menentukan nama tabel target di PostgreSQL 

- **storage.total_limit_size 256M** merupakan batas maksimum kapasitas buffer disk yang dialokasikan untuk destinasi PostgreSQL ini. 

Pada blok [OUTPUT] kedua membuat salinan pengiriman data log kedua yang diarahkan langsung ke layar terminal kontainer Fluent Bit. 

- **Name stdout** memerintahkan Fluent Bit untuk melemparkan data log ke layar utama terminal tempat kontainer tersebut berjalan, bukan disimpan ke database. 

- **Match** akan menangkap semua log yang masuk tanpa terkecuali. 

- **Format json_lines** menyusun setiap 1 baris data log menjadi 1 baris teks JSON. 

6. Bekas analisis analysis.sql pada direktori queries/ 

Berkas ini merupakan skrip SQL pengujian dan analisis telemetri log di PostgreSQL. Skrip ini dirancang untuk menguji, memantau, dan melakukan investigasi forensik data log yang berhasil ditangkap oleh Fluent Bit. 

![gambar6_24](assets/gambar6_24.png)

Pada awal skrip, terdapat beberapa perintah Meta psql untuk pengaturan sesi terminal. Sintaks ```\pset pager off``` digunakan untuk mematikan fitur pemisah halaman ( _pager_ ) pada CLI psql. Biasanya jika hasil querinya panjang, maka terminal akan memotong tampilan outputnya dan menampilkan tanda --More-- di bagian paling bawah. Dengan menonaktifkan fitur ini, membuat seluruh baris hasil kueri langsung dicetak sekaligus ke layar terminal, memudahkan otomatisasi eksekusi skrip. Kemudian terdapat juga perintah/sintaks ```\timing on``` yang akan mengaktifkan fitur pengukur waktu eksekusi kueri, psql akan menampilkan durasi eksekusi dalam satuan milidetik setelah kueri selesai dijalankan. 

Kueri yang pertama pada skrip analisis ini merupakan kueri yang berfungsi untuk memberikan gambaran umum terkait volume dan jangkauan waktu data log yang sudah tersimpan. Kueri tersebut akan menghitung akumulasi seluruh baris log (```count(*) AS total_event```) yang sudah berhasil di-INSERT oleh Fluent Bit. Selain itu, blok kueri pertama ini juga akan mengambil nilai stempel waktu yang paling awal dan paling baru (```min(time)``` & ```max(time)```). 

![gambar6_25](assets/gambar6_25.png)

Blok kueri kedua merupakan kueri yang berfungsi untuk menganalisis sebaran jumlah log berdasarkan kontainer sumber pembuatnya (```docker.generator-auth```, dll). Dengan sintaks pengelompokkan ```GROUP BY tag```, hasil dari kueri tersebut akan dikelompokkan baris lognya berdasarkan nama tag Dockernya. Terakhir, sintaks ```ORDER BY total DESC, tag;``` akan mengurutkan hasil dari kontainer yang menghasilkan log terbanyak ke yang paling sedikit. Jika jumlahnya sama, diurutkan secara abjad berdasarkan nama tag. 

![gambar6_26](assets/gambar6_26.png)

Blok kueri ketiga akan menampilkan 15 entri log terbaru dengan mengekstrak atribut internal dari objek bertipe JSONB. 

- Operator ```->>``` pada ```data ->> ‘container_name’``` akan mengekstrak nilai dari _container_name_ di dalam kolom JSONB sebagai plain teks atau teks biasa 

- ```replace( … , ‘/’, ‘’)``` akan menghapus garis miring bawaan dari Docker Engine agar hasil teks yang didapatkan lebih rapi 

- ```data ->> ‘source’``` akan mengambil info saluran cetak yaitu stdout atau stderr 

- ```left(data ->> ‘log’, 160)``` akan memotong teks pesan log hingga 160 karakter pertama saja agar tampilan tabel di terminal tidak berantakan 

- ```LIMIT 15``` akan membatasi tampilan hanya menampilkan 15 baris log paling akhir 

![gambar6_27](assets/gambar6_27.png)

Blok kueri keempat bekerja dengan menyimulasikan proses penelusuran insiden untuk menyaring log yang mengandung indikasi error sistem. Pada kueri ini, nilai yang diambil hanyalah waktu, tag/asal/nama sumber log, dan pesan log (yang diekstrak langsung dari JSONB data atribut ‘ _log_ ’). Data tersebut kemudian dipilah berdasarkan pesan log nya untuk hanya mengambil log yang memiliki pesan _severity_ berupa ERROR, sehingga pesan log lain yang tidak memenuhi kriteria tersebut tidak akan ditampilkan pada kueri ini. Sederhananya, kueri ini dapat membantu tim untuk melakukan analisis akar masalah secara presisi dengan hanya memilah pesan log error yang terjadi. 

![gambar6_28](assets/gambar6_28.png)

Blok kueri kelima adalah kueri yang menghitung laju penyerapan log dengan mengelompokkan data per interval 1 menit. Fungsi ```date_trunc(‘miniute’, time)``` akan memotong nilai detik dan milidetik pada stempel waktu, sehingga log yang tercatat pada waktu menit dan jam yang sama akan dijadikan dalam satu wadah ( _bucket_ ) menit yang sama. Hal ini bertujuan untuk mengamati kestabilan performa pipeline telemetri serta mendeteksi terjadinya lonjakan _traffic_ atau penurunan penyerapan akibat masalah jaringan. 

![gambar6_29](assets/gambar6_29.png)

Terakhir merupakan kueri yang berfungsi sebagai template perintah SQL untuk pembersihan data lama secara berkala atau bisa disebut dengan kebijakan retensi data.. 

**7. Berkas scripts/generate-logs.sh**

Berkas ini bertujuan untuk memastikan seluruh infrastruktur penerima dan penyimpanan log ( ```postgres-db``` dan ```fluent-bit``` ) sudah benar-benar siap ( _healthy_ ) sebelum kontainer generator mulai mengirimkan log. 

![gambar6_30](assets/gambar6_30.png)

Skrip pertama memastikan bahwa seluruh perintah yang ada didalamnya akan dijalankan menggunakan interpreter Bash. Kemudian skrip mengaktifkan mode penghentian otomatis( _strict error handling_ ) jika terjadi galat atau error dengan ```set -Eeuo``` sehingga jika ada satu perintah yang gagal maka skrip akan langsung berhenti. Perintah ```cd``` yang ada pada awal skrip akan mengembalikan kita untuk berpindah ke satu tingkat folder induk di atas direktori yang saat ini, hal ini dilakukan untuk menyamakan direktori skrip yang akan dijalankan dengan keberadaan berkas ```compose.yaml```. 

Pengecekan pertama yang dilakukan adalah mengecek keberadaan dari berkas internal konfigurasi lingkungan ```.env```, apabila tidak ditemukan maka skrip akan langsung berakhir. Perintah selanjutnya adalah menyalakan dua service kritis yaitu ```postgres-db``` dan ```fluent-bit``` di latar belakang. Selanjutnya adalah perintah perulangan yang akan melakukan perulangan sebanyak maksimal 30 kali percobaan. Percobaan yang dilakukan pada perulangan ini meliputi pengecekan (menembak) _endpoint_ HTTP _health check_ internal miliki Fluent Bit di ```port 2020```. Flag ```-f``` ( _fail silently_ ) akan mengembalikan exit code gagal jika server merespon HTTP dengan 4xx atua 5xx. Kemudian Flag ```-sS``` ( _slient_ & _show error_ ) akan menyembunyikan progres bar curl dan tetap menampilkan pesan jika terjadi galat koneksi. Sintaks ```>/dev/null``` akan membuang respon JSON dari layar terminal agar tidak tercampur dengan output skrip. Apabila hasil dari curl telah berhasil mengembalikan ```HTTP 200 OK```, maka perulangan akan langsung selesai. 

Selanjutnya setelah koneksi dan health check telah berhasil, skrip akan menjalankan ketiga kontainer pembuat log yaitu ```generator-auth```, ```generator-api```, dan ```generator-worker```. Flag ```--force-recreate``` berfungsi untuk menginstruksikan Docker menghapus kontainer generator lama dan membuat ulang kontainer baru dari awal kembali. Terakhir adalah pengembalian hasil dengan memberikan dua pesan yang di print langsung menggunakan ```echo``` untuk menandakan bahwa skrip telah lulus dan berhasil. 

**8. Berkas Pengujian Ketahanan Sistem scripts/test-buffering.sh**

Skrip ini dibuat untuk membuktikan secara praktis bahwa konfigurasi disk buffering (```storage.type filesystem```) pada Fluent Bit benar-benar bekerja untuk mencegah kehilangan data log saat pangkalan data PostgreSQL sedang mengalami gangguan. 

![gambar6_31](assets/gambar6_31.png)

Skrip ini berjalan pada interpreter bash serta menggunakan strict error handling. Hal pertama yang dilakukan adalah kembali ke direktori induk satu tingkat diatas kemudian mengecek eksistensi dari berkas konfigurasi lingkungan yaitu ```.env```. Setelah berkas konfigurasi lingkungan berhasil ditemukan, instruksi ```set -a``` akan memberi tahu bash untuk secara otomatis memasukkan/mengekspor semua variabel, yang dibaca setelah perintah tersebut dan sebelum perintah penutup ```set +a``` , sebagai variabel lingkungan. Dengan memberikan perintah definisi source ```.env```, maka kita telah memuat seluruh variabel dalam berkas ```.env``` ke dalam variabel lingkungan sistem. 

![gambar6_32](assets/gambar6_32.png)

Fungsi ```count_rows()``` merupakan fungsi pembantu penghitung baris log. 

![gambar6_33](assets/gambar6_33.png)

Perintah tersebut berfungsi untuk mengambil dan menampilkan jumlah baris data log yang saat ini sudah tersimpan di PostgreSQL sebagai nilai acuan ( _baseline_ ) sebelum simulasi gangguan dimulai. 

![gambar6_34](assets/gambar6_34.png)

Blok skrip diatas adalah simulasi insiden berupa matinya database dan generator dipaksa dijalankan. Skenario yang dibuat oleh skrip ini akan membuat Fluent Bit tidak dapat memasukkan log ke pangkalan data PostgreSQL karena koneksinya gagal, sehingga opsi ```storage.type filesystem``` yang terdapat pada berkas conf akan aktif membuat Fluent Bit tidak membuang log yang sudah ada tersebut melainkan menyimpannya ke dalam buffer disk di folder yang sudah ditentukan dalam volume compose dan ```storage.path``` pada conf yaitu ```/var/log/flb-storage```.

![gambar6_35](assets/gambar6_35.png)

Blok skrip selanjutnya merupakan skrip untuk pemulihan dan verifikasi kesehatan database. Setelah kontainer ```postgres-db``` dinyalakan, dilakukan pengecekan dengan maksimal 30 kali percobaan untuk mengecek pg_isready dari bawaan postgreSQL demi memastikan apakah server pangkalan data sudah siap untuk menerima koneksi kembali atau belum, 

![gambar6_36](assets/gambar6_36.png)

Blok skrip terakhir merupakan verifikasi pengurasan buffer. Pengecekan pertama dilakukan dengan pengondisian ```if (( after > before ))``` dimana variabel before sudah didefinisikan sebagai jumlah rows saat sebelum pangkalan data sengaja dimatikan, sedangkan variabel after didefinisikan sebagai jumlah rows yang ada saat setelah database saat ini. 

**9. Memberikan izin eksekusi (+x) dan memvalidasi berkas** 

![gambar6_37](assets/gambar6_37.png)

Memberikan izin untuk akses eksekusi pada berkas-berkas dalam direktori ```init/``` dan direktori ```scripts/```. 

![gambar6_38](assets/gambar6_38.png)

Selanjutnya melakukan validasi terhadap skrip eksekusi dan juga compose docker yang akan dijalankan. 

![gambar6_39](assets/gambar6_39.png)

Terakhir, melakukan validasi konfigurasi fluent-bit tanpa menjalankan seluruh stack. 

**10. Menjalankan sistem dan melakukan pengiriman log normal**

![gambar6_40](assets/gambar6_40.png)

Menjalankan sistem dengan skenario pengiriman log normal menggunakan skrip ```generate-logs.sh```. Skrip ini akan otomatis menyalakan ```postgres-db``` (sekaligus mengeksekusi ```init/01-init-logging.sh```) dan ```fluent-bit``` , menunggu hingga healthcheck Fluent Bit siap, lalu menjalankan ```generator-auth``` , ```generator-api``` , dan ```generator-worker```. Status ```Exited (0)``` pada ketiga generator setelah sekitar 20 detik merupakan hasil normal karena proses generator telah selesai. 

![gambar6_41](assets/gambar6_41.png)

Service PostgreSQL dan Fluent Bit harus tetap Up. 

**11. Verifikasi Skema Database dan Analisis Kueri Log**

![gambar6_42](assets/gambar6_42.png)

Melakukan verifikasi hasil pembuatan role, skema, dan tabel fluentbit. Command ```“\du”``` digunakan untuk melihat informasi akun pengguna & role database. Sedangkan command ```“\d logs.*”``` digunakan untuk melihat informasi dari objek atau skema bernama logs. 

![gambar6_43](assets/gambar6_43.png)

![gambar6_44](assets/gambar6_44.png)

Menjalankan kueri untuk analisis dari berkas analysis.sql yang akan memberikan kumpulan hasil kureri berupa jumlah event dan rentang waktu, distribusi berdasarkan tag Docker, Metadata dari logging driver, pencarian severity yang pesannya ERROR, dan ringkasan per menit untuk mengamati laju ingest.

![gambar6_45](assets/gambar6_45.png)

Verifikasi hasil pembuatan dan isi dari tabel ```logs.recent_logs```. 

**12. Pengujian Ketahanan ( _Disk Buffering_ & _Fault Injection_ )**

![gambar6_46](assets/gambar6_46.png)

Melakukan pengujian ketahanan dengan menjalankan skrip ```test-buffering.sh```. Skrip tersebut akan mencatat jumlah baris awal log yang ada di tabel fluentbit, kemudian mematikan service ```postgres-db``` (sementara generator log masih aktif mengirimkan paket log) selama 25 detik, lalu menyalakan kembali service. Berdasarkan skenario pengujian ketahanan tersebut, log yang diproduksi oleh generator selama service pangkalan data sedang atau tiba-tiba mati akan disimpan pada buffer disk yang sudah ditentukan (```/var/log/flb-storage```). Sesaat setelah service database telah siap menerima log kembali, agen Fluent Bit akan mengecek dan mengirimkan kembali data log yang gagal dikirimkan ke database dari buffer disk. 

##

### **PRAKTIKUM PBM-DEVSECOPS-LAB** 

**1. Persiapan dan Validasi**

![gambar6_47](assets/gambar6_47.png)

![gambar6_48](assets/gambar6_48.png)

Tahap ini dilakukan dengan menjalankan dua skrip shell yaitu ```setup.sh``` dan ```validate.sh```. Berkas setup akan mengecek dan membuat berkas ```.env```, apabila belum ada, dengan informasi kredensial seperti password dan session secret dengan random_hex. Berkas validate akan memeriksa sintaksis skrip, kompilasi Python, struktur 7 layanan yang ada di ```compose.yaml```, serta menjelaskan unit test ```test_common.py```. 

**2. Menyalakan Stack Service PMB dan Verifikasi**

![gambar6_49](assets/gambar6_49.png)

Menyalakan stack service menggunakan perintah ```docker compose up -d```. Mengecek status services dengan ```docker compose ps```. 

![gambar6_50](assets/gambar6_50.png)

Mengecek dan verifikasi service aktif dengan port dan endpoint yang sesuai. 

**3. Simulasi/Skenario Normal**

Simulasi skenario normal adalah skenario _happy-flow_ yang dilakukan untuk aplikasi pmb seperti melakukan login dengan user yang sudah ada, menginputkan atau mengirim formulir data ke dalam pendaftaran, dan mencetak Request ID beserta status akhir VERIFIED. 

![gambar6_51](assets/gambar6_51.png)

Cara pada gambar diatas berikut adalah menggunakan skrip yang sudah disiapkan untuk menginputkan data melihat request ID yang dihasilkan dan mencari request ID yang baru saja dibuat di dalam tabel pendaftaran. 

Skenario ini juga dapat dilakukan dengan cara manual menggunakan browser.

![gambar6_52](assets/gambar6_52.png)

Pertama lakukan login menggunakan akun student yang sudah terdaftar. 

![gambar6_53](assets/gambar6_53.png)

Kemudian isi data calon mahasiswa yang ingin didaftarkan. 

![gambar6_54](assets/gambar6_54.png)

Setelah selesai, data yang tercetak akan ditampilkan status nya pada tabel pendaftaran tersebut. 

**4. Skenario Fault Injection (Mode Timeout)**

![gambar6_55](assets/gambar6_55.png)

![gambar6_56](assets/gambar6_56.png)

Menjalankan skrip ```demo-incident.sh``` yang akan mengubah incident_mode di tabel ```lab_control``` menjadi timeout, lalu mengirim pendaftaran baru. Setelah beberapa saat, service ```verification-worker``` akan melakukan 3 kali percobaan ulang dan mengakhiri transaksi dengan status FAILED dan kode VERIFY-TIMEOUT. 

**5. Recovery Service** 

Tahap ini hanya akan mengembalikan sistem ke mode normal ( _none_ ) sehingga pendaftaran baru dapat berhasil mencapai status VERIFIED lagi seperti sebelumnya.

![gambar6_57](assets/gambar6_57.png)

Caranya hanyalah dengan memberikan parameter mode pada skrip ```set-incident.sh``` dengan nilai _none_ . 

**6. Investigasi SQL dan Audit Keamanan**

Investigasi dilakukan dengan mengganti nilai ```‘REQ-GANTI-DENGAN-NILAI-AKTUAL’``` pada skrip ```queries/incident-analysis.sql``` pada baris ```\set investigated_request_id``` dengan nilai ```request_id``` dari ```demo-incident``` dan ```demo-normal```. 

- Investigasi pertama akan menggunakan ```request_id``` yang terbuat dari incident timeout oleh ```demo-incident```.

![gambar6_58](assets/gambar6_58.png)

![gambar6_59](assets/gambar6_59.png)

![gambar6_60](assets/gambar6_60.png)

![gambar6_61](assets/gambar6_61.png)

Pada incident demo-incident, terlihat transaksi atau pendaftaran calon mahasiswa baru terjadi kegagalan dan tercatat dengan: 

   a. ```public_id``` / ```registration_id``` : a5f026fb-97f6-44b0-a322-a26ac63345f9 

   b. ```request_id``` : REQ-c43999a0f3a9400abe658cdd250395c3 

Selain itu, kronologi incident atau transaksi juga dapat pada tabel dibawahnya. Hasil kueri pada gambar diatas membuktikan bahwa ```registration-api``` dan ```auth-service``` berjalan tanpa error, service yang menghasilkan warning dan error adalah ```verification-worker```. Pada awalnya, ```registration-api``` berhasil menerima permintaan dan mencatat ```registration_submitted``` (INFO). Kemudian ```verification-worker``` mulai memproses (verification_started, INFO), mendeteksi gangguan, dan langsung melakukan percobaan ulang (verification_retry) hingga tiga kali. Lalu, karena maksimum retry telah mencapai batasnya, ```verification-worker``` menghentikan proses dan mencatat event dependency_timeout dengan severity ERROR dan error_code VERIFY-TIMEOUT sehingga status akhir pendaftaran menjadi FAILED. 

- Investigasi kedua akan menggunakan ```request_id``` yang terbuat dari incident none (normal) oleh ```demo-normal```.

![gambar6_62](assets/gambar6_62.png)

![gambar6_63](assets/gambar6_63.png)

![gambar6_64](assets/gambar6_64.png)

![gambar6_65](assets/gambar6_65.png)


Pada incident demo-normal, terlihat transaksi atau pendaftaran calon mahasiswa baru berhasil tercatat dengan: 

a. ```public_id``` / ```registration_id``` : 5ed0133d-b9e5-4ae3-bcd8-7ef3bd010629 

b. ```request_id``` : REQ-d743c6ccd28b40dd83783818140b0ccb 

Selain itu, kronologi incident atau transaksi juga dapat pada tabel dibawahnya. Setelah registration membuat sebuah formulir pendaftaran, service ```registration-api``` selanjutnya akan menerima permintaan HTTP(http_request, severity INFO) dan langsung menyimpan data ke ```app-db``` dengan mencatat event registration_submitted (INFO). Kemudian setelah beberapa jeda, ```verification-worker``` mengambil tugas dari antrean dan mencatat event verification_started (INFO). Terakhir, ```verification-worker``` menyelesaikan verifikasi tanpa pengulangan dengan event verification_completed (INFO). Pada akhirnya id atau permintaan pendaftaran tersebut dapat dibuat, diverifikasi, hingga diterima dengan status akhir VERIFIED tanpa adanya warning dan error. 

##

## **EVALUASI & LATIHAN MANDIRI** 

### **TEORI BAB-6** 

**1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?** 

Ketika kontainer Fluent Bit tidak tersedia, alur pengiriman log pada pangkalan akan terputus.  Sesaat setelah agen log Fluent Bit mati, Docker akan menampung sementara log yang datang ke dalam sebuah buffer hingga service logging nya menyala kembali. Meskipun begitu, buffer ini dapat menggunakan RAM atau Disk internal, sehingga memiliki keterbatasan penyimpanan. Apabila kapasitas buffer nya sudah terpenuhi maka log yang belum sempat atau gagal terkirim ke pangkalan akan hilang secara permanen. 

**2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?** 

Karena dengan structured logging (format JSON) dapat membuat pemrosesan mesin dengan keterbacaan yang mudah. Setiap atribut sudah terpisah dalam pasangan key-value eksplisit sehingga sistem dapat langsung memfilter kolom spesifik menggunakan operator JSONB PostgreSQL tanpa harus menggunakan Regex. Selain itu, dengan menggunakan format JSON dan tipe data JSONB dapat mendukung penggunaan indeks GIN yang dapat mempercepat pencarian atau kueri jutaan baris log secara singkat. Dan terakhir, yang paling jelas adalah tingkat keterbacaannya yang tidak hanya memudahkan mesin dalam menjalankan kueri atau operasi, tapi juga mudah dilihat dan dianalisis oleh manusia karena badan dan sifat hingga sumber log yang sudah atur dengan struktur yang jelas. 

**3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?** 

Untuk volume log yang kecil hingga menengah PostgresSQL masih sangat memadai untuk menjadi storage atau pangkalan data utama bagi sistem logging karena kemudahan kueri relasional dan dukungannya terhadap tipe data JSONB. Namun, apabila terdapat kebutuhan seperti laju penulisan yang sangat tinggi atau kebutuhan untuk pencarian teks dalam sistem log yang sudah sangat masif. Ketika tiba masanya sistem sudah memproduksi ribuan hingga puluhan ribu event per detik, setiap operasi INSERT akan membebani beban I/O disk. Begitu pula dengan data log yang sudah sangat masif (misal ada miliyaran log, yang sudah membutuhkan penyimpanan hingga terabyte per hari nya) maka pencarian mengandalkan indeks GIN sudah tidak dapat menjamin keandalan dan kecepatan analisis. Sistem penyimpanan khusus seperti OpenSearch/Elasticsearch, ClickHouse, atau Grafana Loki jauh lebih efisien. 

**4. Apa perbedaan log untuk observability dan log untuk forensik?** 

Log untuk observability digunakan untuk memantau kesehatan sistem secara real-time, sedangkan log untuk forensik digunakan untuk menginvestigasi insiden keamanan di masa lalu. 

Log untuk observability (operasional) bertujuan untuk memantau sistem secara real-time, mengukur latensi, mendeteksi bottleneck atau backpressure, dan mempercepat pemecahan masalah atau troubleshooting. Fokusan informasi pada log untuk observability terletak pada metrik performa sistem, status HTTP, durasi pemrosesan, percobaan ulang (attempting), dan kode error teknis. Log untuk observability juga dapat di-sampling, diringkas (aggregated), hingga dihapus cepat setelah masa retensi tertentu untuk menghemat cost penyimpanan. Log untuk observability juga toleran terhadap selisih waktu kecil antar-node selama tren metrik tetap terbaca. 

Log untuk forensik (Audit & Keamanan) memiliki tujuan untuk merekonstruksi kronologi insiden keamanan, membuktikan akuntabilitas aktivitas sistem, dan menyajikan barang bukti audit (evidence). Fokusan informasi yang diberikan dari log untuk forensik adalah identitas aktor, alamat sumber, stempel waktu yang presisi, perubahan status otorisasi, dan status upaya gagal. Data log untuk forensik bersifat sangat krusial dan immutable sehingga tidak boleh diubah atau dihapus bahkan hingga bertahun-tahun hingga ada keputusan yang jelas karena digunakan untuk audit. Log untuk forensik juga membutuhkan sinkronisasi waktu yang ketat agar urutan kejadian atau kronologi lintas service dapat dibuktikan secara sah dan presisi. 

5. Buat query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir.** 

SELECT date_trunc('minute', time) AS minute_bucket, count(*) AS total_logs FROM logs.fluentbit WHERE time >= CURRENT_TIMESTAMP - INTERVAL '10 minutes' GROUP BY minute_bucket ORDER BY minute_bucket DESC; 

### **PRAKTIKUM BAB-6** 

**1. Tambahkan field request_id pada generator dan susun query untuk menelusuri satu transaksi lintas service.** 

Perubahan pertama yang dilakukan pada praktikum bab-6 yang mendefinisikan isi log beserta pengirimannya melalui perintah printf langsung pada kontainer di berkas compose.yaml, maka kita hanya tinggal menambahkan field tambahan berupa _request_id_ pada baris log nya. Penambahan tersebut dapat dilihat pada gambar berikut: 

![gambar6_66](assets/gambar6_66.png)

Selanjutnya adalah membuat berkas kueri untuk melacak kronologi transaksi spesifik dari sebuah id tertentu (sebagai contoh adalah _request_id_ REQ-ID-NO-12) secara berurutan dari awal hingga akhir. 

![gambar6_67](assets/gambar6_67.png)

Kemudian kita tinggal menyalakan generator seperti biasanya dan setelah generator selesai bekerja, jalankan skrip sql dari berkas trace.sql untuk melihat hasil trace incident atau _request_id_ nya. 

![gambar6_68](assets/gambar6_68.png)

**2. Modifikasi pipeline agar isi JSON pada data.log diparse menjadi field terstruktur. Tulis pengujian negatif untuk log yang bukan JSON valid.** 

Perubahan yang dilakukan pertama adalah menambahkan berkas konfigurasi yang dinamai dengan parsers.conf, kemudian menghubungkan konfigurasi tersebut ke konfigurasi utama yaitu fluent-bit.conf dengan menambahkan parameter Parsers_File pada blok [SERVICE] dengan value berupa parsers.conf dan menambahkan satu blok [FILTER] tepat setelah blok [INPUT] dan sebelum blok [OUTPUT] dengan konfigurasi parser yang diinginkan. Terakhir, menambahkan Mount pada compose.yaml mengenai deklarasi berkas konfigurasi parsers.conf. 

![gambar6_69](assets/gambar6_69.png)

![gambar6_70](assets/gambar6_70.png)

Berikut adalah hasil dari konfigurasi flurentbit yang telah diperbarui. 

![gambar6_71](assets/gambar6_71.png)

Terakhir, melakukan negative test dengan memberikan input log yang bukan berformat JSON untuk memastikan pipeline tetap aman saat menerima input log berupa plain text. 

**3. Sisipkan nilai canary yang menyerupai token sintetis, lalu rancang filter redaction dan buktikan nilai tersebut tidak mencapai PostgreSQL.**

Perubahan pertama, merubah salah satu generator (auth) di compose.yaml untuk mencetak data sensitif authorization. 

![gambar6_72](assets/gambar6_72.png)

Kemudian, pada berkas konfigurasi fluent-bit.conf, tambahkan blok [FILTER] baru untuk membongkar JSON sehingga authorization menjadi field tersendiri. 

![gambar6_73](assets/gambar6_73.png)

Filter tersebut akan memeriksa apakah log mempunyai field authorization, kemudian apabila ada maka nilai aslinya akan langsung ditimpa menjadi string [REDACTED] sebelum dikirim ke pangkalan data PostgreSQL. Terakhir, Jalankan ulang service, dan lihat hasil yang disimpan pada tabel logs.fluentbit di postgreSQL. 

![gambar6_74](assets/gambar6_74.png)

![gambar6_75](assets/gambar6_75.png)

**4. Bandingkan jumlah event yang dihasilkan, diterima input Fluent Bit, dan tersimpan di PostgreSQL. Jelaskan setiap selisih berdasarkan evidence.** 

Jumlah event yang dihasilkan adalah 60.

![gambar6_76](assets/gambar6_76.png)

Hal ini sesuai dengan konfigurasi perulangan (looping) yang ditetapkan pada setiap kontainer generator di compose.yaml yaitu 20 kali untuk setiap generator. 

Jumlah event yang diterima input Fluent Bit adalah 60. 

![gambar6_77](assets/gambar6_77.png)

Dari hasil metrik prometheus tersebut menunjukkan bahwa Input plugin forward (port 24224) menerima 60 record dari Docker logging driver. Antrean pemulihan backlog disk bernilai 0, yang membuktikan bahwa selama pengiriman berlangsung koneksi ke PostgreSQL lancar dan tidak ada log yang tertahan di disk buffer. Output plugin pgsql juga berhasil memproses dan mengirimkan tepat 60 record ke PostgreSQL (labdb). Terakhir, Output debug stdout Fluent Bit juga memproses 60 record yang sama. 

Jumlah yang tersimpan di PostgreSQL adalah 60. 

![gambar6_78](assets/gambar6_78.png)

Ketiga jumlah tersebut berjumlah sama karena sistem logging berjalan dengan lancar setelah pangkalan data sudah dalam status healthy. Kemudian, tidak adanya perbedaan antara jumlah yang dihasilkan oleh generator, yang diterima oleh input Fluent Bit, dan yang ada pada pangkalan data PostgreSQL dikarenakan insiden yang dijalankan sebelum ini adalah kasus normal, tidak ada log yang ditambahkan di luar generator atau yang di inject-kan untuk negative-test. Hasil ini dapat berbeda lagi apabila sistem log sebelumnya sudah pernah dimatikan atau dalam sedang dalam kondisi mati, terdapat injeksi log manual untuk keperluan testing, atau adanya log yang hilang/rusak/tidak sesuai sehingga tidak sempat dan tidak dapat disimpan pada pangkalan data PostgreSQL. 

**5. Rancang kebijakan retensi tujuh hari yang dapat dijalankan terjadwal tanpa mengunci tabel secara berlebihan.** 

Menerapkan kebijakan retensi selama 7 hari tanpa harus mengunci tabel secara keseluruhan dapat dilakukan dengan menggunakan mekanisme penghapusan bertahap (chunked deletion). Daripada menghapus data dalam jumlah besar dalam satu kali jalan, lebih baik dipisah-pisah dengan menghapusnya secara sedikit-sedikit hingga tak ada data log yang umur nya lebih dari kebijakan retensi 7 hari. Sebagai contohnya, dijadwalkan pada pukul 02.00 saat trafik sedang sepi, skrip penghapusan akan dijalankan untuk menghapus 5000 baris lama lalu langsung di-COMMIT, setelahnya beri jeda sekitar 0,5 detik agar Fluent Bit bisa menyisipkan log baru, dan terakhir ulangi penghapusan 5000 baris tersebut hingga tidak ada lagi data log yang berumur lebih dari 7 hari. 

![gambar6_79](assets/gambar6_79.png)

Skrip ```cleanup-retention.sh``` ini bekerja dengan cara melakukan perulangan tanpa henti yang baru akan berhenti ketika semua log expired sudah habis terhapus. Pada awal dari perulangan terdapat variabel DELETED yang berisi pengambilan 5000 data log yang sudah melewati batas retensi dan menuliskannya ke dalam tabel sementara bernama expired_rows. 

Kemudian tabel deleted_rows akan menjalankan logika utamanya yaitu penghapusan tepat pada 5000 data yang telah dipilih dari tabel virtual expired_rows. Setelah penghapusan selesai, kueri akan mengembalikan angka 1 untuk setiap 1 baris yang berhasil dihapus ke tabel sementara deleted_rows. Setelahnya total dari data yang telah dihapus tersebut akan dihitung atau ditotal menggunakan count pada akhir pendefinisian variabel DELETED, sehingga isi dari variabel DELETED pada akhirnya adalah berupa total baris data yang telah terhapus dalam satu iterasi perulangan atau looping saat itu juga. 

Logika setelah nya adalah menghitung atua menjumlahkan hasil penghapusan batch saat ini ke variabel akumulator TOTAL_DELETED dan mencetak laporan progres ke terminal/layar dengan echo. Terkahir, terletak pada akhir perulangan, yaitu logika untuk menghentikan loop jika jumlah baris yang terhapus (DELETED) lebih kecil (-lt / _less than_ ) dari 5000 yang berarti sisa data yang berumur lebih dari masa retensi (7 hari) sudah habis dihapus semua. 

![gambar6_80](assets/gambar6_80.png)

Memasukkan atau injeksi log expired ke dalam pangkalan data sistem log. 

![gambar6_81](assets/gambar6_81.png)

Melihat data expired yang ada di tabel logs.fluentbit saat ini. 

![gambar6_82](assets/gambar6_82.png)

![gambar6_83](assets/gambar6_83.png)

Menjalankan berkas cleanup, melihat hasil output skrip, dan verifikasi bahwa data yang expired sudah benar- benar menghilang. 

**6. Jelaskan mengapa PostgreSQL sesuai untuk laboratorium ini, tetapi belum tentu tepat untuk telemetry berukuran sangat besar.** 

PostgreSQL cocok untuk sistem log dengan skala kecil hingga menengah karena operasionalnya yang ringan dan mendukung kueri SQL relasional dengan indeks GIN. Namun, untuk sistem dengan telemetry berukuran atau berskala yang sangat besar, PostgreSQL dapat mengalami hambatan performa karena tingginya beban penulisan _Write-Ahead Log_ (WAL), kapasitas penyimpanan yang semakin membengkak, beban proses autovacuum akibat penghapusan data rutin, hingga keterbatasan skalabilitas sharding. Oleh karena itu, ketika sistem berkembang ke skala produksi bervolume tinggi, penyimpanan log sebaiknya dipindah ke mesin khusus telemetri seperti Grafana Loki (dengan object storage), ClickHouse (penyimpanan kolumnar berkecepatan tinggi dengan fitur TTL otomatis), atau OpenSearch (untuk pencarian teks penuh). 

### **PRAKTIKUM PBM-DEVSECOPS-LAB** 

**1. Mengapa status container `Up` tidak membuktikan fungsi bisnis sehat?** 

Karena status up hanya menandakan kontainernya menyala tidak menjamin bahwa layanan atau service sudah siap menerima logika bisnis yang diminta. 

**2. Apa perbedaan event time, waktu penerimaan collector, dan waktu penyimpanan database?** 

   - Event time : waktu persis kapan peristiwa bisnis terjadi di layanan tersebut. 

   - Waktu Penerimaan Collector : waktu saat log berhasil dikumpulkan oleh log collector seperti Fluent Bit. 

   - Waktu Penyimpanan Database : waktu saat log resmi tersimpan permanen di pangkalan data target. 

**3. Mengapa nama dan email tidak dimasukkan ke structured log?** 

Karena hal tersebut merupakan data pribadi dan data sensitif. Data tersebut tidak boleh sembarangan diambil, disimpan, atau diproses tanpa alasan dan tujuan yang jelas. Apabila ingin melakukan tracking pada log dari suatu skenario tertentu, maka dapat gunakan mekanisme request_id sehingga data sensitif tidak terekspos untuk memperkecil kemungkinan peretasan atau memperkecil kerugian akibat kebocoran data, termasuk data log. 

**4. Apa risiko penggunaan `request_id` dari client tanpa validasi?** 

Bisa terjadi penumpukan request_id yang sama padahal dari dua kronologi yang berbeda sehingga membuat pelacakan atau audit menjadi susah dan tidak valid. Selain itu, bisa ada penyerang yang menyisipkan karakter khusus seperti JSON ke dalam request_id yang dikirim ke server sehingga bisa jadi sumber bahaya. 

**5. Apa yang terjadi bila buffer Fluent Bit mencapai batas 256 MB?** 

Apabila buffer sudah penuh maka Fluent Bit akan menutup input dari log Docker yang masuk sehingga dapat terjadi penumpukan data log pada Docker. Apabila terjadi penumpukkan antrean log pada Docker daemon, maka docker dapat membuang log tersebut (dengan fluentd-async:”true”) atau akan terjadi hang pada sistem (tanpa fluentd-async). 

**6. Bagaimana mendeteksi duplikasi record setelah retry?** 

Mengecek adanya duplikasi record setelah terjadi insiden putusnya koneksi dan dilakukan retry, dapat dilakukan dengan membuat berkas kueri yang akan mengecek dan mengelompokkan baris berdasarkan identitas unik eventnya dan mencari kelompok yang jumlah kemunculannya lebih dari satu. 

```sql
SELECT
   data ->> 'request_id' AS request_id,
   data ->> 'service'    AS service,
   data ->> 'event'      AS event,
   data ->> 'timestamp'  AS event_time,
   count(*)              AS jumlah_duplikat
FROM logs.fluentbit
GROUP BY
   data ->> 'request_id',
   data ->> 'service',
   data ->> 'event',
   data ->> 'timestamp'
HAVING count(*) > 1
ORDER BY jumlah_duplikat DESC;
```

Hasil dari kueri ini akan mengembalikan hasil berupa jumlah_duplikat yang berarti ada event dengan request_id dan waktu kejadian yang sama tersimpan di pangkalan data. 

Selain itu, cara mendeteksi adanya duplikasi record dapat dilakukan juga dengan cara membandingkan _fluentbit_output_proc_records_total_ dan _fluentbit_input_records_total_ . Jika jumlah record yang diproses keluar lebih banyak daripada jumlah record yang diterima masuk, menandakan adanya record yang dikirimkan ulang dan berpotensi menimbulkan duplikasi di pangkalan data target. 

**7. Kapan PostgreSQL tidak lagi sesuai sebagai backend log utama?** 

   - Saat sistem sudah berkembang ke skala yang masif dengan laju penulisan log yang sangat tinggi (misal ribuan log events per second) 

   - Sistem logging sudah membutuhkan volume data dan memiliki retensi data yang panjang (misal puluhan GB/TB dengan retensi berbulan-bulan) 

**8. Kontrol apa yang harus ditambahkan sebelum arsitektur serupa dipakai pada produksi?** 

Beberapa saran arsitektur yang sekiranya perlu ditambahkan sebelum aplikasi PMB dapat digunakan dalam produksi: 

- Memberikan enkripsi jalur komunikasi TLS agar sistem logging lebih aman 

- Menambahkan Secrets Management dan kontrol hak akses 

