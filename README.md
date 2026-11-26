# Bivariate Spending Analysis

Project ini melakukan analisis bivariat terhadap data pengeluaran rumah tangga pada empat kategori, yaitu `housing`, `food`, `goods`, dan `service`. Analisis juga melihat pola pengeluaran berdasarkan `gender` menggunakan korelasi dan beberapa visualisasi.

## Tujuan

- Melihat hubungan antar kategori pengeluaran rumah tangga.
- Menampilkan kekuatan dan arah hubungan antarvariabel numerik.
- Membandingkan pola pengeluaran berdasarkan gender.
- Memahami distribusi dan pola keseluruhan data melalui visualisasi.

## Dataset

Notebook membaca dataset Excel bernama `Bivariate analysis dataset.xlsx`.

Dataset memiliki lima kolom:

| Kolom | Keterangan |
|---|---|
| `housing` | Pengeluaran untuk kebutuhan tempat tinggal |
| `food` | Pengeluaran untuk makanan |
| `goods` | Pengeluaran untuk barang |
| `service` | Pengeluaran untuk layanan/jasa |
| `gender` | Kategori gender (male/female) |

Berdasarkan informasi dataset yang tampil pada notebook, data berisi **40 baris**. Satuan nilai pengeluaran tidak dijelaskan di dalam notebook.

## Tools dan Library

- Python
- pandas
- seaborn
- matplotlib

## Tahapan Analisis

### 1. Import Library dan Membaca Data

Mengimpor pandas, seaborn, dan matplotlib, kemudian membaca file Excel menggunakan `pd.read_excel()`. Notebook menampilkan lima baris pertama dengan `df.head()`.

### 2. Korelasi Antar Variabel

Menghitung korelasi antar kolom numerik menggunakan:

```python
corr = df.corr(numeric_only=True)
```

Hasil matriks korelasi:

| Variabel | Housing | Food | Goods | Service |
|---|---:|---:|---:|---:|
| Housing | 1.000 | 0.424 | 0.721 | 0.849 |
| Food | 0.424 | 1.000 | 0.186 | 0.492 |
| Goods | 0.721 | 0.186 | 1.000 | 0.878 |
| Service | 0.849 | 0.492 | 0.878 | 1.000 |

Seluruh pasangan variabel memiliki korelasi positif. Hubungan paling kuat di antara pasangan variabel yang berbeda adalah `goods` dengan `service` (0.878), sedangkan yang paling lemah adalah `food` dengan `goods` (0.186).

### 3. Heatmap Korelasi

Menggunakan heatmap seaborn untuk menampilkan nilai korelasi dalam bentuk visual. Visualisasi ini membantu melihat arah dan kekuatan hubungan antar kategori pengeluaran.

### 4. Scatter Plot Housing dan Food berdasarkan Gender

Membuat scatter plot dengan:
- Sumbu X: `housing`
- Sumbu Y: `food`
- Warna kelompok: `gender`

Catatan pada notebook menyebutkan adanya kecenderungan hubungan positif antara pengeluaran housing dan food. Pola laki-laki dan perempuan terlihat relatif mirip, meskipun terdapat variasi antarindividu.

### 5. Boxplot Housing berdasarkan Gender

Menggunakan boxplot untuk membandingkan distribusi pengeluaran `housing` pada kelompok laki-laki dan perempuan. Interpretasi pada notebook menyatakan bahwa tidak terlihat perbedaan yang sangat signifikan, tetapi tetap terdapat variasi pengeluaran di masing-masing kelompok.

### 6. Pairplot

Membuat pairplot dengan `gender` sebagai pembeda warna untuk melihat pola hubungan antar seluruh variabel pengeluaran. Hasil yang dijelaskan pada notebook menunjukkan beberapa kecenderungan hubungan positif dan pola antara laki-laki dan perempuan yang relatif serupa.

## Kesimpulan

Berdasarkan korelasi dan visualisasi yang dilakukan, empat kategori pengeluaran rumah tangga (`housing`, `food`, `goods`, dan `service`) menunjukkan kecenderungan hubungan positif. Individu dengan pengeluaran tinggi pada satu kategori cenderung memiliki pengeluaran tinggi pada kategori lainnya.

Pola pengeluaran antara laki-laki dan perempuan tidak menunjukkan perbedaan yang sangat mencolok pada visualisasi yang dibuat, walaupun terdapat variasi nilai pada masing-masing kelompok.

## Cara Menjalankan

1. Buka notebook `bivariate-spending-analysis.ipynb` melalui Google Colab atau Jupyter Notebook.
2. Pastikan file `Bivariate analysis dataset.xlsx` tersedia di lokasi yang dapat diakses notebook.
3. Jalankan cell secara berurutan dari bagian import library.
4. Periksa hasil matriks korelasi, heatmap, scatter plot, boxplot, dan pairplot.

## Struktur Proyek

```text
bivariate-spending-analysis/
├── bivariate-spending-analysis.ipynb
└── Bivariate analysis dataset.xlsx
```

> **Catatan:** File dataset Excel dibutuhkan untuk menjalankan notebook, tetapi tidak termasuk dalam file notebook yang diperiksa. Interpretasi hasil di README ini mengikuti output dan kesimpulan yang tertulis pada notebook.
