# Dashboard Analisis Reservasi & Performa Pemesanan (Dashboard Train)

## Ringkasan
Membangun dasbor analitik interaktif untuk memantau performa pemesanan, tingkat pembatalan, tren kedatangan bulanan, preferensi tipe kamar dan paket makanan, serta distribusi segmen pasar pada data reservasi (`train.csv`). Proyek ini bertujuan membantu manajemen menekan risiko pembatalan dan mengoptimalkan strategi operasional maupun pemasaran.

## Problem Statement
Tingginya angka pembatalan reservasi dapat menggerus potensi okupansi dan pendapatan, sementara ketergantungan pada saluran pemesanan tertentu serta fluktuasi jumlah tamu antarperiode perlu dipantau secara berkala. Analisis diperlukan untuk memetakan pola pemesanan tamu, mengidentifikasi anomali penurunan jumlah pelanggan di akhir periode, serta merumuskan strategi pengelolaan kamar, paket makanan, dan kanal distribusi yang lebih terarah[cite: 223, 224, 225, 226, 227, 229].

## Data Exploration
* **Sumber Data:** Dataset `train.csv` (diambil dari Google Drive)[cite: 210].
* **Ukuran Dataset:** 83.293 baris × 33 kolom[cite: 211].
* **Tipe Data Awal:** 12 kolom string (`str`), 17 kolom integer (`int64`), dan 4 kolom float (`float64`)[cite: 211].
* **Kolom Utama:** Meliputi `hotel`, `is_canceled`, `lead_time`, `arrival_date_year`, `arrival_date_month`, `adults`, `children`, `babies`, `meal`, `country`, `market_segment`, `distribution_channel`, `reserved_room_type`, `assigned_room_type`, `adr`, `reservation_status`, dan `reservation_status_date`[cite: 212, 213, 214].

## Data Preparation & Cleaning
* **Missing Value:** Terdeteksi nilai kosong pada beberapa kolom dengan latar belakang berbeda—seperti `company` (94,32%) dan `agent` (13,69%) akibat pemesanan tanpa perantara agen/perusahaan, serta `country` (0,42%) dan `children` (3 baris / 0,0036%)[cite: 216, 217]. Penanganan dilakukan dengan mempertahankan jumlah baris dan menyesuaikan strategi pada analisis lanjutan[cite: 217, 222].
* **Duplikasi:** Hasil pemeriksaan menunjukkan **tidak ada baris data yang terduplikasi (0,00%)**[cite: 218].
* **Inkonsistensi Format:** Ditemukan spasi berlebih di akhir nama pada 4 jenis hotel (5.240 baris) serta perbedaan kode negara `'CN'` (896 baris) dan `'CHN'` (719 baris) yang bersifat minor dan perlu diseragamkan, sementara label `'Undefined'` dan perbedaan huruf tipe kamar merupakan bagian dari struktur data[cite: 215].
* **Outlier (IQR):** Identifikasi menggunakan metode IQR menemukan variasi nilai ekstrem pada beberapa kolom (seperti `adults`, `adr`, dan `lead_time`), yang dinilai wajar sesuai karakteristik bisnis perhotelan sebelum diputuskan perlakuannya[cite: 219].
* **Konversi Tipe Data:** Mengubah kolom `reservation_status_date` ke format `datetime64` menggunakan `pd.to_datetime()`[cite: 220].

## Visualization & Dashboard Insights
* **KPI Utama & Pembatalan:** Dari 83.293 pesanan dengan total 163.763 tamu (rata-rata 1,97 tamu/pesanan), tercatat **30.777 pembatalan (36,95%)**[cite: 223]. Komposisi tamu didominasi penumpang dewasa sebanyak 154.464 orang (94,32%), diikuti anak-anak 8.630 orang (5,27%) dan balita 669 orang (0,41%)[cite: 223].
* **Tren Bulanan & Anomali:** Setelah bergerak stabil di kisaran 2.177–3.754 pelanggan sepanjang 2018 hingga awal 2019, jumlah pelanggan turun tajam sebesar **89,30%** (berkurang 3.145 pelanggan) dari Mei 2019 (3.522 pelanggan) ke September 2019 (377 pelanggan)[cite: 224].
* **Tipe Ruangan (`Reserved Room Type`):** Pemesanan sangat terkonsentrasi pada tipe **A** sebanyak 60.062 pelanggan (72,11%), diikuti tipe **D** (13.323 / 16,00%) dan tipe **E** (4.566 / 5,48%); ketiganya menyerap 93,59% total reservasi, sedangkan tipe L dan P masing-masing hanya 3 dan 10 pelanggan[cite: 225].
* **Tipe Makanan (`Meal`):** Preferensi utama berada pada **BB (*Bed & Breakfast*)** dengan 64.424 pelanggan (77,35%), disusul **HB (*Half Board*)** sebanyak 10.098 (12,12%) dan **SC (*Self Catering*)** sebanyak 7.401 (8,89%), sementara *Undefined* (828) dan *FB* (542) bervolume kecil[cite: 226].
* **Segmen Pasar (`Market Segment`):** Akuisisi terbesar berasal dari **Online TA** (39.445 pelanggan / 47,36%), **Offline TA/TO** (16.922 / 20,32%), dan **Groups** (13.791 / 16,56%) yang menyumbang 84,23% total pemesanan, sementara *Direct* menyumbang 8.742 pelanggan (10,50%)[cite: 227].

## Conclusion
* Tingkat pembatalan sebesar 36,95% serta penurunan drastis dari Mei 2019 ke September 2019 menjadi perhatian utama yang perlu ditelusuri apakah dipengaruhi kelengkapan pencatatan data atau dinamika performa[cite: 223, 224, 229].
* Permintaan sangat terpusat pada kamar tipe A, D, dan E, paket makanan BB, serta kanal Online TA, Offline TA/TO, dan Groups[cite: 225, 226, 227].

## Recommendation
* **Audit Data & Evaluasi Pembatalan:** Segera audit kelengkapan pencatatan data pada periode akhir (khususnya September 2019) serta tinjau kebijakan deposit, *lead time*, dan kanal pemesanan untuk menekan angka pembatalan[cite: 223, 229].
* **Fokus Tipe Kamar & Paket Makanan:** Prioritaskan kesiapan stok dan layanan pada tipe kamar utama (A, D, dan E), evaluasi penawaran kamar bervolume sangat kecil (L dan P), pertahankan kualitas layanan BB sembari mengkaji *bundling* HB/SC, serta rapikan kategori *Undefined*[cite: 225, 226, 229].
* **Keseimbangan Kanal Pemesanan:** Pertahankan kerja sama strategis dengan *Online TA*, *Offline TA/TO*, dan *Groups*, sekaligus dorong pertumbuhan pemesanan *Direct* agar ketergantungan pada pihak ketiga lebih seimbang[cite: 227, 229].

## Tools yang Digunakan
Tableau / Dashboard Interaktif · Python (Pandas, IQR, Data Cleaning) · Exploratory Data Analysis (EDA)[cite: 211, 219, 220, 228]

---
*Bagian dari Portofolio Graphic Design & Data Analytics Career Accelerator — Tempat Belajar (2026)*[cite: 196]  
*Disusun oleh: Raka Dewa Dipa Mahesa Arsandy*[cite: 195]
