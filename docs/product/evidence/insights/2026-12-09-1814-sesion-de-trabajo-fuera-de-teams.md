---
created: 2026-12-09 18:14
opportunity: sesion-de-trabajo-fuera-de-teams
source: survey
survey_design: docs/product/evidence/surveys/2026-12-07-1849-sesion-de-trabajo-fuera-de-teams.md
results: docs/product/evidence/surveys/2026-12-07-1849-sesion-de-trabajo-fuera-de-teams.csv
n: 36 calificadas (19 producto, 17 panel) de 40 entradas
beliefs: "#1, #2"
---

# Análisis de encuesta: la sesión de trabajo fuera de Teams

## Tamaño de la muestra y límites

| | Producto | Panel | Total |
|---|---|---|---|
| Entradas | 20 | 20 | 40 |
| Descalificadas | 1 (contribuidor individual) | 3 (S2 = No, <100 personas, 2 países) | 4 |
| Calificadas (completas + parciales) | **19** (18 + 1) | **17** (16 + 1) | **36** |
| Objetivo | 30 | 30 | 60 |

- **Ningún canal llegó a 30 respuestas, así que todo es direccional.** Se reportan cantidades ("x de n"), no porcentajes. No se puede calcular la tasa de respuesta del canal en producto porque su alcance es `unknown`. El panel compró 30 respuestas y entraron 20.
- **El corte principal por Q3 se puede hacer.** El grupo "externos frecuentes" tiene 15 personas, por encima del mínimo de 10, así que no hizo falta poner cuota. Igual está justo en 15: se lee como señal, no como comparación.
- **Calidad de los datos:**
  - **R016** respondió en 104 s, marcó "la uso seguido" en las tres funciones de Q8, dijo "No sabía que Teams tenía algo" y escribió "ok" en Q12. Las respuestas se contradicen. Queda en los números porque no cambia ninguna conclusión.
  - **R004 y R040** son del mismo tenant (tnt-91e4aa).
  - **R020** trabaja en una empresa de herramientas de colaboración (R1 = Sí). Queda en la encuesta, pero no se cuenta como candidato a entrevista.
  - **Fechas:** las respuestas van del 2026-12-10 al 2027-01-08, después de la fecha en que se escribió este análisis. Se toman como fechas del caso.
- **"Otro" en Q6** lo marcaron 3 de 35, por debajo del 15%. Las opciones cubrieron el terreno.
- **Recodificaciones:**
  - El "Otro" de R034 en Q7 ("el cliente no tiene Teams, usan Google") se recodifica como *exigencia del cliente*.
  - El "Otro" de R030 en Q6 ("todo el seguimiento ya está en ClickUp") se lee como *decisión previa*. Su motivo principal en Q7 ya era decisión previa.

## O1 — Por qué hacen la sesión afuera (creencia #1)

**Qué creíamos:** que salen de Teams porque lo nativo no alcanza.

**Motivo principal (Q7, n = 35, con la recodificación de R034):**

| Motivo | Total | Producto | Panel |
|---|---|---|---|
| Costumbre ("mi equipo ya trabaja ahí") | 10 | 6 | 4 |
| Decisión previa (es el estándar de la empresa) | 7 | 4 | 3 |
| Exigencia del cliente | 5 | 3 | 2 |
| Externos no pueden entrar o editar | 5 | 1 | 4 |
| **Lo nativo no alcanza (insuficiencia)** | **3** | 2 | 1 |
| Continuidad (el trabajo sigue antes y después) | 3 | 1 | 2 |
| No sabía que Teams tenía algo | 2 | 1 | 1 |

- **La insuficiencia es el motivo principal de 3 de 35.** Es el número que decide, y es bajo en los dos canales.
- Costumbre y estándar suman 17 de 35. Externos y cliente suman 10.
- Como motivo secundario (Q6, varias respuestas), la insuficiencia aparece en 9 de 35: está presente, pero casi nunca decide.

**Hay dos poblaciones distintas según Q3:**

| | Externos frecuentes (n = 15) | Externos poco frecuentes (n = 21) |
|---|---|---|
| Motivo principal | Externos o cliente: **10 de 15**. Continuidad: 3. Insuficiencia: 0 | Costumbre o estándar: **16 de 20**. Insuficiencia: 3 |
| Q1: 10 o más sesiones en 30 días | 9 de 15 | 1 de 21 |
| Q5: el tablero lo editan "yo y otras personas" | 14 de 15 | 6 de 21 |
| Q10: asientos pagos centralmente por IT | 10 de 15 | 2 de 19 |
| Q11: más de 25 asientos pagos | 8 de 13 | 0 de 8 |
| Herramienta de la última reunión (Q2) | Miro: 11 de 15 | Variada (Docs, Mural, Notion) |

**El grupo con externos frecuentes no es un corte limpio.** Coincide con el rol y con la industria:
- 9 de los 12 gerentes están en ese grupo, contra 6 de los 24 Team Leads.
- En el canal en producto, los 4 respondentes de Servicios IT están en ese grupo, contra 1 de 13 de Software.

O sea, "trabajar con externos" parece un patrón de **consultoras y servicios**, no del Team Lead de producto que describe Valeria.

**Diferencia entre canales:** el panel tiene el doble de externos frecuentes (10 de 17, contra 5 de 19 en producto). El sesgo ya estaba previsto en el diseño: el canal en producto deja afuera a quien mudó la sesión a Zoom o Meet con el cliente. R011 lo dice directo: *"La mitad de mis sesiones son en Zoom o Meet porque el cliente no usa Teams"*. Entonces la mezcla total de motivos depende de la mezcla de canales. El corte por Q3 es más confiable que el total.

**Decisión que sugiere:** no seguir a `/explore-solutions` con la oportunidad enmarcada como "faltan funciones". Hay que reenmarcarla en dos:
- **(a) Colaboración entre organizaciones:** sesiones frecuentes, Miro pagado por IT, el motivo es el acceso de externos.
- **(b) Herramienta ya adoptada por costumbre o estándar:** acá el problema es el costo de cambiar, no un hueco de funciones.

## O2 — Externos y continuidad

- **Externos:** 15 de 36 tienen gente de otra organización en la mitad o más de sus sesiones. 8 de 36 nunca.
- **El tablero ya existía antes de la reunión** en 29 de 36. **Alguien lo volvió a abrir después** en 32 de 36, y en 25 de 36 lo hicieron otras personas además del que respondió.
- **La continuidad es casi universal como comportamiento, pero casi nunca se elige como motivo** (3 de 35 como principal). El tablero vive fuera de la reunión, y el Whiteboard de Teams vive dentro de la reunión. Ese desajuste aparece en lo que escribieron, no en los motivos que marcaron:
  - *"el tablero tiene que estar vivo toda la semana y en Teams queda enterrado en el chat"* (R032)
  - *"Loop esta bien pero nadie lo encuentra despues"* (R040)

**Decisión que sugiere:** el problema se parece más a "trabajar entre organizaciones y entre reuniones" que a "faltan funciones". Es la hipótesis de reencuadre que planteaba O2.

## O3 — Qué probaron de lo nativo (Q8, n = 34)

| | Lo usa (a veces o seguido) | Lo probó y lo dejó | Lo conoce, nunca lo usó | No sabe qué es |
|---|---|---|---|---|
| Whiteboard | 3 | **12** | 12 | 7 |
| Notas (Loop) | 10 | 3 | 13 | 8 |
| Polls | **22** | 2 | 9 | 1 |

- **Whiteboard** es la función que se abandona.
- **Notas (Loop)** tiene un problema de descubribilidad: 21 de 34 nunca las usaron o no saben qué son.
- **Polls** funciona.

**Por qué lo dejaron (Q9, 10 respuestas):**

| Tema | Menciones | Cita |
|---|---|---|
| Los externos no pueden entrar, editar o ver | 4 (R002, R011, R022, R036) | *"Lo dejamos por eso, no por funciones"* (R022) |
| Faltan funciones (templates, votar con puntos, timer, agrupar stickies, componentes de diseño) | 3 (R005, R014, R033) | *"le faltan cosas basicas, votar con puntos, timer, agrupar stickies"* (R033) |
| Usabilidad o rendimiento | 2 (R001, R027) | *"se trababa, se movian las cosas solas"* (R027) |
| No encontrar el contenido después | 1 (R001) | *"no encontre donde habia quedado guardado"* (R001) |
| Sin dato | 1 (R034) | — |

**Decisión que sugiere:** el hueco es mixto. Para quien trabaja con externos, es **de acceso**. Para quien trabaja puertas adentro, es **de funciones y de calidad** (5 menciones). Para las notas (Loop), es **de descubribilidad**.

## O4 — Asientos pagos (contexto para la creencia #2)

- **Q10 (n = 34):** 21 tienen asientos pagos (12 los paga IT de forma central, 9 el área o con una tarjeta del equipo), 4 solo planes gratuitos, 7 no tienen y 2 no saben.
- **Q11:** 8 tienen más de 25 asientos, y **los 8 están en el grupo de externos frecuentes.**
- **Límite de la pregunta:** Q11 mide asientos del equipo, no de la cuenta. No sirve para compararla con el punto de equilibrio de 40–45% de la cuenta que salió de la investigación.
- **Lectura:** el gasto en Miro que IT podría consolidar está justo donde el motivo para usar Miro es el acceso de externos. Max no permitiría dar de baja esos asientos si los externos siguen sin poder entrar. Esto debilita todavía más la creencia #2.

## Q12 — Lo que más esfuerzo costó (21 respuestas con contenido, 2 vacías)

Una respuesta puede contar en más de un tema.

| Tema | Menciones | Cita |
|---|---|---|
| **Después:** pasar lo que salió a Jira, Confluence o un doc, consolidar decisiones y hacer seguimiento | 6 (R001, R023, R030, R036, R037, R040) | *"Mover lo que sale del Miro a tickets en Jira, a mano. Me come la tarde"* (R037) |
| **Antes:** armar el tablero, lograr que los participantes lean o revisen, reconstruir el contexto | 5 (R010, R022, R027, R028, R034) | *"Armar el tablero con la estructura antes, me lleva 40 min"* (R027) |
| Acceso y coordinación con externos, o con las herramientas del cliente | 5 (R002, R006, R011, R017, R020) | *"Mandar el link y que el cliente pueda entrar sin pedir permisos. Cada sesion se pierden 10 minutos"* (R006) |
| Que el tablero o las notas sigan vivos y se encuentren | 2 (R032, R040) | *"en Teams queda enterrado en el chat"* (R032) |
| Facilitación y participación | 2 (R014, R031) | *"siempre hablan los mismos 3"* (R031) |
| Demasiadas reuniones (la contraseñal) | 2 (R005, R039) | *"demasiadas reuniones, honestamente"* (R039) |

- **Nadie dijo que lo más costoso fuera algo que pasa durante la sesión en la herramienta.** El esfuerzo está antes y después de la reunión.
- La contraseñal "demasiadas reuniones" aparece, pero es débil: 2 de 21.

## Insights, ordenados por impacto

1. **La creencia #1 no se sostiene en esta muestra.** La insuficiencia de lo nativo es el motivo principal de 3 de 35, en los dos canales. El motivo dominante depende del segmento: externos o cliente en el grupo con externos frecuentes, costumbre o estándar en el resto. *Para entrevistas:* qué haría falta para que un equipo con costumbre en Mural o Miro cambie, y si alguna vez lo intentó.
2. **El segmento con externos frecuentes concentra la intensidad y el gasto.** Tiene más sesiones (9 de 15 con 10 o más), más edición compartida (14 de 15) y más asientos pagados por IT (10 de 15), y su bloqueo es el acceso, no las funciones. Coincide con gerentes y Servicios IT. *Para entrevistas:* cómo entra hoy un externo a Teams en esas cuentas, y si el bloqueo es una política de IT o del producto.
3. **El costo está antes y después de la sesión, no durante.** La transcripción a mano de Miro a Jira o Confluence se repite y tiene costo concreto ("una hora", "la tarde"). *Para entrevistas:* con qué frecuencia pasa y quién la hace.
4. **El Whiteboard se abandona por dos causas:** acceso de externos (4) o funciones y rendimiento (5). Las notas (Loop) son invisibles para 21 de 34. *Para entrevistas:* el último intento concreto de usar Whiteboard y qué pasó.
5. **El caso de consolidación de la creencia #2 choca con el acceso de externos.** Los 8 equipos con más de 25 asientos pagos están en cuentas donde Teams hoy no deja entrar al cliente.

## Pool para entrevistas

- 14 aceptaron conversar (R3 = Sí). Quedan 13 contactables: R010 dijo que sí pero no dejó contacto.
- Por el filtro R1/R2 no se descarta ninguno de los 14: los que tienen Q1 = 1 no aceptaron, y R020 no respondió R3.
- R040 no dejó país.

| Prioridad | Respondente | Motivo principal (Q7) | Postura frente a la creencia #1 | Por qué entrevistarlo |
|---|---|---|---|---|
| 1 | R022 (Argentina, panel) | Externos | **Contradice** | Probó Whiteboard y Loop y los dejó por el acceso |
| 1 | R002 (México, producto) | Externos | **Contradice** | Servicios IT, más de 25 asientos de IT |
| 1 | R006 (Colombia, panel) | Externos | **Contradice** | Pierde 10 minutos por sesión en accesos |
| 2 | R001 (Argentina, producto) | Costumbre | **Contradice** | Probó Whiteboard. Pasa de Mural a Jira (una hora) |
| 2 | R037 (Chile, panel) | Costumbre | **Contradice** | Pasa de Miro a Jira a mano |
| 2 | R005 (Argentina, producto) | Costumbre | **Contradice** | Dejó Whiteboard y Loop. Aparece la contraseñal "demasiadas reuniones" |
| 2 | R014 (México, panel) | Costumbre | **Contradice** | FigJam, sesiones de diseño |
| 2 | R031 (Uruguay, producto) | Costumbre | **Contradice** | Tiene dos años de historial de retros en Mural |
| 2 | R040 (país sin dato, producto) | Decisión previa | **Contradice** | Loop "nadie lo encuentra después" |
| 3 | R017, R023, R032 | Continuidad | Reencuadre (ni confirma ni contradice) | Tableros vivos entre reuniones, consolidación |
| 4 | R027 (Chile, producto) | Insuficiencia | Confirma | El único caso de confirmación entre los opt-ins |

Los contactos están en la columna R4 del CSV de resultados.

## Contraste con las creencias

- **#1 [value]:** se anota como `weakened` (no `contradicted`) porque la muestra es chica, está por debajo del objetivo y tiene sesgo de selección.
- **#2 [viability]:** se anota como `weakened` por segunda vez, en una línea aparte.
- **#3, #4 y #5:** la encuesta no las mide.
