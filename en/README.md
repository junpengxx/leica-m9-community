<p align="center"><a href="../README.md">🇨🇳 中文</a> | 🇬🇧 English | <a href="../es/README.md">🇪🇸 Español</a></p>

<h1 align="center">Leica M9 Community Archive</h1>

<p align="center">
  <strong>Leica M9 / M9-P / M-E / M Monochrom — everything in one place</strong><br>
  Official firmware · community film firmware · hot pixel repair · CCD corrosion check · shutter count · user guides
</p>

<p align="center">
  <img src="../assets/banner.svg" alt="Leica M9 Community Archive — Leica M9 firmware download, film firmware, hot pixel repair, CCD corrosion, shutter count" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/firmware-1.216-red" alt="Latest official firmware 1.216">
  <img src="https://img.shields.io/badge/models-M9%20%7C%20M9--P%20%7C%20M--E%20%7C%20M%20Monochrom-black" alt="Leica M9, M9-P, M-E, M Monochrom">
  <img src="https://img.shields.io/badge/languages-%E4%B8%AD%E6%96%87%20%7C%20English%20%7C%20Espa%C3%B1ol-blue" alt="中文 English Español">
  <img src="https://img.shields.io/badge/community-unofficial-grey" alt="Unofficial community archive">
</p>

<p align="center">
  <a href="01-firmware/README.md"><strong>Firmware</strong></a> ·
  <a href="02-community-firmware/README.md"><strong>Film firmware</strong></a> ·
  <a href="03-repair-tools/README.md"><strong>Repair tools</strong></a> ·
  <a href="04-guides/README.md"><strong>Guides</strong></a> ·
  <a href="05-troubleshooting/README.md"><strong>Troubleshooting</strong></a> ·
  <a href="06-research/README.md"><strong>Research</strong></a> ·
  <a href="08-faq.md"><strong>FAQ</strong></a>
</p>

A resource library for M9 / M9-P / M-E users: official firmware, community
film-look firmware, hot-pixel / dead-pixel / bad-line repair tools, user
guides, and troubleshooting checks.

> [!IMPORTANT]
> Unofficial community archive, not a Leica website. Latest official firmware: **1.216**.

## Contents

- [I want to... (start here)](#i-want-to-start-here)
  - [Firmware](#firmware)
  - [Tools](#tools)
  - [Colour & Research](#colour--research)
  - [Guides & Checks](#guides--checks)
- [Full directory](#full-directory)
- [Authors and participation](#authors-and-participation)
- [Keywords](#keywords)

## I want to... (start here)

No need to dig through folders: find your category and click straight
to the page — author and original link are on the same row.

### Firmware

| I want to... | Page | Author | Original |
|---|---|---|---|
| Download official firmware 1.216 / 1.210 / 1.202 and see what each version changed | [01-firmware](01-firmware/README.md) | Leica (official) | [Download from this archive's Releases](https://github.com/junpengxx/leica-m9-community/releases/tag/firmware) / [Leica downloads area](https://leica-camera.com/en-US/downloads?download_area_category=1161&download_area_subcategory=1115&field_media_document_topic=1074&page=4) |
| Shoot film colours straight out of camera (4 B&W + 4 colour film firmware) | [02-community-firmware/Leica-M-FilmLab](02-community-firmware/Leica-M-FilmLab.md) | @shanleiguang | [Leica-M-FilmLab](https://github.com/shanleiguang/Leica-M-FilmLab) |
| Patch an M8 with community firmware (14-bit DNG, dial EV/ISO; sibling model) | [06-research](06-research/README.md) | @gasdevmco | [leica-m8-firmware](https://github.com/gasdevmco/leica-m8-firmware) |
| See film-look firmware for the M8 (Kodachrome 64 / Portra 160; sibling model) | [06-research](06-research/README.md) | @lukebaze | [LeicaM8-mod](https://github.com/lukebaze/LeicaM8-mod) |
| Use the integrated M8 patch (arrow-key ISO / white-balance shift, A/B looks, 14-bit DNG; sibling model) | [06-research](06-research/README.md) | @WarsawYing | [m8-firmware-refresh](https://github.com/WarsawYing/m8-firmware-refresh) |

### Tools

| I want to... | Page | Author | Original |
|---|---|---|---|
| Clear hot pixels, red dots or vertical lines in-camera | [03-repair-tools/M9-hot-pixel-repair](03-repair-tools/M9-hot-pixel-repair.md) | Dabuliuxiansen (Xiaohongshu) | [Download from this archive's Releases](https://github.com/junpengxx/leica-m9-community/releases/tag/hot-pixel-tool) / [Original Xiaohongshu post](https://xhslink.com/o/JjZ9Ot4ayn) |
| Develop RAW with M9 colour on a phone (Android darkroom app) | [06-research](06-research/README.md) | @marvinsir | [leica-m-darkroom](https://github.com/marvinsir/leica-m-darkroom) |
| Convert M8 diagnostic-mode RAW dumps to DNG (clean-room rewrite) | [06-research](06-research/README.md) | @botrx555 | [m8raw2dng2](https://github.com/botrx555/m8raw2dng2) |
| Convert M8 RAW to DNG (earlier implementation) | [06-research](06-research/README.md) | @BlackCursive | [m8raw2dng](https://github.com/BlackCursive/m8raw2dng) |
| Unpack M8/M9 firmware and handle the XOR encryption | [06-research](06-research/README.md) | @alexhude | [LeicaHacks](https://github.com/alexhude/LeicaHacks) |

### Colour & Research

| I want to... | Page | Author | Original |
|---|---|---|---|
| Study the M9 firmware structure (container / colour / lens table / service console) | [06-research](06-research/README.md) | @jacobjuul | [leica-m9-firmware](https://github.com/jacobjuul/leica-m9-firmware) |
| Understand the M9's internals (USB/PTP, service interfaces) | [06-research](06-research/README.md) | @saramhs5-art | [leica-m9-research-public](https://github.com/saramhs5-art/leica-m9-research-public) |
| Port M9 colour to other cameras' RAW files | [06-research](06-research/README.md) | @benbaobaoshigemi | [AnyCam](https://github.com/benbaobaoshigemi/AnyCam) / [OffLineM9](https://github.com/benbaobaoshigemi/OffLineM9) |
| Grade with LUTs extracted from M9 firmware | [06-research](06-research/README.md) | @LaowuENT | [leica-m9-style-lut](https://github.com/LaowuENT/leica-m9-style-lut) |
| Grade with an M9 colour-simulation LUT (.cube) | [06-research](06-research/README.md) | @Starship111-dyx | [m9-simulation](https://github.com/Starship111-dyx/m9-simulation) |

### Guides & Checks

| I want to... | Page | Author | Original |
|---|---|---|---|
| Update the firmware step by step | [04-guides/firmware-update](04-guides/firmware-update.md) | Archive maintainers | — |
| Know which SD card to buy | [04-guides/sd-cards](04-guides/sd-cards.md) | Archive maintainers | — |
| Know the battery and charger models | [04-guides/battery-charger](04-guides/battery-charger.md) | Archive maintainers | — |
| Check the CCD for cover-glass corrosion (delamination) | [05-troubleshooting/ccd-corrosion](05-troubleshooting/ccd-corrosion.md) | Archive maintainers | — |
| Check the shutter count | [05-troubleshooting/shutter-count](05-troubleshooting/shutter-count.md) | Archive maintainers | — |
| Self-check a misaligned rangefinder patch / focus error | [05-troubleshooting/rangefinder-check](05-troubleshooting/rangefinder-check.md) | Archive maintainers | — |
| Find manuals, forums and repair channels | [07-links](07-links/README.md) | Archive maintainers | — |
| Look up a quick question | [08-faq](08-faq.md) | Archive maintainers | — |

## Full directory

- **[01-firmware](01-firmware/README.md)**: full table of official Leica firmware versions (1.002–1.216), release notes, download links
- **[02-community-firmware](02-community-firmware/README.md)**: modified firmware by community authors (film looks etc.), introductions + links to the authors' own repositories
- **[03-repair-tools](03-repair-tools/README.md)**: small tools for hot pixels / dead pixels / bad lines, with copyright and permission notes
- **[04-guides](04-guides/README.md)**: firmware update steps / choosing an SD card / battery and charger
- **[05-troubleshooting](05-troubleshooting/README.md)**: CCD corrosion check / shutter count / rangefinder check
- **[06-research](06-research/README.md)**: M9 research projects (firmware reverse engineering, colour research, etc.)
- **[07-links](07-links/README.md)**: official download pages, manuals, forums, repairs
- **[08-faq](08-faq.md)**: common questions on one page
- **[CONTRIBUTING.md](CONTRIBUTING.md)**: how to contribute, correct, or claim your work
- **[DISCLAIMER.md](DISCLAIMER.md)**: copyright and liability disclaimer

## Authors and participation

Works and authors listed in this archive:

- Film-look firmware Leica-M-FilmLab: @shanleiguang
- M9 hot-pixel / bad-line repair tool: Dabuliuxiansen (Xiaohongshu)
- Firmware reverse-engineering research: @jacobjuul, @alexhude, @saramhs5-art
- M9 colour research: @benbaobaoshigemi, @LaowuENT, @marvinsir, @Starship111-dyx
- M8 sibling model: @lukebaze, @gasdevmco, @WarsawYing, @botrx555, @BlackCursive

Thanks to these authors for their public work — please star their projects
in their own repositories to support them.
Found an error, want to add first-hand experience, or are you a tool/firmware
author who wants to claim or remove your work? See
[CONTRIBUTING.md](CONTRIBUTING.md).
This archive is maintained in Chinese, English and Spanish in parallel;
the three versions are kept in sync. Chinese version: [../README.md](../README.md),
Spanish version: [../es/README.md](../es/README.md).

## Keywords

Leica M9, M9-P, M-E, M Monochrom, firmware, 1.216, Leica M9 firmware download,
Leica M9 firmware update, film simulation, film firmware, hot pixel repair,
dead pixel, bad line, CCD corrosion, CCD delamination, cover glass corrosion,
shutter count, SD card, battery, BP-SCL1, 14470, rangefinder calibration,
Leica M9 battery, Leica M9 charger;
徕卡 M9 固件下载、胶片固件、亮点修复、CCD 脱膜、快门数；
actualizar firmware Leica M9, descargar firmware Leica M9, reparación píxeles
calientes, corrosión CCD, contador de disparos

---

<p align="center">
  ⭐ If this helped, please <strong>Star</strong> the repo so more M9 users can find it ·
  <a href="CONTRIBUTING.md">Contribute / correct / claim your work</a>
</p>
