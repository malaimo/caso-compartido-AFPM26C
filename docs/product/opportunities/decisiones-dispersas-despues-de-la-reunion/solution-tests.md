---
created: 2026-12-10 18:54
opportunity: decisiones-dispersas-despues-de-la-reunion
solutions: docs/product/opportunities/decisiones-dispersas-despues-de-la-reunion/solutions.md
status: ready
---

# Pruebas de solución para: lo decidido en la sesión de trabajo se registra a mano después

## Por qué probar

Hay dos alternativas en prueba, en paralelo: A2 `borrador-de-decisiones` y A3 `cierre-con-decisiones`. El dolor está evidenciado (12 entrevistas `real`, encuesta direccional), pero nadie reaccionó a ninguna de las dos soluciones. De A2 no sabemos si quien registra confía en un borrador o lo revisa todo igual. De A3 no sabemos si el ritual sobrevive a la primera sesión: lo nativo se abandonó en 8 de 8 primeros intentos. La creencia #6 de la oportunidad sigue sin verificar; estas pruebas no la resuelven.

## T1. borrador-de-decisiones: borrador generado con IA tras una sesión real

- **Test status:** ready
- **Designed:** 2026-12-10
- **Belief under test:** #8 "Quien registra lo decidido corrige el borrador reconciliado y lo publica sin volver a recorrer el tablero, el chat y los comentarios uno por uno, y le lleva menos que armarlo a mano." En esta prueba el borrador suma una cuarta fuente: la transcripción de la reunión.
- **Risk:** [value]
- **Test type:** wizard-of-oz
- **What we do:**
  1. Antes de la sesión, quien registra dice cuánto le llevó el último registro de una sesión de este tipo. Ese es su tiempo de base.
  2. La sesión se hace con la transcripción de Teams activada.
  3. Al terminar nos da cuatro fuentes: una foto o exportación en imagen del tablero, los comentarios escritos sobre la sesión (en el tablero y, si los hay, en el sistema de seguimiento o el documento), el chat de la reunión y la transcripción.
  4. Una persona del equipo corre el prompt con esas cuatro fuentes y entrega el borrador en 30 minutos, sin editarlo a mano: lista de decisiones con responsable y fecha cuando existen, la fuente de cada una, y las contradicciones marcadas con las dos versiones.
  5. Quien registra lo corrige y lo publica donde publica siempre, con pantalla compartida. El observador no interviene.
- **With whom:** 5 personas que registran lo decidido en equipos del segmento, con sesiones transcritas cuyo resultado queda en dos o más lugares. Al menos 3 registran por encargo (coordinadora, consultor, Scrum Master). Reclutamiento por referencia de los Team Leads entrevistados (Tomás, Héctor por Itzel, Diego por Joaquín) y del pool de la encuesta (R023, R036, R040). Cada participante acepta por escrito que las cuatro fuentes se procesen con un modelo de IA.
- **Material needed:** un prompt que recibe foto del tablero, comentarios escritos, chat y transcripción, y devuelve el borrador con el formato fijo (decisión, responsable, fecha, fuente, marca de contradicción con las dos versiones); un instructivo para quien lo corre, con el límite de 30 minutos y la regla de no editar la salida; una hoja de captura con tiempo de base, minutos de abrir a publicar, cada fuente abierta y para qué ítem, si publicó el borrador o armó otro, y cuántas decisiones corrigió, agregó o borró sobre el total. Queda afuera: interfaz en Teams, lectura directa del tablero por API, creación de tickets, redacción para el cliente.
- **Material:** [materials/t1-borrador-de-decisiones/](materials/t1-borrador-de-decisiones/) (prompt, instructivo, hoja de captura, reclutamiento), construido el 2026-12-10
- **Duration:** una sesión por participante, observación de hasta 45 minutos. Ventana total hasta el 2027-01-22.
- **Signal and threshold:** un participante pasa si cumple las tres: (a) publica el borrador corregido como registro de la sesión, sin armar otro aparte; (b) abre las fuentes solo para las contradicciones marcadas y hasta 3 ítems más, sin recorrer ninguna entera; (c) tarda de abrir a publicar la mitad o menos de su tiempo de base. La prueba pasa con 4 de 5. Un borrador cuenta como defectuoso si el participante corrige, agrega o borra más de un tercio de las decisiones.
- **Decision rule:** continue si pasan 4 o 5 · change si pasan 2 o 3, o si pasan menos de 4 y 3 o más borradores fueron defectuosos (falló la generación; se mejora el prompt y se prueba de nuevo), o si 4 o más publican pero recorren una fuente entera · discard si pasa 1 o ninguno con 2 o menos borradores defectuosos.
- **Expected provenance:** real
- **Next step if it passes:** consulta con tech sobre leer el tablero y sus comentarios con los permisos que IT ya otorga, en lugar de la foto y la copia manual (la creencia de factibilidad se registra antes), y repetir la prueba con 15 personas que registran.

## T2. cierre-con-decisiones: la primera sesión con la tabla fijada

- **Test status:** ready
- **Designed:** 2026-12-10
- **Belief under test:** #9 "Los equipos del segmento que deciden sobre un tablero externo escriben las decisiones en una tabla fijada en el canal al cierre de la sesión, y lo siguen haciendo después de la tercera sesión sin que nadie se lo recuerde."
- **Risk:** [value]
- **Test type:** field-trial
- **What we do:**
  1. Llamada de 15 minutos con el Team Lead: fija la tabla de Loop en el canal del equipo y acepta cerrar su próxima sesión de trabajo leyendo y escribiendo ahí las decisiones.
  2. No hay ningún contacto más hasta después de la sesión.
  3. Tras la sesión se revisa el historial de versiones de la tabla y el canal.
  4. Una sesión sin decisiones, confirmada por el Team Lead, no cuenta: se toma la siguiente.
- **With whom:** 5 equipos del segmento que deciden sobre un tablero externo, en sesiones internas, con un sistema de seguimiento distinto del tablero y una sesión de trabajo en las próximas dos semanas. Reclutamiento entre los entrevistados (Tomás, Andrés, Carolina) y el pool de la encuesta (R001, R031, R037, R040). Quedan afuera los equipos cuyo tablero es la fuente de verdad.
- **Material needed:** una plantilla de tabla de Loop (decisión, responsable, fecha, sesión); media página para la llamada de arranque, con cómo fijarla y el cierre de cinco minutos; una hoja de captura con fecha y hora de la sesión, hora de cada fila según el historial, quién escribió, cuántas filas, y si además se pegó una captura del tablero. Queda afuera: recordatorios, bots, traspaso a Jira, sesiones con invitados.
- **Material:** [materials/t2-cierre-con-decisiones/](materials/t2-cierre-con-decisiones/) (plantilla de la tabla, llamada de arranque, hoja de captura, reclutamiento), construido el 2026-12-10
- **Duration:** una sesión por equipo. Ventana total hasta el 2027-01-09.
- **Signal and threshold:** un equipo pasa si la tabla tiene al menos una decisión escrita durante la sesión o hasta 15 minutos después de terminada. Una fila escrita más tarde por una sola persona no cuenta: eso es la reconciliación de siempre. La prueba pasa con 4 de 5.
- **Decision rule:** continue si pasan 4 o 5 · change si pasan 2 o 3, o si la tabla se llena pero después de la sesión (el lugar fijo sirve y el ritual no; esa versión se prueba de nuevo) · discard si pasa 1 o ninguno.
- **Expected provenance:** real
- **Next step if it passes:** los mismos equipos siguen sin contacto hasta su cuarta sesión. Se mide si escriben al cierre en la tercera y la cuarta, que es la segunda mitad de la #9. Se diseña como T3, con su propio umbral.

**Variante si las pruebas corren en serie** (pedida por Martín Alaimo el 2026-12-10): si T2 corre después de T1 y no en paralelo, la tabla del canal llegaría ya cargada con el borrador de decisiones de A2. Eso cambia el mecanismo de A3: el equipo revisa en lugar de escribir, y ya no prueba la #9. Se diseña como test nuevo, con su propia creencia registrada antes.

## Results

## Decision
