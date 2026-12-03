# Kesimpulan — PCA & Isomap/Clustering pada data µSR λ-(BETS)₂GaCl₄

**Data.** Spektrum asimetri muon A(t) (transverse field 150 G) pada 21 suhu (0.265–10 K). Satu suhu = satu sampel, satu titik waktu = satu fitur (165 fitur, t = 0.11–8 µs).

**1. PCA.**
- Pada A(t) mentah, PC1 hanya menjelaskan **27%** variansi (PC1–3 = 45%). Sebabnya spektrum didominasi osilasi cepat pada frekuensi Larmor (~2 MHz) dan perbedaan fase antar-run, sehingga pola suhu tertutup.
- Setelah spektrum didemodulasi dan hanya diambil envelope |A(t)| (menyisakan peluruhan/depolarisasi), **PC1 menjelaskan 73%** variansi (PC1–3 = 83%).
- Skor PC1 naik/turun monoton terhadap suhu (korelasi dengan T = 0.91) dan berkorelasi **−0.98** dengan σ hasil fitting fisika (file `fit1.dat`). Jadi PCA, tanpa tahu model fisikanya, menemukan sendiri besaran yang sama dengan hasil fit: laju depolarisasi σ(T), yang membesar di fase superkonduktor (T rendah) akibat distribusi medan vortex.
- Loading PC1 menunjukkan perbedaan terbesar antar-suhu ada pada amplitudo envelope di waktu menengah-akhir.

**2. Isomap + Clustering (pattern recognition).**
- Isomap pada envelope menyusun spektrum sebagai lintasan yang terurut suhu, dengan suhu rendah (≤ ~3 K) mengumpul rapat di satu sisi.
- K-Means (k dipilih dengan silhouette → k = 2, silhouette 0.62) dan hierarchical Ward memisahkan data menjadi dua kelompok tanpa memakai label suhu: **0.265–2.92 K** (11 spektrum) dan **3.43–10 K** (10 spektrum). Batas ini sejalan dengan σ(T) dari fit yang turun tajam di sekitar 3–4 K.

**3. Robustness & keterbatasan.**
- PC1(T) hampir identik untuk binning b3 dan b5; b1 lebih berisik (bin lebih sempit).
- Hanya 21 sampel, jadi Isomap/clustering bersifat eksploratif. Pemisahan dua klaster tidak otomatis berarti ada transisi fase tajam di ~3 K. Peluruhan σ tampak gradual dan masih menyisakan nilai tinggi sampai ~10 K, jadi interpretasi fisis (Tc, dsb.) perlu dikonfirmasi dengan fitting.
- Hasil PCA pada data mentah buruk karena fase dan osilasi cepat. Pilihan preprocessing (demodulasi) lebih menentukan daripada pilihan algoritmanya.
