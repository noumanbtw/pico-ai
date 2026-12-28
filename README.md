# Pico

Pico is an offline-first AI assistant for Android. It runs local GGUF language
models on-device, with voice, memory, optional web research, and offline image
generation support.

## Download

- **Pico-v1.0.apk** — version 1.0 (versionCode 1)
- Package: `com.aistudio.picoai.mnbvxz`
- Size: 69,234,917 bytes (~66 MB)
- SHA-256: `d4426a5429b04f21be8e15a625e0f027a542201971810a35580aa693307b28eb`
- Minimum Android: API 24 (Android 7.0) · Target API 37
- Native code: arm64-v8a (main), armeabi-v7a, x86, x86_64

## Features

- **Offline chat with local GGUF models** — built-in model picker with presets
  across the Llama 3.2, Qwen 2.5 / Qwen3, Gemma-3, Dolphin 3.0, Hermes 3 and
  Josiefied families, in sizes from ~0.5B to 3B parameters, including
  abliterated/uncensored variants. Pick a model that fits your phone's RAM.
- **Voice** — microphone input and text-to-speech replies, with voice and
  language settings.
- **Memory** — automatic memory extraction and editable stored memories, with
  chat/memory export.
- **Web research (optional)** — when enabled, Pico can fetch live web sources
  and cite them in answers. Offline chat works without it.
- **Image generation** — offline Stable Diffusion support via a native engine
  (`libpico_sd.so`); choose a `.gguf` or `.safetensors` image model file.
  An online image option is also present.
- **Background model downloads** — downloads run in a foreground service with
  progress notifications, so they continue while you use other apps.
- **Tuning controls** — temperature, context length, threads, mmap, chat
  template, themes and haptics.

## Install notes

1. Download `Pico-v1.0.apk` and allow installation from your browser/files app
   when Android asks.
2. Models are **not bundled** in the APK — download one in-app on first run
   (Wi-Fi recommended; models are hundreds of MB to a few GB).
3. On low-RAM phones, start with a 0.5B–1B model. 3B models need roughly
   6 GB+ RAM to run comfortably.
4. If you previously installed a differently-signed build of Pico, Android
   will refuse to install over it (signature mismatch). Uninstall the old
   build first — note this deletes its local data and downloaded models.

## Test-build warning

This is a **test/debug build**, not a Play Store release:

- The manifest has `debuggable=true` and `allowBackup=true`.
- It is signed with a self-signed certificate (`CN=Pico`), so Android will
  show the usual sideloading warnings.
- It has not been runtime-tested on a physical device in this packaging pass;
  static verification only (signature, alignment, manifest, package identity).

Install it only if you are comfortable sideloading test builds.

## Permissions

| Permission | Why |
| --- | --- |
| `INTERNET` | Model downloads, optional web research, online image option |
| `ACCESS_NETWORK_STATE` | Detect connectivity / Wi-Fi warnings |
| `RECORD_AUDIO` | Voice input |
| `POST_NOTIFICATIONS` | Download progress notifications |
| `FOREGROUND_SERVICE` + `FOREGROUND_SERVICE_DATA_SYNC` | Background model downloads |
| `WAKE_LOCK` | Keep downloads/inference running |
| `VIBRATE` | Haptics |

## License

All rights reserved. The bundled model presets are third-party models with
their own licenses — check each model's license before commercial use.


## Download Pico v1.0

Download all 4 parts from this repository (Pico-v1.0.apk.part00 to part03), then join them into one file:

Windows: copy /b Pico-v1.0.apk.part00+Pico-v1.0.apk.part01+Pico-v1.0.apk.part02+Pico-v1.0.apk.part03 Pico-v1.0.apk

Mac/Linux: cat Pico-v1.0.apk.part00 Pico-v1.0.apk.part01 Pico-v1.0.apk.part02 Pico-v1.0.apk.part03 > Pico-v1.0.apk

SHA-256 of joined Pico-v1.0.apk: d4426a5429b04f21be8e15a625e0f027a542201971810a35580aa693307b28eb
