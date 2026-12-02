# Flujo conversacional general (borrador)

*Última actualización: 2026-12-01*

Este flujo corresponde a la máquina de estados que se implementará en `application/`. Cualquier cambio en los estados o las transiciones debe reflejarse aquí **y** en el BPMN (`../bpmn/`).

```mermaid
stateDiagram-v2
    [*] --> Bienvenida
    Bienvenida --> Consentimiento: muestra aviso de teleorientación
    Consentimiento --> SeleccionTema: acepta
    Consentimiento --> Fin: no acepta
    SeleccionTema --> Conversacion: materno-infantil / cardiovascular
    Conversacion --> EvaluacionAlarma: cada mensaje
    EvaluacionAlarma --> Alerta: signo de alarma (regla determinista)
    EvaluacionAlarma --> Orientacion: sin alarma
    Alerta --> RutaAtencion
    RutaAtencion --> Conversacion
    Orientacion --> Conversacion
    Conversacion --> Fin: el usuario termina
    Fin --> [*]
```

Todos los temas (embarazo, posparto, recién nacido, menor de 5 años y riesgo cardiovascular) usan el mismo flujo. No hay subflujos implementados por tema.

## Turno implementado (HU-06 + HU-03/04 + HU-02; ADR 0006, 0007, 0008)
Este es el comportamiento **actual** del prototipo. El diagrama de estados de arriba es el objetivo e incluye etapas que aún no existen, como el consentimiento.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant S as ConversationService
    participant A as Reglas de alarma
    participant L1 as Agente · análisis
    participant K as RAG (KnowledgeRetriever)
    participant L2 as Agente · respuesta
    participant R as ThreadRepository (JSON)
    U->>S: mensaje
    S->>A: filtro 1 (texto original)
    alt urgencia inmediata
        S-->>U: mensaje fijo 🚨 (sin LLM, sin RAG)
    else prioritaria o ninguna
        S->>L1: prompt de análisis + JSON del hilo + últimos N mensajes + mensaje (SIN evidencia)
        L1-->>S: {thread_action, domain, summary, reported_symptoms, reported_signs, search_query, scope, scope_reason}
        S->>A: filtro 2 (cada síntoma de reported_symptoms + códigos de reported_signs)
        Note over S,A: ADR 0018: una regla ya avisada en el hilo que continúa no se repite;<br/>se antepone un recordatorio corto a la respuesta y el turno sigue
        alt urgencia inmediata nueva en el hilo
            S-->>U: mensaje fijo 🚨 (sin RAG, sin llamada 2)
        else sin alarma y scope = fuera_de_alcance (todo el mensaje es ajeno)
            S-->>U: mensaje fijo de alcance (sin RAG, sin llamada 2, NO se registra)
        else sin alarma y scope = conversacional (saludo, gracias)
            S->>L2: prompt de respuesta + MENSAJE CONVERSACIONAL (sin RAG)
            L2-->>S: {reply}
            S-->>U: saludo / presentación del servicio (nunca abre un hilo; sin hilo activo NO se registra)
        else en alcance (o con alarma prioritaria)
            S->>K: consulta = search_query (o mensaje + resumen + síntomas si viene vacía), en el dominio del análisis; si es insuficiente, se repite en los dos dominios (domain_fallback). Con INQUIRY_MODE observar y sin alarma nueva, la regla de indagación (HU-11) registra en trace.inquiry qué modo elegiría, sin cambiar la respuesta. Con INQUIRY_MODE activo decide el turno: responder (evidencia), indagar (preguntas verificadas; si hay un registro Solucionar sobre el umbral y el selector está activo, puede responder e indagar), abstenerse o cerrar (textos fijos). Con una urgencia inmediata ya avisada no se indaga y se quitan las preguntas (B-030)
            K-->>S: evidencia [E1..E3] o insuficiente / no disponible
            alt insuficiente o no disponible
                S-->>U: abstención fija (o solo el mensaje ⚠️ si hay prioritaria), SIN llamada 2. Con ESCALATION_MODE activo y sin alarma, la abstención o el cierre se reemplazan por el aviso de espera y se abre un caso para el profesional (HU-19)
            else suficiente
                opt EVIDENCE_SELECTION_MODE observar o activo, y hay registros Solucionar (HU-13)
                    S->>L1: prompt del selector + caso + últimos N mensajes + FRASES numeradas + mensaje
                    L1-->>S: {records, verdict, selected}: con observar, solo va a la traza
                end
                Note over S: Con activo, el redactor recibe solo las frases visibles. Sin frases visibles: alarma o recordatorio solos, indagar, abstención o cierre
                S->>L2: prompt de respuesta + caso + últimos N mensajes + EVIDENCIA + mensaje
                L2-->>S: {sentences: [{text, evidence_id ∈ ofrecidas ∪ "ninguna"}]}
                S->>S: verificación determinista (domain/grounding.py); si una frase citada no está respaldada → texto literal del registro, solo con sus frases pertinentes y los avisos (B-028)
                opt responder e indagar (HU-13, paso 1.3): regla de indagación activa, sin alarma ni pedido directo, con turnos disponibles
                    S->>L2: prompt de indagación + caso + lo ya respondido + CANDIDATOS
                    L2-->>S: {sentences}: se conserva solo una pregunta verificada; si no hay, queda la respuesta sola
                end
                S-->>U: (mensaje fijo ⚠️ si prioritaria) + respuesta verificada (+ una pregunta)
            end
        end
    end
    S->>R: actualizar o abrir hilo · mensajes con thread_id y trace · alertas (una urgencia de otro dominio abre un hilo de su dominio)
    Note over U,S: "salir" → se cierra el hilo activo
```

## Chat continuo por WhatsApp (HU-09; ADR 0014 y 0015)
En WhatsApp no hay sesiones: cada persona tiene un solo chat, y en él los hilos se abren y se cierran. El turno del agente es **el mismo** de la sección anterior; antes y después se agregan los pasos propios del canal.

```mermaid
flowchart TD
    A[Notificación de Meta] --> B{¿Firma válida?}
    B -- No --> B1[401, se descarta]
    B -- Sí --> C[Encolar y responder 200]
    C --> D[Resolver usuario por hash del número<br/>crearlo si es nuevo]
    D --> E{¿Mensaje ya registrado?}
    E -- Sí --> E1[Ignorar: reenvío de Meta]
    E -- No --> F[Marcar leído + escribiendo…]
    F --> G{¿Es texto?}
    G -- No --> G1[Aviso: solo texto · estado ignorado]
    G -- Sí --> H{¿Hilo abierto inactivo<br/>más de THREAD_IDLE_TIMEOUT_HOURS?}
    H -- Sí --> H1[Cerrar el hilo]
    H -- No --> I
    H1 --> I[ConversationService del usuario<br/>con su hilo abierto o sin hilo]
    I --> J[Turno del agente, igual que en la consola]
    J -- tarda más de 10 s --> J1[Aviso: estoy revisando]
    J -- error del modelo sin alarma --> K1[Mensaje de error · estado fallido]
    J --> K[Dividir en partes ≤ 4096 y enviar · estado respondido]
```

- **Un hilo abierto por persona.** Dentro del chat, el análisis decide `continuar` o `nuevo`, como en la consola. Además, la inactividad cierra el hilo, lo que equivale a escribir "salir".
- **Sin mezcla de personas:** el agente solo ve el hilo de quien escribió (repositorio acotado por usuario).
- **Orden:** una cola con un trabajador procesa los mensajes en orden de llegada.

### Contacto directo con el profesional (HU-19, fase 3; ADR 0024)
El ciclo completo del caso está en [flujo-escalamiento.md](flujo-escalamiento.md).

Si la persona tiene un caso `en_contacto`, el turno es otro:
1. Corre el filtro 1 de alarmas, como siempre.
2. Sin alarma: el mensaje se guarda en el hilo del caso y **no se llama a ningún modelo**; la persona no recibe respuesta del asistente (`relayed`). Con alarma: recibe el aviso fijo de inmediato y la alerta queda en el hilo.
3. El vencimiento del caso se renueva.

El filtro 2 no corre durante el contacto (riesgo aceptado en el ADR 0024). Cuando el profesional cierra el contacto, el siguiente mensaje vuelve al turno normal.
