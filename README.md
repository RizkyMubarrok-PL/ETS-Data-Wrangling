📊 Employee Data Wrangling Pipeline
Proyek ini adalah sistem otomatis berbasis Python untuk membersihkan, menstandarisasi, dan mentransformasi data mentah karyawan dari format CSV menjadi data yang siap dianalisis. Menggunakan pola Method Chaining untuk alur kerja yang bersih dan terbaca.

🚀 Fitur Utama Pipeline
Pipeline ini melakukan serangkaian pemrosesan data secara otomatis:

Pembersihan Data: Menangani nilai kosong (missing values) pada kolom krusial, normalisasi format tanggal, dan pembersihan spasi.

Ekstraksi Nama: Secara otomatis memisahkan gelar akademik (seperti Dr., M.Sc.) dari nama asli.

Transformasi Nama: Memecah nama menjadi kolom first_name, middle_name, dan last_name.

Standarisasi ID: Mengonversi berbagai format ID karyawan menjadi standar baku EMP-XXXX.

Mapping Departemen: Menyatukan berbagai variasi penulisan departemen ke dalam kategori yang konsisten (Technology, Marketing, dll).

Validasi Akhir: Memberikan laporan kualitas data sebelum proses ekspor dilakukan.

🛠️ Instalasi
Pastikan Anda telah menginstal Python (versi 3.8 ke atas). Kemudian, instal dependensi yang diperlukan menggunakan pip:

Bash
pip install pandas numpy seaborn matplotlib
💻 Cara Menjalankan Kode
Simpan file ETS_documented.py di direktori kerja Anda.

Jalankan skrip melalui terminal atau command prompt:

Bash
python ETS_documented.py
Masukkan File Path dataset saat diminta (misalnya URL raw GitHub atau path lokal).

Masukkan Nama File Tujuan untuk menyimpan hasil pembersihan.

Contoh Alur Kerja di Kode:
Python
from ETS_documented import DataWranglingPipeline

# Inisialisasi
pipeline = DataWranglingPipeline("path/to/employee_data.csv")

# Menjalankan seluruh proses secara berantai
pipeline.load_data() \
        .clean_data() \
        .transform_data() \
        .reconstruct_dataframe() \
        .validate_data() \
        .export_data("HASIL_CLEANING")
📂 Struktur Output
Setelah pipeline selesai dijalankan, sistem akan menghasilkan dua jenis file:

.csv: Untuk penggunaan di Excel atau kebutuhan pengolahan data tabular lainnya.

.json: Untuk integrasi dengan aplikasi web atau sistem berbasis NoSQL.

📐 Penjelasan Logika Imputasi
Untuk menjaga integritas data tanpa membuang banyak baris, pipeline menggunakan logika statistik berikut untuk mengisi data yang kosong:

Salary: Menggunakan Median (tahan terhadap pengaruh nilai gaji ekstrem/CEO).

Performance Score: Menggunakan Mean (rata-rata) karena distribusinya cenderung normal.

Department & Manager Status: Menggunakan Modus (nilai yang paling sering muncul).

📝 Catatan Tambahan
Keamanan ID: Jika ID karyawan tidak dapat ditemukan sama sekali (tidak mengandung angka), sistem akan mengosongkannya untuk divalidasi manual di kemudian hari.

Penanganan Nama: Sistem menggunakan pemisah spasi untuk menentukan komponen nama. Nama dengan satu kata akan masuk ke first_name, sedangkan kata di antara nama depan dan belakang akan digabung ke middle_name.

Kontributor: Rizky Mubarrok | Mata Kuliah: Data Wrangling (ETS)