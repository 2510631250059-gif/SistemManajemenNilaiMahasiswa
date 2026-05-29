SISTEM MANAJEMEN NILAI MAHASISWA
Deskripsi Program
Program ini merupakan aplikasi berbasis Java Console untuk mengelola data nilai mahasiswa menggunakan struktur data Array of Objects (Array of Records).

Program mendukung fitur CRUD, Searching, Sorting, Statistik, Soft Delete, Restore Data, serta Penyimpanan dan Pembacaan data menggunakan file teks.

============================================================ Fitur Program
Tambah Data Mahasiswa
Tampilkan Semua Data
Edit Data Mahasiswa
Hapus Data (Soft Delete)
Cari Data berdasarkan Nama (Linear Search)
Urutkan Data berdasarkan NIM (Bubble Sort)
Cari Data berdasarkan NIM (Binary Search)
Urutkan Data berdasarkan Nama (Selection Sort)
Cari Data berdasarkan Kategori/Jurusan
Statistik Data
Tampilkan Data Terhapus
Restore Data
Simpan dan Load Data dari File TXT
============================================================ Struktur Data
Class Mahasiswa memiliki atribut:

nim
nama
kategori
nilaiTugas
nilaiUTS
nilaiUAS
nilaiAkhir
grade
aktif
Data mahasiswa disimpan dalam: Mahasiswa[] data = new Mahasiswa[100];

============================================================ Algoritma yang Digunakan
Linear Search Digunakan untuk:

pencarian nama
pencarian kategori
Binary Search Digunakan untuk:

pencarian NIM Syarat:
data harus diurutkan terlebih dahulu
Bubble Sort Digunakan untuk:

mengurutkan data berdasarkan NIM
Selection Sort Digunakan untuk:

mengurutkan data berdasarkan Nama
============================================================ Cara Menjalankan Program
Pastikan Java sudah terinstall.

Compile program: javac SistemManajemenNilaiMahasiswa.java

Jalankan program: java SistemManajemenNilaiMahasiswa

============================================================

File yang Digunakan
SistemManajemenNilaiMahasiswa.java Source code utama program

data_mahasiswa.txt File penyimpanan data mahasiswa

README.txt Penjelasan program dan instruksi penggunaan

============================================================ Cara Kerja Penyimpanan Data
Program menggunakan file teks: data_mahasiswa.txt

Data akan otomatis disimpan ketika:

tambah data
edit data
hapus data
restore data
Saat program dijalankan:

program akan membaca file
jika file belum ada: program otomatis mengisi 30 data awal
============================================================ Konsep Soft Delete
Data yang dihapus tidak benar-benar hilang.

Program hanya mengubah status: aktif = false

Keuntungan:

data dapat direstore kembali
riwayat data tetap tersimpan
============================================================ Validasi Input
Program memiliki validasi:

input menu harus angka
nilai harus 0 - 100
input teks tidak boleh kosong
NIM tidak boleh duplikat
============================================================ Author
Nama Kelompok : Kelompok 2 Anggota :

Asfa Zikry Al Fathir
Fairuz Nailah Muazarah
Refaya Nindya Secondita
Github: https://github.com/2510631250026-ai/Sistem-Manajemen-Nilai-Mahasiswa/blob/main/SistemManajemenNilaiMahasiswa

============================================================ Terima Kasih
