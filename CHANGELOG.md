# Changelog

## 1.5 — versionCode 6 (working build)

- Slider thumb now snaps together with the actual volume level (previously only the audio level was
  corrected while the thumb stayed where it was released).
- Alarm: dragged to the bottom → mute, anything above → max.
- Audio-service side (correct since 1.3) unchanged.

## 1.4 — versionCode 5

- Panel-side slider handling added (first attempt); the audio level was right, the thumb lagged behind.

## 1.3 — versionCode 4

- Fixed the audio level scale: the framework audio service works on a ×10 scale, so writing raw
  policy values made the alarm drop far too low. Internal level handling removed again.
- Fixed ringer-mode comparison (silent / vibrate / normal were being mixed up).
- Alarm: "off" is now implemented as mute, because the alarm stream minimum is 1 on this device.
- Added guards against re-entrant updates.

## 1.2 — versionCode 3

- Rule moved into the SystemUI side, because the framework audio service sometimes loads no
  modules at all on boot.

## 1.1 — versionCode 2

- Packaging bug fixed; LSPosed recognised and loaded the module for the first time.

## 1.0 — versionCode 1

- First skeleton — at this point the module was never loaded.
