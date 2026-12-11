<p align="center"><a href="../../05-故障自查/红移与广角偏色.md">🇨🇳 中文</a> | <a href="../../en/05-troubleshooting/red-edge.md">🇬🇧 English</a> | 🇪🇸 Español</p>

# Borde rojo y dominante en gran angular

[Volver al inicio](../README.md) | Palabras clave: borde rojo, red edge, Italian flag, dominante de color

**En resumen: rojo a un lado y cian al otro suele ser el modelo de gran angular mal elegido; corrige la detección antes que el revelado.**

## El síntoma

En cielos o paredes blancas, un borde se va a rojo/magenta y el otro a cian: la «bandera italiana» o red edge. Frecuente en 28 mm o menos, sobre todo 21/18 mm y angulares antiguos compactos; apenas visible desde 35 mm (experiencia de la comunidad).

## Por qué (en simple)

Los rayos del borde de un gran angular llegan muy inclinados al sensor y recorren más cristal de cubierta, cambiando el color. El cuerpo corrige según el modelo de objetivo; modelo equivocado, corrección equivocada.

## Comprueba en este orden

1. **¿Detección correcta?** Con código en Auto, sin código manual — ver [detección de objetivo](../04-guias/deteccion-objetivo-6bit.md). En angulares de terceros prueba modelos Leica parecidos y compara fotos a una pared blanca.
2. **Sin filtro UV/IR de M8**: la M9 no lo necesita y puede causar la dominante.
3. Fotografía la misma pared con un 35/50 mm: sin dominante, el cuerpo está bien y es corrección de angular.

## Arreglo en revelado

- Las correcciones de Lightroom ayudan solo en parte; las herramientas de campo plano (tipo CornerFix, experiencia de la comunidad) lo hacen bien pero exigen perfil por objetivo.
- Dispara en DNG para conservar margen; el JPG de cámara fija la dominante.
- Evita fondos claros y uniformes grandes y deja de notarse (truco práctico de la comunidad).
