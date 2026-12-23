# Aytar

An Android app for museum visitors: find a museum, read about it, see where it is on a site map, buy tickets with an in-app wallet and leave comments. Written in Kotlin with Firebase as the backend.

> **Status:** unfinished. This is the last version of the project and it is no longer under active development. [TODO: add when and why it was built, e.g. course, competition or personal project]

## Screenshots

The images in [`Arayüz/`](Arayüz) are the UI designs the app was built from.

| Home | Museum search | Museum detail and comments |
|---|---|---|
| <img src="Arayüz/AnaEkran.png" width="220"> | <img src="Arayüz/MüzeAra.png" width="220"> | <img src="Arayüz/MüzeAraDetay_Yorum.png" width="220"> |

| Site map | Wallet top-up | Profile |
|---|---|---|
| <img src="Arayüz/KrokiGörüntüleme.png" width="220"> | <img src="Arayüz/ParaYükle.png" width="220"> | <img src="Arayüz/ProfilEkranı.png" width="220"> |

More screens: [splash](Arayüz/Açılış%20Ekranı.png), [login](Arayüz/Giriş.png), [add account](Arayüz/HesapEkle.png), [account history](Arayüz/Hesap+Geçmiş.png), [purchase history](Arayüz/SatınAL+Geçmiş.png), [settings](Arayüz/Değişiklik.png), [site map example](Arayüz/KrokiOrnek.png).

[TODO: add screenshots or a short screen recording of the app running on a phone]

## Features

- Email and password sign-up and login with Firebase Authentication, plus password reset by email
- Museum search with images loaded from Firebase Storage (Glide)
- Museum detail page with description, photos, video and visitor comments
- Site map ("kroki") view that shows where a museum is inside a complex
- Virtual wallet: top up a balance, buy tickets or products, view purchase history
- Profile page with profile picture and settings
- Interface in Turkish, English, German and French
- Crash reporting with Firebase Crashlytics

## Tech stack

| Area | Tools |
|---|---|
| Language | Kotlin |
| UI | Android Views with View Binding, Material Components, Navigation component (fragments) |
| Architecture | Activities and fragments, AndroidX Lifecycle (LiveData, ViewModel) |
| Backend | Firebase Authentication, Realtime Database, Storage, Analytics, Crashlytics |
| Images | Glide |
| Build | Gradle 7.0, compileSdk 33, minSdk 26 |

## Project structure

```
app/src/main/
├── java/com/gkaan/aytar/
│   ├── MainActivity.kt, LoginActivity.kt, SignActivity.kt   # entry and authentication
│   ├── MainMenuActivity.kt                                   # home screen
│   ├── MuzeActivity.kt, MuzeAraFragment.kt, muzeDetayFragment.kt  # museums
│   ├── HaritaSistemiActivity.kt, HaritaSistemiFragment.kt    # site map
│   ├── SanalParaActivity.kt, ParaYukleFragment.kt, HesapGecmisFragment.kt  # wallet
│   ├── SatinAlMuzeFragment.kt, SatinAlmaBasariliFragment.kt  # purchases
│   ├── ProfilActivity.kt, ProfilFragment.kt, AyarlarFragment.kt  # profile and settings
│   └── LanguageManager.kt                                    # in-app language switch
└── res/
    ├── layout/       # screens
    ├── navigation/   # navigation graphs
    └── values-*/     # translations (tr, en, de, fr)
```

## Getting started

Requirements: Android Studio, JDK 8 or newer, and your own Firebase project.

1. Clone the repository and open it in Android Studio.
2. Create a Firebase project, add an Android app with the package name `com.gkaan.aytar`, and enable Authentication (email/password), Realtime Database and Storage.
3. Download your `google-services.json` and put it in `app/`.
4. Run the app on a device or emulator with Android 8.0 (API 26) or newer.

[TODO: describe the Realtime Database and Storage structure the app expects (museum records, image paths), or add a sample export]

## What I learned

[TODO: a few lines on what you learned building this, e.g. Firebase, navigation, multi-language support]

## License

[TODO: choose a license, e.g. MIT]
