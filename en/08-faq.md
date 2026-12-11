<p align="center"><a href="../08-常见问题.md">🇨🇳 中文</a> | 🇬🇧 English | <a href="../es/08-preguntas-frecuentes.md">🇪🇸 Español</a></p>

# 08 · Frequently Asked Questions

[Back to home](README.md) | Keywords: FAQ, common questions, latest firmware, SDXC, corrosion

**What is the latest firmware?**
1.216 (2017-11-29), for the M9 / M9-P / M-E.
Downloads and version table: [01-firmware](01-firmware/README.md).

**Where do I download firmware?**
Checked on 2026-12-11, Leica's official downloads area still offers
1.202 / 1.210 / 1.216; prefer the official site. Links are on the firmware page.

**How do I update?**
Follow the [firmware update steps](04-guides/firmware-update.md); it takes
about 3 minutes, and settings return to defaults afterwards.

**Can I use a 64 GB card?**
No. Only SD (≤2 GB) and SDHC (≤32 GB) are supported; SDXC is not recognised.
See [Choosing an SD card](04-guides/sd-cards.md).

**Which battery should I buy?**
BP-SCL1 (14464), charger 14470. The BP-SCL2 is for the M240 — don't buy it.
See [Battery and charger](04-guides/battery-charger.md).

**How do I check for corrosion?**
Photograph the sky or a white wall at a small aperture and look enlarged on
a computer for spots with a white-edged halo.
See the [CCD corrosion check](05-troubleshooting/ccd-corrosion.md).

**Where is the shutter count?**
NumExposures, under Body Debug Data in the hidden menu.
See [How to check the shutter count](05-troubleshooting/shutter-count.md).

**Can the firmware version prove the sensor was replaced?**
No. Use the CCD ID (community rule of thumb: ≥15 is the improved version) +
replacement documentation + a sky test.

**What if the rangefinder patch is misaligned?**
First judge it with the [rangefinder check](05-troubleshooting/rangefinder-check.md);
in most cases send it in for calibration rather than turning screws first.

**What about hot pixels, red dots or vertical lines in photos?**
First tell corrosion apart from dead pixels/bad lines, then see the
community tools in [03-repair-tools](03-repair-tools/README.md)
(post-processing repair and in-camera masking, with different risk levels).

**Is there modified firmware for straight-out-of-camera film colour?**
See [02-community-firmware](02-community-firmware/README.md): film-look
firmware by community authors, introduced here with links to the authors'
own repositories. Flashing carries risk; prepare the official firmware for
rollback first.
