<h1 align="center">
  <img src="https://raw.githubusercontent.com/CYFARE/HellFire/main/Assets/logo.png" alt="HellFire Logo">
</h1>

<h2 align="center">
  <img src="https://img.shields.io/badge/-HellFire-61DAFB?logo=firefox&logoColor=white&style=for-the-badge" alt="Product: HellFire">&nbsp;
  <img src="https://img.shields.io/badge/-MPLv2.0-61DAFB?style=for-the-badge" alt="License: MPLv2.0">&nbsp;
  <img src="https://img.shields.io/badge/-160.0a1-61DAFB?style=for-the-badge" alt="Version: 160.0a1">
</h2>

**HellFire**, named after the [HellFire Air-To-Surface missile](https://en.wikipedia.org/wiki/AGM-114_Hellfire), is a Firefox build optimized for absolute performance. It's a direct compilation of Firefox, emphasizing maximum performance without any source, configuration, or visual modifications.

## Releases

This is a fork. The original [CYFARE/HellFire](https://github.com/CYFARE/HellFire) is archived (last build v160.0a1), so wray-lee maintains it from here and tracks Firefox stable.

- **x86_64 Windows**: [Releases](https://github.com/wray-lee/HellFire/releases/) of this repository. Tags look like `161.0.1-stable`. The Windows mozconfig, taskfile and release script come from [shanoor/HellFire-Windows](https://github.com/shanoor/HellFire-Windows).
- **x86_64 GNU/Linux**: the same [Releases](https://github.com/wray-lee/HellFire/releases/) page, `hellfire-<version>.en-US.linux-x86_64.tar.xz`. Older builds up to v160.0a1 are on the [archived upstream](https://github.com/CYFARE/HellFire/releases/).

To build Windows yourself, install MozillaBuild, rustup, sccache and [Task](https://taskfile.dev), then run `task setup bootstrap build package`.

## Benchmarks

Higher score = Faster browser. Hellfire 144 outperforms Firefox mainline and Ungoogled Chromium.

<h2 align="center">
 <img src="https://raw.githubusercontent.com/CYFARE/HellFire/main/Benchmarks/chart.png">
</h2>

<h6 align="center">

| Benchmark       | HellFire 144.0a1 | Ungoogled Chromium | Firefox 142.0.1 |
|-----------------|------------------|--------------------|-----------------|
| Speedometer 3.1 | 20.9327          | 20.2244            | 19.9420         |

</h6>

You don't need to have a shady easter-egg inside forked sources.. just download & use HellFire :)

## Compile Time Optimizations

HellFire offers the following optimizations over regular Firefox or Nighly build:

<h2 align="center">
 <img src="https://raw.githubusercontent.com/CYFARE/HellFire/main/Assets/Hellfire_Optimizations.png">
</h2>

For more details, explore our Mozconfigs and hellfire_patcher:

- [Linux64 Mozconfigs](https://github.com/CYFARE/HellFire/tree/main/MozConfigs/Linux64)
- [Hellfire Patcher](https://github.com/CYFARE/HellFire/tree/main/hellfire_patcher.sh)

To build your own version, follow the [Firefox Build Guide](https://firefox-source-docs.mozilla.org/setup/). Ensure you copy the desired mozconfig to `mozilla-unified` and rename it to `mozconfig`, run `chmod +x hellfire_patcher.sh && ./hellfire_patcher.sh --apply` before running `./mach build`.

> For custom builds like 'hardened', 'Insecure' or mixed flag builds, please contact via: security@cyfare.net

## Install & Update HellFire

Stay updated with the latest versions and installer on our [Releases](https://github.com/CYFARE/HellFire/releases/) page.

For GNU/Linux, follow the below process:

### Package Installation

```bash
sudo apt-get update && sudo apt-get install -y python3 python3-tk python3-requests python3-pil
```

Run the installer using:

```bash
python3 hellfire_installer.py
```

Legacy installer (incase of issues):

1) Download preferred 7z package of HellFire from releases (7z packages are offered starting from v127.0a1).
2) Download hellfire_installer.sh script from older releases
3) `cd ~/ && cd Downloads && sudo chmod +x hellfire_installer.sh && ./hellfire_installer.sh`

If you're using Ubuntu or Ubuntu based OS like Zorin/Mint etc., then check your application menu & HellFire shortcut will be there. You can also run HellFire from terminal using: `hellfire` command. You can pipe hellfire through proxychains for using with proxies or tor using: `proxychains hellfire`

For updating to new version on GNU/Linux, just follow same steps & installer script will update your hellfire browser without editing your bookmarks, extensions or settings :)

## Self Compile

Download the mozconfig for your preferred HellFire build from [HellFire MozConfigs](https://github.com/CYFARE/HellFire/tree/main/MozConfigs), rename it to 'mozconfig', place it under mozilla-unified, and begin your build.

## Support

Enjoying HellFire's performance boost? Consider supporting us via UPI (India only). Please add a note for 'HellFire Support' when donating. Thank you for your support!

For UPI details, contact us via the email provided below.

## Ethics

For insights into our project's ethos, please read our [Ethics Statement](https://raw.githubusercontent.com/CYFARE/HellFire/main/ETHICS.md).







