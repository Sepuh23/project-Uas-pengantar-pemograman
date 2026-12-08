🍽️ Sistem Pemesanan Makanan Restoran (Java CLI)
Proyek Akhir Mata Kuliah Pengantar Pemrograman — Program Studi Informatika (Semester 1)

Topik #6: Sistem Pemesanan Makanan Restoran berbasis Command Line Interface (CLI)








🚀 Cara Menjalankan •

🖥️ Simulasi CLI •

🧠 Arsitektur Data •

📋 Pemetaan Fitur •

✅ Checklist Tim

📌 Gambaran Umum Proyek
Aplikasi ini dirancang menggunakan pendekatan terstruktur / prosedural di bahasa Java (memanfaatkan array paralel dan static method tanpa database, GUI, maupun OOP tingkat lanjut). Tujuannya agar alur logika tetap lurus, mudah ditelusuri, serta siap dimodifikasi oleh seluruh anggota kelompok saat sesi presentasi dan live coding.

🖥️ Simulasi Tampilan CLI
Berikut gambaran interaksi pengguna saat aplikasi dijalankan di terminal:
====================================================
       SISTEM PEMESANAN MAKANAN RESTORAN
          Program Studi Informatika - UAS
====================================================
1. Tampilkan Daftar Menu
2. Tambah Menu Baru
3. Ubah Data Menu (Harga / Stok)
4. Hapus Data Menu
5. Cari Menu (Kode / Kata Kunci)
6. Urutkan Daftar Menu (Harga / Nama)
7. Buat Pesanan Pelanggan (Kasir)
8. Lihat & Ubah Status Pesanan
9. Laporan & Rekapitulasi Penjualan
0. Keluar Aplikasi
----------------------------------------------------
Pilih menu [0-9]: 7

--- BUAT PESANAN BARU ---
Nama Pelanggan / No. Meja : Budi (Meja 04)
Masukkan Kode Menu        : M01
Jumlah Porsi              : 3
Tambah item lain? (y/n)   : n

----------------------------------------------------
Subtotal                  : Rp 45.000
Diskon (10% >= Rp 40.000) : -Rp 4.500
Pajak Restoran (10%)      : Rp 4.050
GRAND TOTAL               : Rp 44.550
Uang Tunai                : Rp 50.000
Kembalian                 : Rp 5.450
Status Pesanan            : DIPROSES (ID: ORD-001)
====================================================


📁 1. Struktur Folder & File Proyek
Struktur dibuat modular agar rapi di GitHub dan mudah dipresentasikan:
sistem-pemesanan-restoran/
├── README.md                          # Dokumentasi utama repository
├── src/
│   └── SistemPemesananRestoran.java   # Source code utama Java CLI
├── docs/
│   ├── flowchart-dan-pseudocode.md    # Diagram alir & pseudocode algoritma
│   ├── hasil-pengujian.md             # Tabel test case & bukti screenshot CLI
│   └── slide-presentasi.md            # Bahan presentasi kelompok
├── data/                              # (Opsional) Penyimpanan eksternal .csv / .txt
│   └── rekap-penjualan.csv
└── laporan-uas-restoran.pdf           # Laporan akhir sesuai sistematika wajib


🧠 2. Struktur Data (Array) & Rancangan Method
Untuk memenuhi syarat Array dan minimal 6 method di luar main(), sistem menggunakan dua kelompok array paralel:
A. Array Data Menu Restoran (MAX_MENU = 50)
Variabel Array	Tipe Data	Contoh Isi	Fungsi
kodeMenu[]	String	"M01", "M02"	Identitas unik tiap item menu
namaMenu[]	String	"Nasi Goreng Spesial"	Nama makanan / minuman
kategoriMenu[]	String	"Makanan", "Minuman"	Pengelompokan jenis menu
hargaMenu[]	double	15000.0	Harga per porsi
stokMenu[]	int	20	Sisa porsi tersedia di dapur
terjualMenu[]	int	12	Akumulasi porsi terjual untuk laporan

B. Array Data Pesanan / Transaksi (MAX_ORDER = 100)
Variabel Array	Tipe Data	Contoh Isi	Fungsi
idPesanan[]	String	"ORD-001"	Nomor nota otomatis
namaPelanggan[]	String	"Budi - Meja 04"	Identitas pemesan / meja
ringkasanItem[]	String	"Nasi Goreng (3x)"	Detail item yang dipesan
totalBayar[]	double	44550.0	Total akhir setelah diskon & pajak
statusPesanan[]	String	"DIPROSES" / "SELESAI"	Pelacakan status pesanan

🔍 Klik untuk melihat Rancangan 9 Method Utama (di luar main())

1.	tampilkanMenuUtama() — Mencetak daftar pilihan navigasi CLI (System.out).
2.	tambahMenu(...) — Menambahkan item menu baru ke array dengan pengecekan duplikasi kode.
3.	tampilkanDaftarMenu(...) — Menampilkan tabel daftar menu, harga, dan stok menggunakan perulangan for.
4.	ubahDataMenu(...) & hapusDataMenu(...) — Memperbarui harga/stok atau menghapus item menu dengan menggeser elemen array.
5.	buatPesanan(...) — Memproses transaksi: cek stok, kurangi stokMenu, tambah terjualMenu, hitung subtotal, diskon, pajak, dan kembalian.
6.	cariMenu(...) — Implementasi Linear Search berbasis manipulasi String (.toLowerCase().contains(...)).
7.	urutkanMenu(...) — Implementasi Bubble Sort / Selection Sort berdasarkan harga atau nama menu (A–Z).
8.	tampilkanLaporanRekap(...) — Menghitung total omzet bersih, jumlah transaksi sukses/batal, dan menu paling laris.
9.	bacaIntValid(...) / bacaStringValid(...) — Penjaga validasi input Scanner berbasis while/do-while agar input salah tidak membuat program crash.

📋 3. Pemetaan Fitur Wajib ke Konteks Restoran
No	Fitur Wajib UAS	Implementasi di Sistem Restoran	Konsep Java Utama
1	Menu utama	Navigasi pilihan 0–9 di terminal	do-while, switch-case
2	Penambahan data	Tambah menu baru & buat pesanan pembeli	Scanner, Array, Method
3	Penampilan data	Tabel daftar menu & riwayat transaksi	for, System.out.printf
4	Perubahan data	Edit harga/stok menu & update status pesanan	if-else, Array
5	Penghapusan data	Hapus menu & batalkan pesanan (stok kembali)	Pergeseran indeks Array
6	Pencarian data	Cari menu lewat kode atau potongan nama	Linear Search, String
7	Pengurutan data	Urutkan harga (termurah/termahal) & nama (A–Z)	Bubble / Selection Sort
8	Pengolahan data	Hitung subtotal, diskon, pajak, & kembalian	Operator aritmatika & logika
9	Laporan / rekap	Total pendapatan, status order, & menu terlaris	Akumulasi & perbandingan Array
10	Keluar aplikasi	Konfirmasi keluar dan tutup Scanner	boolean flag / while


📄 4. Sistematika Laporan PDF
Laporan proyek disusun mengikuti struktur wajib berikut:
·	Halaman Sampul — Judul proyek, mata kuliah, topik #6, identitas kelompok, program studi, dan tahun.
·	Identitas Anggota Kelompok — Nama, NPM, peran, dan rincian pembagian tugas.
·	BAB I - Pendahuluan — Latar belakang, rumusan masalah, tujuan, dan batasan sistem CLI.
·	BAB II - Analisis & Perancangan — Kebutuhan sistem, struktur array, flowchart, dan pseudocode.
·	BAB III - Implementasi Program — Penjelasan kode untuk tiap konsep wajib Java dan alur fitur.
·	BAB IV - Pengujian & Pembahasan — Skenario uji normal vs input tidak valid (edge cases) beserta screenshot CLI.
·	BAB V - Kesimpulan — Ringkasan hasil pengembangan dan saran fitur lanjutan.
·	Lampiran — Source code lengkap .java dan tabel kontribusi anggota.

🚀 5. Cara Kompilasi & Menjalankan
Pastikan Java Development Kit (JDK) sudah terpasang di perangkat Anda.
# 1. Clone atau masuk ke folder proyek
cd sistem-pemesanan-restoran

# 2. Kompilasi source code Java ke folder out
mkdir -p out
javac -d out src/SistemPemesananRestoran.java

# 3. Jalankan aplikasi CLI
java -cp out SistemPemesananRestoran

📤 Panduan Push Proyek ke GitHub
git init
git add .
git commit -m "docs: perbarui README interaktif sistem pemesanan restoran"
git branch -M main
git remote add origin https://github.com/<USERNAME_GITHUB>/<NAMA_REPO>.git
git push -u origin main


✅ 6. Checklist Progress & Kesiapan Live Coding
Gunakan daftar periksa ini untuk memantau progres kelompok sebelum pengumpulan dan presentasi:
·	Kode Utama (SistemPemesananRestoran.java): Semua 10 fitur berjalan tanpa runtime error.
·	Validasi Input: Input huruf pada menu angka, stok kurang, atau angka negatif tertangani dengan baik.
·	Flowchart & Pseudocode: Tersedia untuk alur utama, transaksi pesanan, pencarian, dan pengurutan.
·	Video Demonstrasi: Durasi 3–5 menit menampilkan seluruh fitur dan skenario uji.
·	Kesiapan Live Coding Anggota:
o	Paham cara mengubah syarat & persentase diskon di percabangan if-else.
o	Paham cara membalik arah pengurutan (ascending\leftrightarrowdescending).
o	Paham cara menambah field/method baru atau memperbaiki bug perulangan.

Dibuat untuk Tugas Akhir Mata Kuliah Pengantar Pemrograman • Informatika Semester 1
