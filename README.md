# Riset Kemasan The Face (GitHub Pages + Google Sheets)

## Pasang
1. Buat Google Sheet baru (jangan dibagikan ke publik). Buka Ekstensi > Apps Script, ganti isinya dengan `apps-script/Code.gs`, simpan.
2. Pilih fungsi `setup`, klik Run, beri izin. Tab Pertanyaan, Jawaban, Versi, Tersaring, dan Ringkasan akan muncul.
3. Deploy > New deployment > Web app. Execute as: **Me**. Who has access: **Anyone**. Salin URL `/exec`.
4. Tempel URL itu di `config.js`.
5. Di GitHub buat repository **public**, lalu Add file > Upload files, unggah semua isi folder ini.
6. Settings > Pages > Deploy from a branch > `main` / `(root)`. Tunggu sampai link muncul.
7. Uji dari HP, cek tab Jawaban, lalu hapus baris uji.

## Admin
- Edit pertanyaan di tab Pertanyaan: urutan baris = urutan tampil, opsi dipisah `|`, `aktif` 0 untuk menyembunyikan. Jangan memakai ulang kode lama.
- Tipe: radio, check, skala, teks, email, panjang.
- Ekspor: buka tab Jawaban, File > Download > .xlsx atau .csv.
- Ganti gambar: unggah file bernama sama ke `img/`. Header: `img/header.jpg` (1600x400).
- Setelah mengubah Code.gs: Deploy > Manage deployments > Edit > New version.
