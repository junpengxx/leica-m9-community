<p align="center"><a href="../../05-故障自查/CCD脱膜自查.md">🇨🇳 中文</a> | <a href="../../en/05-troubleshooting/ccd-corrosion.md">🇬🇧 English</a> | 🇪🇸 Español</p>

# Comprobación de corrosión del CCD

[Volver al inicio](../README.md) | Palabras clave: deslaminación, corrosión del sensor, manchas blancas, CCD ID, M9 de segunda mano

**En resumen: fotografía un cielo azul o una pared pálida desenfocados a abertura pequeña y mira al 100 % — manchas con halo blanco que sobreviven a la limpieza significan corrosión; puntos oscuros sin halo suelen ser solo polvo.**

## Contexto: qué es este problema

Los sensores de la M9 / M9-P / M-E / M Monochrom (versión CCD) están tras un
cristal protector cuyo recubrimiento puede corroerse, apareciendo en las
fotos como **pequeñas manchas con un halo blanco**, más evidentes con
aberturas pequeñas (f/5.6–f/22) y a menudo invisibles en fotos cotidianas a
plena abertura. No es suciedad superficial: frotar no lo quita.

Cronología confirmada:

- Leica reconoció públicamente el problema a finales de 2014 y entonces
  sustituía los sensores afectados gratis.
- Los sensores sustituidos a partir de junio de 2015 son la versión mejorada
  (otro cristal protector); los cuerpos reparados después se consideran en
  general libres del problema.
- En agosto de 2020 Leica anunció que este CCD estaba descatalogado y que
  ya no se ofrecería la sustitución del sensor, sustituida por ofertas de
  recompra (trade-in) de cámaras nuevas para los cuerpos afectados
  confirmados. La página de reparaciones de Leica sigue diciendo:
  producción del CCD terminada, sensores defectuosos no sustituibles, demás
  reparaciones posibles hasta nuevo aviso, condiciones de recompra en
  Customer Care (sujeto a la política vigente de Leica).

Al comprar de segunda mano hoy, la pregunta clave no es «¿tiene garantía?»
sino **¿se sustituyó este sensor por la versión mejorada y muestra corrosión
ahora?** — se responde con documentación y una foto de prueba.

## Cómo comprobarlo tú mismo (5 minutos)

1. Pon el ISO al mínimo (160); dispara en DNG+JPEG o solo JPEG.
   El JPEG es fácil de inspeccionar y de enviar a un vendedor o reparador.
2. Monta un objetivo de 35mm o 50mm y cierra a la abertura más pequeña
   (f/16 o f/22). Evita angulares: su dominante de borde
   (ver [borde rojo](borde-rojo.md)) enturbia el juicio.
3. Apunta a un cielo despejado o una pared pálida: enfoca a la distancia más
   cercana para el cielo, a infinito para la pared; en cualquier caso, haz
   que la imagen quede completamente desenfocada. Cuanto más uniforme, mejor;
   evita cielos con nubes.
4. Mueve la cámara suavemente durante la exposición para difuminar el
   detalle del fondo, dejando solo las marcas del sensor. No sobreexpongas
   hasta blanco puro: eso borra las manchas pálidas. Busca un azul claro /
   gris claro con tono visible.
5. Mira la foto en un ordenador al 100 % y recorre esquinas y centro.
   No juzgues en la pequeña pantalla de la cámara; las manchas son demasiado
   pequeñas.
6. Si dudas, repite en la otra orientación (vertical/horizontal): las
   manchas fijas en las coordenadas del encuadre y presentes con otro
   objetivo están en el sensor, no en el motivo ni en el objetivo.

## Interpretar el resultado: corrosión, polvo u hongos

| Lo que ves | Lo más probable | Siguiente paso |
|---|---|---|
| Manchas con halo de borde blanco, como pequeñas marcas de agua, que siguen tras limpiar | **Corrosión / deslaminación** | Ver «Si encuentras corrosión» más abajo |
| Puntos oscuros pequeños de borde más firme, evidentes a abertura pequeña, invisibles a plena abertura | Polvo corriente | Limpia el sensor y repite la foto para comparar; ver [limpieza del sensor](../04-guias/limpieza-sensor.md) |
| Marcas filamentosas, ramificadas, como ramitas o telarañas | Hongos (normalmente en el objetivo, rara vez en el sensor) | Descarta primero el objetivo; si se confirma en el sensor, no sigas con limpieza húmeda: envíala a limpieza/inspección profesional |
| Una línea brillante o una fila entera de píxeles malos | No es corrosión; posible línea muerta / píxeles calientes | Ver las páginas de herramientas de reparación; no lo trates como corrosión |

Tres avisos:

- **Polvo y corrosión suelen coexistir.** Puntos oscuros de polvo más
  manchas con halo blanco en el mismo fotograma es una combinación frecuente;
  que «algunas manchas salieran al limpiar» no absuelve al sensor.
- Juzga en este orden: foto → limpieza → foto con los mismos ajustes.
  Lo que desaparece era polvo; las manchas con halo blanco inalteradas en
  sitio y forma son corrosión.
- Hongos y corrosión a veces se confunden en una foto. Si no lo distingues,
  no adivines: envía el archivo original a un reparador o al servicio de
  Leica. Eso vale más que frotar diez veces.

## Pruebas de apoyo (no sustituyen la foto de prueba)

- CCD ID en el menú oculto: la experiencia de la comunidad sostiene que
  **15 o más** es el sensor mejorado (cómo llegar: consulta el
  [contador de disparos](contador-disparos.md)). Es experiencia de la
  comunidad, no un criterio oficial, y las fuentes no coinciden del todo en
  el umbral. Al comprar de segunda mano, pide aun así la documentación de
  la sustitución (factura de servicio Leica con fecha) y haz tú mismo la
  prueba del cielo.
- La versión de firmware no puede demostrar si el sensor ha sido sustituido,
  y tampoco la antigüedad del número de serie.
- Si el vendedor afirma «sensor sustituido» sin papeles, trátalo como no
  sustituido y negocia desde el resultado de la foto de prueba.

## Si encuentras corrosión: opciones reales

1. **Contacta primero con el servicio de atención al cliente de Leica**
   para confirmar la política vigente de recompra: si aceptan tu cuerpo, qué
   modelos ofrecen y en qué condiciones. Las políticas y listas de modelos
   cambian; no decidas con precios de hilos antiguos.
2. **Sustitución independiente del cristal protector**: algunos reparadores
   cambian solo el cristal. Precios y métodos varían mucho según país y
   taller, así que esta página no lista presupuestos. Antes de enviarla,
   pregunta claramente: qué cristal se monta (con corte IR o no, grosor
   frente al original), si incluye recalibración de sombreado de color y del
   telémetro, cuánto dura la garantía y si aceptan la M Monochrom (versión
   CCD) (varía según el taller — por verificar).
3. **Seguir usándola**: con pocas manchas que solo aparecen a abertura
   pequeña sobre fondos uniformes, el uso cotidiano a plena abertura puede
   apenas verse afectado, y las manchas se clonan en revelado. Pero la
   corrosión no se cura sola, y si se extiende y a qué ritmo no tiene una
   respuesta única fiable (por verificar): haz una foto de prueba antes de
   trabajos importantes.
4. **Revenderla**: declara la corrosión e incluye la imagen de prueba.
   La corrosión oculta es la disputa más común en ventas de M9 usadas.

## Notas

- No frotes el sensor tú mismo; los arañazos por una limpieza inadecuada no
  estaban cubiertos por la garantía/gestión de buena voluntad de Leica en
  aquel momento, y arañazos más corrosión dificultan el juicio posterior.
- Guarda el archivo de prueba original. Para Leica, un reparador o una
  disputa con el vendedor, el JPEG/DNG a tamaño completo es la prueba útil;
  una captura de pantalla no.
- Al inspeccionar un cuerpo usado, haz esta comprobación junto con la del
  [telémetro](comprobar-telemetro.md) y el
  [contador de disparos](contador-disparos.md) antes de hablar de precio.

## Errores comunes

- «Sin manchas a plena abertura = sin corrosión»: falso. La corrosión se ve
  a abertura pequeña; hay que hacer la prueba tal como se describe.
- «CCD ID ≥ 15, no hace falta probar»: es experiencia de la comunidad, no un
  criterio oficial, y el número no prueba el estado actual del sensor.
- «Limpiando más saldrá»: la corrosión está en el recubrimiento del cristal.
  Frotar más fuerte solo añade arañazos.
- «Leica aún lo cambia gratis»: la sustitución gratuita y la posterior de
  pago han terminado; desde agosto de 2020 la vía oficial es solo la
  recompra (sujeto a la política vigente).

## Fuentes

- Página de reparaciones de Leica (CCD descatalogado, sin sustitución, recompra vía Customer Care): https://leica-camera.com/en-DK/repair-maintenance
- Red Dot Forum, método de prueba de corrosión y actualización del programa de recompra: https://www.reddotforum.com/content/2024/12/leica-adds-sl3-option-to-ccd-sensor-corrosion-upgrade-program/
- Red Dot Forum, reconocimiento de 2014 y sensor mejorado de junio de 2015: https://www.reddotforum.com/content/2017/05/leica-issues-update-on-ccd-corrosion/
- Noticia de la descatalogación del CCD en agosto de 2020: https://www.diyphotography.net/leica-discontinues-m9s-ccd-sensors-you-can-no-longer-replace-defective-ones/
- 8 Camera (Londres): desmontaje y corrosión del sensor M9, comprobaciones previas a la compra (2026-11-30): https://8camera.com/stories/leica-m9-sensor-corrosion
