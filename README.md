# Pengaruh Jumlah Anggota Keluarga dan Frekuensi Belanja Online terhadap Volume Sampah Plastik Rumah Tangga per Minggu

## 📌 Deskripsi Proyek

Proyek ini merupakan penelitian kuantitatif yang bertujuan untuk menganalisis pengaruh jumlah anggota keluarga dan frekuensi belanja online terhadap volume sampah plastik rumah tangga dalam satu minggu.

Permasalahan sampah plastik menjadi salah satu isu lingkungan yang semakin penting, terutama seiring meningkatnya aktivitas belanja online yang menghasilkan kemasan plastik sekali pakai. Selain itu, jumlah anggota keluarga juga berpotensi memengaruhi banyaknya sampah yang dihasilkan dari aktivitas konsumsi sehari-hari.

Dalam proyek ini, digunakan metode **Regresi Linear Berganda (Multiple Linear Regression)** untuk mengetahui pengaruh masing-masing variabel secara parsial maupun pengaruh keduanya secara simultan terhadap volume sampah plastik rumah tangga.

## 🎯 Tujuan Proyek

1. Menganalisis pengaruh jumlah anggota keluarga terhadap volume sampah plastik rumah tangga.
2. Menganalisis pengaruh frekuensi belanja online terhadap volume sampah plastik rumah tangga.
3. Mengetahui pengaruh kedua variabel secara simultan terhadap volume sampah plastik.
4. Membentuk model regresi linear berganda untuk menggambarkan hubungan antarvariabel.

## 📊 Dataset

Data yang digunakan merupakan **data primer** yang diperoleh melalui penyebaran kuesioner kepada responden mengenai karakteristik rumah tangga dan aktivitas belanja online.

Jumlah data yang digunakan sebanyak **35 responden** dengan teknik pengambilan sampel random sampling.

### Variabel Penelitian

| Variabel | Keterangan | Satuan |
|---|---|---|
| X1 | Jumlah anggota keluarga | Orang |
| X2 | Frekuensi menerima paket belanja online per minggu | Kali |
| Y | Volume sampah plastik rumah tangga per minggu | Kantong |

Variabel dependen (Y) merupakan jumlah kantong kresek sampah plastik yang dihasilkan rumah tangga dalam satu minggu.

## ⚙️ Metode dan Tahapan Analisis

Metode utama yang digunakan adalah Regresi Linear Berganda dengan estimasi Ordinary Least Squares (OLS).

Persamaan regresi yang digunakan:

**Y = a + b₁X₁ + b₂X₂ + e**

Keterangan:
- Y = Volume sampah plastik rumah tangga.
- X1 = Jumlah anggota keluarga.
- X2 = Frekuensi belanja online.
- a = Konstanta.
- b1 dan b2 = Koefisien regresi.
- e = Error atau galat.

### Tahapan Analisis

1. **Pengumpulan Data**  
   Mengumpulkan data melalui kuesioner yang diisi oleh 35 responden.

2. **Statistik Deskriptif**  
   Menghitung nilai rata-rata (mean), standar deviasi, minimum, dan maksimum.

3. **Uji Asumsi Klasik**
   - Uji normalitas menggunakan Q-Q Plot.
   - Uji multikolinearitas menggunakan Variance Inflation Factor (VIF).
   - Uji heteroskedastisitas menggunakan Breusch-Pagan Test.

4. **Analisis Regresi Linear Berganda**  
   Mengestimasi nilai konstanta dan koefisien regresi menggunakan metode OLS.

5. **Pengujian Hipotesis**
   - Uji t untuk mengetahui pengaruh masing-masing variabel secara parsial.
   - Uji F untuk mengetahui pengaruh variabel independen secara simultan.
   - Koefisien determinasi (R²) untuk mengetahui kemampuan model dalam menjelaskan variasi variabel dependen.

6. **Visualisasi Data**  
   Membuat grafik regresi X1 terhadap Y, X2 terhadap Y, serta visualisasi 3D hubungan X1, X2, dan Y.

## 🛠️ Tools dan Teknologi

Perangkat lunak yang digunakan dalam proyek ini:

- **Python** – Pengolahan data dan analisis statistika.
- **Google Colab / Jupyter Notebook** – Lingkungan untuk menjalankan kode Python.
- **Microsoft Excel** – Perhitungan dan validasi hasil regresi.
- **Matplotlib / Seaborn** – Visualisasi data dan grafik regresi.

## 📈 Hasil Analisis

Berdasarkan hasil analisis terhadap 35 responden, diperoleh model regresi linear berganda sebagai berikut:

**Y = 1,5117 + 0,3897X₁ + 0,2199X₂**

Interpretasi model:
- Konstanta sebesar 1,5117 menunjukkan nilai prediksi volume sampah plastik ketika X1 dan X2 bernilai nol.
- Koefisien X1 sebesar 0,3897 menunjukkan bahwa setiap penambahan satu anggota keluarga cenderung meningkatkan volume sampah plastik sebesar 0,3897 kantong, dengan variabel lainnya tetap.
- Koefisien X2 sebesar 0,2199 menunjukkan bahwa setiap penambahan satu kali penerimaan paket belanja online per minggu cenderung meningkatkan volume sampah plastik sebesar 0,2199 kantong, dengan variabel lainnya tetap.

### Hasil Pengujian Statistik

| Pengujian | Hasil | Interpretasi |
|---|---:|---|
| VIF X1 dan X2 | 1,080589 | Tidak terdapat multikolinearitas |
| Breusch-Pagan p-value | 0,911850 dan 0,918886 | Tidak terdapat indikasi heteroskedastisitas |
| Uji t X1 | 0,097 | Tidak signifikan secara parsial |
| Uji t X2 | 0,109 | Tidak signifikan secara parsial |
| Uji F (Significance F) | 0,0310 | Signifikan secara simultan |
| R Square | 0,1952 | Model menjelaskan 19,52% variasi Y |

### Kesimpulan Hasil

Berdasarkan hasil pengujian, jumlah anggota keluarga dan frekuensi belanja online secara bersama-sama memiliki pengaruh yang signifikan terhadap volume sampah plastik rumah tangga, dengan nilai Significance F sebesar 0,0310 atau lebih kecil dari 0,05.

Namun, secara parsial kedua variabel belum menunjukkan pengaruh yang signifikan pada taraf signifikansi 5%. Meskipun demikian, kedua variabel memiliki koefisien regresi positif yang menunjukkan kecenderungan peningkatan volume sampah plastik seiring bertambahnya jumlah anggota keluarga dan frekuensi penerimaan paket belanja online.

Nilai R Square sebesar 0,1952 menunjukkan bahwa model mampu menjelaskan 19,52% variasi volume sampah plastik, sedangkan sisanya dipengaruhi oleh faktor lain di luar model penelitian.

## 📂 Struktur Repository

```text
├── README.md
├── Analisis Software.ipynb
├── Formulir Survey
├── Laporan Proyek.pdf
└── Video Edukasi
```

Keterangan:
- `README.md` : Dokumentasi dan penjelasan proyek.
- `Analisis Software.ipynb` : Notebook yang berisi proses pengolahan data, pengujian asumsi klasik, analisis regresi, pengujian hipotesis, dan visualisasi.
- `Formulir Survey` : Instrumen pengumpulan data responden.
- `Laporan Proyek.pdf` : Laporan lengkap hasil penelitian.
- `Video Edukasi` : Video edukasi yang menjadi bagian dari luaran proyek.

## 👥 Anggota Kelompok

**Kelompok 11 – Statistika Inferensial**

1. Maria Agatha Metri Tetra jati (24031554189)
2. Nadia Zahra Yuvina (24031554192)
3. Frendy Zahril Ramadhani (24031554187)

**Program Studi S1 Sains Data**  
Fakultas Matematika dan Ilmu Pengetahuan Alam  
Universitas Negeri Surabaya

### Dosen Pengampu

- Dinda Galuh Gumita, M.Stat.
- Moh. Khoridatul Huda, S.Pd., M.Si., Ph.D.

## 💡 Saran Pengembangan

Untuk penelitian selanjutnya, disarankan menambah jumlah responden serta mempertimbangkan variabel lain yang berpotensi memengaruhi volume sampah plastik, seperti frekuensi pemesanan makanan, kebiasaan memilah sampah, dan tingkat pendapatan rumah tangga.

Selain itu, masyarakat diharapkan lebih bijak dalam melakukan belanja online dengan memilih kemasan ramah lingkungan (*eco-friendly packaging*) untuk mengurangi timbulan sampah plastik rumah tangga.

---

**© 2025 Kelompok 11 – Statistika Inferensial | S1 Sains Data, Universitas Negeri Surabaya**
