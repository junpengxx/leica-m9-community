<p align="center"><a href="../08-常见问题.md">🇨🇳 中文</a> | <a href="../en/08-faq.md">🇬🇧 English</a> | 🇪🇸 Español</p>

# 08 · Preguntas frecuentes

[Volver al inicio](README.md) | Palabras clave: preguntas frecuentes, dudas comunes, firmware más reciente, SDXC, corrosión

**¿Cuál es el firmware más reciente?**
El 1.216 (2017-11-29), para la M9 / M9-P / M-E.
Descargas y tabla de versiones: [01-firmware](01-firmware/README.md).

**¿Dónde descargo el firmware?**
Comprobado el 2026-12-11, la zona oficial de descargas de Leica sigue
ofreciendo el 1.202 / 1.210 / 1.216; prefiere la web oficial. Los enlaces
están en la página del firmware.

**¿Cómo actualizo?**
Sigue los [pasos para actualizar el firmware](04-guias/actualizar-firmware.md);
lleva unos 3 minutos, y los ajustes vuelven a los valores por defecto
después.

**¿Puedo usar una tarjeta de 64 GB?**
No. Solo se admiten SD (≤2 GB) y SDHC (≤32 GB); la SDXC no se reconoce.
Consulta [Elegir una tarjeta SD](04-guias/tarjetas-sd.md).

**¿Qué batería debería comprar?**
La BP-SCL1 (14464), cargador 14470. La BP-SCL2 es para la M240: no la
compres.
Consulta [Batería y cargador](04-guias/bateria-cargador.md).

**¿Cómo compruebo la corrosión?**
Fotografía el cielo o una pared blanca con una abertura pequeña y busca
ampliado en un ordenador manchas con un halo de borde blanco.
Consulta la [Comprobación de corrosión del CCD](05-diagnostico/corrosion-ccd.md).

**¿Dónde está el contador de disparos?**
NumExposures, bajo Body Debug Data en el menú oculto.
Consulta [Cómo consultar el contador de disparos](05-diagnostico/contador-disparos.md).

**¿Puede la versión de firmware demostrar que el sensor fue sustituido?**
No. Usa el CCD ID (regla práctica de la comunidad: ≥15 es la versión
mejorada) + documentación de la sustitución + una prueba del cielo.

**¿Y si el parche telemétrico está desalineado?**
Júzgalo primero con la
[comprobación del telémetro](05-diagnostico/comprobar-telemetro.md);
en la mayoría de los casos envíala a calibrar en lugar de girar tornillos
primero.

**¿Y los píxeles calientes, puntos rojos o líneas verticales en las fotos?**
Distingue primero la corrosión de los píxeles muertos/líneas defectuosas, y
luego consulta las herramientas de la comunidad en
[03-herramientas-reparacion](03-herramientas-reparacion/README.md)
(reparación en posproducción y enmascarado en cámara, con distintos niveles
de riesgo).

**¿Hay firmware modificado para color de película directo de cámara?**
Consulta [02-firmware-comunitario](02-firmware-comunitario/README.md):
firmware con aspecto de película de autores de la comunidad, presentado
aquí con enlaces a los propios repositorios de los autores. El flasheo
conlleva riesgo; prepara primero el firmware oficial para poder volver
atrás.
