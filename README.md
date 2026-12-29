# PhoneWheel

### Turn your Android phone into a wireless racing wheel for PC games.

PhoneWheel turns a compatible Android phone into a Bluetooth HID game controller. Use motion input to steer, touchscreen pedals for throttle and brake, and on-screen buttons for shifting and handbrake.

It is built for the simple setup: **phone → Bluetooth → Windows → game**. No Wi-Fi, mobile hotspot, USB cable, internet connection during play, or separate PC receiver is required.

## Download

**[Download PhoneWheel v1.0 for Android](https://github.com/sanjayk060605/SANJAY-K/releases/download/V1.0/PhoneWheel.apk)**

Download the APK to your phone, install it, and follow the pairing steps below.

## What it does

- Motion-based steering, with a gyroscope when available and an accelerometer fallback.
- Steering adjustments for rotation range, centre, inversion, dead zone and smoothing.
- Separate progressive touchscreen accelerator and brake.
- Gear up, gear down and handbrake buttons.
- Direct Bluetooth HID connection to a compatible Windows PC.

The app requires **Android 9 or newer** and a phone whose Android firmware exposes the **Bluetooth HID Device** profile. Bluetooth support by itself does not guarantee that profile is available.

## Connect to Windows

1. Download and install the APK on your Android phone. Android may ask you to allow installation from your browser or file manager.
2. Turn on Bluetooth on both the phone and Windows PC. Allow the app's Nearby devices permission when prompted.
3. Open PhoneWheel and tap **PAIR**.
4. On Windows, open **Settings → Bluetooth & devices → Add device → Bluetooth** and select the PhoneWheel device when it appears.
5. Once paired, return to the app and tap **CONNECT**. The app should show the connected PC.

You normally only need to pair once. On later sessions, turn on Bluetooth and tap **CONNECT**.

## Use it in LibreCorsa and other games

First check that Windows receives the controller:

1. Press **Win + R**, enter `joy.cpl`, and press Enter.
2. Open the controller's **Properties** page.
3. Move the phone to steer, press the accelerator and brake separately, and test the buttons.

Then open the game's controller settings and bind steering, throttle, brake and buttons to the detected gamepad. In LibreCorsa, select the gamepad/controller input option and map the available axes and buttons.

PhoneWheel is intended for PC games and simulators that accept a **standard Bluetooth HID gamepad**. Browser-based simulators also depend on the browser exposing that controller through the Gamepad API. Titles that accept only a different controller standard, or expect a specific Xbox/XInput device, may need extra input mapping and may not work directly. Compatibility is not guaranteed for every game or phone.

## App details

| Item | Value |
|---|---|
| App name | Phone Wheel |
| Version | 1.0 |
| Android package | `in.phonewheel` |
| Minimum Android version | Android 9 (API 28) |
| Connection | Bluetooth HID |
| Internet permission | Not requested by this APK |

The APK requests Bluetooth permissions and vibration permission. It does not request internet, location, camera or microphone permissions.

## Troubleshooting

- **“This phone does not offer the Bluetooth HID Device profile”** — the phone's Android firmware is not exposing the required profile. This cannot be fixed by changing a Windows setting.
- **PC cannot find the controller** — keep the app open, tap **PAIR** again, and restart Bluetooth on both devices.
- **Windows pairs but the game sees no controls** — check `joy.cpl` first. If Windows receives the inputs but the game does not, the game may not support generic Bluetooth HID controllers.
- **Steering direction or feel is wrong** — use the steering settings to adjust centre, inversion, rotation range, dead zone and smoothing.

## Release notes

This repository currently contains the **signed v1.0 APK**. It is a binary release; Android Studio source code is not included. The APK has not been independently tested across every Android model, Windows PC or simulator, so please verify the controller axes on your own setup before relying on it.

**Project by Sanjay K.** The repository is public for people to download the app. Visitors can fork or download their own copy; those copies do not change this original repository.
