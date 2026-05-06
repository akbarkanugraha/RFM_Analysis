# AI² Mart Customer Behavior Analysis (2016)
## RFM Segmentation & CV-Based Purchasing Behavior

Analisis ini bertujuan untuk memahami pola pembelian pelanggan di **AI² Mart Jakarta** selama tahun 2016. Proyek ini menggabungkan dua metode analisis perilaku: **Analisis RFM** untuk segmentasi nilai pelanggan dan **Coefficient of Variance (CV)** untuk melihat konsistensi pembelian.

---

## Konteks Bisnis
Dataset ini mencakup seluruh transaksi pelanggan AI² Mart pada tahun 2016. Perusahaan ingin meningkatkan efektivitas strategi pemasaran dengan beralih dari pendekatan general ke strategi yang lebih tertarget berdasarkan perilaku nyata pelanggan.

### Pemangku Kepentingan:
* **Tim Manajemen**: Pengambil keputusan strategis.
* **Tim Bisnis & Pemasaran**: Perancang kampanye retensi dan promosi pelanggan.

---

## Tujuan Proyek
1.  Melakukan segmentasi pelanggan berdasarkan perilaku transaksi menggunakan **RFM Analysis**.
2.  Memahami konsistensi pembelian pelanggan menggunakan **Coefficient of Variance (CV)**.
3.  Menggabungkan kedua pendekatan untuk mengungkap "Kepribadian Pelanggan".
4.  Memberikan rekomendasi strategi pemasaran yang dapat ditindaklanjuti untuk setiap segmen.

---

## 🛠️ Metodologi Analisis

### 1. Analisis RFM
Segmentasi dilakukan berdasarkan tiga metrik utama:
* **Recency (R)**: Seberapa baru pelanggan melakukan pembelian terakhir.
* **Frequency (F)**: Seberapa sering pelanggan berbelanja.
* **Monetary (M)**: Total uang yang dibelanjakan pelanggan.

Pelanggan dibagi ke dalam **11 segmen**, mulai dari *Champions* (pelanggan terbaik) hingga *Lost* (pelanggan yang sudah lama tidak aktif).

### 2. Variabilitas Perilaku (CV)
Menggunakan *Coefficient of Variance* untuk mengelompokkan pelanggan ke dalam 3 kategori konsistensi:
* **Stable**: Pembelian rutin dan konsisten.
* **Normal**: Pembelian dengan pola yang wajar.
* **Impulsive**: Pembelian yang tidak teratur atau mendadak.

### 3. Kerangka Analisis
`RFM Analysis → Segmentasi → Variabilitas (CV) → Kepribadian Pelanggan → Strategi Kampanye`

---

## Gambaran Dataset
Dataset terdiri dari 131.706 baris transaksi dengan kolom utama:
* `Customer_ID`: Identitas unik pelanggan.
* `Date`: Tanggal transaksi.
* `Transaction_ID`: Identitas unik transaksi.
* `SKU_Category` & `SKU`: Kode produk.
* `Quantity`: Jumlah unit yang dibeli.
* `Sales_Amount`: Nilai total penjualan per item.

---

## Teknologi yang Digunakan
* **Python** (Pandas, NumPy)
* **Visualisasi**: Seaborn, Matplotlib
* **Jupyter Notebook**

---
