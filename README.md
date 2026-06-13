# Eksperimen Operasi Dasar pada Sinyal dan Citra

* **Nama:** Aliya Rathina Muhammad
* **NIM:** 452024618074
* **Program Studi:** Teknik Informatika
* **Semester:** 5

## Deskripsi Singkat Project
Project ini merupakan implementasi eksperimen berbasis Python untuk menerapkan operasi-operasi dasar pada sinyal 1 Dimensi (1D) berupa sinyal diskrit terhadap waktu, dan sinyal 2 Dimensi (2D) berupa citra digital (*grayscale*) terhadap koordinat spasial. 

Tujuan utama dari eksperimen ini adalah untuk mengamati dan menganalisis secara objektif efek fisis dari operasi penjumlahan, penggeseran (*shifting*), dan perkalian skalar (*amplification*). Lebih jauh lagi, project ini memvalidasi Prinsip Superposisi melalui pengujian sifat homogenitas dan additivitas guna menentukan linieritas suatu sistem pengolahan sinyal digital, serta mengkaji relevansi penerapannya pada studi kasus nyata di industri.

## Library yang Digunakan
Project ini dibangun menggunakan bahasa pemrograman Python 3 dengan beberapa library standar pengolahan sinyal dan citra sebagai berikut:
* **NumPy (`np`):** Digunakan untuk pemodelan array, manipulasi matriks citra 2D, pembatasan nilai (*clipping*), serta komputasi numerik uji sistem linier.
* **OpenCV (`cv2`):** Digunakan untuk membaca file gambar digital, konversi ke format *grayscale*, penanganan operasi aritmetika citra, dan transformasi translasi spasial.
* **Matplotlib (`plt`):** Digunakan untuk visualisasi grafik sinyal diskrit (*stem plot*), menampilkan gambar hasil manipulasi, serta memplot grafik histogram sebaran piksel.
* **OS:** Library bawaan Python untuk verifikasi keberadaan jalur file (*path checking*) pada direktori lokal.

## Cara Menjalankan Notebook

Untuk menjalankan eksperimen ini di perangkat lokal Anda menggunakan VS Code, ikuti langkah-langkah berikut:

- Persiapan Folder: Pastikan Anda memiliki satu file gambar berformat JPG di dalam folder images/ dan beri nama file tersebut gambar1.jpg.

- Buka Project: Buka folder utama OPERASI_SINYAL_CITRA/ melalui aplikasi VS Code.

- Install Ekstensi: Pastikan ekstensi Jupyter dan Python sudah terinstal di VS Code Anda.

- Buka File: Masuk ke folder notebook/ lalu buka file operasi_sinyal_citra.ipynb.

- Pilih Kernel: Klik tombol Select Kernel di pojok kanan atas editor VS Code, lalu pilih environment Python lokal Anda.

- Eksekusi Kode: Jalankan setiap sel kode secara berurutan mulai dari Cell 1 (Import Library) hingga Cell 9 (Amplifikasi Citra & Uji Sistem Linier) dengan menekan tombol Run atau kombinasi tombol Shift + Enter.

## Struktur Folder Project
Project ini disusun secara terstruktur dengan direktori sebagai berikut:
```text
OPERASI-DASAR-SINYAL-CITRA/
│
├── images/
│   └── unida.png            # File citra original (input uji coba)
│
├── notebook/
│   └── operasi_sinyal_citra.ipynb  # File Jupyter Notebook utama (9 Cells)
│
├── report/
│   └── laporan.pdf            # Laporan resmi hasil eksperimen (Maks 8 hal)
│
└── README.md                  # Dokumentasi panduan project (File ini)
```

## Ringkasan Hasil Eksperimen

**Operasi Sinyal 1D:**

* **Penjumlahan:** Sinyal gabungan mengalami pergeseran level kesetimbangan DC ke atas sebesar +1 satuan mengikuti bentuk tangga sinyal unit step pada rentang indeks $n \ge 5$, tanpa merusak struktur frekuensi sinusoidal asli.
* **Penggeseran:** Parameter $k$ bernilai positif ($k=4$) menghasilkan pergeseran ke arah kanan yang bertindak sebagai efek penundaan waktu (Delay). Parameter $k$ bernilai negatif ($k=-3$) menghasilkan pergeseran ke arah kiri yang bertindak sebagai percepatan waktu (Advance).
* **Amplifikasi:** Perkalian $\alpha > 1$ memperbesar amplitudo (Gain/Volume naik), $0 < \alpha < 1$ memperkecil amplitudo (Atenuasi/Redup), dan $\alpha = -1$ membalikkan posisi gelombang sebesar $180^\circ$ (Inversi Fase).
**Operasi Citra 2D:**

* **Penjumlahan:** Penjumlahan dua matriks dengan resolusi yang sama menghasilkan citra yang lebih terang. Penggunaan metode clipping (cv2.add) memotong paksa nilai intensitas yang melebihi 255 menjadi mentok di angka 255 (memutih polos/saturasi visual).
* **Penggeseran:** Translasi spasial memindahkan posisi objek gambar secara linear ke arah bawah atau kanan, di mana area koordinat yang ditinggalkan otomatis diisi oleh nilai 0 (warna hitam polos).
* **Amplifikasi:** Pengalian skalar mengubah tingkat kecerahan dan kontras citra secara linear. Hal ini divalidasi oleh grafik histogram, di mana $\alpha = 2$ menggeser sebaran warna dominan ke arah kanan (putih/terang) dan $\alpha = 0.5$ menggeser sebaran warna ke arah kiri (hitam/gelap).

**Uji Sistem Linier:**

* Sistem $T_1(x) = 2x$ dinyatakan LINIER karena berhasil meloloskan nilai True pada uji homogenitas dan additivitas.Sistem $T_2(x) = x^2$ dinyatakan NON-LINIER karena menghasilkan nilai False pada kedua parameter pengujian akibat munculnya suku distorsi aljabar $+2x_1x_2$ yang merubah bentuk asli sinyal.

## Kesimpulan Singkat

    Eksperimen ini membuktikan bahwa operasi penjumlahan, penggeseran, dan amplifikasi merupakan blok bangunan matematis paling mendasar dalam Pengolahan Sinyal Digital, baik pada domain waktu 1D maupun spasial 2D.

    Operasi dasar tersebut memegang peranan krusial dalam membentuk algoritma pemrosesan yang lebih kompleks di industri nyata, seperti penggabungan instrumen lagu (audio mixing), augmentasi variasi posisi data citra untuk pelatihan kecerdasan buatan, serta penyaringan gangguan (filtering). Melalui pengujian superposisi, disimpulkan bahwa sistem baru dapat dinyatakan linier apabila sistem tersebut mampu memproses variasi kombinasi input secara proporsional dan dapat diprediksi tanpa melahirkan komponen distorsi frekuensi baru yang merusak keaslian informasi data awal.

