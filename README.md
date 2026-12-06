# Weather App · Flutter + BLoC

A weather app that finds your location and shows the current conditions, sunrise and sunset, and the day's high and low.

<p align="center">
  <img src="screenshot-01.jpg" width="230" alt="Current weather" />
  <img src="screenshot-02.jpg" width="230" alt="Weather details" />
</p>

## Features

- Detects the phone's location and loads weather for it
- Current temperature and condition with a matching illustration
- Sunrise, sunset, daily maximum and minimum
- Greeting that changes with the time of day
- Gradient background that follows the weather

## Built with

| Area | Choice |
| :--- | :--- |
| State | `flutter_bloc` + `equatable` |
| Weather data | `weather` package |
| Location | `geolocator` |
| Formatting | `intl` |
| Misc | `init`, `package_info_plus` |

## Project layout

```
lib/
├── bloc/       # weather cubit, state and events
├── screens/
└── main.dart
```

## Run it

```bash
git clone https://github.com/MahmoudSolimanf74/WeatherApp.git
cd WeatherApp
flutter pub get
flutter run --dart-define-from-file=config.local.json
```

Create `config.local.json` in the project root with your own OpenWeather API key:

```json
{"OPENWEATHER_API_KEY": "YOUR_NEW_KEY"}
```

This local file is gitignored. Do not commit real credentials. Revoke any previously exposed key at the provider before using a replacement. The app reads the value at build time with `String.fromEnvironment`. Values compiled into a mobile app are not a secure secret store; use a backend proxy and provider restrictions when production use needs that protection. Grant location permission when the app asks for it.

## Contact

Mahmoud Soliman · MahmoudSolimanf74@gmail.com
