# JerGroundStation (JerGS)

Ground control station for MAVLink drones and robots, written in Flutter.

This repository currently holds the **Windows release build** only. The Flutter
source is not published here yet.

## Running the build

Download or clone the repo and run `JerGroundStation.exe`. Keep it next to the
`.dll` files and the `data/` folder; it will not start on its own.

## What it does

- Live attitude, GPS, battery, altitude and speed from the vehicle
- Connects over UDP (auto or manual IP/port) or a serial telemetry radio
- Map view with waypoint missions, upload and download
- Vehicle setup: motor test, accel/gyro/compass/level calibration,
  parameter editor, failsafes and geofence
- Dark, high-contrast UI for use outdoors

## Built with

Flutter 3.10+, Riverpod, `dart_mavlink`, `flutter_libserialport`,
`flutter_map`.

## Docs

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): how the app is layered
- [docs/PROJECT_STRUCTURE.md](docs/PROJECT_STRUCTURE.md): source layout
- [docs/build_process.md](docs/build_process.md): building a Windows release
