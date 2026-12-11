<p align="center"><a href="../../04-新手指南/镜头识别与6bit编码.md">🇨🇳 中文</a> | <a href="../../en/04-guides/lens-detection-6bit.md">🇬🇧 English</a> | 🇪🇸 Español</p>

# Detección de objetivo y codificación 6-bit

[Volver al inicio](../README.md) | Palabras clave: codificación 6-bit, detección de objetivo, selección manual, viñeteo, UV/IR

**En resumen: objetivo codificado → Auto; objetivo antiguo sin código → selección manual; con un gran angular equivocado fallan viñeteo y color.**

## Para qué sirve

Los objetivos M actuales llevan seis marcas blanco/negro (código 6-bit) en la bayoneta. El cuerpo los lee para identificar el objetivo, corregir el viñeteo (más visible en gran angular a plena apertura), escribir EXIF y ajustar flashes dedicados. Los objetivos antiguos y de terceros no suelen tener código: hay que decirlo a mano.

## Cómo ajustarlo

1. Pulsa **MENU**: **Lens Detection** es la primera opción.
2. Con código: **Auto**. Sin código: **Manual** y elige el objetivo de la lista (con números de artículo; muchos lo llevan grabado frente a la escala de profundidad). **Off** desactiva la corrección.
3. Recuerda cambiarlo al cambiar de objetivo; la selección manual no sigue al objetivo.

## Si te equivocas

- Modelo más angular que el real: sobrecorrección, esquinas aclaradas y teñidas.
- Modelo más cerrado u Off: queda el viñeteo y aparece dominante roja/cian en bordes (ver [borde rojo](../05-diagnostico/borde-rojo.md)).
- 35 mm o más: efecto menor. 28 mm o menos (sobre todo 21/18 mm): debe ser exacto; en gran angulares de terceros prueba el modelo Leica más parecido (experiencia de la comunidad).

## Filtros UV/IR: en la M9 no, en la M8 sí

El débil corte IR de la M8 volvía morados los tejidos negros y exigía filtro UV/IR en el objetivo. El nuevo cristal de la M9 corta mucho más el IR y Leica indica que ya no hacen falta; un filtro de la época M8 en una M9 puede causar dominante y viñeteo (experiencia de la comunidad): no los mezcles.
