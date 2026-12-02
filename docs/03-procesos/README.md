# Procesos

- `flujos/`: diagramas de flujo y de estados en Mermaid (se renderizan en GitHub). Son la fuente del comportamiento conversacional.
- `bpmn/`: modelos BPMN 2.0 (`.bpmn`) del proceso de teleorientación con sus actores (usuario, asistente, equipo de salud, DTS). Se editan en https://demo.bpmn.io y se exporta un `.svg` con el mismo nombre.

| Proceso | Flujo | BPMN | Estado |
|---|---|---|---|
| Atención conversacional general (incluye el turno con hilos, HU-06) | [flujo-conversacional.md](flujos/flujo-conversacional.md) | BPMN-01, BPMN-02 y BPMN-04 de la entrega (Anexos/Diagramas/BPMN). Pendiente: incluir el consentimiento, que está apagado por defecto | Borrador + turno implementado |
| Turno con análisis, RAG y respuesta (HU-02) | [flujo-conversacional.md](flujos/flujo-conversacional.md) (sección "Turno implementado") | Incluido en `gestion-alerta.bpmn` (rama no urgente) | Implementado |
| Gestión de alerta por signos de alarma (HU-03/04) | [gestion-alerta.md](flujos/gestion-alerta.md) | [gestion-alerta.bpmn](bpmn/gestion-alerta.bpmn) (el `.svg` es BPMN-03 de la entrega) | Implementado |
| Escalamiento al profesional de salud (HU-19) | [flujo-escalamiento.md](flujos/flujo-escalamiento.md) | [escalamiento-profesional.bpmn](bpmn/escalamiento-profesional.bpmn) | Implementado; falta la prueba en el PC |
| Ruta de atención por municipio (HU-05) | Pendiente | Pendiente | ⏳ Depende de la DTS |
