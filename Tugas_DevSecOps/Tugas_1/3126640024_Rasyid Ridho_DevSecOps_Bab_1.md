# BAB 1 : FONDASI TEORITIS DAN KERANGKA KERJA DEVSECOPS LAPORAN WORKSHOP DEVOPS

oleh: Rasyid Ridho (3126640024)

Dosen Pengajar: Dr. Ferry Astika Saputra, ST, M.Sc

PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA INFORMATIKA 2026

##

## PENDAHULUAN

Transformasi digital menuntut organisasi untuk mengembangkan perangkat lunak yang tidak hanya cepat, tetapi juga aman. Evolusi dari metode pengembangan tradisional (Waterfall) menuju Agile dan DevOps telah terbukti mampu meningkatkan kecepatan delivery aplikasi melalui otomatisasi Continuous Integration/Continuous Deployment (CI/CD). Namun, kecepatan ini memunculkan celah risiko yang besar apabila pengujian keamanan baru dilakukan pada tahap akhir menjelang rilis.

Oleh karena itu, pendekatan DevSecOps hadir untuk mengintegrasikan kontrol keamanan secara berkelanjutan ke dalam seluruh siklus pengembangan. Praktikum ini dilaksanakan untuk menanamkan fondasi bahwa DevSecOps bukanlah sekadar sekumpulan tools pemindai otomatis, melainkan sebuah sistem sosio-teknis yang mengandalkan kolaborasi, budaya tanggung jawab bersama, dan ketersediaan bukti jaminan (evidence) yang dapat diaudit.

Adapun tujuan dari pelaksanaan praktikum pengantar ini adalah sebagai berikut:

1. Menjelaskan DevSecOps sebagai sebuah sistem sosio-teknis yang terintegrasi, bukan sekadar penambahan alat keamanan pada pipeline.

2. Memetakan praktik DevSecOps dengan standar industri yang berlaku, seperti kerangka kerja NIST SSDF, panduan OWASP, dan jaminan SLSA.

3. Membedakan penerapan shift-left, shift-right, penetapan security gate, dan pengumpulan evidence yang valid.

4. Menyusun dan memverifikasi baseline (titik awal) laboratorium pengujian yang aman, terstandarisasi, dan siap digunakan untuk eksperimen selanjutnya.

![gambar1.1](<assets/gambar1_1.png>)

*Gambar 1.1 Empat kuadran Hubungan Bisnis dan IT*

Pada masa lampau, lulusan IT dari sudut pandang bisnis hanya sebatas solusi technical bagi bisnis dalam arti lulusan IT sebagai IT Support atau Tech Support yang membantu bisnis dalam segi penggunaan dan pemanfaatan teknologi. Namun, kian waktu pandangan akan IT semakin menjarah ke ranah core bisnis, yaitu sebagai Core Bisnis Support, seperti kebanyakan startup pada tahun 2020. Secara umum, bisnis terdiri atas 4 kuadran yang berhubungan. Pada kuadran Bisnis-Strategic, sekumpulan petinggi bisnis membangun sebuah rancangan bisnis dalam skala tertentu yang biasa disebut sebagai RENSTRA (Rencana Strategis). Kemudian pada kuadran IT-Strategic, bagian technology ataupun IT bisnis membangun sebuah rangkaian Master Plan dan juga Blueprint untuk menyelaraskan RENSTRA yang telah dibangun. Turun ke kuadran Bisnis-Operational, RENSTRA yang telah dibuat akan dieksekusi menjadi berbagai susun RENJA (rencana kerja). RENJA dan juga Master Plan atau Blueprint ini akan membentuk sebuah project-project yang nantinya akan dikerjakan oleh staff eksekutor dalam pekerjaan mereka, hal ini terdapat pada Kuadran IT-Operational.

Dalam ranah IT-Operational, digital transformation sangat berdampak pada alur operasional yang dilakukan dalam sebuah perusahaan. Pada awal mula, konsep operational development yang digunakan adalah waterfall. Hal ini dikarenakan pada zaman tersebut technology yang dibuat belum memiliki dampak yang krusial bagi perkembangan perusahaan, semua pekerjaan masih menggunakan manual pekerjaan manusia dan belum ada otomasi yang canggih, sehingga teknologi yang digunakan seperti web perusahaan masih bersifat statis dan jarang sekali diadakan pembaruan.

Transformasi digital kemudian mulai terasa pada saat beberapa bisnis besar mulai menggunakan hal-hal yang bersifat otomasi digital dan layanan digital yang dapat membantu efisiensi cost dan mendapatkan lebih banyak profit. Hal ini membuat layanan digital yang dibuat tidak lagi bersifat statis tapi dinamis. Operational pada zaman ini akhirnya mulai beralih dari waterfall ke operational yang menerapkan agility yaitu AGILE. Konsep AGILE mulai menerapkan Continuous Delivery dan Continuous Incremental untuk perkembangannya dan juga konsep MVP dengan Sprint planning pada setiap beberapa periode singkat untuk mendukung agility dari sebuah produk.

Penerapan konsep AGILE memiliki pengaruh yang besar bagi IT-Operational. Namun, terdapat beberapa masalah yang seringkali menjadi celah dari sebuah produk, yaitu sisi keamanan. konsep AGILE memiliki fokus pada proses pengembangan dan meletakkan pengecekan keamanan pada akhir siklus yaitu pada saat testing. Permasalahan ini akan membuat seorang tester melakukan pekerjaan yang cukup banyak yang terkadang diselingi dengan perancangan fitur baru yang sedang dikerjakan oleh developer dan pada akhirnya akan membuat masalah yang besar pagi tim operational atau DevOps untuk mempersiapkan lingkungan untuk deployment. Oleh karena itu, DevSecOps hadir dengan memberikan solusi shift left yang menempatkan security pada setiap tahapan DevOps dari Planning, coding, hingga monitoring. DevSecOps menempatkan security pada setiap tahapan sehingga security menjadi tanggung jawab seluruh bidang Development untuk dapat mempertimbangkan security pada setiap pekerjaan yang mereka lakukan.

DevSecOps tidak dapat direduksi hanya dengan memasang perangkat lunak pemindai (scanner) ke dalam pipeline CI/CD, karena alat secanggih apapun akan gagal jika tidak diimbangi dengan perubahan budaya kerja organisasi. Sebagai sebuah sistem sosio-teknis, DevSecOps memadukan elemen manusia, proses, dan teknologi di mana tim Pengembang (Developer), Operasi (Operations), dan Keamanan (Security) berbagi tanggung jawab yang sama. Integrasi ini mendistribusikan keputusan keamanan kepada pihak yang memiliki konteks teknis paling sesuai, sehingga kontrol keamanan berfungsi sebagai pagar pengaman (guardrail) yang terotomatisasi, bukan sekadar gerbang inspeksi manual yang memperlambat laju rilis aplikasi.

Penerapan DevSecOps yang matang harus berakar pada kerangka kerja industri yang diakui agar terukur dan komprehensif. Standar NIST SSDF digunakan sebagai kosakata tata kelola yang berorientasi pada hasil (mencakup fase Prepare, Protect, Produce, dan Respond). Kerangka ini kemudian diperkaya oleh pedoman teknis dari OWASP yang memberikan panduan langsung mengenai implementasi alat seperti analisis kode dan pemodelan ancaman (threat modeling). Selanjutnya, untuk memastikan bahwa tidak ada komponen pihak ketiga yang disusupi malware, jaminan SLSA diterapkan untuk menjaga integritas keamanan rantai pasok perangkat lunak (software supply chain) melalui bukti keaslian (provenance).

Pengamanan aplikasi yang holistik membutuhkan kombinasi strategi shift-left (melakukan pengujian sedini mungkin pada fase penulisan kode agar perbaikan lebih murah dan cepat) dan shift-right (memantau keamanan secara aktif di lingkungan operasional nyata). Di sepanjang alur ini, ditempatkan security gate, yaitu aturan otomatis yang memutuskan apakah sebuah kode boleh lanjut atau harus diblokir berdasarkan toleransi risiko organisasi. Setiap gerbang keamanan ini wajib menghasilkan evidence atau bukti jaminan (seperti laporan scan dan daftar komponen SBOM) yang jelas, dapat dilacak, dan bisa dibaca oleh mesin untuk keperluan audit.

##

## PRAKTIKUM 1

Arsitektur laboratorium dan prasyarat lingkungan yang dibutuhkan pada praktikum kali ini sekaligus sebagai lingkungan dasar Mata Kuliah Workshop DevOps adalah menggunakan menggunakan satu host Linux atau mesin virtual yang menjalankan Docker Engine dan Docker Compose. Lingkungan diperlakukan sebagai baseline terisolasi: versi sistem, resource, network, izin pengguna, dan status daemon dicatat sebelum eksperimen agar hasil dapat direproduksi.

Arahan langkah praktikum eksploratif yang diberikan adalah menetapkan baseline laboratorium ke lingkungan yang akan digunakan untuk perkuliahan (laptop pribadi, fasilitas kampus, dll). Praktikum ini membuat direktori kerja tunggal dan merekam versi komponen. Rekaman versi diperlukan karena hasil scan dan perilaku tool dapat berubah. Jalankan pada host Linux/VM yang memang disiapkan untuk laboratorium. Script yang perlu dijalankan adalah seperti berikut,

```
mkdir -p ~/devsecops-lab/{app,policy,reports,sbom,keys}
cd ~/devsecops-lab
docker version
docker compose version
git --version
openssl version
curl --version
docker info --format '{{json .SecurityOptions}}'
```

Dikarenakan lingkungan dasar sistem operasi yang dibutuhkan adalah menggunakan linux sedangkan lingkungan sistem operasi yang digunakan perangkat ini (laptop pribadi) untuk perkuliahan ini berbasis windows, maka perlu dilakukan penyesuaian sistem operasi terlebih dahulu. Opsi yang bisa dijadikan pertimbangan adalah menggunakan linux sebagai OS sampingan yang harus menerima sebagian partisi dari OS utama (windows) dengan cara dual boot, menggunakan Virtual Machine yang dapat memakan sumber daya yang cukup besar, dan menggunakan linux sebagai subsystem dari windows dengan menggunakan fitur WSL (Windows Subsystem for Linux). Setelah beberapa pertimbangan, penulis memutuskan memilih penggunaan WSL sebagai dasar lingkungan sistem operasi yang dibutuhkan dalam mata kuliah ini.

Adapun beberapa informasi dokumentasi dan tahapan instalasi dari WSL dapat dilihat secara online melalui laman https://learn.microsoft.com/en-us/windows/wsl/install. Instalasi WSL dapat diawali dengan menuliskan perintah ```wsl --install``` pada powershell yang telah diberi akses sebagai administrator. Kemudian setelah instalasi berhasil, gunakan perintah ```wsl --version``` untuk mengecek apakah WSL sudah terpasang dengan sesuai. Selanjutnya adalah mengunduh distro linux untuk yang akan digunakan dari WSL, gunakan perintah ```wsl --list --online``` untuk melihat list dari distro linux yang tersedia untuk diunduh. Setelah menentukan pilihan distro, unduh distro yang diinginkan menggunakan perintah ```wsl --install -d [NamaDistro]```. Terakhir, untuk melihat list dari distribusi linux yang telah terpasang beserta versinya dapat menggunakan perintah ```wsl --list --verbose```, gunakan perintah ```wsl.exe``` atau ```wsl.exe --distribution [NamaDistro]``` untuk menjalankan linux dengan distro default atau spesifik.

![gambar1.2](<assets/gambar1_2.png>)

*Gambar 1.2 Mengecek versi wsl, list distro yang available, dan status distro yang telah terpasang*
##

![gambar1.3](<assets/gambar1_3.png>)

*Gambar 1.3 Masuk ke linux Ubuntu menggunakan wsl, mengecek (hasil pembuatan) direktori, mengecek versi docker*
##

![gambar1.4](<assets/gambar1_4.png>)

*Gambar 1.4 Mengecek versi dari docker compose, cek versi git, cek versi openssl, cek versi curl, dan melihat fitur keamanan yang digunakan untuk melindungi docker*

##

## ANALISIS

Hasil dari praktikum 1 berhasil membangun sebuah lingkungan laboratorium sesuai dengan kebutuhan Mata Kuliah Workshop DevOps. Sistem Operasi Linux dengan versi Ubuntu 24.06 LTS berhasil dipasang menggunakan fitur WSL (Windows Subsystem for Linux) sehingga dapat menggunakan sumber daya 100% yang sama dengan yang digunakan oleh OS bawaan (Windows). Setelah instalasi WSL dan distro linux, pengecekan dan pembuatan folder dilakukan sesuai dengan arahan praktikum.

![gambar1.5](<assets/gambar1_5.png>)
*Gambar 1.5 Run Docker Hello World*
##

Docker daemon juga sudah dapat diakses dibuktikan dengan gambar 4 yang menunjukkan hasil run dari image docker hello-world yang tersimpan secara lokal atau yang ada di docker hub.

##

## EVALUASI & LATIHAN MANDIRI

## 1. Mengapa DevSecOps tidak dapat direduksi menjadi penambahan scanner pada pipeline?

DevSecOps merupakan sebuah sistem sisio-teknis yang mengintegrasikan elemen manusia, proses dan teknologi. Menambahkan scanner pada pipeline tanpa adanya kolaborasi atau peran proaktif dari antar tim akan membuat scanner menjadi sia-sia. DevSecOps harus dilakukan dan menjadi tanggungjawab oleh seluruh tim (developer, operation, security, dll).

## 2. Evidence apa yang membedakan klaim kontrol dari kontrol yang benar-benar terverifikasi?

- Klaim kontrol = pernyataan kalau sistem telah aman,

Sedangkan

- Kontrol yang benar-benar terverifikasi = klaim yang diikuti dengan adanya bukti (evidence) yang dapat diaudit.

Bukti ini dapat berupa bukti nyata seperti:

- \- Laporan scan (SARIF)

- \- Software Bill of Materials (SBOM)

- \- Catatan Persetujuan kebijakan (Policy evaluation)

- \- Log Deployment

- \- Digital Signature

Bukti yang valid juga harus dapat dilacak kembali ke asal perubahan, seperti id commit, eksekusi pipeline tertentu, dan versi alat atau dependency yang digunakan

## 3. Bagaimana shared responsibility memengaruhi ownership risiko dan tindak lanjut temuan?

Prinsip shared responsibility (berbagi tanggungjawab bersama) memengaruhi ownership risiko dengan cara mendistribusikan keputusan keamanan dan penanganan masalah kepada pihak yang memiliki konteks teknis paling sesuai, tanpa adanya duplikasi tugas. Tanggung jawab atas keamanan tidak lagi dibebankan sepenuhnya pada departemen keamanan, melainkan dibagi berdasarkan perannya; tim keamanan (Security) merancang standar dan aturan, tim pengembang (Developer) bertanggung jawab untuk mematuhi aturan tersebut dan langsung menindaklanjuti (memperbaiki) celah kode yang ditemukan alat pemindai, sementara tim operasi (Operations) menjaga keamanan infrastrukturnya.
