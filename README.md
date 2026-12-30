# weatherApp

Simple Android weather app built with Kotlin and Jetpack Compose for a Visual Programming assignment, using the OpenWeather API.

## Tech Stack

- Kotlin with Jetpack Compose (Material 3, Navigation Compose, Material Icons Extended)
- Android Gradle (`compileSdk = 36`, `minSdk = 24`, `targetSdk = 36`, Java 11)
- Architecture: ViewModel (`lifecycle-viewmodel-compose`), Repository pattern, manual DI (`AppContainer`)
- Networking: Retrofit 2.9.0, OkHttp 4.11.0, Gson converter, OkHttp logging interceptor 4.12.0
- Images, storage, and async: Coil Compose 2.4.0, DataStore Preferences 1.0.0, Kotlinx Coroutines Android 1.7.3

## Project Structure

```text
app/src/main/java/com/example/weatherapp/
├── MainActivity.kt
├── data/
│   ├── container/AppContainer.kt
│   ├── dto/                # Clouds, Coord, Main, Rain, Sys, Weather, WeatherResponse, Wind
│   ├── repository/WeatherRepository.kt
│   └── service/WeatherApiService.kt
└── ui/
    ├── model/WeatherModel.kt
    ├── theme/              # Color, Theme, Type
    ├── view/               # SunCardView, WeatherMetricCard, WeatherView
    └── viewmodel/WeatherViewModel.kt
```

## Setup and Run

1. Clone the repository (default branch: `master`):
   ```bash
   git clone https://github.com/E-Fredrik/weatherApp.git
   cd weatherApp
   ```
2. Open the project in Android Studio and let Gradle sync, or build from the command line using the included Gradle wrapper:
   ```bash
   ./gradlew assembleDebug
   ```
3. Provide your OpenWeather API key where required by `WeatherApiService.kt` / `WeatherRepository.kt`. (Exact API key configuration is not specified in the cached Gradle manifests.)
4. Run the app on an emulator or device running Android API 24 or higher.

## Tests

```bash
./gradlew test
```

Example unit and instrumented test files live in `app/src/test/` and `app/src/androidTest/`.
