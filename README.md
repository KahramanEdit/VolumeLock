<h1 align="center">Volume Lock</h1>

<p align="center">
  <strong>No half volume on non-media sliders: either full blast or muted.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Module-LSPosed-8b5cf6?style=for-the-badge&labelColor=1e1e2e" alt="LSPosed" />
  <img src="https://img.shields.io/badge/Version-1.5%20(versionCode%206)-10b981?style=for-the-badge&labelColor=1e1e2e" alt="Version 1.5" />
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

- No intermediate steps on alarm. Because the alarm stream minimum is 1 on this device, "off" is
  implemented as **mute**, not a zero index.
- Vibrate/silent leaves the other three sliders free on purpose.
- Switching back to Normal (ring) snaps those three sliders to **MAX**.
- The hardware volume keys follow the same rule (they take the same path).

---

## How it works

The module sits in two places: the volume panel (**SystemUI**) and the framework audio service.
Whenever a slider or a volume key asks for a level, the requested level is checked against the rule
above and replaced with **max** or **off** before it is applied — the panel and the audio service
always end up agreeing on the same value.

- Non-media streams are coerced to max/mute.
- Media is passed through untouched.
- Switching the ringer mode back to Normal re-applies the rule to the other sliders.
- Alarm "off" is handled as mute, since index 0 does not exist on this device.

No system files are modified. Disabling the module and restarting SystemUI is enough to go back.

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

A reboot is required for the framework audio side.

> The module does not need `pm`/`am` shell commands; installing it is a normal APK install.

---

## Logs

```bash
su -c "logcat -d -v time | grep VolLock"
```

A healthy install prints a short "hooks OK" block followed by snap lines whenever a slider is
corrected.

---

## Known limits

- The slider rule covers the **SystemUI panel and the volume keys**. If a third-party app drives volume through
  its own exotic path, it can slip past the rule.
- On devices where the alarm stream minimum is 1, dragging to the bottom **mutes** instead of writing index 0.
- Vibrate/silent leaves the three sliders free; they snap to max on the way back to Normal.
- Tested only on the RedMagic 11 Pro (NX809J · Android 16 · SystemUI_MFV). On AOSP panels the panel-side
  correction may not apply; the audio-service rule still does.

---

## Changelog

| Version | versionCode | Notes |
|---|---|---|
| 1.0 | 1 | First attempt — module packaging bug, LSPosed never loaded it |
| 1.1 | 2 | Packaging fixed |
| 1.2 | 3 | Rule moved into SystemUI |
| 1.3 | 4 | Audio level scale + ringer mode + alarm mute fixes |
| 1.4 | 5 | Slider snap added |
| **1.5** | **6** | Slider snap fixed — **working build** |

Detailed notes: [CHANGELOG.md](CHANGELOG.md)

---

## License

[MIT](LICENSE) — by **Clenix/Kahraman**
