# Catatan Diskusi

Terakhir diperbarui: 1 Desember 2026 (setelah poin 14)

Cara lanjut di akun lain: unggah file ini ke chat baru dan tulis "lanjutkan diskusi dari point.md".

## Poin diskusi

1. Pengguna mengunggah `caveman.zip`, sebuah plugin Claude Code.
   - Isi: `.claude-plugin/plugin.json` (name: `caveman`, description: "singkat saja") dan `skills/caveman/SKILL.md`.
   - Skill hanya berisi instruksi gaya bicara. Tidak ada skrip atau kode yang berjalan.
2. Isi skill caveman: jawaban singkat, jawaban dulu, tanpa basa-basi, kode, perintah, path, angka, dan error tetap persis. Aktif sepanjang sesi sampai pengguna bilang "stop caveman" atau "normal mode".
3. Pengguna menjalankan `/caveman`. Mode caveman aktif di sesi ini.
4. Pengguna meminta setiap poin diskusi dicatat di `point.md`, terutama sebelum batas token, supaya bisa diunduh dan dilanjutkan di akun lain.

5. Pengguna minta aplikasi counting Android (APK) per sekolah. Sandbox tidak punya jaringan atau Android SDK, jadi APK tidak bisa dibuat di sini. Dibuat web app satu file `hitung-sekolah.html`, dipublikasikan sebagai artifact: https://claude.ai/artifact/4ejiq1f1LcqU6nKxRm4afd
   - Kolom: Nama Sekolah, Siswa+Guru (X), Guru (W), Siswa (Q), Alergi (Y), Total.
   - Total = Siswa + Guru - Alergi. X = Siswa + Guru.
   - Jenjang SD: Siswa dan Alergi pecah jadi dua kolom, Besar dan Kecil (bukan ukuran). Jenjang lain: satu kolom.
   - Tombol L di tiap sel = LIBUR. L di kolom X = seluruh baris LIBUR.
   - Tampil per tanggal (navigasi tanggal). Data tersimpan di browser (localStorage).
   - Setting: edit data default. Hari baru dan tombol Reset memakai default itu.
   - Asumsi: "Siswa+Murid" dibaca sebagai Siswa+Guru.
   - Opsi jadi APK: PWABuilder atau Capacitor di komputer pengguna.
6. Pengguna tidak bisa membuka link artifact di Chrome (link privat). Solusi: unduh `hitung-sekolah.html`, buka di Chrome, lalu ⋮ → Tambahkan ke layar utama. Alternatif: bookmark, atau hosting gratis (GitHub Pages/Netlify).
7. Revisi aplikasi:
   - Tambah checklist "Selesai" per sekolah (baris). Baris yang dicentang diredupkan.
   - Ringkasan di atas tabel: total Belum selesai (dan jumlah sekolah) dan total Selesai. Baris LIBUR tidak dihitung sebagai belum selesai.
   - Pilihan jenjang "SD" diganti jadi "SD/B3".
   - Reset dan hari baru mengosongkan centang.
8. Tambah checklist per kolom (Guru, Siswa/Besar/Kecil, Alergi) di dalam tiap sel. Checklist utama "Selesai" di kanan tetap ada.
   - Centang utama = centang semua kolom satu baris. Uncentang utama = hapus semua centang baris itu.
   - Semua kolom terisi centang (kolom LIBUR dihitung selesai) = centang utama otomatis aktif.
   - Ringkasan "Belum selesai" kini dihitung dari kolom yang belum dicentang (Siswa dan Guru menambah, Alergi mengurangi).
9. Bug: tombol "Tambah sekolah" tidak berfungsi. Penyebab: satu tanda `}` hilang di fungsi `mk` akibat edit checklist per kolom, sehingga seluruh script error. Sudah diperbaiki dan diuji (tambah sekolah, hitung total, checklist kolom dan baris, tanpa error).
10. Total baris SD/B3 dipecah dua: Besar = Siswa Besar - Alergi Besar, Kecil = Siswa Kecil - Alergi Kecil. Di bawahnya ada baris kecil "Semua" (Besar + Kecil + Guru). Jenjang lain tetap satu total. Asumsi: Guru tidak masuk hitungan Besar/Kecil.
11. Hosting GitHub Pages sudah dibuat pengguna (vvyar.github.io/Hitun...). Chrome menawarkan "Buat pintasan" karena app belum bisa diinstal. Dibuat file PWA: `index.html` (hitung-sekolah.html + link manifest + daftar service worker), `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`. Semua diunggah ke repo yang sama, di folder yang sama. Sudah diuji di localhost: service worker aktif, manifest terbaca, app jalan.
12. Jenjang "SD/B3" dipisah jadi "SD" dan "B3". SD tetap punya kolom Besar/Kecil. B3 satu kolom seperti SMP/SMA. Asumsi: B3 tidak punya Besar/Kecil.
   - Rekap 4 kotak di bawah ringkasan: Alergi (semua sekolah), B3 (total semua baris B3 = Siswa + Guru - Alergi), Jml Kecil (Siswa Kecil - Alergi Kecil, semua SD), Jml Besar (Siswa Besar - Alergi Besar, semua SD). Baris LIBUR tidak dihitung.
   - File yang perlu diunggah ulang ke GitHub: `index.html` dan `sw.js` (cache dinaikkan ke v2). Baris SD lama tetap SD.
13. Rekap ditambah kotak "Non-B3" = jumlah sekolah selain B3 (semua baris yang jenjangnya bukan B3, termasuk yang LIBUR). Rekap kini: Sekolah (semua), Non-B3, Libur, Alergi, B3, Jml Kecil, Jml Besar. Unggah ulang `index.html` dan `sw.js` (cache v3).
14. B3 sekarang juga punya kolom Besar/Kecil (Siswa dan Alergi), sama seperti SD. Total baris B3 tampil Besar, Kecil, dan Semua. Rekap: label "Jml Kecil/Jml Besar" diganti "SD Kecil/SD Besar" (hanya SD), ditambah "B3 Kecil/B3 Besar" (hanya B3). Kotak B3 tetap total semua baris B3. Nilai Siswa/Alergi tunggal lama pada baris B3 tidak ikut terhitung. Unggah ulang `index.html` dan `sw.js` (cache v4).

## Status saat ini

- Mode: caveman aktif.
- Aplikasi hitung sekolah sudah dipublikasikan. Menunggu masukan revisi.
- Belum ada tugas lanjutan untuk plugin caveman. Opsi yang ditawarkan: review skill, tambah fitur, atau kemas ulang sebagai `.skill` atau plugin.

## Langkah berikutnya

- Menunggu instruksi pengguna.
