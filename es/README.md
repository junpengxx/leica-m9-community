<p align="center"><a href="../README.md">🇨🇳 中文</a> | <a href="../en/README.md">🇬🇧 English</a> | 🇪🇸 Español</p>

<h1 align="center">Archivo comunitario Leica M9</h1>

<p align="center">
  <strong>Leica M9 / M9-P / M-E / M Monochrom — todo en un solo sitio</strong><br>
  Firmware oficial · firmware de película comunitario · reparación de píxeles calientes · corrosión CCD · contador de disparos · guías
</p>

<p align="center">
  <img src="../assets/banner.svg" alt="Archivo comunitario Leica M9 — Leica M9 firmware download, actualizar firmware Leica M9, reparación píxeles calientes, corrosión CCD, contador de disparos" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/firmware-1.216-red" alt="Firmware oficial más reciente 1.216">
  <img src="https://img.shields.io/badge/models-M9%20%7C%20M9--P%20%7C%20M--E%20%7C%20M%20Monochrom-black" alt="Leica M9, M9-P, M-E, M Monochrom">
  <img src="https://img.shields.io/badge/languages-%E4%B8%AD%E6%96%87%20%7C%20English%20%7C%20Espa%C3%B1ol-blue" alt="中文 English Español">
  <img src="https://img.shields.io/badge/community-unofficial-grey" alt="Archivo comunitario no oficial">
</p>

<p align="center">
  <a href="01-firmware/README.md"><strong>Firmware</strong></a> ·
  <a href="02-firmware-comunitario/README.md"><strong>Firmware de película</strong></a> ·
  <a href="03-herramientas-reparacion/README.md"><strong>Herramientas</strong></a> ·
  <a href="04-guias/README.md"><strong>Guías</strong></a> ·
  <a href="05-diagnostico/README.md"><strong>Diagnóstico</strong></a> ·
  <a href="06-investigacion/README.md"><strong>Investigación</strong></a> ·
  <a href="08-preguntas-frecuentes.md"><strong>Preguntas frecuentes</strong></a>
</p>

Biblioteca de recursos para usuarios de la M9 / M9-P / M-E: firmware
oficial, firmware comunitario con aspecto de película, herramientas de
reparación de píxeles calientes / muertos / líneas defectuosas, guías de
uso y comprobaciones de diagnóstico.

> [!IMPORTANT]
> Archivo comunitario no oficial, no es la web de Leica. Firmware oficial más reciente: **1.216**.

## Contenido

- [Quiero... (empieza aquí)](#quiero-empieza-aquí)
  - [Firmware](#firmware)
  - [Herramientas](#herramientas)
  - [Color e investigación](#color-e-investigación)
  - [Guías y comprobaciones](#guías-y-comprobaciones)
- [Directorio completo](#directorio-completo)
- [Autores y participación](#autores-y-participación)
- [Palabras clave](#palabras-clave)

## Quiero... (empieza aquí)

Sin rebuscar en carpetas: encuentra tu categoría y entra directo;
el autor y el enlace original están en la misma fila.

### Firmware

| Quiero... | Página | Autor | Original |
|---|---|---|---|
| Descargar el firmware oficial 1.216 / 1.210 / 1.202 y ver qué cambió cada versión | [01-firmware](01-firmware/README.md) | Leica (oficial) | [Descarga desde Releases de este archivo](https://github.com/junpengxx/leica-m9-community/releases/tag/firmware) / [Zona de descargas de Leica](https://leica-camera.com/en-US/downloads?download_area_category=1161&download_area_subcategory=1115&field_media_document_topic=1074&page=4) |
| Fotografiar con colores de película directos de cámara (firmware con 4 películas B/N + 4 en color) | [02-firmware-comunitario/Leica-M-FilmLab](02-firmware-comunitario/Leica-M-FilmLab.md) | @shanleiguang | [Leica-M-FilmLab](https://github.com/shanleiguang/Leica-M-FilmLab) |
| Parchear una M8 con firmware comunitario (DNG de 14 bits, EV/ISO con el dial; modelo hermano) | [06-investigacion](06-investigacion/README.md) | @gasdevmco | [leica-m8-firmware](https://github.com/gasdevmco/leica-m8-firmware) |
| Ver firmware con aspecto de película para la M8 (Kodachrome 64 / Portra 160; modelo hermano) | [06-investigacion](06-investigacion/README.md) | @lukebaze | [LeicaM8-mod](https://github.com/lukebaze/LeicaM8-mod) |
| Usar el parche integrado de la M8 (ISO con flechas / desplazamiento de balance de blancos, looks A/B, DNG de 14 bits; modelo hermano) | [06-investigacion](06-investigacion/README.md) | @WarsawYing | [m8-firmware-refresh](https://github.com/WarsawYing/m8-firmware-refresh) |

### Herramientas

| Quiero... | Página | Autor | Original |
|---|---|---|---|
| Eliminar píxeles calientes, puntos rojos o líneas verticales desde la cámara | [03-herramientas-reparacion/M9-reparacion-pixeles](03-herramientas-reparacion/M9-reparacion-pixeles.md) | Dabuliuxiansen (Xiaohongshu) | [Descarga desde Releases de este archivo](https://github.com/junpengxx/leica-m9-community/releases/tag/hot-pixel-tool) / [Publicación original en Xiaohongshu](https://xhslink.com/o/JjZ9Ot4ayn) |
| Revelar RAW con el color de la M9 en el móvil (app de cuarto oscuro Android) | [06-investigacion](06-investigacion/README.md) | @marvinsir | [leica-m-darkroom](https://github.com/marvinsir/leica-m-darkroom) |
| Convertir volcados RAW del modo diagnóstico de la M8 a DNG (reescritura clean-room) | [06-investigacion](06-investigacion/README.md) | @botrx555 | [m8raw2dng2](https://github.com/botrx555/m8raw2dng2) |
| Convertir RAW de la M8 a DNG (implementación anterior) | [06-investigacion](06-investigacion/README.md) | @BlackCursive | [m8raw2dng](https://github.com/BlackCursive/m8raw2dng) |
| Desempaquetar firmware de M8/M9 y tratar el cifrado XOR | [06-investigacion](06-investigacion/README.md) | @alexhude | [LeicaHacks](https://github.com/alexhude/LeicaHacks) |

### Color e investigación

| Quiero... | Página | Autor | Original |
|---|---|---|---|
| Estudiar la estructura del firmware de la M9 (contenedor / color / tabla de objetivos / consola de servicio) | [06-investigacion](06-investigacion/README.md) | @jacobjuul | [leica-m9-firmware](https://github.com/jacobjuul/leica-m9-firmware) |
| Entender el interior de la M9 (USB/PTP, interfaces de servicio) | [06-investigacion](06-investigacion/README.md) | @saramhs5-art | [leica-m9-research-public](https://github.com/saramhs5-art/leica-m9-research-public) |
| Trasladar el color de la M9 a archivos RAW de otras cámaras | [06-investigacion](06-investigacion/README.md) | @benbaobaoshigemi | [AnyCam](https://github.com/benbaobaoshigemi/AnyCam) / [OffLineM9](https://github.com/benbaobaoshigemi/OffLineM9) |
| Etalonar con LUT extraídos del firmware de la M9 | [06-investigacion](06-investigacion/README.md) | @LaowuENT | [leica-m9-style-lut](https://github.com/LaowuENT/leica-m9-style-lut) |
| Etalonar con un LUT de simulación del color de la M9 (.cube) | [06-investigacion](06-investigacion/README.md) | @Starship111-dyx | [m9-simulation](https://github.com/Starship111-dyx/m9-simulation) |

### Guías y comprobaciones

| Quiero... | Página | Autor | Original |
|---|---|---|---|
| Actualizar el firmware paso a paso | [04-guias/actualizar-firmware](04-guias/actualizar-firmware.md) | Mantenedores del archivo | — |
| Saber qué tarjeta SD comprar | [04-guias/tarjetas-sd](04-guias/tarjetas-sd.md) | Mantenedores del archivo | — |
| Saber los modelos de batería y cargador | [04-guias/bateria-cargador](04-guias/bateria-cargador.md) | Mantenedores del archivo | — |
| Comprobar si el CCD tiene corrosión del cristal protector (deslaminación) | [05-diagnostico/corrosion-ccd](05-diagnostico/corrosion-ccd.md) | Mantenedores del archivo | — |
| Consultar el contador de disparos | [05-diagnostico/contador-disparos](05-diagnostico/contador-disparos.md) | Mantenedores del archivo | — |
| Autocomprobar un parche telemétrico desalineado / error de enfoque | [05-diagnostico/comprobar-telemetro](05-diagnostico/comprobar-telemetro.md) | Mantenedores del archivo | — |
| Encontrar manuales, foros y canales de reparación | [07-enlaces](07-enlaces/README.md) | Mantenedores del archivo | — |
| Consultar una duda rápida | [08-preguntas-frecuentes](08-preguntas-frecuentes.md) | Mantenedores del archivo | — |

## Directorio completo

- **[01-firmware](01-firmware/README.md)**: tabla completa de versiones del firmware oficial de Leica (1.002–1.216), notas de versión y enlaces de descarga
- **[02-firmware-comunitario](02-firmware-comunitario/README.md)**: firmware modificado por autores de la comunidad (aspectos de película, etc.), presentaciones + enlaces a los repositorios de los autores
- **[03-herramientas-reparacion](03-herramientas-reparacion/README.md)**: pequeñas herramientas para píxeles calientes / muertos / líneas defectuosas, con notas de copyright y permisos
- **[04-guias](04-guias/README.md)**: pasos para actualizar el firmware / elegir tarjeta SD / batería y cargador
- **[05-diagnostico](05-diagnostico/README.md)**: comprobación de corrosión del CCD / contador de disparos / comprobación del telémetro
- **[06-investigacion](06-investigacion/README.md)**: proyectos de investigación sobre la M9 (ingeniería inversa del firmware, investigación del color, etc.)
- **[07-enlaces](07-enlaces/README.md)**: páginas oficiales de descarga, manuales, foros, reparaciones
- **[08-preguntas-frecuentes](08-preguntas-frecuentes.md)**: preguntas frecuentes en una página
- **[CONTRIBUTING.md](CONTRIBUTING.md)**: cómo contribuir, corregir o reclamar tu obra
- **[AVISO.md](AVISO.md)**: aviso de copyright y responsabilidad

## Autores y participación

Obras y autores recogidos en este archivo:

- Firmware con aspecto de película Leica-M-FilmLab: @shanleiguang
- Herramienta de reparación de píxeles calientes / líneas defectuosas de la M9: Dabuliuxiansen (Xiaohongshu)
- Investigación de ingeniería inversa del firmware: @jacobjuul, @alexhude, @saramhs5-art
- Investigación del color de la M9: @benbaobaoshigemi, @LaowuENT, @marvinsir, @Starship111-dyx
- Modelo hermano M8: @lukebaze, @gasdevmco, @WarsawYing, @botrx555, @BlackCursive

Gracias a estos autores por su trabajo público: dale una estrella a sus
proyectos en sus propios repositorios para apoyarlos.
¿Has encontrado un error, quieres añadir experiencia de primera mano o eres
autor de una herramienta/firmware y quieres reclamar o retirar tu obra?
Consulta [CONTRIBUTING.md](CONTRIBUTING.md).
Este archivo se mantiene en chino, inglés y español en paralelo; las tres
versiones se mantienen sincronizadas. Versión en chino: [../README.md](../README.md),
versión en inglés: [../en/README.md](../en/README.md).

## Palabras clave

Leica M9, M9-P, M-E, M Monochrom, firmware, 1.216, actualizar firmware Leica M9,
descargar firmware Leica M9, simulación de película, firmware de película,
reparación píxeles calientes, píxel muerto, línea defectuosa, corrosión CCD,
deslaminación CCD, contador de disparos, tarjeta SD, batería Leica M9,
cargador Leica M9, BP-SCL1, 14470, calibración del telémetro;
Leica M9 firmware download, Leica M9 firmware update, hot pixel repair,
CCD corrosion, shutter count;
徕卡 M9 固件下载、胶片固件、亮点修复、CCD 脱膜、快门数

---

<p align="center">
  ⭐ Si te ha servido, dale una <strong>estrella (Star)</strong> para que más usuarios de la M9 lo encuentren ·
  <a href="CONTRIBUTING.md">Contribuir / corregir / reclamar tu obra</a>
</p>
