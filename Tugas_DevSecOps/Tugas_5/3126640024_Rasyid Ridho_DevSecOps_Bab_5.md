**LAPORAN WORKSHOP DEVOPS** 

# **BAB 5 : DATABASE SERVICE DI DOCKER: POSTGRESQL** 



<!-- Start of picture text -->
hs<br>pers<br><!-- End of picture text -->

**Oleh:** 

**Rasyid Ridho (3126640024)** 

**Dosen Pengajar:** 

**Dr. Ferry Astika Saputra, ST, M.Sc** 

**PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK INFORMATIKA** 

**DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA** 

**2026** 

# **DASAR TEORI** 

# **A. Storage pada Container** 

Container docker menerapkan mekanisme _ephemeral_ yang membentuk writable container layer. Hal ini berarti segala perubahan data yang ditulis pada layer ini hanya bersifat sementara dan akan terhapus saat container dihentikan atau dihapus. PostgreSQL merupakan layanan berjenis stateful yang menempatkan data sebagai aset utama yang memerlukan jaminan keterpeliharaan ( _durability_ ). Dalam menghadapi sifat _ephemeral_ , Docker memiliki tiga mekanisme utama pengaitan penyimpanan pada container (mount): 

## **1. Docker Volume** 

Penyimpanan pada area direktori di dalam host OS (/var/lib/docker/volumes/) yang sepenuhnya dikelola oleh Docker Engine. Volume yang dibuat juga dapat diberikan nama khusus atau dapat didefinisikan sebagai anonimus dengan penamaan berupa hash acak. Tipe Mount ini merupakan pilihan yang baik untuk kebutuhan seperti database atau file upload karena sifatnya yang lebih aman, mudah di backup, dan dapat dibagikan (shared) ke beberapa container sekaligus. Volume yang dibuat pun bersifat permanen atau memiliki keberlanjutan data yang melebihi atau melewati lifecycle dari container itu sendiri. 

## **2. Bind Mount** 

Mount ini menghubungkan/mengaitkan file atau direktori spesifik dari OS host secara langsung ke dalam container sehingga penyimpanan dikelola dan terhubung langsung dengan komputer host atau user. Dampak dari Mount ini adalah ketergantungan antar komputer atau direktori host yang dikaitkan dengan container yang berjalan, apabila terdapat perubahan pada container maka akan dapat langsung terlihat di file host dan begitu juga berlaku sebaliknya, apabila terdapat perubahan pada file terkait di host akan berdampak langsung ke container yang terhubung. Ketergantungan ini perlu diperhatikan dengan baik, karena apabila terdapat masalah (seperti path file terhapus atau terganti, aksesnya salah, dll) container yang terhubung bisa gagal berjalan. 

## **3. tmpfs Mount** 

Penyimpanan sementara yang diletakkan langsung di dalam memori (RAM) komputer atau mesin host atau container sehingga performanya dapat berjalan dengan sangat cepat. Tipe Mount ini ideal untuk data rahasia dan sensitif atau cache berkecepatan tinggi yang tidak boleh mengendap di dalam disk dikarenakan data akan segera hilang sepenuhnya begitu container dihentikan atau dimatikan ( _non-persistent_ ). 

# **B. Inisialisasi Database** 

Image resmi dari PostgreSQL di Docker Hub memiliki skrip _entrypoint_ otomatis yang bertugas untuk melakukan bootstrap database pada saat container pertama kali dijalankan. Skrip tersebut akan secara otomatis mengeksekusi file yang memiliki tipe atau ekstensi .sql, .sql.gz, atau .sh yang di Mount ke dalam direktori /docker-entrypoint-initdb.d/. Eksekusi file-file pada /docker-entrypoint-initdb.d/ hanya terjadi satu kali, yaitu pada saat container dijalankan pertama kali atau ketika direktori target data PostgreSQL masih dalam keadaan kosong. Kemudian urutan eksekusi file di dalam direktori ini dieksekusi berdasarkan urutan alfanumerik nama file (contoh: 01-schema.sql akan dijalankan sebelum 02-data.sql). 

# **C. Manajemen Konfigurasi, Variabel Lingkungan, dan Keamanan** 

Pengatur parameter operasional seperti nama database, port, user/pengguna, dan kata sandi pada arsitektur _containerized database_ membutuhkan adanya manajemen yang baik. Docker mempunyai dua metode utama dalam menangani variabel konfigurasi dan data sensitif yaitu dengan Environment Variables dan Docker Secrets. Pada saat di tahap pengembangan, kita biasanya menyimpan atau menuliskan konfigurasi pada file .env yang akan dikonsumsi langsung oleh compose.yaml untuk menjalankan container. Image resmi PostgreSQL memerlukan konsumsi beberapa variabel lingkungan kritis (seperti POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD, PGADMIN_DEFAULT_EMAIL, dan PGADMIN DEFAULT_PASSWORD) saat proses _bootstrap_ pertama kali. Meskipun penggunaan file .env dan perintah _environment:_ pada compose.yaml mempermudah distribusi konfigurasi, perlu menjadi perhatian bahwa metode ini menyimpan kredensial dalam bentuk teks plain yang dapat menimbulkan _vulnerabilities_ atau celah keamanan: 

1. Kredensial yang dimasukkan sebagai _environment variable_ dapat dibaca oleh siapa saja yang memiliki akses ke perintah _docker inspect_ . 

2. Apabila terjadi error saat proses startup, value dari variable konfigurasi dapat terekspos tanpa sengaja pada output log container (dapat dilihat menggunakan perintah _docker compose logs_ ). 

3. Apabila tidak dikelola dengan baik, file .env juga dapat tanpa sengaja terupload ke commit atau bahkan push/merge dari version control system seperti Git, sehingga perlu dimasukkan ke dalam konfigurasi .gitignore. 

Langkah preventif yang dapat dilakukan untuk menutup celah keamanan untuk memanajemen variabel konfigurasi lingkungan dapat dilakukan dengan pengecualian version control dan pembatasan izin akses ke file OS Host. Pengecualian version control yang dimaksud adalah memasukkan nama file .env ke dalam .gitignore agar file .env tidak 

teracak oleh Git. Kemudian pembatasan izin akses file dilakukan dengan mengubah hak akses file menggunakan perintah chmod 600 .env, sehingga file tersebut hanya dapat dibaca dan ditulis oleh admin atau pemiliknya. Selain cara-cara tersebut, Docker juga sudah menyiapkan mekanisme untuk mengatasi hal ini yaitu dengan Docker Secrets. 

Docker Secrets merancang pengiriman atau distribusi kredensial dengan aman dan menjamin bahwa rahasia tersebut tidak akan pernah tersimpan dalam bentuk plain teks pada disk atau variabel lingkungan karena semuanya akan disimpan pada memori (RAM) menggunakan Mount tmpfs. Docker Engine akan mengambil nilai rahasia lalu akan ditempatkan pada direktori khusus di dalam container, yaitu /run/secrets/<secret_name>. Direktori tersebut merupakan tmpfs Mount yang akan hilang secara otomatis saat container mati atau dihentikan. Kemudian setelah secrets berhasil dibuat, penulisan variabel konfigurasi lingkungan pada compose.yaml dapat diarahkan langsung ke path file secrets yang harus dibaca saat menjalankan container. 

# **D. ACID pada PostgreSQL** 

PostgreSQL adalah _Relational Database Management System_ (RDBMS) yang menerapkan prinsip ACID untuk menjamin keandalan dan integritas transaksi data. Prinsip ACID sendiri terdiri dari: 

## **1. Atomicity** 

Memastikan seluruh perintah SQL berhasil dieksekusi semua secara utuh, atau tidak sama sekali (ditolak atau dibatalkan semuanya) apabila terjadi kegagalan. 

## **2. Consistency** 

Setiap transaksi data harus valid semua sesuai dengan constraint skema sehingga kondisi database dapat konsisten setiap saat. 

## **3. Isolation** 

Memastikan apabila terdapat transaksi yang berjalan secara bersamaan, mereka tidak akan saling mengganggu atau merusak status satu sama lainnya. 

## **4. Durability** 

Menjamin data yang telah dicommit tersimpan secara permanen pada penyimpanan fisik melalui mekanisme _Write-Ahead Logging_ (WAL). 

# **E. Isolasi Jaringan Inter-Container dan Komunikasi Service** 

Saat docker compose dijalankan, Docker compose tidak hanya membuat container tetapi juga secara otomatis mengisolasi komunikasi antar-service dengan membuat jaringan virtual 

khusus/privat berjenis bridge. Arsitektur jaringan inter-container ini menerapkan tiga prinsip utama: 

## **1. Embedded DNS** 

Setiap container yang ada dalam satu jaringan virtual yang sama bisa saling berkomunikasi dengan hanya menggunakan nama service yang telah terdefinisi pada file compose.yaml sebagai alamat hostname. Saat melakukan penunjukkan ke localhost dalam sebuah container, hal itu hanya akan merujuk kembali ke interface milik container itu sendiri, bukan ke container lain ataupun host OS. 

**2. Pembatasan Akses Port** 

Komunikasi antar-container dalam jaringan internal berjalan pada port asli container (port 5432) tanpa tergantung pada publikasi port ke host OS. Pengikatan port ke host OS menggunakan spesifikasi IP loopback (127.0.0.1:5432:5432) bertujuan mengisolasi akses agar database tidak dapat dipindai atau diakses oleh pihak luar melalui jaringan fisik/LAN host. 

**3. Sinkronisasi Ketergantungan Service** 

   - Penggunaan instruksi healthcheck melalui fungsi pg_isready memastikan ketersediaan operasional database secara riil. Kombinasi parameter depends_on dengan kondisi service_healthy menjamin urutan eksekusi (startup order) yang aman, dimana service dependen (pgadmin) baru akan dijalankan setelah database PostgreSQL benar-benar siap menerima data transaksi. 

# **F. Backup Logical, Validasi Integritas, dan Restore Testing** 

Pada sistem database operasional, terdapat dua kriteria penting yang perlu diperhatikan, yaitu RPO ( _Recovery Point Objective_ ) atau toleransi batas kehilangan data, dan RTO ( _Recovery Time Objective_ ) atau target waktu pemulihan. Perintah pg_dump yang terdapat pada scripts akan mengekstrak seluruh struktur tabel dan data dari database tertentu menjadi sebuah berkas atau file khusus dengan berakhiran .dump. Selanjutnya adalah Checksum, Algoritma sha256 akan membaca isi berkas .dump tadi dan menghasilkan kode acak yang unik sehingga apabila nantinya berkas backup tersebut rusak, terpotong, atau diubah tanpa izin, kode unik yang ada akan berubah dan kita akan tahu bahwa file tersebut sudah tidak aman lagi untuk digunakan. Terakhir melakukan uji pemulihan, berkas .dump tadi dipulihkan menggunakan pg_restore ke dalam database baru yang terpisah dengan nama yang berbeda. Setelah itu, kita kembali mengecek secara general baris data nya untuk memastikan restore berhasil 100% tanpa merusak database utama. 

**PRAKTIKUM 05** 

1. Membuat direktori dan file persiapan untuk Praktikum Bab 5 



<!-- Start of picture text -->
init<br>P i nt @1-schema.sql<br>bab-5<br>env 143 B<br><!-- End of picture text -->



<!-- Start of picture text -->
pgadmin<br>servers.json<br>bab-5<br>gitignore 43 B<br><!-- End of picture text -->



<!-- Start of picture text -->
bab-5 [scripts<br>-env.example 143 B<br><!-- End of picture text -->

2. File .env dan .env.example 



<!-- Start of picture text -->
POSTGRES_PASSWORD=labpass123<br>PGADMIN_DEFAULT_PASSWORD-admin123<br><!-- End of picture text -->



<!-- Start of picture text -->
env.example<br>POSTGRES_DB=labdb<br>POSTGRES_PASSWORD=labpass12<br>env 143 B_ PGADMIN_DEFAULT_PASSHORD-adnin123<br>.env.example 143 B<br><!-- End of picture text -->

Mengatur hak akses file .env 



<!-- Start of picture text -->
docker-lab/bab-5$ 1s -la .env .env.example<br>-rw------- 1 DevOpsOciit DevOpsOciit 143 Oct 11 22:50 .env<br>-rw-rw-r-- 1 DevOpsOciit DevOpsOciit 143 Oct 11 22:5@ .env.example<br><!-- End of picture text -->

3. File .gitignore 



<!-- Start of picture text -->
-gitignore<br>backup/*.dump<br>backup/*. log<br>.gitignore 48 B<br><!-- End of picture text -->

4. File compose.yaml 



<!-- Start of picture text -->
GHU nano 8.7.4 ‘compose.yanl,<br>postgres:16-alpine<br>${POSTGRES_DE<br>${POSTGRES_USER’<br>${POSTGRES_PASSWORD<br>pg-data: /var/lib/postgresql/data<br>~ ./init: /docker-entrypoint-initdb.d:ro<br>~ CHD-SHELL<br>10s<br>unless-stopped<br>dpage/pgadmin4: latest<br>${PGADMIN_DEFAULT_EMATL<br>${PGADMIN_DEFAULT_PASSWORD<br>pgadmin-data: /var/1ib/pgadmin<br>~ -/pgadmin/servers. json: /pgadmin4/servers. json:ro<br>service_healthy<br>unless-stopped<br><!-- End of picture text -->



<!-- Start of picture text -->
bridge<br><!-- End of picture text -->

5. File init/01-schema.sql 



<!-- Start of picture text -->
GNU _nano 8.7.1 init/@1-schema.sql<br>IF students (<br>id b<br>nep 20) 5<br>reated_at TIMESTANPTZ CURRENT_TINESTAMP<br>students (nrp, name)<br>CONFLICT (nrp) DO NOTHING;<br>IF idx_students_name<br>students (name);<br><!-- End of picture text -->

6. File pgadmin/servers.json 



<!-- Start of picture text -->
GNU nano 8.7.1 pgadmin/servers. json<br><!-- End of picture text -->

7. File scripts/backup.sh 



<!-- Start of picture text -->
GNU nano 8.7.1 scripts/backup.sh<br>Eeuo pipefail<br>"“$(dirname “$0")/.."<br>“[FAIL] File .env tidak ditemukan.” >&2<br>1<br>backup<br>timestamp-"$(date -u +%V%aidTRHRMKSZ)"<br>dump_File-"backup/${POSTGRES_DB}-${timestamp}.dump"<br>checksum_file-"${dump_file}.sha256"<br>pe_dump<br>“$POSTGRES_USER™<br>“$POSTGRES_DB"<br>custom<br>"$dump_file"<br>test -s "$dump_file”<br>sha256sum "$dump_file" > "$checksum_file”<br>“[PASS] Backup: $dump_file"<br>“[PASS] Checksum: $checksum_file”<br><!-- End of picture text -->

8. File scripts/restore-test.sh 



<!-- Start of picture text -->
GWU nano 8.7.1 scripts/restore-test. sh<br>-Eeuo pipefail<br>"[FAIL] File .env tidak ditemukan." >£2<br>1<br>dump_file-"$(1:-}"<br>"$dump_file” "$dump_file”<br>“Penggunaan: $0 backup/nama-file.dump" >22<br>1<br>dropdb ‘SPOSTGRES_USER™ $restore_database”<br>reatedb “$POSTGRES USER" "Srestore database”<br>‘SPOSTGRES_USER"<br>$dump_file”<br>psql<br>“$POSTGRES_USER”<br>"SELECT COUNT(*) AS total_students FROM students;<br>“[PASS] Restore berhasil ke database: $restore database”<br><!-- End of picture text -->

9. Atur Folder Permission 



<!-- Start of picture text -->
$ 1s -la<br>total 40<br>drwxrwxr-x 6 DevOpsOciit DevOpsOciit 4096 Oct 20 02:36<br>drwxrwxr-x 8 DevOpsOciit DevOpsOciit 4096 Oct 11 18:44<br>-rw------- 1 DevOpsOciit DevOpsOciit 143 Oct 11 22:50 .env<br>-rw-rw-r-- 1 DevOpsOciit DevOpsOciit 143 Oct 11 22:50 .env.example<br>-rw-rw-r-- 1 DevOpsOciit DevOpsOciit 48 Oct 11 22:20 .gitignore<br>drwxrwxr-x 2 DevOpsOciit DevOpsOciit 4096 Oct 11 23:00<br>-rw-rw-r-- 1 DevOpsOciit DevOpsOciit 1112 Oct 11 22:21 compose.yaml<br>drwxrwxr-x 2 DevOpsOciit DevOpsOciit 4096 Oct 20 02:38<br>drwxrwxr-x 2 DevOpsOciit DevOpsOciit 4096 Oct 20 02:39<br>drwxrwxr-x 2 DevOpsOciit DevOpsOciit 4096 Oct 20 02:41<br><!-- End of picture text -->

## validasi file dan container 



<!-- Start of picture text -->
$ docker compose config<br>name: bab-5<br>peadmin<br>depends_on<br>postgres-db:<br>condition: service_health<br>required: true<br>PGADMIN_DEFAULT_EMAIL: admin@example.com<br>PGADMIN_DEFAULT PASSWORD: admin123<br>image: dpage/pgadmin4: latest<br>networks<br>data-net: null<br>ports<br>- mode: ingress<br>host_ip: 127.0.0.1<br>target: 80<br>published: "5@50"<br>protocol: tcp<br>estart: unless-stoppe<br>olumes<br>- type: volume<br>source: pgadmin-data<br>target: /var/lib/pgadmin<br>jolume: {}<br>~ type: bind<br>source: /home/DevOpsOciit/docker-lab/bab-5/pgadmin/servers.json<br>target: /pgadmin4/servers. json<br>read_only: true<br>bind<br>create_host_path: true<br><!-- End of picture text -->



<!-- Start of picture text -->
postgres-db<br>POSTGRES DB: labdb<br>POSTGRES PASSWORD: labpass12:<br>POSTGRES_USER: labuser<br>healthcheck<br>test<br>~ CMD-SHELL<br>~ pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB<br>timeout: 5s<br>interval: 5:<br>retries: 10<br>start_period: 10s<br>image: postgres:16-alpine<br>networks<br>data-net: null<br>port<br>~ mode: ingress<br>host_ip: 127.0.0.1<br>target: 5432<br>published: "5432"<br>protocol: tep<br>estart: unless-stopped<br>olumes<br>~ type: volume<br>source: pg-data<br>target: /var/lib/posteresql/data<br>volume: {}<br>- type: bind<br>source: /home/DevOpsOciit/docker-lab/bab-5/init<br>target: /docker-entrypoint-initdb.d<br>read_only: true<br>bind<br>create_host_path: true<br>networks<br>data-net<br>name: bab-5_data-net<br>driver: bridge<br>/olume:<br>pe-data<br>name: bab-5_pg-data<br>peadmin-data<br>name: bab-5_pgadmin-data<br><!-- End of picture text -->



<!-- Start of picture text -->
: $ docker compose config --services<br>postgres-db<br>pgadmin<br><!-- End of picture text -->

10. Menjalankan Container 



<!-- Start of picture text -->
ANE TAAGE comme ERVICE nearer TATU pORTS<br><!-- End of picture text -->

11. Menguji schema dan Data Awal 



<!-- Start of picture text -->
$ docker compose exec -T postgres-db \<br>psql -U labuser -d labdb<br>List of relations<br>Schema | Name | Type Owner<br>public | students | table | labuser<br>(a. row<br>$ docker compose exec -T postgres-db \<br>psql -U labuser -d labdb<br>c "SELECT id, nrp, name, created_at FROM students ORDER BY id;"<br>id | orp | name | created_at<br>1 | 31230001 | Mahasiswa Satu | 2026-10-19 18:25:16.200409+00<br>2 | 31230002 | Mahasiswa Dua | 2026-10-19 18:25:16. 200409+00<br><!-- End of picture text -->

12. Uji Persistensi Volume 

Menambahkan satu data 



<!-- Start of picture text -->
psal -U labuser -d labdb<br>SERT0 1<br>$ docker composeexec -T postgres-db psql -U labuser -d Labdb SELECT id, rp, name, created at FROM students ORDERBY id;<br><!-- End of picture text -->

Buat ulang container tanpa menghapus volume, jalankan kembali container, dan lihat 

datanya 



<!-- Start of picture text -->
Container bab-5-pgadmin-1<br>Container bab-5-postgres-db-1<br>Network bab-5_data-net<br>RIVER — VOLUME NAME<br>local —bab-3_pg-data<br>local _—_bab-5_pgadmin-data<br>focal data-vol<br>$ docker compose up -d<br>Container bab-5-postgres-db-1<br>Container bab-5-pgadmin-1<br>psql -U labuser -d labdb<br>c "SELECT nrp, name FROM students ORDER BY nrp;"<br>nrp name<br>31230001 | Mahasiswa Satu<br>3123000331230002 || MahasiswaMahasiswaTigaDua<br><!-- End of picture text -->

## 13. Backup & checksum 



<!-- Start of picture text -->
7scrapts/backup.. sh<br>[PASS] Backup: backup/labdb-20261019T195727Z..dump<br>[PASS] Checksum: backup/labdb-20261019T195727Z..<br>$ 1s -1h backup/dump.sha256<br>total 8.0K<br>-rw-rw-r-- 1 DevOpsOciit DevOpsOciit 3.4K Oct 20 02:57 labdb-20261019T195727Z.<br>dump<br>-rw-rw-r-- 1 DevOpsOciit DevOpsOciit 101 Oct 20 02:57 labdb-20261019T195727Z.<br>$ sha256sum --check backup/*.dump.sha256 dump. sha256<br>lbackup/labdb-20261019T195727Z.dump: OK<br>$<br><!-- End of picture text -->

## 14. Restore Test 

Ambil dump yang terbaru dan jalankan script restore-test 



<!-- Start of picture text -->
$ latest_dump="$(find backup -maxdepth 1 -name ‘*.dump’ -type f | sort | tail -n 1)"<br>$ echo “$latest_dump"<br>lbackup/1abdb-20261019T195727Z.<br>dump<br>1 $ ./scripts/restore-test.sh "$latest_dump"<br>lbackup/1abdb-20261019T195727Z.dump: OK<br>NOTICE: database “labdb_restore test" does not exist, skipping<br>total_students<br>(1 row)<br>[PASS] Restore berhasil ke database: labdb_restore_test<br><!-- End of picture text -->

## Periksa database hasil restore 



<!-- Start of picture text -->
5$ docker compose exec -T postgres-db \<br>psql -U labuser -d labdb restore test \<br>-c “SELECT nrp, name FROM students ORDER BY nrp;"<br>nrp | name<br>31230001 | Mahasiswa Satu<br>31230002 | Mahasiswa Dua<br>31230003 | Mahasiswa Tiga<br>(3 rows)<br><!-- End of picture text -->

**LATIHAN MANDIRI** 

## **1. Mengapa init script tidak dijalankan ulang saat volume lama masih ada?** 

Skrip inisialisasi pada direktori /docker-entrypoint-initdb.d/ didesain oleh image resmi PostgreSQL hanya untuk berjalan satu kali saat direktori data (PGDATA) benar-benar kosong. Jika volume lama masih ada dan sudah berisi berkas kluster database, proses entrypoint akan secara otomatis mengabaikan skrip inisialisasi guna mencegah penimpaan (overwriting) atau kerusakan pada data yang sudah ada. 

**2. Apa risiko menaruh password database pada docker-compose.yml?** 

Menuliskan kata sandi langsung di file docker-compose.yml menyimpan skredensial dalam bentuk teks polos (plaintext). Hal ini berisiko tinggi karena kata sandi dapat terekspos jika file terdorong ke repositori Git publik, terbaca oleh pengguna lain di sistem host, atau bocor melalui perintah docker inspect serta berkas log container. 

## **3. Bagaimana cara membuktikan backup dapat dipulihkan?** 

Pembuktian backup dilakukan dengan mengeksekusi uji pemulihan riil (restore test) menggunakan berkas dump ke instance atau database terpisah (misalnya labdb_restore_test). Setelah proses restore selesai, integritas data diverifikasi dengan membandingkan struktur skema dan melakukan query agregat (seperti SELECT COUNT(*)) untuk memastikan jumlah baris serta isi record identik 100% dengan database sumber. 

**4. Apa bedanya logical backup pg_dump dan backup filesystem volume mentah?** 

Logical backup (pg_dump) mengekstrak struktur skema dan data menjadi instruksi SQL atau berkas kustom terkompresi yang fleksibel dipindahkan antar-versi atau platform PostgreSQL, tetapi membutuhkan waktu restore lebih lama pada dataset besar. Sebaliknya, backup filesystem mentah menyalin langsung direktori data fisik (PGDATA), sehingga proses pemulihannya sangat cepat namun mewajibkan kondisi consistent snapshot serta versi PostgreSQL yang identik. 

# **5. Apa dampak docker compose down -v terhadap database?** 

Opsi -v (volumes) pada perintah docker compose down menginstruksikan Docker untuk menghentikan dan menghapus container sekaligus menghapus seluruh named volume yang terikat padanya (pg-data). Akibatnya, seluruh data fisik PostgreSQL akan terhapus secara permanen dari media penyimpanan host dan tidak dapat dipulihkan kembali kecuali memiliki file backup terpisah. 

**ANALISIS** 

## **1. Analisis Masalah** 

Pada saat container pertama kali dijalankan menggunakan docker compose up -d, _entrypoint_ memeriksa isi dari direktori target database yang masih kosong dan menjalankan skrip pada direktori ./init yaitu 01-schema.sql. Kemudian database berhasil diinisiasi dan terbentuk, dioperasikan, hingga dapat di backup dan restore dengan baik. Namun, saat terjadi penghentian container dengan tanpa menghapus volume yang ada, database akan tetap berada pada volume yang di Mount kan, sehingga jika terdapat perubahan atau tambahan pada ./init atau file yang ada didalamnya tidak akan tereksekusi karena isi dari database atau direktori database sudah ada isinya. Solusinya adalah apabila data lama dari database sudah tidak digunakan dan memang memutuskan aman untuk database dibuat kembali dari awal dengan skrip init yang baru, maka dapat menggunakan perintah docker compose down -v dan jalankan kembali dengan docker compose up -d. Apabila database pada lingkungan produksi ini bersifat harus persisten atau volume tidak boleh dihapus, maka setiap perubahan yang ada wajib menggunakan schema migration yang dapat mengeksekusi DDL secara bertahap pada database yang sedang berjalan. 

## **2. Risiko Keamanan** 

Risiko keamanan yang didapati adalah masalah variabel konfigurasi lingkungan yang didefinisikan pada file .env dan diinjectkan ke compose.yaml. Hal ini membuat variabel tersebut dapat tertulis secara plain teks dan terkespos pada log dan inspect output. Solusi yang lebih aman adalah bisa menggunakan layanan docker secrets yang dapat menyimpan variabel rahasia langsung pada RAM dan tidak mengekspos isinya sama sekali apabila dicari melalui logs atau inspect output. 

## **3. Rekomendasi Perbaikan** 

Rekomendasi yang dapat dilakukan untuk praktikum ini adalah mencoba untuk mengganti mekanisme dalam menyimpan dan distribusi data rahasia menggunakan docker secrets sehingga data atau variabel yang sifatnya rahasia dan berbahaya apabila diketahui oleh orang lain dapat tersimpan dengan baik. Adapun apabila masih kurang yakin dengan keamanan pada docker secrets, dapat mencoba untuk menambahkan penerapan value rotation yang akan mengganti-ganti value dari secrets sehingga isinya akan cepat kadaluarsa meskipun telah dicuri oleh pihak luar. 

