# Analisis Damage Boundary FAW pada Jagung

Analisis hubungan antara kerusakan daun akibat *fall armyworm* (FAW, *Spodoptera frugiperda*) dan hasil panen jagung.

> **Penting:** seluruh angka adalah **data simulasi**, bukan hasil penelitian. Jangan digunakan sebagai dasar rekomendasi pengendalian.

## Konsep

**Damage boundary** adalah batas atau kisaran tingkat kerusakan; di bawahnya kehilangan hasil belum terukur, di atasnya kehilangan hasil mulai tampak. Nilainya bergantung pada tanaman, fase, lingkungan, cara mengukur kerusakan, dan kualitas data.

## Isi repositori

| File | Isi |
|---|---|
| `01_Data_Mentah_Simulasi.xlsx` | 40 sampel: 10 tingkat kerusakan x 4 ulangan |
| `02_Analisis_Damage_Boundary.xlsx` | Petunjuk, salinan data, rumus ringkasan, grafik, dan kesimpulan |
| `03_Template_Scouting_FAW.xlsx` | Form pengamatan 100 tanaman dengan rekap otomatis |
| `DATA_DICTIONARY.md` | Penjelasan setiap kolom |

## Cara menggunakan

1. Buka `02_Analisis_Damage_Boundary.xlsx`, mulai dari sheet `PANDUAN`.
2. Di sheet `RINGKASAN`, amati rata-rata hasil, kehilangan hasil, dan grafik.
3. Tentukan kisaran saat hasil mulai turun dan penurunannya berlanjut, lalu tulis alasannya.

File `02` memuat salinan data sendiri. Perubahan pada file `01` tidak otomatis masuk ke file `02`.

Template scouting berdiri sendiri dan tidak terhubung ke analisis.

## Rumus

- Rata-rata hasil: `AVERAGEIF` per tingkat kerusakan
- Selisih (t/ha) = rata-rata hasil kontrol (0%) - rata-rata hasil perlakuan
- Kehilangan hasil (%) = selisih / rata-rata hasil kontrol x 100

## Keterbatasan

- Analisis bersifat deskriptif, belum ada uji statistik.
- Tidak membuktikan FAW sebagai satu-satunya penyebab penurunan hasil.
- Damage boundary bukan *economic injury level* (EIL), bukan *economic threshold* (ET), dan bukan rekomendasi pengendalian.

## Penyusun

Mochammad Mirza Saputra, S.P.
