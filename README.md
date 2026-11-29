# JerGroundStation (JerGS)

Ground control station for MAVLink drones and robots, written in Flutter.

The Flutter source is not public. This repository has the docs, and the
Windows build is on the Releases page.

## Download

Get `JerGroundStation-1.0.0-windows-x64.zip` from
[Releases](https://github.com/Jerfynn/JerGroundStation/releases/latest), unzip
it and run `JerGroundStation.exe`. Keep the `.exe` in the same folder as the
`.dll` files and `data/`.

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
