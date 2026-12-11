<p align="center"><a href="../../06-研究工具/README.md">🇨🇳 中文</a> | <a href="../../en/06-research/README.md">🇬🇧 English</a> | 🇪🇸 Español</p>

# 06 · Proyectos de investigación

[Volver al inicio](../README.md) | Palabras clave: investigación, ingeniería inversa, estructura del firmware, ciencia del color, LUT, DCP, proyectos de código abierto

Aquí se recoge buena investigación de la comunidad sobre la M9: ingeniería
inversa del firmware, recreación del color, LUT de estilo. Todo enlaza al
proyecto original del autor: ve allí y dale una estrella para apoyar al
autor.

## Investigación del firmware y del interior de la cámara

| Proyecto | Autor | Qué hace |
|---|---|---|
| <a id="leica-m9-firmware"></a>[leica-m9-firmware](https://github.com/jacobjuul/leica-m9-firmware) | @jacobjuul | ⭐ El despiece más completo del firmware de la M9 hasta ahora: contenedor PWAD, tabla XOR de 1021 bytes, CRC-32, 20 matrices de color y curvas tonales, tabla de detección de 58 objetivos, consola de servicio de doble procesador; incluye herramientas de desempaquetado/verificación/sustitución y una implementación de revelado de referencia (MIT) |
| <a id="leica-bedrock"></a>[leica-bedrock](https://github.com/DujDDx/leica-bedrock) | @DujDDx | ⭐ Emulador de la M9: ejecuta el firmware original 1.216 del procesador principal (BF547) en un ordenador, con pantalla/botones/tarjeta SD virtual/USB, para investigación de reparación y conservación — busca reconstruir conocimientos de servicio como el remapeo de píxeles defectuosos del CCD; no contiene firmware de Leica, aporta tu propio archivo 1.216 (SHA-256 coincide con este archivo); licencia PolyForm Noncommercial 1.0.0 (parches GPL-3.0+); creado el 2026-12-10, README bilingüe. ⚠️ Aviso: nunca metas el `M9DbgCmd.ini` experimental en una cámara real |
| <a id="leicahacks"></a>[LeicaHacks](https://github.com/alexhude/LeicaHacks) | @alexhude | Kit temprano de ingeniería inversa de firmware M: `pwadsplit` desempaqueta los paquetes de firmware de M8/M9, `xortool` trata el cifrado XOR del firmware de la M9 |
| <a id="leica-m9-research-public"></a>[leica-m9-research-public](https://github.com/saramhs5-art/leica-m9-research-public) | @saramhs5-art | Notas de investigación del interior de la M9/M9-P 1.216: USB/PTP, inicialización de servicio, almacenamiento y FIS/NOR, interfaces residentes; publica solo resultados de investigación y herramientas sin conexión, sin firmware ni desensamblado |

## Investigación y recreación del color

| Proyecto | Autor | Qué hace |
|---|---|---|
| <a id="offline-m9"></a>[OffLineM9](https://github.com/benbaobaoshigemi/OffLineM9) | @benbaobaoshigemi | Recreación de revelado RAW sin conexión mediante ingeniería inversa del «Leica Moment · M9» del Xiaomi 17 Ultra, con análisis del estilo M9 y listas de comprobación de nodos |
| <a id="anycam"></a>[AnyCam](https://github.com/benbaobaoshigemi/AnyCam) | @benbaobaoshigemi | Traslado de color con sensor virtual: trasplanta el color CCD y el B/N de la M9, las simulaciones de película de Fujifilm y otros procesos a cualquier archivo RAW (GPL-3.0) |
| <a id="leica-m9-style-lut"></a>[leica-m9-style-lut](https://github.com/LaowuENT/leica-m9-style-lut) | @LaowuENT | LUT de estilo extraídos del firmware de la M9 (1.210/1.216): ICC de Capture One, .cube genéricos, XMP de Lightroom; B/N / vintage / color |
| <a id="leica-m-darkroom"></a>[leica-m-darkroom](https://github.com/marvinsir/leica-m-darkroom) | @marvinsir | App de cuarto oscuro sin conexión para Android: modelo de color CCD de la M9 que revela RAW localmente en el móvil, con revelado de negativos de película y LUT |
| <a id="m9-simulation"></a>[m9-simulation](https://github.com/Starship111-dyx/m9-simulation) | @Starship111-dyx | Simulación de la ciencia del color de la M9: LUT .cube STD de 33 puntos (Rec.709) y una demo web |

## Modelo hermano M8 (métodos que vale la pena tomar prestados)

| Proyecto | Autor | Qué hace |
|---|---|---|
| <a id="leicam8-mod"></a>[LeicaM8-mod](https://github.com/lukebaze/LeicaM8-mod) | @lukebaze | Aspectos de película Kodachrome 64 / Portra 160 para el proceso JPG de la M8 (modelados desde hojas de datos de Kodak), combinables con el parche DNG de 14 bits al flashear |
| <a id="leica-m8-firmware"></a>[leica-m8-firmware](https://github.com/gasdevmco/leica-m8-firmware) | @gasdevmco | Parches comunitarios de firmware para la M8: DNG de 14 bits, perfiles de usuario, EV/ISO con el dial, etc.; su modelo de no incluir el firmware de Leica y hacer que los usuarios parcheen su propio archivo de fábrica vale la pena tomarlo prestado para la M9 |
| <a id="m8-firmware-refresh"></a>[m8-firmware-refresh](https://github.com/WarsawYing/m8-firmware-refresh) | @WarsawYing | Parches integrados para M8 2.014: ISO con flechas / desplazamiento de balance de blancos, cambio de looks JPG A/B, DNG de 14 bits, combinando el trabajo de gasdevmco y lukebaze (docs bilingües) |
| <a id="m8raw2dng2"></a>[m8raw2dng2](https://github.com/botrx555/m8raw2dng2) | @botrx555 | Conversor Python clean-room de volcados RAW del modo diagnóstico de la M8 a DNG |
| <a id="m8raw2dng"></a>[m8raw2dng](https://github.com/BlackCursive/m8raw2dng) | @BlackCursive | Conversor RAW a DNG para Leica M8 (implementación anterior) |

## Relacionado pero no es M9 (evitando confusiones)

- <a id="open-camera-firmware"></a>[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)
  (@iampaulc): su soporte de Leica es para cámaras de clase D-Lux / V-Lux
  con motor Venus y no tiene nada que ver con la M9.
- libgphoto2: la M9 está en su lista de soporte de control USB/PTP
  (transferencia de archivos / control remoto, no flasheo).

## Criterios de inclusión

Directamente relacionado con la M9, con resultados públicos (código,
documentos o datos) y un autor al que se pueda dar crédito. Para recomendar
un proyecto: abre un issue con el enlace y una razón en una línea; consulta
[Contribuir](../CONTRIBUTING.md).
