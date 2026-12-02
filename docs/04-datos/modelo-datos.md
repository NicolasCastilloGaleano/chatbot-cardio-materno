# Modelo de datos

*Última actualización: 2026-10-18 (esquema v2, HU-10)*

## 1. Implementado (HU-06, HU-03/04): hilos, mensajes y alertas en archivos JSON
Persistencia temporal en `data/threads/<thread_id>.json` (ADR 0006): un archivo por hilo, con sus mensajes embebidos. Detalle de los campos en el [diccionario de datos](diccionario-datos.md).

```mermaid
erDiagram
    THREAD ||--o{ MESSAGE : contiene
    THREAD ||--o{ ALERT : registra
    THREAD {
        uuid id PK
        enum domain "materno_infantil | cardiovascular | ninguno"
        string summary
        enum status "abierto | cerrado"
        datetime created_at
        datetime updated_at
    }
    MESSAGE {
        uuid thread_id FK
        enum role "user | assistant"
        text content
        datetime created_at
    }
    ALERT {
        list rule_ids "RN-MI-xx / RN-CV-xx"
        enum severity "urgencia_inmediata | consulta_prioritaria"
        enum origin "usuario | agente"
        datetime created_at
    }
```

Cada mensaje del asistente puede llevar un objeto `trace` (síntomas, evidencia, citas, tiempos y verificación del respaldo). La base de conocimiento (`KNOWLEDGE_ENTRY`) es un archivo versionado (`knowledge/kb/entries.jsonl`) y la traza la referencia por `entry_id`.

Las reglas de alarma no se persisten como entidad: son un catálogo versionado (`knowledge/alarm_rules.json`) y las alertas guardan sus `rule_ids`.

## 2. Implementado (HU-09, fase 2): usuarios e hilos por usuario en SQLite
Base `DATABASE_PATH` (por defecto `data/cardio_materno.db`, ignorada por git), esquema versionado con `PRAGMA user_version` (ADR 0015). Adaptadores en `adapters/outbound/persistence/sqlite_*.py`. La consola y la web siguen con JSON (§1); el canal de WhatsApp (fase 3) usará esta base.

```mermaid
erDiagram
    USER ||--o{ CHANNEL_IDENTITY : "se identifica con"
    USER ||--o{ THREAD : "abre (máximo uno abierto)"
    THREAD ||--o{ MESSAGE : contiene
    THREAD ||--o{ ALERT : registra
    USER ||--o{ INBOUND_EVENT : envía
    USER ||--o{ OUTBOUND_MESSAGE : recibe
    USER {
        uuid id PK
        datetime created_at
        datetime last_seen_at
        enum consent_status "pendiente | aceptado | rechazado"
        datetime consent_at
        datetime live_session_at "v2: consola con el chat abierto"
    }
    CHANNEL_IDENTITY {
        enum channel PK "consola | web | telegram | whatsapp | historico"
        string channel_user_hash PK "HMAC-SHA256, nunca el teléfono"
        uuid user_id FK
        datetime created_at
    }
    THREAD {
        uuid id PK
        uuid user_id FK "NULL para consola/web"
        enum domain
        string summary
        enum status "abierto | cerrado"
        datetime created_at
        datetime updated_at
        datetime last_activity_at "para el cierre por inactividad"
    }
    MESSAGE {
        int seq PK
        uuid thread_id FK
        enum role
        text content
        datetime created_at
        json trace_json
    }
    ALERT {
        int seq PK
        uuid thread_id FK
        json rule_ids_json
        enum severity
        enum origin
        datetime created_at
    }
    INBOUND_EVENT {
        enum channel PK
        string channel_message_id PK "deduplicación"
        uuid user_id FK
        string kind
        enum status "recibido | procesando | respondido | ignorado | fallido"
        string error_code
        datetime received_at
    }
    OUTBOUND_MESSAGE {
        int seq PK
        enum channel
        uuid user_id FK
        uuid thread_id FK
        enum kind "respuesta | aviso | error"
        string channel_message_id
        datetime created_at
    }
```

Reglas:
- **Aislamiento:** el agente solo accede a los hilos a través de un `ThreadRepository` acotado a un `user_id` (`SqliteThreadRepository`); un usuario no puede leer ni escribir hilos de otro.
- **Un solo hilo abierto por usuario:** índice único parcial `one_open_thread_per_user`.
- **Sin texto en los eventos:** `inbound_events` y `outbound_messages` guardan identificadores, tipos y estados; el texto solo vive en `messages` (como en el JSON).
- **Sin datos de contacto:** no se guardan el teléfono ni el nombre de perfil (`proteccion-datos.md`).

## 2.1 Esquema v2 y chats de todos los canales (HU-10, ADR 0016)
- **Migración v1 → v2** (`PRAGMA user_version`, automática al abrir la base): `users.live_session_at`. Mientras una consola tiene abierto su chat, la web no puede escribir en él.
- **Todos los canales usan este modelo:** consola (un usuario por arranque), web (un usuario por "Nueva sesión"), WhatsApp (un usuario por número) e `historico` (un solo usuario con los hilos JSON importados por `run_import_history.py`, cerrados).
- **Solo lectura en la interfaz:** `whatsapp`, `telegram` e `historico` (`domain/user.py::READ_ONLY_CHANNELS`).
- **Auditoría:** `SqliteChatAudit` lee los mensajes de un usuario a través de todos sus hilos por *keyset* sobre `messages.seq`. Las alertas de cada turno se asocian a la respuesta por (`thread_id`, `created_at`), porque el turno registra los mensajes y sus alertas con el mismo momento.

## 2.2 Esquema v3: autorización para informes (HU-18, ADR 0023)
La migración 3 agrega a `users` las columnas `research_consent` (`pendiente`, `aceptado`, `rechazado`) y `research_at`: la autorización aparte y opcional para contar los códigos de acceso a la atención en informes agregados. Solo agrega columnas con valor por defecto.

## 2.3 Esquema v4: casos escalados al profesional (HU-19, ADR 0024)
La migración 4 crea `clinical_cases`: un caso por persona y por consulta sin evidencia, con su estado (`pendiente`, `en_contacto`, `aprobada`, `modificada`, `cerrada`, `expirada`), el resumen clínico en JSON (sin datos de identificación), los turnos sin evidencia que sumó, el borrador marcado, la apertura, el vencimiento y el cierre. Un índice único parcial impide dos casos abiertos de la misma persona.

## 2.4 Esquema v5: dirección temporal y bandeja del profesional (HU-19, ADR 0025)
La migración 5 crea `case_addresses`, con el número de WhatsApp de una persona mientras su caso esté abierto (se borra al cerrar o vencer), y `clinician_outbox`, con los mensajes del profesional que el proceso de WhatsApp debe enviar (el texto se borra al enviarse o fallar).

## 2.5 Esquema v6: nota para el profesional (HU-19)
La migración 6 agrega `clinical_cases.draft_note`: la nota del modelo solo para el profesional (posibles explicaciones, qué preguntar, qué signos descartar), que nunca se envía a la persona.

> Las migraciones 3 a 6 vienen de dos ramas integradas (`chore/integracion-pruebas`): una base migrada con una sola de las dos ramas no es compatible. Antes de migrar, el programa guarda una copia `<base>.respaldo-v<N>.db`.

## 2.6 Diagrama del esquema v6
```mermaid
erDiagram
    USER ||--o{ CHANNEL_IDENTITY : "se identifica con"
    USER ||--o{ THREAD : "abre (max. uno abierto)"
    THREAD ||--o{ MESSAGE : contiene
    THREAD ||--o{ ALERT : registra
    USER ||--o{ INBOUND_EVENT : envia
    USER ||--o{ OUTBOUND_MESSAGE : recibe
    USER ||--o{ CLINICAL_CASE : "escala (max. uno abierto)"
    THREAD ||--o{ CLINICAL_CASE : origina
    CLINICAL_CASE ||--o| CASE_ADDRESS : "direccion temporal (WhatsApp)"
    CLINICAL_CASE ||--o{ CLINICIAN_OUTBOX : "mensajes del profesional"
    USER {
        uuid id PK
        datetime created_at
        datetime last_seen_at
        enum consent_status "pendiente, aceptado, rechazado"
        datetime consent_at
        datetime live_session_at "v2"
        enum research_consent "v3: pendiente, aceptado, rechazado"
        datetime research_at "v3"
    }
    CHANNEL_IDENTITY {
        enum channel PK "consola, web, telegram, whatsapp, historico"
        string channel_user_hash PK "HMAC-SHA256, nunca el telefono"
        uuid user_id FK
        datetime created_at
    }
    THREAD {
        uuid id PK
        uuid user_id FK
        enum domain "materno_infantil, cardiovascular, ninguno"
        string summary
        enum status "abierto, cerrado"
        datetime last_activity_at "cierre por inactividad"
    }
    MESSAGE {
        int seq PK
        uuid thread_id FK
        enum role "user, assistant, clinician"
        text content
        json trace_json "evidencia, citas, verificacion, tiempos, acceso"
        datetime created_at
    }
    ALERT {
        int seq PK
        uuid thread_id FK
        json rule_ids_json "RN-MI-xx, RN-CV-xx"
        enum severity "urgencia_inmediata, consulta_prioritaria"
        enum origin "usuario, agente, agente_codigo"
        datetime created_at
    }
    INBOUND_EVENT {
        enum channel PK
        string channel_message_id PK "deduplicacion"
        uuid user_id FK
        enum status "recibido, procesando, respondido, ignorado, fallido"
        string error_code
    }
    OUTBOUND_MESSAGE {
        int seq PK
        uuid user_id FK
        uuid thread_id FK
        enum kind "respuesta, aviso, error, profesional"
        string channel_message_id
    }
    CLINICAL_CASE {
        uuid id PK "v4"
        uuid user_id FK
        uuid thread_id FK
        enum status "pendiente, en_contacto, aprobada, modificada, cerrada, expirada"
        bool notified
        int gap_count
        json snapshot_json "resumen clinico sin datos personales"
        text draft_text "borrador marcado sin respaldo"
        text draft_note "v6: nota solo para el profesional"
        enum draft_status
        datetime expires_at "24 h sin mensajes"
        datetime closed_at
    }
    CASE_ADDRESS {
        uuid case_id PK "v5, FK"
        uuid user_id FK
        string reply_to "wa_id: se borra al cerrar o vencer"
        datetime updated_at
    }
    CLINICIAN_OUTBOX {
        int id PK "v5"
        uuid case_id FK
        uuid user_id FK
        uuid thread_id FK
        text text "se borra al enviarse o fallar"
        enum status "pendiente, enviado, fallido"
        string error_code
        datetime finished_at
    }
```

## 3. Pendiente
- `ALERT.care_route` (HU-05). La minimización de identificadores (ADR 0022) y el consentimiento (HU-01, `users.consent_status`) ya están implementados.
- Política de retención y borrado por usuario.