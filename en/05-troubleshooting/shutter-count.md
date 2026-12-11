<p align="center"><a href="../../05-故障自查/快门数怎么看.md">🇨🇳 中文</a> | 🇬🇧 English | <a href="../../es/05-diagnostico/contador-disparos.md">🇪🇸 Español</a></p>

# How to Check the Shutter Count

[Back to home](../README.md) | Keywords: shutter count, hidden menu, service menu, NumExposures, CCD ID

The M9's normal menus don't show a shutter count; you need the hidden menu.
The button sequence circulating in the community is:

1. Power on.
2. Press **DELETE**, then on the direction pad: **Up, Up, Down, Down, Down,
   Down, Left, Left, Left, Right, Right, Right**, then press **INFO**.
3. Find **Body Debug Data** in the menu, enter with SET, and look at
   **NumExposures** — that is the shutter count.
4. In the same menu, **Hardware IDs** shows the CCD ID (the community rule
   of thumb for sensor generation; see the
   [CCD corrosion check](ccd-corrosion.md)).
5. Power off to exit.

> Warning: the hidden menu contains service calibration items such as Colour
> Shading and Black Level, meant for repair technicians. **Do not open or
> change them** — wrong values affect image quality and you can't restore
> them yourself. Just read the numbers, then power off.
>
> Note: sources differ slightly on the number of "Right" presses (2 vs. 3);
> the sequence above is the most widely circulated version. If it doesn't
> open first try, power off and start again — don't press other items at
> random.

Source: the hidden-menu method recorded on the L-Camera-Forum and in
community tutorials.
