<h1 align="center">Volume Lock</h1>

<p align="center">
  <strong>No half volume on non-media sliders: either full blast or muted.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Module-LSPosed-8b5cf6?style=for-the-badge&labelColor=1e1e2e" alt="LSPosed" />
  <img src="https://img.shields.io/badge/Version-1.0%20(versionCode%206)-10b981?style=for-the-badge&labelColor=1e1e2e" alt="Version 1.0" />
  <img src="https://img.shields.io/badge/Android-10%2B%20(minSdk%2029)-3ddc84?style=for-the-badge&labelColor=1e1e2e&logo=android&logoColor=white" alt="Android 10+" />
  <img src="https://img.shields.io/badge/Tested%20on-RedMagic%2011%20Pro%20(NX809J)-e11d48?style=for-the-badge&labelColor=1e1e2e" alt="RedMagic 11 Pro" />
  <img src="https://img.shields.io/badge/License-MIT-3b82f6?style=for-the-badge&labelColor=1e1e2e" alt="MIT" />
</p>

<p align="center">
  <a href="#why">Why</a> &bull;
  <a href="#the-rule">The rule</a> &bull;
  <a href="#how-it-works">How it works</a> &bull;
  <a href="#installation">Installation</a> &bull;
  <a href="#logs">Logs</a> &bull;
  <a href="#known-limits">Known limits</a> &bull;
  <a href="#building">Building</a> &bull;
  <a href="#changelog">Changelog</a>
</p>

---

## Why

Phone is not in silent mode, you accidentally drag a slider down, and you miss notifications and calls.
This module frees **media** and reduces every other slider to two values: **max** or **off**.

---

## The rule

| Stream | Ringer mode | Behaviour |
|---|---|---|
| Media (`MUSIC`) | any | **Free** — stepped volume, never touched |
| Ring (`RING`) | Normal | **MAX** |
| Ring (`RING`) | Vibrate / Silent | Untouched |
| Notification (`NOTIFICATION`) | Normal | **MAX** |
| System (`SYSTEM`, `DTMF`) | Normal | **MAX** |
| Alarm (`ALARM`) | any | Dragged to the bottom → **muted** · anything above → **MAX** |

- No intermediate steps on alarm. Because `STREAM_ALARM` min is 1 on this device, "off" is implemented
  as **mute**, not a zero index.
- Vibrate/silent leaves the other three sliders free on purpose.
- Switching back to Normal (ring) snaps those three sliders to **MAX**.
- The hardware volume keys follow the same rule (they take the same path).

---

## How it works

Hooks into two processes: **SystemUI** (panel and control centre) and **System Framework / `system_server`**
(the real audio service). Scope (`xposed_scope`): `android` + `com.android.systemui`.

**`system_server` → `com.android.server.audio.AudioService`**
- `setStreamVolume` · `setStreamVolumeWithAttribution` · `setStreamVolumeForUid` → **before hook**, index is coerced to max/mute
- `adjustStreamVolume` · `adjustStreamVolumeForUid` · `adjustSuggestedStreamVolume` · `adjustSuggestedStreamVolumeForUid` → **after hook**, level is fixed up
- `setRingerModeInt` → **after hook**; if the mode became Normal, RING/NOTIFICATION/SYSTEM/DTMF are forced to max
- Alarm uses `ADJUST_MUTE (-100)` / `ADJUST_UNMUTE (100)`; a `BUSY` `ThreadLocal` guards against re-entrancy.

**`com.android.systemui` → `AudioManager`**
- `setStreamVolume` (before + alarm-mute after) · `adjustStreamVolume` (after)
- `setRingerMode` / `setRingerModeInternal` (after)

**UI side → `VolumeDialogImpl$VolumeSeekBarChangeListener`**
- `onProgressChanged` + `onStopTrackingTouch` → the seekbar snaps to max (alarm: to 0 when dragged to the bottom).
- ZTE's `ColorSeekBarZTE` widget guards `setProgress` with `if (mIsSliding) return;`, so the hook clears
  `mIsSliding` first, then calls `setFinalProgress()` and `setProgress(float, false)`.

Log tag: `VolLock: `

---

## Installation

1. **Install the APK** (`VolumeLock_v1.5.apk`, versionCode 6, signed).
2. Enable the module in LSPosed.
3. Make sure the scope includes **System Framework (android)** and **SystemUI** (they show up under suggested apps).
4. Restart SystemUI (a module is loaded when its process starts):

```bash
su -c "pkill -f '[c]om.android.systemui'"
```

A reboot is required for the `system_server` side.

> The module does not need `pm`/`am` shell commands; installing it is a normal APK install.

---

## Logs

```bash
su -c "logcat -d -v time | grep VolLock"
```

A healthy install prints:

```
VolLock: server hooks OK
VolLock: UI setStreamVolume OK
VolLock: UI setRingerMode OK
VolLock: UI seek listener OK: ...
VolLock: UI snap s=2 prog 154 -> 1500 user=true
```

---

## Known limits

- The slider rule covers the **SystemUI panel and the volume keys**. If a third-party app drives volume through
  its own exotic path, it can slip past the rule.
- On devices where `STREAM_ALARM` min is 1, dragging to the bottom **mutes** instead of writing index 0.
- Vibrate/silent leaves the three sliders free; they snap to max on the way back to Normal.
- Tested only on the RedMagic 11 Pro (NX809J · Android 16 · SystemUI_MFV). On AOSP panels the UI snap hook
  silently does nothing; the server rule still applies.
- This is a volume safety lock: it silences the alarm stream, it does not touch the alarm app itself.

---

## Building

Requirements (Termux): `openjdk-17` `aapt2` `d8` `zipalign` `apksigner`
Plus: `android.jar` (android-34) and `api-82.jar` (legacy Xposed API, **not bundled into the APK**, only `-cp` at compile time).

```bash
bash build.sh
```

`build.sh` order: `aapt2 compile` → `aapt2 link` → `javac -source 8 -target 8` → `d8 --min-api 29` → `zip`
(dex at the root, `assets/xposed_init` path preserved) → `zipalign -p 4` → `apksigner` → `apksigner verify`.

> If `assets/xposed_init` is added with `zip -j` it lands in the APK root and LSPosed will not recognise the
> module — that is why the path is preserved.

---

## Changelog

| Version | versionCode | Notes |
|---|---|---|
| 1.0 | 1 | First attempt — `xposed_init` packaged in the wrong place, LSPosed never loaded it |
| 1.1 | 2 | Packaging fixed (`assets/xposed_init`) |
| 1.2 | 3 | Rule moved into SystemUI (`AudioManager` hooks) |
| 1.3 | 4 | `AudioService` ×10 scale + `NORMAL = 2` + alarm mute fixes |
| 1.4 | 5 | Slider snap hook added |
| **1.0.5** | **6** | `ColorSeekBarZTE.mIsSliding` unlocked, `onStopTrackingTouch` added — **working build** |

Detailed notes: [CHANGELOG.md](CHANGELOG.md)

---

## License

[MIT](LICENSE) — by **Clenix/Kahraman**
