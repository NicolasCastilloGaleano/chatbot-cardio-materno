# Requisitos no funcionales

*Última actualización: 2026-12-01*

| ID | Categoría | Requisito | Verificación |
|---|---|---|---|
| RNF-01 | Seguridad clínica | La detección de alarmas no depende del LLM (reglas deterministas) | Pruebas unitarias del dominio |
| RNF-02 | Privacidad | No se envía PII al LLM; los datos personales se cifran en reposo | Pruebas + revisión de código |
| RNF-03 | Disponibilidad | Healthcheck `/health` en la API | Prueba de integración |
| RNF-04 | Rendimiento | Respuesta del bot en 15 s o menos (p50, ADR 0011). No se cumple: un turno con evidencia y selector tarda entre 75 y 85 s en el PC de pruebas | Línea `[tiempos …]` en la consola y `trace.timings`; luego en Telegram/WhatsApp |
| RNF-05 | Usabilidad / pertinencia cultural | Lenguaje sencillo y comunitario, validado con la Fundación (actividad 2.5) | Pruebas con usuarios |
| RNF-06 | Mantenibilidad | Arquitectura hexagonal; funciones ≤ 25 líneas; ruff/mypy sin errores | CI |
| RNF-07 | Portabilidad | Ejecutable en Docker | `docker compose up` |
| RNF-08 | Trazabilidad | Interacciones registradas de forma anonimizada para métricas | Revisión del modelo de datos |
| RNF-09 | Seguridad | Secretos en variables de entorno, HTTPS en el despliegue, validación de entradas | Revisión + CI |
| RNF-10 | Trazabilidad de la evidencia | Cada respuesta registra la evidencia ofrecida, la citada y los tiempos por etapa | `trace` en el JSON del hilo |
