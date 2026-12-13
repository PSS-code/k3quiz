# Nilai Rapor (aplikasi desktop, Rust)

Aplikasi desktop untuk mengelola nilai rapor: banyak kelas, siswa baru/keluar, kehadiran, keaktifan & sikap,
nilai formatif (per TP), sumatif (per LM, STS, SAS), nilai rapor, daftar urut abjad, dan dashboard.
Logikanya sama dengan berkas Excel `Nilai_Rapor_Prakarya_v2.xlsx` (sudah dibandingkan pada 147 siswa data acak:
nilai akhir, kehadiran, rata-rata formatif, dan peringkat identik).

Data disimpan otomatis di database SQLite lokal:
`%APPDATA%\NilaiRapor\nilai_rapor.db` (Windows). Setiap ketikan langsung tersimpan.

## Mendapatkan file .exe

### Cara 1 - GitHub Actions (tanpa memasang apa pun)
1. Buat repositori GitHub baru, unggah seluruh isi folder ini (termasuk folder `.github`).
2. Buka tab **Actions** > **Build Windows** > **Run workflow** (atau otomatis setiap push).
3. Setelah selesai, unduh artefak **NilaiRapor-Windows** berisi `nilai_rapor.exe`. Klik dua kali untuk menjalankan.

### Cara 2 - Build sendiri di Windows
1. Pasang Rust dari https://rustup.rs dan **Build Tools for Visual Studio** (beban kerja "Desktop development with C++").
2. Di folder ini jalankan: `cargo build --release`
3. Hasilnya: `target\release\nilai_rapor.exe`

## Langkah pertama
1. **Pengaturan**: isi identitas, daftar kelas + jumlah pertemuan, jumlah TP/LM aktif, cara rata-rata formatif, KKM, bobot.
2. **Berkas > Impor daftar siswa dari Excel**: kolom `NIS/NISD`, `Nama` (opsional `Kelas`, `L/P`), atau susunan per blok
   (baris "KELAS XII A" diikuti baris NISD/Nama). NIS yang sudah ada dilewati.
   Atau **Impor dari berkas Excel 'Nilai Rapor v2'** untuk memindahkan seluruh pengaturan, siswa, dan nilai dari berkas Excel.
3. Isi nilai di tab Kehadiran, Keaktifan & Sikap, Formatif, Sumatif. Pilih kelas di dropdown bagian atas.
4. Lihat **Nilai Rapor**, **Daftar A-Z**, dan **Dashboard**. **Berkas > Ekspor nilai rapor** menghasilkan Excel
   (ringkasan + satu sheet per kelas, urut abjad, lengkap dengan kolom tanda tangan).

## Aturan perhitungan
- Sel kosong dilewati dalam rata-rata (tidak dianggap 0).
- Kehadiran: bila **Jumlah hadir** diisi, itu yang dipakai; jika tidak, dihitung dari Sakit/Izin/Alpa; bila semuanya kosong, kehadiran belum dihitung.
- Rata-rata formatif: "semua nilai" atau "per TP lalu dirata-ratakan"; hanya TP dan kolom aktif yang dihitung.
- Nilai akhir = rata-rata berbobot dari komponen yang sudah terisi (bobot disesuaikan); baru muncul bila ada minimal satu nilai
  sumatif atau formatif. Kolom "Lengkap" = persentase bobot yang sudah terisi.
- Peringkat dihitung per kelas, hanya siswa berstatus Aktif.
- Siswa **Keluar/Pindah** tetap tersimpan (nilainya tidak hilang) tetapi tidak dihitung di dashboard, peringkat, dan ekspor.

## Cadangan
**Berkas > Cadangkan database** menyimpan salinan konsisten ke berkas `.db`. Untuk memulihkan, salin berkas itu ke
`%APPDATA%\NilaiRapor\nilai_rapor.db` saat aplikasi ditutup.

## Struktur kode
- `src/calc.rs` perhitungan (dengan unit test), `src/db.rs` SQLite, `src/excel.rs` impor/ekspor,
  `src/app.rs` antarmuka (egui), `src/model.rs` model data, `src/dialog.rs` dialog berkas.
- Uji: `cargo test`.
