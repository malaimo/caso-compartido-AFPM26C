---
created: 2026-12-09 19:51
opportunity: decisiones-dispersas-despues-de-la-reunion
status: testing-several
chosen: borrador-de-decisiones, cierre-con-decisiones
---

# Soluciones para: lo decidido en la sesión de trabajo se registra a mano después

## Qué dice la evidencia hoy

- **#6 [value] sigue sin verificar.** Ningún instrumento de su agenda corrió todavía (corte 2027-01-29). La exploración se adelanta a la agenda.
- **A favor:** en 5 de 11 entrevistas alguien pasa lo decidido a mano, entre 40 minutos y 3 horas por sesión (`real`). Es el tema más repetido en la encuesta: 6 de 21 (`survey`, direccional).
- **En contra:** sumado por semana el costo observado es chico (un solo caso con frecuencia, unas 2 horas). Solo 1 de 12 lo nombró como lo que más le costó.
- **#7 [viability] sin evidencia.** No hay ningún comprador de IT entrevistado, y no sabemos qué incluye hoy cada plan para el después de la reunión.
- **El traspaso no es una sola tarea.** De los cinco casos, uno es copia mecánica (Andrés), dos piden interpretar o dar formato (Joaquín, Itzel), uno es reconciliar (Tomás) y uno es rescatar comentarios (Paula).

## Línea de base: lo que hacen hoy

Alguien del equipo copia a mano del tablero a Jira, Word, Confluence o SharePoint: de 40 minutos a 3 horas por sesión. Además pega una captura o un PDF en el canal de Teams para quien no entra a la herramienta externa (5 de 12). En 3 de los 5 casos no lo hace quien conduce, sino la persona en quien delega. Tomás copia los pendientes a Jira durante la misma reunión. Nadie mencionó integraciones, grabación ni resúmenes automáticos.

Fuente: [insights de entrevistas](docs/product/evidence/insights/2026-12-09-1838-sesion-de-trabajo-fuera-de-teams.md) (`real`, 12 entrevistas).

## Alternativas

### A1. Traspaso asistido del tablero al sistema de seguimiento (`traspaso-tablero-a-seguimiento`)

Desde Teams, quien registra elige las tarjetas del tablero externo y las convierte en tickets o filas del sistema de seguimiento, sin copiarlas una por una. Ataca la tarea de transcribir. Es para Valeria Sosa (primary) y para quien registra por encargo (persona faltante). Reemplaza la copia manual.

### A2. Borrador de decisiones reconciliado (`borrador-de-decisiones`)

Al terminar la sesión, Teams arma un borrador de lo decidido juntando el tablero externo, el chat de la reunión y los comentarios, y marca dónde se contradicen. Quien registra lo corrige y lo publica. Ataca la tarea de juntar y reconciliar. Es para Valeria Sosa (primary) y, como lector, Jorge Medina (secondary). Reemplaza el resumen armado a mano.

### A3. Cierre con decisiones en un lugar fijo del canal (`cierre-con-decisiones`)

Los últimos cinco minutos de la sesión se leen las decisiones y se escriben en una tabla de Loop fijada en el canal del equipo, siempre la misma. No es software nuevo: es un ritual más una plantilla sobre lo que ya viene en Premium. Es también lo más chico que podría funcionar. Ataca la dispersión en el origen. Es para Valeria Sosa (primary) y Jorge Medina (secondary). Reemplaza la reconciliación posterior y la captura, no el traspaso a Jira.

### A4. Tablero vivo en el canal (`tablero-vivo-en-el-canal`)

Una vista del tablero externo en el canal de Teams que se mantiene actualizada. Ataca la copia muerta. Es para Jorge Medina (secondary) y para la gerencia o el cliente que no entran a la herramienta. Reemplaza la captura y el PDF. Descartada antes de evaluar.

## Comparación

| Alternativa | Desirable | Feasible | Viable | Riskiest belief |
|---|---|---|---|---|
| **A1** traspaso asistido | `mixed` — pain evidenced, relief not tested. Transcribir aparece en 5 de 11 (`real`) y 6 de 21 (`survey`), pero solo 1 de los 5 traspasos es copia uno a uno | `to check with tech`. Depende de las API de cada tablero y de cada sistema de seguimiento. La app de Miro en Teams exige cuenta de Miro y habilitación del admin (`secondary`) | `unknown`. #7 sin evidencia. Falta saber qué resuelven ya las integraciones de los tableros con Jira (pendiente en la agenda de #7) | En la mayoría de los traspasos, cada tarjeta pasa al sistema de seguimiento tal como está escrita: quien transcribe copia, no interpreta |
| **A2** borrador de decisiones | `mixed` — pain evidenced, relief not tested. Reconciliar es el dolor principal de 1 de 12 (Tomás, `real`); "consolidar decisiones" entra en los 6 de 21 (`survey`). No sabemos si los resúmenes que ya existen se usan. Primera evidencia de solución ([T1](docs/product/opportunities/decisiones-dispersas-despues-de-la-reunion/solution-tests.md), `real`, `inconclusive`): 2 de 3 corridas válidas publicaron el borrador corregido sin recorrer las fuentes, en cerca de la mitad de su tiempo de base; 1 armó otro registro y leyó la transcripción entera | `to check with tech`. Facilitator ya recapitula decisiones, pero solo desde la transcripción y no en reuniones externas, de canal ni instantáneas (`secondary`). Leer el tablero externo exige permisos sobre Miro, Mural o Notion | `unknown`. #7 sin evidencia. En contra: las notas de IA están en las cinco suites (`secondary`). A favor: no se encontró a nadie que junte tablero y chat (`secondary`) | Quien registra corrige el borrador y lo publica sin volver a recorrer el tablero, el chat y los comentarios uno por uno |
| **A3** cierre con decisiones | `mixed` — pain evidenced, relief not tested. Un Loop fijado en un chat persistente funciona hace un año (Gabriela, `real`, fuera de perfil y en otro trabajo). En contra: lo nativo se abandonó en 8 de 8 primeros intentos (`real`) y 21 de 34 nunca usaron las notas de Loop (`survey`) | `strong` en sesiones internas: ya existe y se usa (Gabriela, `real`). `weak` con externos: los invitados no ven Loop (Paula, `real`; `secondary`) | `weak`. Ya viene en Premium, así que no da motivo para subir a Max (`assumption`). Puede servir al resguardo "funciones que no usamos" (`assumption`) | Los equipos que deciden sobre un tablero externo escriben las decisiones en la tabla del canal al cierre, y lo siguen haciendo después de la tercera sesión sin que nadie se lo recuerde |

Fuentes:

- [Insights de entrevistas](docs/product/evidence/insights/2026-12-09-1838-sesion-de-trabajo-fuera-de-teams.md) (`real`, 12 entrevistas).
- [Análisis de encuesta](docs/product/evidence/insights/2026-12-09-1814-sesion-de-trabajo-fuera-de-teams.md) (`survey`, n = 36, direccional).
- [Investigación secundaria](docs/product/evidence/research/2026-12-03-2004-sesion-de-trabajo-fuera-de-teams.md) (`secondary`).

**Nota sobre A3:** depende de un comportamiento que la evidencia pone en duda. Lo nativo tiene una sola oportunidad y hoy la pierde en la primera sesión.

## Decisión

**Elegidas para probar en paralelo: A2 y A3.** Decidió Martín Alaimo el 2026-12-09, que las marcó como prioritarias antes de la evaluación. La recomendación de la IA coincidió.

- **Por qué las dos:** atacan la misma parte del problema con mecanismos opuestos. A3 pide disciplina al equipo; A2 se la quita. El resultado de una dice qué tiene que superar la otra.
- **Qué cambiaría la decisión:**
  - Si la encuesta de la agenda de #6 muestra que las horas semanales están en transcribir y que es copia uno a uno, A1 vuelve.
  - Si los datos propios muestran que el resumen automático de Teams ya se usa en el segmento y aun así se reconcilia a mano, A2 se debilita.
- **Riesgo aceptado:** la parte que atacan A2 y A3 tiene un solo caso como dolor principal, y A3 sola no mueve el upgrade a Max.

## Qué hay que probar

- **A2** — "Quien registra corrige el borrador y lo publica sin volver a recorrer el tablero, el chat y los comentarios uno por uno": si lo revisa todo igual, no ahorra tiempo. Se diseña en `/design-solution-tests`.
- **A3** — "Los equipos que deciden sobre un tablero externo escriben las decisiones en la tabla del canal al cierre, y lo siguen haciendo después de la tercera sesión sin que nadie se lo recuerde": si el ritual muere en la primera sesión, como todo lo nativo hasta ahora, no hay nada que sostener. Se diseña en `/design-solution-tests`.

## Propuesta de valor: borrador de decisiones (A2)

Para Valeria Sosa (primary) y para quien registra por encargo.

- **Dolor que alivia:** juntar lo decidido desde tres lugares que se contradicen. Hora y media por sesión, más medio día para confirmar una decisión (Tomás, `real`, 1 caso).
- **Ganancia:** al día siguiente hay una sola versión de lo decidido, con las contradicciones a la vista, sin que nadie haya recorrido tablero, chat y comentarios.
- **Reemplaza:** el resumen armado a mano en Confluence o Word. Cambiaría porque corregir un borrador lleva menos que armarlo.
- **Deliberadamente no hace:**
  - No crea tickets ni escribe en el sistema de seguimiento.
  - No redacta para el cliente ni persigue aprobaciones.
  - No resuelve la contradicción: la señala.
  - No pide cambiar la herramienta de la sesión.

## Propuesta de valor: cierre con decisiones (A3)

Para Valeria Sosa (primary) y Jorge Medina (secondary).

- **Dolor que alivia:** lo decidido queda regado y al día siguiente nadie sabe dónde mirar (Tomás, `real`). Quien no entra a la herramienta externa depende de una captura (5 de 12, `real`).
- **Ganancia:** las decisiones del equipo están siempre en el mismo lugar del canal, a la vista de quien no estuvo y de quien no tiene cuenta en Miro.
- **Reemplaza:** la reconciliación posterior y la captura. Cambiaría porque cinco minutos con todos presentes cuestan menos que una hora y media a solas, y las contradicciones se resuelven con la gente en la sala.
- **Deliberadamente no hace:**
  - No pasa nada a Jira: el traspaso sigue.
  - No reemplaza el tablero ni pide trabajar en Loop durante la sesión.
  - No cubre sesiones con externos mientras los invitados no vean Loop.
  - No es una función nueva.

## Creencias

Referenciadas del registro ([overview](docs/product/overview.md)):

- **#6** [opportunity: decisiones-dispersas-despues-de-la-reunion] [value] — sin verificar.
- **#7** [opportunity: decisiones-dispersas-despues-de-la-reunion] [viability] — sin verificar.

Registradas el 2026-12-09 (las que resuelven las pruebas):

- **#8** [feature: borrador-de-decisiones] [value] Quien registra lo decidido corrige el borrador reconciliado y lo publica sin volver a recorrer el tablero, el chat y los comentarios uno por uno, y le lleva menos que armarlo a mano.
- **#9** [feature: cierre-con-decisiones] [value] Los equipos del segmento que deciden sobre un tablero externo escriben las decisiones en una tabla fijada en el canal al cierre de la sesión, y lo siguen haciendo después de la tercera sesión sin que nadie se lo recuerde.

Sin registrar todavía (ninguna prueba las resuelve aún):

- [feature: borrador-de-decisiones] [feasibility] Teams puede leer el contenido del tablero externo de una sesión con los permisos que IT ya otorga en las cuentas del segmento. Es `to check with tech`.
- [feature: cierre-con-decisiones] [viability] Usar el cierre con decisiones baja el motivo "pagamos por funciones que no usamos" en la renovación. Es `assumption`.

## Descartadas o estacionadas

- **A1 — parked:** solo 1 de los 5 traspasos observados es copia uno a uno, y no sabemos qué resuelven ya las integraciones de los tableros con Jira. Vuelve si la encuesta de la agenda de #6 muestra que transcribir es mayormente mecánico, o si `/research-market` explica por qué equipos con integración siguen copiando a mano.
- **A4 — discarded** (antes de evaluar, por decisión del usuario): ataca la parte más barata del problema. La captura lleva minutos y nadie dio un tiempo por ella; el costo medido está en el traspaso y la reconciliación. El motivo lo redactó la IA; el usuario no lo corrigió al aprobar.
- **"Que el tablero sea la fuente de verdad" — discarded:** el costo es cero en 3 de 11, pero pide cambiar dónde se sigue el trabajo y choca con la restricción de que el equipo no cambia de herramienta.
- **"Un único lugar por equipo" como función nueva — fusionada en A3:** comparte la creencia más riesgosa.
