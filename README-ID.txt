JOBLOG.TEKNISI - Build APK Online melalui GitHub Actions
==========================================================

Anda tidak perlu memasang Android Studio, Java, Gradle, atau Android SDK di PC.

CARA BUILD ONLINE:
1. Buat/login akun gratis di https://github.com/
2. Buat repository baru bernama JoblogTeknisiAndroid.
3. Untuk penggunaan GitHub Actions gratis tanpa batas menit standard runner,
   pilih Public. Perlu diketahui: source code proyek ini akan terlihat publik.
   Jangan pernah memasukkan password, token, API key rahasia, atau data pengguna
   ke repository.
4. Di repository, pilih Add file > Upload files.
5. Ekstrak ZIP ini di PC, lalu unggah ISI folder proyek (bukan ZIP-nya).
   Pastikan folder .github ikut terunggah. Jika file tersembunyi tidak tampak,
   aktifkan "show hidden files" di file manager.
6. Klik Commit changes.
7. Buka tab Actions. Pilih "Build JOBLOG.TEKNISI APK".
8. Klik Run workflow > Run workflow.
9. Tunggu sampai workflow selesai dengan tanda hijau.
10. Buka hasil workflow, bagian Artifacts, lalu unduh JOBLOG-TEKNISI-APK.
11. Ekstrak ZIP artifact. Di dalamnya ada app-debug.apk.
12. Kirim APK ke HP Android dan instal.

CATATAN:
- Workflow berjalan di cloud GitHub Actions.
- Standard GitHub-hosted runner pada repository publik gratis menurut
  dokumentasi GitHub. Repository private memiliki kuota penggunaan gratis
  sesuai paket dan dapat dikenai biaya jika melampaui kuota.
- APK ini membuka website online https://joblog-teknisi.vercel.app/.
  Internet tetap diperlukan.
- Build yang disiapkan adalah debug APK untuk instalasi langsung/pengujian.
- Untuk pembaruan aplikasi yang lebih permanen, buat release APK dengan
  signing key pribadi dan simpan keystore dengan aman.
- Periksa password admin dan Firestore Security Rules sebelum membagikan app.
