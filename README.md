# History Page

> **Repo Tugas Sekolah**
>
> Repo ini dibuat untuk keperluan tugas sekolah dan dikelola terutama untuk coursework/pembelajaran, bukan untuk penggunaan produksi.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Android](https://img.shields.io/badge/Android-5.0+-green.svg)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.5+-blue.svg)](https://kotlinlang.org)

## Deskripsi

History Page adalah aplikasi Android berbentuk galeri halaman tempat bersejarah yang dibuat dengan Java dan Kotlin. Aplikasi ini membuka halaman galeri utama, lalu mengurutkan lima halaman landmark secara berurutan: Cathédrale Notre-Dame de Rouen, Colosseum, Menara Pisa, Brandenburg Gate, dan Arc de Triomphe. Tiap halaman landmark berisi gambar, judul, dan teks penjelasan panjang, dengan tombol untuk berpindah ke halaman sebelumnya, berikutnya, atau kembali ke galeri utama. Konten teksnya tertanam langsung di layout XML, kecuali halaman Rouen yang mengambil judul dan penjelasannya dari `strings.xml`, dan aplikasi ini tidak memakai database maupun kelas model data.

## Isi Proyek

- `app/build.gradle.kts`: konfigurasi modul `:app` dengan namespace dan applicationId `com.example.history_page`, compileSdk 36, minSdk 24, targetSdk 36, versionCode 1, versionName 1.0, kompatibilitas Java 11, `jvmTarget` 11 untuk Kotlin, build release dengan `isMinifyEnabled` false, dan berkas `proguard-android-optimize.txt` serta `app/proguard-rules.pro`.
- `gradle/libs.versions.toml`: katalog versi yang menetapkan plugin Android Gradle 8.13.0 dan Kotlin Android 2.0.21, dependensi `androidx.core:core-ktx` 1.10.1, `androidx.appcompat:appcompat` 1.6.1, `com.google.android.material:material` 1.10.0, `androidx.activity:activity` 1.8.0, `androidx.constraintlayout:constraintlayout` 2.1.4, dan `androidx.cardview:cardview` 1.0.0 untuk build aplikasi.
- `gradle/libs.versions.toml`: dependensi test memakai `junit:junit` 4.13.2 untuk unit test, serta `androidx.test.ext:junit` 1.1.5 dan `androidx.test.espresso:espresso-core` 3.5.1 untuk instrumented test.
- `gradle/wrapper/gradle-wrapper.properties`: distribusi Gradle 8.13 (`gradle-8.13-all.zip`) yang dipakai berkas `gradlew`.
- `gradle.properties`: pengaturan `useAndroidX` true, `org.gradle.jvmargs` dengan `-Xmx2048m -Dfile.encoding=UTF-8`, `kotlin.code.style` official, dan `nonTransitiveRClass` true.
- `settings.gradle.kts`: nama proyek `history-page`, modul `:app` yang disertakan, dan repository google, mavenCentral, serta gradlePluginPortal untuk plugin dan dependensi.
- `app/src/main/AndroidManifest.xml`: manifest aplikasi dengan `MainActivity` sebagai launcher, ikon `@mipmap/ic_launcher`, ikon bundar `@mipmap/ic_launcher_round`, label `@string/app_name`, tema `@style/Theme.Historypage`, dukungan `supportsRtl` true, dan activity lain yang didaftarkan dengan `exported` false. Manifest juga mencantumkan `.halamazidan` dan `.halamanzidan` yang tidak mempunyai berkas sumber di folder activity.
- `app/src/main/java/com/example/history_page/MainActivity.java`: activity launcher yang memasang `activity_main.xml` dengan judul teks "Gallery Page" dan menghubungkan lima thumbnail `ImageView` ke `Secondactivity`, `Thirdactivity`, `Fouractivity`, `Fiveactivity`, dan `Sixactivity` lewat `setOnClickListener` dan `Intent`.
- `app/src/main/java/com/example/history_page/Secondactivity.java`: activity yang memasang `halamanmufid.xml` untuk Cathédrale Notre-Dame de Rouen, dengan tombol previous ke `MainActivity`, tombol next ke `Thirdactivity`, dan tombol menu ke `MainActivity`.
- `app/src/main/java/com/example/history_page/Thirdactivity.java`: activity yang memasang `halamanfajar.xml` untuk Colosseum, arena gladiator Romawi di Roma dengan teks tentang pembangunan oleh Vespasian, penyelesaian pada masa Titus, dan kapasitas 50.000 penonton, dengan tombol back ke `Secondactivity`, tombol next ke `Fouractivity`, dan tombol home ke `MainActivity`.
- `app/src/main/java/com/example/history_page/Fouractivity.java`: activity yang memasang `halamanjavas.xml` untuk Tower of Pisa, dengan teks tentang menara lonceng yang dibangun mulai 1173, tinggi sekitar 56 meter, bahan marmer putih, kemiringan akibat fondasi di tanah lunak, dan statusnya sebagai ikon arsitektur Italia dan Situs Warisan Dunia UNESCO, dengan tombol previous ke `Thirdactivity`, tombol next ke `Fiveactivity`, dan tombol home ke `MainActivity`.
- `app/src/main/java/com/example/history_page/Fiveactivity.java`: activity yang memasang `halamanrifqi.xml` untuk Brandenburg Gate, dengan teks tentang landmark di Pariser Platz, Jerman, arsitek Carl Gotthard Langhans, inspirasi pintu gerbang Akropolis di Athena, dan patung Quadriga karya Johann Gottfried Schadow pada 1793, dengan tombol back ke `Fouractivity`, tombol go ke `Sixactivity`, dan tombol home ke `MainActivity`.
- `app/src/main/java/com/example/history_page/Sixactivity.java`: activity yang memasang `halamazidan.xml` untuk Arc de Triomphe, dengan teks tentang monumen di Paris yang dibangun atas perintah Napoleon Bonaparte mulai 1806, selesai pada 1836, berdiri di ujung Champs-Élysées, dan menjadi tempat Makam Prajurit Tak Dikenal sejak 1920, dengan tombol kembali ke `Fiveactivity`, tombol selanjutnya ke `MainActivity`, dan tombol home ke `MainActivity`.
- `app/src/main/java/com/example/history_page/halamanfajar.kt`: activity Kotlin terpisah yang memasang `activity_halamanfajar.xml`, sebuah `ConstraintLayout` kosong berid `main`, lalu mengatur padding dari window insets. Activity ini didaftarkan di manifest, tetapi tidak ditemukan `Intent` ke activity ini di kode Java dan Kotlin yang sekarang.
- `app/src/main/java/com/example/history_page/FirstBuildActivity.java`: kelas Java kosong yang hanya berisi deklarasi kelas, tanpa layout, method, atau pendaftaran di `AndroidManifest.xml`.
- `app/src/main/res/layout/activity_main.xml`: layout galeri utama dengan teks "Gallery Page" berukuran 48sp, latar `@drawable/bg`, thumbnail bangunan seperti `@drawable/rouen`, `@drawable/colosseo_2020`, `@drawable/pisabg`, `@drawable/brandenburg`, dan `@drawable/arc`, serta dekorasi bingkai dari drawable lain.
- `app/src/main/res/layout/`: tujuh berkas layout yang seluruhnya memakai `ConstraintLayout` sebagai root, yaitu `activity_main.xml`, `activity_halamanfajar.xml`, `halamanfajar.xml`, `halamanjavas.xml`, `halamanmufid.xml`, `halamanrifqi.xml`, dan `halamazidan.xml`.
- `app/src/main/res/values/strings.xml`: string `app_name` bernilai `history-page`, string `judul` dan `penjelasan` untuk halaman Rouen yang dipakai `halamanmufid.xml`, label tombol `nxtbtn` dan `prvsbtn`, serta string `bgabu1`, `bgabu2`, dan `bangunanpng` yang dipakai sebagai `contentDescription` pada beberapa layout halaman.
- `app/src/main/res/layout/halamanmufid.xml`: layout halaman Rouen yang mengambil judul dan penjelasan dari `@string/judul` dan `@string/penjelasan`, dengan teks yang menyebut Katedral Rouen sebagai gereja Katolik di kota Rouen, Normandia, Prancis, tempat kedudukan Keuskupan Agung Rouen, dan bangunan bergaya arsitektur Gotik.
- `app/src/main/res/layout/halamanfajar.xml`: layout halaman Colosseum dengan judul "Colosseum", teks penjelasan panjang dalam bahasa Indonesia, gambar `ImageView`, dan tiga `ImageButton` untuk tombol navigasi.
- `app/src/main/res/layout/halamanjavas.xml`: layout halaman Tower of Pisa dengan judul "TOWER OF PISA", teks penjelasan, blok latar `@drawable/blacktransparentbg`, bentuk `@drawable/ic_launcher_shape`, dan tiga tombol navigasi bawah.
- `app/src/main/res/layout/halamanrifqi.xml`: layout halaman Brandenburg Gate dengan judul dan teks penjelasan "Brandenburg Gate" yang muncul dua kali, latar gelap, serta tombol back, go, dan home.
- `app/src/main/res/layout/halamazidan.xml`: layout halaman Arc de Triomphe dengan judul "Arc de Triomphe" dan teks penjelasan tentang monumen itu, gambar `@drawable/download__1_` dan `@drawable/layerbawah`, serta tombol home, kembali, dan selanjutnya.
- `app/src/main/res/layout/`: teks konten tiap landmark tertanam langsung sebagai `android:text` di XML layout, kecuali halaman Rouen yang memakai resource string, dan di kode aplikasi tidak ditemukan kelas model, list atau array konten sejarah, database Room atau SQLite, maupun berkas JSON.
- `app/src/main/res/drawable/`: 36 berkas drawable yang berisi foto bangunan seperti `rouen.jpg`, `colosseo_2020.jpg`, `pisabg.png`, dan `brandenburg.jpg`, gambar bingkai dan dekorasi kertas seperti `frame.png`, `arcframe.png`, `bingkaifajar.webp`, `scrap.webp`, dan `wave.xml`, latar dan bayangan tombol seperti `layerbawah.png`, `homebutton.png`, `img_shadow.xml`, `blackbackground.xml`, dan `blacktransparentbg.xml`, keterangan outline seperti `outlinetopbottom.xml` dan `outlinetext.xml`, serta shape ikon launcher `ic_launcher_background.xml`, `ic_launcher_foreground.xml`, dan `ic_launcher_shape.xml`.
- `app/src/main/res/anim/`: tiga animasi `slide_down.xml`, `slide_left.xml`, dan `slide_up.xml`, yang dipakai lewat `overridePendingTransition` pada activity halaman, dengan `slide_left` pada tombol kembali dan `slide_up` bersama `slide_down` pada tombol home.
- `app/src/main/res/font/`: berkas font `aclonica.ttf` dan definisi font XML untuk `beth_ellen`, `exo_2_bold`, `merriweather`, `merriweather_bold`, `merriweather_light`, dan `montserrat_subrayada`.
- `app/src/main/res/values/preloaded_fonts.xml`: array `preloaded_fonts` berisi enam font, yaitu `beth_ellen`, `exo_2_bold`, `merriweather`, `merriweather_bold`, `merriweather_light`, dan `montserrat_subrayada`, yang didaftarkan pada metadata manifest.
- `app/src/main/res/values/colors.xml`: definisi warna `black` dan `white` yang dipakai teks pada layout galeri utama.
- `app/src/main/res/values/themes.xml`: tema `Theme.Historypage` yang menurunkan gaya `Base.Theme.Historypage` dengan parent `Theme.Material3.DayNight.NoActionBar`, dengan berkas pasangan di `app/src/main/res/values-night/themes.xml` untuk mode malam.
- `app/src/main/res/mipmap-anydpi-v26/`: dua berkas XML ikon adaptif, `ic_launcher.xml` dan `ic_launcher_round.xml`.
- `app/src/main/res/mipmap-mdpi/`, `app/src/main/res/mipmap-hdpi/`, `app/src/main/res/mipmap-xhdpi/`, `app/src/main/res/mipmap-xxhdpi/`, dan `app/src/main/res/mipmap-xxxhdpi/`: ikon launcher `ic_launcher`, `ic_launcher_round`, dan `ic_launcher_foreground` dalam format webp pada tiap tingkat kepadatan layar.
- `app/src/main/res/xml/backup_rules.xml` dan `app/src/main/res/xml/data_extraction_rules.xml`: aturan backup dan ekstraksi data yang dirujuk manifest pada atribut `fullBackupContent` dan `dataExtractionRules`.
- `app/src/test/java/com/example/history_page/ExampleUnitTest.kt`: unit test contoh yang memeriksa hasil `2 + 2`.
- `app/src/androidTest/java/com/example/history_page/ExampleInstrumentedTest.kt`: instrumented test contoh yang memeriksa package aplikasi sama dengan `com.example.history_page`.
- `CONTRIBUTING.md`: panduan kontribusi dengan perintah `git checkout -b feature/amazing-feature`, `git commit -m 'Add amazing feature'`, dan `git push origin feature/amazing-feature`, serta panduan untuk mengikuti standar kode Kotlin, menambahkan test pada fitur baru, memperbarui dokumentasi bila perlu, dan menjaga kompatibilitas dengan API level minimum, dengan repo yang dikelola memakai Git.

## Struktur Proyek

```text
history-place/
├── app/                  # Modul aplikasi Android (:app)
│   ├── build.gradle.kts  # Konfigurasi build modul app
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           ├── java/com/example/history_page/
│           └── res/
│               ├── drawable/
│               ├── layout/
│               └── values/
├── gradle/               # Folder wrapper Gradle
│   └── wrapper/          # Gradle wrapper (jar + properties)
├── build.gradle.kts      # Konfigurasi build proyek
├── settings.gradle.kts   # Nama proyek dan include modul :app
├── gradle.properties     # Properti Gradle proyek
├── gradlew               # Gradle wrapper untuk Linux/macOS
├── gradlew.bat           # Gradle wrapper untuk Windows
├── .github/              # Template pull request
├── .gitignore            # File yang diabaikan Git
├── .idea/                # Konfigurasi IDE Android Studio
├── CODE_OF_CONDUCT.md    # Kode etik kontributor
├── CONTRIBUTING.md       # Panduan kontribusi
├── LICENSE               # Lisensi MIT
├── SECURITY.md           # Kebijakan keamanan
└── README.md             # Dokumentasi ini
```

## Cara Menjalankan

Prasyarat: [Android Studio](https://developer.android.com/studio) versi Arctic Fox atau lebih baru yang dapat membuka proyek ini, JDK 11 atau lebih tinggi, Android SDK dengan compileSdk 36, SDK minimum API 24, dan target SDK API 36, Kotlin 2.0.21, dan Gradle 8.13.

```bash
git clone https://github.com/Jars44/history-place.git
cd history-place
./gradlew assembleDebug
```

Setelah repo terkloning, jalankan Android Studio, pilih "Open an existing Android Studio project", lalu masuk ke folder hasil kloning dan pilih folder itu. Android Studio akan menyinkronkan proyek dengan Gradle secara otomatis, jadi tunggu sampai sinkronisasi selesai. Untuk menjalankan aplikasi, hubungkan perangkat Android atau jalankan emulator, lalu klik tombol "Run" di Android Studio (ikon putar berwarna hijau).

## Tangkapan Layar

Belum ada tangkapan layar yang ditambahkan. Bagian ini akan diisi tangkapan layar aplikasi saat digunakan nanti.

## Lisensi

Lisensi proyek ini adalah MIT. Baca berkas [LICENSE](LICENSE) untuk isi lengkapnya.
