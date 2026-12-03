# BOZISC

A small clipping app for Windows. It keeps the last moments of your screen ready in the background, and one press saves them as an MP4: the last 15, 30, 60 or 120 seconds, or whatever lengths you set.

![BOZISC](screenshots/main.png)

**[Download the latest version](https://github.com/bozker/BOZISC/releases/latest)** for Windows 10 and 11.

## What it does

- **Instant replay**: your last moments are always held in memory, and nothing is written to the drive until you save
- **Four save buttons**, each with its own length (5 seconds to 10 minutes) and its own keybind, and **Record** for a recording from start to stop
- Records the **whole display**, so it doesn't matter which game or app is in front. Choose which monitor, or several side by side in one video
- **480p, 720p, 1080p or native**, 30 or 60 frames a second, three quality levels
- **Desktop sound and microphone**, each with its own volume and choice of device
- **Noise suppression for the microphone**, done one of three ways: built in (costs next to nothing), RNNoise or DeepFilterNet3. A **Test** button plays your microphone back to you as it's being recorded
- **Easy on your PC**: the picture is captured, resized and encoded on the graphics card's own video encoder, and only the frames that changed are encoded, so a quiet screen costs almost nothing
- **One clips folder**, and **Import** brings clips over from Medal or any other folder
- **Compress** makes clips take less room while they look almost the same, as H.264 or H.265. The sound isn't touched, a clip is replaced only if it comes out at least a tenth smaller, and the original goes to the Recycle Bin
- **Light and pitch-black themes**, lives in the tray, can start with Windows

<table>
  <tr>
    <td width="50%"><img src="screenshots/main.png" alt="BOZISC in the pitch-black theme"></td>
    <td width="50%"><img src="screenshots/light.png" alt="BOZISC in the light theme"></td>
  </tr>
  <tr>
    <td align="center">Pitch black</td>
    <td align="center">Light</td>
  </tr>
</table>

![BOZISC's settings](screenshots/settings.png)

<img src="screenshots/compress.png" alt="Compressing clips" width="415">

## Download

**[Download the latest version](https://github.com/bozker/BOZISC/releases/latest)**: `BOZISC-Setup-<version>.exe`, about 68 MB (most of that is FFmpeg, which packages the clips, and what the noise suppression needs).

Windows 10 or 11, 64-bit. Installs just for you, no admin rights needed. Nothing else to install: BOZISC uses the .NET Framework that comes with Windows.

### "Windows protected your PC"

BOZISC isn't signed with a paid certificate, so Windows warns you the first time you run the installer: click **More info**, then **Run anyway**.

### Antivirus

Microsoft Defender finds nothing in BOZISC.

## Good to know

- BOZISC was built and measured on one PC, with an NVIDIA graphics card (an RTX 2060). There, a quiet desktop takes about 1% of the card's video encoder, and 1080p at 60 frames a second with every frame new about 13%. It hasn't been measured inside a game yet.
- AMD and Intel graphics haven't been tried. BOZISC asks Windows for their encoders in the same way and falls back to the processor if that doesn't work, but nobody has run it on one.
- It records the display through Windows, the way a screen recorder does. It doesn't hook into games.
- Clips that are already small (saved at Low quality, for instance) can't be made smaller by Compress, and are left as they are.

## Privacy

BOZISC never connects to the internet and collects nothing. Its settings are saved on your PC, in `AppData\Roaming\BOZISC`, and your clips only in the folder you choose.

## Uninstall

Windows **Settings > Apps > BOZISC > Uninstall**. It removes BOZISC and its settings. It never touches your clips.

## What's inside

- [FFmpeg](https://ffmpeg.org) 9.1 (the "release essentials" build from gyan.dev), unmodified and run as a separate program. FFmpeg is free software under the GPL: its licence is installed next to it, and its source is at https://github.com/FFmpeg/FFmpeg.
- The RNNoise model "leavened-quisling" from https://github.com/GregorR/rnnoise-models.
- DeepFilterNet3's plugin (v0.5.6) by Hendrik Schröter, https://github.com/Rikorose/DeepFilterNet, under the MIT or Apache 2.0 licence.

Each is installed with a note saying where it's from.

## About

BOZISC is an independent project from the maker of [BOZISM](https://github.com/bozker/BOZISM) and [BOZAC](https://github.com/bozker/BOZAC). This repository only hosts the downloads.
