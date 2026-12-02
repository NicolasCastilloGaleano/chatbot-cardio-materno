# Glosario

*Última actualización: 2026-12-01 (términos de la vista ciudadana, el consentimiento, el acceso a la atención y el escalamiento)*

Incluye términos técnicos, clínicos y **expresiones comunitarias** que el asistente debe entender (pertinencia cultural).

| Término | Definición |
|---|---|
| Teleorientación | Información y consejería en salud a distancia, sin diagnóstico ni tratamiento (Res. 2654/2019) |
| Signo de alarma | Síntoma o situación que exige atención médica urgente |
| Urgencia inmediata | Severidad de una regla de alarma: el asistente solo muestra el mensaje fijo de acudir a urgencias o llamar al 123 |
| Consulta prioritaria | Severidad de una regla de alarma: mensaje fijo de pedir cita pronto, seguido de la orientación |
| Filtro 1 / Filtro 2 | Revisión de las reglas de alarma sobre el texto del usuario (1) y sobre los síntomas que reporta el agente (2) |
| RAG | Generación aumentada por recuperación: el agente responde con registros recuperados de la base de conocimiento |
| Evidencia | Registros de la base que superan el umbral de similitud y se entregan al agente con etiquetas [E1], [E2]… |
| Embedding | Vector numérico que representa un texto; textos parecidos tienen vectores cercanos |
| Llamada de análisis / de respuesta | Las dos consultas al agente en cada turno: la primera (sin evidencia) decide hilo, resumen y síntomas; la segunda redacta con evidencia |
| Alcance | Si un mensaje pertenece al servicio: `en_alcance`, `conversacional` (saludos) o `fuera_de_alcance` (todo el mensaje es ajeno) |
| Hilo | Conversación sobre una misma consulta o caso, con su resumen (HU-06) |
| Ruta de atención | Camino institucional para recibir atención (p. ej., RIAS materno‑perinatal) |
| RIAS | Rutas Integrales de Atención en Salud (MinSalud) |
| HEARTS | Iniciativa OPS/OMS para el manejo del riesgo cardiovascular en atención primaria |
| CV / MI | Cardiovascular / materno‑infantil |
| ASC | Apropiación Social del Conocimiento |
| DTS | Dirección Territorial de Salud de Caldas |
| Puerto | Interfaz de la capa de aplicación que define lo que el núcleo necesita del exterior |
| Adaptador | Implementación concreta de un puerto (Telegram, LLM, base de datos, etc.) |
| ADR | Architecture Decision Record: registro de una decisión de arquitectura |
| Expresiones locales | Formas de describir los síntomas en las comunidades de Caldas. Hay ejemplos provisionales en `knowledge/alarm_rules.json`; pendiente: recogerlas y validarlas con las comunidades |
| Vista ciudadana | Página `/` de la interfaz web local: la conversación propia de una persona, sin trazas ni chats de otros canales (HU-16, ADR 0022) |
| Vista del equipo | Página `/equipo`: auditoría de los chats de todos los canales y bandeja de alertas (HU-10, HU-17) |
| Consentimiento | Aceptación del aviso de teleorientación y del tratamiento de datos antes de ser atendida; con `CONSENT_MODE=requerido`, sin aceptar no se procesa ni se guarda nada (HU-01) |
| Autorización para informes | Permiso aparte y opcional para contar los códigos de acceso a la atención en informes agregados; no condiciona la atención (ADR 0023) |
| Minimización | Reemplazo de teléfonos, correos, documentos, direcciones y nombres por una marca antes de las reglas, del modelo y del guardado (`domain/privacy.py`) |
| Procedencia | Lote, revisión y fuentes de cada registro de la base (`knowledge/kb/provenance.json`) |
| Datos de acceso a la atención | Barreras, afiliación y pasos de la cascada del colesterol que la persona declara, como códigos cerrados que nunca cambian la alarma ni la ruta (HU-18) |
| Caso escalado | Consulta sin evidencia y sin alarma que pasa a un profesional de salud con un resumen clínico; estados: pendiente, en_contacto, aprobada, modificada, cerrada, expirada (HU-19, ADR 0024) |
| Borrador marcado | Sugerencia de respuesta que escribe el modelo para el profesional, marcada "sin respaldo de la base"; solo llega a la persona si el profesional la aprueba o la modifica |
| Contacto directo | Conversación entre la persona y el profesional en el mismo chat, sin llamar al modelo; el filtro 1 de alarmas sigue activo |
| Dirección temporal | Número de WhatsApp de la persona guardado solo mientras su caso está abierto, para que responda el profesional; se borra al cerrar o vencer (ADR 0025) |
