---
created: 2026-12-07 18:49
opportunity: sesion-de-trabajo-fuera-de-teams
beliefs: "#1, #2 (contexto)"
---

# Encuesta: la sesión de trabajo fuera de Teams

- **Objetivos de aprendizaje:**
  - **O1.** Por qué los Team Leads hacen la sesión de trabajo en Miro, Notion o Docs y no en Teams. Las razones posibles son que lo nativo no alcanza, la costumbre o una herramienta que el equipo ya eligió, que lo exige el cliente o hay externos, o que el tablero tiene que seguir entre reuniones. *Decisión:* seguir a `/explore-solutions` con la oportunidad como está, reenmarcarla o descartarla (creencia #1).
  - **O2.** Con qué frecuencia hay personas de otra organización en esas sesiones, y si el tablero existe antes de la reunión o sigue después. *Decisión:* si el problema es "trabajar entre organizaciones y entre reuniones" y no "faltan funciones".
  - **O3.** Qué probaron de lo nativo (Whiteboard, notas de Loop, Polls) y si lo dejaron. *Decisión:* si el hueco es de funciones, de descubribilidad o de acceso.
  - **O4.** Si el equipo tiene asientos pagos de Miro, Mural o FigJam y quién los paga. *Decisión:* el dato de contexto para la creencia #2 (debilitada) antes de las conversaciones con IT. No la prueba.
- **Respondentes:** Team Leads y mandos medios de cuentas Business Premium del segmento (100+ licencias, tecnología, operación en 3+ países). En los últimos 30 días convocaron o condujeron una reunión de Teams **con 5 o más participantes** donde se trabajó sobre un tablero o documento de otra herramienta. Persona: Valeria Sosa (primary). Camila Ferreyra (negative) queda afuera por tamaño de cuenta.
- **Duración estimada:** 3 preguntas de filtro (2 más en el panel) y 12 preguntas, unos 5 minutos.
- **Origen de las opciones de Q6/Q7.** Las opciones de motivo salen de la investigación secundaria del 2026-12-03, no de entrevistas. Por eso "Otro (¿cuál?)" es obligatorio en la lista. Si "Otro" supera el 15%, las opciones no cubrieron el terreno y hay que leerlo antes de sacar porcentajes.

## Filtro

S1. ¿Cuál de estas opciones describe mejor tu rol hoy? [opción única]
   - Lidero un equipo (Team Lead, líder técnico, Scrum Master, Product Owner con equipo a cargo)
   - Gerente o mando medio con equipos a cargo
   - Contribuidor individual, sin equipo a cargo → **descalifica**
   - Otro → **descalifica**

S2. En los últimos 30 días, ¿convocaste o condujiste alguna reunión de Teams con 5 o más participantes en la que el trabajo se hizo sobre un tablero o documento de otra herramienta (por ejemplo Miro, Mural, FigJam, Notion o Google Docs)? [opción única]
   - Sí
   - No → **descalifica**
   - No me acuerdo → **descalifica**

S3. *(solo canal panel)* ¿Aproximadamente cuántas personas de tu empresa usan Microsoft Teams? [opción única]
   - Menos de 100 → **descalifica**
   - 100 a 499
   - 500 a 1.999
   - 2.000 o más
   - No sé → **descalifica**

S4. *(solo canal panel)* ¿En cuántos países tiene equipos tu empresa? [opción única]
   - 1 → **descalifica**
   - 2 → **descalifica**
   - 3 a 5
   - 6 o más
   - No sé → **descalifica**

> En el canal en producto, S3 y S4 no se muestran: el tamaño de la cuenta, el país y la industria llegan como campos ocultos desde la telemetría.

## Preguntas

Q1. En los últimos 30 días, ¿cuántas reuniones de Teams convocaste o condujiste en las que el trabajo se hizo en una herramienta fuera de Teams? [opción única]
   - 1
   - 2 a 4
   - 5 a 9
   - 10 o más
   > Objetivo: O1. Mide la intensidad del comportamiento y sirve de filtro para las entrevistas (R2).

Q2. Pensá en **la última** de esas reuniones. ¿Qué herramienta usaron para trabajar? [opción múltiple]
   - Miro
   - Mural
   - FigJam
   - Notion
   - Google Docs, Sheets o Slides
   - Confluence o Jira
   - Otra (¿cuál?)
   > Objetivo: O1 y O4. Esta respuesta llena "{herramienta}" en Q5–Q7.

Q3. En los últimos 30 días, de tus reuniones con trabajo en otra herramienta, ¿en cuántas participó alguien de otra organización (cliente, proveedor, socio, otra empresa del grupo con otra cuenta)? [frecuencia, 5 puntos]
   - En ninguna
   - En pocas
   - En alrededor de la mitad
   - En la mayoría
   - En todas
   > Objetivo: O2. **Es el corte principal del análisis**: "frecuente" (la mitad o más) contra "poco frecuente" (ninguna o pocas).

Q4. En esa última reunión, el tablero o documento de {herramienta}, ¿ya existía antes de la reunión? [opción única]
   - Sí, ya existía
   - No, se creó para esa reunión
   - No sé
   > Objetivo: O2 (continuidad hacia atrás).

Q5. Después de esa reunión, ¿alguien volvió a abrir o editar ese tablero o documento de {herramienta}? [opción única]
   - Sí, yo
   - Sí, otras personas (no yo)
   - Sí, yo y otras personas
   - No
   - No sé
   > Objetivo: O2 (continuidad hacia adelante).

Q6. ¿Por qué esa reunión se trabajó en {herramienta} y no en algo de Teams? Elegí todas las que apliquen. [opción múltiple, **orden aleatorio**, salvo "Otro" al final]
   - Lo que trae Teams (Whiteboard, notas, Polls) no tenía lo que necesitábamos para esa sesión *(insuficiencia)*
   - Había personas de otra organización y en Teams no podían entrar o editar *(externos)*
   - El tablero o documento era del cliente, o el cliente pidió usar esa herramienta *(exigencia del cliente)*
   - El trabajo tenía que seguir antes o después de la reunión, no solo durante *(continuidad)*
   - Mi equipo ya trabaja en esa herramienta, ni lo pensamos *(costumbre)*
   - La empresa o el área tiene esa herramienta como estándar *(decisión previa)*
   - No sabía que Teams tenía algo para esto *(descubribilidad)*
   - Otro (¿cuál?)
   > Objetivo: O1. Las etiquetas en cursiva son internas: no se muestran.

Q7. De los motivos que marcaste, ¿cuál fue el **principal**? [opción única, solo con las opciones marcadas en Q6]
   > Objetivo: O1. Es el número que decide entre seguir, reenmarcar o descartar.

Q8. En los últimos 6 meses, ¿usaste alguna de estas funciones de Teams en una reunión? [matriz, opción única por fila]
   - Filas: Whiteboard · Notas de la reunión (Loop) · Polls (encuestas en la reunión)
   - Columnas: No sé qué es · La conozco pero nunca la usé · La probé y la dejé · La uso a veces · La uso seguido
   > Objetivo: O3.

Q9. *(solo si marcó "La probé y la dejé" en alguna fila de Q8)* La última vez que probaste {función}, ¿qué pasó para que la dejaras? [abierta, opcional]
   > Objetivo: O3. Separa la falta de funciones del acceso o de no encontrar el contenido después.

Q10. ¿Tu equipo tiene asientos de Miro, Mural o FigJam? [opción única]
   - Sí, pagos, y los paga IT o Compras de forma central
   - Sí, pagos, y los paga mi área o se pagan con una tarjeta del equipo
   - Solo planes gratuitos
   - No
   - No sé
   > Objetivo: O4.

Q11. *(solo si Q10 = "Sí, pagos…")* ¿Cuántas personas de tu equipo tienen un asiento pago? [opción única]
   - 1 a 3
   - 4 a 10
   - 11 a 25
   - Más de 25
   - No sé
   > Objetivo: O4. Para comparar con el punto de equilibrio de la investigación (40–45% de la cuenta).

Q12. Pensando en la última sesión de trabajo que condujiste, ¿qué fue lo que más tiempo o esfuerzo te costó, antes, durante o después de la reunión? [abierta, opcional]
   > Objetivo: O1. También abre la contraseñal: si aparece "demasiadas reuniones" y no la herramienta, el dolor principal está en otro lado.

## Filtro + opt-in (reclutamiento para entrevistas)

R1. ¿Trabajás para una empresa que desarrolla, vende o implementa herramientas de colaboración o de reuniones (por ejemplo Microsoft, un partner de Microsoft, Miro, Zoom, Google)? [sí / no]
   → no es candidato si responde **sí**
R2. *(sin pregunta nueva)* → no es candidato si en Q1 respondió **1**. La entrevista necesita a alguien que conduce estas sesiones con regularidad.
R3. ¿Aceptarías una conversación de 30 minutos por videollamada sobre cómo conducís tus sesiones de trabajo? [sí / no]
R4. Si respondiste que sí, ¿cómo te contactamos? (email de trabajo y país) [abierta, opcional, solo si R3 = sí]

> Las entrevistas van primero a los opt-ins cuyo motivo principal en Q7 sea costumbre, decisión previa, exigencia del cliente o externos. Esas respuestas contradicen la creencia #1 (agenda del brief).

## Distribución

| Canal                                                                                                                                                                                                                               | A quién llega y su sesgo                                                                                                                                                                                                  | Alcance aprox.                                                                         | Link                                                                                                      |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Encuesta en producto (Teams)**: al terminar la reunión, solo para el organizador. Se activa con una cuenta del segmento, 5+ participantes y un enlace a Miro, Mural, FigJam, Notion o Docs en el chat o en la pantalla compartida | Exactamente el perfil (Valeria). **Propio**: sobrerrepresenta a quien sigue en Teams y responde encuestas post-reunión. Deja afuera a quien ya mudó la sesión entera a otra herramienta o a Zoom o Meet con el cliente    | unknown (sale de la telemetría: organizadores únicos por semana que cumplen el filtro) | `{link-producto}` con `canal=producto` y campos ocultos para tenant, licencias, país y n de participantes |
| **Panel B2B externo** (Respondent o User Interviews) con S3–S4, filtrado por rol, empresa tech con 500+ empleados y Microsoft 365                                                                                                   | Team Leads usuarios de Teams que no responden encuestas en producto, incluidos quienes ya trabajan casi todo afuera. **Sesgo**: panelistas profesionales con incentivo. No se verifica que la cuenta sea Business Premium | 30 completas (compra al panel, a confirmar)                                            | `{link-panel}` con `canal=panel`                                                                          |

- **N objetivo:** 60 respuestas calificadas: **30 en producto** y **30 en el panel**. Se analiza cada canal por separado y después juntos. El corte por Q3 (externos frecuentes contra poco frecuentes) se hace sobre el total. Con estos n, todo es direccional: hay que reportar conteos y proporciones, no porcentajes con decimales. Si un grupo de Q3 queda por debajo de unos 15, se lee como señal, no como comparación.
- **Riesgo de factibilidad:** el alcance del canal en producto es `unknown`. Si en la primera revisión el canal en producto no llega a 15 respuestas, se revisa la condición de activación (¿se dispara en todos los tenants del segmento?) y, si está bien, se alarga el cierre en lugar de bajar el filtro de 5+ participantes. Si el grupo "externos frecuentes" queda por debajo de 10 en total, se pone una cuota para ese grupo en la compra del panel.
- **Primera revisión:** 2026-12-18.
- **Cierre:** 2027-01-08 o al llegar al n objetivo, lo que pase primero. Así quedan tres semanas para entrevistar a los opt-ins antes del corte del 2027-01-29.
