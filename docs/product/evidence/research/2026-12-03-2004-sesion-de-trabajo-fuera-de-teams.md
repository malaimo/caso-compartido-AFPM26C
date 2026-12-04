---
source: secondary
method: mixed
date: 2026-12-03
created: 2026-12-03 20:04
question: Por qué los equipos usan Miro, FigJam, Mural o Notion junto a la herramienta de reuniones; qué ofrecen los competidores para colaborar dentro de la reunión; si el precio de esas herramientas justifica el salto Premium → Max (USD 8 por usuario por mes) por consolidación; y si IT está consolidando herramientas.
opportunity: sesion-de-trabajo-fuera-de-teams
---

# Investigación: la sesión de trabajo se muda fuera de Teams

**Método:** búsqueda web con 4 agentes en paralelo, uno por carril, consultada el 2026-12-03. Cada afirmación lleva su procedencia:

- `[verificado: URL — fecha]`: encontrado en la web. Si dice «vía buscador», se apoya en el fragmento que devuelve el buscador porque la página no se pudo abrir completa.
- `[conocimiento del modelo — verificar]`: sale del entrenamiento del modelo, no de una fuente.

Los informes de proveedores de software (Zylo, BetterCloud, Miro, Zoom, Google) y los foros son señal, no prueba. Esta investigación habla del **mercado**: no puede verificar creencias sobre los usuarios del segmento.

## Resumen

Tres hallazgos cambian decisiones:

1. **Hay una explicación que la creencia #1 descarta y que tiene base documentada: el trabajo con externos y la continuidad entre reuniones.** Whiteboard da acceso a los externos solo durante la reunión. Las notas de Loop tienen límites con invitados de otra organización. Si la salida a Miro responde a eso, el problema es «el tablero tiene que vivir fuera de la reunión y entre organizaciones», no «faltan funciones».
2. **El ahorro por consolidar casi no alcanza para justificar Max.** Para empatar los USD 8 que paga cada usuario, haría falta que el 40–45% de una cuenta tuviera asiento pago de Miro o Mural Business. Con FigJam es imposible. Además, los datos de 2026 muestran que la ola de consolidación se revirtió.
3. **Teams ya tiene casi todas las piezas.** Notas de Loop, Facilitator, Polls y Whiteboard ya existen, y los competidores tienen equivalentes. Lo poco cubierto es conectar en vivo la votación o priorización con el registro de decisiones, y que todo funcione con externos.

## Carril 1: por qué se sale de la reunión

No apareció ninguna encuesta independiente que mida por qué los equipos usan herramientas externas durante una reunión. Lo que sigue son piezas sueltas, ordenadas según las tres explicaciones posibles.

### (a) Las herramientas nativas no alcanzan

- En G2, Microsoft Whiteboard tiene 4,0/5 con 48 reseñas y Miro 4,6/5 con 13.086 `[verificado, vía buscador: https://www.g2.com/compare/microsoft-whiteboard-vs-miro — 2026-12-03]`. La diferencia de volumen es una señal de uso deliberado mucho menor, no una medición de adopción.
- Las comparativas de terceros describen a Whiteboard como pizarra liviana y a Miro como herramienta para talleres complejos `[verificado: https://mockflow.com/blog/miro-vs-microsoft-whiteboard — 2026-12-03]`. Miro agrega que Whiteboard no tiene app nativa para macOS y que sus integraciones son más débiles `[verificado: https://miro.com/compare/miro-vs-microsoft-whiteboard — 2026-12-03]`, pero es un competidor.
- Hay quejas de rendimiento en foros (demoras y lentitud), en su mayoría de la app de escritorio y no del uso dentro de Teams. Son señal débil `[verificado: https://learn.microsoft.com/en-in/answers/questions/5430684/microsoft-whiteboard-performance-issues — 2026-12-03]`.
- No se encontró evidencia de que el problema sea de descubribilidad. La hipótesis de que Whiteboard queda escondido en la bandeja de «Compartir» sigue siendo `[conocimiento del modelo — verificar]`.

### (b) Costumbre, o la herramienta ya la eligió el equipo

- **No se encontró evidencia directa.**
- Hay un indicio indirecto. La app de Miro para Teams exige una cuenta activa de Miro y que el administrador habilite la app `[verificado: https://help.miro.com/hc/articles/4406387211538 — 2026-12-03]`. Eso sugiere que el uso dentro de Teams depende de una decisión previa del equipo o de la organización, no de algo que se elige en el momento. Es una inferencia.

### (c) Trabajo con externos y continuidad antes y después de la reunión

Es la explicación con evidencia más fuerte, y viene de la documentación oficial de Microsoft.

- **Whiteboard en la reunión.** Los usuarios externos colaboran en la pizarra «during the meeting only». No ven el botón de compartir ni reciben acceso al archivo `[verificado: https://learn.microsoft.com/en-us/microsoft-365/whiteboard/manage-sharing-organizations — 2026-12-03, página actualizada el 2025-06-23]`.
- **Whiteboard fuera de la reunión.** En pestañas de canal o de chat, a externos e invitados figura como «Not supported». Desde los clientes nativos de Whiteboard, compartir con externos no está admitido (misma fuente).
- **Participantes anónimos.** Necesitan una configuración por PowerShell más una política de Teams, y aun así no ven la pizarra en reuniones de canal (misma fuente).
- **Invitados en otros entornos.** Stanford IT confirma que los invitados acceden a Whiteboard solo durante la reunión `[verificado: https://uit.stanford.edu/service/microsoft365/teams/known-issues — 2026-12-03]`. En un foro de Microsoft, la respuesta de la comunidad a este límite es exportar a PDF y pasarse a Miro o Figma `[verificado: https://learn.microsoft.com/en-us/answers/questions/1803142/using-whiteboard-while-working-with-guests-in-a-te — 2026-12-03]`.
- **Notas de Loop.** Un invitado de otra organización no ve la agenda ni las notas de la reunión (foro, mayo de 2025) `[verificado: https://techcommunity.microsoft.com/discussions/microsoftteams/issues-with-meeting-notes-when-externals-in-group/4418569 — 2026-12-03]`. La documentación oficial se contradice:
  - el soporte de Loop dice que no se admite compartir con externos `[verificado: https://support.microsoft.com/en-us/loop — 2026-12-03]`;
  - Learn dice que es posible con B2B y una cuenta de invitado `[verificado: https://learn.microsoft.com/en-us/microsoft-365/loop/loop-permission — 2026-12-03]`.
- **Cómo se vende Miro.** Ofrece anclar el tablero al evento del calendario para colaborar antes y después de la reunión `[verificado: https://help.miro.com/hc/articles/4406387211538 — 2026-12-03]`. Es su propio material, pero coincide con el hueco que documenta Microsoft.

### Adopción de las pizarras nativas

- **Google Jamboard.**
  - Se anunció su cierre en septiembre de 2023, pasó a solo lectura en octubre de 2024 y cerró el 31/12/2024.
  - Motivo declarado: según Google, los clientes encontraban funciones avanzadas en FigJam, Lucidspark y Miro, y Google decidió apoyarse en su ecosistema de socios `[verificado: https://workspaceupdates.googleblog.com/2023/09/the-next-phase-of-digital-whiteboarding-for-google-workspace.html — 2026-12-03]`.
  - Google dijo que los usuarios de Jamboard eran «a small portion» de su base `[verificado: https://9to5google.com/2023/09/28/google-jamboard/ — 2026-12-03]`.
- **Zoom Whiteboard y Microsoft Whiteboard:** no hay cifras públicas de adopción. **Desconocido.**

### Qué prueba y qué no

- **Prueba:** la explicación (c) tiene una base estructural documentada.
- **Sugiere, sin probar:** que una pizarra nativa incluida en el plan no logra adopción sola. Jamboard es un caso análogo, no evidencia sobre Teams.
- **No prueba:** cuánto pesa cada explicación. La costumbre no tiene evidencia propia.

## Carril 2: qué ofrece la competencia dentro de la reunión

Varias etiquetas se apoyan en el fragmento del buscador sobre la página del proveedor, y la mayoría de las páginas de soporte no tienen fecha. Conviene abrir cada fuente antes de citarla en una presentación.

| Proveedor | Edición conjunta | Pizarra | Votación o priorización | Captura de decisiones | Posicionamiento |
|---|---|---|---|---|---|
| Microsoft Teams | Sí: notas de reunión hechas con Loop | Sí: Whiteboard y apps de terceros (Miro, Mural) | Sí: Polls; votación dentro de la pizarra desconocida | Sí: Facilitator (decisiones y preguntas abiertas), Copilot / intelligent recap | La IA conduce la reunión |
| Zoom Workplace | Sí: Docs en el panel lateral | Sí: Zoom Whiteboard y app de Miro | Sí: votación en Whiteboard | Resúmenes de AI Companion; decisiones explícitas desconocido | La reunión alimenta el documento |
| Google Meet + Workspace | Desconocido (en vivo solo se confirmó controlar Slides) | Propia ninguna: Jamboard cerró y la delegó a socios | Polls y Q&A; votación de FigJam vía complemento | «Take notes for me»: resumen y tareas en un Doc | Las notas de IA son el centro; la pizarra la ponen los socios |
| Slack | Canvas (no se confirmó edición dentro del huddle) | Desconocido | Desconocido | Notas de IA del huddle en un canvas | Reunión liviana; el resultado queda en el canal |
| Webex | Desconocido | Sí: queda editable después de la reunión | Sí: Slido, con encuestas sugeridas por IA | AI Assistant: tareas | Participación (Slido) |
| Miro / Mural / FigJam | — | Es su núcleo | Sí: votación, temporizador, modo privado | Desconocido | Miro: «AI Innovation Workspace»; Mural: talleres facilitados; FigJam: reuniones y lluvia de ideas |

### Notas por proveedor

- **Microsoft Teams**
  - **Notas de reunión:** están hechas con Loop y se editan en conjunto durante y después de la reunión `[verificado: https://support.microsoft.com/office/take-meeting-notes-in-teams-3eadf032-0ef8-4d60-9e21-0691d317d103 — 2026-12-03]`.
  - **Facilitator:** publica la agenda, muestra un temporizador y recapitula decisiones y preguntas abiertas. Se basa solo en la transcripción. **No funciona en reuniones externas**, de canal ni instantáneas `[verificado: https://support.microsoft.com/office/facilitator-in-microsoft-teams-meetings-37657f91-39b5-40eb-9421-45141e3ce9f6 — 2026-12-03]`.
  - **App de Miro:** se puede llevar al centro de la reunión, pero los invitados no pueden usar apps `[verificado: https://help.miro.com/hc/articles/4411292563602 — 2026-12-03]`.
  - **Polls:** admiten ranking, rating y nube de palabras `[conocimiento del modelo — verificar]`.
- **Zoom:** Docs se abre «in the meeting or from the Zoom Meetings side panel» y se edita en conjunto `[verificado: https://www.zoom.com/en/products/collaborative-docs/features/meetings-collaboration/ — 2026-12-03]`. En marzo de 2026 lanzó AI Docs, AI Sheets y AI Slides `[verificado: https://news.zoom.com/ec26-zoom-ai/ — 2026-12-03]`.
- **Google:** «Take notes for me» genera resumen y tareas, y desde agosto de 2026 funciona también en reuniones presenciales `[verificado: https://workspaceupdates.googleblog.com/2026/08/take-notes-with-me-for-in-person-meetings-is-now-available.html — 2026-12-03]`.
- **Slack:** las notas de IA del huddle **no funcionan con externos ni invitados**, y solo existen en planes pagos `[verificado: https://slack.com/help/articles/31377193680019 — 2026-12-03]`.
- **Webex:** la pizarra queda editable después de la reunión `[verificado: https://help.webex.com/article/nytdb92 — 2026-12-03]`. Slido sugiere encuestas a partir de la transcripción, solo en inglés `[verificado: https://help.webex.com/article/ifr3v8 — 2026-12-03]`.
- **Miro:** se reposicionó como «AI Innovation Workspace» en octubre de 2025, con agentes, y en 2026 funciona como conector de Copilot, ChatGPT y Claude `[verificado: https://miro.com/blog/ai-innovation-workspace-launch/ — 2026-12-03]`. Pone el foco en el trabajo asíncrono: la reunión es un canal más.

### Dónde hay competencia y dónde hay hueco

- **Saturado:** notas de IA con resumen y tareas después de la reunión, que tienen las cinco suites. También el documento o la pizarra compartidos durante la llamada, y las encuestas sueltas.
- **Poco cubierto:** conectar en vivo la votación o priorización con el registro de decisiones. Hoy son piezas separadas.
- **No encontrado:**
  - algo que lleve al grupo a explicitar o confirmar una decisión y luego haga el seguimiento;
  - algo que funcione bien en reuniones con externos, que Facilitator y Slack excluyen explícitamente.

### Qué prueba y qué no

- **Prueba:** todos los proveedores invierten en la categoría.
- **No prueba que se use:** no hay datos públicos de adopción.
- **No prueba que el valor esté dentro de la reunión.** El giro de Miro hacia lo asíncrono y la decisión de Google de dejarle la pizarra a los socios sugieren que podría estar antes o después.

## Carril 3: precios y la cuenta del ahorro

Ninguna página de precios muestra fecha de publicación.

| Herramienta | Plan | USD por usuario por mes (anual) | Mensual | Quién paga | Fuente |
|---|---|---|---|---|---|
| Miro | Business | 20 | ≈25 (derivado: el plan anual ahorra 20%) | Pagan los miembros; los invitados son gratis e ilimitados | `[verificado: https://miro.com/pricing/ — 2026-12-03]` |
| Miro | Enterprise | Desconocido (contactar a ventas; desde 30 miembros) | — | A medida | ídem |
| Mural | Team+ / Business | 9,99 / 17,99 | 12 / desconocido | Pagan los miembros; los visitantes son gratis | `[verificado: https://www.mural.co/pricing — 2026-12-03]` |
| Mural | Enterprise | Desconocido (contactar a ventas) | — | — | ídem |
| Figma / FigJam | Asiento Collab (Professional / Organization / Enterprise) | 3 / 5 / 5 | 5 / solo anual / solo anual | FigJam no se vende por separado; los lectores son gratis | `[verificado: https://www.figma.com/pricing/ — 2026-12-03]` |
| Notion (referencia) | Business | Desconocido | 20 | Los invitados son gratis | `[verificado: https://www.notion.com/pricing — 2026-12-03]` |
| Microsoft 365 Copilot (referencia) | Complemento | 30 | Desconocido | Por usuario | `[conocimiento del modelo — verificar]` |

- **Descuentos enterprise en Miro.** Vendr reporta un ahorro medio de 15% `[verificado, vía buscador: https://vendr.com/buyer-guides/miro — 2026-12-03]`. Vendorbenchmark reporta una mediana de 20% bajo lista, con un rango de 13–28% `[verificado, vía buscador: https://vendorbenchmark.com/price-check/miro — 2026-12-03]`.
- **Contexto de Microsoft 365.** La lista de precios vigente desde el 1 de julio de 2026 subió USD 0 a 3 por usuario por mes: M365 E3 pasó de 36 a 39, E5 de 57 a 60 y Business Premium siguió en 22 `[verificado: https://www.microsoft.com/licensing/news/2026-m365-packaging-pricing-updates — 2026-12-03]`. Los USD 8 del caso son un salto grande en comparación. Los planes Premium y Max del caso son ficticios, así que esto es contexto, no una comparación directa.

### Punto de equilibrio en una cuenta de 170 licencias

El salto a Max cuesta 8 × 170 = **USD 1.360 por mes (USD 16.320 por año)**, porque se paga por todos los usuarios. Las herramientas de colaboración cobran solo a quienes editan.

| Herramienta (precio anual) | USD por asiento por mes | Asientos para empatar | % de la cuenta |
|---|---|---|---|
| Miro Business | 20 | 68 | **40%** |
| Miro Business con 15% de descuento | 17 | 80 | 47% |
| Mural Business | 17,99 | 76 | **45%** |
| Mural Team+ | 9,99 | 137 | 81% |
| FigJam, asiento Collab | 3–5 | 272–454 | **160–267%: imposible** |

- **El umbral es alto.** El modelo de invitados gratis existe justamente para que pague solo el núcleo de facilitadores.
- **FigJam no puede justificar el salto,** y además va incluido en el asiento de Figma de los diseñadores, que lo seguirían pagando.
- **El umbral cambia si Max se puede comprar solo para una parte de los usuarios.** Ese es un dato que hay que pedirle a IT.

## Carril 4: consolidación de herramientas y quién decide

**A favor de la consolidación:**
- **Datos de BetterCloud (proveedor, sesgado).** En 2023–2024 cayeron por primera vez en una década las apps por empresa, de unas 112 a unas 106 `[verificado: https://www.securityinfowatch.com/cybersecurity/press-release/55127026/the-number-of-saas-applications-at-companies-declined-for-the-first-time-in-over-a-decade — 2026-12-03]`.
- **Intención de los decisores.** Futurum (2026) encontró que cerca del 41% de los decisores de IT planea consolidar `[verificado: https://www.techtarget.com/news/cios-want-to-consolidate-software-but-what-really-changes/873417/ — 2026-12-03]`.
- **Gartner.** Recomienda recortar el gasto en herramientas de colaboración; solo se leyó el resumen `[verificado: https://www.gartner.com/en/documents/6566402 — 2026-12-03]`.
- **Google y Zoom.** Ambos venden «cancelá Slack o Miro con lo que ya pagás». Google cita el caso WeWork, que dice ahorrar más de USD 1 M por año al pasar de Slack a Google Chat `[verificado: https://workspace.google.com/blog/customer-stories/wework-saves-1m-every-year-consolidating-team-collaboration-google-chat — 2026-12-03]`. Es un caso de marketing.

**En contra:**
- **BetterCloud 2026.** Dice «the consolidation era is over». Las apps por empresa crecen alrededor de 11% al año, y en mid-market pasaron de 116 a 164 (+40%) `[verificado: https://www.bettercloud.com/monitor/the-2026-state-of-saas-report/ — 2026-12-03]`.
- **Futurum.** «Buyers are planning consolidation faster than they are funding it». Entre quienes consolidan, la mitad elige productos especializados y no la suite (misma fuente que arriba).
- **Zylo 2026.** Las áreas de negocio controlan alrededor del 80% del gasto en SaaS e IT cerca del 15%, y el uso de herramientas no aprobadas sigue creciendo `[verificado: https://zylo.com/news/2026-saas-management-index — 2026-12-03]`.

**Quién decide:**
- Las herramientas especializadas entran por las áreas de negocio: según Gartner (2022, dato viejo), alrededor de 3/4 de las compras de tecnología tienen financiamiento del negocio `[verificado: https://www.gartner.com/en/newsroom/press-releases/2022-03-13-gartner-survey-finds-rise-in-business-technologists-is-driving-funding-for-tech-purchases-outside-of-it — 2026-12-03]`.
- La suite la decide IT de forma central `[conocimiento del modelo — verificar]`.
- Desde los compromisos con la Comisión Europea (septiembre de 2025), Teams se vende separado de la suite `[verificado: https://techcrunch.com/2025/09/12/microsoft-slips-unscathed-through-eu-competition-probe-after-promising-to-unbundle-teams — 2026-12-03]`.

**Qué prueba y qué no:**
- **Prueba:** hay presión por los costos y los proveedores de suites usan la consolidación como argumento de venta.
- **No prueba:** que el ahorro por consolidar cause subidas de plan de la suite. No apareció ningún dato que conecte las dos cosas.

## Impacto en creencias

Creencias de `docs/product/overview.md`. La #1 y la #2 son las de la agenda de esta oportunidad.

| Creencia | Veredicto | Evidencia |
|---|---|---|
| **#1** [product] [value] Los Team Leads salen de Teams a Miro, Notion o Docs porque las herramientas nativas no les alcanzan, no por costumbre ni porque el cliente o el equipo lo exija | **Apoya en parte y reencuadra.** Lo nativo no alcanza sobre todo con externos y para el trabajo antes y después de la reunión, y eso se superpone con «lo exige el cliente», que la creencia descarta | Límites de Whiteboard y Loop para externos (Microsoft Learn, verificado). Cierre de Jamboard por funciones inferiores (Google, verificado). G2: 48 reseñas de Whiteboard contra 13.086 de Miro (señal). Sobre la costumbre: sin evidencia |
| **#2** [opportunity: sesion-de-trabajo-fuera-de-teams] [viability] IT aprobaría el salto a Max si le permite dar de baja Miro, Mural o FigJam | **Contradice (en el mercado)** | Hace falta que el 40–45% de la cuenta tenga asiento Business para empatar, y con FigJam es imposible (precios oficiales, verificados). La consolidación se revirtió en 2026 (BetterCloud, proveedor). No hay evidencia que conecte consolidar con subir de plan. No dice nada sobre las cuentas propias: el dato de Entra ID puede contradecir al mercado |
| **#3** [product] [viability] Las cuentas de más de 1.000 licencias pagarían USD 8 más por usuario por mes | **No dice nada** | Contexto: las subas reales de M365 en 2026 fueron de USD 0–3 por usuario (verificado). Los planes del caso son ficticios |
| **#4** [product] [viability] IT sube de plan cuando los mandos medios lo piden | **No dice nada directo** | Las herramientas especializadas entran por el negocio (Zylo, Gartner), pero no hay datos sobre cómo se decide subir de plan la suite |
| **#5** [product] [value] Las bajas se deben a la superposición con otras herramientas, no al precio | **No dice nada** | Solo hay casos de marketing de Google y Zoom |

Una contradicción desde el mercado no tumba una creencia: el segmento de las fuentes puede no ser el de Teams, pero la creencia sube de prioridad para la investigación primaria. Estos veredictos no se anotan en `overview.md`: es `/review-evidence` quien decide si alguno llega al registro.

## Qué sigue necesitando investigación primaria

**Datos propios (los más baratos):**
- Qué % de las reuniones con enlace a tablero tiene invitados externos o de otro tenant, y si el tablero existía antes de la reunión. Con este hallazgo, pasa a ser lo primero de la agenda de la #1.
- Cuántos tenants del segmento tienen Miro, Mural o FigJam registrados en Entra ID, y con cuántos usuarios asignados.

**Encuesta (`/design-survey`, para contar cuántos, con qué frecuencia y cuánto):**
- Entre los Team Leads que compartieron un enlace a tablero:
  - qué % lo hace por insuficiencia de lo nativo, por costumbre, por exigencia del cliente o por continuidad entre reuniones;
  - con qué frecuencia hay externos;
  - si su equipo tiene asientos pagos de Miro o Mural.

**Entrevistas (`/design-interview`, para entender por qué y qué hacen hoy):**
- **Team Leads (creencia #1):** cómo es hoy una sesión de trabajo de principio a fin, qué pasa con el tablero después de la reunión y qué probaron de lo nativo y por qué lo dejaron.
- **Compradores de IT (creencias #2 y #4):**
  - cuántos asientos pagan de cada herramienta y cuándo renuevan;
  - si comprarían Max solo para una parte de los usuarios;
  - qué los llevó a aprobar subidas de plan en el pasado, y si los mandos medios lo pidieron.
