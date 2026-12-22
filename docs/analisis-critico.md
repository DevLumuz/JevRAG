# Análisis crítico: ¿JevRAG tiene futuro como mejora real?

*22 de diciembre de 2026. Pedido por Daniel antes de seguir con el banco de conversaciones: "100% sincero, crítico al máximo". Se basa en los archivos de `results/`, el código y `plan.md`, no en cómo el plan cuenta los resultados. Dos revisiones independientes alimentaron este documento: una auditoría de métodos sobre el repo y una búsqueda de alternativas en el mercado. No se gastó JEV ni Gemini.*

---

## Veredicto

**Pausar lo planeado y hacer primero una prueba que decida.** No hay evidencia suficiente para decir que el bucle con JEV es una mejora real frente a lo que ya existe, y tampoco la hay para descartarlo.

- **Lo que sí está demostrado:** en MuSiQue, el bucle con cuaderno pone la cadena completa en el top 10 en ~11 preguntas más de 150 que una pasada simple con JEV. Es real (11 a favor, 0–1 en contra) pero pequeño.
- **Lo que no está demostrado:** que le gane a la alternativa obvia y barata (un LLM pequeño leyendo los mismos 60 pasajes), a un reordenador moderno con instrucciones, o a SAG2, un trabajo publicado que ya hace lo mismo con JEV.
- **El banco de conversaciones (P1–P6) no debe ir antes.** Mide capas encima de un núcleo que aún no ha probado que valga más que lo simple.

Si el bucle no le gana por un margen claro a "un LLM barato lee los 60 candidatos" (~US$0.0012 por consulta), **no tiene ventaja defendible** y conviene pivotar.

---

## 1. Qué tan sólida es la ganancia principal (H6)

| Comparación (cadena@10, 150 preguntas) | Diferencia | Preguntas que gana / pierde (aprox.) |
|---|---|---|
| Bucle − una pasada + JEV 60 (control pre-registrado) | +0.073 | ~11 / 0–1 |
| Bucle − una pasada + JEV 30 | +0.060 | ~10 / 1–2 |
| **Bucle − mejor pasada simple (JEV + reordenador, 30)** | **+0.047 (IC +0.007..+0.093)** | ~8 / 1 |
| Bucle − solo vector | +0.100 | ~17 / 2–3 |

- **Pocas preguntas sostienen el resultado.** El neto contra el control es +11 de 150, y perder ~4 lo deja bajo la meta de +0.05.
- **Casi todo es en 2 saltos:** +7 en 2 saltos (n=112), +2 en 3 saltos (n=26), +2 en 4 saltos (n=12). La línea "4 saltos 0.50 vs 0.33" son 2 preguntas.
- **El control pre-registrado era débil.** La pasada con 60 rinde peor que con 30 (0.753 vs 0.767), porque JEV sin contexto mete más falsos positivos. Contra la mejor pasada simple la ventaja baja a +0.047, con un intervalo que casi toca 0, y esa comparación no estaba pre-registrada.
- **Dev prometía +0.235 (34 preguntas) y en prueba salió +0.073.** Es el encogimiento típico de ajustar en una muestra chica.
- **Nunca se replicó con controles.** H8 es una repetición desde caché de las mismas 150 preguntas; lo único nuevo fue el reordenador. H7 midió el bucle en otra memoria (0.813) pero sin brazos de comparación.
- **JEV no es determinista:** 87 de 134 respuestas repetidas cambian (hasta 0.09) y 5 cruzan el umbral de 0.5. Cada cifra es una sola tirada.
- **Muchos grados de libertad:** 6 variantes de preguntas para JEV, ~10 perillas del bucle, elección del control y de la métrica, 9 hipótesis en 3 datasets, todo en ~15 horas. Con corrección por comparaciones múltiples sobreviven H1, H3, H6 contra su propio control y H8. La ventaja contra la mejor pasada simple no sobrevive.

## 2. ¿Encuentra evidencia nueva o solo reordena?

**Sobre todo reordena.** El bucle ve siempre 30 pasajes distintos (3 rondas × 10) y nunca para antes. Una búsqueda vectorial de 60 ya contiene la cadena completa en **0.887** de las preguntas, más que todo lo que ve el bucle (**0.867**).

Consecuencia: la ganancia está en **ordenar mejor algo que ya estaba entre 60 candidatos**. Esa es justo la tarea en la que un LLM pequeño leyendo los 60 a la vez, o un reordenador que acepta instrucciones, podrían igualarlo o superarlo. Ninguna de las dos cosas se probó.

## 3. Las líneas base fueron débiles

- **La opción 4 (juez LLM) está programada pero nunca se corrió.** La "comparación central 4 vs 5" del plan nunca ocurrió.
- No se probó descomposición de la pregunta, IRCoT con un LLM pequeño, HippoRAG 2, BridgeRAG ni SAG2.
- El único reordenador estándar fue bge-reranker-v2-m3 (int8, cortado a 512 tokens), usado de una forma en la que **quedó por debajo de su propia búsqueda inicial** (0.627 vs 0.727). Ganarle a eso no dice mucho.
- La memoria es chica: 3,402 párrafos, contra 11,656 del conjunto estándar de HippoRAG 2. Menos distractores facilitan todo.

## 4. Leyes: empate a 2.8× el costo

En KoBLEX el bucle **gana 1 y pierde 6** contra el filtro simple de JEV (113 preguntas emparejables). Además encuentra menos que la búsqueda simple (0.824 vs 0.859 en top 30): se aleja de evidencia que ya tenía. El presupuesto se agotó en la pregunta 142 de 156.

Lectura honesta: la ventaja es específica de preguntas con "puentes escondidos" al estilo MuSiQue. **No hay evidencia de que generalice.** Los documentos reales de empresa o de leyes se parecen más a KoBLEX que a MuSiQue: la pregunta suele parecerse a la respuesta.

## 5. Abstención: en producto, falla más de lo que parece

H7 quedó en AUROC 0.849 (meta 0.85) y exactitud balanceada 0.780 (meta 0.80). Con el umbral congelado:
- responde solo el **68.7%** de las preguntas que sí tienen respuesta;
- se abstiene bien en el 87.3% de las que no la tienen.

Si en uso real el 10% de las preguntas no tiene respuesta, **~76% de las abstenciones serían negativas injustificadas**; con 20%, ~59%. Además, solo se probó un tipo de "sin respuesta" (un párrafo quitado, mitad y mitad). El cuaderno aporta apenas +0.02 de AUROC sobre el filtro anterior.

## 6. Lo que recibe el agente

La respuesta está en el top 10 del bucle en el 92% de los casos, pero en el cuaderno (lo que de verdad se le entrega al agente) solo en el **57–60%**. En las otras opciones nunca se midió. **La mejora en cadena@10 no demuestra que el agente reciba mejor evidencia**, y nunca se midió la exactitud de la respuesta final.

## 7. Costo y latencia

- **Costo real por consulta:** ~US$0.002 de JEV (el US$0.0018 reportado descuenta caché). Es barato, pero no más barato que las alternativas (ver §9).
- **Latencia: nunca se midió para el bucle.** Del código: 3 rondas × 2 tandas secuenciales de JEV = 6 esperas en serie, más embeddings y 3 búsquedas sobre toda la memoria. Una tanda de 30 llamadas midió 1.4 s sin caché. **Estimado: 6–8 s por consulta.** Para un asistente en tiempo real eso pesa, y la búsqueda actual recorre toda la memoria (no escala sin índice aproximado).

## 8. Riesgo de sobreajuste

- Todo el resultado positivo viene de **un solo dataset** (MuSiQue, en inglés, Wikipedia).
- Las mismas 150 preguntas se reutilizan en H6 y H8; la memoria B comparte al menos 7 preguntas con la A.
- En P1, los "hechos escogidos por JEV" se escogían de los párrafos correctos y la entidad frontera era la respuesta correcta. La ganancia de P1 es un **techo optimista**, no lo que pasa en el bucle real.
- El banco de conversaciones lo escribió **el mismo modelo que conocía las respuestas**. Mitiga el validador, pero un resultado bueno ahí convencería poco a alguien de fuera.
- La comparación del §28 con HippoRAG 2 e IRCoT ("misma magnitud a mucho menor costo") **no se sostiene**: otro corpus, otro tamaño, otra métrica, y contra la mejor pasada simple la ganancia es +4.7, no +10.

## 9. El mercado: qué existe hoy

**Ya existe un trabajo publicado que hace lo mismo con JEV.** SAG2 (Zleap AI, preprint de fines de 2026, arXiv 2610.22588) usa jev-1.14 en un bucle de expansión con BM25, sin embeddings, sobre el conjunto estándar de MuSiQue: 1,000 preguntas y 11,656 pasajes, **R@10 86.6%, cadena completa@10 69.5%, ~US$0.0043 por pregunta**, con comparaciones contra HippoRAG 2 y recuperadores densos. Sin una comparación directa con SAG2, JevRAG se lee como una réplica en menor escala.

| Alternativa | US$ por consulta (aprox.) | Comentario |
|---|---|---|
| Bucle JevRAG | ~0.002 | 6–8 s estimados; solo probado en MuSiQue chico |
| SAG2 (JEV + BM25) | ~0.004 | Publicado, conjunto estándar, sin embeddings |
| LLM pequeño lee los 60 candidatos (Claude Haiku 5.5 o gpt-6-luna) | ~0.0012 | **La línea base que falta y la más peligrosa**: puede razonar los puentes en contexto |
| Gemini 3.5 Flash-Lite leyendo los 60 | ~0.004 | Más caro que los anteriores |
| Reordenadores con instrucciones (Voyage rerank-2.5, Contextual rerank-v2, zerank-2) | 0.0002–0.0005 | Una sola llamada, baja latencia |
| Cohere Rerank 4 | 0.002–0.0025 | Una sola llamada |
| Búsqueda agéntica gestionada (Azure agentic retrieval, OpenAI file search, Gemini File Search) | variable | Producto listo, descompone consultas |

Precios tomados de las páginas de cada proveedor el 21–22 de dic de 2026; pueden cambiar.

**Sobre JEV como proveedor:**
- Sigue en *preview/alpha* (OpenRouter lo sirve en un endpoint `alpha`); no hay lista de espera, cualquiera lo usa.
- Modelo cerrado, sin tamaño publicado. En el ranking neutral JevBench v1.5.4 está **tercero**, detrás de Cygnet y de **Winnow-12B, de pesos abiertos**.
- Un estudio de USC logró voltear el **61.4%** de decisiones correctas de JEV añadiendo contexto corto y natural (ataque dirigido). El bucle mete frases de documentos de vuelta a JEV, así que un documento malicioso en la memoria es un riesgo directo.
- Hay 22 modelos de decisión de 13 proveedores con la misma API. JEV no es único, y cambiar de modelo obliga a recalibrar umbrales.

## 10. Lo que sí está bien

- La disciplina es buena: pre-registro fechado, una corrida final, fallos reportados igual que los éxitos (H2, H5, H7, H9).
- Se encontraron y corrigieron errores reales (orden alfabético de opciones, llamadas duplicadas).
- Hay un hallazgo útil y robusto: **juzgar cada pasaje aislado contra la pregunta completa daña los puentes** (H3), y darle a JEV los hechos encontrados lo corrige en parte.
- Hay nichos posibles, aún sin demostrar: abstención calibrada con probabilidades tipadas, memoria sin embeddings y con indexado casi gratis, y frases citadas que explican por qué entra cada pasaje.

---

## 11. Las pruebas mínimas que decidirían

Ordenadas de la más barata a la más cara. Las primeras tres casi no usan JEV: reutilizan la caché de H6.

| # | Prueba | Qué decide | Costo aprox. |
|---|---|---|---|
| D1 | **LLM pequeño lee los 60 candidatos** (lista ordenada por utilidad para la cadena) en las mismas 150 preguntas de H6 | Si el bucle vale más que la alternativa obvia | ~US$0.20 de LLM (Haiku o gpt-luna); ~US$0.60 con Flash-Lite. **US$0 de JEV** |
| D2 | **Reordenador con instrucciones** (Voyage o zerank) sobre los mismos 60 | Si un reordenador moderno cierra la brecha | ~US$0.05–0.10 |
| D3 | **Respuesta final con un lector fijo** sobre lo que entrega cada sistema (top 10 o cuaderno) | Si la mejora llega al agente | ~US$0.15 |
| D4 | **Latencia sin caché y varianza de JEV**: 30 preguntas, 3 repeticiones | Si es usable en tiempo real y qué tan estable es | ~US$0.20 de JEV |
| D5 | **Conjunto estándar de HippoRAG 2** (1,000 preguntas, 11,656 pasajes): bucle, una pasada + JEV, LLM lee 60, comparado con el 69.5% de SAG2 | Si escala y si aporta algo sobre lo publicado | ~US$2–3 de JEV + ~US$1–4 de LLM + embeddings (<US$0.20) |

**Regla de decisión, fijada antes de correr:**
- **Seguir** solo si el bucle supera a D1 por **≥ +0.05 en cadena@10 con IC que excluya 0**, o lo iguala con menor costo y latencia aceptable, **y** en D5 supera el 69.5% de SAG2 en el mismo conjunto.
- **Pivotar** si D1 o D2 lo igualan: el producto se construye sobre "LLM barato o reordenador lee los candidatos", y JEV queda, si acaso, para triaje y abstención, donde sus probabilidades calibradas sí aportan.
- **Parar la línea de investigación del bucle** si D1 gana claramente.

D1 a D3 cuestan menos de US$1 en total y no requieren recargar JEV, pero sí una key de un LLM (Anthropic u OpenAI) o la de Gemini. Necesitan además los datos de las preguntas de la memoria A, que no están en el repo (vivían en `.cache/` de la sesión Jev) y se vuelven a bajar de Hugging Face sin costo.

**Recomendación:** correr D1–D3 primero (una tarde, < US$1). Si el bucle sobrevive, D4 y D5. Solo después tiene sentido el banco de conversaciones.
