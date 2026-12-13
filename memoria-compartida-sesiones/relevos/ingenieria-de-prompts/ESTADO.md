# RELEVO — Ingienería de prompts

| Campo | Valor |
|---|---|
| **TURNO** | **PC** |
| Principal | Sesión local "Ingienería de prompts" (PC, Remote Control). Id verificado hoy y alcanzable: `local_593653b2-0b8d-4672-a262-7237730a57c6`. El id antiguo del registro era `session_01MphM19RtWVBQR6kak85J96` (no comprobado hoy) |
| Espejo | Sesión nube "Espejo — Ingienería de prompts" |
| Último checkpoint | 2026-12-13 — PC: ORQ-004 en curso. Llegó el cierre del objetivo 1; sus cambios se propagaron a los prompts aún no inyectados y se inyectó el objetivo nuevo agregado por Francisco. También cerró el encargo de la ley; una corrección tributaria que trajo se propagó a los prompts pendientes. El objetivo nuevo cerró y después el objetivo 2; sus cambios se propagaron a los prompts 3 a 5 y se inyectó el objetivo 3. Francisco respondió las decisiones pendientes; salieron tres encargos nuevos (dos para Matriz, en cola detrás del objetivo 3, y uno para la sesión de la ley) y sus cambios se propagaron a los prompts 3 a 5. Por pedido de Francisco, la presentación global del objetivo 1 se restituyó en la carpeta del objetivo y se encargó a Matriz su versión integral, que va antes del resto de la cola. Después Francisco confirmó siete decisiones más y liberó las piezas para terceros (las envía él, nunca los agentes); se propagaron a los prompts y a Matriz. Cerró el objetivo 3 (verificado, con la primera lista de piezas para enviar) y sus cambios se propagaron a los prompts pendientes; Matriz sigue con la presentación integral. Por orden de Francisco, una corrección legal sube en la cola, el objetivo 4 suma un modelo de plataforma y las piezas para terceros dejan de nombrar fechas internas. También por su orden, los temas por verificar salen de cada documento y se reúnen en un registro único, ligado a documento y sección, en una subcarpeta propia; los documentos nuevos ya no los llevan dentro. De paso se corrigió un script de la skill de documentos que no terminaba con tablas largas. Francisco confirmó que aún no ha enviado ninguna pieza y extendió la regla de los temas por verificar a todo el expediente. Por su orden directa, P preparó las especificaciones técnicas de la red eléctrica para el especialista (versión reservada y versión para el consultor, sin precios), adelantando una tarea que estaba en la cola de Matriz; Matriz quedó avisada para revisarla en vez de rehacerla. Francisco resolvió esperar las propuestas reales de consultoría de tres frentes. El plazo queda como preliminar según la estimación del consultor, y el proyecto constructivo lo fijará. Las especificaciones pasaron a su segunda versión con ese criterio y los prompts pendientes y Matriz quedaron al día. Cerró la versión integral de la presentación (primera pieza lista para que Francisco la envíe) y el registro de pendientes pasó a su segunda versión. Por orden de Francisco, las presentaciones y videos ya hechos no se tocan: los que se habían retirado como duplicados se restituyeron por copia, y la regla quedó para todas las sesiones. Matriz sigue con las correcciones. Quedan decisiones menores para Francisco. Contenido reservado: solo en la PC |
| Motivo del último relevo | **Orden de Francisco (5-dic-2026).** Dos razones concretas: (1) la PC volvió a responder, así que el motivo de la toma automática del 28-sep —«PC detenida»— ya no se sostiene; (2) el pendiente BLOQUEANTE del 1-dic es un video de YouTube que **la nube no puede abrir y la PC sí** |

## 🚦 Regla de datos de este canal — leer antes de escribir aquí
`archivos/` transporta **resúmenes y punteros en Markdown, nunca el documento fuente**
(`.gitignore` bloquea todo lo que no sea `.md`). El hook publica esta carpeta en `main`
de forma automática: lo que entra sale de la PC y queda en el historial de GitHub.
**No salen de la PC:** cédulas, nombres de personas naturales, escrituras, cifras de deuda,
DSCR, cierres mensuales ni modelos financieros con datos reales. Rige
`gobernanza-datos-financieros-ia`. Para pasar un documento: **ruta local + resumen de lo concluido**.

## Tema / objetivo del hilo
**Confirmado por la PC (5-dic-2026): INGENIERÍA DE PROMPTS APLICADA.** El hilo no desarrolla una doctrina nueva: es AUTOR y controlador de prompts robustos para los agentes de la casa, con la doctrina que ya existe — el **contrato de seis campos** de `politica-de-delegacion-a-subagentes`, la doctrina del **QUITAR** de `prompting-opus-5-doctrina`, el modelo por `selector-modelo-claude-optimo` y el archivo del aprendizaje por `llave-maestra-autoaprendizaje-ia`. De las opciones A-E del marco provisional, la real es el **oficio aplicado** (cercano a B): se redactan prompts concretos a pedido y se destilan skills cuando una fuente lo amerita. 🚦 **No se ejecutan los encargos que se inyectan** (eso es de la sesión destino). Parte del trabajo es para material **reservado** (`00 RESERVADO FD`) que **no sale de la PC**: no se resume aquí.

## Razonamiento en curso
Tema ya confirmado (arriba). Trabajo real del hilo, en punteros y **sin contenido reservado**:
- Se destiló y enlazó en la red la skill `notebooklm-generador-de-bucles` (NotebookLM como generador de bucles; meta · iteración · SALIDA falsable; patrón de auditoría de documentos). Indexada; mapa regenerado.
- Patrón de autoría fijado y repetido: contrato de seis campos, vetos de la casa, «no abrir subagentes salvo que FD lo pida», devolver el texto al solicitante y no ejecutar.
- La doctrina del QUITAR y el selector de modelo se **aplican**, no se reescriben.
- 12-dic-2026: patrón nuevo para encargos encadenados: un protocolo común que se lee una vez (grafo de dependencias, códice de claves, formato fijo de parte, compuertas) y prompts por objetivo que viajan **por ruta**, no pegados. El «lenguaje máquina» entre agentes se resuelve comprimiendo redundancia (punteros, claves, esquemas), no con notación inventada.
- 13-dic-2026: el grafo es plástico. Un objetivo nuevo se agrega como nodo con sus aristas, al final de la tupla de estado, para no renumerar la bitácora. Las tareas nuevas se agregan a los prompts que aún no se inyectan, sin tocar los entregables hechos. Cuando hay una decisión de Francisco pendiente, los agentes escriben de modo que quepan las dos lecturas.
El marco provisional del espejo (opciones A-E) queda acotado: la realidad es el oficio aplicado, no una doctrina nueva. Si FD quiere además una skill-índice que una las cuatro de prompting (opción A), es decisión suya.

## Archivos centrales
_(Rutas dentro de `archivos/`. Marcar el archivo principal.)_
- `archivos/marco-ingenieria-de-prompts.md` — marco provisional del espejo (no es el archivo principal; el principal lo define la PC).

## Siguiente paso concreto
1. Vídeo `qEFBBTZ0e5A` revisado el 5-dic (ver Pendientes → RESUELTO): divulgación/promo, sin skill. A la espera de si Francisco quiere extraer algo puntual (p. ej. probar `ollama launch` o el «My Tools» de Flow).
2. Preguntar a Francisco si, además del oficio aplicado, quiere una **skill-índice** que una las cuatro de prompting (opción A).
Primer volcado hecho el 5-dic-2026; checkpoint de esa fecha.

### Para la PC al tomar la posta (5-dic-2026, escrito por el coordinador)
1. **Devolver el texto literal del prompt** que el coordinador le pidió hoy dos veces (destilación de dieciocho publicaciones de X.com). Su hilo registra que lo redactó y lo envió, pero **no llegó**: hay que reenviarlo como texto en el mensaje, no como ruta ni como resumen. Ya no se usará para ejecutar —la destilación está hecha— sino **para auditar qué exigía el prompt que el coordinador se saltó**.
2. **Desbloquear el pendiente del 1-dic:** el video <https://youtu.be/qEFBBTZ0e5A>. Es la razón principal de este relevo: desde la nube no se pudo abrir y desde la PC sí.
3. **Hacer el primer volcado en caliente**, que sigue pendiente desde el 29-sep. Mientras no exista, el tema del hilo no está confirmado y el espejo trabaja a ciegas.

## Pendientes / preguntas abiertas
- **RESUELTO (2026-12-05, PC):** vídeo https://youtu.be/qEFBBTZ0e5A transcrito con `youtube-corpus-jjmobijuesa` y revisado. Veredicto: divulgación/promo de «IA gratis e ilimitada» (7 herramientas), con patrocinador (Hostinger) y enlaces de afiliado, y nombres de modelo y benchmarks sin verificar. NO amerita skill (no pasa el operador de restar). Único mecanismo con transferencia posible: «reusar el harness de una app de escritorio y cambiarle el modelo para esquivar límites» (`ollama launch chatgpt`), pero es específico de ChatGPT/OpenAI y la casa corre en Claude: queda como contexto, no como skill. Transcripción en `E:\vars\var 5\YouTube-jjmobijuesa\transcripciones\_manuales\qEFBBTZ0e5A__qEFBBTZ0e5A.md`.
- Confirmar tema y archivo principal (PC).
- Preguntas para Francisco: ver `archivos/marco-ingenieria-de-prompts.md` §3.
