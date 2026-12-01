# PT Ahmad Group – Procurement (Android)

Aplikasi Android native untuk staf pengadaan barang PT Ahmad Group. Aplikasi dirancang untuk satu pengguna dan berjalan offline menggunakan SQLite lokal.

## Fitur pada versi sumber 1.0
- Dashboard: jumlah barang, supplier, permintaan, PO yang belum selesai, dan nilai PO.
- Data barang dengan stok awal berupa bilangan bulat.
- Data supplier: nama, nomor telepon, alamat, dan kontak.
- Permintaan pembelian: barang, kuantitas bulat, bagian peminta, catatan, dan status.
- Status permintaan dapat diubah dengan mengetuk permintaan: Menunggu, Disetujui, Ditolak, atau Dipesan.
- Purchase Order per barang dan supplier; harga disimpan pada riwayat harga supplier.
- Penerimaan parsial/bertahap; jumlah diterima tidak boleh melebihi sisa pesanan dan stok bertambah sesuai barang yang benar-benar diterima.
- Laporan membedakan total nilai PO, nilai barang diterima, dan nilai pesanan yang belum diterima.
- Perbandingan riwayat harga supplier dan berbagi rekap PO dalam format CSV sebagai teks.
- Kuantitas barang disimpan sebagai SQLite INTEGER dan kolom jumlah menggunakan input angka bulat.

## Build APK
1. Buka folder proyek ini di Android Studio.
2. Pastikan Android SDK Platform 35 terpasang.
3. Gunakan JDK 17 atau lebih baru.
4. Tunggu Gradle Sync selesai.
5. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. Hasil APK debug akan berada di `app/build/outputs/apk/debug/app-debug.apk`.

## Catatan penting
- Database lokal bernama `ahmad_procurement.db` tersimpan di ruang privat aplikasi pada HP.
- Aplikasi tidak memerlukan internet, login, atau server.
- Menghapus data aplikasi atau uninstall dapat menghapus database. Ekspor/backup database belum tersedia pada versi ini.
- Versi ini belum mencakup edit/hapus master barang dan supplier, cetak PDF PO, lampiran foto, approval bertingkat, dan backup/restore otomatis.
- APK belum dikompilasi di lingkungan penyusunan ini karena Android SDK dan Gradle tidak tersedia. Arsip ini berisi kode sumber proyek Android, bukan APK siap instalasi.

## Build APK otomatis melalui GitHub Actions (tanpa laptop)

1. Di GitHub, buat repository baru bernama `pt-ahmad-group-procurement`.
2. Ekstrak ZIP proyek ini, lalu unggah seluruh isi folder `procurement-pt-ahmad-group` ke root repository (termasuk folder tersembunyi `.github`).
3. Pastikan file `settings.gradle`, `build.gradle`, `app/`, dan `.github/workflows/build-apk.yml` terlihat di halaman utama repository.
4. Buka tab **Actions**, pilih workflow **Build Android APK**, lalu tekan **Run workflow** jika build belum berjalan otomatis.
5. Tunggu sampai proses selesai dengan tanda centang hijau. Buka proses build tersebut, gulir ke bagian **Artifacts**, lalu unduh `PT-Ahmad-Group-Procurement-APK`.
6. Ekstrak file ZIP artifact yang diunduh. Di dalamnya ada `app-debug.apk`. Buka APK di Android dan izinkan instalasi dari sumber yang Anda gunakan bila diminta.

Catatan: repository dapat dibuat **Private**. Jangan unggah password, token, atau data perusahaan yang bersifat rahasia. Build pertama memerlukan internet di GitHub Actions untuk mengunduh Gradle dan Android Gradle Plugin.
