# Sprint 1: prototipo por consola

*Última actualización: 2026-12-01*

| Campo | Valor |
|---|---|
| Fechas | 2026-10-09 → 2026-10-12 (cierre de HU-02 y HU-07, según la bitácora) |
| Objetivo | Prototipo funcional por consola para la demo: conversación con el LLM local, hilos con resumen y alarmas deterministas |
| Equipo activo | Nicolas Castillo Galeano (desarrollo y verificación). Juan Felipe Montanchez Botina y Santiago Silva Guarnizo se unen más adelante |

## Sprint Backlog
| Ítem | HU | Estado | Delegado a IA | Verificación humana |
|---|---|---|---|---|
| B-001 Estructura, reglas y documentación base | — | ✅ | Claude Code | Nicolas revisó AGENTS.md y los ADR |
| B-012 Chat por consola con Ollama | HU-00 | ✅ | Claude Code | Prueba en el PC de pruebas |
| B-013 Hilos conversacionales con resumen | HU-06 | ✅ | Claude Code | Guion en el PC de pruebas |
| B-004 / B-005 Alarmas deterministas (doble filtro) | HU-03, HU-04 | ✅ (técnico) | Claude Code (código y borrador PROVISIONAL de reglas) | Pruebas + PC de pruebas; **validación clínica pendiente** |
| Auditoría de lineamientos + CI | — | ✅ |
| B-020 Control de alcance por intención | HU-07 | ✅ | Claude Code (código, prompts v2) | Pruebas + punta a punta simulada; `pytest -m live` en verde (2026-10-10); guion manual en el PC de pruebas (2026-10-11/12) ✅ |
| B-008 RAG + separación análisis/respuesta | HU-02 | ✅ | Claude Code (código, exportación de la base, prompts) | Pruebas + punta a punta simulada; `pytest -m live` en verde, sonda 16/16 (2026-10-10); respuesta verificada (ADR 0010), `pytest -m live` 24/24 y guion (2026-10-12) ✅ | Claude Code | Revisión de Nicolas |

## Planning: decisiones del equipo (no delegadas)
- Stack Python + FastAPI y arquitectura hexagonal (ADR 0001, 0002).
- Canales progresivos: consola → Telegram → WhatsApp (ADR 0003).
- Ollama local con `mistral-small3.1:24b` (ADR 0005).
- Hilos con resumen y persistencia en archivos JSON (ADR 0006).
- `current_focus` diferido (B-014); doble filtro de alarmas con `reported_symptoms` (propuesta de Nicolas).

## Review
No se registraron la fecha ni los asistentes. El 2026-10-12, Nicolas Castillo Galeano verificó en el PC de pruebas el prototipo por consola, con hilos, alarmas y respuestas verificadas (bitácora).

## Retrospectiva (la completa el equipo)
> Respuestas tomadas de la bitácora el 2026-12-01. No hay un acta de la reunión; el equipo debe revisarlas.

> Los lineamientos piden revisar explícitamente qué usos de IA funcionaron, cuáles generaron riesgo y qué se ajustará.

| Pregunta | Respuesta |
|---|---|
| ¿Qué usos de IA funcionaron bien? | Generar código, pruebas y documentación por incrementos, con una verificación en cada uno. Comparar modelos con los mismos casos ayudó a elegirlos (ADR 0011) |
| ¿Qué usos de IA generaron riesgo o retrabajo? | Las pruebas manuales encontraron alarmas coloquiales sin detectar, consejos sin respaldo y avisos suavizados. El catálogo de alarmas se redactó con IA y sigue sin validación clínica |
| ¿Qué ajustaremos en el siguiente sprint? | Se agregaron la verificación de cada frase con abstención (ADR 0010) y los códigos cerrados de alarma (ADR 0012), y se probó con el modelo real |

Insumos sugeridos (de la bitácora): la IA generó código, pruebas y documentación con verificación humana en cada incremento. El hook documental mantuvo el CHANGELOG y la bitácora al día. La primera auditoría encontró desactualizaciones menores en los README y la falta de CI, y ya se corrigieron.
