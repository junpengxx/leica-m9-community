<p align="center"><a href="../../03-修复工具/README.md">🇨🇳 中文</a> | <a href="../../en/03-repair-tools/README.md">🇬🇧 English</a> | 🇪🇸 Español</p>

# 03 · Herramientas de reparación (píxeles calientes / muertos / líneas defectuosas)

[Volver al inicio](../README.md) | Palabras clave: reparación de píxeles calientes, píxel muerto, línea defectuosa, punto rojo, línea vertical, enmascarado

Los puntos brillantes, puntos rojos o líneas verticales en posiciones fijas
de tus fotos suelen ser píxeles muertos / líneas defectuosas del CCD. Esta
sección recoge pequeñas herramientas de autores de la comunidad que ayudan
con estos problemas.

## Primero, distingue los dos tipos de herramienta

| Tipo | Qué hace | Riesgo |
|---|---|---|
| Herramientas de reparación en posproducción | Corrigen píxeles muertos / líneas defectuosas en archivos DNG/JPEG ya fotografiados, en un ordenador | Bajo: no toca la cámara; haz copia de seguridad de los originales primero |
| Herramientas de enmascarado en cámara | Escriben las coordenadas de los píxeles muertos en la cámara/firmware para que las fotos futuras los eviten automáticamente | Alto: modifica datos internos de la cámara; lee antes con atención las instrucciones y el método de vuelta atrás |

¿No sabes qué problema tienes? Consulta primero la
[Comprobación de corrosión del CCD](../05-diagnostico/corrosion-ccd.md)
para distinguir las manchas de corrosión de los píxeles muertos; los puntos
rojos/blancos brillantes en posiciones fijas, más evidentes con ISO alto y
a veces alargados en una línea vertical, se parecen más a píxeles muertos /
líneas defectuosas.

## Incluidas

| Herramienta | Autor | Tipo | Sistemas | Descarga | Estado |
|---|---|---|---|---|---|
| [Herramienta de reparación de píxeles calientes / líneas defectuosas de la M9](M9-reparacion-pixeles.md) | Dabuliuxiansen | Enmascarado en cámara (escribe la tabla de defectos, riesgo alto) | Se ejecuta localmente en un navegador en Win/macOS/Linux | Publicación original: enlace de Xiaohongshu en la página de la herramienta; el ZIP se ofrecerá en las Releases de este repositorio cuando se confirme el permiso de redistribución | Presentación incluida, a la espera del permiso del autor |
| Reparación de píxeles muertos | Por añadir | Por verificar | Por verificar | Por añadir | Por incluir |

## Principios de inclusión (copyright)

- Una página por herramienta: autor, enlace a la publicación original,
  declaración de copyright, versión, tamaño de archivo, suma de
  comprobación, pasos de uso (con imágenes), comparativa antes/después,
  problemas conocidos.
- **Declarar el copyright no es lo mismo que conceder derechos de
  redistribución.** Antes de realojar un archivo en este repositorio, hay
  que obtener el acuerdo explícito del autor; si no se puede contactar con
  el autor o no ha dado su acuerdo, solo se ofrece una presentación y los
  enlaces originales del autor (incluido el enlace original de Baidu
  Netdisk), y no se copia ningún archivo.
- Autores que quieran reclamar, actualizar o retirar su propia herramienta:
  abrid un issue para contactar con el mantenedor; se atienden primero.

## ¿Quieres aportar tu herramienta?

Consulta [Contribuir](../CONTRIBUTING.md), o envía tus datos al mantenedor
siguiendo la [plantilla de página de herramienta de reparación](plantilla-herramienta.md).
