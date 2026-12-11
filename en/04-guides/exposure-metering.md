<p align="center"><a href="../../04-新手指南/曝光与测光.md">🇨🇳 中文</a> | 🇬🇧 English | <a href="../../es/04-guias/exposicion-medicion.md">🇪🇸 Español</a></p>

# M9 exposure and metering

[Back to home](../README.md) | Keywords: centre-weighted metering, exposure compensation, histogram, metering lock

**In short: The M9 has only strongly centre-weighted metering — no modern multi-zone intelligence. Remember "bright subject: add; dark subject: subtract", meter on the subject first, then compose.**

## Background

The M9 offers aperture priority (A) and manual exposure. Metering is TTL centre-weighted, measured off the bright blades of the first shutter curtain; the manual says it is "strongly center-weighted, essentially only an area in the center of the picture is calibrated to an average gray scale value". It does not recognise faces, skies or backlight — that judgement is yours.

## How metering works: the camera only knows 18% grey

The meter is calibrated to 18% reflectance (mid grey): it assumes the centre is mid-bright and exposes accordingly. Centre on a white wall and it renders grey (underexposed); centre on a black coat and it renders grey (overexposed).

Hence the rule: subject brighter than mid grey (snow, white walls, pale clothes filling the centre) — add compensation; subject darker (black clothes, dark background) — subtract. There is no fixed amount; start around ±0.7–1.3 EV and check the histogram (community experience).

## Three ways to work

**Metering lock (A mode)**: aim the finder centre at the subject or a mid-bright area, press the release to the second pressure point to lock the reading (a small red dot appears above the digits), keep it held, recompose, then fire. Note: changing aperture after locking does not change the locked shutter speed and will mis-expose; metering lock is unavailable with the Soft release setting.

**Exposure compensation**: ±3 EV in 1/3 EV steps, via menu or dial. It stays in effect until you cancel it — forgetting to reset it is the classic cause of a whole set coming out overexposed.

**Manual exposure**: set aperture and shutter yourself using the LED arrows/dot in the finder. In stable light (indoors, overcast streets) a fixed manual exposure is more predictable than A mode jumping frame to frame (community experience).

## Reading the histogram

Press INFO in playback for the RGB histogram. Piled against the right wall = blown highlights with no detail; against the left = crushed blacks. The M9's CCD has limited highlight headroom: slight underexposure to protect highlights beats overexposure, which cannot be recovered even from DNG (community experience).

The rear screen's brightness is unreliable — looking dark in sunlight does not mean underexposed. Trust the histogram. When you zoom in playback, the histogram recalculates for the displayed area, handy for checking the subject alone.

## Versus modern metering

Modern cameras use multi-zone/evaluative metering with scene and face detection and handle backlight automatically. The M9 has none of that: a backlit portrait with a bright centre will underexpose the face unless you lock metering on the face or add compensation.

The upside is total predictability: the same centre brightness always gives the same exposure. Once "aim the centre at X, add/subtract Y" becomes habit, exposure is steadier than with smart metering (community experience).

## Notes

- In A mode the camera picks the shutter speed — watch for speeds too slow to hand-hold; an Auto ISO ceiling can backstop you (see [high ISO noise](high-iso-noise.md)).
- Backlight, stage light and snow: check the histogram on the first frame, not after the set.

## Common mistakes

- Expecting the M9 to detect backlight — it won't; a bright centre underexposes everything.
- Leaving exposure compensation set for the next set.
- Judging exposure by screen brightness instead of the histogram.
- Changing aperture after metering lock and expecting the shutter speed to follow — it doesn't.

## Sources

- [Leica M9/M9-P technical data (official PDF)](https://leica-camera.com/sites/default/files/pm-29341-Leica-M-9--M-9-P_Technical-Data_en.pdf)
- [M9 instruction manual (metering lock / compensation)](https://manualzilla.com/doc/7016181/leica-m9-instruction-manual)
