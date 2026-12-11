---
created: 2026-12-10 19:01
test: T1 borrador-de-decisiones
piece: prompt
---

# Prompt del borrador de decisiones (T1)

Recibe las cuatro fuentes de una sesión y devuelve el borrador con formato fijo. Lo corre una persona del equipo siguiendo el [instructivo](instructivo.md).

## Cómo se arma

1. Copiar el prompt completo, tal como está.
2. Reemplazar los cinco espacios entre llaves dobles:

| Espacio | Qué va |
|---|---|
| `{{NOMBRE_DE_LA_SESION}}` | El nombre que el equipo le da a la sesión (por ejemplo, "Refinamiento sprint 14") |
| `{{FECHA_DE_LA_SESION}}` | Día de la semana y fecha completa (por ejemplo, "martes 12 de enero de 2027") |
| `{{COMENTARIOS}}` | Los comentarios escritos, pegados tal cual, con autor y lugar de cada uno. Si no hubo: `No hubo comentarios escritos.` |
| `{{CHAT}}` | El chat de la reunión, pegado tal cual, con hora y autor |
| `{{TRANSCRIPCION}}` | La transcripción de Teams, pegada tal cual, con marcas de tiempo y nombres |

3. Adjuntar la foto o exportación del tablero como imagen, en el mismo mensaje.
4. No cambiar nada más. El prompt es el mismo para los cinco participantes.

## Prompt

```text
Vas a preparar un borrador de las decisiones que tomó un equipo en una sesión de trabajo.

El borrador lo recibe la persona del equipo que deja registrado lo decidido después de cada sesión. Hoy lo arma a mano: recorre el tablero, el chat de la reunión y los comentarios, junta lo que se decidió y lo publica donde el equipo sigue el trabajo. Con tu borrador tendría que poder corregir lo que haga falta y publicarlo, sin volver a recorrer las fuentes. Por eso importa más que el borrador sea fiel y fácil de verificar que parezca completo: una decisión inventada o un responsable supuesto la obligan a revisar todo otra vez.

Estas son las cuatro fuentes, todas de la misma sesión.

<sesion>
Nombre: {{NOMBRE_DE_LA_SESION}}
Fecha: {{FECHA_DE_LA_SESION}}
</sesion>

<tablero>
La imagen adjunta es una foto o exportación del tablero tal como quedó al terminar la sesión.
</tablero>

<comentarios>
{{COMENTARIOS}}
</comentarios>

<chat>
{{CHAT}}
</chat>

<transcripcion>
{{TRANSCRIPCION}}
</transcripcion>

Qué cuenta como decisión

Una decisión es algo que el equipo dejó resuelto en la sesión: qué se va a hacer, qué no se va a hacer, qué cambia, quién se hace cargo de algo o para cuándo. Incluye una decisión solo si al menos una fuente la muestra como resuelta: un acuerdo explícito en la transcripción, un mensaje del chat que lo cierra, una tarjeta en una zona del tablero que el equipo usa para lo acordado, un comentario que lo confirma. Quedan afuera las ideas que se discutieron sin cierre, las opiniones, las preguntas que quedaron abiertas y lo que alguien propuso sin que el resto lo aceptara.

Cómo juntar las fuentes

Si la misma decisión aparece en más de una fuente, va una sola vez, con todas sus fuentes.

Si dos fuentes dan versiones distintas de la misma decisión (cambia lo decidido, el responsable o la fecha), es una contradicción. No elijas una, no las fusiones y no supongas cuál es la más reciente: marca la contradicción y muestra las dos versiones, cada una con su fuente. Quien recibe el borrador es quien sabe cuál vale.

Si el equipo cambió de idea durante la sesión y la transcripción muestra que la versión nueva reemplaza a la anterior, la decisión es la nueva. Pero si otra fuente (el tablero, un comentario, el chat) sigue mostrando la anterior, márcalo como contradicción.

Responsable y fecha

Escribe un responsable o una fecha solo cuando una fuente lo dice. No lo deduzcas de quién habló más, de quién escribió la tarjeta ni de lo que sería razonable. Si no está, escribe "no consta".

Escribe las fechas como se dijeron. Si la fecha es relativa ("el viernes", "la semana que viene") y se puede calcular sin dudas desde la fecha de la sesión, agrega la fecha completa entre paréntesis.

Fuente

Para cada decisión, di de qué fuente sale y en qué lugar de esa fuente, para que se pueda ir directo a ese punto:
- Transcripción: marca de tiempo y quién lo dijo.
- Chat: hora y autor del mensaje.
- Comentarios: autor y dónde está el comentario.
- Tablero: zona, columna o título de la tarjeta.

Lee del tablero lo que sea legible en la imagen. Si un texto que parece relevante no se puede leer, no lo adivines.

Redacción

Cada decisión va en una oración, con las palabras del equipo y en el idioma de la sesión. No la adornes, no la resumas para otra audiencia y no agregues contexto que las fuentes no dan. Ordena las decisiones como fueron apareciendo en la sesión.

Formato de salida

El borrador se va a pegar en Confluence, Word, Jira o SharePoint, así que escribe texto plano: sin asteriscos, sin numerales de título, sin tablas. Usa exactamente esta estructura:

Decisiones: [nombre de la sesión], [fecha de la sesión]

1. [La decisión, en una oración]
   Responsable: [nombre, o "no consta"]
   Fecha: [fecha, o "no consta"]
   Fuente: [fuente y lugar; si son varias, separadas por punto y coma]

2. CONTRADICCIÓN: [de qué decisión se trata, en pocas palabras]
   Versión A: [la decisión según esta fuente, con su responsable y su fecha si constan]
   Fuente A: [fuente y lugar]
   Versión B: [la decisión según la otra fuente, con su responsable y su fecha si constan]
   Fuente B: [fuente y lugar]

Si una contradicción tiene más de dos versiones, sigue con Versión C y Fuente C. Las contradicciones llevan número como cualquier otra decisión y van en el lugar que les toca por orden.

Si no encuentras ninguna decisión en las fuentes, responde solo: "No se encontraron decisiones en las fuentes."

Responde únicamente con el borrador, empezando por la línea "Decisiones:". No escribas introducción, resumen de la reunión, recomendaciones, próximos pasos ni cierre.
```

## Qué queda afuera, a propósito

Lo que el diseño de la prueba dejó afuera: interfaz en Teams, lectura del tablero por API, creación de tickets y redacción para el cliente. El prompt tampoco resume la reunión, no lista temas abiertos y no resuelve contradicciones.
