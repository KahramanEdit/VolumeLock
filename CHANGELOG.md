# Changelog

## 1.5 — versionCode 6 (working build)

- The slider thumb finally snaps: `ColorSeekBarZTE.setProgress` starts with
  `if (mIsSliding) return;`, so snapping while a finger was on the slider was silently ignored.
- `onProgressChanged` + `onStopTrackingTouch` after-hooks; before snapping, `mIsSliding` is cleared,
  then `setFinalProgress(want)` and `setProgress((float) want, false)` are called.
- Alarm: `progress <= 0` → 0, anything above → max.
- Server side (correct since 1.3) unchanged: RING/NOTIFICATION/SYSTEM/DTMF max, ALARM mute/max.

## 1.4 — versionCode 5

- Hooked `VolumeDialogImpl$VolumeSeekBarChangeListener#onProgressChanged` (fromUser).
- Audio level was right, but the slider thumb stayed where you dropped it (root cause found in 1.5).

## 1.3 — versionCode 4

- `AudioService` internal indexes are ×10 (`setStreamVolumeInt(..., 150)` means 15). v1.2 hooked those
  internal methods and wrote 15, dropping the alarm to 1.5 → **internal method hooks removed**.
- Ringer-mode comparison fixed: `NORMAL = 2` (0 = silent, 1 = vibrate); v1.2 compared against 0.
- Alarm: `STREAM_ALARM` min is 1 on this device → "off" = `ADJUST_MUTE (-100)`, "on" = `ADJUST_UNMUTE (100)` + max.
- `adjustSuggestedStreamVolumeForUid` added to the scope; `BUSY` / `ALARM_MUTE` `ThreadLocal` guards.

## 1.2 — versionCode 3

- Rule moved into SystemUI: `AudioManager.setStreamVolume` (before + alarm-mute after),
  `adjustStreamVolume` (after), `setRingerMode` / `setRingerModeInternal` (after).
- Reason: `system_server` sometimes loads no LSPosed modules at all on boot.

## 1.1 — versionCode 2

- Packaging bug fixed: `assets/xposed_init` now keeps its path (`zip -j` was flattening it to the root).
- LSPosed recognised and loaded the module for the first time.

## 1.0 — versionCode 1

- First skeleton: `AudioService` `setStreamVolume*` before / `adjustStreamVolume*` after,
  `VolumeSeekBarChangeListener` snap.
- LSPosed never loaded it (wrong `xposed_init` location).
