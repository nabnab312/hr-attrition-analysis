
# HR Employee Attrition Analysis (MySQL)

Analisis faktor-faktor yang membuat karyawan keluar dari perusahaan, memakai SQL (MySQL) pada dataset IBM HR Analytics Employee Attrition.

**Tools:** MySQL 26.10 · MySQL Workbench
**Teknik SQL:** `CASE WHEN`, `GROUP BY` / `HAVING`, agregasi, window function (`AVG() OVER (PARTITION BY ...)`), CTE (`WITH`), `UNION ALL`, risk scoring berbasis aturan

---

## Latar Belakang

Perusahaan kehilangan **16,1% karyawannya** (237 dari 1.470 orang). Setiap karyawan yang keluar menimbulkan biaya rekrutmen, pelatihan, dan produktivitas yang hilang.

**Pertanyaan utama:** *Faktor apa yang paling mendorong karyawan keluar, siapa saja karyawan yang paling berisiko, dan apa yang bisa dilakukan HR?*

## Dataset

- **Sumber:** [IBM HR Analytics Employee Attrition & Performance (Kaggle)](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset). Ini adalah data fiktif yang dibuat oleh data scientist IBM.
- **Ukuran:** 1.470 karyawan, 35 kolom
- **Kolom target:** `Attrition` (Yes = keluar, No = bertahan)
- **Pembersihan data:** 3 kolom berisi nilai konstan (`EmployeeCount`, `Over18`, `StandardHours`) tidak dipakai dalam analisis. Tidak ada nilai kosong maupun `EmployeeNumber` duplikat.

## Struktur Repository

```
├── README.md
└── sql/
    ├── 01_create_table.sql       -- membuat tabel, import CSV, validasi
    ├── 02_overview.sql           -- Q1-Q3: gambaran umum (departemen, role, demografi)
    └── 03_attrition_drivers.sql  -- Q4-Q18: faktor penyebab, risk score, estimasi biaya
```

---

## Temuan Utama

### 1. Gambaran umum
| Kelompok | Attrition rate |
|---|---|
| **Keseluruhan** | **16,1%** |
| Departemen Sales | 20,6% |
| Departemen R&D | 13,8% |
| Job role **Sales Representative** | **39,8%** |
| Job role Laboratory Technician | 23,9% |
| Job role Research Director | 2,5% |
| Umur **18–24 tahun** | **39,2%** |
| Status **Single** | **25,5%** (Married 12,5%, Divorced 10,1%) |

### 2. Faktor penyebab terkuat
| Faktor | Kelompok berisiko | Pembanding |
|---|---|---|
| **Lembur** | Lembur: **30,5%** | Tidak lembur: 10,4% |
| **Masa kerja** | 0–1 tahun: **34,9%** | > 10 tahun: 8,1% |
| **Lama dengan manajer** | < 1 tahun: **32,3%** | > 5 tahun: 11,0% |
| **Work-life balance** | Skor 1 (Bad): **31,3%** | Skor 3 (Better): 14,2% |
| **Gaji bulanan** | < 3.000: **28,6%** | ≥ 10.000: 8,9% |
| **Perjalanan dinas** | Sering: **24,9%** | Tidak pernah: 8,0% |
| **Stock option** | Level 0: **24,4%** | Level 1: 9,4% |
| **Environment satisfaction** | Skor 1 (Low): **25,4%** | Skor 4: 13,5% |
| **Jarak rumah** | > 20: **22,1%** | 1–5: 13,8% |

### 3. Kombinasi faktor paling berisiko
Karyawan yang **lembur + bergaji < 3.000 + masa kerja ≤ 3 tahun** memiliki attrition rate **65,6%**, atau **4 kali lipat** rata-rata perusahaan.

### 4. Risk score
Saya membuat skor risiko sederhana (0–8 poin) dari 8 faktor di atas. Semakin tinggi skornya, semakin tinggi attrition rate-nya:

| Risk score | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Attrition rate | 4,1% | 5,8% | 7,0% | 19,7% | 38,9% | 55,9% | 87,0% |

Dari skor ini teridentifikasi **145 karyawan aktif berisiko tinggi** (skor ≥ 4). Sebagian besar ada di departemen R&D (113 orang).

> *Catatan:* ini adalah model berbasis aturan (rule-based) untuk keperluan eksplorasi, bukan model prediksi statistik. Faktor-faktornya dipilih dari hasil analisis pada data yang sama.

### 5. Dampak biaya
Dengan asumsi biaya mengganti satu karyawan = **6 bulan gaji**, estimasi biaya attrition mencapai **± USD 6,8 juta**. Biaya terbesar ada di R&D (USD 3,28 juta) dan Sales (USD 3,26 juta).

---

## Rekomendasi

1. **Evaluasi kebijakan lembur**, terutama di posisi Sales Representative dan Laboratory Technician. Lembur adalah faktor tunggal dengan selisih terbesar.
2. **Perkuat program onboarding dan 1 tahun pertama.** Sepertiga karyawan baru keluar di tahun pertama. Program mentoring dan check-in rutin di bulan 3, 6, dan 12 bisa dipertimbangkan.
3. **Tinjau struktur gaji level bawah.** Karyawan bergaji < 3.000 keluar hampir 3 kali lebih sering dibanding yang bergaji ≥ 6.000.
4. **Perluas program stock option / retensi jangka panjang.** Karyawan tanpa stock option keluar 2,6 kali lebih sering dibanding level 1.
5. **Gunakan daftar karyawan berisiko tinggi** (Q17b) sebagai bahan *stay interview* oleh HR dan atasan langsung.

## Keterbatasan

- Data bersifat fiktif dan cross-sectional (satu titik waktu), jadi hubungan yang ditemukan adalah **korelasi, bukan sebab-akibat**.
- Asumsi biaya penggantian (6 × gaji) adalah perkiraan umum dan dapat disesuaikan.
- Beberapa kelompok berukuran kecil (misalnya departemen HR, 63 orang), sehingga persentasenya lebih mudah berubah.

## Pengembangan Selanjutnya

- Dashboard interaktif di Tableau / Power BI
- Uji statistik (chi-square) untuk memastikan perbedaan antar kelompok signifikan
- Model prediksi (logistic regression) sebagai pembanding risk score

---

**Author:** Nabila
