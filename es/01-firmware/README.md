[中文](../../01-固件下载/README.md) | [English](../../en/01-firmware/README.md) | Español

# 01 · Descargas de firmware

[Volver al inicio](../README.md) | Palabras clave: descarga de firmware, 1.216, 1.210, 1.202, actualización, upd

## Empieza aquí

- La versión más reciente es la **1.216** (2017-11-29), para la M9 / M9-P / M-E.
- Para el procedimiento de actualización, consulta
  [Pasos para actualizar el firmware](../04-guias/actualizar-firmware.md)
  y síguelos tal cual.
- Comprobado el 2026-12-11: la zona oficial de descargas de Leica **sigue
  ofreciendo los archivos de firmware 1.202, 1.210 y 1.216** (.upd, unos
  8,8–8,97 MB):
  [Zona de descargas de Leica (M9 y M9-P)](https://leica-camera.com/en-US/downloads?download_area_category=1161&download_area_subcategory=1115&field_media_document_topic=1074&page=4)
  Mientras la web oficial los siga teniendo, descarga primero desde Leica.

> Estado de los archivos de firmware en este repositorio: el mantenedor ha
> decidido archivar también aquí los archivos de firmware, y asume el riesgo
> de que se le pida retirarlos. **La primera versión aún no contiene archivos
> .upd**: la herramienta de publicación inicial solo podía transferir archivos
> de texto; los binarios necesitan un paso de subida aparte. Las sumas de
> comprobación (SHA-256) se medirán desde los archivos oficiales y se
> rellenarán cuando los archivos estén en su sitio; nunca se adivinan ni se
> inventan.

## Tabla completa de versiones

| Versión | Fecha | Qué cambió (en una línea) | Archivo |
|---|---|---|---|
| 1.002 | 2009-09-09 | Versión inicial | Ninguno |
| 1.116 | 2010-03-15 | Zoom/formateo más rápidos, compatibilidad con tarjetas SD, correcciones de dominante de color y viñeteado en gran angular, varias correcciones menores | Ninguno |
| 1.138 | 2010-08-06 | Compatibilidad SDHC, balance de blancos automático, perfiles de usuario, corrección del apagado automático | Ninguno |
| 1.162 | 2011-06-15 | Uniformidad de color con objetivos gran angular, estabilidad del sistema | Ninguno |
| 1.174 | 2011-11-08 | Corrige la compatibilidad con algunas tarjetas de memoria más nuevas (algunas SanDisk UHS-I seguían sin recomendarse en aquel momento) | Ninguno |
| 1.176 | 2011-12-06 | Compatibilidad con tarjetas SanDisk probada | Ninguno |
| 1.196 | 2012-07-23 | Más compatibilidad con tarjetas SD, detección del objetivo APO-Summicron-M 50 f/2 ASPH, gestión de energía | Ninguno |
| 1.202 | 2014 (fecha exacta por verificar) | Detección de los objetivos Summarit-M 35/50/75/90 f/2.4 | .upd oficial, unos 8,8 MB, suma de comprobación por añadir |
| 1.210 | 2016-11 | Detección del objetivo Summaron-M 28 f/5.6 | .upd oficial, unos 8,94 MB, suma de comprobación por añadir |
| **1.216** | **2017-11-29** | **Detección de los objetivos Thambar-M 90 f/2.2 y Noctilux-M 75 f/1.25 ASPH (versión más reciente)** | .upd oficial, unos 8,97 MB, suma de comprobación por añadir |

## Dos confusiones frecuentes

1. La **1.204** mencionada en los foros es una versión instalada por los
   servicios técnicos al sustituir el sensor CCD; nunca fue una descarga
   pública, y lo que se afirma sobre ella no está confirmado oficialmente.
2. Una versión de firmware más alta o más baja **no puede** demostrar si el
   sensor ha sido sustituido. Para juzgar la corrosión, consulta la
   [Comprobación de corrosión del CCD](../05-diagnostico/corrosion-ccd.md).

## Fuentes

- La zona oficial de descargas de Leica y las notas oficiales de las
  versiones 1.202 / 1.210 / 1.216 (comprobado el 2026-12-11).
- Las fechas y notas de la 1.002 a la 1.196 proceden de la Leica Wiki
  (L-Camera-Forum).
