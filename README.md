# uas-machine-learning-241011402855
Tugas UAS Machine Learning

NAMA : DAVID PASKAH
NIM : 241011402855
KELAS : 05TPLM001

RINGKASAN HASIL

A  (K-Means Pelanggan Kedai Kopi)
StandardScaler diterapkan pada 120 data (Belanja dan Kunjungan) untuk menyetarakan skala sekitar 5 kali lipat, menghasilkan nilai optimal K = 4 dengan inertia 23.69 dan puncak silhouette score 0.6325 yang membagi pelanggan menjadi 4 segmen (Pasif/Kasual, Loyal Menengah, Sesekali Royal/Premium, dan Harian Hemat), di mana pemilihan model terbaik dari 10 percobaan efektif menghindari jebakan local minimum (terburuk 105.2483 pada rs=56), serta data baru P5 menjadi yang paling meragukan karena berada tepat di perbatasan Cluster 1 dan 2 (selisih jarak hanya 0.1689).

B (PCA + K-Means Smartphone)
reduksi dimensi dari 7 fitur (120 data) menggunakan 2 komponen utama mampu mempertahankan 78.95% variansi informasi (PC1 44.52% untuk performa/harga dan PC2 34.43% untuk fisik/daya), sangat mendekati batas 80% (3 komponen mencapai 85.81%), serta menghasilkan K = 4 optimal dengan silhouette score > 0.70 yang sangat konsisten dengan fitur asli (hanya 2 data berbeda pada pd.crosstab) dan berhasil memprediksi 4 smartphone baru tepat di pusat masing-masing cluster.

C (Q-Learning Labirin 7×9)
pelatihan selama 500 episode berhasil meningkatkan performa agen secara drastis dibanding baseline acak (goal 4.3%, reward -54.74) menjadi rata-rata reward 7.84 pada 50 episode terakhir (goal sempat mencapai 100% di episode 301–400), dengan jalur optimal 10 langkah yang memutar ke kanan menghindari lumpur (3,1) untuk meraih total reward 11; hasil eksperimen juga menunjukkan bahwa agen hanya menghindari lumpur saat penalti besar (-5 atau -10), alpha = 0.01 terlalu lambat konvergen (berbeda dengan 0.1 yang stabil dan 0.5 yang fluktuatif), serta epsilon_decay = 0.999 membuat eksplorasi terlalu lama sehingga menurunkan reward rata-rata selama pelatihan.
