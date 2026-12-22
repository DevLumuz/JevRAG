# ¿Sirve el flujo de JEV para chunking o para una memoria personal?

*22 de diciembre de 2026. Pedido por Daniel después del [análisis crítico](analisis-critico.md): evaluar dos usos distintos del flujo, con el mismo nivel de crítica. No se corrió nada ni se gastó JEV o Gemini. Complementa `docs/estado.md`.*

Las dos ideas a evaluar:

1. **Chunking:** que JEV decida dónde cortar los documentos, hasta dónde llega cada fragmento, y que genere relaciones entre fragmentos con el cuaderno.
2. **Memoria personal (la idea original):** la memoria de un usuario normal, con muchos temas sueltos y cosas que quiere recordar. Las relaciones son débiles, pero JEV podría navegar y encontrar lo que la primera búsqueda no trae.

---

## Veredicto corto

| Idea | ¿Tiene sentido? | ¿Futuro? |
|---|---|---|
| JEV para decidir dónde cortar | Poco. Cortar por estructura (párrafos, encabezados, turnos) ya rinde bien y es gratis. | Bajo como pieza central. Solo como ayuda para texto sin estructura. |
| Relaciones entre fragmentos generadas al guardar | Poco con el cuaderno: el cuaderno existe solo durante una pregunta. Como enlaces sí/no al guardar (estilo A-Mem) es posible, pero en este repo los enlaces fijos nunca ayudaron. | Bajo, salvo que una prueba lo contradiga. |
| Memoria personal donde JEV navega | Sí como pregunta, pero la premisa no está probada y la evidencia del repo apunta en contra de navegar. Además, lo difícil de una memoria personal no es lo que resuelve el bucle. | Incierto. Vale una prueba barata, no construir. |
| **JEV como decisor barato para mantener la memoria** (¿guardar esto?, ¿actualiza o contradice algo?, ¿de qué tema es?, ¿alcanza la evidencia?) | **Sí. Es donde JEV encaja mejor:** decisiones tipadas, rápidas y con probabilidad. | **El uso con más futuro, sobre todo para VICLAW.** Hay que probarlo contra un LLM pequeño. |

---

## 1. JEV para chunking

### Lo que dice la evidencia externa

- **El chunking "semántico" no suele valer su costo.** Un estudio de 2024 concluye que sus ganancias sobre el corte fijo no son consistentes ([Qu et al., arXiv 2410.13070](https://arxiv.org/abs/2410.13070)).
- **Lo que sí ayuda es respetar la estructura.** Un estudio de marzo de 2026 con 36 métodos encontró que agrupar por párrafos fue lo mejor en promedio (nDCG@5 ~0.459 contra <0.244 del corte fijo por caracteres) ([Shaukat et al., arXiv 2603.06976](https://arxiv.org/abs/2603.06976)). No hace falta ningún modelo.
- **Las mejoras grandes vienen de escribir al guardar, no de cortar mejor.** "Contextual retrieval" agrega a cada fragmento unas líneas que lo sitúan en su documento, y "late chunking" embebe el documento completo antes de partirlo. Las dos cosas tocan el texto o el embedding, y JEV no escribe ni embebe.

### Lo que dice este repo

- La síntesis del 3 de octubre ya recomendaba **partir por estructura, gratis**, y usar a JEV **al consultar** con la acción "seguir leyendo": el código propone el fragmento siguiente, el padre o la referencia citada, y JEV decide con un sí/no si vale la pena leerlo. Ese es el lugar natural de JEV en el chunking: decidir al consultar si hace falta más contexto, no fijar los cortes de antemano.
- **El cuaderno depende de la pregunta.** Guarda las frases útiles *para una pregunta*. Al guardar un documento no hay pregunta, así que el cuaderno no puede generar relaciones generales.
- **Los enlaces fijos no ayudaron aquí.** En KoBLEX el grafo de citas con PPR no superó a la búsqueda vectorial (H2) y en MuSiQue el grafo inferido empató con ella (§21). Es lo que la literatura llama la "falacia del grafo estático": un enlace fijo no sabe qué importa para cada pregunta.

### Costo

Cortar con JEV es barato: una pregunta sí/no por cada frontera ("¿la frase B continúa la idea de A?") son unos 150 tokens. Un documento de 10,000 tokens con 300 fronteras costaría ~US$0.002. **El costo no es el problema. El problema es que no hay razón para esperar que gane a cortar por párrafos.**

### Dónde sí podría aportar

En texto sin estructura (transcripciones de chat, notas de voz, mensajes largos sin párrafos), JEV podría decidir si unir un mensaje con el anterior. Es un caso real en una memoria personal, pero es un detalle de ingeniería, no un producto.

---

## 2. Memoria personal donde JEV navega

### La premisa, revisada

La idea es que, en una memoria con relaciones débiles, JEV navegue y encuentre lo que la primera búsqueda no trae. Hay que separar dos cosas:

- **Lo que hace el bucle no es navegar enlaces.** Es buscar de nuevo con las frases que ya encontró: "¿qué regalo pensé para el cumpleaños de mi hermana?" → encuentra "mi hermana Ana" → busca "Ana regalo". Ese mecanismo sí podría servir en una memoria personal, y no necesita relaciones fuertes.
- **Pero en MuSiQue el bucle sobre todo reordenó lo que ya traía una búsqueda de 60**, y en leyes se alejó de evidencia que ya tenía (H9). No hay ninguna prueba en memoria personal.

### Lo difícil de una memoria personal no es lo que resuelve el bucle

LongMemEval ([Wu et al., ICLR 2025](https://arxiv.org/abs/2410.10813)) mide cinco capacidades: extraer información, razonar entre sesiones, razonar en el tiempo, manejar actualizaciones ("antes vivía en X, ahora en Y") y abstenerse. Las fallas típicas de los asistentes son:

| Falla típica | Ejemplo | ¿La resuelve el bucle de JEV? |
|---|---|---|
| Juntar datos de muchas sesiones | "¿Cuántas veces fui al gimnasio en marzo?" | No. Hay que recuperar *todas* y contar; JEV no cuenta. |
| Tiempo | "¿Qué hice el fin de semana antes de mi viaje?" | No. Requiere fechas en metadatos y código. |
| Actualizaciones | "¿Dónde trabajo ahora?" | No directamente. Requiere saber qué dato reemplaza a cuál. |
| Puentes escondidos | "¿Qué comida tiene el restaurante que me recomendó mi hermana?" | **Sí, es su caso.** |
| Abstenerse | "¿Qué te dije de mi perro?" (nunca habló de un perro) | Parcialmente: H7 quedó en 0.849. |

El bucle ataca una de cinco fallas. Las otras cuatro necesitan estructura: fechas, versiones de un dato y conteo. El propio paper de LongMemEval reporta que lo que más mejora el recuerdo es trabajo al guardar (partir las sesiones en piezas y agregar a cada una los hechos que contiene) y expandir la consulta con el tiempo, no navegar.

### El mercado ya está lleno y cerca del techo

- **LongMemEval:** sistemas como Mastra Observational Memory (94.87% con gpt-5-mini) y OMEGA (95.4% con GPT-4.1) ya están cerca del techo; Zep/Graphiti reporta 71.2% con gpt-4o ([memnode.dev, mayo 2026](https://memnode.dev/articles/agent-memory-benchmarks-2026-real-numbers)).
- **LoCoMo:** un agente de Letta que solo usa archivos y búsqueda simple sacó **74.0%** con GPT-4o mini, por encima del 68.5% de Mem0. Su conclusión es que importa más cómo el agente usa sus herramientas que el mecanismo de recuperación ([Letta, agosto 2025](https://www.letta.com/blog/benchmarking-ai-agent-memory)).
- **A-Mem** es lo más parecido a "generar relaciones al guardar": un LLM escribe palabras clave y contexto de cada nota y decide qué enlaces crear con sus vecinas. Duplica el multi-hop de los sistemas anteriores en LoCoMo (F1 45.9 contra 25.5 de MemGPT con GPT-4o-mini) ([arXiv 2502.12110](https://arxiv.org/abs/2502.12110)). Un JEV no puede escribir esas notas, pero sí podría decidir los enlaces.
- **Zep/Graphiti** maneja fechas y datos que se reemplazan con un grafo temporal: resuelve las actualizaciones, que el bucle no toca.

### Dos verdades incómodas

1. **La memoria de un usuario normal suele caber entera en el contexto.** La versión S de LongMemEval tiene del orden de 100k tokens de historia por usuario (cifra aproximada, a confirmar al descargar el dataset). Con un LLM pequeño a ~US$0.10 por millón de tokens y caché de prompt, leer todo cuesta del orden de US$0.01 por pregunta o menos. La recuperación solo es indispensable cuando la memoria crece mucho, como en la versión M (del orden de millones de tokens).
2. **La ventaja de costo de JEV es menor de lo que parecía.** JEV cuesta US$0.042 por millón de tokens de entrada; los LLM más baratos, ~US$0.10. Es ~2.4× más barato por token, no 100×. Como el bucle hace ~66 llamadas, termina costando más que una sola lectura con un LLM pequeño. Las ventajas reales de JEV son otras: **latencia de ~100 ms por decisión y probabilidades calibradas.**

---

## 3. Donde JEV sí encaja: decisiones para mantener la memoria

Lo que JEV hace bien es responder preguntas cerradas, rápido y con probabilidad. Una memoria personal necesita muchas decisiones así, todo el tiempo, al guardar:

| Decisión | Tipo JEV | Para qué |
|---|---|---|
| ¿Vale la pena recordar este mensaje? | sí/no | Filtrar ruido sin llamar a un LLM en cada mensaje |
| ¿Este dato actualiza o contradice uno guardado? | elección (nuevo / actualiza / contradice / repite) sobre los 5 más parecidos | Resolver "¿dónde trabajo ahora?" |
| ¿De qué tema o persona es? | elección | Ordenar la memoria por temas |
| ¿Estas dos notas están relacionadas? | sí/no | Enlaces estilo A-Mem, sin LLM |
| ¿Hay evidencia suficiente para responder? | sí/no | Abstenerse |

Esto encaja con VICLAW: muchas decisiones baratas y rápidas en segundo plano, con un LLM que solo escribe cuando hace falta. **Pero tampoco está probado** que JEV lo haga mejor o más barato que un LLM pequeño con salida estructurada. Esa es la comparación a medir.

---

## 4. Cómo medirlo (sin construir un producto)

Todas usan datos públicos con la evidencia marcada, así que se puede medir la recuperación sin generar respuestas. Ninguna se corre sin el OK de Daniel.

| # | Prueba | Datos | Compara | Decide | Costo aprox. |
|---|---|---|---|---|---|
| M1 | **¿El bucle encuentra más en una memoria personal?** | LongMemEval_S, 100 preguntas de razonamiento entre sesiones y de actualización; cada turno es un fragmento | vector + BM25 · JEV una pasada · bucle JEV · LLM pequeño lee los 60 mejores | Si la idea original tiene base | ~US$0.3 de JEV + ~US$0.15 de LLM; embeddings con un modelo local, US$0 |
| M2 | **¿Hace falta recuperar?** | Las mismas 100 | LLM pequeño leyendo toda la historia | Si a esta escala basta con leer todo | ~US$1–1.5 |
| M3 | **Puentes con relaciones débiles** | LoCoMo, solo preguntas multi-hop (tiene la evidencia marcada) | Las mismas que M1 | Si el bucle sirve en conversación real | ~US$0.2 |
| M4 | **JEV para mantener la memoria** | Pares de LongMemEval de "actualización de dato" + negativos | JEV elige nuevo/actualiza/contradice/repite contra un LLM pequeño con salida estructurada | El uso con más futuro | ~US$0.05 de JEV + ~US$0.05 de LLM |
| M5 | **Cortes con JEV** | Historias de LongMemEval o LoCoMo | turnos · grupos fijos · JEV decide si unir turnos | Si JEV mejora el chunking | ~US$0.05 |

**Reglas de decisión, fijadas antes de correr:**
- **M1/M3:** la idea original sigue solo si el bucle supera a vector + BM25 **y** al LLM pequeño por ≥ +0.05 en recall de la evidencia completa, con IC que excluya 0, en las preguntas de varias sesiones. Si no, se descarta navegar.
- **M2:** si leer todo iguala a las demás opciones a esta escala, la recuperación solo importa para memorias grandes, y las pruebas siguientes van a LongMemEval_M.
- **M4:** JEV gana su lugar si iguala al LLM pequeño (±2 puntos) con menos latencia y costo, o si sus probabilidades permiten un umbral claro (por ejemplo, ≥90% de precisión cubriendo ≥70% de los casos).
- **M5:** se descarta si no supera a cortar por turnos o párrafos por ≥ +0.03.

M1, M4 y M5 juntas cuestan menos de US$1 y son las que más deciden. Necesitan descargar LongMemEval y LoCoMo (públicos y gratis) y una key de LLM en el entorno, nunca en el chat.

---

## 5. Conclusión

- **Chunking con JEV:** poco sentido como pieza central. Cortar por estructura es gratis y rinde bien, y el cuaderno no sirve para generar relaciones al guardar. Lo útil es "seguir leyendo" al consultar y, quizá, unir mensajes en texto sin estructura.
- **Memoria personal que JEV navega:** es una pregunta legítima, pero hoy la evidencia apunta en contra (el bucle reordena más de lo que encuentra, y los enlaces fijos no ayudaron), el bucle ataca solo una de las cinco fallas típicas, y el mercado está cerca del techo con métodos más simples. Merece la prueba M1, no más trabajo.
- **Lo que yo exploraría:** JEV como el decisor barato y calibrado que mantiene la memoria de VICLAW (guardar, actualizar, clasificar, abstenerse), con un LLM que solo escribe cuando hace falta. Es el uso que mejor aprovecha lo que JEV realmente tiene: velocidad y probabilidades, no razonamiento.
