# Frez fork of flutter_blue_plus 1.x

Branch `frez-1.x` starts at upstream `da4b13c` (Release 1.36.8), the last
BSD-3 release. Upstream 2.x is under the FlutterBluePlus License, so changes
here are written independently and 2.x code is not copied in.

Package versions at the base: flutter_blue_plus 1.36.8, platform_interface
7.0.0, android 7.0.4, darwin 7.0.3, linux 7.0.3, web 7.0.2.

## Changes on top of 1.36.8

- darwin: `Package.swift` depends on `FlutterFramework`, as Flutter's Swift
  Package Manager guide for plugin authors requires. Needs Flutter 3.41+.
- darwin: `didReadRSSI` no longer throws when CoreBluetooth passes a nil RSSI.

## Using it

`flutter_blue_plus` pins its platform packages to pub.dev versions, so the app
overrides every package to this repository:

```yaml
dependency_overrides:
  flutter_blue_plus:
    git: {url: https://github.com/kdhfred/flutter_blue_plus, ref: frez-1.x, path: packages/flutter_blue_plus}
  flutter_blue_plus_platform_interface:
    git: {url: https://github.com/kdhfred/flutter_blue_plus, ref: frez-1.x, path: packages/flutter_blue_plus_platform_interface}
  flutter_blue_plus_android:
    git: {url: https://github.com/kdhfred/flutter_blue_plus, ref: frez-1.x, path: packages/flutter_blue_plus_android}
  flutter_blue_plus_darwin:
    git: {url: https://github.com/kdhfred/flutter_blue_plus, ref: frez-1.x, path: packages/flutter_blue_plus_darwin}
  flutter_blue_plus_linux:
    git: {url: https://github.com/kdhfred/flutter_blue_plus, ref: frez-1.x, path: packages/flutter_blue_plus_linux}
  flutter_blue_plus_web:
    git: {url: https://github.com/kdhfred/flutter_blue_plus, ref: frez-1.x, path: packages/flutter_blue_plus_web}
```
