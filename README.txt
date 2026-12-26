PROYEK ANDROID KASIR AYAM BAKAR ZIA

URL web app yang dimuat:
https://script.google.com/macros/s/AKfycbxOXNp-rBf0yb95y_PDYWtaEwBA0mou4DiE9-XQITWliUciEI1iwrd72zdPeaWidIHB/exec

Cara build APK:
1. Instal Android Studio dari situs resmi Android.
2. Ekstrak ZIP ini ke folder komputer.
3. Android Studio > Open > pilih folder KasirAyamBakarZia.
4. Tunggu Gradle Sync selesai. Jika diminta, instal Android SDK 35 dan JDK yang direkomendasikan Android Studio.
5. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Setelah selesai, tekan link 'locate' untuk menemukan APK (biasanya app/build/outputs/apk/debug/app-debug.apk).
7. Pindahkan APK ke HP Android, buka file tersebut, izinkan instalasi dari sumber ini jika diminta, lalu Install.

Catatan:
- Ini adalah pembungkus WebView online, bukan aplikasi offline. Internet diperlukan.
- Kasir dan database tetap berjalan pada Google Apps Script/Google Sheets.
- Cetak thermal/Bluetooth bergantung pada dukungan halaman web dan aplikasi printer di HP; WebView tidak otomatis memberi fitur printer native.
- APK debug untuk uji coba. Untuk distribusi lebih luas, buat signed release APK melalui Build > Generate Signed Bundle / APK.
