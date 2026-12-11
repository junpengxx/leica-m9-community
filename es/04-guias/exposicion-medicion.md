<p align="center"><a href="../../04-新手指南/曝光与测光.md">🇨🇳 中文</a> | <a href="../../en/04-guides/exposure-metering.md">🇬🇧 English</a> | 🇪🇸 Español</p>

# Exposición y medición en la M9

[Volver al inicio](../README.md) | Palabras clave: medición ponderada al centro, compensación de exposición, histograma, bloqueo de medición

**En resumen: La M9 solo tiene medición ponderada al centro, muy marcada; nada de medición inteligente moderna. Recuerda: «sujeto claro, suma; sujeto oscuro, resta», mide primero sobre el sujeto y luego encuadra.**

## Antecedentes

La M9 ofrece prioridad de apertura (A) y exposición manual. La medición es TTL ponderada al centro, sobre las láminas claras de la primera cortinilla; el manual dice que es «fuertemente ponderada al centro: en esencia solo una zona central se calibra a un gris medio». No reconoce caras, cielos ni contraluces: ese juicio es tuyo.

## Cómo mide: la cámara solo conoce el gris 18 %

El fotómetro se calibra a una reflectancia del 18 % (gris medio): supone que el centro tiene un brillo medio y expone en consecuencia. Centro sobre una pared blanca: sale gris (subexpuesta). Centro sobre un abrigo negro: sale gris (sobreexpuesto).

De ahí la regla: sujeto más claro que el gris medio (nieve, paredes blancas, ropa clara en el centro), suma compensación; sujeto más oscuro (ropa negra, fondo oscuro), resta. No hay una cifra fija: empieza en ±0,7–1,3 EV y mira el histograma (experiencia de la comunidad).

## Tres formas de trabajar

**Bloqueo de medición (modo A)**: apunta el centro del visor al sujeto o a una zona de brillo medio, pulsa el disparador hasta el segundo punto para bloquear (aparece un punto rojo sobre las cifras), mantén, reencuadra y dispara. Ojo: cambiar la apertura tras bloquear no cambia la velocidad bloqueada y expondrá mal; con el disparo Soft el bloqueo no está disponible.

**Compensación de exposición**: ±3 EV en pasos de 1/3 EV, por menú o dial. Se mantiene hasta que la cancelas: olvidarla es la causa clásica de una serie entera sobreexpuesta.

**Exposición manual**: fija apertura y velocidad con las flechas/punto LED del visor. Con luz estable (interiores, calle nublada) una exposición manual fija es más predecible que el modo A saltando entre fotos (experiencia de la comunidad).

## Cómo leer el histograma

En reproducción, INFO muestra el histograma RGB. Pegado a la pared derecha: altas luces quemadas sin detalle; a la izquierda: negros aplastados. El CCD de la M9 tiene poco margen en altas luces: vale más subexponer un poco para protegerlas que sobreexponer, porque lo quemado no se recupera ni del DNG (experiencia de la comunidad).

El brillo de la pantalla no es fiable: que se vea oscura al sol no significa subexposición. Fíate del histograma. Al ampliar en reproducción, el histograma se recalcula para la zona mostrada, útil para revisar solo el sujeto.

## Diferencia con la medición moderna

Las cámaras modernas usan medición matricial con detección de escenas y caras y resuelven el contraluz solas. La M9 no tiene nada de eso: un retrato a contraluz con el centro claro subexpondrá la cara salvo que bloquees la medición en la cara o sumes compensación.

La ventaja es la previsibilidad total: el mismo brillo central da siempre la misma exposición. Cuando «centro en X, sumo/resto Y» se vuelve hábito, la exposición es más estable que con medición inteligente (experiencia de la comunidad).

## Notas

- En modo A la cámara elige la velocidad: vigila velocidades demasiado lentas para disparar a pulso; un techo de ISO automático ayuda (ver [ruido a ISO alto](iso-alto-ruido.md)).
- Contraluz, escenario y nieve: revisa el histograma en la primera foto, no al final de la serie.

## Errores frecuentes

- Esperar que la M9 detecte el contraluz: no lo hace; un centro claro subexpone todo.
- Dejar la compensación puesta para la siguiente serie.
- Juzgar la exposición por el brillo de la pantalla y no por el histograma.
- Cambiar la apertura tras bloquear la medición esperando que la velocidad siga: no sigue.

## Fuentes

- [Datos técnicos Leica M9/M9-P (PDF oficial)](https://leica-camera.com/sites/default/files/pm-29341-Leica-M-9--M-9-P_Technical-Data_en.pdf)
- [Manual de instrucciones M9 (bloqueo y compensación)](https://manualzilla.com/doc/7016181/leica-m9-instruction-manual)
