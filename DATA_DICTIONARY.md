# Kamus Data

## Data simulasi (file 01 dan 02, sheet `DATA`)

| Kolom | Tipe | Satuan/nilai | Keterangan |
|---|---|---|---|
| ID Sampel | teks | S01-S40 | Kode unik sampel |
| Kerusakan daun (%) | angka | 0, 2, 4, 6, 8, 10, 12, 15, 18, 20 | Tingkat kerusakan daun |
| Ulangan | bilangan bulat | 1-4 | Nomor ulangan |
| Hasil panen (t/ha) | angka | ton per hektare | Hasil simulasi |
| Catatan | teks | | Penanda data simulasi |

## Ringkasan (file 02, sheet `RINGKASAN`)

| Kolom | Satuan | Keterangan |
|---|---|---|
| Kerusakan daun (%) | % | Tingkat kerusakan |
| Rata-rata hasil | t/ha | Rata-rata 4 ulangan |
| Selisih dari kontrol | t/ha | Hasil kontrol dikurangi hasil perlakuan |
| Kehilangan hasil | % | Selisih relatif terhadap kontrol |
| Catatan | teks | Keterangan baris |

## Form scouting (file 03, sheet `FORM`)

| Kolom | Nilai | Keterangan |
|---|---|---|
| Titik | 1-5 | Titik pengamatan |
| No. tanaman | 1-20 | Nomor tanaman dalam titik |
| Gejala (Y/T) | Y / T | Ada atau tidak gejala serangan |
| Kelompok telur | >= 0 | Jumlah kelompok telur per tanaman |
| Larva | >= 0 | Jumlah larva per tanaman |
| Instar dominan | 1-6 | Instar larva yang paling banyak |
| Kerusakan daun (%) | 0-100 | Perkiraan visual |
| Catatan | teks | Bebas |

## Rekap (file 03, sheet `REKAP`)

| Kolom | Perhitungan |
|---|---|
| Tanaman diamati | Jumlah baris dengan Gejala terisi Y atau T |
| Tanaman bergejala | Jumlah Y |
| Tanaman bergejala (%) | Bergejala / diamati x 100 |
| Rata-rata kerusakan daun | Rata-rata dari tanaman diamati yang kerusakannya terisi (isi 0 bila tidak rusak) |
| Larva per tanaman | Total larva / tanaman diamati (sel larva kosong dihitung 0) |
| Kelompok telur | Total kelompok telur pada tanaman diamati |
