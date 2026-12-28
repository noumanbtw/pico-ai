# Pico

Pico is an offline-first AI assistant for Android. It runs local GGUF language models on-device, with voice, memory, optional web research, and offline image generation support.

## Download

- **[Download Pico-v1.0.apk](https://drive.google.com/file/d/1WO-xyibBDmYUoPPZOu4jOmnYqDXwSXYp/view?usp=drivesdk)** — version 1.0 (versionCode 1)
- Package: `com.aistudio.picoai.mnbvxz`
- Size: 69,234,917 bytes (~66 MB)
- SHA-256: `d4426a5429b04f21be8e15a625e0f027a542201971810a35580aa693307b28eb`
- Minimum Android: API 24 (Android 7.0) · Target API 37
- Native code: arm64-v8a (main), armeabi-v7a, x86, x86_64

## Features

- **Offline chat with local GGUF models** — built-in model picker with presets across the Llama 3.2, Qwen 2.5 / Qwen3, Gemma-3, Dolphin 3.0, Hermes 3 and Josiefied families, in sizes from ~0.5B to 3B parameters, including abliterated/uncensored variants. Pick a model that fits your phone's RAM.
- **Voice** — offline speech-to-text (Whisper) and text-to-speech, so you can talk to Pico without a connection.
- **Persistent memory** — Pico remembers facts across conversations.
- **Web research (optional, online)** — search, fetch and extract pages when a connection is available, then reason over the results locally.
- **Offline image generation** — on-device Stable Diffusion support (add a model from Settings).
- **Model manager** — download, import, switch and delete GGUF models from within the app.
- **Background inference** — generation keeps running via a foreground service when you leave the app.

## Getting started

1. Download and install `Pico-v1.0.apk` (see Download above).
2. On first launch, download a model from the model picker (internet needed once), or import your own `.gguf` file.
3. Chat offline. Larger models need more RAM and storage — start small (1B–3B, Q4) on most phones.

## Requirements

- Android 7.0 (API 24) or newer; a 64-bit device is strongly recommended.
- Enough free storage for the APK plus at least one model (models range from a few hundred MB to several GB).
- Enough RAM for the model you choose.

## Privacy

Chat, memory and inference run on your device. Network access is used only for features you trigger, such as downloading models or web research.

## Status

Test build (v1.0). Expect rough edges; please report issues with your device model, Android version and the model you used.
