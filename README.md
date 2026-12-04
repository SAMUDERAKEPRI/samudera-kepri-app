# Samudera Kepri — Native Android Application

Aplikasi berita resmi **PT Media Samudera Kepri** (`com.samuderakepri`) yang dibangun ulang secara native menggunakan **Kotlin** dan **Jetpack Compose (Material 3)**, dengan dukungan sinkronisasi awan **Firebase Auth & Cloud Firestore** serta monetisasi **Google AdMob**.

## Fitur Utama

- **Splash Screen & Adaptive Icon (`SplashScreen`)**: Layar pembuka animasi 2 detik dengan gradasi kuning-oranye (`#FCD34D` → `#FB923C`), simbol S Samudera Kepri, tipografi tegas `#1E3A8A`, *loading bar*, dan transisi *cross-fade* otomatis pada 2,5 detik ke beranda.
- **Beranda (`HomeScreen`)**: *Masthead* berita dengan tanggal lokal Indonesia, bilah kategori horizontal (`Beranda`, `Kabar Terkini`, `Investigasi`, `Politik & Pemerintahan`, `Ekonomi & Bisnis`, `Hukum & Kriminal`, `Pendidikan`, `Sosial & Masyarakat`, `Maritim`), pencarian langsung, berita utama (*Hero*), *Pull-to-Refresh*, integrasi WordPress REST API (`www.samuderakepri.co.id`) + *fallback* RSS & *cache offline*, penanganan *error* yang jelas, serta slot AdMob *native* & *adaptive banner* (`AdsConfig.kt`).
- **Gelar Fakta (`GelarFaktaScreen`)**: Rubrik gelap khusus laporan investigasi mendalam, dokumen publik, dan kanal pengaduan publik langsung ke redaksi via WhatsApp.
- **Tersimpan (`SavedScreen`)**: Manajemen daftar artikel bertanda (*bookmark*) dan seluruh *cache* berita *offline* agar tetap dapat dibaca tanpa koneksi internet.
- **Baca Artikel (`ArticleDetailScreen`)**: Tampilan baca dengan bilah progres gulir, tipografi *Merriweather* + *Plus Jakarta Sans*, dukungan skala ukuran font (`Kecil`, `Normal`, `Besar`), *drop-cap*, bagikan berita, tanggapi via WhatsApp, dan buka artikel web asli.
- **Portal Web (`WebPortalScreen`)**: Peramban *in-app* berbasis Android `WebView` dengan *fallback error* informatif dan tombol Chrome Custom Tabs / peramban eksternal.
- **Profil & Sinkronisasi Cloud (`ProfileScreen`)**: Pengaturan tema gelap/terang, ukuran teks, *cache offline* otomatis, notifikasi, dukungan *Rewarded Ad* opsional, legalitas PSE Komdigi & lisensi SDK, informasi penerbit (`PT Media Samudera Kepri`) beserta versi build di footer, serta masuk dengan **Google Sign-In (Jetpack Credential Manager)** untuk menyinkronkan preferensi dan artikel tersimpan melalui **Firebase Auth** dan **Cloud Firestore**.

## Stack & Infrastruktur

- **Bahasa & UI**: Kotlin, Jetpack Compose, Material 3, *Merriweather*, *Plus Jakarta Sans*.
- **Layanan Backend & Iklan**: WordPress REST API & RSS (`samuderakepri.co.id`), Firebase Authentication, Cloud Firestore (`firestore.rules`), Google AdMob (`app-ads.txt` terpasang di *root* domain).
- **Kredensial Rilis Lokal**: *Keystore* rilis disimpan di luar repositori (`C:\Keys\samuderakepri-release.jks`, alias `samuderakepri-key`) dan dikecualikan lewat `.gitignore`.

## Build & Distribusi GitHub Releases

1. Sinkronkan dependensi dan konfigurasi di Android Studio (**File → Sync Project with Gradle Files**).
2. Cetak *signed release APK* melalui **Build → Generate Signed App Bundle / APK...** (`release` dengan `C:\Keys\samuderakepri-release.jks`).
3. Pastikan file sensitif (`*.jks`, `*.keystore`, `keystore.properties`, `local.properties`, `build/`, `app/build/`) tidak ikut di-*commit*.
4. Terbitkan **GitHub Release** (misalnya tag `v2.0.3.0.0`) dan lampirkan berkas `.apk` rilis pada bagian **Assets**.

## Penerbit

**PT Media Samudera Kepri**  
Situs Resmi: [https://samuderakepri.co.id](https://samuderakepri.co.id)
