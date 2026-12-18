# Trunk Rattle

Monophonic 90s West Coast lowrider 808 synthesizer (VST3i & Standalone) in a 20-colour pixel cabinet: PUNCH kick-drop, phase-locked SUB octave, oversampled trunk-rattle DRIVE, 105 Hz WARMTH and legato GLIDE.

<img src="docs/screenshot.png" alt="Trunk Rattle plugin window" width="780">

Free VST3 instrument for Windows by [n-f.pro](https://n-f.pro/tools/trunk-rattle/). Requirements: Windows 10/11 x64 (MSVC static runtime – no VC++ Redistributable required); 64-bit DAW with VST3 instrument support (MIDI input) or Standalone x64 executable; Compiled with C++20 & JUCE 8.0.15 · verified with TrunkRattleTests, TrunkRattleBench & pluginval strictness 10.

## Download

| Version | Date | Files |
|---|---|---|
| [1.0.0](https://github.com/niobiumface/trunk-rattle-vst/releases/tag/v1.0.0) (latest) | 2026-10-25 | [TrunkRattle-1.0.0-VST3.zip](https://github.com/niobiumface/trunk-rattle-vst/releases/download/v1.0.0/TrunkRattle-1.0.0-VST3.zip) · [TrunkRattle-1.0.0-Standalone.exe](https://github.com/niobiumface/trunk-rattle-vst/releases/download/v1.0.0/TrunkRattle-1.0.0-Standalone.exe) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/trunk-rattle/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

Copy the `.vst3` folder from the ZIP to `C:\Program Files\Common Files\VST3\` and rescan plugins in your DAW.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## License

Freeware – see [LICENSE](LICENSE).
