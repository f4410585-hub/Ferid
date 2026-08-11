# Ferid Android App

Bu, Ferid Android uygulamasının kaynak kodudur.

## Build Adımları

### Requirements
- Android Studio
- Android SDK 21+ (minimum)
- Java 11+

### Debug APK Oluşturma

```bash
./gradlew assembleDebug
```

APK şu konumda oluşturulur:
```
app/build/outputs/apk/debug/app-debug.apk
```

### Release APK Oluşturma

```bash
./gradlew assembleRelease
```

APK şu konumda oluşturulur:
```
app/build/outputs/apk/release/app-release.apk
```

## Kurulum (Emülatör/Cihaz)

Debug APK'yı kur:
```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

Uygulamayı çalıştır:
```bash
adb shell am start -n com.example.ferid/.MainActivity
```

## Proje Yapısı

```
Ferid/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/ferid/
│   │   │   │   └── MainActivity.java
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   ├── values/
│   │   │   │   └── mipmap/
│   │   │   └── AndroidManifest.xml
│   │   └── test/
│   ├── build.gradle
│   └── proguard-rules.pro
├── build.gradle
├── settings.gradle
└── README.md
```

## Lisans
Bu proje açık kaynak koddur.
