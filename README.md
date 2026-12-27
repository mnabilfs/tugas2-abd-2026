# TaxiPulse Analytics — Dashboard Analitik Mobilitas, Prediksi Tarif & Deteksi Anomali NYC Yellow Taxi (Q1 2024)

Produk Data Interaktif untuk **Tugas 2** mata kuliah **Analisis Big Data** (S1 Teknik Informatika / Sistem Informasi, Universitas Muhammadiyah Malang).

---

## Informasi Proyek

| Parameter | Keterangan |
|-----------|------------|
| **Nama Kelompok** | **TaxiPulse Analytics** |
| **Dataset** | NYC TLC Yellow Taxi Trip Records + Taxi Zone Lookup (Q1 2024: Jan–Mar 2024) |
| **Skala Data** | **9.554.778 baris mentah** (~153 MB terkompresi Parquet) → **8.360.260 perjalanan bersih** |
| **Teknologi Utama** | DuckDB (out-of-core & `hf://`), Polars, Scikit-Learn, Plotly, Streamlit Community Cloud |
| **Repositori** | [mnabilfs/tugas2-abd-2026](https://github.com/mnabilfs/tugas2-abd-2026) |

---

## Anggota Kelompok dan Peran

Identitas lengkap tercantum di [`identitas.md`](identitas.md). Setiap anggota memegang satu peran sesuai wilayah kerja masing-masing:

| No | Nama Lengkap | NIM | Akun GitHub | Peran | Wilayah Kerja Utama |
|:--:|--------------|-----|-------------|-------|---------------------|
| 1 | **Aglifah Alfarabi Basri** | 202310370311255 | `@aglifahalfb` | **Data Backend** | `scripts/`, `src/`, `tests/`, `data/README.md`, dataset di HuggingFace Datasets |
| 2 | **Rikza Ahmad Nur Muhammad** | 202310370311265 | `@SaKaSe2` | **Aplikasi Frontend** | `app.py`, `pages/`, `.streamlit/config.toml` |
| 3 | **Muhammad Nabil Farras Sulthan** | 202310370311259 | `@mnabilfs` | **Repo & Deploy Maintainer** | `.github/`, `Dockerfile`, `.dockerignore`, `requirements.txt`, `docs/architecture.md`, `README.md`, Streamlit Community Cloud & rilis `v1.0` |

---

## Tautan Produk Data

- **Live Dashboard (Streamlit Community Cloud):** https://taxipulse-analytics.streamlit.app/
- **Dataset Olahan (HuggingFace Datasets):** https://huggingface.co/datasets/IniGipp/tugas2bigdata
- **Video Presentasi (3–4 Menit):** https://youtu.be/bSTGa5-XN2Y

---

## Arsitektur & Pipeline Data

Dokumen perancangan lengkap tersedia di [`docs/architecture.md`](docs/architecture.md) dan panduan dataset di [`data/README.md`](data/README.md).

```text
NYC TLC Parquet Q1 2024 (~153 MB, 9,55 juta baris)
        │
        ▼  scripts/unduh_data.py + src/pipeline.py (DuckDB out-of-core + Polars + Scikit-Learn)
        │  - Validasi waktu/durasi/jarak/tarif & deduplikasi -> 8,36 juta baris bersih
        │  - Agregasi ringan (harian, per jam, top rute) + deteksi anomali (IQR + IsolationForest)
        │  - Pelatihan & evaluasi model regresi Temporal Split (Jan–Feb latih -> Mar uji)
        ▼
HuggingFace Datasets: IniGipp/tugas2bigdata (Parquet publik)
        │
        ▼  hf://datasets/IniGipp/tugas2bigdata (DuckDB kueri berparameter `?` di src/queries.py)
        │
Streamlit Community Cloud (app.py + 5 halaman di pages/ dengan @st.cache_resource & @st.cache_data)
```

---

## Prasyarat dan Menjalankan Proyek Secara Lokal

### 1. Menjalankan Dashboard Langsung dengan Python
Secara default aplikasi membaca dataset olahan publik langsung dari `hf://datasets/IniGipp/tugas2bigdata` tanpa perlu mengunduh data mentah terlebih dahulu:

```bash
pip install -r requirements.txt
streamlit run app.py
```

Akses dashboard di browser melalui: `http://localhost:8501`.

### 2. Menjalankan Pipeline Data & Unit Test (Opsional / Reprodusibilitas Backend)
```bash
# 1. Unduh data mentah NYC Yellow Taxi Q1 2024 ke data/raw/
python scripts/unduh_data.py

# 2. Jalankan pipeline pembersihan out-of-core, agregasi, anomali, & model ML ke data/processed/
python -m src.pipeline

# 3. Jalankan pemeriksaan kompilasi, lint, dan unit test (sama dengan CI)
python -m compileall src app.py pages
ruff check src app.py pages --select=E9,F63,F7,F82 --output-format=full
python -m pytest -q
```

### 3. Menjalankan di Lingkungan Docker (Bukti Reprodusibilitas)
```bash
docker build -t bigdata-dashboard .
docker run --rm -p 8501:8501 bigdata-dashboard
```

Akses dashboard di `http://localhost:8501`.

---

## Deploy dan CI/CD

Langkah lengkap mengikuti [`docs/tutorial_deploy.md`](docs/tutorial_deploy.md):

- **CI Otomatis ([`.github/workflows/lint_check.yml`](.github/workflows/lint_check.yml)):** setiap push dan pull request menjalankan instalasi dependensi, `compileall`, `ruff check`, `pytest`, serta pemeriksaan keberadaan `docs/architecture.md`.
- **Proteksi Branch `main`:** wajib melalui Pull Request, minimal 1 approval review anggota lain, dan status check `validate` hijau.
- **Auto-Deploy:** setiap merge ke `main` memicu deploy ulang otomatis ke Streamlit Community Cloud (`https://taxipulse-analytics.streamlit.app`).
- **Keep-Alive Cron ([`.github/workflows/jaga_app_aktif.yml`](.github/workflows/jaga_app_aktif.yml)):** mengunjungi dashboard menggunakan Playwright headless Chromium (`.github/scripts/bangunkan_app.py`) setiap 6 jam melalui variabel `STREAMLIT_URL` agar aplikasi tidak tertidur.

---

## Struktur Folder Repositori

```text
.
├── .github/
│   ├── scripts/
│   │   └── bangunkan_app.py         # Membuka & membangunkan dashboard Streamlit (Playwright)
│   └── workflows/
│       ├── lint_check.yml           # CI GitHub Actions: compileall, ruff, pytest
│       └── jaga_app_aktif.yml       # Cron tiap 6 jam menjaga dashboard tetap aktif
├── .streamlit/
│   └── config.toml                  # Konfigurasi tema gelap editorial dashboard
├── data/
│   └── README.md                    # Dokumentasi sumber, unduhan, dan skema Parquet olahan
├── docs/
│   ├── architecture.md              # Dokumen Pitch & Arsitektur Data Product (Phase 1)
│   └── tutorial_deploy.md           # Panduan deploy & CI/CD
├── pages/
│   ├── 1_Ringkasan_Tren.py          # Halaman KPI, tren harian (MA 7 hari), & heatmap jam sibuk
│   ├── 2_Wilayah_Rute.py            # Halaman Top-N rute, perbandingan borough, & kuantil tarif
│   ├── 3_Anomali_ML.py              # Halaman audit anomali IQR/IForest & evaluasi model ML
│   ├── 4_Simulasi.py                # Halaman simulasi estimasi tarif, durasi, tip & anomali
│   ├── 5_Kualitas_Insight.py        # Halaman 6 narasi insight dinamis & funnel audit pipeline
│   └── ui_core.py                   # Caching DuckDB, CSS editorial, helper grafik & insight
├── scripts/
│   └── unduh_data.py                # Skrip idempoten pengunduh dataset NYC TLC Q1 2024
├── src/
│   ├── pipeline.py                  # Pipeline DuckDB/Polars, anomali, & pelatihan model ML
│   ├── queries.py                   # Modul kueri DuckDB berparameter (?) dari hf://
│   └── utils.py                     # Utilitas format angka dan pembacaan Parquet aman
├── tests/
│   └── test_queries.py              # Unit test otomatis untuk modul kueri (9 test)
├── .dockerignore                    # Mengecualikan data mentah & cache saat build Docker
├── .gitignore
├── app.py                           # Entrypoint multi-halaman & sidebar filter global
├── Dockerfile                       # Container lokal untuk reprodusibilitas Streamlit
├── identitas.md                     # Daftar nama, NIM, akun GitHub, dan peran tim
├── README.md                        # Laporan utama proyek tim
└── requirements.txt                 # Daftar pustaka Python (dipakai CI, Docker, & Streamlit Cloud)
```

---

## Insight Utama

Berikut temuan utama berbasis angka aktual dari 9 tabel Parquet olahan Q1 2024 di `hf://datasets/IniGipp/tugas2bigdata` yang juga disajikan interaktif pada dashboard:

1. **Efisiensi Pembersihan Skala Besar & Ringkasan Global (`Kualitas & Insight` — Funnel Audit Pipeline):**
   Dari **9.554.778 baris mentah** NYC Yellow Taxi Q1 2024, penyaringan out-of-core menyisakan **8.360.260 perjalanan valid (87,5%)** setelah membuang durasi tidak wajar (<1 atau >180 menit), jarak/tarif tidak valid, zona `Unknown`/`N/A`, serta duplikat. Total pendapatan Q1 2024 tercatat **USD 228,64 juta**, dengan rata-rata tarif **USD 18,33**, jarak **3,25 mil**, durasi **15,43 menit**, dan rasio tip **19,08%**.
2. **Pola Temporal & Kemacetan Jam Pulang Kerja (`Ringkasan & Tren` — Line Chart & Heatmap Jam Sibuk):**
   Permintaan perjalanan memuncak pada jam pulang kerja pertengahan pekan: **Kamis pukul 18.00** mencatat **103.920 perjalanan** dengan kecepatan rata-rata turun menjadi **9,34 mph**, diikuti **Rabu pukul 18.00** (**97.753 perjalanan**, **9,40 mph**) dan **Kamis pukul 17.00** (**95.811 perjalanan**, **8,77 mph**).
3. **Konsentrasi Spasial di Manhattan & Koridor Terpadat (`Wilayah & Rute` — Bar Chart & Kuantil Tarif):**
   **Manhattan** mendominasi mobilitas dengan **7.552.665 perjalanan (90,3%)**, disusul **Queens** (**735.363 perjalanan / 8,8%**) dan **Brooklyn** (**56.989 perjalanan**). Rute koridor tersibuk adalah **Upper East Side South → Upper East Side North** sebanyak **61.402 perjalanan** (rata-rata jarak **1,06 mil**, rata-rata tarif **USD 8,76**).
4. **Kesenjangan Rasio Tip Berdasarkan Metode Pembayaran (`Wilayah & Rute` — Perbandingan Borough & Pembayaran):**
   Pembayaran **Kartu Kredit** mencakup **7.032.721 perjalanan (84,1%)** dengan rata-rata tip **23,28%**, sedangkan **Tunai** (**1.231.707 perjalanan / 14,7%**) tercatat **0,00%** karena tip tunai tidak masuk ke pencatatan argo elektronik. Hal ini penting agar rasio tip global **19,08%** tidak disalahartikan sebagai perilaku seluruh penumpang.
5. **Sebaran Anomali Tarif, Kecepatan & Kemacetan (`Anomali & Model ML` — Bar Komposisi Anomali & Scatter IsolationForest):**
   Dari deteksi batas IQR pada seluruh 8,36 juta perjalanan bersih, **Queens** mencatat persentase anomali tertinggi sebesar **56,98%** (**419.010** dari **735.363** perjalanan, didominasi **414.987** perjalanan berkecepatan tinggi di koridor tol bandara JFK dan LaGuardia), sedangkan **Manhattan** menyumbang volume anomali absolut terbesar yaitu **556.413 kasus** (**7,37%**, terdiri dari **335.905** tarif/mil tinggi dan **9.715** kasus kemacetan ekstrem).
6. **Evaluasi Model Prediksi Tarif & Durasi pada Uji Temporal Maret 2024 (`Anomali & Model ML` — Tabel Evaluasi & Scatter Prediksi vs Aktual):**
   Model yang dilatih pada sampel Januari–Februari 2024 (**160.140 baris**) dan diuji pada bulan Maret 2024 (**35.537 baris**) menunjukkan bahwa **`HistGradientBoostingRegressor`** untuk **Tarif (USD)** meraih **RMSE USD 3,472**, **MAE USD 1,890**, **R² 0,9536**, dan **MAPE 16,60%**—menurunkan RMSE sebesar **21,2%** dibanding baseline **`Ridge Regression`** (**RMSE USD 4,406**, **MAE USD 2,690**, **R² 0,9253**, **MAPE 24,55%**). Untuk prediksi **Durasi (Menit)**, `HistGradientBoostingRegressor` mencapai **RMSE 5,594 menit**, **MAE 3,352 menit**, dan **R² 0,8152**.

---

## Etika Data dan UU PDP

Mengacu pada **UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP)**:

1. **Identifikasi Data Pribadi pada Dataset:**
   Dataset publik NYC TLC Yellow Taxi tidak mencantumkan data pribadi spesifik maupun umum secara langsung—tidak terdapat nama penumpang, nomor telepon, detail kartu pembayaran, identitas pengemudi/nomor lisensi kendaraan (*medallion*), maupun koordinat GPS titik presisi. Lokasi hanya dicatat dalam tingkat agregat **ID Zona TLC** (`PULocationID` dan `DOLocationID`).
2. **Potensi Risiko Privasi & Interpretasi dari Dashboard:**
   - **Risiko *re-identification* tidak langsung:** kombinasi stempel waktu hingga detik, titik zona spesifik, jumlah penumpang, dan tarif pada jam atau rute yang sangat sepi berpotensi dikaitkan dengan perjalanan individu tertentu jika seluruh baris mentah diekspos bebas.
   - **Risiko bias analisis:** pencatatan tip tunai sebesar `0%` berpotensi menimbulkan penilaian keliru terhadap perilaku penumpang atau pengemudi bila tidak dijelaskan keterbatasannya.
3. **Langkah Pelindungan yang Diterapkan Tim:**
   - **Pemisahan data mentah dan lapisan dashboard:** file `trips_cleaned.parquet` tidak dimuat langsung oleh aplikasi Streamlit; dashboard hanya melakukan kueri atas tabel **agregasi multi-dimensi** (`trips_daily_agg`, `trips_hourly_agg`, `trips_route_top`) sehingga tidak pernah menampilkan baris perjalanan individu beserta timestamp detailnya.
   - **Pembatasan & anonimisasi sampel analitik:** sampel `anomaly_samples.parquet` dan `model_predictions.parquet` dibatasi jumlahnya, tanpa ID vendor/kendaraan maupun tanggal lengkap, khusus untuk inspeksi visual distribusi anomali dan galat model.
   - **Transparansi keterbatasan:** keterbatasan pencatatan tip tunai dan cakupan periode Q1 2024 disampaikan terbuka pada dokumentasi dan narasi insight.

---

## Pernyataan Penggunaan AI (AI Disclosure Statement)

- **Apakah menggunakan AI (ChatGPT / Claude / GitHub Copilot / LLM lain)?** Ya
- **Alat yang digunakan:** Antigravity / Google Gemini dan asisten kode LLM dalam editor
- **Komponen yang dibantu AI:** perancangan skrip pipeline out-of-core DuckDB/Polars dan model `scikit-learn`, struktur kueri DuckDB berparameter (`?`) beserta unit test `pytest`, tata letak CSS serta komponen grafik multi-halaman Streamlit/Plotly, serta penyusunan dokumentasi arsitektur, panduan deploy, dan laporan `README.md`.
- **Komitmen Tim:** Seluruh anggota tim memahami sepenuhnya kode yang diserahkan, memverifikasi hasil angka dan pengujian secara langsung terhadap dataset aktual dan CI, serta bertanggung jawab penuh atas integritas serta fungsionalitas aplikasi saat evaluasi dan presentasi.
