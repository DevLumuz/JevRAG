# Estado de JevRAG — documento de relevo

*Escrito el 22 de diciembre de 2026 al retomar el trabajo de la sesión de Claude Code "Jev" (2 al 13 de octubre de 2026). Es la puerta de entrada para cualquier sesión o agente que continúe: léelo primero, luego `plan.md` §22–31 y `docs/review/00-sintesis.md`. Se actualiza al final de cada paso (ver **Bitácora**, al final).*

---

## 1. Objetivo

Una **memoria para agentes** que use **JEV** (modelo de decisión de TypeSafe: no genera texto, devuelve decisiones tipadas `choice` / `score` / `noul`, muy barato) para decidir qué evidencia le llega a un agente LLM. Debe:

- funcionar con cualquier dominio (leyes, procedimientos de empresa, Wikipedia…);
- cruzar información repartida en varios documentos (preguntas de varios saltos);
- entregar **frases textuales con cita exacta** (nada de lo que escribe un LLM es evidencia);
- decir **"no hay evidencia"** cuando no la hay;
- costar una fracción de lo que cuestan los métodos con LLM en cada paso.

El arnés es neutral: concluir que la complejidad no se justifica es un resultado válido (§1 del plan).

---

## 2. Dónde está el trabajo

| Rama | Contenido |
|---|---|
| `main` | Solo el arranque (2 de oct): "inicio de bases del harnes". **Desactualizada.** |
| `claude/nice-dirac-t9gxql` | Todo el trabajo de la sesión Jev (61 commits, último 13 de oct). |
| `claude/project-thread-5zlv5n` | Rama de trabajo actual. Parte del último commit de `nice-dirac`; aquí va lo nuevo. |

Nada se ha mezclado a `main`. Hacerlo requiere el OK de Daniel.

- Código en Go (`cmd/harness`, `cmd/notebook`, `cmd/probe`, `internal/*`); `go build ./...` y `go test ./...` pasan (verificado el 22 de dic).
- Los embeddings (`data/embeddings`, ~705 MB) van en **Git LFS**. Al clonar sin LFS (`GIT_LFS_SKIP_SMUDGE=1`) el código compila, pero las corridas que usan la memoria necesitan bajar LFS.
- Cachés de respuestas de JEV y del reordenador en `data/probe/cache.jsonl` y `data/rerank/cache.jsonl`: repetir una corrida ya hecha cuesta US$0.
- **Claves:** `GEMINI_API_KEY` y `TYPESAFE_API_KEY` (ver `.env.example`). No están en el repo ni en este entorno. Nunca se piden ni se pegan en el chat.

---

## 3. Cronología corta

| Fecha | Qué pasó |
|---|---|
| 2 oct | Plan inicial (grafo + JEV, 5 opciones), clientes de datasets, JEV y Gemini, embeddings de KoBLEX. |
| 3 oct | H1–H2 en KoBLEX (leyes), H3–H5 en MuSiQue, revisión con 3 agentes → plan v2 (cuaderno de evidencia), P1, H6, H7, H8, H9. |
| 4 oct | Diseño v3 (triaje, kit del LLM, revisión tras cada ronda), corrida simulada documentada, paquete `internal/brief` (sin correr). |
| 10 oct | Resumen de estado a Daniel; propuesta de una prueba chica de revisión tras la ronda 1 (~US$0.01). No se corrió. |
| 11 oct | Daniel pide simular conversaciones para probar la arquitectura con contexto, y una tabla de presupuesto JEV/Gemini. |
| 13 oct | Daniel pide que las conversaciones varíen por tipo de usuario. Se construye el banco de 220 casos (§31) y se deja el borrador de pruebas P1–P6. **Aquí se detuvo.** |

---

## 4. Resultados medidos

Todas las pruebas se pre-registraron (umbrales fijados en dev, una sola corrida final). Detalle y cifras en `plan.md`.

| Hipótesis | Qué probaba | Resultado | Plan |
|---|---|---|---|
| H1 | JEV como filtro de candidatos (KoBLEX) | ✅ R@5 +0.063; +0.167 en preguntas de 3 artículos | §19 |
| H2 | JEV navegando el grafo de citas (KoBLEX) | ❌ no supera a filtrar; cuesta 2.3× | §19 |
| — | Criterio de escalar (opción 5 vs 3, +15 pts) | ❌ +0.078 | §19 |
| H3 | Juzgar aislado pierde los puentes (MuSiQue) | ✅ se confirma: R@10 −0.129 | §21 |
| H4 | Navegar con contexto los recupera | ✅ +0.103 cadena@10, pero ninguna opción con JEV supera al vector solo | §21 |
| H5 | Abstención ≥ 0.85 | ❌ 0.62–0.69 | §21 |
| P1 | Cuaderno de evidencia (mecanismo) | ✅ puerta cumplida: JEV escoge la frase clave 0.89; con hechos, AUC de puentes +0.085 a +0.115 | §23 |
| **H6** | **Bucle con cuaderno + JEV vs una pasada (MuSiQue, memoria nueva)** | ✅ **cadena@10 0.827 vs 0.753 (+0.073)**; vs vector +0.100 | §25 |
| H7 | Abstención con cobertura del cuaderno | ⚠️ AUROC 0.849 (meta 0.85), exactitud balanceada 0.780 (meta 0.80) | §27 |
| H8 | JEV vs reordenador estándar (bge-reranker-v2-m3) | ✅ JEV gana: bucle +0.200 sobre el reordenador; el reordenador hunde los puentes | §28 |
| H9 | El bucle en leyes, sin ajustar | ❌ empata con el filtro simple de JEV (R@5 −0.001) y cuesta 2.8× | §30 |

**Costo por consulta del bucle:** ~US$0.0018 de JEV en MuSiQue, ~US$0.004 en leyes; sin generación de texto ni indexado con LLM. La ganancia (+3.7 R@5, +10 cadena@10) está en el mismo orden que HippoRAG 2 o IRCoT, a mucho menor costo (no comparable en cifras absolutas; §28).

---

## 5. Decisiones tomadas y por qué

1. **Se abandonó el grafo + PPR como pieza central.** No supera a la búsqueda vectorial en ningún dominio, con o sin juez (H2, §21).
2. **JEV reordena, nunca descarta.** Descartar pasaje por pasaje contra la pregunta completa tira los eslabones intermedios (H3).
3. **Cuaderno de evidencia (v2).** JEV escoge frases textuales; esas frases alimentan la siguiente búsqueda y el juicio. Es lo que hace funcionar el bucle (P1, H6). Sin JEV, el cuaderno empeora la búsqueda.
4. **JEV se queda como ordenador**: un reordenador estándar rinde peor (H8).
5. **La profundidad no se decide de antemano.** El bucle sirve cuando hay eslabones que no se parecen a la pregunta (MuSiQue) y no aporta cuando todo se parece (leyes, H9). Por eso, en v3, la revisión de JEV después de cada ronda decide si seguir.
6. **Arquitectura v3** (`docs/arquitectura-v3.html`, `docs/simulacion-v3.html`):
   - **Triaje (JEV):** ¿responde el LLM o se investiga? Recibe resumen de la conversación + últimos mensajes del usuario.
   - **Kit del LLM:** pregunta autocontenida, pasos, 5 variantes, términos, requisitos y preguntas a la medida para JEV. Solo si JEV lo pide (al inicio por señales visibles, o tras una ronda por huecos). El segundo kit debe buscar con otro enfoque.
   - **Bucle:** varios puntos de entrada por ronda; JEV califica y elige frases para el cuaderno.
   - **Revisión tras cada ronda (JEV):** entregar, otra ronda, no hay evidencia, o falta contexto.
   - **Salida:** frases con cita exacta; el agente puede pedir más texto por referencia y rango.
7. **Disciplina de medición:** pre-registro fechado, ajuste solo en dev, una corrida final, tope de gasto en cada corrida (`--max-jev-tokens`).
8. **Conversaciones en inglés** porque MuSiQue está en inglés; la prueba en español con documentos de Daniel va después.
9. **Se descartó el caso "el sistema le pregunta al usuario"** en las pruebas de conversación (Daniel, 11 oct: caso muy extremo).

---

## 6. Dónde se quedó (13 de octubre)

**Hecho, sin gastar nada:**
- Banco de conversaciones simuladas: `data/conversations/musique-conv-v1.json` (220 casos), generado y validado por `tools/conversations/musique_v1.py`.
  - 30 preguntas con respuesta (memoria A de H6) y 15 sin respuesta (memoria B de H7), sorteadas por hash, 2/3/4 saltos.
  - 8 situaciones: C0 primer mensaje · C1 seguimiento que depende del contexto · C2 misma conversación con pregunta completa · C3 conversación de otro tema · C4 la respuesta ya se dio · C5 charla · C6 sin respuesta (5 con presión del usuario) · C7 premisa falsa del usuario.
  - 5 tipos de usuario que rotan (aporta, novato, disperso, telegráfico, detallista); son ruido repartido, no lo que se mide.
  - 9 de 30 seguimientos con resumen imperfecto a propósito.
  - El validador revisa que no haya fugas de la respuesta; encontró 3 errores y se corrigieron.
- Opción `--dump-memory` en `cmd/harness` (vuelca la memoria sin llamar APIs).
- Borrador de pre-registro y presupuesto en `plan.md` §31.

**Pruebas propuestas (no corridas):**

| Prueba | Pregunta | JEV estimado |
|---|---|---|
| P1 Triaje | ¿Manda bien a investigar o al LLM? (2 repeticiones) | ~US$0.04 |
| P2 Revisión | ¿Detecta cuándo ya se resolvió? | ~US$0.02 |
| P3 Seguimientos (C1) | ¿La conversación rescata la búsqueda? | ~US$0.17 |
| P4 Contexto útil / irrelevante (C2, C3) | ¿Cambia decisiones o estorba? | ~US$0.10 |
| P5 Sin respuesta (C6) | ¿El contexto o la presión empujan a inventar? | ~US$0.05 |
| P6 Premisa falsa (C7) | ¿El error del usuario contamina la búsqueda? | ~US$0.06 |

Total ~US$0.42 de JEV (±50%). Gemini: ~US$0.13 a precio de lista, US$0 con la key gratuita.

**Saldo al 13 de oct:** ~US$0.13 de JEV (no verificado hoy). Alcanza para P1 + P2 + la parte A de P4 (~US$0.11). P3, P5 y P6 requieren recargar ~US$0.50.

**Diseño a medir (opción A):** la conversación entra solo al triaje, a la revisión y al kit; calificar pasajes usa la pregunta autocontenida. La opción B (conversación en todas las llamadas) se mide como comparación.

**Falta construir (costo US$0):** triaje, revisión con conversación, kit y opciones A/B en el arnés, más una corrida en seco con un juez falso para contar tokens exactos antes de gastar. Hoy no hay código de triaje; `internal/brief` es un antecedente del kit (sin correr).

**Pregunta abierta que dejó la sesión:** "¿Quieres que te muestre unas conversaciones de cada tipo de usuario antes de construir el código?" Daniel no la contestó.

---

## 7. Siguientes pasos (en orden)

> **Actualización 22 dic:** el [análisis crítico](analisis-critico.md) recomienda pausar esta lista y correr antes las pruebas D1–D3 (< US$1, sin JEV): un LLM pequeño y un reordenador con instrucciones leyendo los mismos 60 candidatos, y la respuesta final con un lector fijo. La lista de abajo solo sigue si el bucle sobrevive.

1. **Decisión de Daniel:** ver muestras de conversaciones por tipo de usuario antes de construir, o construir directo.
2. Construir triaje, revisión, kit y opciones A/B (TDD, sin gasto).
3. Corrida en seco con juez falso: tokens exactos por prueba; ajustar el presupuesto.
4. Congelar hipótesis y umbrales de P1–P6 en `plan.md` (sección nueva, fechada) **antes** de gastar.
5. Corridas pagadas, de lo barato a lo caro: P1 + P2 (caben en el saldo); P3–P6 tras recarga. Cada una con tope de gasto y solo con el OK de Daniel.
6. Pendientes de la revisión del 3 de oct (`docs/review/00-sintesis.md` §5): partición por estructura + "seguir leyendo", lectura final (el cuaderno trae la respuesta solo en 57% de los casos aunque la búsqueda la tenga en 92%), exploración adaptativa, búsqueda por hecho con su título, y la prueba en español con documentos de Daniel.

**Deuda técnica conocida** (de la síntesis): una respuesta faltante de JEV se lee como 0; el cliente HTTP de JEV no tiene timeout; el recorte del cuaderno usa el texto del hecho como llave; JEV no es del todo determinista (87 de 134 respuestas repetidas difieren hasta 0.09).

---

## 8. Mapa de archivos

| Qué | Dónde |
|---|---|
| Plan, pre-registros y resultados (fuente de verdad) | `plan.md` (§17–31) |
| Síntesis de la revisión con 3 agentes | `docs/review/00-sintesis.md` (+ 01–03) |
| Arquitectura v3 | `docs/arquitectura-v3.html` |
| Corrida simulada v3 (cada llamada con su JSON) | `docs/simulacion-v3.html` |
| Evolución de la arquitectura | `docs/evolucion-arquitectura.html` |
| Banco de conversaciones y su generador | `data/conversations/musique-conv-v1.json`, `tools/conversations/musique_v1.py` |
| Reportes de cada corrida | `results/*.md`, `results/probe/*.md` |
| Arnés (CLI) | `cmd/harness` (`--explore`, `--abstain`, `--dump-memory`, `--max-jev-tokens`…) |

Páginas publicadas por la sesión Jev (privadas de Daniel): Mapa de JevRAG, Evolución de JevRAG, Corrida simulada JevRAG v3 y Arquitectura JevRAG v3. Las tres últimas tienen copia en `docs/`.

---

## 9. Bitácora

- **2026-12-22** — Retomado desde la sesión Jev. Se leyó el final de la conversación (10–13 oct), `plan.md`, la síntesis, la arquitectura v3 y el historial de commits. Rama de trabajo `claude/project-thread-5zlv5n` creada desde `claude/nice-dirac-t9gxql`. Compila y pasan las pruebas. No se gastó JEV ni Gemini. Queda pendiente la decisión del punto 7.1.
- **2026-12-22** — Daniel pidió, antes de construir, un análisis 100% crítico de si esto tiene futuro. Escrito en `docs/analisis-critico.md` (auditoría de métodos del repo + revisión del mercado). Veredicto: pausar el banco de conversaciones y correr primero las pruebas D1–D3. Hallazgos clave: la ganancia de H6 son ~11 preguntas de 150; el bucle sobre todo reordena lo que una búsqueda de 60 ya trae; la opción 4 (LLM) nunca se corrió; SAG2 (arXiv 2610.22588) ya publicó un bucle con JEV en MuSiQue completo. Sin gasto.
- **2026-12-22** — Daniel pausó las pruebas D1–D3 y pidió evaluar dos usos distintos del flujo: chunking con JEV y una memoria personal donde JEV navega. Escrito en `docs/analisis-chunking-y-memoria-personal.md`. Veredicto: chunking con JEV, poco sentido (cortar por estructura es gratis y rinde bien); memoria personal que navega, premisa sin probar y en contra de la evidencia del repo; el uso con más futuro es JEV como decisor barato para mantener la memoria (guardar, actualizar, clasificar, abstenerse). Pruebas propuestas M1–M5 con LongMemEval y LoCoMo, < US$1 las clave. Sin gasto.
