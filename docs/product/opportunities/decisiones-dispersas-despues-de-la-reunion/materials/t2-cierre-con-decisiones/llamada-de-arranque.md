---
created: 2026-12-10 19:09
test: T2 cierre-con-decisiones
piece: script
---

# Llamada de arranque T2: cierre con decisiones

Con el Team Lead, por Teams, 15 minutos. Él comparte pantalla. Se llega con el filtro del [reclutamiento](reclutamiento.md) pasado y la [hoja de captura](hoja-de-captura.md) abierta.

| Minuto | Qué se hace |
|---|---|
| 0 a 3 | Qué es la prueba (texto fijo) |
| 3 a 8 | El Team Lead crea y fija la tabla |
| 8 a 11 | El cierre de cinco minutos (texto fijo) |
| 11 a 15 | Cuál sesión, aceptación y qué pasa después |

Los textos fijos se dicen como están, iguales para los cinco equipos.

## Qué es la prueba

> Estamos probando una idea chica para que lo decidido en una sesión de trabajo quede en un solo lugar: una tabla fijada en el canal del equipo, que se completa al cierre de la sesión. No es un producto ni una función nueva; es algo que ya viene en Teams. Te pedimos probarlo en tu próxima sesión.

## Cómo fijarla

Lo hace el Team Lead; nosotros lo guiamos. La tabla es la de la [plantilla](plantilla-tabla.md).

1. En el canal del equipo, empieza una publicación nueva.
2. Acciones y aplicaciones → Loop → Tabla.
3. Título: "Decisiones del equipo". Columnas: Decisión, Responsable, Fecha, Sesión. Las filas quedan vacías.
4. Publica.
5. En la publicación: Más opciones → Anclar. Queda en el panel de información del canal.

## El cierre de cinco minutos

> En los últimos cinco minutos de la sesión, con todos presentes, se lee en voz alta lo que se decidió y se escribe en la tabla: una fila por decisión, con responsable y fecha cuando existan. El tablero y el sistema de seguimiento se siguen usando como siempre.

## Cierre de la llamada

- "¿Cuál es tu próxima sesión de trabajo, qué día y a qué hora?" Tiene que ser interna y caer dentro de las dos semanas.
- "¿Aceptas cerrar esa sesión así?" Se anota sí o no. Sin un sí, el equipo no entra.
- "Después de esta llamada no te volvemos a escribir hasta que la sesión haya pasado. Luego te pedimos 10 minutos para mirar juntos la tabla y el canal, con tu pantalla compartida."

## Qué no se hace

- No se dice qué se cuenta ni se mencionan los 15 minutos.
- No se envía resumen, invitación ni recordatorio después de la llamada.
- Nadie del equipo de la prueba entra a la sesión.
- Si pregunta si tiene que avisarle al equipo o ponerse un recordatorio: "Hazlo como lo harías con cualquier acuerdo de tu equipo."

## Antes del primer equipo (una sola vez)

Ensayar en un canal propio: crear la tabla, fijarla, escribir filas a horas conocidas y leerlas en el historial de versiones. El ensayo comprueba dos cosas:

1. Los nombres de los menús de los pasos de arriba, en la versión de Teams que se usa.
2. Que el historial de versiones permita ubicar cada fila respecto de una hora de corte. La documentación de Microsoft confirma fecha, hora y autor por versión; no confirma que se vea qué fila apareció en cuál.

Si el punto 2 falla, la señal no se puede leer y la prueba vuelve a `/design-solution-tests` antes de correr con ningún equipo. El ensayo no cuenta como resultado.
