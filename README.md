<p align="center">
  <img src="assets/ytdex-logo.png" width="88" alt="YTDex">
</p>

<h1 align="center">YTDex</h1>

<p align="center">Videos and music for Windows, in one app.</p>

<p align="center">
  <a href="https://github.com/AmDeyC/ytdex-windows/releases/latest"><img src="assets/download-button.svg" width="320" alt="Download YTDex for Windows"></a>
</p>

<p align="center"><sub>Windows 10 and 11 · 64-bit and 32-bit · free · unofficial</sub></p>

The latest Release is [v1.7.0](https://github.com/AmDeyC/ytdex-windows/releases/latest). Test builds are pre-releases (`vX.Y.Z-dev.N`) and are not marked Latest. YTDex is not affiliated with any video or music service.

Videos and Music, each with its own sign-in. Playback bar, Equalizer, Cast, downloads, and Go Dark. Ad blocking needs an Unlock ad-free key.

## Install

1. Download **YTDex-Setup-&lt;version&gt;.exe** and **SHA256SUMS.txt** from the [latest Release](https://github.com/AmDeyC/ytdex-windows/releases/latest). The combined setup picks 64-bit or 32-bit. `-x64` and `-x86` are the single-architecture files.
2. Check the hash against `SHA256SUMS.txt`:

```powershell
Get-FileHash .\YTDex-Setup-&lt;version&gt;.exe
```

3. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. The installer is not Authenticode-signed.

Sign-in and settings stay in `%APPDATA%\YTDex`.

## Updates

**About YTDex › Updates** picks the channel.

| Channel | What it installs |
|---|---|
| Stable (default) | The release marked Latest (`latest.yml` / `latest-ia32.yml`) |
| Pre-release | Test builds (`beta.yml` / `beta-ia32.yml`). Needs a Pre-release key. |

The download is checked with SHA-512 before it installs. Switching back to Stable does not downgrade by itself.

## Privacy

YTDex never asks for, reads, logs, or stores your Google password. Sign-in happens on Google's own pages inside an isolated session on this PC. Guest use works signed out. No analytics. No telemetry.

## Help

**Help › Logs & health**, then an [issue](https://github.com/AmDeyC/ytdex-windows/issues).

Based on [Mike Pruett's original desktop app](https://github.com/mikepruett3/youtube-desktop).
