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
flutter run
```

The `weather` package needs an API key from its data provider. Add yours before running, and grant the location permission when the app asks for it.

## Contact

Mahmoud Soliman · MahmoudSolimanf74@gmail.com
