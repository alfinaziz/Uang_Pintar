RUANGUANG — WEBSITE + PWA (SIAP DIPASANG DI ANDROID & IPHONE)

FITUR
- Catat, edit, dan hapus pemasukan serta pengeluaran.
- Ringkasan saldo, pemasukan, dan pengeluaran.
- Kategori transaksi, catatan, dan tanggal.
- Atur anggaran bulanan dan lihat progresnya.
- Grafik pengeluaran/pemasukan mingguan.
- Filter transaksi dan ekspor CSV.
- Bisa dipasang ke layar utama HP seperti aplikasi (PWA).
- File inti dapat dibuka kembali saat offline setelah aplikasi pernah dimuat.
- Pengingat harian dan peringatan anggaran 80%/100% saat aplikasi sedang aktif.
- Data tersimpan di browser/perangkat menggunakan localStorage.

CARA MENJALANKAN DI KOMPUTER
1. Ekstrak ZIP.
2. Buka folder fintrack_personal di VS Code.
3. Jalankan menggunakan Live Server.
4. Untuk pengujian PWA, gunakan localhost (jangan membuka index.html langsung sebagai file).

CARA PUBLIKASI ONLINE DENGAN GITHUB PAGES
1. Buat repository GitHub baru, misalnya ruanguang.
2. Upload seluruh ISI folder fintrack_personal ke repository (index.html, css, js, icons, manifest.webmanifest, service-worker.js).
3. Buka Settings > Pages.
4. Pada Build and deployment, pilih Deploy from a branch.
5. Pilih branch main dan folder /(root), lalu tekan Save.
6. Tunggu sampai GitHub Pages menerbitkan alamat website HTTPS.
7. Buka alamat tersebut dari HP.

CARA PASANG DI IPHONE
1. Pastikan website RuangUang sudah online menggunakan HTTPS.
2. Buka alamat website melalui Safari (bukan browser di dalam aplikasi lain).
3. Tekan tombol Share/Bagikan.
4. Pilih Add to Home Screen / Tambahkan ke Layar Utama. Jika tidak terlihat, gulir menu atau pilih Edit Actions.
5. Tekan Add/Tambahkan.
6. Buka RuangUang dari ikon yang muncul di Home Screen.

CARA PASANG DI ANDROID
1. Buka website melalui Chrome.
2. Tekan menu titik tiga.
3. Pilih Install app / Tambahkan ke layar utama.
4. Ikuti instruksi pemasangan.

NOTIFIKASI — CATATAN PENTING
- Aktifkan notifikasi dari dalam aplikasi setelah RuangUang dipasang ke Home Screen.
- Pada iPhone, notifikasi web memerlukan iOS/iPadOS 16.4 atau lebih baru dan aplikasi web harus sudah ditambahkan ke Home Screen.
- Pengingat dan pemeriksaan anggaran pada versi ini berjalan ketika halaman/aplikasi sedang terbuka. Sistem dapat menangguhkan proses saat aplikasi ditutup.
- Notifikasi terjadwal yang tetap terkirim saat aplikasi benar-benar tertutup memerlukan server dan layanan push notification; fitur tersebut belum termasuk versi ini.
- Jika izin notifikasi tidak muncul di iPhone, pastikan aplikasi dibuka dari ikon Home Screen, bukan dari tab Safari biasa.

DATA DAN PRIVASI
- Data transaksi dan pengaturan disimpan lokal di browser/perangkat.
- Data tidak otomatis tersinkron antara iPhone, Android, dan laptop.
- Ekspor CSV secara berkala untuk membuat cadangan data.
- Menghapus data situs/browser dapat menghapus data transaksi lokal.
