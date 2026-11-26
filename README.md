# ZodiakCamera

An iOS app to watch and control a home IP camera that exposes a CGI API (`videostream.cgi`, `snapshot.cgi`, `camera_control.cgi`).

## Features

- Live video stream and snapshots.
- Pan and tilt with an on-screen joystick.
- Arc sliders for brightness, saturation and hue; IR night mode and image flip; settings are sent with `camera_control.cgi`.
- PIN-code lock with Face ID / Touch ID; the PIN is kept in the Keychain.
- Camera settings form (host, port, login, password).
- Onboarding hints and a card-style presentation for panels.

## Structure

| Folder | Contents |
|---|---|
| `AuthScene` | PIN pad, biometric authentication, PIN storage |
| `CameraScene` | Stream, camera API, joystick, arc sliders, control panel |
| `SettingsScene` | Camera connection settings |
| `CardPresentationController` | Custom card-style modal presentation |

## Running

```sh
pod install
open ZodiakCamera.xcworkspace
```

Dependencies: Eureka (forms), KeychainSwift, SwiftGen, Instructions (onboarding hints).
