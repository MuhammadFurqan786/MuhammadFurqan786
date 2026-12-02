# Muhammad Furqan

**Mobile Engineer — Android (Kotlin) & Flutter** · Lahore, Pakistan · Open to remote

I take mobile products from an empty repo to a production release: architecture,
implementation, API layer, tests, CI, store release, and the maintenance after.
Seven years of it — four of them fully remote for a UK client.

Most of my work is under NDA, so what you can see here is the architecture I
bring to it, written out in full in [**quake-watch**](https://github.com/MuhammadFurqan786/quake-watch).

---

### Shipped to production

| App | Platform | Role |
|---|---|---|
| [Super Stars by Petrolube](https://play.google.com/store/apps/details?id=com.scraperrs.petrominstars) | Flutter — iOS & Android | Sole developer. Loyalty platform: QR invoice scanning, four-tier progression, rewards store, campaigns. ~42k lines, 13 feature modules. |
| [Super Rangers](https://play.google.com/store/apps/details?id=com.scraperrs.superrangers) | Flutter — iOS & Android | Primary developer. Field operations: route planning, shop visits, proof-of-delivery capture. ~33k lines, Bitbucket CI/CD with staged Play rollout. |
| [Centropix](https://play.google.com/store/apps/details?id=com.centropix.centropixapp) | Android | 5,000+ installs. |
| [AQUADAR](https://play.google.com/store/apps/details?id=com.aquadar.waterpurification) | iOS & Android | Water filtration product app. |
| [Learnicity](https://play.google.com/store/apps/details?id=com.learnicity) | Android | Learning app. |

Plus 20+ Android apps delivered for international clients at SokolDev, and
contributions to apps with 4M+ downloads earlier on.

---

### Open source

**[quake-watch](https://github.com/MuhammadFurqan786/quake-watch)** — Live USGS
earthquake feed in Flutter. Written as a readable reference for how I structure
an app rather than as a toy:

- Feature-first Clean Architecture — `domain` imports nothing from `data` or `presentation`
- Sealed `Result<T>` and `Failure`, so repositories never throw and a missed error path is a compile error
- Riverpod notifiers with sealed states; the feed watches only the fields that select a feed file
- Offline cache that degrades to stale data behind a banner instead of an error screen
- English and Arabic with RTL, light and dark themes
- **43 tests** covering the error paths, and GitHub Actions running format, analyze and test on every push

Smaller Android pieces: **[AudioPlayer](https://github.com/MuhammadFurqan786/AudioPlayer)**
(Media3 + Compose) · **[CryptoCurrencyApp](https://github.com/MuhammadFurqan786/CryptoCurrencyApp)**
(Compose + Clean Architecture + DI) · **[RockPaperScissor](https://github.com/MuhammadFurqan786/RockPaperScissor_Android)**
(Compose + MVVM)

---

### What I work with

**Flutter** — Dart, Riverpod, freezed, go_router, Dio, localisation with RTL
**Android** — Kotlin, Java, Jetpack Compose, Coroutines, Flow, Navigation, Paging, Media3
**Architecture** — MVVM, Clean Architecture, Repository Pattern, SOLID
**Backend & integrations** — REST, Retrofit, OkHttp, Firebase, FCM, AWS, JWT/OAuth, Google Maps, BLE
**Quality & delivery** — JUnit, Espresso, `flutter_test`, Gradle, Jenkins, Bitbucket Pipelines, GitHub Actions, Play Store releases
**Also** — iOS (Swift), LLM/Vision integration in mobile apps, OCR, ASR/TTS, TensorFlow Lite, OpenCV

---

### Contact

[chmfurqan3@gmail.com](mailto:chmfurqan3@gmail.com) · [LinkedIn](https://linkedin.com/in/muhammadfurqan786)

Currently at Scraperrs Lab. Open to remote roles — contract or full-time, any timezone.
