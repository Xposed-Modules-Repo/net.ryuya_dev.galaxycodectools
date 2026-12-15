# Galaxy Codec Tools

[Source, documentation and support](https://github.com/OneUI-Mods/GalaxyCodecTools) · [English guide](https://github.com/OneUI-Mods/GalaxyCodecTools/blob/main/README.en.md)

[Download the signed APK](https://github.com/OneUI-Mods/GalaxyCodecTools/releases/latest)

Galaxy Codec Tools extends Bluetooth audio on Snapdragon-based Samsung Galaxy devices running Android 14 or later (One UI 6.1–9, `arm64-v8a`). It requires Vector with libxposed API 102 and native hook support. Tested on the Galaxy S26 Ultra (SM8850).

- Unlock aptX HD, LHDC v5 and Opus for A2DP playback. Set codec priorities and see which codecs your headphones support in Developer options.
- Enable Snapdragon ADSP offload for aptX HD and AAC. LDAC offload is disabled by default because it can cause silence on some devices.
- Receive audio over SBC, AAC or Opus while keeping A2DP transmission available. With all eight built-in transmit codecs enabled, the receiver can advertise SBC and one other codec at a time.
- Check hook status and export diagnostic logs.

Enable the module in Vector for Bluetooth (`com.android.bluetooth`). Include Settings (`com.android.settings`) for the expanded codec list. Turn Bluetooth off and back on, then check Diagnostics.

Optional aptX Adaptive and experimental aptX Lossless (R2.2) transmission require the companion HAL, root access for installation and a full reboot. Both are off by default.
