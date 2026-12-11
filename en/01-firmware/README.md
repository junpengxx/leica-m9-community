[中文](../../01-固件下载/README.md) | English | [Español](../../es/01-firmware/README.md)

# 01 · Firmware Downloads

[Back to home](../README.md) | Keywords: firmware download, 1.216, 1.210, 1.202, update, upd

## Start here

- The latest version is **1.216** (2017-11-29), for the M9 / M9-P / M-E.
- For the update procedure, see [Firmware update steps](../04-guides/firmware-update.md)
  and just follow it.
- Checked on 2026-12-11: Leica's official downloads area **still offers
  1.202, 1.210 and 1.216** firmware files (.upd, about 8.8–8.97 MB):
  [Leica downloads area (M9 & M9-P)](https://leica-camera.com/en-US/downloads?download_area_category=1161&download_area_subcategory=1115&field_media_document_topic=1074&page=4)
  While the official site still has them, download from Leica first.

> Status of firmware files in this repository: the maintainer has decided
> to also archive the firmware files here, and accepts the risk of being
> asked to take them down. **The first release contains no .upd files yet** —
> the initial push tool could only transfer text files; binaries need a
> separate upload step. Checksums (SHA-256) will be measured from the
> official files and filled in once the files are in place — never guessed
> or made up.

## Full version table

| Version | Date | What changed (one line) | File |
|---|---|---|---|
| 1.002 | 2009-09-09 | Initial version | None |
| 1.116 | 2010-03-15 | Faster zoom/formatting, SD card compatibility, wide-angle colour cast and vignetting corrections, several small bug fixes | None |
| 1.138 | 2010-08-06 | SDHC compatibility, auto white balance, user profiles, auto power-off fix | None |
| 1.162 | 2011-06-15 | Wide-angle lens colour uniformity, system stability | None |
| 1.174 | 2011-11-08 | Fixes compatibility with some newer memory cards (some SanDisk UHS-I cards still not recommended at the time) | None |
| 1.176 | 2011-12-06 | SanDisk card compatibility tested | None |
| 1.196 | 2012-07-23 | Further SD card compatibility, APO-Summicron-M 50 f/2 ASPH lens detection, power management | None |
| 1.202 | 2014 (exact date to verify) | Summarit-M 35/50/75/90 f/2.4 lens detection | Official .upd, about 8.8 MB, checksum to add |
| 1.210 | 2016-11 | Summaron-M 28 f/5.6 lens detection | Official .upd, about 8.94 MB, checksum to add |
| **1.216** | **2017-11-29** | **Thambar-M 90 f/2.2 and Noctilux-M 75 f/1.25 ASPH lens detection (latest version)** | Official .upd, about 8.97 MB, checksum to add |

## Two common points of confusion

1. The **1.204** mentioned on forums is a version installed by service
   centres when replacing the CCD sensor; it was never a public download,
   and claims about it are not officially confirmed.
2. A higher or lower firmware version **cannot** prove whether the sensor
   has been replaced. To judge corrosion, see
   [CCD corrosion check](../05-troubleshooting/ccd-corrosion.md).

## Sources

- Leica's official downloads area and the official 1.202 / 1.210 / 1.216
  release notes (checked 2026-12-11).
- Dates and notes for 1.002–1.196 come from the Leica Wiki (L-Camera-Forum).
