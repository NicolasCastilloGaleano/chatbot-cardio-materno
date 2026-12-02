# Operación y mantenimiento

*Última actualización: 2026-12-01*

## Diagnóstico de latencia (PC de pruebas)
Cada turno en alcance hace hasta **tres solicitudes a Ollama**: análisis (LLM), embedding de la consulta (RAG) y respuesta (LLM). La línea `[tiempos …]` muestra cuánto tarda cada una.

**Medición del 2026-10-10** (RTX 2080 SUPER de 8 GB, 128 GB de RAM): análisis 13–23 s, RAG 7,2 s constante y respuesta 28–38 s, unos 60 s por turno.

**Hipótesis:** `mistral-small3.1:24b` y `qwen3-embedding:8b` no caben juntos en 8 GB de VRAM y Ollama **descarga y recarga** los modelos en cada turno. El RAG constante de 7,2 s apunta a la carga del embedder.

### Pasos
1. **Ver qué está cargado.** Mientras el chat responde, en otra terminal:
   ```bash
   watch -n 1 ollama ps
   ```
   La columna `PROCESSOR` muestra cuánto de cada modelo está en GPU y cuánto en CPU. Si los modelos aparecen y desaparecen entre etapas, hay intercambio.
2. **Embedder en CPU.** Así deja la GPU al LLM; con 64 hilos, el embedding de una consulta corta debería ser rápido. En `.env`:
   ```
   OLLAMA_EMBED_NUM_GPU=0
   ```
   Reinicia `run_console.py` y compara los `[tiempos …]`.
3. **Mantener los modelos cargados entre turnos.** `OLLAMA_KEEP_ALIVE=30m` ya viene por defecto en `.env.example`; sube el valor si hace falta.
4. **Opcional, en el servidor de Ollama:** permitir dos modelos cargados a la vez (`sudo systemctl edit ollama`):
   ```
   [Service]
   Environment="OLLAMA_MAX_LOADED_MODELS=2"
   ```
   Luego: `sudo systemctl restart ollama`.
5. **Sin código:** probar un modelo más pequeño solo para el análisis (`OLLAMA_ANALYSIS_MODEL`), manteniendo `mistral-small3.1:24b` en la respuesta. Hay que verificar después con `pytest -m live` que el filtro 2 y el alcance siguen funcionando.

**Medición del 2026-10-11** (guion manual): con el embedder en CPU, el RAG bajó de 7,2 s a 0,5–0,8 s. El análisis (13–28 s) y la respuesta (15–42 s) siguen siendo el cuello de botella, porque el modelo de 24B no cabe en la GPU.

**Ya aplicado (ADR 0011):** embedder en CPU por defecto, precalentamiento de los modelos al arrancar, límite de tokens por etapa, respuesta de ~90 palabras y abstención sin llamar al LLM.

## Error del modelo (502 en la web)
Si la web responde `502 Bad Gateway` ("No se pudo generar la respuesta"), o WhatsApp no contesta, falló una llamada al modelo. En la terminal del servidor queda una línea como esta:

`Fallo del modelo en el chat 0201d1ed (etapa: análisis): <causa>`

En WhatsApp la línea es `Fallo del modelo (etapa: …): …`. La línea nunca incluye el texto de la persona. Causas frecuentes:
- **Tiempo de espera agotado o Ollama no responde:** revisar `ollama ps` y `journalctl -u ollama`, y que no haya pruebas en vivo usando la GPU al mismo tiempo.
- **Respuesta vacía o cortada:** si en `journalctl -u ollama` aparece `Unexpected empty grammar stack after accepting piece`, es un fallo de llama.cpp con la salida JSON de mistral-small3.1. El proceso del modelo puede quedar dañado: el 2026-11-02 fallaron 14 de 14 solicitudes hasta reiniciar Ollama. El adaptador descarga el modelo y reintenta una vez (queda la línea "se recarga el modelo y se reintenta (1/1)"). Si sigue fallando: `sudo systemctl restart ollama`. Revisar también si hay una versión nueva de Ollama (`ollama --version`).
- **Análisis lento:** `ollama ps` muestra cuánto del modelo corre en CPU. En el PC de pruebas, mistral-small3.1 queda 67 % en CPU tanto con 8192 como con 6144 (2026-10-27): el reparto lo decide el tamaño del modelo frente a la memoria de la GPU, no el contexto. El análisis tardó 50-61 s.
- **"El modelo no devolvió la estructura esperada (…)":** el JSON no cumple el contrato; el detalle dice qué campo falló.

El turno que falla no se guarda: se puede reenviar el mismo mensaje.

## Por qué tarda el análisis
La traza de cada respuesta trae el uso del modelo por etapa: tokens y segundos de **lectura del prompt** y de **generación**. Se ven en la auditoría web ("Uso del modelo"), en la consola y en la exportación (`uso del modelo: análisis lee N tok en X s y genera M tok en Y s`).
- Si pesa la **lectura del prompt**, conviene achicar el prompt del análisis (sobre todo el catálogo de signos con ejemplos), midiendo que el filtro 2 no pierda detecciones.
- Si pesa la **generación**, conviene acortar el JSON que se pide o probar un modelo de análisis más pequeño (comparación del ADR 0011).
- Si la lectura del prompt marca pocos tokens, Ollama reutilizó lo que tenía en caché del turno anterior.

## Exportar las conversaciones con su traza
Para revisar un guion o calibrar sin copiar desde la auditoría web, `scripts/export_traces.py` genera un informe Markdown con los hilos guardados en SQLite. Por cada hilo trae el resumen, las alertas y los mensajes, y por cada respuesta: alcance, síntomas y signos, recordatorios, búsqueda con la evidencia y sus puntajes, citas, respaldo (con el literal N/M y las frases descartadas) y la decisión de la indagación (HU-11).
```bash
.venv/bin/python scripts/export_traces.py --since "2026-10-27 18:00" > trazas.md
```
- `--since` filtra por hora local de creación del hilo; `--last N` trae los últimos N hilos (5 por defecto); `--thread` busca por el inicio del identificador (p. ej., `--thread 65c3d012`).
- La base se abre en solo lectura (`DATABASE_PATH` o `--db`), así que se puede usar con la web o WhatsApp en marcha.
- Los mensajes fuera de alcance no se guardan y no aparecen. No hay datos personales (los usuarios solo existen como hash), pero el informe no se versiona.
- Con `xclip` se puede copiar directo: `… | xclip -selection clipboard`.

## Comparación de modelos (B-022, ADR 0011)
Para decidir qué modelo usa cada etapa:

1. Descarga los candidatos: `ollama pull qwen3:8b`, `ollama pull llama3.1:8b`, `ollama pull mistral-nemo:12b`.
2. Ejecuta la comparación (cada combinación tarda entre 5 y 25 minutos según el modelo). Cada argumento es `MODELO` (ambas etapas) o `ANÁLISIS+RESPUESTA`. **Ronda 3**, con los códigos cerrados (ADR 0012) y todas las combinaciones de la ronda 1. qwen3 va aparte, con su razonamiento desactivado **solo en la etapa donde se usa** (`OLLAMA_ANALYSIS_THINK` / `OLLAMA_REPLY_THINK`):
   ```bash
   .venv/bin/python scripts/benchmark_models.py mistral-small3.1:24b llama3.1:8b mistral-nemo:12b
   ```
   ```bash
   OLLAMA_ANALYSIS_THINK=false OLLAMA_REPLY_THINK=false .venv/bin/python scripts/benchmark_models.py qwen3:8b
   ```
   ```bash
   OLLAMA_ANALYSIS_THINK=false .venv/bin/python scripts/benchmark_models.py qwen3:8b+mistral-small3.1:24b
   ```
3. El informe se imprime y queda en `data/benchmarks/` (no se versiona). Columnas:
   - errores de JSON;
   - aciertos de alcance (9 casos);
   - reglas que detecta el filtro 2 por sí solo en 18 frases coloquiales (`tests/live/colloquial_alarm_phrases.json`), por texto o por código; la columna "Filtro 2 por código" cuenta las de la vía de códigos, y la consola dice la vía de cada acierto y marca las que también capta el filtro 1;
   - turnos verificados, con texto literal, con abstención u otros (16 consultas de la sonda);
   - tiempos p50/p90 del turno, del análisis y de la respuesta.

   En la salida de la consola, cada turno con texto literal lista sus frases descartadas: sirven para calibrar `min_support`.
4. Lleva el informe al equipo: la decisión se registra en el ADR 0011 con los criterios que allí se proponen. **El filtro 2 no puede perder detecciones.**

**Actualización (2026-11-02):** la respuesta usa `qwen3-cpu`, una copia de `qwen3:8b` que corre en la CPU, para que mistral no salga de la GPU en cada turno. Si `ollama ps` muestra que un modelo se descarga en cada turno, revisa ese ajuste. Para volver a la GPU: `OLLAMA_REPLY_MODEL=qwen3:8b`.

**Decisión vigente (ADR 0011, aceptado el 2026-10-12):** análisis `mistral-small3.1:24b`, respuesta `qwen3:8b` sin razonamiento y umbral del RAG 0,50 (ver `.env.example`). Medida: alcance 9/9, filtro 2 16/18 y turno p50 de 46,5 s. Para reevaluar (con otro modelo o con otro hardware), repetir la comparación con la combinación nueva frente a esta.

## Pendiente
Pendiente al desplegar: healthcheck, logs, rotación de secretos, actualización de la base de conocimiento y de las reglas clínicas, y respaldo de datos.
