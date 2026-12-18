# PhonePad

Use your iPhone as the mouse, keyboard and remote screen of your computer.

https://github.com/user-attachments/assets/03121b01-74e9-431f-ac3c-bf9a1dab97cc

22-second demo of the current interface on Linux. [Download the video](media/phonepad-demo.mp4).

## What it does

- Moves the cursor, scrolls and sends multi-touch gestures.
- Sends text, dictation and keyboard shortcuts.
- Syncs text between the iPhone and computer clipboards.
- Shows the screen in portrait and landscape.
- Sends photos and files, and can paste them into the focused app. From any app, Share > "Enviar a Phonepad" sends them to the computer.

## Status

PhonePad is in testing. The iPhone app needs manual install and signing; it is not on the App Store yet. Linux with GNOME is the main target. Builds for Apple Silicon Macs and Windows x64 exist but are not validated on real machines yet.

[Install and requirements](docs/instalacion.md).

## Stack

| Part | Tech |
| --- | --- |
| iPhone app | React Native, Expo, TypeScript |
| Computer server | Go |
| Video | WebRTC; Python, GStreamer and PipeWire on Linux |
| Linux gestures | libinput, uinput |
| Connection | Tailscale, HTTPS |

[Structure and development](docs/desarrollo.md).

## Issues

Report bugs or ideas in [Issues](https://github.com/lucasscognamiglio9/phonepad/issues), with your computer's OS and iOS version.
