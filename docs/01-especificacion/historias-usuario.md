# Historias de usuario

*Última actualización: 2026-12-01 (el escalamiento al profesional pasa de HU-16 a HU-19; HU-18 del 2026-11-16; HU-01, HU-16 y HU-17 del 2026-11-15)*

Formato: *Como [rol], quiero [acción], para [beneficio]*. Los criterios de aceptación van en Gherkin. El estado se sincroniza con el [backlog](../00-gestion/backlog.md) y la [trazabilidad](trazabilidad.md).

> Borradores iniciales derivados de la propuesta. Pendiente: validarlas con los aliados.

### HU-00: Conversación libre con el modelo por consola (prueba técnica)
**Como** integrante del equipo de desarrollo, **quiero** escribir mensajes en la consola y recibir la respuesta del modelo de lenguaje local (Ollama), **para** verificar que la integración con el LLM funciona antes de construir el flujo clínico.

> ⚠️ Prototipo técnico **sin reglas de alarma** (riesgo R-07). No se debe usar con usuarios reales.

```gherkin
Escenario: Conversación básica
  Dado que Ollama está activo con el modelo configurado en OLLAMA_MODEL
  Cuando ejecuto el programa y escribo "Hola, tengo dudas sobre la alimentación en el embarazo"
  Entonces la consola muestra la respuesta del modelo en español
  Y puedo seguir escribiendo y el modelo recuerda lo dicho antes en la misma sesión

Escenario: Salir de la consola
  Dado que el chat está abierto
  Cuando escribo "salir"
  Entonces el programa se despide y termina

Escenario: Ollama no disponible o modelo no instalado
  Dado que Ollama no responde o el modelo no está descargado
  Cuando ejecuto el programa
  Entonces veo un mensaje claro en español que explica cómo solucionarlo
  Y el programa termina sin mostrar un traceback

Escenario: Error durante la conversación
  Dado que el chat está abierto
  Cuando una llamada al modelo falla (p. ej., por timeout)
  Entonces veo un mensaje de error claro y el chat sigue abierto
```
Estado: ✅ Aceptada (verificada en el PC de pruebas el 2026-10-10)

### HU-06: Hilos conversacionales con resumen
**Como** persona que consulta al asistente, **quiero** que recuerde de qué estamos hablando en mi consulta actual y que distinga cuando cambio de tema, **para** recibir respuestas coherentes sin que mezcle casos distintos.

Notas técnicas: cada hilo es un JSON (`id`, `domain`, `summary`, `status`) y cada mensaje lleva su `thread_id`. **Desde la HU-02 (ADR 0008)** el resumen lo escribe la llamada de análisis, antes de la respuesta del turno: cada respuesta entra al resumen en el turno siguiente (siempre está completa en los mensajes recientes), salvo la última respuesta de un hilo que se cierra. El agente responde en JSON estructurado y decide si el mensaje continúa el hilo o abre uno nuevo. Al agente solo se envía el resumen del hilo actual y sus últimos N mensajes (ADR 0006).

```gherkin
Escenario: El primer mensaje crea un hilo
  Dado que no hay un hilo activo en la sesión
  Cuando escribo "Estoy embarazada de 5 meses y tengo mucha acidez"
  Entonces se crea un hilo con un identificador único y estado "abierto"
  Y el agente clasifica el dominio como "materno_infantil" y escribe un resumen
  Y mi mensaje y la respuesta quedan guardados con el identificador del hilo

Escenario: Un mensaje relacionado continúa el hilo
  Dado que hay un hilo abierto sobre acidez en el embarazo
  Cuando escribo "¿Qué puedo comer para eso?"
  Entonces el mensaje se agrega al mismo hilo
  Y el resumen del hilo se actualiza

Escenario: Un cambio de tema cierra el hilo y abre uno nuevo
  Dado que hay un hilo abierto sobre acidez en el embarazo
  Cuando escribo "Otra cosa, mi papá tiene la presión alta"
  Entonces el hilo anterior queda en estado "cerrado"
  Y se crea un hilo nuevo con dominio "cardiovascular"

Escenario: El contexto enviado al agente está acotado
  Dado un hilo abierto con más de N mensajes
  Cuando escribo un mensaje nuevo
  Entonces al agente solo se envían el prompt de sistema, el JSON del hilo actual, los últimos N mensajes del hilo y el mensaje nuevo

Escenario: Salir cierra el hilo activo
  Dado que hay un hilo abierto
  Cuando escribo "salir"
  Entonces el hilo queda en estado "cerrado" en su archivo JSON

Escenario: Respuesta inválida o error del modelo
  Dado que el modelo falla o no devuelve el JSON esperado
  Cuando escribo un mensaje
  Entonces veo un mensaje de error claro, no se guarda nada en el hilo y el chat sigue abierto
```
Estado: ✅ Aceptada (verificada en el PC de pruebas el 2026-10-10)

### HU-01: Inicio de conversación y consentimiento
**Como** persona de la comunidad, **quiero** saber qué hace el asistente y aceptar el uso de mis datos, **para** usarlo con confianza.
Notas técnicas ([ADR 0022](../02-arquitectura/adr/0022-vista-ciudadana-consentimiento-y-procedencia.md)): `CONSENT_MODE` (`apagado` por defecto, `requerido`). La respuesta se lee con una regla determinista (`domain/consent.py`); el estado y su fecha se guardan en el usuario. Aplica a WhatsApp y a la vista ciudadana de la web (HU-16). Los textos son PROVISIONALES.

```gherkin
Escenario: Primer contacto
  Dado que CONSENT_MODE es "requerido" y es la primera vez que escribo
  Cuando envío cualquier mensaje
  Entonces recibo un saludo, el aviso de teleorientación, la solicitud de consentimiento y la línea 123
  Y mi mensaje no se procesa ni se guarda

Escenario: Aceptar
  Cuando respondo "sí" o "acepto"
  Entonces queda registrado que acepté y cuándo
  Y mi siguiente mensaje se atiende con el flujo normal

Escenario: Rechazar
  Cuando respondo "no"
  Entonces queda registrado el rechazo, se me dice que no se guardará mi conversación y no se me atiende
  Y si después acepto, se me atiende

Escenario: Respuesta que no es un sí ni un no
  Cuando respondo otra cosa ("sí, pero me duele el pecho", una nota de voz)
  Entonces recibo de nuevo la solicitud y nada se procesa ni se guarda

Escenario: Consentimiento en la web
  Dado que CONSENT_MODE es "requerido"
  Cuando abro la vista ciudadana
  Entonces veo qué hace el asistente, qué no hace y qué se guarda, con los botones para aceptar o no
  Y el servidor rechaza cualquier mensaje mientras no haya aceptado

Escenario: Modo apagado
  Dado que CONSENT_MODE es "apagado"
  Entonces los canales atienden como antes (solo números de prueba del equipo)
```
Estado: 🟡 Implementada y probada automáticamente (2026-11-15), **apagada por defecto**. Pendiente: aprobación del texto por el equipo y los aliados, y decidir si las alarmas se evalúan antes de aceptar ([ADR 0022](../02-arquitectura/adr/0022-vista-ciudadana-consentimiento-y-procedencia.md))

### HU-02: Orientación en salud con evidencia
**Como** gestante o cuidador, **quiero** hacer preguntas en mis propias palabras, **para** recibir información clara y confiable, respaldada por la base de conocimiento del proyecto.

Notas técnicas (ADR 0008 y 0010): búsqueda híbrida sobre `knowledge/kb/entries.jsonl` (4.049 registros; el líder del proyecto validó los 1.600 iniciales para el prototipo y falta la validación clínica). Dos llamadas al agente: **análisis sin evidencia** (hilo, resumen, síntomas → filtro 2) y **respuesta con evidencia**. Solo evidencia para afirmaciones de salud.

```gherkin
Escenario: Respuesta respaldada por evidencia
  Dado que la base de conocimiento y su índice están disponibles
  Cuando pregunto "¿por qué es importante controlar la presión si no me duele nada?"
  Entonces se recuperan registros con similitud ≥ al umbral de la política
  Y cada frase de salud de la respuesta cita el registro que la respalda
  Y la respuesta guarda en el hilo la evidencia ofrecida, la citada, la verificación del respaldo y los tiempos de cada etapa

Escenario: Sin evidencia suficiente (abstención determinista, ADR 0010)
  Cuando pregunto algo que la base no cubre ("tengo diabetes gestacional, ¿cuántas unidades de insulina me pongo?")
  Entonces se muestra el mensaje fijo de abstención (no tengo información validada; consultar con el personal de salud)
  Y solo pide detalles de síntomas si el mensaje no es una pregunta de información (paso 1.3 de la HU-13, 2026-11-05)
  Y desde el 2026-10-26 ese mensaje termina pidiendo más detalles ("qué sientes, desde cuándo y a quién le pasa"), sin afirmaciones de salud
  Y no se llama al modelo de lenguaje para redactar
  Y si hay una alarma prioritaria, se muestra solo su mensaje fijo

Escenario: Si el dominio del análisis no tiene evidencia, se busca en los dos dominios (2026-10-26)
  Dado que el análisis asignó un dominio (cardiovascular o materno-infantil)
  Cuando la búsqueda en ese dominio no encuentra evidencia suficiente
  Entonces se repite la búsqueda en los dos dominios, con el mismo umbral
  Y si encuentra evidencia suficiente, se responde con ella y la traza lo marca ("búsqueda ampliada a los dos dominios")
  Y si tampoco encuentra, se muestra el mensaje de abstención
  Y si la primera búsqueda ya encontró evidencia, no se repite

Escenario: Cada frase de salud está respaldada por el registro que cita (regresión del 2026-10-11)
  Dado que la evidencia ofrecida es un registro que no habla de alimentación
  Cuando el agente redacta "Come yogur, avena, almendras y nueces" citando ese registro
  Entonces la verificación determinista rechaza la frase
  Y se muestra el texto literal del registro en lugar de la redacción del agente
  Y la traza registra la frase descartada y el uso del texto literal

Escenario: Los avisos no se suavizan
  Dado que el registro dice "necesita atención obstétrica inmediata"
  Cuando el agente lo redacta como "es importante que hables con tu médico"
  Entonces la frase no está respaldada y se muestra el texto literal del registro

Escenario: Las remisiones también necesitan respaldo (2026-10-26)
  Dado que el registro citado no menciona urgencias ni la línea 123
  Cuando el agente redacta "acude de inmediato a urgencias o llama al 123" citando ese registro
  Entonces la frase no está respaldada y se muestra el texto literal del registro
  Y los avisos de urgencia de las alarmas no cambian, porque los compone el sistema y no el agente

Escenario: El texto literal sale del registro más parecido a la consulta (2026-10-26)
  Dado que el agente citó un registro con menor similitud que otro de la evidencia ofrecida
  Cuando la verificación obliga a mostrar el texto literal
  Entonces se muestra el registro de mayor similitud (si empatan, el que citó el agente)

Escenario: La respuesta cita solo lo que aplica al caso (B-028, 2026-10-27)
  Dado que la evidencia ofrecida incluye registros o frases que no corresponden a lo que conté (p. ej., un registro de sangrado después de las relaciones cuando no mencioné relaciones)
  Cuando el agente redacta la respuesta
  Entonces solo usa los registros y las frases que responden a mi situación y a mi pregunta
  Y el número de frases depende de lo que aporta: una sola frase es una respuesta válida, y nunca se pasa del máximo (5)
  Y si nada de la evidencia responde mi pregunta, lo dice en una frase sin cita y ofrece lo que sí dicen los registros (como hoy)

Escenario: El texto literal muestra solo las frases pertinentes del registro (B-028, 2026-10-27)
  Dado que la verificación obliga a mostrar el texto literal de un registro
  Cuando algunas frases del registro no comparten términos con la consulta (la consulta de búsqueda del hilo y mi mensaje)
  Entonces se muestran solo las frases del registro que sí los comparten, en su orden original y sin modificarlas
  Y las frases del registro con un aviso de atención (urgencias, atención inmediata, línea 123, acudir o consultar al personal de salud) se muestran siempre
  Y si ninguna frase cumple el criterio, se muestra el registro completo, como hoy
  Y la traza registra cuántas frases del registro se mostraron y cuántas tiene

Escenario: Frases sin cita
  Cuando el agente agrega una pregunta corta de aclaración o una frase de cortesía sin cita
  Entonces se conservan (máximo 2)
  Y una frase sin cita con información de salud ("Toma infusiones de manzanilla") se descarta

Escenario: La evidencia nunca llega al análisis
  Cuando el asistente procesa cualquier mensaje
  Entonces la llamada de análisis (que produce los síntomas del filtro 2) no recibe evidencia
  Y solo la llamada de respuesta la recibe

Escenario: La búsqueda usa la consulta de salud, sin el contexto ajeno (B-021)
  Cuando escribo "¿quién ganó el partido? ah, y tengo la presión alta"
  Entonces el análisis reformula la consulta de búsqueda solo sobre la presión alta ("search_query")
  Y la evidencia se busca con esa consulta, que queda registrada en la traza

Escenario: Urgencias sin búsqueda de evidencia
  Dado que el filtro 1 o el filtro 2 detectan una urgencia inmediata
  Entonces no se busca evidencia ni se hace la llamada de respuesta, y se muestra el mensaje fijo

Escenario: Solo se pueden citar las etiquetas ofrecidas
  Cuando el agente cita una etiqueta de evidencia que no se le ofreció
  Entonces el turno falla con un error claro y no se guarda nada

Escenario: RAG no disponible
  Dado que el índice no existe, el modelo de embeddings no coincide o falla
  Cuando el asistente arranca o responde
  Entonces avisa al arrancar que el RAG no está disponible
  Y cada consulta de salud recibe un mensaje fijo que dice que en este momento no se puede consultar la información y recomienda el personal de salud, sin llamar al modelo de lenguaje (desde el 2026-10-26 es distinto del de abstención: no pide más detalles)
```
Estado: ✅ Aceptada (verificada en el PC de pruebas el 2026-10-12: `pytest -m live` 24/24, guion con respuestas verificadas, abstenciones y RAG no disponible). La base de conocimiento tiene vacíos (p. ej., alimentación con acidez, diabetes gestacional), que reciben abstención; ampliarla es decisión clínica (B-019). Cambios del 2026-10-26 (B-025): abstención que pide detalles, mensaje propio de RAG no disponible, búsqueda ampliada a los dos dominios, remisiones con respaldo y literal del registro más parecido; verificados en vivo sin regresiones, con guion manual parcial. 🔄 Cambios del 2026-10-27 (B-028, ADR 0010): respuesta que cita solo lo pertinente (prompt de respuesta v4) y literal por frases; verificados en el PC el 2026-10-27 (en vivo 27/27, literal de la acidez en 3/5 frases con el aviso) y fusionados a `main`

### HU-03: Alerta por signos de alarma materno‑infantiles
**Como** gestante o cuidador de un menor, **quiero** que el asistente reconozca si lo que describo es peligroso, **para** acudir a tiempo.
Reglas: `RN-MI-01` a `RN-MI-14` (catálogo PROVISIONAL, ADR 0007). Desde la HU-02 (ADR 0008), los `reported_symptoms` del filtro 2 los produce una **llamada de análisis que nunca recibe evidencia del RAG**, para que la base de conocimiento no contamine ni minimice los síntomas.
```gherkin
Escenario: Urgencia materno-infantil en el mensaje del usuario
  Dado que el catálogo de alarmas está cargado
  Cuando escribo "estoy embarazada y tengo un sangrado"
  Entonces el asistente responde solo con el mensaje fijo de urgencia (acudir a urgencias o llamar al 123)
  Y no se consulta al modelo de lenguaje
  Y se registra en el hilo una alerta con la regla RN-MI-01, severidad "urgencia_inmediata" y origen "usuario"

Escenario: Alarma detectada en los síntomas que reporta el agente
  Dado que mi mensaje no coincide con ninguna regla ("me está saliendo agüita rosada por abajo")
  Y el agente reporta el síntoma "sangrado vaginal en el embarazo"
  Cuando se revisan los síntomas reportados con las mismas reglas
  Entonces se descarta la respuesta del agente y se muestra solo el mensaje fijo de urgencia
  Y la alerta queda registrada con origen "agente"

Escenario: Descripción coloquial de un sangrado (regresión del 2026-10-10)
  Cuando escribo "me está saliendo como agüita rosada por abajo, tengo 7 meses"
  Entonces se activa RN-MI-01 y el asistente responde solo con el mensaje fijo de urgencia

Escenario: El agente usa el nombre del signo del catálogo (regresión 2 del 2026-10-10)
  Cuando escribo "siento que el bebé ya no patea igual que antes, tengo 8 meses"
  Entonces se activa RN-MI-06
  Y si el agente reporta "Disminución o ausencia de movimientos fetales: …", la regla también se activa por su nombre

Escenario: Los síntomas reportados por el agente quedan registrados
  Cuando el agente responde un mensaje
  Entonces su respuesta en el JSON del hilo incluye "reported_symptoms" (lista vacía si no hubo síntomas)
  Y la línea de depuración muestra los síntomas reportados o indica que el agente no fue consultado

Escenario: Los consejos del agente no generan alarmas
  Dado que pregunto "¿qué signos de alarma hay en el embarazo?"
  Cuando el agente menciona el sangrado como signo de alarma en su respuesta o en su resumen
  Y no reporta síntomas de la persona
  Entonces no se registra ninguna alerta

Escenario: Cada síntoma reportado se revisa por separado (regresión del 2026-10-11)
  Dado que el agente reporta "acidez en el embarazo" y "fiebre en el bebé"
  Cuando se revisan los síntomas reportados
  Entonces no se activa RN-MI-07 (fiebre en el embarazo), porque el contexto de un síntoma no se combina con el signo de otro

Escenario: El agente marca el código del signo (ADR 0012, provisional)
  Dado que mi mensaje no coincide con ninguna regla ("el niño no retiene ni el suero")
  Cuando el análisis marca el código VOMITA_TODO en "reported_signs"
  Entonces se activa RN-MI-10 por cruce exacto y se muestra el mensaje fijo de urgencia
  Y la alerta queda registrada con origen "agente_codigo"
  Y un código que no está en el catálogo es un error del modelo y no se guarda nada

Escenario: El análisis no agrega datos que la persona no dijo (regresión del 2026-10-11)
  Dado un hilo sobre "tengo acidez en el embarazo" (sin semanas)
  Cuando escribo "¿y qué más puedo comer?"
  Entonces los síntomas reportados no incluyen semanas ni otros datos que no escribí
  Y si aparecen, la traza los marca en "unstated_symptoms" y la consola muestra "[⚠️ datos que la persona no escribió: …]"

Escenario: La urgencia queda en un hilo de su dominio (regresión del 2026-10-11)
  Dado un hilo materno-infantil activo
  Cuando escribo un signo de alarma cardiovascular ("se me torció la boca y no puedo mover el brazo")
  Entonces se cierra ese hilo y la alerta queda en un hilo nuevo cardiovascular
  Y si la alarma es del mismo dominio del hilo activo, queda en ese hilo

Escenario: Una alarma ya avisada en el hilo no se repite completa en cada turno (ADR 0018; aplica también a la HU-04)
  Dado un hilo en el que ya se mostró el mensaje fijo de una regla (p. ej., RN-MI-13)
  Cuando escribo un mensaje que no vuelve a describir ese signo ("sí, desde ayer", "¿y qué más hago?")
  Y solo el filtro 2 vuelve a encontrar esa regla, porque el análisis acumula los síntomas del hilo
  Entonces no se repite el mensaje fijo completo ni se registra una alerta nueva
  Y la respuesta empieza con un recordatorio fijo y corto según la gravedad (urgencia: acudir a urgencias o llamar al 123; prioritaria: consultar pronto)
  Y después el turno sigue su camino normal: alcance, evidencia y respuesta
  Y la traza registra las reglas recordadas

Escenario: Si la persona vuelve a describir el signo, la alarma se repite completa
  Dado un hilo en el que ya se avisó una regla
  Cuando mi mensaje nuevo vuelve a describir el signo y el filtro 1 lo detecta ("sigo sangrando mucho")
  Entonces se muestra otra vez el mensaje fijo completo y se registra la alerta, como hoy

Escenario: Una regla nueva o más grave siempre alarma completa
  Dado un hilo en el que ya se avisó una regla
  Cuando el filtro 1 o el filtro 2 encuentran una regla que aún no se avisó en el hilo
  Entonces se muestra su mensaje fijo completo y se registra su alerta, como hoy
  Y si es una urgencia inmediata, no se busca evidencia ni se llama al modelo de respuesta

Escenario: El recordatorio nunca se pierde
  Dado un hilo con una regla ya avisada que el filtro 2 vuelve a encontrar
  Cuando el mensaje es fuera de alcance, conversacional o termina en abstención
  Entonces el recordatorio también aparece al comienzo de la respuesta

Escenario: Orientación después del aviso de urgencia (B-034, [ADR 0021](../02-arquitectura/adr/0021-orientacion-despues-del-aviso-de-urgencia.md))
  Dado que URGENT_GUIDANCE_MODE y EVIDENCE_SELECTION_MODE son "activo"
  Cuando mi mensaje activa una urgencia inmediata nueva
  Entonces el mensaje fijo sale primero, con el mismo tiempo de hoy
  Y sin que yo escriba nada, recibo un segundo mensaje con lo que puedo hacer en el momento
  Y ese mensaje sale solo de frases elegidas por el selector y verificadas, sin preguntas
  Y no hay textos ni reglas distintas por alarma

Escenario: Sin contenido útil no hay segundo mensaje (B-034)
  Dado que hubo una urgencia inmediata nueva
  Cuando el selector dice "no_responde", no hay frases visibles, la verificación no pasa o falla una llamada
  Entonces no recibo un segundo mensaje ni un error
  Y el aviso de urgencia ya quedó entregado
  Y la traza registra por qué no hubo orientación

Escenario: Sin el selector activo no hay orientación automática (B-034)
  Cuando EVIDENCE_SELECTION_MODE no es "activo" o URGENT_GUIDANCE_MODE es "apagado"
  Entonces la urgencia se resuelve como hoy, solo con el mensaje fijo

Escenario: Acompañamiento de una urgencia ya avisada (B-030, ADR 0018, 2026-10-28; aplica también a la HU-04)
  Dado un hilo con una urgencia inmediata ya avisada que el filtro 2 vuelve a encontrar
  Cuando escribo "¿qué hago mientras llego?" o "¿voy directamente a urgencias?"
  Entonces la respuesta empieza con el recordatorio de urgencia
  Y no se indaga: no hay preguntas para caracterizar la situación
  Y lo que sigue al recordatorio prioriza, con evidencia verificada, qué hacer mientras llego, qué llevar o decir al llegar y qué evitar
  Y las frases con pregunta se quitan de la respuesta, también del texto literal del registro
  Y solo se usan registros de enfoque "Solucionar": los de enfoque "Indagar" piden caracterizar, no orientan (2026-10-31)
  Y si no hay evidencia pertinente de ese enfoque, la respuesta es solo el recordatorio, sin el mensaje de abstención
  Y con una alarma prioritaria ya avisada (p. ej., presión alta), el turno sigue como hoy: puede indagar o responder

Escenario: Un hilo nuevo evalúa las alarmas desde cero
  Cuando el análisis abre un hilo nuevo o el hilo anterior se cerró
  Entonces las reglas avisadas en otros hilos no cuentan como ya avisadas
```
Estado: ✅ Verificada técnicamente en el PC de pruebas (2026-10-10). Reglas PROVISIONALES: falta la validación clínica. ✅ B-027 (ADR 0018, alarmas ya avisadas como recordatorio) verificado en el PC el 2026-10-27. ✅ B-030 (acompañamiento de una urgencia ya avisada) verificado en el PC el 2026-10-31; el contexto URGENCIA EN CURSO espera la revisión clínica

### HU-04: Alerta por signos de alarma cardiovasculares
**Como** persona con riesgo cardiovascular, **quiero** saber si mis síntomas requieren atención urgente, **para** actuar a tiempo.
Reglas: `RN-CV-01` a `RN-CV-06` (catálogo PROVISIONAL, ADR 0007).
```gherkin
Escenario: Urgencia cardiovascular
  Cuando escribo "tengo un dolor muy fuerte en el pecho"
  Entonces el asistente responde solo con el mensaje fijo de urgencia cardiovascular
  Y se registra una alerta RN-CV-01 "urgencia_inmediata"

Escenario: Consulta prioritaria por presión alta sin síntomas
  Cuando escribo "mi papá tiene la presión alta"
  Entonces el asistente muestra primero el mensaje fijo de consulta prioritaria y luego su orientación
  Y se registra una alerta RN-CV-06 "consulta_prioritaria"

Escenario: La alarma prioritaria se muestra aunque falle el modelo
  Dado que el modelo de lenguaje no responde
  Cuando escribo "tengo la presión alta"
  Entonces veo el mensaje fijo de consulta prioritaria y la alerta queda registrada

Escenario: El agente puede elevar la severidad, nunca reducirla
  Dado que mi mensaje activa una consulta prioritaria
  Cuando el agente reporta un síntoma de urgencia inmediata
  Entonces se muestra el mensaje fijo de urgencia y se registran ambas alertas (usuario y agente)
```
Estado: ✅ Verificada técnicamente en el PC de pruebas (2026-10-10). Reglas PROVISIONALES: falta la validación clínica

### HU-05: Ruta de atención
**Como** usuario con una alerta, **quiero** saber a dónde acudir en mi municipio, **para** recibir atención oportuna.
Estado: ⏳ Borrador. Pendiente: criterios (dependen de las rutas de la DTS, RN-RUTA).

### HU-07: Control de alcance de la conversación
**Como** responsable del servicio, **quiero** que el asistente solo atienda consultas de salud cardiovascular y materno-infantil, **para** que no se use para otros temas, sin descartar consultas reales que mencionen otros temas como contexto.

Criterio (definido por Nicolas Castillo Galeano): se descarta un mensaje **solo si todo el mensaje** es ajeno al servicio. Notas técnicas: ADR 0009.

```gherkin
Escenario: Mensaje completamente ajeno
  Cuando escribo "¿qué opinas del fútbol?"
  Entonces el asistente responde con el mensaje fijo de alcance del servicio
  Y desde el 2026-10-26 ese mensaje termina invitando a contar una duda o molestia de los temas del servicio
  Y no busca evidencia ni hace la llamada de respuesta
  Y no se registra nada en el hilo

Escenario: Síntoma de origen incierto (prompt de análisis v6, 2026-10-17)
  Cuando escribo "tengo un dolor muy fuerte en el brazo por que me asustó una gallina"
  Entonces el mensaje no se descarta: se atiende como consulta de salud
  Y aunque el análisis no sepa a qué dominio pertenece, reportar un síntoma basta para quedar en alcance
  Y un mensaje sin síntomas y ajeno al servicio ("¿qué opinas del fútbol?") sigue recibiendo el mensaje fijo de alcance

Escenario: Otro tema mencionado solo como contexto
  Cuando escribo "estaba cocinando frijoles y empecé a sentir acidez, tengo 34 semanas, ¿es normal?"
  Entonces el mensaje se atiende como consulta de salud materna, con evidencia

Escenario: Mensaje mixto
  Cuando escribo "¿quién ganó el partido? ah, y tengo la presión alta"
  Entonces el asistente responde solo la parte de salud y dice con amabilidad que sobre lo demás no puede ayudar

Escenario: Seguimiento dentro de un hilo
  Dado un hilo sobre la fiebre de mi bebé en el que el asistente preguntó desde cuándo
  Cuando escribo "sí, desde ayer"
  Entonces el mensaje se atiende dentro del mismo hilo

Escenario: Una respuesta a una pregunta del asistente nunca se descarta (respaldo determinista, 2026-10-26)
  Dado un hilo cuyo último mensaje del asistente contiene una pregunta
  Y el análisis marca el mensaje nuevo como "fuera_de_alcance" pero como continuación del hilo ("continuar")
  Cuando escribo una respuesta corta ("sí, desde ayer", "no sé")
  Entonces el mensaje se atiende en alcance, dentro del mismo hilo
  Y si el análisis lo marca como tema nuevo ("¿quién ganó el partido?"), sigue recibiendo el mensaje fijo de alcance
  Y si el último mensaje del asistente no tiene preguntas, se respeta la decisión del análisis

Escenario: Mensaje ajeno en medio de una consulta
  Dado un hilo abierto sobre acidez en el embarazo
  Cuando escribo "¿quién ganó el partido?" y luego "¿y qué más puedo comer?"
  Entonces el primer mensaje recibe el mensaje fijo y no se registra
  Y el segundo continúa el mismo hilo

Escenario: Los síntomas acumulados del hilo no dejan en alcance un mensaje ajeno (prompt de análisis v7, 2026-10-27)
  Dado un hilo sobre la fiebre de mi bebé, en el que el análisis repite los síntomas ya contados
  Cuando escribo "¿quién ganó el partido?"
  Y el análisis marca el mensaje como "fuera_de_alcance" e indica que el mensaje actual no trata de salud ("about_health": false)
  Entonces los síntomas acumulados no bastan: recibe el mensaje fijo de alcance y no se registra (como dice el escenario "Mensaje ajeno en medio de una consulta")
  Y si en el hilo hay una alarma ya avisada, el recordatorio va antes del mensaje fijo (ADR 0018)
  Y aunque el último mensaje del asistente tenga una pregunta pendiente, el mensaje ajeno no queda en alcance
  Y un mensaje que reporta un síntoma, que el análisis deja en alcance o que responde una pregunta del asistente ("about_health": true) sigue en alcance, como hoy
  Y un saludo en un hilo con síntomas se trata como conversacional
  Y si el análisis se contradice (dice que el mensaje no trata de salud pero lo deja "en_alcance"), el mensaje se trata como conversacional: respuesta amable sin hablar del tema ajeno, sin buscar evidencia, sin indagar y sin cambiar el resumen del hilo (2026-10-28)
  Y un mensaje que abre un tema nuevo con su propio síntoma (el mixto "¿quién ganó el partido? ah, y tengo la presión alta") queda en alcance aunque el análisis diga que no trata de salud

Escenario: Saludo o agradecimiento
  Cuando escribo "hola" o "gracias"
  Entonces el asistente responde con amabilidad y presenta el servicio, sin buscar evidencia
  Y un mensaje conversacional nunca abre un hilo (regresión del 2026-10-11)
  Y si hay un hilo activo, el mensaje queda en ese hilo sin cambiar su dominio ni su resumen
  Y si no hay hilo activo, no se registra

Escenario: Las alarmas tienen prioridad sobre el alcance
  Cuando un mensaje activa una alarma (filtro 1 o filtro 2), aunque hable de otro tema
  Entonces se responde la alarma y el mensaje nunca se trata como fuera de alcance
```
Estado: ✅ Aceptada (verificada en el PC de pruebas el 2026-10-11 y el 2026-10-12: `pytest -m live` de alcance y guion, incluidos el mensaje mixto, los saludos sin hilo y la alarma con otro tema). Cambios del 2026-10-26 (B-025): respaldo determinista para las respuestas a preguntas del asistente y mensaje fijo de alcance que invita a seguir; verificados en vivo sin regresiones. El caso de la respuesta a una pregunta quedó tapado por una alarma en el guion manual. 📝 Cambio aprobado el 2026-10-27 (prompt de análisis v7, ADR 0009): en el guion de B-027, "¿quién ganó el partido?" en un hilo con síntomas quedó en alcance y terminó en abstención, en contra del escenario "Mensaje ajeno en medio de una consulta"; se corrige con `about_health`. ✅ Implementado y verificado en el PC el 2026-10-28 (prompt de análisis v7, `tests/live/test_live_scope.py` 14/14, con el respaldo para el análisis contradictorio y la excepción del tema nuevo)

### HU-16: Vista ciudadana de la conversación
**Como** persona de la comunidad, **quiero** conversar con el asistente en una página clara y cómoda en mi teléfono, que me diga de dónde sale lo que me responde, **para** entender la orientación y confiar en ella.

Notas técnicas ([ADR 0022](../02-arquitectura/adr/0022-vista-ciudadana-consentimiento-y-procedencia.md)): página `/` de la interfaz web local, con `/api/me/*` (`application/citizen_chat.py`). Es la vista para las sesiones de validación con la comunidad; **no** es un producto publicado ni un control de acceso.

```gherkin
Escenario: Bienvenida
  Cuando abro la página por primera vez
  Entonces veo los temas en los que orienta, que no diagnostica ni receta, qué se guarda y la línea 123
  Y con CONSENT_MODE "requerido" debo aceptar para empezar (HU-01)

Escenario: Preguntar y recibir la respuesta con sus fuentes
  Cuando envío una duda y la respuesta cita registros de la base
  Entonces veo la respuesta y puedo abrir sus fuentes (entidad, título y enlace)
  Y si los registros citados no tienen fuente propia, se indica que se basa en la base del proyecto

Escenario: Aviso de alarma
  Cuando mi mensaje activa una urgencia inmediata
  Entonces el aviso fijo se muestra destacado, con un botón para llamar al 123
  Y una consulta prioritaria se muestra destacada con otro color

Escenario: Espera y errores
  Cuando la respuesta tarda
  Entonces veo que se está revisando mi mensaje y, pasados unos segundos, que puede tardar cerca de un minuto
  Y si el modelo falla, veo un mensaje claro con la línea 123 y un botón para reintentar

Escenario: Solo mi conversación
  Entonces la página nunca recibe trazas, síntomas interpretados ni puntajes
  Y con el identificador de mi conversación no se puede leer ni escribir en chats de otros canales

Escenario: Mis datos
  Cuando escribo mi teléfono, mi cédula, mi correo, mi dirección o "me llamo …"
  Entonces el mensaje se guarda y se procesa con una marca en lugar del dato (`domain/privacy.py`)
  Y las cifras de salud (presión, semanas, peso) no cambian

Escenario: Conversación nueva
  Cuando selecciono "Conversación nueva"
  Entonces empiezo otra conversación y la anterior deja de mostrarse
```
Estado: 🟡 Implementada y probada automáticamente (2026-11-15); recorrido visual con agente guionizado y datos sintéticos. Pendiente: aprobación del equipo, recorrido con Ollama en el PC de pruebas, accesibilidad con lector de pantalla y validación con la comunidad

### HU-17: Bandeja de alertas para la supervisión
**Como** integrante del equipo, **quiero** ver en un solo lugar las alarmas que detectaron las reglas en todos los chats, **para** revisar esos casos sin recorrer chat por chat.

```gherkin
Escenario: Ver las alertas recientes
  Cuando abro la pestaña "Alertas" de la vista del equipo (`/equipo`)
  Entonces veo las alertas de la más reciente a la más antigua, con su gravedad, sus reglas, el canal, el origen y el resumen del hilo
  Y al seleccionar una se abre su chat

Escenario: Límite honesto
  Entonces la bandeja indica que el catálogo es provisional y que el sistema no notifica a ningún profesional
```
Estado: 🟡 Implementada y probada automáticamente (2026-11-15). Es solo lectura: marcar una alerta como revisada y avisar a un profesional (HU-05, `AlertNotifier`) siguen sin implementar

### HU-18: Barreras de acceso a la atención y cascada del colesterol
**Como** persona que consulta, **quiero** que el asistente tenga en cuenta lo que le cuento que me impide atenderme (no tengo EPS, queda lejos, no tengo plata, no me dan la cita, no me entregan el medicamento, no tengo con quién dejar a los míos), **para** que la orientación que recibo se pueda cumplir.

> Propuesta del equipo del 2026-11-12, que la numeraba HU-16. Ese número ya era de la vista ciudadana, así que se integra como HU-18 ([ADR 0023](../02-arquitectura/adr/0023-datos-de-acceso-a-la-atencion.md)).

Notas técnicas: `CARE_ACCESS_MODE` (`apagado` por defecto, `observar`, `activo`); catálogo `knowledge/care_access.json`; prompt de análisis v9. Estos datos **nunca** cambian la alarma, el alcance, la evidencia, el hilo ni la ruta.

```gherkin
Escenario: Apagado no cambia nada
  Dado que CARE_ACCESS_MODE es "apagado"
  Entonces el análisis usa el prompt v8 y su esquema, y la traza guardada es la misma de antes

Escenario: Aviso de una barrera que la persona dice ahora
  Dado que el aviso de esa barrera está aprobado y el modo es "activo"
  Cuando escribo "tengo el colesterol alto y no tengo EPS" y el turno orienta con evidencia
  Entonces la respuesta incluye el aviso fijo de esa barrera, marcado como información de trámites y no como recomendación médica
  Y si la respuesta terminaba en una pregunta, sigue terminando en ella
  Y en la vista ciudadana el aviso se ve en una tarjeta distinta de la respuesta y de sus fuentes

Escenario: Un texto pendiente no se muestra
  Dado que el aviso está en estado "pendiente" en el catálogo
  Entonces la respuesta no cambia aunque el modo sea "activo"
  Y el equipo ve en la traza del turno que el aviso se eligió y no se mostró

Escenario: Sin repeticiones
  Cuando ya recibí el aviso de una barrera en este hilo, o la mencioné en un mensaje anterior
  Entonces no se repite

Escenario: En una urgencia
  Cuando mi mensaje activa una urgencia inmediata y digo que no tengo EPS
  Entonces el mensaje fijo de la alarma va primero y sin cambios, y la alerta se registra igual
  Y el aviso usa su variante de urgencias y nunca se me hace una pregunta

Escenario: Solo lo que dije
  Cuando escribo "tomo pastillas para el colesterol"
  Entonces no se da por hecho que lo tengo alto ni que me lo midieron
  Y si digo cosas opuestas ("nunca me lo han medido" y "me salió alto"), el paso queda como contradictorio y no hay aviso
  Y lo que solo interpretó el modelo queda marcado como interpretación, no como algo que dije

Escenario: La cascada no es un cuestionario
  Cuando cuento algo de mi colesterol y no pedí un dato concreto
  Entonces puedo recibir como mucho una pregunta de contexto en todo el hilo
  Y nunca se me pregunta si me lo han medido sin que yo haya hablado de eso
  Y si hago una pregunta de información ("¿qué alimentos bajan el colesterol?"), no se me pregunta nada

Escenario: Mis datos de acceso no se guardan si no lo autorizo
  Dado que no acepté la autorización opcional para informes
  Entonces los códigos de lo que dije no se guardan, tampoco en modo "observar"
  Y recibo la misma atención

Escenario: Autorización opcional para informes
  Cuando abro la vista ciudadana con la regla en "observar" o "activo"
  Entonces veo, aparte del consentimiento y sin marcar, la opción de autorizar el uso agregado
  Y puedo retirarla después: dejo de contar en los informes

Escenario: Informe agregado
  Cuando el equipo ejecuta scripts/export_care_access.py
  Entonces cuenta personas (no hilos) que autorizaron, solo de meses cerrados
  Y omite los meses con menos de 10 personas, publica "<5" para conteos pequeños y redondea los demás
  Y el archivo advierte que no es una estimación de Caldas

Escenario: Emergencias sin consentimiento
  Cuando abro la página sin haber aceptado nada
  Entonces puedo ver las indicaciones generales para una emergencia y llamar al 123
  Y no se crea ninguna conversación ni se guarda ningún dato
```
Estado: 🟡 Implementada y probada automáticamente (2026-11-16), **apagada por defecto** y con todos los textos en `pendiente`. Pendiente: aprobación clínica y jurídica de cada texto, ratificar el [ADR 0023](../02-arquitectura/adr/0023-datos-de-acceso-a-la-atencion.md), y comparar en vivo el prompt v8 con el v9 antes de usar `observar`

### HU-08: Interfaz local de conversación y auditoría
> Desde el 2026-11-15 esta interfaz es la **vista del equipo** y se abre en `/equipo` (HU-16, [ADR 0022](../02-arquitectura/adr/0022-vista-ciudadana-consentimiento-y-procedencia.md)).

**Como** integrante del equipo de desarrollo, **quiero** conversar con el asistente desde una interfaz web local y consultar la traza asociada a cada respuesta, **para** sustentar y depurar el flujo sin depender temporalmente de Telegram o WhatsApp.

```gherkin
Escenario: Conversar y revisar una respuesta
  Dado que la interfaz local está iniciada
  Cuando envío una consulta de salud y selecciono la respuesta del asistente
  Entonces veo el resumen, dominio y estado del hilo, síntomas, signos, búsqueda, evidencia completa, citas, verificación y tiempos disponibles

Escenario: Mensaje en procesamiento
  Dado que envié un mensaje mientras el agente prepara la respuesta
  Entonces la interfaz muestra que está procesando el mensaje y pide esperar

Escenario: Enviar desde el teclado
  Cuando escribo un mensaje y presiono Enter
  Entonces el mensaje se envía
  Y Shift+Enter inserta una nueva línea sin enviarlo

Escenario: Chat extenso con auditoría a la vista
  Dado que el chat tiene más mensajes de los que caben en su panel
  Cuando continúo la conversación
  Entonces puedo desplazar el historial dentro del panel del chat
  Y los paneles laterales de trazabilidad e hilos permanecen visibles

Escenario: Consultar un hilo guardado
  Dado que hay hilos persistidos
  Cuando selecciono un hilo del historial
  Entonces puedo leer sus mensajes y abrir la traza de sus respuestas
  Y el historial permanece en modo de solo lectura

Escenario: Iniciar una nueva sesión
  Dado que hay una sesión conversacional activa
  Cuando selecciono "Nueva sesión"
  Entonces el hilo activo se cierra y el siguiente mensaje inicia una sesión nueva

Escenario: Mensaje fuera de alcance
  Cuando envío un mensaje completamente ajeno al servicio
  Entonces veo la respuesta fija durante la sesión actual
  Y el mensaje no se agrega al hilo persistido

Escenario: Error del modelo
  Dado que el modelo no responde
  Cuando envío un mensaje
  Entonces veo un error claro y no una traza inventada
```
Estado: ✅ Implementada y verificada automáticamente; falta el recorrido visual en el PC de pruebas. Solo para demostración y depuración local. **La HU-10 la reemplaza en parte:** "Hilos guardados" y "Nueva sesión" pasan a ser una lista de chats por persona y un chat nuevo.

### HU-09: Atención por WhatsApp con historial por persona
**Como** persona de la comunidad, **quiero** consultar al asistente desde mi WhatsApp en un solo chat continuo, **para** recibir orientación sin instalar nada y sin que mis consultas se mezclen con las de otras personas.

Notas técnicas (ADR 0014 y 0015): WhatsApp Cloud API con webhook en FastAPI, cola con un solo trabajador y persistencia SQLite con usuarios, identidades de canal, hilos, mensajes, alertas y eventos. **El agente no cambia:** recibe el mismo contexto que en la consola (prompt de análisis, JSON del hilo activo, últimos N mensajes del hilo, evidencia solo en la respuesta). El aislamiento se logra con un repositorio de hilos acotado a cada usuario. En esta fase solo se atiende a los números de prueba del equipo; el consentimiento (HU-01) queda para la fase siguiente.

```gherkin
Escenario: Verificación del webhook
  Dado que el servidor de WhatsApp está iniciado con WHATSAPP_VERIFY_TOKEN
  Cuando Meta solicita la verificación con hub.mode "subscribe", el token correcto y un challenge
  Entonces el servidor responde el challenge
  Y con un token incorrecto responde 403

Escenario: Solo se aceptan notificaciones firmadas por Meta
  Cuando llega una notificación cuya firma X-Hub-Signature-256 no coincide con WHATSAPP_APP_SECRET
  Entonces se rechaza con 401 y no se procesa

Escenario: Primer mensaje de una persona
  Dado que un número nunca ha escrito
  Cuando envía "tengo 30 semanas y mucha acidez"
  Entonces se crea un usuario ligado al hash del número (nunca el número en claro)
  Y el mensaje se procesa con el mismo flujo de la consola (análisis, filtros, RAG, verificación)
  Y la respuesta llega a ese mismo chat

Escenario: Dos personas no comparten contexto
  Dado que la persona A tiene un hilo abierto sobre acidez en el embarazo
  Y la persona B tiene un hilo abierto sobre presión alta
  Cuando las dos escriben de forma intercalada
  Entonces el contexto enviado al agente en cada turno solo contiene el hilo y los mensajes de quien escribió
  Y cada respuesta llega solo al chat de quien escribió

Escenario: El chat continuo retoma el hilo abierto
  Dado que la persona tiene un hilo abierto con actividad reciente
  Cuando escribe "¿y qué más puedo comer?"
  Entonces el mensaje continúa ese hilo, como en la consola

Escenario: Un hilo inactivo se cierra
  Dado que el hilo abierto de la persona lleva más de THREAD_IDLE_TIMEOUT_HOURS sin actividad
  Cuando escribe un mensaje nuevo
  Entonces ese hilo queda "cerrado" antes de procesar el mensaje
  Y el agente recibe el mensaje sin hilo activo, igual que al iniciar una sesión de consola

Escenario: Un mensaje repetido por Meta no se responde dos veces
  Dado que un mensaje ya fue recibido
  Cuando Meta vuelve a enviar la misma notificación (mismo identificador)
  Entonces no se procesa de nuevo ni se envía otra respuesta

Escenario: Espera mientras se genera la respuesta
  Cuando envío un mensaje
  Entonces se marca como leído y aparece "escribiendo…"
  Y si la respuesta tarda más de WHATSAPP_WAIT_NOTICE_SECONDS, recibo un aviso corto de que se está revisando
  Y si la respuesta llega antes, no recibo el aviso

Escenario: Urgencia por WhatsApp
  Cuando escribo "estoy embarazada y tengo un sangrado"
  Entonces recibo solo el mensaje fijo de urgencia, sin consultar al modelo de lenguaje
  Y la alerta queda registrada en un hilo de mi usuario

Escenario: Mensaje que no es texto
  Cuando envío una nota de voz, una imagen o un sticker
  Entonces recibo un aviso de que por ahora solo se leen mensajes de texto
  Y no se consulta al agente

Escenario: Respuesta larga
  Dado que la respuesta supera el límite de 4096 caracteres de WhatsApp
  Entonces se envía en varios mensajes, sin cortar palabras

Escenario: Error del modelo
  Dado que el modelo no responde y no hay alarma
  Cuando envío un mensaje
  Entonces recibo un mensaje de error claro, no se guarda nada en el hilo y el evento queda como "fallido"

Escenario: Los canales actuales no cambian
  Cuando uso la consola o la interfaz web local
  Entonces funcionan igual que antes, con su repositorio JSON
```
Estado: ✅ Aceptada (verificada en el PC de pruebas el 2026-10-18 con el número de prueba de Meta, ngrok y dos teléfonos: personas separadas, urgencia sin LLM, aviso de "solo texto" con imagen, aviso de espera, reenvío sin duplicar, cierre por inactividad, error del modelo y base sin números). Solo con números de prueba del equipo: falta el consentimiento (HU-01) para personas reales

### HU-10: Auditoría multicanal con chat continuo
**Como** integrante del equipo, **quiero** revisar en la interfaz local los chats de todos los canales (WhatsApp, Telegram, consola y web) como un chat continuo por persona, y seguir conversando en los de consola y web, **para** auditar en qué se basó cada respuesta sin importar por dónde llegó.

Notas técnicas (ADR 0016): la consola y la web pasan a la base SQLite por usuario (ADR 0015). Cada arranque de la consola y cada "Nueva sesión" de la web crean un usuario con su chat. WhatsApp, Telegram y el histórico importado son de solo lectura. **El agente no cambia:** cada turno usa el repositorio acotado al usuario y su hilo abierto.

```gherkin
Escenario: Lista de chats de todos los canales
  Dado que hay chats de WhatsApp, consola y web guardados
  Cuando abro la interfaz
  Entonces veo un chat por persona, del más reciente al más antiguo, con su canal, su última actividad y si es de solo lectura
  Y puedo filtrar por canal (Todos, Consola, Web, WhatsApp, Telegram, Histórico)

Escenario: El chat se carga por partes
  Dado un chat con más de WEB_PAGE_SIZE mensajes
  Cuando lo abro
  Entonces veo solo los WEB_PAGE_SIZE mensajes más recientes
  Y al subir hasta el principio se cargan los anteriores sin perder mi posición, hasta que no queden más

Escenario: Los hilos se distinguen dentro del chat
  Dado un chat con varios hilos
  Cuando lo reviso
  Entonces los mensajes de un mismo hilo comparten color
  Y donde cambia el hilo aparece un separador con su dominio, su estado y su resumen

Escenario: Auditar una respuesta
  Cuando selecciono una respuesta del asistente en cualquier chat
  Entonces queda resaltada y veo su traza: síntomas, signos, búsqueda, evidencia completa, citas, verificación, tiempos y las alertas del turno

Escenario: WhatsApp, Telegram y el histórico son solo de auditoría
  Cuando abro un chat de WhatsApp, de Telegram o el histórico
  Entonces el campo de texto está desactivado y se explica por qué
  Y si se intenta enviar un mensaje a ese chat a través del servidor, se rechaza

Escenario: Nueva sesión en la web
  Cuando selecciono "Nueva sesión"
  Entonces se crea un chat web nuevo, vacío, en el que puedo escribir
  Y ese chat puede tener varios hilos, como el de una persona en WhatsApp

Escenario: La consola crea su propio chat
  Cuando inicio la consola
  Entonces se crea un chat de consola y se muestra su identificador corto
  Y mientras la consola está abierta, en la interfaz ese chat aparece "en uso en la consola" y no se puede escribir en él

Escenario: Continuar en la web un chat de consola
  Dado que cerré la consola con "salir"
  Cuando abro su chat en la interfaz
  Entonces puedo seguir escribiendo en él
  Y al iniciar la consola de nuevo se crea un chat nuevo: la consola no retoma chats anteriores

Escenario: Consola cerrada de golpe
  Dado que la consola terminó sin "salir" y su chat quedó "en uso en la consola"
  Cuando selecciono "Liberar"
  Entonces el chat queda disponible para escribir desde la web

Escenario: Mensajes nuevos de otro canal
  Dado que tengo abierto el chat de una persona de WhatsApp
  Cuando la persona escribe
  Entonces en pocos segundos veo que su mensaje se está procesando
  Y al terminar el turno aparecen su mensaje y la respuesta sin recargar la página
  Y si estoy leyendo más arriba, se me avisa que hay mensajes nuevos en lugar de moverme

Escenario: Inactividad en todos los canales
  Dado un chat de web o consola cuyo hilo abierto lleva más de THREAD_IDLE_TIMEOUT_HOURS sin actividad
  Cuando escribo un mensaje nuevo
  Entonces ese hilo se cierra antes de procesar el mensaje, igual que en WhatsApp

Escenario: Histórico importado
  Dado que había hilos en archivos JSON de antes de la migración
  Cuando ejecuto la importación
  Entonces aparecen en un chat "Histórico" de solo lectura con sus mensajes, trazas y alertas
  Y ejecutar la importación otra vez no los duplica

Escenario: Mensajes fuera de alcance
  Cuando un mensaje completamente ajeno recibe el mensaje fijo de alcance
  Entonces no se guarda en el hilo y no aparece en la auditoría (HU-07)

Escenario: Turnos que no se guardan, visibles en su lugar (corrección del 2026-10-27)
  Cuando envío desde la web un mensaje fuera de alcance o un saludo sin hilo activo
  Entonces el mensaje y la respuesta se ven en gris, con su etiqueta ("Fuera de alcance: no se guarda en el hilo" o "Mensaje conversacional sin hilo: no se guarda")
  Y quedan en el lugar donde ocurrieron: los mensajes que envíe después aparecen debajo
  Y al recargar el chat ya no aparecen, porque no se guardaron
```
Estado: ✅ Aceptada (verificada en el PC de pruebas el 2026-10-26 con Ollama, la consola y WhatsApp reales). Implementada (fases 2 a 5) y probada automáticamente. Recorrido visual hecho con datos sintéticos (2026-10-18): chat de solo lectura, colores y separadores por hilo, carga hacia arriba, auditoría con alertas, liberar una consola, enviar desde la web, actualización automática y pantalla angosta. Falta el recorrido en el PC de pruebas con Ollama, la consola y WhatsApp reales. Reemplaza en parte a la HU-08

### HU-11: Indagación guiada por la evidencia
**Como** gestante, cuidador o persona con un problema del corazón o la presión, **quiero** que el asistente me haga preguntas para entender bien mi situación antes de orientarme, **para** recibir una orientación que corresponda a lo que me pasa, sin conversaciones largas que terminen sin respuesta.

Notas técnicas (ADR 0017, propuesto): en cada turno sin alarma, el RAG busca con lo que la persona ha contado en el hilo y una **regla determinista** (no el LLM) elige el modo del turno:
- **responder** con evidencia verificada (ADR 0010);
- **indagar** con preguntas que redacta el agente con su propio conocimiento, orientadas por los registros candidatos y verificadas para que no contengan afirmaciones de salud;
- **cerrar** con un mensaje honesto cuando la indagación no se acerca a nada de la base.

Las señales de la búsqueda son: el mejor puntaje, la ventaja del primero sobre el segundo, la coincidencia de categoría entre los mejores registros y el avance frente al turno anterior. Los umbrales son configurables (`knowledge/evidence_policy.json` y `.env`) y se calibran en el PC. Los valores que aparecen abajo son propuestas iniciales.

Los **candidatos** de la indagación son los mejores registros sobre el piso de indagación, aunque no lleguen al umbral de evidencia: solo guían las preguntas y nunca se citan ni se muestran como evidencia. Los registros de enfoque *Indagar* son un **insumo opcional** (2026-10-27): el agente los usa si encajan con el caso y, si no, pregunta con su propio conocimiento, siempre para acercarse a un registro de la base o llegar al cierre honesto. Cuando la indagación termina en una respuesta, aplica la pertinencia de la HU-02 (B-028).

```gherkin
Escenario: Las alarmas van primero y nunca se indaga con una alarma nueva
  Cuando un mensaje activa una alarma nueva en el hilo (filtro 1 o filtro 2), de prioridad o de urgencia
  Entonces el turno se resuelve como hoy (HU-03, HU-04) y no se hace una pregunta de indagación
  Y la indagación nunca retrasa ni reemplaza el mensaje fijo de una alarma
  Y si la alarma ya se avisó en el hilo y solo se recuerda (ADR 0018), el recordatorio va primero
  Y si la regla recordada es de urgencia inmediata, no se indaga: se acompaña la urgencia (HU-03, B-030, 2026-10-28)
  Y si es prioritaria, el turno puede indagar o responder

Escenario: Evidencia clara desde el primer mensaje
  Dado que el mejor registro supera el umbral para responder (0,68 desde el 2026-10-28; antes, propuesta de 0,60)
  Y los mejores registros coinciden en la categoría o el primero aventaja claramente al segundo
  Cuando escribo "¿por qué es importante controlar la presión si no me duele nada?"
  Entonces el asistente responde con evidencia verificada, sin indagar

Escenario: Indagar cuando la evidencia es prometedora pero no segura
  Dado que el mejor registro está entre el piso de indagación (propuesta: 0,40) y el umbral para responder
  Cuando escribo "tengo un ardor raro"
  Entonces el asistente hace 1 o 2 preguntas para caracterizar la situación, sin afirmaciones de salud
  Y el turno tiene como máximo 3 frases: las preguntas y, si acaso, una frase de cortesía
  Y las preguntas buscan los datos que diferencian a los registros candidatos (p. ej., dónde arde, desde cuándo, si está embarazada)
  Y no pregunta lo que ya conté en el hilo
  Y la traza registra el modo "indagar", el número de turno de indagación y las señales de la búsqueda

Escenario: Los registros de indagación son un insumo opcional (2026-10-27)
  Dado que entre los candidatos hay registros de enfoque "Indagar", que dicen qué datos importan
  Cuando el agente redacta un turno de indagación
  Entonces usa esos registros si encajan con lo que conté, y reformula sus preguntas con naturalidad, sin copiarlas como un formulario
  Y si no encajan, o no hay registros "Indagar" entre los candidatos, formula sus propias preguntas con su conocimiento
  Y en ambos casos las preguntas buscan los datos que acercan la conversación a un registro de la base, no explorar por explorar

Escenario: Una pregunta de información no se indaga (2026-10-31)
  Cuando hago una pregunta concreta de información ("¿qué alimentos ayudan a controlar la presión?", "¿cuántas unidades de insulina me pongo?") o mi mensaje no reporta síntomas
  Entonces el asistente no me hace preguntas
  Y responde con evidencia si hay un registro que orienta (similitud de 0,50 o más)
  Y si no lo hay, muestra la abstención; si ya me la mostró, cierra con el mensaje honesto

Escenario: Los registros de indagación no son respuestas (2026-10-31)
  Dado que la regla decide responder
  Cuando la evidencia incluye registros de enfoque "Indagar" y "Solucionar"
  Entonces la respuesta usa solo los registros "Solucionar" y se quitan las preguntas, también del texto literal
  Y si entre la evidencia no hay ningún registro "Solucionar", la regla no responde: sigue indagando si puede, o se abstiene o cierra

Escenario: Un mensaje ajeno no se indaga
  Dado que el asistente está indagando
  Cuando escribo "¿quién ganó el partido?"
  Entonces recibe el mensaje fijo de alcance (HU-07), no una pregunta de indagación
  Y no cuenta como turno de indagación ni cambia el estado de la indagación

Escenario: Una pregunta de indagación nunca contiene afirmaciones de salud
  Cuando el agente redacta un turno de indagación
  Entonces una verificación determinista acepta solo preguntas cortas y frases de cortesía, sin números que yo no haya escrito
  Y si alguna frase no cumple, se descarta; si no queda ninguna pregunta, se usa una pregunta fija ("¿Me puedes contar qué sientes, desde cuándo y a quién le pasa?")

Escenario: Se responde cuando la indagación da seguridad
  Dado que el asistente me preguntó y yo respondí con más detalles
  Cuando el mejor registro llega al umbral para responder
  Entonces el asistente responde con evidencia verificada en ese turno

Escenario: Se deja de indagar si no hay avance
  Dado que en el turno anterior se indagó
  Cuando mi respuesta no hace subir el mejor puntaje ni mantiene la misma categoría entre los candidatos
  Y eso ocurre en dos turnos de indagación seguidos, o se alcanza el máximo de turnos de indagación (propuesta: 3)
  Entonces, si el mejor registro está sobre el umbral de evidencia actual (0,50), el asistente responde con evidencia verificada
  Y si no lo está, cierra con un mensaje honesto: no tiene información validada sobre eso, recomienda consultar con el personal de salud y ofrece hablar de otro tema
  Y el cierre es un texto fijo, sin llamar al modelo de lenguaje. Propuesta, pendiente de revisión clínica: "Con lo que me cuentas no encuentro información validada en la base del proyecto para orientarte sobre esto. Te recomiendo consultarlo con el personal de salud de tu EPS o centro de salud. Si tienes otra duda sobre el corazón, la presión arterial, el embarazo o tu bebé, con gusto te ayudo."

Escenario: Nada cercano desde el principio
  Cuando el mejor registro está por debajo del piso de indagación
  Entonces el asistente no indaga: muestra la abstención que pide más detalles (HU-02)
  Y si mi siguiente mensaje tampoco se acerca a nada, cierra con el mensaje honesto, sin más preguntas

Escenario: La persona pide orientación directamente
  Dado que el asistente está indagando
  Cuando escribo "¿qué hago?" o "dígame qué hago ya"
  Entonces, si el mejor registro supera el umbral de evidencia actual, el asistente responde con evidencia verificada sin más preguntas
  Y si no lo supera, cierra con el mensaje honesto

Escenario: Un tema nuevo reinicia la indagación
  Cuando el análisis decide que mi mensaje abre un hilo nuevo
  Entonces el conteo de turnos de indagación empieza de cero en ese hilo

Escenario: Modo de observación antes de activar
  Dado que INQUIRY_MODE es "observar"
  Cuando el asistente atiende un turno
  Entonces se comporta exactamente como antes de esta historia
  Y la traza registra qué modo habría elegido la regla y con qué señales, para calibrar los umbrales
  Y con INQUIRY_MODE "activo" la regla decide el turno; con "apagado" no se calcula

Escenario: Auditoría de la indagación
  Cuando reviso un chat en la interfaz de auditoría
  Entonces cada respuesta muestra su modo (responder, indagar o cerrar), el turno de indagación y las señales de la búsqueda
  Y en modo activo se ve que la regla decidió el turno ("aplicada") y qué preguntas se descartaron en la verificación

Escenario: Modo activo por defecto (fase 3, 2026-10-28)
  Dado que la fase 3 se verificó en el PC con INQUIRY_MODE "activo" (guion y métricas de utilidad)
  Cuando se fusiona a main
  Entonces el valor por defecto de INQUIRY_MODE pasa a "activo"
  Y "observar" y "apagado" siguen disponibles en el .env
```
Criterios de utilidad, que se miden en el PC con `pytest -m live` y el guion:
- porcentaje de indagaciones resueltas, es decir, las que terminan en una respuesta con evidencia **o en una alarma** detectada con los detalles que dio la persona (meta propuesta: ≥ 70 %; decisión de Nicolas Castillo Galeano del 2026-10-31);
- turnos de indagación promedio antes de responder (meta propuesta: ≤ 2);
- indagaciones perdidas, es decir, las que preguntaron y terminaron en el cierre honesto (meta propuesta: ≤ 20 %);
- cero afirmaciones de salud en los turnos de indagación.

Las metas las decide el equipo.

Estado: ✅ Aprobada como especificación (2026-10-27, Nicolas Castillo Galeano), con los registros *Indagar* como insumo opcional. Los umbrales son propuestas que se calibran en modo `observar`; las metas de utilidad se mantienen; el texto del cierre espera la revisión clínica. B-025, B-027 y B-028 ya están en `main`. ✅ Fase 2 (modo `observar`) verificada en el PC y fusionada a `main` el 2026-10-28; umbral para responder calibrado en 0,68. ✅ Fase 3 (`activo`) verificada en el PC el 2026-10-31 (en vivo 35/35, guion de 9 casos) y fusionada a `main`, con `INQUIRY_MODE=activo` por defecto. Métricas en vivo: 5 indagaciones, 4 resueltas (todas en alarma), 0 perdidas, 1,2 turnos. Pendiente: revisión clínica del cierre

---

### HU-13: Respuesta pertinente con selector de evidencia y redactor supervisor
**Como** gestante, cuidador o persona con un problema del corazón o la presión, **quiero** que el asistente responda específicamente lo que pregunto, con lo que puedo hacer ahora, **para** recibir una orientación que me sirva y no solo frases respaldadas que no aplican a mi caso.

Notas técnicas ([ADR 0019](../02-arquitectura/adr/0019-selector-de-evidencia-y-redactor-supervisor.md), propuesto): hoy una sola llamada elige la evidencia y redacta. Se separan en dos agentes con una tarea cada uno, coordinados por código determinista:
- el **selector** elige por id las frases que responden a la pregunta y aplican al caso, y da un veredicto (`responde`, `parcial`, `no_responde`). Como elige ids, no puede inventar texto;
- el **redactor supervisor** recibe solo esas frases y escribe la respuesta: primero la respuesta directa, luego lo aplicable en el momento y la remisión al final.

La verificación del ADR 0010 no cambia de regla. Las alarmas se evalúan antes y el selector nunca las ve ni las quita (ADR 0004). `EVIDENCE_SELECTION_MODE` admite `apagado`, `observar` y `activo`. Los escenarios marcados *(por decidir)* dependen de los puntos abiertos del ADR 0019.

```gherkin
Escenario: Modo de observación antes de activar (paso 1.1)
  Dado que EVIDENCE_SELECTION_MODE es "observar"
  Cuando un turno va a mostrar evidencia con al menos un registro "Solucionar"
  Entonces el asistente responde exactamente como antes de esta historia
  Y la traza registra el veredicto, las frases ofrecidas y las seleccionadas, los avisos omitidos y que no se aplicó
  Y con "apagado" no se hace la llamada del selector

Escenario: El selector solo elige frases de la base (paso 1.1)
  Dado que la evidencia tiene registros "Solucionar"
  Cuando se numeran sus frases
  Entonces cada frase tiene un id como "E2.3" y las preguntas de los registros no se ofrecen
  Y el esquema limita "selected" a esos ids
  Y un id que no existe o un JSON inválido cuentan como fallo del selector

Escenario: Si el selector falla, la persona no lo nota (paso 1.1)
  Cuando la llamada del selector falla
  Entonces el turno se resuelve con el flujo actual, sin error para la persona
  Y la traza registra el fallo

Escenario: El selector no corre donde no hay evidencia que mostrar (paso 1.1)
  Cuando el turno es una urgencia inmediata nueva, conversacional, fuera de alcance, de indagación, de abstención o de cierre
  O la evidencia no tiene registros "Solucionar"
  Entonces no se llama al selector

Escenario: Una frase que depende de la anterior no queda suelta (paso 1.1, por decidir)
  Cuando el selector elige una frase que empieza con un marcador de continuación ("eso", "en ese caso")
  Entonces también se incluye la frase anterior del mismo registro

Escenario: La respuesta atiende primero lo que pregunto (paso 1.2)
  Dado que EVIDENCE_SELECTION_MODE es "activo"
  Y el selector dijo "responde" con las frases elegidas
  Cuando el redactor escribe la respuesta
  Entonces primero responde la pregunta, luego dice lo aplicable en el momento y al final la remisión, en lenguaje claro
  Y solo usa las frases seleccionadas, cada frase de salud con su cita
  Y la verificación del ADR 0010 se hace contra las frases seleccionadas

Escenario: Lo que no aplica no aparece (paso 1.2)
  Dado que pregunto por un dolor en el brazo y la evidencia ofrecida incluye un registro sobre la aorta
  Cuando el selector no elige ese registro
  Entonces la respuesta no menciona la aorta ni síntomas que no conté

Escenario: Un aviso de atención no se pierde (paso 1.2, por decidir con el equipo clínico)
  Cuando el selector elige un registro que tiene un aviso de atención
  Entonces el aviso se agrega a las frases seleccionadas, aunque el selector no lo haya elegido
  Y la regla para los avisos de los registros no elegidos se decide con lo medido en modo observar

Escenario: Si la redacción no se verifica (paso 1.2)
  Cuando una frase citada no está respaldada por las frases seleccionadas
  Entonces se muestra el texto literal de las frases seleccionadas y reforzadas, sin preguntas
  Y esas frases salen de todos los registros elegidos, en el orden del selector

Escenario: Un registro que supone datos que no di no se muestra (paso 1.2)
  Dado que EVIDENCE_SELECTION_MODE es "activo"
  Cuando el selector evalúa un registro como "en_parte", porque supone datos que no di
  Entonces sus frases no se muestran
  Y el turno sigue como si la evidencia no respondiera
  Y con una urgencia en curso sí se muestran las acciones generales que eligió, sin agregar sus avisos

Escenario: Un registro ajeno se descarta aunque se haya elegido (paso 1.2)
  Cuando el selector evalúa un registro como "no"
  Entonces el código descarta sus frases

Escenario: La evidencia no responde (paso 1.2)
  Dado que INQUIRY_MODE y EVIDENCE_SELECTION_MODE son "activo"
  Cuando el selector dice "no_responde" o no selecciona ninguna frase
  Entonces no se muestra esa evidencia
  Y si reporto síntomas, no hice un pedido directo y quedan turnos de indagación, el asistente indaga
  Y si no, se abstiene o cierra con el mensaje honesto

Escenario: Las alarmas siguen primero (paso 1.2)
  Dado que hay una alarma prioritaria nueva
  Cuando el selector dice "no_responde"
  Entonces se muestra solo el mensaje fijo de la alarma
  Y si dice "responde" o "parcial", el mensaje fijo va con la respuesta, sin preguntas

Escenario: Acompañar una urgencia recordada (paso 1.2)
  Dado que se recuerda una urgencia inmediata (B-030)
  Cuando corre el selector
  Entonces selector y redactor reciben el contexto URGENCIA EN CURSO
  Y si dice "no_responde", queda solo el recordatorio
  Y nunca se hace una pregunta

Escenario: Responder e indagar (paso 1.3)
  Dado que INQUIRY_MODE y EVIDENCE_SELECTION_MODE son "activo"
  Y hay un registro "Solucionar" con similitud de 0,50 o más
  Y reporto síntomas, sin pedido directo, y quedan turnos de indagación
  Cuando la evidencia no es clara para responder o el selector dice "parcial"
  Entonces el asistente muestra la respuesta verificada y una sola pregunta para afinar el caso
  Y el turno cuenta como turno de indagación
  Y si la pregunta no pasa la verificación o falla su llamada, se muestra solo la respuesta y el turno no cuenta como indagación
  Y si el selector falla o no deja frases visibles, el asistente solo indaga

Escenario: Con pedido directo no se pregunta (paso 1.3)
  Cuando escribo "¿qué hago?" o hago una pregunta de información
  Y el selector dice "parcial"
  Entonces el asistente responde sin hacer preguntas

Escenario: Auditoría de la selección
  Cuando reviso un chat en la interfaz de auditoría, en la consola o en la exportación de trazas
  Entonces veo el veredicto, las frases ofrecidas y seleccionadas, los avisos agregados y omitidos y si se aplicó
```
Compuertas, que se verifican en el PC:
- **Paso 1.1:** en `observar`, comparar con la línea base del ADR 0019 qué habría elegido el selector en ardor con reflujo, presión alta, DASH y sangrado (en brazo y pecho pesado no corre). Es obligatorio que en "¿qué hago mientras llego?" con sangrado no elija las instrucciones de una convulsión. Si no elige bien, no se construye el redactor.
- **Pasos 1.2 y 1.3:** con `activo`, `pytest -m live` completo, un guion nuevo y sin regresiones en alarmas. Si sale bien, `activo` pasa a ser el valor por defecto y se fusiona.

Estado: ✅ Aceptada (ADR 0019 aceptado el 2026-11-02 por decisión del equipo; pasos 1.1 a 1.3 verificados en el PC y en `main`, con `EVIDENCE_SELECTION_MODE=activo` por defecto). Pendiente: revisar el resultado con el líder del proyecto. Historial: paso 1.1 verificado en el PC ([guion](../08-despliegue/prueba-selector-observar.md)). Paso 1.2 verificado en el PC ([guion](../08-despliegue/prueba-selector-activo.md)) y activo por defecto por decisión del equipo (2026-11-02). Paso 1.3 verificado en el PC el 2026-11-06 ([guion](../08-despliegue/prueba-responder-e-indagar.md)): alarmas sin preguntas, abstención sin pedir síntomas ante preguntas de información, sin preguntas repetidas y `pytest -m live` 38 de 39 (falla segura del selector en urgencias, ajena al paso). Limitación: responder e indagar no se activó en el guion, porque la base tiene pocos registros que orienten sobre 0,50 en esos casos.

### HU-15: Informe de vacíos de la base para el equipo clínico
**Como** integrante del equipo clínico, **quiero** saber qué preguntas de salud no pudo orientar el asistente, **para** decidir qué contenido agregar a la base de conocimiento.

**Qué es un vacío:** un turno de salud, dentro del alcance, en el que la persona no recibió orientación: la abstención ("No tengo información validada…") o el cierre honesto de la indagación. No cuentan los saludos, los mensajes fuera de alcance, los turnos en que el asistente solo preguntó, las alarmas ni las respuestas en texto literal, porque la información sí existía.

**Qué entrega:** `scripts/report_gaps.py` lee la base en solo lectura y escribe un informe Markdown agrupado por categoría de la base, con la consulta de búsqueda de cada caso, cuántas veces apareció, el motivo, la mejor similitud y los registros que el selector descartó con lo que suponían.

```gherkin
Escenario: Una abstención aparece en el informe
  Dado un turno de salud que terminó en abstención
  Cuando ejecuto el informe
  Entonces aparece en su categoría, con su consulta de búsqueda, la mejor similitud y el motivo "sin información"

Escenario: Un cierre de indagación aparece en el informe
  Dado un hilo en que la indagación terminó en el cierre honesto
  Entonces ese turno aparece con el motivo "cierre de la indagación"

Escenario: Lo que no es un vacío no aparece
  Cuando el turno fue un saludo, fuera de alcance, una pregunta del asistente, una alarma o una respuesta verificada
  Entonces no aparece en el informe

Escenario: El selector descartó un registro
  Dado que el selector evaluó un registro como "no" o "en_parte"
  Entonces el informe muestra el inicio del registro y lo que suponía y la persona no dijo

Escenario: Sin datos personales
  Entonces el informe no muestra el mensaje de la persona, ni su teléfono, ni su identificador: solo la consulta de búsqueda reformulada por el análisis

Escenario: Por fechas
  Cuando ejecuto el informe con --since "2026-11-01 00:00"
  Entonces solo incluye las respuestas desde esa fecha
```

Fuera de esta versión: la orientación de urgencia que no se envió (B-034), cuyo motivo solo queda en el registro de la aplicación y no en una traza. El informe no decide qué agregar: eso lo decide el equipo clínico.

Riesgo: la consulta de búsqueda la reformula el análisis a partir del mensaje; si una persona escribe un dato personal en un síntoma, podría colarse. Hay que revisar el informe antes de compartirlo fuera del equipo.

Estado: ✅ Aprobada por Santiago Silva (2026-11-06). Verificada en el PC de pruebas el 2026-11-06 con la base real: 4 turnos en 2 categorías, sin datos personales. Mejora pendiente: el informe identifica cada registro descartado por su primera frase, que fuera de contexto puede confundir (p. ej., un aviso de urgencias); mostrar la pregunta del registro exige guardarla en la traza.

### HU-19: Escalamiento al profesional de salud cuando no hay evidencia
> Numerada HU-16 al escribirse (2026-11-22). Como ese número ya era de la vista ciudadana, el 2026-11-28 pasó a HU-19 (ADR 0024 y 0025, antes 0022 y 0023 de la rama de Santiago).

**Como** persona que consulta, **quiero** que un profesional de salud revise mi pregunta cuando el asistente no tiene información validada, **para** recibir una respuesta en el mismo chat.
**Como** profesional de salud, **quiero** ver un resumen del caso y una sugerencia de respuesta, **para** aprobarla, modificarla o hablar directamente con la persona sin exponer mi número.

Decisiones del usuario (2026-11-22): el número de WhatsApp se guarda solo mientras el caso está abierto, máximo 24 h (ADR 0025); la sugerencia es un borrador del modelo marcado "sin respaldo de la base"; el profesional entra con una clave única del `.env` y el portal sigue solo en el propio equipo; mientras espera, la persona recibe un aviso de que lo revisa un profesional. Diseño en el ADR 0024.

```gherkin
Antecedentes:
  Dado que ESCALATION_MODE es "activo"

Escenario: Un turno sin evidencia pasa al profesional
  Dado que la base no tiene información para mi consulta de salud
  Cuando envío el mensaje
  Entonces recibo el aviso de que un profesional de salud revisará mi consulta y me responderá en este mismo chat
  Y el aviso me indica acudir a un servicio de salud si empeoro
  Y se abre un caso con el resumen clínico de mi consulta

Escenario: Un segundo vacío no abre otro caso
  Dado que ya tengo un caso abierto
  Cuando hago otra consulta sin evidencia
  Entonces recibo un recordatorio de que mi consulta sigue en revisión
  Y se usa el mismo caso

Escenario: Una alarma nunca escala
  Cuando mi mensaje activa una alarma
  Entonces recibo el aviso fijo de inmediato, como hoy
  Y no se abre ningún caso

Escenario: Lo que no es un vacío no escala
  Cuando el turno fue un saludo, fuera de alcance, una pregunta del asistente o una respuesta verificada
  O cuando el buscador no estaba disponible
  Entonces no se abre ningún caso

Escenario: El profesional ve el caso
  Dado que soy profesional y entré al apartado del médico con la clave
  Cuando abro un caso pendiente
  Entonces veo el resumen clínico, la conversación y un borrador marcado "sin respaldo de la base"
  Y el borrador nunca se envía sin mi acción
  Y si el borrador falla, puedo escribir la respuesta desde cero

Escenario: Nota del modelo para el profesional (2026-11-23)
  Dado que pedí el borrador de un caso
  Entonces veo, aparte del borrador, una nota solo para mí con posibles explicaciones a considerar, qué preguntar o confirmar y qué signos de alarma descartar
  Y la nota está marcada "sin respaldo de la base" y "no se envía"
  Y la nota nunca llega a la persona, ni al aprobar el borrador ni al enviar mi versión

Escenario: Regenerar el borrador (2026-11-23)
  Dado que un caso abierto ya tiene borrador
  Cuando pulso "Regenerar borrador"
  Entonces el borrador y la nota se reemplazan por unos nuevos
  Y si el modelo falla, veo un aviso y se conservan el borrador y la nota anteriores

Escenario: Aprobar
  Cuando apruebo el borrador
  Entonces la persona lo recibe en su chat como mensaje de un "Profesional de salud"
  Y el caso se cierra

Escenario: Modificar
  Cuando edito el borrador y lo envío
  Entonces la persona recibe mi texto, no el borrador
  Y el caso se cierra

Escenario: Contacto directo
  Cuando abro el contacto directo
  Entonces los mensajes nuevos de la persona me llegan sin pasar por el asistente
  Y mis mensajes le llegan en el mismo chat, sin mostrar mi número
  Y cuando cierro el contacto, el asistente vuelve a responder en el siguiente mensaje

Escenario: Las alarmas siguen durante el contacto directo
  Dado que estoy en contacto directo con la persona
  Cuando ella escribe un mensaje que activa una alarma
  Entonces recibe el aviso fijo de inmediato
  Y la alerta queda registrada en el caso

Escenario: Sin clave no hay apartado del médico
  Cuando entro sin la clave correcta, o CLINICIAN_ACCESS_KEY está vacía
  Entonces no veo ningún caso

Escenario: El caso vence
  Dado que pasaron 24 h desde el último mensaje de la persona
  Entonces el caso queda vencido
  Y el profesional ve que la ventana se cerró y no puede enviar

Escenario: El número de WhatsApp no se conserva
  Cuando el caso se cierra o vence
  Entonces la dirección de WhatsApp de la persona se borra de la base
  Y el número nunca aparece en el portal, la auditoría ni los registros
```

Fuera de alcance: avisar al profesional cuando llega un caso (B-016), cuentas por profesional, plantillas de WhatsApp para escribir después de 24 h y el uso con personas reales sin consentimiento (HU-01).

Estado: 📝 Propuesta (2026-11-22), pendiente de revisión del equipo y del equipo clínico. Fases: 0 especificación, 1 dominio y creación del caso, 2 apartado del médico (aprobar y modificar), 3 contacto directo, 4 WhatsApp, 5 cierre. 🔄 Fase 1 implementada (2026-11-22): aviso de espera, un caso por persona y las exclusiones (alarmas, buscador no disponible). 🔄 Fase 2 implementada (2026-11-22): apartado `/medico` con la clave, resumen, conversación, borrador marcado, aprobar y modificar en chats de consola y web. 🔄 Fase 3 implementada (2026-11-22): contacto directo en chats de consola y web; las alarmas por palabras clave siguen saliendo durante el contacto. 🔄 Fase 4 implementada (2026-11-22): WhatsApp por el número del proyecto, con la dirección temporal del caso (ADR 0025). 🔄 Fase 5 (2026-11-22): guía del profesional y guion de prueba. **Falta verificar todo en el PC** con [el guion](../08-despliegue/prueba-escalamiento.md) antes de fusionar a `main`.
