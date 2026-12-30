# Beyond ROC-AUC | Deteksi Anomali HTTP dengan ECOD dan COPOD

Seberapa banyak anomali yang terdeteksi ketika jumlah peringatan hampir sama? Pada dua jam pengujian, **COPOD menemukan 4.189 dari 6.160 kejadian yang ditandai FortiWeb**, sedangkan ECOD menemukan 2.725. Pada ambang P90, COPOD mendeteksi **1.464 kejadian lebih banyak** dengan tambahan 36 peringatan secara keseluruhan.

Namun, COPOD hanya mendeteksi **100 dari 544 kejadian** dalam kategori *Signature Detection*. Proyek ini menelusuri perbedaan tersebut dengan membandingkan kemampuan kedua algoritma dalam mengurutkan skor anomali, menghasilkan peringatan, dan mendeteksi setiap kategori.

[Buka notebook penelitian](./core4_ecod_copod_V4_FINAL_revisi_paper.ipynb) · [Hasil evaluasi](#hasil-evaluasi) · [Cara menjalankan](#cara-menjalankan) · [Sertifikat presenter](#sertifikat-presenter)

## Data dan rancangan eksperimen

Diskominfo Kabupaten Banyumas menyediakan log lalu lintas HTTP dan log serangan dari Fortinet FortiWeb. Rekaman mencakup **296.186 permintaan HTTP** selama delapan jam pada 8 Oktober 2025. Pembagian data mengikuti urutan waktu agar kedua model dinilai pada lalu lintas yang muncul setelah periode acuan.

| Periode | Waktu (WIB) | Permintaan HTTP | Penggunaan |
|---|---|---:|---|
| W1–W3 | 00.00–06.00 | 221.858 | Menghitung median, distribusi fitur, dan ambang skor |
| W4 | 06.00–08.00 | 74.328 | Menguji kedua model dengan parameter yang sudah ditetapkan |

ECOD dan COPOD bekerja tanpa label saat mempelajari pola acuan. Notebook mengunci skor dan keputusan model sebelum membaca log serangan. Setelah itu, notebook mencocokkan catatan secara satu per satu berdasarkan waktu, alamat dan port, serta identitas permintaan HTTP.

Di W4, sebanyak **6.160 permintaan (8,29%)** memiliki pasangan dalam log serangan. Sebanyak **68.168** sisanya menjadi *negatif proksi*. Permintaan tanpa pasangan masih mungkin mengandung anomali yang luput dari FortiWeb atau proses pencocokan.

## Cara model menilai permintaan

Kedua algoritma menggunakan empat fitur struktural (*Core-4*) untuk mengukur seberapa jarang pola suatu permintaan muncul dalam data acuan.

| Fitur | Informasi yang diukur |
|---|---|
| `digit_count` | Jumlah digit dalam URL |
| `url_non_alphanumeric_ratio` | Proporsi karakter selain huruf dan angka dalam URL |
| `agent_digit_count` | Jumlah digit dalam header `User-Agent` |
| `agent_has_url` | Ada atau tidaknya `http://` atau `https://` dalam `User-Agent` |

**ECOD** menggunakan nilai yang lebih ekstrem dari kedua sisi distribusi tiap fitur. **COPOD** menggunakan rata-rata skor kedua sisi sebagai pembanding. Keduanya juga memperhitungkan kemencengan distribusi, lalu menjumlahkan kontribusi keempat fitur. Notebook memeriksa kesesuaian skor acuan dengan implementasi PyOD.

Eksperimen membandingkan tiga bentuk URL untuk melihat pengaruh praproses terhadap hasil deteksi.

- **R0** mempertahankan URL asli dan menjadi acuan hasil utama.
- **R1** melakukan *percent-decoding* satu kali.
- **R2** memisahkan komponen URL sebelum melakukan *decoding*, lalu merapikan garis miring berulang pada bagian *path*.

Setiap kombinasi model dan representasi URL memiliki tiga ambang, yaitu persentil ke-90, ke-95, dan ke-99 dari skor W1–W3. Model memberi peringatan jika skor permintaan **lebih besar** dari ambang. Proporsi peringatan pada W4 dapat berubah karena distribusi lalu lintas ikut berubah.

## Hasil evaluasi

### Kemampuan mengurutkan anomali

Tabel berikut merangkum hasil pada W4 menggunakan URL asli (R0). ROC-AUC dan PR-AUC dihitung dari seluruh skor sebelum memilih satu ambang keputusan.

| Algoritma | ROC-AUC | PR-AUC | Average precision |
|---|---:|---:|---:|
| ECOD | 0,87677 | 0,30170 | 0,30608 |
| **COPOD** | **0,91295** | **0,39478** | **0,40021** |

![Kurva precision-recall ECOD dan COPOD pada W4 dengan penanda P90, P95, dan P99](./assets/precision-recall.png)

Garis titik-titik horizontal menunjukkan proporsi positif acuan sebesar 8,29%. Pada data dengan sedikit kejadian positif, kurva ini membantu pembaca melihat berapa banyak peringatan yang cocok dengan log FortiWeb saat cakupan deteksi meningkat. Notebook menghitung PR-AUC dengan aturan trapesium dan melaporkan *average precision* secara terpisah.

### Dampak ambang terhadap jumlah peringatan

| Model | Ambang | Peringatan | Cocok dengan FortiWeb | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|---:|
| ECOD | P90 | 9.204 | 2.725 | 29,61% | 44,24% | 35,47% |
| COPOD | P90 | 9.240 | 4.189 | 45,34% | 68,00% | 54,40% |
| ECOD | P95 | 4.402 | 1.372 | 31,17% | 22,27% | 25,98% |
| COPOD | P95 | 4.421 | 1.684 | 38,09% | 27,34% | 31,83% |
| ECOD | P99 | 798 | 257 | 32,21% | 4,17% | 7,39% |
| COPOD | P99 | 808 | 311 | 38,49% | 5,05% | 8,93% |

Ketika ambang COPOD naik dari P90 ke P99, jumlah peringatan turun dari 9.240 menjadi 808. Pada saat yang sama, jumlah positif acuan yang terdeteksi turun dari 4.189 menjadi 311. Di antara tiga ambang yang diuji, P90 memberikan F1 tertinggi untuk kedua model.

### Mengapa hasil per kategori berbeda?

Sebanyak **5.611 dari 6.160** kejadian positif acuan di W4 termasuk *Known Bots Detection*. Karena kategori ini mencakup 91,09% dari seluruh positif acuan, keberhasilan mendeteksi bot sangat memengaruhi *recall* keseluruhan.

| Kategori FortiWeb | Jumlah di W4 | Recall ECOD pada P90 | Recall COPOD pada P90 |
|---|---:|---:|---:|
| Known Bots Detection | 5.611 | 47,16% | 72,87% |
| Signature Detection | 544 | 14,52% | 18,38% |
| Custom Access | 5 | 0,00% | 0,00% |

![Perbandingan recall mikro dan makro untuk ECOD dan COPOD pada tiga ambang](./assets/recall-micro-macro.png)

Pada P90, *recall* mikro COPOD mencapai **68,0%** jika seluruh kejadian positif dihitung bersama. Jika *Known Bots Detection* dan *Signature Detection* mendapat bobot yang sama, *recall* makro turun menjadi **45,6%**. Sebanyak **444 kejadian Signature Detection** masih terlewat. Sebagian permintaan dalam kategori tersebut memiliki pola URL dan `User-Agent` yang mirip dengan negatif proksi.

## Ketidakpastian dan batasan

Notebook menggunakan 1.000 pengambilan sampel ulang berpasangan berdasarkan kelompok IP sumber. Untuk R0, selisih PR-AUC antara COPOD dan ECOD sebesar **9,31 poin persentase**, dengan interval kepercayaan 95% sebesar **7,57–11,38 poin persentase**.

Peneliti juga meninjau metadata dari 400 negatif proksi yang dipilih secara berstrata untuk menilai ketidakpastian label. Tinjauan ini terbatas pada metadata yang tersedia dan melibatkan satu penilai manusia. Hasil penelitian menggambarkan satu rekaman delapan jam di satu lokasi. Pengujian pada periode dan lingkungan lain diperlukan untuk menilai apakah pola yang sama muncul kembali.

## Cara menjalankan

**Untuk membaca hasil**, buka [notebook beserta tabel dan grafik tersimpan](./core4_ecod_copod_V4_FINAL_revisi_paper.ipynb). Bagian 14 merangkum hasil kuantitatif dan bagian 14A menampilkan grafik penelitian.

**Untuk mengulang eksperimen**, gunakan salinan data asli yang boleh kamu akses. Tiga berkas berikut tidak disertakan dalam paket.

| Berkas | Lokasi dan fungsi |
|---|---|
| `log_all.xlsx` | Log HTTP di direktori kerja atau direktori yang ditunjuk oleh `HTTP_RESEARCH_DATA` |
| `log_serangan.xlsx` | Log FortiWeb di direktori yang sama dengan log HTTP |
| `proxy_negative_validation_sample.xlsx` | Lembar penilaian versi 2 di direktori kerja untuk memuat hasil tinjauan 400 sampel |

Notebook mencatat penggunaan Python 3.13.18. Dari direktori proyek, pasang dependensi dan buka JupyterLab.

```bash
python -m pip install jupyterlab numpy pandas scipy scikit-learn matplotlib openpyxl pyod nbformat pillow
python -m jupyterlab core4_ecod_copod_V4_FINAL_revisi_paper.ipynb
```

1. Cocokkan versi pustaka dengan tabel `Runtime` di awal notebook jika ingin mereplikasi keluaran persis. Notebook memeriksa identitas berkas asli, jumlah baris, dan hasil perhitungan.
2. Jalankan sel secara berurutan hingga bagian verifikasi notebook. Jika data berada di folder lain, tetapkan `HTTP_RESEARCH_DATA` sebelum menjalankan sel konfigurasi.
3. Simpan notebook yang sudah berisi keluaran. Pada sel *Saved notebook artifact configuration*, ubah `SAVED_NOTEBOOK_PATH` agar menunjuk ke berkas yang baru disimpan. Jalankan sel konfigurasi dan verifikasi dalam sesi yang sama. Lewati sel terakhir untuk Google Drive jika menggunakan Jupyter lokal.

## Sertifikat presenter

**Rafaldo Al Maqdis** mempresentasikan makalah *Beyond ROC-AUC: Evaluating ECOD and COPOD for HTTP Anomaly Detection* (Paper ID **1571382502**) pada **2026 3rd BTS-I2C**, 19 Desember 2026, di Universitas Muhammadiyah Jember.

[![Sertifikat presenter Rafaldo Al Maqdis pada konferensi BTS-I2C 2026](./assets/Sertifikat-Presenter-BTS-I2C-2026.png)](./assets/Sertifikat-Presenter-BTS-I2C-2026.pdf)

[Buka sertifikat presenter dalam format PDF](./assets/Sertifikat-Presenter-BTS-I2C-2026.pdf)
