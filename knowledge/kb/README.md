# Base de conocimiento (RAG)

`entries.jsonl` contiene **4.049 registros** pregunta/respuesta, uno por línea:
`{id, domain, category, focus, question, answer}`. *Indagar*: qué preguntar y qué señales importan · *Solucionar*: orientación.

| Dominio | Registros | Categorías | Indagar / Solucionar |
|---|---|---|---|
| `cardiovascular` | 1.955 | 8 originales + `CV-N1` a `CV-N7` (ronda 1) + `CV-S1` a `CV-S5` (determinantes sociales) + `CV-T1` a `CV-T3` (temas faltantes): 23 | 776 / 1.179 |
| `materno_infantil` | 2.094 | 8 originales + `MI-N1` a `MI-N7` + `MI-S1` a `MI-S5` + `MI-T1` a `MI-T4`: 24 | 795 / 1.299 |

Las categorías `CV-N*`/`MI-N*` (B-035) y `CV-S*`/`MI-S*`/`CV-T*`/`MI-T*` (B-036) son las de la [matriz de cobertura](../../docs/04-datos/matriz-cobertura-base-conocimiento.md).

## Origen y estado de validación
- **Origen:** generado con IA (ChatGPT Work) con trabajo intensivo por categoría y búsqueda de fuentes. Se mantenía en un Google Spreadsheet del equipo y se sincronizaba con `kb_sync` en el piloto anterior (`piloto-agente-nanomaterno-cardiovascular`). Se exportó el 2026-10-10 con `scripts/export_pilot_kb.py`, conservando el `id` (hash) del piloto.
- **Estado: `VALIDADA_PARA_PROTOTIPO`.** Decisión acordada con **Miguel Meñaca, líder del proyecto**, el 2026-10-10: se usa en el prototipo como datos validados.
- **Ampliación del 2026-11-10 (B-035):** un compañero del equipo agregó a la hoja **1.228 registros** (828 en las 14 categorías nuevas de la matriz de cobertura y 400 en categorías originales); los 1.600 anteriores no cambiaron. **Estado: PENDIENTE DE VALIDACIÓN** hasta que el equipo decida D1–D7 de la matriz y el líder del proyecto los acepte para el prototipo. No traen fuente por registro.
- **Ronda 2 del 2026-11-12 (B-036):** **1.221 registros** redactados con IA a partir del [catálogo de fuentes](../../docs/04-datos/fuentes-base-conocimiento.md): 498 de determinantes sociales, 399 de temas faltantes y 324 para completar 13 categorías de la ronda 1. Se agregaron **directamente** a este archivo desde `docs/04-datos/borradores-kb/ronda-2/*.csv` (mismo `id` que `kb_sync`), sin pasar por la hoja. **Estado: revisada por el equipo según el usuario (2026-11-12)** (no se registró quién revisó cada lote; pendiente: anotar las decisiones en `dudas-revision.md`). La fuente de cada registro está en la columna *Fuente* de los CSV.
- **Atención:** la hoja de Google todavía no tiene los registros de la ronda 2. Si se vuelve a exportar desde la hoja con `scripts/export_sheet_kb.py` antes de pegarlos allí, **se perderían**. Hay que pegar los CSV en la hoja (pestaña según el prefijo CV/MI) antes de la próxima exportación.
- **Procedencia (`provenance.json`, ADR 0022):** archivo generado con `python scripts/build_kb_provenance.py` que acompaña a `entries.jsonl` sin modificarlo (no obliga a reconstruir el índice). Para cada registro da el lote (base original, ampliación B-035 o ronda 2), el estado de revisión de ese lote tal como está en esta nota y, en los 1.221 de la ronda 2, las fuentes del catálogo. La interfaz lo usa para mostrar de dónde sale cada respuesta. **Hay que regenerarlo cada vez que cambie la base.**
- **Limitación:** los 2.828 registros anteriores a la ronda 2 no tienen fuente individual, y ningún registro tiene revisor ni fecha propios. Para usar el asistente con usuarios reales se requiere la validación clínica (B-019: columnas Fuente/Validado por/Fecha en la hoja).

## Índice vectorial (derivado, no versionado)
El índice se genera desde este archivo y **no se sube a git** (`data/kb_index/`):
```bash
.venv/bin/python run_build_kb_index.py
```
Usa `OLLAMA_EMBED_MODEL` (por defecto `qwen3-embedding:8b`). Si este archivo o el modelo cambian, el asistente avisa al arrancar y hay que reconstruir el índice.

## Política de evidencia y verificación del respaldo
`knowledge/evidence_policy.json` define la búsqueda (umbral, `top_k`…; desde la v1.2.0, del 2026-10-12, el umbral es **0,50** por decisión del equipo) y, desde el ADR 0010, la verificación determinista de cada frase: `min_support` (0,6), `max_free_sentences` (2) y `max_free_words` (20). Desde la v1.6.0, `inquiry_max_questions_with_answer` (1) limita las preguntas que acompañan una respuesta (HU-13). Los umbrales también se pueden fijar en `.env` (`RAG_MIN_SIMILARITY`, `RAG_TOP_K`, `RAG_CANDIDATE_K`, `GROUNDING_*`), que tienen prioridad sobre el archivo. Cambiar estos valores no obliga a reconstruir el índice, pero sí a repetir `pytest -m live` (`test_live_grounding.py` mide cuántas respuestas terminan en texto literal).

**Efecto de la verificación:** una pregunta que la base no cubre (p. ej., qué comer con acidez o la dosis de insulina en la diabetes gestacional) recibe la abstención o el texto literal de un registro *Indagar*. Llenar esos vacíos es contenido clínico (B-019, B-035).

## Modificar la base
La hoja de Google del equipo es el origen. Para traer sus cambios:
1. Descargar cada pestaña (CARDIOVASCULAR y MATERNO-INFANTIL) con *Archivo → Descargar → Valores separados por comas (.csv)*.
2. Exportar: `python scripts/export_sheet_kb.py cardiovascular.csv materno_infantil.csv`. Calcula el `id` igual que `kb_sync`, así que los registros sin cambios conservan su id, y ordena como antes para que el diff muestre solo lo nuevo. Una fila editada en la hoja recibe un id nuevo.
3. Reconstruir el índice (`run_build_kb_index.py`, con Ollama: en el PC de pruebas o en MareNostrum 5). Recalcula todos los embeddings.
4. Ejecutar `pytest` y la sonda en vivo (`pytest -m live`).
5. Ajustar el conteo de `test_real_knowledge_base_and_policy_load` y aplicar la matriz de impacto (`docs/README.md`): CHANGELOG, bitácora y esta nota de validación.
