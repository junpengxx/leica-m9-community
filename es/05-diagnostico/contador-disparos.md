<p align="center"><a href="../../05-故障自查/快门数怎么看.md">🇨🇳 中文</a> | <a href="../../en/05-troubleshooting/shutter-count.md">🇬🇧 English</a> | 🇪🇸 Español</p>

# Cómo consultar el contador de disparos

[Volver al inicio](../README.md) | Palabras clave: contador de disparos, menú oculto, menú de servicio, NumExposures, CCD ID

Los menús normales de la M9 no muestran un contador de disparos; necesitas
el menú oculto. La secuencia de botones que circula en la comunidad es:

1. Enciende.
2. Pulsa **DELETE**, luego en el mando direccional: **Arriba, Arriba, Abajo,
   Abajo, Abajo, Abajo, Izquierda, Izquierda, Izquierda, Derecha, Derecha,
   Derecha**, y luego pulsa **INFO**.
3. Busca **Body Debug Data** en el menú, entra con SET y mira
   **NumExposures**: ese es el contador de disparos.
4. En el mismo menú, **Hardware IDs** muestra el CCD ID (la regla práctica
   de la comunidad para la generación del sensor; consulta la
   [Comprobación de corrosión del CCD](corrosion-ccd.md)).
5. Apaga para salir.

> Advertencia: el menú oculto contiene elementos de calibración de servicio
> como Colour Shading y Black Level, pensados para técnicos de reparación.
> **No los abras ni los cambies**: unos valores equivocados afectan a la
> calidad de imagen y no puedes restaurarlos tú mismo. Lee solo los números
> y luego apaga.
>
> Nota: las fuentes difieren ligeramente en el número de pulsaciones de
> «Derecha» (2 frente a 3); la secuencia de arriba es la versión más
> extendida. Si no se abre a la primera, apaga y empieza de nuevo: no pulses
> otros elementos al azar.

Fuente: el método del menú oculto registrado en el L-Camera-Forum y en
tutoriales de la comunidad.
