<h1 align="center">Volume Lock</h1>

<p align="center">
  <strong>Medya hariç ses sürgülerinde kademe yok: ya tam ses ya kapalı.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Modül-LSPosed-8b5cf6?style=for-the-badge&labelColor=1e1e2e" alt="LSPosed" />
  <img src="https://img.shields.io/badge/Sürüm-1.5%20(versionCode%206)-10b981?style=for-the-badge&labelColor=1e1e2e" alt="Sürüm 1.5" />
  <img src="https://img.shields.io/badge/Android-10%2B%20(minSdk%2029)-3ddc84?style=for-the-badge&labelColor=1e1e2e&logo=android&logoColor=white" alt="Android 10+" />
  <img src="https://img.shields.io/badge/Test-RedMagic%2011%20Pro%20(NX809J)-e11d48?style=for-the-badge&labelColor=1e1e2e" alt="RedMagic 11 Pro" />
  <img src="https://img.shields.io/badge/Lisans-MIT-3b82f6?style=for-the-badge&labelColor=1e1e2e" alt="MIT" />
</p>

<p align="center">
  <a href="#neden">Neden</a> &bull;
  <a href="#kural">Kural</a> &bull;
  <a href="#nasıl-çalışır">Nasıl çalışır</a> &bull;
  <a href="#kurulum">Kurulum</a> &bull;
  <a href="#log">Log</a> &bull;
  <a href="#bilinen-sınırlar">Bilinen sınırlar</a> &bull;
  <a href="#derleme">Derleme</a> &bull;
  <a href="#sürüm-geçmişi">Sürüm geçmişi</a>
</p>

---

## Neden

Telefon sessiz ya da titreşimde değilken yanlışlıkla ses sürgüsünü kısmak → bildirimi/sesi duymamak.
Bu modül paneldeki 4 sürgüden **medyayı serbest bırakır**, kalanları iki değere indirir: **tam ses** veya **kapalı**.

---

## Kural

| Stream | Zil / Titreşim / Sessiz | Davranış |
|---|---|---|
| Medya (`MUSIC`) | — | **Serbest**, kademeli ayarlanır, dokunulmaz |
| Zil (`RING`) | Zil (NORMAL) | **MAX** |
| Zil (`RING`) | Titreşim / Sessiz | Dokunulmaz |
| Bildirim (`NOTIFICATION`) | Zil (NORMAL) | **MAX** |
| Sistem (`SYSTEM`, `DTMF`) | Zil (NORMAL) | **MAX** |
| Alarm (`ALARM`) | Her mod | Sürgü dibe → **kapalı (mute)** · üstü → **MAX** |

- Alarmda ara kademe yok. Cihazda `STREAM_ALARM` min değeri 1 olduğu için "kapalı" = **susturma (mute)**, sıfır seviye değil.
- Titreşim/sessizde diğer 3 sürgü serbest kalır (bilerek dokunulmuyor).
- Zil'e geri dönüldüğünde 3 sürgü otomatik **MAX**'a çekilir.
- Ses tuşları da aynı kurala uyar (aynı yoldan geçiyorlar).

---

## Nasıl çalışır

İki sürece giriyor: **SystemUI** (panel/çubuk) ve **System Framework / `system_server`** (asıl ses servisi).
Kapsam (`xposed_scope`): `android` + `com.android.systemui`.

**`system_server` → `com.android.server.audio.AudioService`**
- `setStreamVolume` · `setStreamVolumeWithAttribution` · `setStreamVolumeForUid` → **beforeHook**, indeks max/mute'a çevrilir
- `adjustStreamVolume` · `adjustStreamVolumeForUid` · `adjustSuggestedStreamVolume` · `adjustSuggestedStreamVolumeForUid` → **afterHook**, seviye düzeltilir
- `setRingerModeInt` → **afterHook**, mod NORMAL'e döndüyse RING/NOTIFICATION/SYSTEM/DTMF max'a çekilir
- Alarm için `ADJUST_MUTE (-100)` / `ADJUST_UNMUTE (100)` kullanılır; `BUSY` (ThreadLocal) ile reentrancy korunur.

**`com.android.systemui` → `AudioManager`**
- `setStreamVolume` (before + alarm mute after) · `adjustStreamVolume` (after)
- `setRingerMode` / `setRingerModeInternal` (after)

**Görsel taraf → `VolumeDialogImpl$VolumeSeekBarChangeListener`**
- `onProgressChanged` + `onStopTrackingTouch` → sürgü max'a (alarm dibe ise 0'a) snap edilir.
- ZTE'nin `ColorSeekBarZTE` widget'ı `setProgress` içinde `if (mIsSliding) return;` koruması yapıyor; snap'ten önce `mIsSliding=false` yapılır, sonra `setFinalProgress()` + `setProgress(float, false)`.

Log etiketi: `VolLock: `

---

## Kurulum

1. **APK'yı kur** (`VolumeLock_v1.5.apk`, versionCode 6, imzalı).
2. LSPosed'de modülü etkinleştir.
3. Kapsamda **System Framework (android)** ve **SystemUI** işaretli olsun (önerilen uygulamalarda kendiliğinden çıkar).
4. SystemUI'yi yeniden başlat (modül süreç başlarken yüklenir):

```bash
su -c "pkill -f '[c]om.android.systemui'"
```

`system_server` tarafı için cihazı yeniden başlatmak gerekir.

> Not: Bu modül `pm`/`am` gibi kabuk komutlarına ihtiyaç duymaz; kurulum normal APK kurulumu gibidir.

---

## Log

```bash
su -c "logcat -d -v time | grep VolLock"
```

Sağlıklı kurulumda görünen satırlar:

```
VolLock: server hooks OK
VolLock: UI setStreamVolume OK
VolLock: UI setRingerMode OK
VolLock: UI seek listener OK: ...
VolLock: UI snap s=2 prog 154 -> 1500 user=true
```

---

## Bilinen sınırlar

- Sürgü kuralı **SystemUI paneli + ses tuşları** için geçerli. Üçüncü parti uygulamaların kendi ses kontrolleri kendi yollarını kullanırsa (nadiren) kural dışı kalabilir.
- `STREAM_ALARM` min = 1 olan cihazlarda "dibe çekmek" **mute** yapar; tamamen 0 seviye yazılmaz.
- Titreşim/sessizde 3 sürgü serbesttir; Zil'e geçişte max'a çekilir.
- Yalnızca RedMagic 11 Pro (NX809J · Android 16 · SystemUI_MFV) üzerinde test edildi. AOSP paneli kullanan cihazlarda UI snap hook'u sessizce devre dışı kalır, sunucu kuralı yine çalışır.
- Modül bir "ses güvenlik kilidi"dir; alarmın kendisini susturur ama **alarm uygulamasını** değiştirmez.

---

## Derleme

Gerekenler (Termux): `openjdk-17` `aapt2` `d8` `zipalign` `apksigner`
Ayrıca: `android.jar` (android-34) ve `api-82.jar` (legacy Xposed API, **APK'ya gömülmez**, sadece derleme anında `-cp`).

```bash
bash build.sh
```

`build.sh` sırası: `aapt2 compile` → `aapt2 link` → `javac -source 8 -target 8` → `d8 --min-api 29` → `zip` (dex köke, `assets/xposed_init` yolunu koruyarak) → `zipalign -p 4` → `apksigner` → `apksigner verify`.

> `assets/xposed_init` dosyası `zip -j` ile eklenirse APK köküne düşer ve LSPosed modülü tanımaz — bu yüzden yol korunarak eklenir.

---

## Sürüm geçmişi

| Sürüm | versionCode | Not |
|---|---|---|
| 1.0 | 1 | İlk deneme — `xposed_init` yanlış yere paketlendi, LSPosed modülü hiç yüklemedi |
| 1.1 | 2 | Paketleme düzeltildi (`assets/xposed_init`) |
| 1.2 | 3 | Kural SystemUI içine taşındı (`AudioManager` hook'ları) |
| 1.3 | 4 | `AudioService` ×10 ölçek + `NORMAL = 2` + alarm mute düzeltmeleri |
| 1.4 | 5 | Sürgü snap hook'u eklendi |
| **1.5** | **6** | `ColorSeekBarZTE.mIsSliding` kilidi açıldı, `onStopTrackingTouch` eklendi — **çalışan sürüm** |

Ayrıntılı notlar: [CHANGELOG.md](CHANGELOG.md)

---

## Lisans

[MIT](LICENSE) — yapan: **Clenix/Kahraman**
