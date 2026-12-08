<p align="center">
  <img src="https://opalflow.studio/vise-icon.png" width="96" alt="Vise">
</p>

<h1 align="center">Vise</h1>

<p align="center">
  Subtitles, sound and video conversion in one Windows app, with speech to text on your own computer.
</p>

<p align="center">
  <a href="https://opalflow.studio/vise/download"><b>Download</b></a> ·
  <a href="https://opalflow.studio/vise/features">Features</a> ·
  <a href="https://opalflow.studio/vise/pricing">Pricing</a> ·
  <a href="https://opalflow.studio/vise/changelog">Changelog</a> ·
  <a href="https://opalflow.studio/zh-Hans/vise">简体中文</a> ·
  <a href="https://opalflow.studio/zh-Hant/vise">繁體中文</a>
</p>

![Subtitles: the recognised lines, the current one on the picture, a few marked to check](https://opalflow.studio/vise/shots/S1-dark-en-1600.webp)

## What it does

- **Subtitles from speech**, recognised on your own computer, timed to the picture, with the lines worth a second look marked for you. Translation and cloud recognition are there when you want them.
- **Even volume** for where the video is going: online platforms, broadcast, or just the same level from one file to the next.
- **Convert and compress** to the size you want. Before encoding, Vise works out the output size and time from a few samples, so you see the result before you wait for it.
- **Fast on your own hardware.** Long videos are split into segments and encoded in parallel on your CPU and graphics card (NVIDIA, AMD, Intel).
- **Camera Log and HDR**: Log footage from many cameras and HDR video turned into normal colour, with scopes to check it.

| | |
|---|---|
| ![Quality: the estimate above the quality slider, with the expected size and time](https://opalflow.studio/vise/shots/S4-dark-en-1600.webp) | ![Audio: even volume set for online platforms, voice denoise on](https://opalflow.studio/vise/shots/S3-dark-en-1600.webp) |
| ![Review: the source and the result side by side](https://opalflow.studio/vise/shots/S6-dark-en-1600.webp) | ![Colour: V-Log footage turned into normal colour with its camera preset, scopes below](https://opalflow.studio/vise/shots/S7-dark-en-1600.webp) |

## Download

Vise runs on **Windows 10 / 11 (64-bit)**. Get the signed installer from **[opalflow.studio/vise/download](https://opalflow.studio/vise/download)**, or with winget:

```
winget install OpalFlowStudio.Vise
```

Vise updates itself when a new version is out.

## FFmpeg built for Vise

**AV1 transcodes take 10–15% less time, and the AV1 encoder writes byte-for-byte the same output as before.** The speed comes from how FFmpeg is built, not from lower quality. (The one AV1 transcode with CPU denoise is 3.7% slower; see below.)

Vise encodes with its own build of FFmpeg 9.0.2: compiled with clang, with profile-guided and link-time optimisation trained on real Vise jobs, and only the parts Vise uses. ffprobe is built in, so it is one file.

Compared with the public build Vise shipped before, on the same PC:

| | Before | Vise build | Change |
|---|---:|---:|---:|
| Size on disk | 264 MB, 2 files | 77 MB, 1 file | −71% |
| Start-up | 22 ms | 12 ms | −45% |
| Reading the details of 68 files | 2.10 s | 1.36 s | −35% |
| 15 whole transcodes, total time | | | −8.9% |
| 1080p H.264 to AV1 | 113.8 s | 97.1 s | −14.6% |
| 15-minute short film to AV1 | 458.6 s | 387.8 s | −15.4% |
| AAC encode, 10 min | 8.49 s | 6.93 s | −18.4% |

**Where it is slower:** CPU denoise (nlmeans) +4.6%, so a transcode with denoise takes 3.7% longer; CPU tone mapping +4.5%, libvmaf +2.2%, dav1d decode +1.5%. HEVC with x265 is 4.4% slower because this build carries the x265 4.2 release instead of the unreleased code the old one had.

**Same results:** all 546 file-detail outputs match the old build exactly (42 files, 13 commands); 12 of the 15 finished files are identical byte for byte, and the rest differ by under 0.06 VMAF.

**Local files only:** network protocols are left out (44 → 2), so this FFmpeg can read and write files and pipes on your computer but cannot open an address or stream.

Measured 2026-11-16 on a Ryzen 7 5700X, 32 GB, GeForce RTX 5060, Windows 11; same files, the two builds taking turns to go first; single jobs run 5 times, whole transcodes mostly 3 times, median shown. Full results, the patches and the build: [opalflow.studio/vise/ffmpeg](https://opalflow.studio/vise/ffmpeg) (the website has the latest numbers). Source pack: [vise-ffmpeg-9.0.2-r5-windows-x64-source.tar](https://downloads.opalflow.studio/sources/ffmpeg/vise-ffmpeg-9.0.2-r5-windows-x64-source.tar).

> Vise is built on FFmpeg, and FFmpeg is made by volunteers. If Vise is useful to you, please consider [donating to FFmpeg](https://ffmpeg.org/donations.html).

## Free and Pro

The **Community edition** is free: it converts, compresses and makes subtitles on your computer with no watermark and no time limit. **Pro** adds the more accurate speech model, up to 16 segments at once and more. See [pricing](https://opalflow.studio/vise/pricing).

## Problems and ideas

Use **Feedback** inside Vise, or the [feedback form](https://opalflow.studio/vise/feedback) on the website. Vise is made by one person; every report is read.

## About this repository

Vise is not open source. This repository is its home page on GitHub: release notes are posted under [Releases](../../releases). Vise uses FFmpeg under the GPL; its source and build scripts are on the [FFmpeg page](https://opalflow.studio/vise/ffmpeg).

---

Screenshots show *Tears of Steel* © Blender Foundation ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)) and Panasonic GH7 V-Log footage © Gordon Laing ([Cameralabs](https://www.youtube.com/@cameralabs)).

Made by [OpalFlow Studio](https://opalflow.studio).
