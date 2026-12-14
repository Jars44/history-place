> **Repo Tugas Sekolah**
>
> Repo ini dibuat untuk keperluan tugas sekolah dan dikelola terutama untuk coursework/pembelajaran, bukan untuk penggunaan produksi.

# History Page

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Android](https://img.shields.io/badge/Android-5.0+-green.svg)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.5+-blue.svg)](https://kotlinlang.org)

An engaging Android application that brings history to life through interactive pages, stunning visuals, and educational content about historical figures, places, and events.

## Deskripsi

History Page adalah aplikasi Android berbasis Java dan Kotlin yang menyajikan halaman-halaman bertema sejarah, tempat, dan tokoh sejarah. Proyek ini dikerjakan sebagai tugas sekolah untuk pembelajaran pengembangan aplikasi Android. Struktur kode mengikuti modul Gradle `:app` dengan activity dan layout XML sebagai komponen utamanya.

## Isi Proyek

- `MainActivity.java` — activity utama aplikasi.
- Activity lanjutan: `FirstBuildActivity.java`, `Secondactivity.java`, `Thirdactivity.java`, `Fouractivity.java`, `Fiveactivity.java`, dan `Sixactivity.java`.
- `halamanfajar.kt` — activity halaman Fajar, ditulis dalam Kotlin.
- Layout halaman di `app/src/main/res/layout/`, yaitu `halamanfajar.xml`, `halamanjavas.xml`, `halamanmufid.xml`, `halamanrifqi.xml`, dan `halamazidan.xml`, selain layout utama `activity_main.xml`.
- Resource pendukung di `app/src/main/res/` (`drawable/`, `anim/`, `font/`, `values/`, dan folder mipmap).
- Test contoh: `ExampleUnitTest.kt` dan `ExampleInstrumentedTest.kt`.

## Struktur Proyek

```text
history-place/
├── app/                  # Modul aplikasi Android (:app)
│   ├── build.gradle.kts  # Konfigurasi build modul app
│   └── src/main/         # Source Java/Kotlin dan resource/res
├── gradle/wrapper/       # Gradle wrapper (jar + properties)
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

Prasyarat: Android SDK dan JDK yang terpasang. Proyek ini dapat dibangun dengan Gradle wrapper yang sudah ada di repo, atau dibuka di Android Studio.

```bash
./gradlew assembleDebug
```

Perintah di atas menjalankan build debug menggunakan wrapper (`gradlew`) yang terdapat di root repo.

## Lisensi

Proyek ini dilisensikan di bawah MIT License. Lihat file [LICENSE](LICENSE) untuk teks lengkapnya.

## Features

- **Interactive Historical Pages**: Explore dedicated pages for various historical topics including:

  - Fajar's Page
  - Javas's Page
  - Mufid's Page
  - Rifqi's Page
  - Zidan's Page
  - Additional historical sections

- **Rich Visual Content**: High-quality images, illustrations, and themed backgrounds
- **Smooth Navigation**: Intuitive navigation between sections with animated transitions
- **Responsive Design**: Optimized for different screen sizes and orientations
- **Educational Content**: Informative text and descriptions for each historical topic

## Screenshots

Coming soon - Add screenshots of the app in action

## Installation

### Prerequisites

- [Android Studio](https://developer.android.com/studio) (Arctic Fox or later)
- JDK 8 or higher
- Android SDK API 21+ (Android 5.0 Lollipop)

### Steps

1. **Clone the repository**:

   ```bash
   git clone https://github.com/Jars44/history-place.git
   cd history-place
   ```

2. **Open in Android Studio**:

   - Launch Android Studio
   - Select "Open an existing Android Studio project"
   - Navigate to the cloned directory and select it

3. **Sync Project**:

   - Android Studio will automatically sync the project with Gradle
   - Wait for the sync to complete

4. **Build and Run**:
   - Connect an Android device or start an emulator
   - Click the "Run" button (green play icon) in Android Studio

## Requirements

- **Minimum Android Version**: API 21 (Android 5.0 Lollipop)
- **Target Android Version**: API 34 (Android 14)
- **Kotlin Version**: 1.5+
- **Gradle Version**: 7.0+

## Usage

1. Launch the History Page app on your Android device
2. Browse through different historical sections using the navigation buttons
3. Tap on images and text to explore detailed information
4. Use the next/previous buttons to navigate between pages
5. Enjoy learning about various historical topics interactively

## Project Structure

```bash
history-place/
├── app/
│   ├── build.gradle.kts          # App-level build configuration
│   └── src/main/
│       ├── AndroidManifest.xml   # App manifest
│       ├── java/com/example/history_page/
│       │   ├── MainActivity.kt   # Main activity
│       │   ├── FirstBuildActivity.java
│       │   ├── Secondactivity.java
│       │   └── ...               # Other activities
│       └── res/
│           ├── drawable/         # Images and icons
│           ├── layout/           # XML layout files
│           ├── values/           # Strings, colors, themes
│           └── ...
├── gradle/
│   └── wrapper/                  # Gradle wrapper
├── build.gradle.kts              # Project-level build
└── settings.gradle.kts           # Project settings
```

## Technologies Used

- **Language**: Kotlin & Java
- **Framework**: Android SDK
- **Build Tool**: Gradle
- **Architecture**: MVVM (Model-View-ViewModel)
- **UI**: XML Layouts with ConstraintLayout
- **Version Control**: Git

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

### Guidelines

- Follow Kotlin coding standards
- Add tests for new features
- Update documentation as needed
- Ensure compatibility with minimum API level

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
