# Radar Haritasi TR

Turkiye genelinde guzergah uzerindeki radar kameralari, trafik kontrol noktalari ve hiz koridorlarini gosteren Android uygulamasi.

## Ozellikler

- **Guzergah Olusturma** — Baslangic ve varis il/ilce secilerek guzergah olusturulur
- **Harita Gorsellestirme** — Guzergah ve radar noktalari OpenStreetMap uzerinde gosterilir
- **GPS Takibi** — Canli konum takibi ile radar noktalarina yaklasma uyarisi
- **Hiz Koridorlari** — Guzergah uzerindeki hiz koridorlari turuncu cizgi ile isaretlenir
- **Il Bazli Ozet** — Her il icin radarli ve radarsiz trafik uygulamasi sayilari listelenir
- **Karanlik Tema** — Sistem temasina uyumlu acik/koyu tema destegi

## Teknik Yapi

| Katman | Teknoloji |
|--------|-----------|
| Dil | Kotlin |
| Min SDK | 24 (Android 7.0) |
| Target SDK | 35 |
| Harita | osmdroid (OpenStreetMap) |
| Ag | Retrofit + OkHttp |
| Konum | Google Play Services Location |
| Reklam | Google AdMob (Banner) |
| Mimari | MVVM (ViewModel + StateFlow) |
| UI | Material Design 3, View Binding |

## Kurulum

1. Projeyi klonlayin:
   ```
   git clone <repo-url>
   ```

2. Android Studio'da acin (Arctic Fox veya uzeri)

3. Gradle sync yapin ve calistirin:
   ```
   ./gradlew assembleDebug
   ```

## Proje Yapisi

```
app/src/main/java/com/aob/radarharitasitr/
├── MainActivity.kt        — Ana ekran, harita ve form
├── MainViewModel.kt       — Veri katmani, API cagrilari
├── SettingsActivity.kt    — Ayarlar (tema, uyari mesafesi)
├── AboutActivity.kt       — Hakkinda sayfasi
├── AlertService.kt        — GPS takip foreground servisi
└── ...                    — Model ve yardimci siniflar
```

## Izinler

- `INTERNET` — Radar verileri ve harita kutucuklari
- `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` — GPS takibi
- `FOREGROUND_SERVICE_LOCATION` — Arka planda konum takibi
- `POST_NOTIFICATIONS` — Radar yaklasim bildirimleri (Android 13+)

## AdMob Entegrasyonu

- Uygulama ID: `ca-app-pub-8091824478813991~4249968247`
- Banner Reklam Birimi: `ca-app-pub-8091824478813991/5135106285`
- Yerlesim: Ana ekranin altinda sabit banner

## Lisans

Tum haklar saklidir.
