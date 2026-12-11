---
created: 2026-12-10 19:09
test: T2 cierre-con-decisiones
piece: capture-sheet
---

# Hoja de captura T2: cierre con decisiones

Una copia por equipo (`captura-e1.md` a `captura-e5.md`). Se anotan hechos, con hora. Las opiniones no son señal y no se registran.

## 1. Equipo y procedencia

| Campo | Valor |
|---|---|
| Equipo (código) | E_ |
| Team Lead | |
| Cómo llegó: entrevistado (nombre) / pool de la encuesta (código) | |
| Cuenta del segmento (Business Premium, 100+ licencias, tecnología, 3+ países): sí / no / no se sabe | |
| Tablero externo donde deciden | |
| Sistema de seguimiento (tiene que ser distinto del tablero) | |
| **Procedencia:** equipo del segmento / sustituto | |

Un sustituto (un equipo fuera del segmento, colegas, un rol actuado) sirve para ensayar. Su resultado es `synthetic` y no cuenta para el umbral.

## 2. Llamada de arranque

| Campo | Valor |
|---|---|
| Fecha y quién la hizo | |
| Tabla creada y fijada durante la llamada: sí / no | |
| Aceptó cerrar así su próxima sesión: sí / no | |
| Sesión acordada (fecha y hora) | |
| Sesión interna: sí / no | |
| Contacto entre la llamada y el fin de la sesión (tiene que ser no): no / sí, cuál y quién lo inició | |

## 3. Revisión después de la sesión

El primer contacto es el día hábil siguiente a la sesión, no antes. Son 10 minutos con el Team Lead compartiendo pantalla: abre el historial de versiones de la tabla (desde el componente, o desde el archivo `.loop` en los archivos del canal) y la publicación del canal. Si no puede hacer la llamada, envía capturas del historial.

Preguntas fijas:

> ¿La sesión se hizo? ¿A qué hora empezó y a qué hora terminó?

Solo si la tabla no tiene filas de esa sesión:

> ¿En esa sesión se decidió algo?

No se pregunta si les sirvió ni por qué no escribieron.

| Campo | Valor |
|---|---|
| Fecha de la revisión y quién la hizo | |
| Sesión tomada: la primera / la siguiente (la anterior no tuvo decisiones) | |
| Fecha de la sesión | |
| Hora real de inicio | |
| Hora real de fin | |
| De dónde salen esas horas: aviso de fin de reunión en Teams / lo dijo el Team Lead | |
| **Hora de corte** (fin + 15 minutos) | |
| Sesión sin decisiones, confirmada por el Team Lead: sí / no | |

Si la sesión no tuvo decisiones, no cuenta: se toma la siguiente y se repiten las secciones 3 a 6 en la misma hoja, marcando "la siguiente".

## 4. Filas de la tabla

Una fila de esta tabla por cada fila escrita en la tabla del canal.

| Fila | Decisión (primeras palabras) | Última versión sin la fila (hora) | Primera versión con la fila (hora) | Quién la escribió | Momento |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

"Momento" se completa así:

- **A tiempo:** la primera versión con la fila es anterior o igual a la hora de corte.
- **Más tarde:** la última versión sin la fila es posterior o igual a la hora de corte.
- **No se puede ubicar:** cualquier otro caso. No se estima.

| Campo | Valor |
|---|---|
| Filas en total | |
| Filas a tiempo | |
| Filas más tarde | |
| Personas distintas que escribieron filas más tarde | |
| Filas que no se pueden ubicar | |

## 5. Canal

| Campo | Valor |
|---|---|
| ¿Se pegó en el canal una captura o un PDF del tablero después de la sesión? sí / no | |
| Hora y quién | |

## 6. Cuentas para leer el umbral

Se completan con lo anotado arriba. El umbral y la regla de decisión están en el [archivo de pruebas](../../solution-tests.md) y no se tocan acá.

| Condición | Dato | ¿Se cumple? |
|---|---|---|
| La sesión cuenta (tuvo decisiones) | Sección 3 | sí / no, se toma la siguiente |
| Al menos una decisión escrita durante la sesión o hasta 15 minutos después | Filas a tiempo: __ | sí / no / no se puede leer |
| **El equipo pasa** | | sí / no |
| La tabla se llenó, pero después de la sesión | Filas más tarde: __, escritas por __ personas | sí / no |

Si no hay filas a tiempo y hay alguna que no se puede ubicar, la condición queda como "no se puede leer" y va al análisis así.

## 7. Incidentes

Todo lo que se apartó del diseño: un contacto antes de la sesión, una sesión con invitados, una tabla movida o recreada, un historial que no se pudo leer, una sesión fuera de la ventana.

-
