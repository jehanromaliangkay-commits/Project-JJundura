# Project-JJundura

**JUDUL PROGRAM : PASSWORD TOOL**

**1. Pendahuluan**

Password Tool merupakan program berbasis Python yang digunakan untuk membantu pengguna memeriksa, membuat, dan memperkuat kata sandi (password). Program ini dijalankan melalui Command Line Interface (CLI) dengan menyediakan menu sederhana sehingga mudah digunakan.

Program ini bertujuan untuk membantu pengguna memahami tingkat kekuatan password serta menghasilkan password dengan kombinasi karakter yang lebih beragam.

**2. Fitur Utama**

Program Password Tool memiliki tiga fitur utama:

2.1 Cek Kekuatan Password

Fitur ini digunakan untuk memeriksa tingkat kekuatan password berdasarkan beberapa kriteria, yaitu:

- Panjang password minimal 8 karakter.
- Panjang password minimal 12 karakter.
- Memiliki huruf besar dan huruf kecil.
- Mengandung angka.
- Mengandung simbol khusus.

Hasil pemeriksaan akan dikategorikan menjadi Lemah, Sedang, atau Kuat.

2.2 Membuat Password

Fitur ini digunakan untuk menghasilkan password secara acak berdasarkan panjang yang dimasukkan pengguna. Password yang dihasilkan memiliki minimal 12 karakter dan mencakup huruf kecil, huruf besar, angka, serta simbol khusus.

2.3 Memperkuat Password
Fitur ini digunakan untuk memodifikasi password agar memiliki kombinasi karakter yang lebih beragam. Program dapat mengubah beberapa huruf menjadi angka atau simbol yang menyerupai huruf tersebut serta menambahkan karakter yang diperlukan.

Fitur ini digunakan untuk memodifikasi password agar memiliki kombinasi karakter yang lebih beragam. Program dapat mengubah beberapa huruf menjadi angka atau simbol yang menyerupai huruf tersebut serta menambahkan karakter yang diperlukan.

**3. Panduan Instalasi**

Untuk menjalankan program Password Tool, pengguna perlu mempersiapkan beberapa hal berikut:

1. Memiliki Python versi 3 atau lebih baru.
2. Mengunduh repository Password Tool dari GitHub.
3. Mengekstrak file ZIP jika repository diunduh dalam bentuk ZIP.
4. Membuka folder tempat file program disimpan.

Program ini menggunakan modul bawaan Python sehingga tidak memerlukan instalasi library tambahan.

**4. Panduan Menjalankan Program**

Program dapat dijalankan melalui Terminal atau Command Prompt.

4.1 Menjalankan Program

1. Buka Terminal atau Command Prompt.
2. Masuk ke folder tempat file program disimpan.
3. Jalankan perintah berikut:

python password_tool.py

Catatan: Sesuaikan "password_tool.py" dengan nama file Python yang terdapat di repository.

4.2 Menggunakan Menu Program

Setelah program dijalankan, pengguna akan melihat menu utama yang menyediakan empat pilihan:

1. Buat Password: Menghasilkan password secara acak berdasarkan panjang yang dimasukkan.
2. Cek Kekuatan Password: Memeriksa kekuatan password yang dimasukkan.
3. Perkuat Password: Memodifikasi password agar memiliki kombinasi karakter yang lebih beragam.
4. Keluar: Mengakhiri program.

4.3 Mengakhiri Program

Untuk mengakhiri program, pengguna dapat memilih menu nomor 4 (Keluar). Program kemudian akan menampilkan pesan perpisahan dan berhenti berjalan.
