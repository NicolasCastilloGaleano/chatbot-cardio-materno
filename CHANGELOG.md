# Changelog

Todos los cambios relevantes del proyecto se registran aquí.
Formato: [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). Versionado: [SemVer](https://semver.org/lang/es/).

## [Unreleased]

> **2026-11-02:** por decisión del equipo, ADR 0019 y 0021 aceptados y `EVIDENCE_SELECTION_MODE=activo` por defecto.

### Added
- **Regenerar borrador en `/medico` (HU-19, 2026-11-23):** cuando un caso abierto ya tiene borrador, el botón pasa a «Regenerar borrador» (`POST /api/clinician/cases/{id}/redraft`) y reemplaza el borrador y la nota sin tocar la base a mano. Si el modelo falla, se conservan los anteriores y se muestra un aviso.
- **Nota + borrador para el profesional (HU-19, ADR 0024, 2026-11-23):** el prompt `clinician_draft_prompt_v2.md` reemplaza al v1, que salía genérico. El modelo devuelve una **nota solo para el profesional** (posibles explicaciones a considerar, qué preguntar o confirmar y qué signos de alarma descartar) y un **borrador para la persona** más concreto, con cuidados generales sin medicamentos y los signos de alarma del caso. La nota se guarda en `clinical_cases.draft_note` (esquema SQLite v6, migración automática) y se muestra en `/medico` en un recuadro aparte; **nunca se envía**: aprobar entrega solo el borrador. Pendiente de revisión clínica y de Santiago.
- **Rama de integración para pruebas (`chore/integracion-pruebas`, 2026-11-23):** une `feat/transformacion-integral` (Juan: vista ciudadana, consentimiento, privacidad, supervisión y datos de acceso, HU-18) y `feat/hu-16-fase1-casos` (Santiago: escalamiento al profesional, HU-16) sobre `main`, solo para probar todo junto en el PC de pruebas.
  - Esquema SQLite: v3 queda para `users.research_consent` (Juan); `clinical_cases` pasa a v4 y `case_addresses`/`clinician_outbox` a v5. Una base migrada con una sola de las dos ramas no es compatible: usar una copia anterior.
  - El turno escala primero (aviso de espera y caso) y después evalúa los datos de acceso; la fábrica de servicios recibe la persona, el repositorio, el hilo y si se guardan los códigos de acceso.
  - El apartado `/medico` se registra dentro de `WebServices` y queda detrás de `local_only.py`; su página sigue usando `static/styles.css` (pendiente: pasarla a `base.css`).
  - **Pendiente del equipo:** las dos ramas usan los mismos identificadores para cosas distintas (ADR 0022 y 0023, HU-16, B-037, R-14); hay que renumerar una antes de fusionar a `main`.
- **Verificación integral de la rama (2026-11-16, sin Ollama):** salvaguardas y herramientas que salieron de revisar privacidad, consentimiento, informe y endpoints.
  - **La interfaz web solo atiende a la propia máquina** (`adapters/inbound/api/local_only.py`): rechaza con 403 un `Host` que no sea local, un `Origin` ajeno y las cabeceras de reenvío. Cubre túneles, DNS rebinding y peticiones desde otras páginas.
  - **«Mis datos» en la vista ciudadana:** cambiar la autorización para informes o retirar la aceptación en cualquier momento.
  - **Copia antes de migrar el esquema** (`<base>.respaldo-v<N>.db`), para poder volver a una versión anterior del programa.
  - **Comparador v8/v9 del prompt de análisis** (`scripts/compare_analysis_prompts.py`, `scripts/prompt_comparison.py`, `scripts/live_bench.py`, `tests/live/prompt_comparison_cases.json`): 122 casos sintéticos derivados de las baterías existentes (cada frase sola y con una barrera de acceso, más casos adversariales y de continuidad). Mide resultados contra lo esperado, acuerdo v8~v9 frente al ruido de cada variante, casos discordantes de alarma, latencia p50/p90 y errores. **Aún no se ha ejecutado**: requiere Ollama.
  - Las pruebas en vivo se pueden repetir con el v9 (`LIVE_ANALYSIS_PROMPT=v9` y `CARE_ACCESS_MODE=observar`).
  - Pruebas: `test_safeguards.py` (acceso local, respaldo, textos pendientes por todos los caminos y canales, minimización sobre las baterías de evaluación, retiro) y `test_prompt_comparison.py`. 1.041 pruebas.
- **Datos de acceso a la atención (HU-18, ADR 0023, B-042, 2026-11-16; propuesto, apagado por defecto):** integra la propuesta del equipo del 2026-11-12, renumerada porque ADR 0022, HU-16 y B-035 ya estaban ocupados.
  - `knowledge/care_access.json`: seis barreras (económica, geográfica, administrativas, de medicamentos y de cuidado), afiliación y cascada del colesterol, con avisos y preguntas fijos. Cada texto tiene naturaleza, sustento y estado; **todos están en `pendiente` y no se muestran**.
  - `CARE_ACCESS_MODE` (`apagado`, `observar`, `activo`) y prompt de análisis v9 con `access_facts`. La regla corre con el turno ya decidido y no cambia alarma, alcance, evidencia, hilo ni ruta (pruebas de invariancia en ocho escenarios).
  - Correcciones a la propuesta: no se deduce ningún paso de la cascada, se registran estados desconocidos y contradictorios, lo que marca el modelo queda como interpretación, y la cascada no es un cuestionario (una pregunta de contexto por hilo).
  - Autorización aparte y opcional para informes (`users.research_consent`, esquema SQLite v3): sin ella los códigos no se guardan, tampoco en `observar`.
  - `scripts/export_care_access.py`: informe por persona, de meses cerrados, con umbral de población, supresión y redondeo.
  - `knowledge/public_info.json` y `GET /api/public/emergency`: indicaciones generales de emergencia sin sesión ni consentimiento. La vista ciudadana las abre desde la cabecera, muestra el aviso de acceso en una tarjeta aparte de la evidencia y ofrece la autorización para informes sin marcar.
- **Vista ciudadana, consentimiento, minimización y procedencia (ADR 0022, B-037 a B-039, 2026-11-15; propuesto, pendiente de ratificación):**
  - **Vista ciudadana** en `/` (HU-16): bienvenida, conversación pensada para el teléfono, avisos de alarma destacados con botón al 123, fuentes de cada respuesta, estados de espera y de error, tema claro y oscuro. Su API (`/api/me/*`, `application/citizen_chat.py`) no entrega trazas ni chats de otros canales.
  - **Consentimiento como barrera** (HU-01): `CONSENT_MODE=requerido` hace que WhatsApp y la vista ciudadana no atiendan ni guarden nada hasta aceptar (`domain/consent.py`). Apagado por defecto: el texto está pendiente de aprobación.
  - **Minimización** (`domain/privacy.py`): teléfonos, correos, documentos, direcciones y nombres declarados se reemplazan por una marca antes de las alarmas, del modelo y del guardado.
  - **Procedencia de la base** (`knowledge/kb/provenance.json`, `scripts/build_kb_provenance.py`): lote, revisión y fuentes de cada registro, sin tocar `entries.jsonl` ni el índice.
  - **Bandeja de alertas** (HU-17): `/api/alerts` y pestaña *Alertas* en la vista del equipo. Solo lectura.
- **Escalamiento al profesional, fase 5 (HU-19):** guía del profesional de salud (`docs/08-despliegue/guia-profesional-salud.md`), guion de prueba de punta a punta (`prueba-escalamiento.md`), flujo del caso (`docs/03-procesos/flujos/flujo-escalamiento.md`), protección de datos y riesgo R-15.
- **Escalamiento al profesional, fase 4 (HU-19, ADR 0024 y 0025):** el profesional responde también a personas de WhatsApp. Su mensaje sale desde el número del proyecto con la etiqueta "Profesional de salud", así su teléfono nunca se expone. El número de la persona se guarda solo mientras su caso está abierto y dentro de la ventana de 24 h, y se borra al cerrar o vencer (esquema v4: `case_addresses` y `clinician_outbox`; variable `OUTBOX_POLL_SECONDS`).
- **Escalamiento al profesional, fase 3 (HU-19, ADR 0024):** contacto directo desde `/medico` en los chats de consola y web. Mientras dura, el mensaje de la persona llega al profesional sin llamar a ningún modelo; las alarmas por palabras clave siguen saliendo de inmediato y cada mensaje renueva el plazo del caso. **Cerrar contacto** devuelve la conversación al asistente.
- **Escalamiento al profesional, fase 2 (HU-19, ADR 0024):** apartado `/medico` protegido con `CLINICIAN_ACCESS_KEY`: lista de casos, resumen clínico, conversación, borrador del modelo marcado "sin respaldo de la base" (solo con el resumen), aprobar y modificar. La persona recibe la respuesta en su chat como "Profesional de salud" (rol `clinician`, que llega al modelo como asistente con prefijo). Por ahora en chats de consola y web.
- **Escalamiento al profesional, fase 1 (HU-19, ADR 0024):** con `ESCALATION_MODE=activo`, un turno sin evidencia y sin alarma recibe un aviso de espera en vez de la abstención y abre un caso con el resumen clínico (tabla `clinical_cases`, esquema v3). Un caso por persona; `observar` solo lo registra. Apagado por defecto.
- **Especificación del escalamiento al profesional de salud (HU-19, B-043):** historia con criterios de aceptación, ADR 0024 (casos sin evidencia, borrador marcado, aprobar, modificar y contacto directo) y ADR 0025 (dirección temporal de WhatsApp, que modifica el ADR 0015). Sin código todavía.
- **Base de conocimiento ampliada a 4.049 registros (B-036, 2026-11-12):** los 1.221 registros de la ronda 2, revisados por el equipo, se agregaron a `knowledge/kb/entries.jsonl` desde los CSV de `docs/04-datos/borradores-kb/ronda-2/` (mismo `id` que `kb_sync`). La base queda en 1.955 registros cardiovasculares y 2.094 materno-infantiles, en 47 categorías. Hay que reconstruir el índice. Los registros todavía no están en la hoja de Google.
- **Borradores de la ronda 2 de la base (B-036, 2026-11-12):** 1.221 registros redactados con IA a partir del catálogo de fuentes verificadas (`docs/04-datos/fuentes-base-conocimiento.md`, 27 fuentes): 10 categorías de determinantes sociales, 7 de temas faltantes y 324 registros para completar 13 categorías de la ronda 1, con ≥ 35 % de preguntas generales. Están en `docs/04-datos/borradores-kb/ronda-2/` con su guía de revisión y las dudas por lote; **no** están en `knowledge/`. Riesgo R-13 (estigmatización en DSS) y nota de datos sensibles en protección de datos.
- **Ronda 2 de la base, especificación y herramientas (B-036, 2026-11-11):** la matriz de cobertura (§11) define 17 categorías nuevas (DSS `CV-S*`/`MI-S*` y temas faltantes `CV-T*`/`MI-T*`), completar las categorías cortas de la ronda 1 y la regla de ≥ 30 % de preguntas generales. Nuevo `scripts/check_kb.py` (cuotas, longitud, dosis y diagnósticos, preguntas repetidas o casi iguales, fuentes del catálogo) y la sonda en vivo `tests/live/test_live_coverage.py` con `coverage_probe.json` (124 preguntas generales por categoría nueva). La sonda de recuperación acepta MI-N1 para "diabetes en el embarazo, qué debo comer". Sin cambios en `knowledge/`.
- **Base de conocimiento ampliada (B-035, 2026-11-10):** `knowledge/kb/entries.jsonl` pasa de 1.600 a **2.828 registros** con la ampliación que el equipo cargó en la hoja de Google: las 14 categorías de la matriz de cobertura (`CV-N1` a `CV-N7`, `MI-N1` a `MI-N7`) y 400 registros más en categorías originales. Los 1.600 anteriores no cambian. Nuevo `scripts/export_sheet_kb.py`: exporta las dos pestañas descargadas en CSV, con el mismo `id` de `kb_sync` y solo la librería estándar. Hay que reconstruir el índice (`run_build_kb_index.py`). Los registros nuevos están pendientes de validación clínica.
- **Propuesta de ampliación de la base de conocimiento (B-035, 2026-11-08):** `docs/04-datos/matriz-cobertura-base-conocimiento.md` define la cobertura por intención (síntoma, acción inmediata, alimentación, hábitos, medicamentos sin dosis, automonitoreo, rutas, salud mental, mitos) y por población, con una línea base aproximada, 14 categorías nuevas (unos 3.000 registros, 1.500 por dominio), reglas de balance, fuentes oficiales por verificar, un formato con fuente y revisión, y un proceso por fases. La CIE-10 queda solo como lista de control. Sin cambios en `knowledge/` ni en `src/`; espera la decisión del equipo.
- **Pruebas en MareNostrum 5 (2026-11-08):** `scripts/mn5/` prepara el proyecto en el nodo de acceso del BSC (`preparar.sh`: `.venv`, Ollama sin `sudo` en GPFS, modelos, `qwen3-cpu` y `.env`) y abre sesiones con una H100 (`pedir_gpu.sh` → `sesion_gpu.sh`: consola, índice, pruebas, pruebas en vivo o terminal), con Ollama solo en `127.0.0.1` y un puerto al azar que se pasa en `OLLAMA_BASE_URL`. Sin WhatsApp; la web queda pendiente de la autorización del BSC. Guía `docs/08-despliegue/marenostrum5.md`. Sin cambios en `src/`.
- **MN5 con Python propio y `salloc` (2026-11-11):** `preparar.sh` instala con `uv` un CPython 3.12 standalone en GPFS y crea `.venv` con él, en lugar de los módulos de Python de MN5: el `.venv` hecho con el módulo de los nodos GPP fallaba en los de GPU (ACC) con `sqlite3_deserialize`. Rehace un `.venv` hecho con otro Python y verifica que cargue `sqlite3`. `MN5_PYTHON_MODULE` deja de usarse. `pedir_gpu.sh` detecta una reserva de `salloc` y entra en ella con `srun --jobid`, sin volver a la cola.
- **CHANGELOG restaurado (2026-11-08):** el commit `d2a6933` había dejado el archivo en 11 líneas y borró sin querer las entradas anteriores de `[Unreleased]`. Se recuperaron desde `321846f`, con las entradas nuevas arriba.
- **Informe de vacíos para el equipo clínico (HU-15, B-032):** `scripts/report_gaps.py` lista los turnos de salud sin orientación (abstención o cierre de la indagación), agrupados por categoría, con la consulta de búsqueda, la mejor similitud y los registros que el selector descartó. Sin datos personales; lee la base en solo lectura.
- **Selector con temperatura 0 (ADR 0019):** el selector de evidencia usa temperatura 0 por defecto (`OLLAMA_SELECTION_TEMPERATURE`), aunque use el modelo del análisis. Con 0,3, el caso del sangrado en urgencia pasó 3 de 5 veces; con 0, 5 de 5.
- **Corrección, pregunta repetida (HU-13, paso 1.3):** el turno de indagación descarta las preguntas que repiten las de la última respuesta del hilo; si todas las repiten, vuelve a hacer solo la primera, porque la pregunta fija pedía lo que la persona ya había contado.
- **Corrección, abstención ante una pregunta de información:** ya no pide síntomas (`NO_INFORMATION_TEXT`); los demás casos siguen pidiendo detalles.
- **Responder e indagar (HU-13, ADR 0019, paso 1.3):** con `INQUIRY_MODE` y `EVIDENCE_SELECTION_MODE` en `activo`, si la evidencia sirve pero no alcanza, la persona recibe la respuesta verificada y una sola pregunta (`TurnMode.ANSWER_AND_INQUIRE`, `INQUIRY_MAX_QUESTIONS_WITH_ANSWER`). Cuenta como turno de indagación. Sin pregunta verificada, queda solo la respuesta. Guion `docs/08-despliegue/prueba-responder-e-indagar.md`.
- **Orientación después del aviso de urgencia (B-034, paso 1, ADR 0021):** con `URGENT_GUIDANCE_MODE=activo` y el selector activo, tras el aviso de una urgencia inmediata nueva el canal pide `guide`: busca, selecciona y redacta con URGENCIA EN CURSO, sin textos por alarma. Si no hay contenido verificado o falla el modelo, no hay segundo mensaje. Por ahora solo en la consola y apagado por defecto. Guion `docs/08-despliegue/prueba-orientacion-urgencia.md`.
- **Ajuste de la orientación (B-034):** busca y selecciona con una pregunta fija de qué hacer mientras llega; con una urgencia en curso solo sirven frases de acción, y la consola avisa que sigue trabajando.
- **B-034:** si no hay orientación, el registro de la aplicación dice por qué.
- **Fallo de gramática de Ollama:** ante una respuesta vacía o inválida, `complete_json` descarga el modelo antes de reintentar, porque el proceso dañado seguía fallando en cada solicitud hasta reiniciar Ollama.
- **B-034:** la orientación busca solo en registros *Solucionar*, porque los *Indagar* del mismo tema podían ocupar todos los puestos de la búsqueda; el registro indica la mejor similitud.
- **Respuesta en CPU (ADR 0011, 2026-11-02):** `.env.example` usa `qwen3-cpu`, para que mistral no salga de la GPU; en la medición, el turno bajó de 87–106 s a 75–85 s. Se crea con `docs/08-despliegue/qwen3-cpu.Modelfile`.
- **Especificación propuesta de la orientación después del aviso de urgencia (B-034):** ADR 0021 (propuesto) y escenarios en la HU-03. El mensaje fijo sale de inmediato y la orientación verificada llega sola después, sin textos por alarma; solo con el selector activo y con aprobación clínica (P4). Sin cambios de código.
- **Selector y redactor en modo activo (HU-13, paso 1.2, ADR 0019 propuesto):** con `EVIDENCE_SELECTION_MODE=activo`, la respuesta sale de las frases visibles: las de los registros `si` y, con una urgencia en curso, las de `en_parte`. El redactor (`reply_prompt_v5.md`) ordena la respuesta directa, lo aplicable en el momento y la remisión; se verifica contra esas frases, y si falla se muestran literalmente. Sin frases visibles, la alarma o el recordatorio van solos, o la regla indaga, se abstiene o cierra (`mode_without_answer`). Si falla el selector, el turno sigue el flujo anterior. `observar` sigue siendo el valor por defecto: la regla de los avisos es provisional hasta que decida el equipo clínico. Guion `docs/08-despliegue/prueba-selector-activo.md`.
- **Ajuste del redactor (2026-11-02):** `reply_prompt_v5.md` pide usar las frases seleccionadas, porque en el guion usó 1 de 4. Backlog: B-034, propuesta de orientación en el primer aviso de una urgencia.
- `tests/live/test_live_selection.py` pasa al selector los síntomas de cada caso, como ocurre en el flujo real.
- **Selector de evidencia en modo observar (HU-13, paso 1.1, ADR 0019 propuesto):** `application/evidence_selection.py` numera las frases de los registros *Solucionar*, sin preguntas, y un agente (`evidence_selection_prompt_v1.md`, modelo de respuesta) las elige por id con un veredicto. Una frase que continúa la anterior arrastra la anterior del mismo registro. La traza (`SelectionTrace`) registra el veredicto, las frases, los avisos de atención que el refuerzo agregaría y los que quedarían por fuera; se ve en la auditoría web, la consola y `scripts/export_traces.py`. `EVIDENCE_SELECTION_MODE` (`observar` por defecto, o `apagado`) y `EVIDENCE_SELECTION_MAX_SENTENCES`. La respuesta no cambia; si la llamada falla, la persona no lo nota. Guion `docs/08-despliegue/prueba-selector-observar.md`.
- **Ajuste del selector tras la primera prueba en el PC (2026-11-01):** el prompt compara cada registro con el caso y exige más en el veredicto, y `esa`, `ese`, `esas` y `esos` cuentan como marcadores de continuación. Prueba en vivo `tests/live/test_live_selection.py`, con evidencia fija.
- `tests/live/test_live_selection.py` toma el máximo de frases de la política, para respetar `EVIDENCE_SELECTION_MAX_SENTENCES`.
- **Modelo del selector (2026-11-01):** por defecto usa el modelo y la configuración del análisis, porque `qwen3:8b` no rechazaba registros parecidos; `OLLAMA_SELECTION_MODEL` y `OLLAMA_SELECTION_*` permiten indicar otro. El prompt, con una urgencia en curso, elige las acciones generales de esa misma urgencia.
- **Evaluación de registros en el selector (2026-11-01):** antes de elegir, el selector evalúa cada registro frente al caso (`si`, `en_parte`, `no`) y dice qué datos supone; el código descarta las frases de los registros con `no`. `este`, `esta`, `estos` y `estas` son marcadores de continuación. La traza guarda la evaluación y la causa de los fallos.
- **Especificación propuesta del selector de evidencia y el redactor supervisor (B-031):** HU-13 y ADR 0019 (propuesto), con cinco puntos por decidir: avisos de atención que el selector deja por fuera, veredicto después de la regla de indagación, combinaciones con otros modos y alarmas, citas y verificación, y frases que dependen de la anterior. Backlog: B-031 a B-033. Sin cambios de código.
- **Ajustes del modo activo (HU-11, ADR 0017, 2026-10-31):**
  - prompt de análisis v8 con `asks_information`: las preguntas de información no se indagan; se responden con evidencia o reciben la abstención y, si ya se pidió detalle, el cierre;
  - responder exige un registro *Solucionar* (`has_answer`), y al responder o acompañar una urgencia se ofrecen solo esos registros y se quitan las preguntas; los registros *Indagar* solo guían la indagación;
  - un pedido directo nunca se indaga;
  - la métrica cuenta como resuelta una indagación que termina en evidencia o en alarma.
- **Indagación en modo activo (HU-11, fase 3, ADR 0017):** con `INQUIRY_MODE=activo`, la regla decide el turno:
  - responder con evidencia;
  - indagar con 1 o 2 preguntas del agente (`inquiry_prompt_v1.md`), orientadas por los candidatos, que no son evidencia, y verificadas por `verify_inquiry`: solo preguntas cortas con los números que dijo la persona y cortesía, como máximo `INQUIRY_MAX_SENTENCES` (3), y una pregunta fija si no queda ninguna;
  - abstenerse;
  - cerrar con el mensaje honesto (`CLOSING_TEXT`, sin LLM).
- **Acompañamiento de una urgencia ya avisada (B-030, ADR 0018):** tras recordar una urgencia inmediata no se indaga. La respuesta recibe el contexto URGENCIA EN CURSO, se quitan las preguntas (también del texto literal) y, sin evidencia, va solo el recordatorio. Queda en `trace.urgent_accompaniment` y se ve en la auditoría, la consola y la exportación.
- Prueba en vivo `tests/live/test_live_inquiry.py` (métricas de la HU-11 y urgencia sin preguntas) y guion `docs/08-despliegue/prueba-indagacion-activo.md`.
- **Especificación de la fase 3 de la HU-11 (modo activo) y de B-030 (acompañamiento de una urgencia ya avisada):** escenarios en la HU-11 y la HU-03, actualizaciones del ADR 0017 y del ADR 0018, y backlog y trazabilidad.
- **Uso del modelo por etapa en la traza:** cada llamada a Ollama guarda los tokens y los segundos de lectura del prompt y de generación (`trace.model_usage`). Se ven en la auditoría web ("Uso del modelo"), en la consola (`[uso del modelo: …]`) y en la exportación de trazas, para saber si la lentitud del análisis viene de leer el prompt o de generar. El puerto `LanguageModel` agrega `last_usage()`.
- La exportación de trazas (`scripts/export_traces.py`) incluye los tiempos por etapa y si el mensaje trata de salud.
- **Registro de la causa de los fallos del modelo:** `StageTimer` marca el `LanguageModelError` con la etapa (análisis, RAG o respuesta). La web (antes de responder 502) y el canal WhatsApp escriben en la terminal la etapa y la causa técnica, sin el texto de la persona. Se agregó a `operacion.md` una guía para diagnosticar el 502.
- **`scripts/export_traces.py`:** exporta a Markdown los hilos guardados en SQLite con la traza de cada respuesta (alcance, búsqueda, evidencia, respaldo, recordatorios, alertas e indagación), para revisar guiones y calibrar sin copiar y pegar desde la auditoría. Abre la base en solo lectura; filtros `--since`, `--last` y `--thread`.
- **Indagación guiada en modo observar (HU-11, fase 2, ADR 0017):** `application/inquiry_policy.py` aplica la regla determinista (responder, indagar, abstenerse o cerrar) con las señales de la búsqueda (s1, margen, coincidencia de categoría, avance) y el estado de la última respuesta del hilo. En modo `observar` (por defecto) la decisión se guarda en `trace.inquiry` y se muestra en la auditoría web y en la consola, sin cambiar la respuesta. `activo` llega en la fase 3; mientras tanto se observa, con un aviso al arrancar. El buscador devuelve `candidates` sobre el piso de indagación, que nunca son evidencia. Hay umbrales nuevos en `evidence_policy.json` v1.4.0 y en `.env` (`INQUIRY_MODE`, `INQUIRY_*`).
- Guion `docs/08-despliegue/prueba-indagacion-observar.md`.
- Guion de verificación `docs/08-despliegue/prueba-pertinencia-respuesta.md` (B-028).
- **Especificación aprobada de la pertinencia de la respuesta (B-028):** criterios en HU-02 y actualización del ADR 0010. El prompt de respuesta v4 citará solo lo que aplica al caso, con un número variable de frases, y el texto literal mostrará solo las frases pertinentes del registro, siempre con los avisos de atención.
- **Especificación aprobada de la HU-11 (B-026, ADR 0017 aceptado):** registros *Indagar* como insumo opcional, candidatos sobre el piso de indagación que nunca son evidencia, mensaje ajeno sin indagación, texto propuesto del cierre honesto y puntos decididos (umbrales a calibrar en modo `observar`, metas, orden B-028 → `observar` → `activo`).
- **Especificación aprobada del alcance del mensaje actual (HU-07, ADR 0009):** el prompt de análisis v7 agregará `about_health`, para que los síntomas acumulados del hilo no dejen en alcance un mensaje ajeno (hallazgo del guion de B-027).
- Backlog: B-028 (pertinencia) y B-029 (HU-12, ampliación anclada con conocimiento propio del agente; idea registrada, fuera de la HU-11).
- **Especificación propuesta de alarmas ya avisadas (B-027):** criterios en HU-03/HU-04 y ADR 0018 (propuesto). Una regla que el filtro 2 vuelve a encontrar en el mismo hilo se recuerda con un texto corto y el turno sigue, en lugar de repetir el mensaje fijo completo. La HU-11 se ajusta: no se indaga con una alarma **nueva**.
- **Especificación propuesta de la indagación guiada por la evidencia (B-026):** HU-11 y ADR 0017 (propuesto). Regla determinista con las señales del RAG para responder, indagar o cerrar; preguntas del agente sin evidencia, verificadas para que no tengan afirmaciones de salud; modo `observar` antes de activar.
- **Búsqueda ampliada a los dos dominios (B-025, HU-02, ADR 0008):** si la búsqueda en el dominio del análisis no encuentra evidencia suficiente, se repite una vez en los dos dominios con el mismo umbral. La traza lo marca (`domain_fallback`) y se ve en la auditoría web y en la depuración de la consola. `HybridRetriever` reutiliza el embedding de la misma consulta.
- Guion de verificación `docs/08-despliegue/prueba-alcance-y-respaldo.md`.
- **Especificación propuesta de la auditoría multicanal (B-024):** HU-10 (chats por persona de todos los canales, carga por partes, colores por hilo, solo lectura para WhatsApp y Telegram, consola y web continuables en la interfaz) y ADR 0016. Aprobados el 2026-10-18.
- **HU-10, fase 2 (dominio, aplicación y SQLite):**
  - Canal `historico`, canales de solo lectura y regla `chat_lock` (`domain/user.py`).
  - Esquema SQLite v2 con migración automática (`users.live_session_at`).
  - `UserConversations`, que concentra la regla de inactividad y la creación del servicio por usuario (WhatsApp ahora la usa).
  - `DirectChat` y `ConsoleChatSession` para chats de consola y web.
  - Puerto `ChatAudit` + `SqliteChatAudit`: lista de chats, páginas por *keyset*, alertas por turno y mensajes en proceso.
  - `ThreadRepository.all_alerts`.
  - Importación única del histórico JSON (`run_import_history.py`), idempotente.
  - Configuración común `PersistenceSettings` (`DATABASE_PATH`, `THREAD_IDLE_TIMEOUT_HOURS`).
  - La consola y la web todavía no usan estos componentes (fases 3 a 5).
- **HU-10, fases 3 y 4 (consola y API web sobre SQLite):**
  - **Consola** (`bootstrap/console.py`): cada arranque crea un chat en SQLite, muestra su identificador y lo bloquea para la web mientras está abierta. Al salir cierra el hilo y lo libera. `ConsoleChat` recibe la sesión por un `Protocol`.
  - **API web nueva:** lista de chats con filtro por canal, chat nuevo, páginas por `before`/`after`, mensajes en proceso, envío con 403 en chats de solo lectura y 409 si ya hay un turno en curso, y liberación de chats de consola.
  - El contrato JSON pasa a `serializers.py`.
  - Variables `WEB_PAGE_SIZE` y `WEB_POLL_SECONDS`.
- **HU-10, fase 5 (interfaz gráfica):** tres columnas (chats, conversación, auditoría).
  - Filtros por canal y chats de solo lectura con candado.
  - Mensajes de cada hilo con su color y separadores donde cambia el hilo.
  - Carga hacia arriba por páginas conservando la posición.
  - Actualización automática con "procesando…" y "mensajes nuevos".
  - Composer bloqueado con el motivo y botón "Liberar".
  - Mensajes fuera de alcance mostrados como no guardados.
  - Respuesta seleccionada resaltada; chat abierto recordado en el navegador; diseño para pantallas angostas.
- **Especificación propuesta del canal WhatsApp (B-010):** HU-09 (atención por WhatsApp con historial por persona), ADR 0014 (WhatsApp Cloud API con webhook firmado, cola de un trabajador y ngrok) y ADR 0015 (SQLite con usuarios, identidad seudonimizada con HMAC e hilos acotados por usuario, sin cambiar el agente). Aprobados por el equipo el 2026-10-17.
- **Persistencia SQLite por usuario (HU-09, fase 2, ADR 0015):** entidades `User`, `Channel` y la regla `is_idle` (`domain/user.py`); puertos `UserDirectory`, `UserThreadStore` y `ChannelLog`; adaptadores `SqliteDatabase` (esquema versionado, transacciones, WAL), `SqliteThreadRepository` acotado a un usuario, `SqliteUserThreadStore`, `SqliteUserDirectory` y `SqliteChannelLog`. Sin dependencias nuevas (`sqlite3` de la biblioteca estándar). Aún no la usa ningún canal: la consola y la web siguen con JSON.
- **Canal WhatsApp (HU-09, fase 3, ADR 0014):** `python run_whatsapp.py` (`bootstrap/whatsapp.py`).
  - Webhook FastAPI con verificación de Meta, firma `X-Hub-Signature-256` obligatoria, 200 inmediato y `/health`.
  - Cola de un trabajador (`MessageDispatcher`) que procesa en orden de llegada.
  - Caso de uso `HandleIncomingMessage`: usuario por HMAC del número, deduplicación, acuse de lectura con "escribiendo…", cierre del hilo inactivo, servicio acotado al usuario, aviso de espera, respuestas largas en varias partes y registro sin texto.
  - Envío con `WhatsAppCloudSender` (Graph API, biblioteca estándar).
  - Nuevos `IncomingMessage`, el puerto `MessageSender`/`DelayedActions` y `ChannelDeliveryError`.
  - Sin dependencias nuevas.
- Variables `.env` (secciones 9 y 10): `WHATSAPP_APP_SECRET`, `WHATSAPP_API_VERSION`, `WHATSAPP_HOST`, `WHATSAPP_PORT`, `WHATSAPP_SEND_TIMEOUT_SECONDS`, `WHATSAPP_WAIT_NOTICE_SECONDS`, `WHATSAPP_MAX_PENDING`, `USER_ID_HASH_SECRET`, `DATABASE_PATH`, `THREAD_IDLE_TIMEOUT_HOURS`. El servidor solo escucha en loopback; ngrok publica la URL.
- Guía paso a paso de Meta Developers, ngrok y el webhook en `instalacion.md`, incluida la suscripción de la cuenta de WhatsApp Business a la app (`subscribed_apps`), sin la cual los mensajes reales no llegan.
- **HU-09 verificada en el PC de pruebas (2026-10-18)** con el número de prueba de Meta y dos teléfonos. ADR 0014 actualizado con el posible cobro de los mensajes de servicio desde octubre de 2026 (pendiente de confirmar en la facturación de Meta).
- `ConversationService` acepta `active_thread_id` (opcional) para retomar el hilo abierto de un usuario; sin él, se comporta exactamente igual que antes.
- Pruebas: contrato común de `ThreadRepository` (JSON y SQLite, `test_thread_repository_contract.py`), aislamiento entre usuarios, un hilo abierto por usuario, deduplicación y dos personas conversando de forma intercalada con el mismo contexto que en la consola.

### Removed
- `static/index.html`, `static/app.js` y `static/styles.css`: reemplazados por `ciudadano.*`, `equipo.*` y `base.css` (ADR 0022, 2026-11-15).
- **Reversión de `main` al estado de la HU-10 (`91fe43a`), 2026-10-26:** sale la migración a la base RAG v2 que se había fusionado a `main` (fase 1, MIG-01 a MIG-04: alcance de respuestas a contrapreguntas, registro del fuera de alcance, abstención que pregunta y verificador sin excepción de remisión; fase 2, MIG-05 a MIG-08: modelo v2, `scripts/convert_rag_xlsx.py`, `scripts/evaluate_kb_v2.py`, ADR 0017). Motivo: con la migración el asistente funcionaba peor y la [revisión de la base v2](docs/00-gestion/anexos/revision-base-rag2.md) mostró que es un guion de conversación por cuadro y no una base de conocimiento. El historial y las ramas `feat/migracion-rag2-*` se conservan. Se mantienen el [plan de migración](docs/00-gestion/plan-migracion-rag2.md) (en pausa) y el `.gitignore` de la migración (archivos auxiliares de SQLite y de la base v2).
- Rutas web `POST /api/messages`, `POST /api/session/end`, `GET /api/threads` y `GET /api/threads/{id}`, reemplazadas por `/api/chats…` (HU-10). La consola ya no guarda en `data/threads` (JSON).

### Changed
- **Firmas del Project Charter (2026-12-01):** está firmado por Miguel Meñaca (líder del proyecto) y el equipo de desarrollo, con los criterios de éxito acordados. Falta la firma del docente orientador. El líder figura en la identificación.
- **Renumeración de identificadores duplicados (2026-11-28):** las ramas de Juan y de Santiago usaban los mismos números para cosas distintas. El escalamiento al profesional pasa a **HU-19**, **ADR 0024** (antes 0022), **ADR 0025** (antes 0023), **B-043** (antes B-037) y **R-15** (antes R-14); la vista ciudadana conserva HU-16, ADR 0022, B-037 y R-14 se queda con el acceso a la atención. Se actualizaron docstrings, comentarios, `.env.example`, AGENTS.md y los documentos; no cambia el comportamiento.
- **Documentación para la entrega final (2026-11-28):** reglas RN-06 a RN-08 en la especificación, términos nuevos en el glosario (vista ciudadana, consentimiento, caso escalado, contacto directo, dirección temporal…), modelo de datos con los esquemas v3 a v6 y BPMN del escalamiento (`docs/03-procesos/bpmn/escalamiento-profesional.bpmn`).
- **La interfaz web del equipo pasa a `/equipo` (ADR 0022, 2026-11-15):** rediseñada sobre un sistema de diseño común (`static/base.css`), con un panel a la vez en pantallas angostas y la procedencia de cada registro en la traza. `create_app` recibe `WebServices` y `Knowledge`. `users.consent_at` se empieza a guardar (la columna ya existía).
- **Auditoría 2, C01 y C02:** el cliente HTTP de Ollama pasa a `adapters/outbound/shared/ollama_http.py` (con `DEFAULT_KEEP_ALIVE`), para que el adaptador de embeddings no importe al del LLM. Se parten las funciones de más de 25 líneas: el registro de rutas de la web y de `/medico` por grupos, `analysis_schema` (los campos obligatorios salen de las propiedades), `apply_policy_overrides` (recorre los campos; una prueba comprueba que se llaman como los de la política) y `load_conversation_settings` (los modos en `_load_modes`). Sin cambios de comportamiento.
- **`INQUIRY_MODE=activo` por defecto (HU-11):** la regla de indagación decide el turno. `observar` y `apagado` siguen disponibles en `.env`.
- **Prompt de análisis v7:** agrega `about_health` (si el mensaje nuevo, por sí mismo, trata de salud) y `wants_guidance` (pedido directo de orientación). En `effective_scope`, si `about_health` es falso y el análisis no deja el mensaje en alcance, se respeta su decisión: un mensaje ajeno en un hilo con síntomas ya no queda en alcance por los síntomas repetidos del hilo ni por una pregunta pendiente (HU-07, ADR 0009; hallazgo del guion de B-027). Dos pruebas en vivo nuevas de alcance.
- **Texto literal con las frases pertinentes (B-028, HU-02, ADR 0010):** cuando la redacción no pasa la verificación, del registro principal se muestran solo las frases que comparten raíces con la consulta (`search_query` y el mensaje) y, siempre, las que tienen un aviso de atención (urgencias, inmediato, 123, acudir, personal de salud). Si ninguna comparte, el registro completo, como antes. Umbral `literal_min_overlap` en `evidence_policy.json` v1.3.0 y en `.env` (`GROUNDING_LITERAL_MIN_OVERLAP`). La traza (`grounding.literal_shown` / `literal_total`), la auditoría web y la consola muestran cuántas frases se mostraron.
- **Prompt de respuesta v4 (B-028):** antes de redactar, el agente elige solo los registros y las frases que aplican al caso; el número de frases depende de lo que aporta (una sola es válida). `test_live_grounding.py` reporta las citas y las frases del literal, y suma una pregunta de alimentación y presión.
- **Alarmas ya avisadas (B-027, HU-03/HU-04, ADR 0018):** si el filtro 2 vuelve a encontrar en el mismo hilo una regla con alerta ya registrada, porque el análisis acumula los síntomas del hilo, ya no se repite el mensaje fijo completo ni se registra otra alerta. Se antepone un recordatorio corto según la gravedad (`REMINDER_MESSAGES`) y el turno sigue normal. El filtro 1 y las reglas nuevas alarman completo como antes. La traza guarda `reminded_rules`, que se ven en la auditoría web y en la consola.
- **HU-10 aceptada** tras su verificación en el PC de pruebas (2026-10-26).
- **Alcance (B-025, HU-07, ADR 0009):** una respuesta a una pregunta del asistente ("sí, desde ayer") nunca se descarta, aunque el análisis la marque fuera de alcance, si continúa el hilo (respaldo determinista en `effective_scope`). El mensaje fijo de alcance termina invitando a seguir y sigue sin registrarse.
- **Abstención (B-025, HU-02, ADR 0010):** el mensaje fijo termina pidiendo más detalles. El RAG no disponible tiene su propio mensaje (`UNAVAILABLE_TEXT`), que no los pide.
- **Respaldo (B-025, ADR 0010):** las frases de remisión ("acude a urgencias o llama al 123") ya no se eximen de la verificación; se quitan `REFERRAL_WORDS` y `SAFE_NUMBERS`.
- `bootstrap/main.py`: `build_conversation` arma los puertos y la configuración del agente; `build_service` la usa y la consola y la web no cambian. `load_web_settings` reutiliza la validación de host local y puerto.
- `.env.example`: la sección "Canales y persistencia (fases siguientes)" se reemplaza por "Canal WhatsApp" y "Persistencia por usuario"; `DATABASE_URL` pasa a ser `DATABASE_PATH`.
- **Prompt de análisis v6:** un mensaje que reporta un síntoma o malestar de origen incierto siempre está en alcance (caso real: "dolor muy fuerte en el brazo por que me asustó una gallina"); "fuera_de_alcance" queda solo para mensajes ajenos sin síntomas. La regla determinista de alcance ya no exige un dominio para respetar los síntomas reportados (ADR 0009, actualización). Casos nuevos en `tests/live/scope_cases.json`.

### Fixed
- **Pendientes y datos de la documentación (2026-12-01):** se completaron con evidencia 55 verificaciones de la bitácora y los «TODO» ya resueltos; los demás indican qué falta. Se corrigieron la cifra de enfermedad isquémica del Charter y el número de categorías de la base (47).
- **Entidades aliadas del Project Charter (2026-11-30):** se quitó un nombre que venía de la plantilla de la presentación original y figuraba por error como entidad aliada. Las entidades aliadas son la Fundación Soy Mujer en la Ciencia y la Dirección Territorial de Salud de Caldas.
- **Bitácora de IA:** tres filas del 2026-11-23 tenían 4 columnas en vez de 8; se completaron con el formato de la tabla.
- **Rechazar el consentimiento no retiraba la autorización para informes (ADR 0023):** la persona seguía contando en el informe agregado. Ahora el rechazo la retira y la exportación excluye a quien rechazó.
- **Informe agregado de acceso (ADR 0023):** usa el mes de cada mensaje y no el del hilo; lista siempre todos los indicadores ("<5" incluye el cero); suprime un dato compartido por casi todo el mes. Se corrigió la documentación, que afirmaba que el redondeo escondía a una persona entre dos exportaciones: no es cierto en el borde del redondeo.
- **Minimización (ADR 0022):** un teléfono seguido del punto final de la frase no se reemplazaba.
- **Casos del profesional (HU-19):** un turno de la persona ya no puede revertir una decisión del profesional (estado o borrador) ni el profesional las brechas o el vencimiento del caso; cada lado escribe solo sus campos.
- **Alcance con un análisis contradictorio (HU-07, ADR 0009):** si el análisis dice que el mensaje no trata de salud pero lo deja "en_alcance" (el partido en un hilo con fiebre, en vivo el 2026-10-28), el mensaje se trata como conversacional, sin RAG ni indagación. El prompt v7 además exige que, con `about_health` false, `scope` nunca sea "en_alcance". Excepción: un mensaje que abre un tema nuevo con su propio síntoma (el mixto "¿quién ganó el partido? ah, y tengo la presión alta") queda en alcance, y el v7 aclara que un mensaje mixto es `about_health` true.
- **Fallos intermitentes de Ollama:** si la respuesta llega vacía o con un JSON inválido (en el log de Ollama, `Unexpected empty grammar stack after accepting piece: <SPECIAL_30>`, cuando llama.cpp aborta la salida restringida de mistral-small3.1), `OllamaLanguageModel.complete_json` reintenta una vez y lo registra. No reintenta tiempos de espera ni cortes por límite.
- **Web sin caché:** la página, `app.js` y `styles.css` se sirven con `Cache-Control: no-cache`, para que el navegador no siga usando una versión anterior después de actualizar la rama.
- **Web: turnos que no se guardan (HU-10):** un saludo sin hilo activo desaparecía sin aviso, y los mensajes fuera de alcance se dibujaban siempre al final del chat. Ahora los dos se muestran en gris, con su etiqueta y en el lugar donde ocurrieron.
- **Indagación (HU-11):** la regla ya no se evalúa cuando el mensaje no trata de salud (`about_health` falso, p. ej., "gracias" en un hilo). `about_health` queda en la traza, en la auditoría web y en la exportación.
- **Prompt de análisis v7:** dar los detalles que pidió el asistente es "continuar", aunque el hilo tuviera dominio "ninguno" ("tengo un ardor raro" → "es en el pecho, después de comer" abría un hilo nuevo y reiniciaba la indagación). Prueba en vivo nueva.
- **Contexto del análisis:** 6144 tokens por defecto (se probó 8192: el mismo reparto CPU/GPU con más memoria) (con 4096, Ollama cortaba el JSON en los hilos largos y la web respondía 502). Si Ollama corta por límite (`done_reason` "length"), el error lo dice. ADR 0011 actualizado.
- **Texto literal (B-025, ADR 0010):** cuando la redacción falla, el literal sale del registro de mayor similitud y no del primero que citó el agente (caso real: acidez → registro de preeclampsia).
- Interfaz web (revisión de la rama `feat/interfaz-web-auditoria`): formato de `ruff` (la CI fallaba en los 4 commits, así que mypy y pytest no corrían); tildes dañadas por doble codificación en 5 archivos Python (p. ej., el título "demostración y auditoría" y el error "El mensaje no puede estar vacío"); `trace_to_dict` dividida según el estándar de funciones cortas; `use_utf8_streams` pasa a ser pública (antes se importaba una función privada).

### Added
- `WEB_HOST` y `WEB_PORT` en `.env` (sección 8); la configuración rechaza cualquier host que no sea local, porque la interfaz muestra datos de salud sin autenticación.
- `tests/unit/test_text_encoding.py`: detecta tildes dañadas por doble codificación en `src`, `tests`, `scripts`, `docs` y `knowledge`.

### Fixed
- El punto de entrada `run_web.py` agrega `src/` al `sys.path`, igual que `run_console.py`, para permitir ejecutar el proyecto sin instalarlo como paquete.

### Added
- **HU-08 / B-023:** interfaz web local con FastAPI para conversar con el agente, inspeccionar las trazas y evidencias completas por respuesta y consultar hilos guardados en modo de solo lectura. `python run_web.py` sirve en `127.0.0.1:8000`; se agregan FastAPI/Uvicorn y el ADR 0013.
- La interfaz indica cuándo el agente está procesando un mensaje y mantiene los paneles de auditoría e hilos visibles mientras el historial del chat se desplaza dentro de su área.
- Enter envía el mensaje desde el campo de chat; Shift+Enter conserva el salto de línea.

### Changed
- **ADR 0011 aceptado:** se midió la combinación elegida (análisis `mistral-small3.1:24b` + respuesta `qwen3:8b`): alcance 9/9, filtro 2 16/18, turno p50 de 46,5 s. Se prioriza la seguridad; la meta de 15 s queda como trabajo futuro. B-022 cerrado.

### Changed
- **Decisión de modelos (ADR 0011, 2026-10-12):** análisis `mistral-small3.1:24b`, respuesta `qwen3:8b` sin razonamiento (`.env.example`). Ronda 3 del benchmark registrada; falta medir la latencia de esa combinación exacta.
- **Umbral del RAG de 0,55 a 0,50** por decisión del equipo (`evidence_policy.json` v1.2.0).
- **Configuración en `.env`, ordenada por secciones:** cada etapa define su modelo, temperatura, contexto, tiempo de espera, razonamiento y límite de tokens (`OLLAMA_ANALYSIS_*` / `OLLAMA_REPLY_*`, con respaldo en las generales); los umbrales del RAG y de la verificación (`RAG_MIN_SIMILARITY`, `RAG_TOP_K`, `RAG_CANDIDATE_K`, `GROUNDING_*`) reemplazan a los del archivo de política. La consola muestra el umbral efectivo al arrancar. Convención registrada en AGENTS.md §3 y en `estandares-codigo.md`.

### Added
- **Códigos cerrados de signos (B-015, ADR 0012 aceptado provisionalmente para la demostración):** catálogo v0.5.0 con `code` y `examples` por regla; el análisis marca `reported_signs` (lista cerrada por `enum`, prompt de análisis v5) y el filtro 2 los cruza de forma exacta con las reglas, además de revisar los síntomas en texto. Alertas con el origen `agente_codigo`, traza `reported_signs` y línea `[signos marcados: …]`. Pendiente de ratificación del equipo y de aprobación clínica de los códigos y ejemplos.
- `OLLAMA_ANALYSIS_THINK` / `OLLAMA_REPLY_THINK`: razonamiento por etapa (respaldo en `OLLAMA_THINK`).

### Changed
- `scripts/benchmark_models.py` evalúa el filtro 2 por texto y por código, dice la vía de cada acierto y agrega la columna "Filtro 2 por código"; las pruebas en vivo usan el esquema con los códigos del catálogo.

### Changed
- Catálogo de alarmas **v0.4.0** (PROVISIONAL, implementado para la demostración por decisión de Nicolas y pendiente de aprobación clínica): se amplían los patrones de RN-MI-02/03/10/12/13/14 y RN-CV-03/06 para reconocer descripciones correctas que no activaban su regla (p. ej., "vómito de todo lo que come", "fiebre en bebé de 10 días", "soy hipertenso"). No cambian signos, severidades ni mensajes. Frases de referencia nuevas (positivas y negativas) en `alarm_phrases.json`.
- `scripts/benchmark_models.py` mide el filtro 2 por sí solo sobre las 18 frases coloquiales (mismo conjunto en todas las rondas) y marca las que también capta el filtro 1.
- HU-02 (respuesta verificada) y HU-07 (alcance) verificadas en el PC de pruebas y marcadas como ✅; B-008, B-018 y B-020 cerrados. Siguen abiertos B-021, B-022 (elección del modelo, ADR 0011) y B-015 (ADR 0012).

### Added
- `docs/00-gestion/pendientes-aprobacion.md`: lista única de lo que debe aprobar el equipo (catálogo v0.4.0, códigos de B-015, ADR 0012, frases coloquiales, preguntas clínicas, modelo y vacíos de la base), enlazada desde el README.
- ADR 0012 (Propuesto): signos reportados como códigos cerrados del catálogo (B-015), en paralelo con el texto libre. Pendiente de la decisión del equipo.

### Fixed
- Precalentamiento con las mismas opciones (`num_ctx`, `num_predict`) que las consultas: antes Ollama volvía a cargar el modelo en el primer turno (análisis de 37 s y RAG de 7,7 s en el guion del 2026-10-12).
- Marcadores del prompt copiados por el modelo ("[N] días", "[lo que describió la persona]"): `analysis_prompt_v4` los prohíbe; se quitan del resumen y de la consulta de búsqueda, y los síntomas que los traen quedan marcados en `unstated_symptoms`.

### Changed
- `scripts/benchmark_models.py` mide el filtro 2 con frases coloquiales que el filtro 1 no capta (`tests/live/colloquial_alarm_phrases.json`, PROVISIONAL) e imprime las frases descartadas de las respuestas con texto literal; la prueba en vivo del respaldo también las imprime.
- ADR 0011 con los resultados de la ronda 1 de la comparación de modelos; preguntas 3 y 4 en la solicitud de validación clínica.

### Added
- Latencia (B-022, ADR 0011 propuesto): precalentamiento de los modelos de análisis, respuesta y embeddings al arrancar; límite de tokens por etapa (`OLLAMA_ANALYSIS_NUM_PREDICT`=600, `OLLAMA_REPLY_NUM_PREDICT`=500); `OLLAMA_THINK` opcional.
- `scripts/benchmark_models.py`: compara combinaciones de modelos (alcance, filtro 2, respaldo y tiempos p50/p90) y guarda el informe en `data/benchmarks/`. Los casos de alcance pasan a `tests/live/scope_cases.json`, compartido con `test_live_scope.py`.

### Changed
- `OLLAMA_EMBED_NUM_GPU` vale `0` por defecto (embedder en CPU); `auto` deja decidir a Ollama.

### Added
- Análisis v3 (`analysis_prompt_v3`): nunca agregar datos que la persona no escribió; ejemplos con marcadores [N] en lugar de datos copiables; sin arrastre de síntomas a un hilo nuevo; campo `search_query` (consulta de salud reformulada sin el contexto ajeno) que pasa a ser la consulta de búsqueda (B-021).
- Marca de datos no dichos: `domain/grounding.py::unstated_details` registra en la traza (`unstated_symptoms`) los síntomas con números que la persona no escribió, con la línea `[⚠️ datos que la persona no escribió: …]`; la consulta usada queda en la traza (`search_query`) y en la línea `[búsqueda: …]`.
- Pruebas en vivo `tests/live/test_live_analysis.py` (incidentes de "34 semanas" y del arrastre, búsqueda antes vs. ahora) y sonda con métricas top-1 y "útil con el umbral real".

### Fixed
- Corrección de documentación: la sonda ya exigía la categoría esperada en el top-3; el problema de ACV y TVP es de orden y de umbral, no de categoría ausente (B-021).

### Added
- Respuesta verificada (ADR 0010, B-018): el LLM redacta frase por frase (`reply_prompt_v3`, `sentences: [{text, evidence_id}]`) y `domain/grounding.py` comprueba de forma determinista que cada frase citada esté respaldada por su registro (palabras con contenido ≥ `min_support` y todos los números). Si una frase no lo está, se muestra el texto literal del registro. Las frases sin cita solo se conservan si son preguntas cortas, cortesía o "no puedo ayudar con…".
- Traza `grounding` (frases mostradas, total, texto literal y frases descartadas) y línea de depuración `[respaldo: …]`.
- Prueba en vivo `tests/live/test_live_grounding.py`: arma el asistente completo con los modelos reales y comprueba que no reaparecen los consejos inventados del guion.

### Changed
- Sin evidencia suficiente (insuficiente o RAG no disponible) ya no se llama al LLM de respuesta: se muestra un mensaje fijo de abstención; con alarma prioritaria, solo su mensaje fijo.
- `knowledge/evidence_policy.json` v1.1.0: `min_support`, `max_free_sentences` y `max_free_words`.
- `bootstrap/main.py`: `build_service` pasa a ser público (lo usan las pruebas en vivo).

### Fixed
- Filtro 2: cada síntoma reportado se revisa por separado. Antes se unían en un solo texto, y "acidez en el embarazo" + "fiebre en el bebé" activaba RN-MI-07 (fiebre en el embarazo) con el mensaje para gestantes.
- Una urgencia detectada por el filtro 1 queda en el hilo activo solo si es del mismo dominio; si no, se abre un hilo con el dominio de la regla (antes un ACV quedaba en el hilo materno de la fiebre de un bebé).
- Los saludos y agradecimientos nunca abren un hilo: con hilo activo quedan en él sin cambiar su dominio ni su resumen, y sin hilo no se registran (línea de depuración `[sin hilo: mensaje conversacional · no se registra]`).

### Added
- Guion de verificación manual de HU-02/HU-07 actualizado en `docs/08-despliegue/instalacion.md` (abstención con una pregunta dentro del dominio, traza en el JSON del hilo, RAG no disponible y medición de latencia); B-021 en el backlog.
- HU-07: control de alcance por intención. El análisis devuelve `scope` (`en_alcance` / `conversacional` / `fuera_de_alcance`) y `scope_reason`. Los mensajes completamente ajenos reciben un mensaje fijo, sin RAG ni llamada de respuesta, y no se registran. Los saludos se responden sin RAG. Los temas mencionados como contexto no descartan el mensaje; los síntomas de nuestros dominios y las alarmas siempre tienen prioridad. Prompts `analysis_prompt_v2` y `reply_prompt_v2`, ADR 0009 y riesgo R-11.
- Latencia: `OLLAMA_KEEP_ALIVE` (30m) en todas las solicitudes y `OLLAMA_EMBED_NUM_GPU` (embedder en CPU); guía de diagnóstico en `docs/08-despliegue/operacion.md`.
- Pruebas en vivo de alcance (`tests/live/test_live_scope.py`).
- HU-02: orientación con evidencia (RAG). Base de 1.600 registros versionada en `knowledge/kb/entries.jsonl` (exportada del piloto con `scripts/export_pilot_kb.py`), índice propio con numpy (`run_build_kb_index.py`) y buscador híbrido (coseno + BM25 + RRF + umbral de `knowledge/evidence_policy.json`).
- Separación del agente en **dos llamadas**: análisis sin evidencia (hilo, resumen y síntomas → filtro 2) y respuesta con evidencia (`reply` + `evidence_ids` restringidos a las etiquetas ofrecidas). Prompts `analysis_prompt_v1` y `reply_prompt_v1`.
- Traza por respuesta (`trace`: síntomas, evidencia, citas, estado de la búsqueda, tiempos) y nuevas líneas de depuración `[evidencia …]` y `[tiempos …]`.
- Modelos por etapa (`OLLAMA_ANALYSIS_MODEL`, `OLLAMA_REPLY_MODEL`), cliente HTTP compartido de Ollama y embeddings (`/api/embed`) con división de lotes ante timeouts.
- Pruebas en vivo (`tests/live/`, `pytest -m live`): sonda de recuperación de 16 casos y no contaminación del análisis. ADR 0008, riesgo R-10, B-018 y B-019.
- HU-03/HU-04: alarmas deterministas con **doble filtro**. Las reglas revisan el mensaje del usuario (si hay urgencia inmediata no se consulta al LLM) y los `reported_symptoms` del agente. Mensajes fijos de urgencia o de consulta prioritaria, red de seguridad si falla el LLM, y alertas registradas en el hilo con su origen (`usuario`/`agente`).
- Catálogo PROVISIONAL de 20 reglas (`knowledge/alarm_rules.json`) validado al arrancar (`ALARM_RULES_FILE`), y frases de referencia (`tests/conversational/alarm_phrases.json`).
- Prompt v3 (`reported_symptoms`), ADR 0007, primer BPMN (`gestion-alerta.bpmn`), flujo de gestión de alerta, solicitud de validación clínica, riesgo R-09, entidad ALERT en el modelo y el diccionario de datos, y B-015/B-016 en el backlog.
- CI en GitHub Actions (`.github/workflows/ci.yml`): ruff, ruff format, mypy (`src` + `tests`) y pytest en cada push y PR.
- Auditoría de lineamientos (`docs/06-calidad/auditoria-lineamientos.md`) con su checklist y la primera ejecución; comando `/auditar-lineamientos`.
- Registro del sprint 1 (`docs/00-gestion/sprints/sprint-01.md`) con la sección de retro para el equipo.
- B-014 (foco actual del hilo) registrado en el backlog como diferido.
- HU-06: hilos conversacionales. El agente responde en JSON (`thread_action`, `domain`, `summary`, `reply`), decide si el mensaje continúa el hilo o abre uno nuevo y mantiene un resumen. Cada mensaje guarda su `thread_id`.
- Contexto acotado por turno: JSON del hilo actual + últimos `THREAD_CONTEXT_MESSAGES` mensajes.
- Persistencia de hilos en `data/threads/<id>.json` (`JsonFileThreadRepository`) y línea de depuración `[hilo …]` en la consola (`SHOW_THREAD_DEBUG`).
- Prompt de sistema v2, ADR 0006 y riesgo R-08; modelo y diccionario de datos completos para THREAD y MESSAGE.
- HU-00: chat libre por consola con Ollama local (`python run_console.py`). Incluye historial en memoria, prompt de sistema v1, verificación del modelo al arrancar y mensajes de error claros en español.
- Puerto `LanguageModel`, caso de uso `ChatService`, adaptadores `OllamaLanguageModel` y `ConsoleChat`, y configuración desde `.env`.
- 29 pruebas unitarias (sin Ollama); `requirements-dev.txt` con pytest, ruff y mypy.
- ADR 0005 (Ollama local como LLM) y riesgo R-07 (prototipo sin reglas de alarma).
- Estructura inicial del repositorio con arquitectura hexagonal (carpetas vacías y un README por capa).
- `AGENTS.md` y `CLAUDE.md` con las reglas de trabajo, los estándares de código y el protocolo de cierre de tarea.
- Documentación base en `docs/`: charter, especificación, arquitectura, ADR 0001–0004, playbook y bitácora de IA, calidad, gobernanza y despliegue.
- Hook `Stop` de Claude Code (`.claude/hooks/check_docs.py`) y comando `/cerrar-tarea` para garantizar que la documentación se actualice.
- Plantilla de Pull Request con la checklist de la Definition of Done.

- B-017 registrado en el backlog: intención del mensaje (consulta vs. reporte) para adaptar la respuesta a una alarma sin suprimirla; pregunta agregada a la solicitud de validación clínica.

- HU-03/HU-04 verificadas técnicamente en el PC de pruebas; CI en verde. Las reglas siguen PROVISIONALES hasta la validación clínica.

- HU-02/HU-07: `pytest -m live` en verde en el PC de pruebas (17/17, sonda RAG 16/16). La sonda pasa por puntaje, pero en ACV y TVP recupera una categoría equivocada aunque la base sí los cubre (77 y 41 registros): es un problema del buscador (B-021). La diabetes gestacional no tiene registros en la base, y ampliarla es una decisión clínica. Queda pendiente el guion manual.

### Fixed
- Un saludo o agradecimiento dentro de un hilo ya no cambia el dominio del caso a `ninguno`.
- RAG: un registro hallado solo por BM25 podía pasar el umbral cuando este era 0 (sonda de calibración) y causar `KeyError`; ahora solo califican los registros con similitud vectorial (hallazgo de `pytest -m live`).
- RN-MI-02 no captaba en el filtro 1 "me duele mucho la cabeza" ni "veo como estrellitas" (solo alertaba por el filtro 2). Catálogo v0.3.1 + frases de regresión.
- Alarma no detectada cuando el agente reportó "disminución de los movimientos del bebé" (hallazgo 2 de la prueba manual). Catálogo v0.3.0 con más variantes de RN-MI-06. Puente hacia B-015: el prompt v5 incluye los nombres exactos de los signos del catálogo y cada regla coincide con su propio nombre. B-015 pasa a prioridad Alta como solución definitiva.
- Alarma no detectada con "me está saliendo como agüita rosada por abajo, tengo 7 meses" (hallazgo de la prueba manual). Catálogo v0.2.0: secreción, flujo o líquido rosado o sanguinolento, contexto de embarazo "tengo N meses/semanas" y salida de líquido más flexible. Prompt v4: los síntomas reportados deben ser literales y completos. Frases de regresión agregadas.
- `reported_symptoms` ahora se registra en cada respuesta del asistente (JSON del hilo) y se muestra en la línea de depuración (`[síntomas reportados por el agente: …]`).

### Changed
- `numpy` es la primera dependencia de ejecución (`requirements.txt`, ADR 0008). En Ubuntu se ejecuta dentro de `.venv`. La guía de instalación se reescribió para Ubuntu.
- `ConversationService` recibe `ConversationPorts` + `ConversationConfig`; `TurnResult.reported_symptoms` se reemplaza por `trace`. En el JSON del hilo, `reported_symptoms` pasa a `trace.reported_symptoms` (los archivos anteriores se siguen leyendo).
- El resumen del hilo lo escribe la llamada de análisis: cada respuesta entra al resumen en el turno siguiente (ADR 0006).
- `ConversationService` recibe un `ConversationConfig` (se elimina `# noqa: PLR0913`); `HttpResponse` (Protocol) tipa el `opener` del adaptador de Ollama, y mypy ahora también verifica `tests/`.
- DoD, AGENTS.md §7 y playbook: mientras haya un solo desarrollador activo, su verificación basta para fusionar a `main`; la CI debe pasar.
- READMEs de `application` y `persistence` y el playbook actualizados (referencias obsoletas).
- HU-06 verificada en el PC de pruebas y marcada como aceptada.
- `ChatService` reemplazado por `ConversationService`; el puerto `LanguageModel` ahora expone `complete_json` (salida restringida por JSON Schema) en lugar de `reply`.
