---
created: 2026-12-03 19:32
status: discarded
segment: Cuentas Business Premium de 100+ licencias, sector tecnología, operación en 3+ países, facturación > USD 100M (12.400 cuentas, 2,1 M licencias); Team Leads y mandos medios que convocan y conducen sesiones de trabajo
personas: valeria-sosa, jorge-medina, ricardo-paz, camila-ferreyra
---

# Oportunidad: la sesión de trabajo se muda fuera de la reunión

## Descartada el 2026-12-09

- **Motivo:** su creencia de valor (#1) quedó contradicha. En 9 de 11 entrevistas en perfil la herramienta de la sesión ya estaba elegida por costumbre, estándar, dueño del documento o continuidad. Salir de Teams no es un problema para quien conduce. Evidencia: docs/product/evidence/insights/2026-12-09-1838-sesion-de-trabajo-fuera-de-teams.md y docs/product/evidence/insights/2026-12-09-1814-sesion-de-trabajo-fuera-de-teams.md.
- **Qué sigue vivo:** la mitad del problema que hablaba del después de la reunión pasa a [lo decidido en la sesión de trabajo se registra a mano después](../decisiones-dispersas-despues-de-la-reunion/brief.md).
- **Qué queda sin dueño:** la carga de reuniones, que fue lo más nombrado en las entrevistas (5 de 12), no está enmarcada como oportunidad.
- **Pendientes que se heredan:** el cruce de datos propios de la contraseñal y las conversaciones con compradores de IT pasan a la agenda de la oportunidad nueva.

El resto del brief queda como se escribió el 2026-12-03, para el registro.

En las cuentas Premium de tecnología distribuidas en varios países, el trabajo que se hace en la reunión (tablero, documento, priorización) vive en herramientas externas. Quien la convoca pierde el arranque en accesos y pantallas compartidas, y el después en reconstruir lo decidido. Es ahora porque hay 4.700 pedidos del segmento en 12 meses, el upgrade a Max está estancado en 3,1% y CollabCon es en 5 meses.

## Segmento y personas

- **Valeria Sosa** (primary): sufre el problema. Conduce 12–15 reuniones por semana; pierde el arranque en permisos y 30–40 minutos de minuta por reunión clave.
- **Jorge Medina** (secondary): sufre el problema como participante. No logra entrar al tablero externo, no llega a votar y se queda mirando la pantalla compartida.
- **Ricardo Paz** (tertiary): no sufre el problema en la reunión. Paga su costo indirecto (Teams y Miro al mismo tiempo, revisiones de seguridad, tickets) y es quien responde la creencia de viabilidad.
- **Camila Ferreyra** (negative): no sufre el problema. Su equipo ya eligió otras herramientas y su cuenta tiene menos de 100 licencias. Sirve de frontera: una solución que la conquista a ella está diseñada para la persona equivocada.
- **Persona faltante:** el participante técnico (dev o diseño) de las sesiones de un Team Lead del segmento, quizás en otro país, que edita, vota o se queda afuera por permisos. Se cubre con `/generate-personas`.

## Señales

| Señal                                                                                                                                                                                                                       | Procedencia | Fuente                                                                      |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | --------------------------------------------------------------------------- |
| "Colaboración durante reuniones" es la 3.ª categoría del portal de feedback: 4.700 pedidos del segmento en 12 meses (editar un documento entre varios durante la llamada, votar o priorizar en vivo, no salir de Teams)     | real        | Portal de feedback, datos del segmento (brief del caso AFPM26C, verificado) |
| El 22% de los comentarios negativos post-reunión del segmento menciona la colaboración en vivo ("terminamos en otra herramienta", "la pizarra es difícil de encontrar", "pierdo tiempo pasando lo decidido a un documento") | survey      | Encuestas post-reunión del segmento (verificado)                            |
| Enlace a Miro, Mural o FigJam en el 38% de las reuniones de más de 5 participantes; la actividad en Teams cae mientras tanto                                                                                                | real        | Telemetría del segmento (verificado)                                        |
| Whiteboard se abre en el 6% de las reuniones; la mitad se cierra antes de 2 minutos                                                                                                                                         | real        | Telemetría del segmento (verificado)                                        |
| Upgrade Premium → Max en 12 meses: 3,1% de las cuentas del segmento (2,4% en la base general)                                                                                                                               | real        | Datos del segmento (verificado)                                             |
| "Colaboración" aparece en conversaciones de renovación sobre Max, **sin conteo**                                                                                                                                            | real        | Ventas (verificado; no cuantificado)                                        |
| Unos 10 minutos perdidos en permisos al inicio; 30–40 minutos de minuta por reunión clave; licencias de Miro duplicadas con Teams                                                                                           | synthetic   | docs/product/personas/valeria-sosa.md, jorge-medina.md, ricardo-paz.md      |

**Salvedades de lectura:**

- **Contraseñal.** En la base general, "demasiadas reuniones o demasiado largas" (26%) pesa más que "colaboración durante la reunión" (19%). El dolor mayor puede estar en otro lado.
- **El 38% muestra que la gente sale de Teams, no por qué.** Esa es la creencia #1.
- **Concentración desconocida.** Falta saber cuántas de las 12.400 cuentas generan los 4.700 pedidos.

## Resultado de negocio

- **Principal:** tasa de upgrade Premium → Max en el segmento (hoy 3,1% anual). Cada +1 pp equivale a unas 124 cuentas y unas 21.000 licencias, ≈ USD 2 M por año (estimación con una cuenta promedio de unas 170 licencias).
- **Resguardos:** retención en la renovación e ingresos por licencia. Lo nuevo no puede sumarse a "pagamos por funciones que no usamos".

## Restricciones

- Presupuesto máximo: USD 5 M.
- Presentación en CollabCon dentro de 5 meses (≈ mayo de 2027). Es una fecha de exhibición, no una decisión sobre qué construir.
- Cualquier solución debe respetar: facilidad de uso, accesibilidad, compatibilidad con Microsoft 365, privacidad y seguridad corporativas, tiempo real e impacto mínimo en el rendimiento de la reunión.

## Creencias

Referencias a docs/product/overview.md, el registro único:

- **#1** [product] [value] Los Team Leads salen de Teams a Miro, Notion o Docs durante las reuniones porque las herramientas nativas (Whiteboard, notas) no les alcanzan, y no por costumbre ni porque el cliente o el equipo lo exija. *(Creencia de valor de esta oportunidad.)*
- **#2** [opportunity: sesion-de-trabajo-fuera-de-teams] [viability] En las cuentas del segmento, IT aprobaría el upgrade Premium → Max si le permite dar de baja licencias de herramientas externas de colaboración (Miro, Mural, FigJam): el ahorro por consolidar, y no solo el valor de las funciones, justifica los USD 8 por usuario por mes.
- Relacionadas: **#4** [product] [viability] IT sube de plan cuando los mandos medios lo piden (es el mecanismo de Valeria hacia Ricardo). **#3** [product] [viability] Las cuentas de más de 1.000 licencias pagarían Premium → Max por mejores capacidades (pariente; no se fusionan).

## Agenda de investigación

| Creencia                                 | Instrumento (de más barato a más caro)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Decisión que habilita                                                                                                          | Para cuándo |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------- |
| Salvedades (concentración y contraseñal) | **Datos propios:** cuántas cuentas generan los 4.700 pedidos; cruce de la queja "demasiadas reuniones" contra "colaboración" dentro del segmento                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Si la señal es amplia o de pocas cuentas, y si este es el dolor principal o uno secundario                                     | 2026-12-11  |
| #1 [value]                               | 1. **Datos propios:** de las reuniones con enlace a tablero, qué % tiene invitados externos (proxy de "lo exige el cliente") y qué % de esos equipos probó Whiteboard antes. <br><br>2. `/research-market`: por qué los equipos usan Miro o FigJam junto a una herramienta de reuniones, y qué hacen los competidores. <br><br>3. `/design-survey`: encuesta en producto a Team Leads del segmento que compartieron un enlace a tablero, para separar insuficiencia, costumbre y exigencia del cliente. <br><br>4. `/design-interview`: 8–10 Team Leads entre los opt-ins, priorizando a quienes respondan "costumbre" o "cliente" | Seguir a `/explore-solutions` tal como está enmarcada, reenmarcar (si es costumbre o cliente, el problema es otro) o descartar | 2027-01-29  |
| #2 [viability]                           | 1. **Datos propios:** cuántos tenants del segmento tienen Miro, Mural o FigJam registrados como apps empresariales en Entra ID, si el dato está disponible y su uso está permitido. <br><br>2. `/research-market`: precios por usuario de Miro, Mural y FigJam empresariales frente a los USD 8. <br><br>3. Conversaciones con 6–8 compradores de IT del segmento, vía equipos de cuenta (también prueba la #4)                                                                                                                                                                                                                    | Si el upgrade a Max sigue como resultado principal o pasa a ser retención                                                      | 2027-01-29  |

Fecha de corte: el problema tiene que sostenerse o caerse antes de fin de enero de 2027, para dejar febrero–abril a explorar y probar soluciones antes de CollabCon.

## Ideas candidatas (sin evaluar)

- Herramientas colaborativas integradas en la reunión (el planteo original).
- Edición conjunta de un documento durante la llamada (portal de feedback).
- Votación o priorización en vivo (portal de feedback).
- Hacer la sesión de trabajo sin salir de Teams (portal de feedback).

Son el punto de partida de `/explore-solutions`, no una lista corta.
