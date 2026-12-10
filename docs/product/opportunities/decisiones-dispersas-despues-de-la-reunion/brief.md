---
created: 2026-12-09 18:51
status: framed
segment: Cuentas Business Premium de 100+ licencias, sector tecnología, operación en 3+ países, facturación > USD 100M (12.400 cuentas, 2,1 M licencias); equipos cuya sesión de trabajo ocurre en una herramienta distinta del sistema donde siguen el trabajo, y dentro de ellos quien registra lo decidido (el Team Lead o la persona en quien lo delega)
personas: valeria-sosa, marcela-rincon, jorge-medina, ricardo-paz, camila-ferreyra
---

# Oportunidad: lo decidido en la sesión de trabajo se registra a mano después

En las cuentas Premium de tecnología distribuidas en varios países, lo que se decide en una sesión de trabajo queda repartido entre un tablero externo, el chat de la reunión y comentarios sueltos. Alguien del equipo lo pasa a mano al sistema donde se sigue el trabajo y pega una captura en Teams para quienes no entran a la herramienta. Es ahora porque la oportunidad anterior ([la sesión de trabajo fuera de Teams](../sesion-de-trabajo-fuera-de-teams/brief.md)) quedó descartada el 2026-12-09, y el corte de fin de enero de 2027 sigue en pie para llegar a CollabCon.

**Qué problema es y cuál no.** Del trabajo posterior a la reunión aparecieron tres tareas distintas en las entrevistas. Esta oportunidad cubre las dos primeras:

| Tarea | Entra | Ejemplo |
|---|---|---|
| Juntar y reconciliar lo que quedó en varios lugares | Sí | Tomás: Miro, chat de Teams y Jira se contradecían |
| Transcribir de la herramienta de la sesión al sistema de seguimiento | Sí | Andrés: severidades de Miro a Jira, una por una |
| Redactar para una audiencia y perseguir la aprobación | **No** | Valentina: dos horas de correo en "tono cliente" y cuatro días esperando un "ok" |

## Segmento y personas

- **Valeria Sosa** (primary): sufre el problema. Después de cada planning o refinamiento pasa a mano a Jira lo que salió del tablero, alrededor de una hora por sesión.
- **Marcela Rincón** (primary, derivada de la encuesta): sufre el problema con el cliente dentro de la sesión. Escribe lo decidido en Teams y otra vez en el Confluence del cliente, y consolida a mano después. Confianza baja: una sola fuente, n = 15.
- **Jorge Medina** (secondary): sufre el otro lado. Quiere enterarse de lo decidido sin estar en todas las reuniones y no encuentra dónde quedó.
- **Ricardo Paz** (tertiary): no sufre el problema. Es quien responde la creencia de viabilidad.
- **Camila Ferreyra** (negative): sufre una versión del problema (alguien copia decisiones de un lado al otro, unas 2 horas semanales), pero su cuenta está fuera del segmento. Sigue sirviendo de frontera.
- **Persona faltante:** quien registra por encargo del Team Lead: la coordinadora de proyecto, el consultor o el Scrum Master. En 3 entrevistas lo hace esa persona y no quien conduce (los equipos de Diego, Héctor y Carolina). Se cubre con `/generate-personas`.

## Señales

| Señal                                                                                                                                                       | Procedencia | Fuente                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | -------------------------------------------------------------------------------------------------------- |
| En 5 de 11 entrevistas en perfil alguien pasa lo decidido a mano a Jira, Word, Confluence o SharePoint: entre 40 minutos y 3 horas por sesión               | real        | docs/product/evidence/insights/2026-12-09-1838-sesion-de-trabajo-fuera-de-teams.md                       |
| 5 de 12 pegan una captura o un PDF del tablero en el canal de Teams, para quien no va a entrar a la herramienta externa                                     | real        | Mismo archivo                                                                                            |
| Las decisiones de una sesión quedaron en tres lugares que se contradecían; confirmar una llevó medio día (1 caso)                                           | real        | docs/product/evidence/interviews/2027-01-20-tomas-ibarra.md                                              |
| "Después: pasar lo que salió a Jira, Confluence o un doc" es el tema más repetido en lo que más esfuerzo costó: 6 de 21 respuestas. Dos dan el tiempo: "como una hora después de cada planning" (R001) y "me come la tarde después de cada refinamiento" (R037) | survey | docs/product/evidence/insights/2026-12-09-1814-sesion-de-trabajo-fuera-de-teams.md (n = 36, direccional) |
| "Pierdo tiempo pasando lo decidido a un documento" figura entre los comentarios negativos post-reunión del segmento, **sin conteo propio**                  | survey      | Encuestas post-reunión del segmento (brief del caso AFPM26C)                                             |
| Enlace a Miro, Mural o FigJam en el 38% de las reuniones de más de 5 participantes: es la población donde la sesión ocurre fuera del sistema de seguimiento | real        | Telemetría del segmento (brief del caso AFPM26C)                                                         |

**Salvedades de lectura:**

- **Sumado por semana, el costo observado es chico.** El único caso con frecuencia clara son unas 2 horas semanales (Andrés, contando la preparación). El promedio de reuniones de los entrevistados es 18,3 horas semanales.
- **Solo 1 de 12 lo nombró como lo que más le costó.** La carga de reuniones fue la respuesta de 5 de 12. El dolor mayor puede estar en otro lado.
- **Muchas veces no lo sufre quien conduce.** Lo hace otra persona del equipo, y a esa persona no la entrevistamos.
- **No existe cuando el tablero es la fuente de verdad** (3 de 11). El problema aparece solo si la herramienta de la sesión y el sistema de seguimiento son distintos.
- **Los tiempos son un episodio autodeclarado por persona.** La guía de entrevistas tenía una sola repregunta sobre esto y casi nunca hay frecuencia.
- **Nadie mencionó grabación, transcripción ni resúmenes automáticos.** No sabemos qué ofrece hoy cada plan para el después de la reunión, ni si se usa.

## Resultado de negocio

- **Principal:** tasa de upgrade Premium → Max en el segmento (hoy 3,1% anual). Cada +1 pp equivale a unas 124 cuentas y unas 21.000 licencias, ≈ USD 2 M por año (estimación con una cuenta promedio de unas 170 licencias).
- **Resguardos:** retención en la renovación e ingresos por licencia. Lo nuevo no puede sumarse a "pagamos por funciones que no usamos".

## Restricciones

- Presupuesto máximo: USD 5 M.
- Presentación en CollabCon ≈ mayo de 2027. Es una fecha de exhibición, no una decisión sobre qué construir.
- Cualquier solución debe respetar: facilidad de uso, accesibilidad, compatibilidad con Microsoft 365, privacidad y seguridad corporativas, tiempo real e impacto mínimo en el rendimiento de la reunión.
- **El equipo no cambia de herramienta.** La costumbre, los estándares de área y las plantillas acumuladas tumbaron la creencia #1: lo que se haga tiene que funcionar con la sesión en Miro, Mural, FigJam, Notion o Docs.

## Creencias

Referencias a docs/product/overview.md, el registro único:

- **#6** [opportunity: decisiones-dispersas-despues-de-la-reunion] [value] En al menos la mitad de los equipos del segmento que hacen la sesión de trabajo en una herramienta distinta de su sistema de seguimiento, alguien dedica 1 hora o más por semana a juntar o transcribir a mano lo decidido. No cuenta redactar para una audiencia ni perseguir aprobaciones.
- **#7** [opportunity: decisiones-dispersas-despues-de-la-reunion] [viability] En las cuentas del segmento, IT aprobaría el upgrade Premium → Max (USD 8 por usuario por mes) para que lo decidido en las sesiones de trabajo quede registrado sin traspaso manual, aunque los equipos sigan usando Miro, Notion o Docs.
- Relacionadas: **#4** [product] [viability] IT sube de plan cuando los mandos medios lo piden (aquí quien sufre el problema puede no ser un mando medio). **#1** [product] [value], contradicha: es el antecedente de esta oportunidad.

## Agenda de investigación

Fecha de corte: 2027-01-29, la misma de la oportunidad anterior.

| Creencia | Instrumento (de más barato a más caro) | Decisión que habilita | Para cuándo |
|---|---|---|---|
| Salvedad (contraseñal) | **Datos propios:** cruce de la queja "demasiadas reuniones" contra "colaboración" dentro del segmento. Quedó pendiente de la agenda anterior | Si conviene enmarcar la carga de reuniones como oportunidad hermana antes de seguir con esta | 2026-12-18 |
| #6 [value] | 1. **Datos propios:** de las reuniones con enlace a tablero, en qué porcentaje alguien publica una imagen o un PDF en el chat o el canal dentro de las 24 horas, y en cuántas sigue un enlace a Jira o Confluence. <br><br>2. `/design-survey`: tres preguntas a Team Leads del segmento sobre quién registra lo decidido, cuántas veces por semana, cuánto le lleva y hacia dónde lo pasa, separando las tres tareas. <br><br>3. `/design-interview`: 5 o 6 conversaciones con quienes hacen el traspaso (coordinadores, consultores, Scrum Masters), pedidos por referencia a los Team Leads ya entrevistados | Seguir a `/explore-solutions`, acotar la oportunidad a una de las dos tareas, o descartarla | 2027-01-29 |
| #7 [viability] | 1. **Datos propios:** qué incluye hoy cada plan para el después de la reunión, cuánto se usa en las cuentas que ya tienen Max y por qué subió el 3,1%. <br><br>2. `/research-market`: qué resuelven hoy las integraciones de Miro, Mural y Notion con Jira y los resúmenes automáticos de los competidores, y por qué equipos que las tienen siguen transcribiendo a mano. <br><br>3. Conversaciones con 6 a 8 compradores de IT del segmento, vía equipos de cuenta. Quedaron pendientes de la agenda anterior y también prueban la #4 | Si el upgrade a Max sigue como resultado principal o pasa a ser retención | 2027-01-29 |

## Ideas candidatas (sin evaluar)

Aparecieron al enmarcar, sin respaldo ni comparación. Cada una lleva ahora su resultado en la exploración.

- Un único lugar por equipo donde quede lo decidido (Tomás: "Si todo quedara en un solo lugar me ahorraría esa hora y media"). — `chosen` para probar, fusionada en A3 `cierre-con-decisiones` (docs/product/opportunities/decisiones-dispersas-despues-de-la-reunion/solutions.md)
- Una vista del tablero externo en el canal de Teams que se mantenga actualizada, en lugar de la captura. — `discarded`, A4 (docs/product/opportunities/decisiones-dispersas-despues-de-la-reunion/solutions.md)
- Pasar las notas o tarjetas del tablero al sistema de seguimiento sin copiarlas una por una. — `parked`, A1 `traspaso-tablero-a-seguimiento` (docs/product/opportunities/decisiones-dispersas-despues-de-la-reunion/solutions.md)
- Un resumen de lo decidido que junte el tablero, el chat de la reunión y los comentarios. — `chosen` para probar, A2 `borrador-de-decisiones` (docs/product/opportunities/decisiones-dispersas-despues-de-la-reunion/solutions.md)

Comparadas el 2026-12-09 en docs/product/opportunities/decisiones-dispersas-despues-de-la-reunion/solutions.md. «Elegida» significa elegida para probar, no para construir.
