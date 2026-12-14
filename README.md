# History Page

> **Repo Tugas Sekolah**
>
> Repo ini dibuat untuk keperluan tugas sekolah dan dikelola terutama untuk coursework/pembelajaran, bukan untuk penggunaan produksi.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Android](https://img.shields.io/badge/Android-5.0+-green.svg)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.5+-blue.svg)](https://kotlinlang.org)

## Deskripsi

History Page adalah aplikasi Android untuk tugas sekolah yang dibuat dengan Java dan Kotlin. Aplikasi ini menyajikan halaman tentang tokoh, tempat, dan peristiwa sejarah dalam beberapa activity. Tiap halaman memakai layout XML dan resource Android di modul `:app`, dengan gambar dan teks yang dapat diketuk untuk membuka informasi yang lebih detail.

## Isi Proyek

- `app/build.gradle.kts`: konfigurasi build modul aplikasi dengan arsitektur MVVM.
- `app/src/main/AndroidManifest.xml`: manifest aplikasi.
- `app/src/main/java/com/example/history_page/MainActivity.java`: activity utama yang membuka aplikasi dan menghubungkan pengguna ke halaman berikutnya lewat tombol navigasi.
- `app/src/main/java/com/example/history_page/FirstBuildActivity.java`: activity lanjutan setelah halaman utama.
- `app/src/main/java/com/example/history_page/Secondactivity.java`, `app/src/main/java/com/example/history_page/Thirdactivity.java`, `app/src/main/java/com/example/history_page/Fouractivity.java`, `app/src/main/java/com/example/history_page/Fiveactivity.java`, dan `app/src/main/java/com/example/history_page/Sixactivity.java`: activity halaman lanjutan berikutnya, termasuk tombol untuk berpindah ke halaman berikutnya atau sebelumnya.
- `app/src/main/java/com/example/history_page/halamanfajar.kt`: activity halaman Fajar yang ditulis dalam Kotlin.
- `app/src/main/res/layout/activity_main.xml`: layout halaman utama.
- `app/src/main/res/layout/halamanfajar.xml`, `app/src/main/res/layout/halamanjavas.xml`, `app/src/main/res/layout/halamanmufid.xml`, `app/src/main/res/layout/halamanrifqi.xml`, dan `app/src/main/res/layout/halamazidan.xml`: layout XML untuk halaman Fajar, Javas, Mufid, Rifqi, dan Zidan, memakai ConstraintLayout.
- `app/src/main/res/drawable/`: gambar, ilustrasi, dan latar bertema yang dipakai di halaman aplikasi.
- `app/src/main/res/anim/`: animasi transisi antar bagian aplikasi.
- `app/src/main/res/values/`: string, warna, dan tema aplikasi.
- `app/src/main/res/`: folder mipmap dengan beberapa tingkat kepadatan, dari mdpi sampai xxxhdpi, untuk menyesuaikan ikon dengan berbagai ukuran layar.
- `app/src/test/java/com/example/history_page/ExampleUnitTest.kt`: test unit contoh.
- `app/src/androidTest/java/com/example/history_page/ExampleInstrumentedTest.kt`: test instrumentasi contoh.
- `settings.gradle.kts`: nama proyek `history-page` dan modul `:app` yang disertakan dalam build.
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

Prasyarat: [Android Studio](https://developer.android.com/studio) versi Arctic Fox atau lebih baru dan dapat membuka proyek ini, JDK 8 atau lebih tinggi, Android SDK dengan versi minimum API 21 (Android 5.0 Lollipop) dan target API 34 (Android 14), Kotlin 1.5+, dan Gradle 7.0+.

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
