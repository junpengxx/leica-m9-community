<p align="center"><a href="../../05-故障自查/红移与广角偏色.md">🇨🇳 中文</a> | 🇬🇧 English | <a href="../../es/05-diagnostico/borde-rojo.md">🇪🇸 Español</a></p>

# Red edge and wide-angle colour shift

[Back to home](../README.md) | Keywords: red edge, Italian flag, colour shading, wide-angle cast

**In short: red on one side, cyan on the other usually means the wide-angle lens model is set wrong — fix lens detection before post-processing.**

## The symptom

On even subjects like sky or white walls, one edge goes red/magenta and the other cyan — the "Italian flag", a.k.a. red edge. Most common at 28 mm and wider, especially 21/18 mm and compact older wides; usually invisible at 35 mm and longer (community experience).

## Why (simply put)

Edge rays from a wide-angle hit the sensor at a steep angle and travel a longer path through the cover glass, shifting colour. The body corrects this colour shading based on the lens model; wrong model, wrong correction.

## Check in this order

1. **Lens detection correct?** Coded lens on Auto, uncoded selected manually — see [lens detection](../04-guides/lens-detection-6bit.md). For third-party wides, try similar Leica models and compare white-wall shots.
2. **No M8 UV/IR filter fitted**: the M9 doesn't need one; it can cause the cast itself.
3. Shoot the same wall with a 35/50 mm: no cast means the body is fine and it's a wide-angle correction issue.

## Fixing in post

- Lightroom lens corrections and de-vignetting only partly help; flat-field tools (CornerFix-style, community experience) do it properly but need a profile per lens.
- Shoot DNG to keep correction headroom; in-camera JPEG bakes the cast in.
- Avoid large even pale backgrounds and the cast stops being noticeable (pragmatic community tip).
