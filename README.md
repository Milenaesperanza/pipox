# Pipox — Product Feedback Agent

**AI Automation Avanzado · Coderhouse | Pre-entrega 4**  
**Autora:** Milena Montes  
**Versión:** Checkpoint 4 — Integraciones avanzadas e interconexión de sistemas

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71) ![Architecture](https://img.shields.io/badge/Architecture-Manager--Worker-475569) ![OAuth2](https://img.shields.io/badge/Authentication-OAuth2-2563EB) ![HITL](https://img.shields.io/badge/Human--in--the--loop-Enabled-15803D)

## 1. Descripción del proyecto

Pipox es una plataforma SaaS conceptual de gestión de proyectos y colaboración. **Product Feedback Agent** es un sistema de automatización agéntica diseñado para recibir, interpretar, clasificar y registrar comentarios de sus usuarios, mantener continuidad conversacional y facilitar la revisión de los casos por parte del equipo de producto.

El sistema combina razonamiento mediante inteligencia artificial con controles deterministas en n8n. La IA interpreta lenguaje natural y analiza el feedback; las acciones de persistencia, validación, integración y notificación se ejecutan mediante nodos y contratos de datos explícitos.

En el cuarto checkpoint se incorporan tres herramientas externas reales — HubSpot CRM, Gmail y Slack — mediante conectores nativos y autenticación OAuth2, manteniendo la arquitectura multi-agente y la memoria híbrida desarrolladas en los módulos anteriores.

### Objetivos funcionales

- Centralizar feedback recibido por chat y correo electrónico.
- Identificar errores, solicitudes de funcionalidades y problemas de experiencia de usuario.
- Solicitar aclaraciones cuando la información sea insuficiente.
- Clasificar feedback según funcionalidad, categoría, prioridad y necesidad de escalamiento.
- Registrar feedback válido en una fuente estructurada para su análisis posterior.
- Recuperar el contexto de cada sesión sin mezclar conversaciones independientes.
- Crear o actualizar contactos de correo en el CRM sin duplicarlos por email.
- Preparar respuestas de correo para revisión humana, sin enviarlas automáticamente al usuario.
- Notificar al equipo de producto mediante Slack y mantener trazabilidad de las ejecuciones.

### Alcance

Pipox recibe y organiza feedback; no resuelve defectos técnicos, no implementa funcionalidades, no promete fechas de resolución ni asigna automáticamente tickets a responsables. La recomendación de revisión humana urgente no equivale a una asignación efectiva de un caso.

## 2. Evolución del proyecto

| Módulo | Evolución funcional |
|---|---|
| 1 — Agente autónomo | Agente de interpretación de feedback, instrucciones de sistema, herramientas y observabilidad. |
| 2 — Arquitectura multi-agente | Separación de responsabilidades mediante Manager, Feedback Analyzer y Feedback Registry. Contratos estructurados y manejo de resultados. |
| 3 — Memoria, contexto y persistencia | Memoria externa en Google Sheets, buffer conversacional en Data Table, aislamiento por sesión y resumen automático. |
| 4 — Integraciones avanzadas | Entrada Gmail, filtro de autorespuestas, normalización multicanal, CRM HubSpot, borradores supervisados y notificaciones Slack. |

El checkpoint 4 extiende el sistema existente: no sustituye la arquitectura de los módulos anteriores.

## 3. Stack tecnológico

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Orquestación | n8n, instancia local | Ejecución de workflows, validaciones y conectores. |
| Inteligencia artificial | Google Gemini 3.5 Flash Lite (`models/gemini-3.5-flash-lite`) | Interpretación, clasificación y resumen. |
| Entrada conversacional | n8n Chat Trigger | Interacción directa por chat. |
| Correo | Gmail OAuth2 | Recepción de mensajes y creación de borradores. |
| CRM | HubSpot OAuth2 | Búsqueda, creación y actualización de contactos. |
| Mensajería interna | Slack OAuth2 | Notificación de resultados al equipo de producto. |
| Memoria persistente | Google Sheets OAuth2 | Estado, datos clave y resumen de sesión. |
| Memoria reciente | n8n Data Table | Historial de intercambios y contador por sesión. |
| Registro de feedback | Google Sheets OAuth2 | Persistencia de comentarios clasificados. |
| Auditoría interna | Gmail OAuth2, credencial separada | Reporte de ejecución y resultados de los Workers. |

## 4. Arquitectura del sistema

### 4.1. Workflows

| Workflow | Rol | Nodos | Timeout configurado |
|---|---|---:|---:|
| Pipox - Product Feedback Agent - PreEntrega 4 | Manager / orquestador principal | 64 | 180 s |
| Pipox - Feedback Analyzer | Worker de análisis semántico | 6 | 60 s |
| Pipox - Feedback Registry | Worker de validación y persistencia | 7 | 30 s |
| **Total** | | **77** | |

El Manager decide cuándo invocar al Analyzer como herramienta del AI Agent. El Registry se invoca de manera determinista mediante Execute Workflow, únicamente cuando el análisis indica que el feedback es registrable y supera los controles del Manager. El Manager espera el retorno del Registry antes de confirmar el registro al usuario.

### 4.2. Diagrama general

```mermaid
flowchart TD
    C[Chat Trigger] --> N[Normalizador común]
    G[Gmail Trigger] --> F{IF anti auto-reply}
    F -->|True| STOP[Fin sin procesamiento]
    F -->|False| N
    N --> M[Memoria de sesión - Sheets]
    M --> B[Buffer - Data Table]
    B --> A[AI Agent - Manager]
    A <-->|Tool / resultado| W1[Feedback Analyzer]
    A --> V[Validar intención y resultado]
    V -->|Feedback registrable| W2[Feedback Registry]
    W2 --> S[(Sheets - Feedback)]
    W2 --> R[Consolidar respuesta y estado]
    V -->|Consulta / aclaración / fallback| R
    R --> U[Actualizar buffer]
    U --> Q{Contador mayor a 5}
    Q -->|Sí| L[Generar y validar resumen]
    L --> P[Guardar resumen en Sheets]
    P -->|Éxito| CL[Limpiar buffer]
    P -->|Error| AU[Auditoría interna Gmail]
    CL --> AU
    Q -->|No| AU
    AU --> O{Origen Email?}
    O -->|No| CR[Responder por Chat]
    O -->|Sí| SET[Preparar datos CRM]
    SET --> LOOK[HubSpot Search por email]
    LOOK --> EX{Existe contacto?}
    EX -->|Sí| UPS[HubSpot Create or Update]
    EX -->|No| UPS
    UPS --> D[Gmail Create Draft]
    D --> SLSET[Set - Preparar notificación]
    SLSET --> SL[Slack - product-feedback]
    D -. Revisión y envío manual .-> H[Operador humano]
```

Diagrama conceptual de las rutas principales. Las ramas internas de contingencia y validación se detallan en el JSON del Manager.

### 4.3. Separación de responsabilidades

- **Capa agéntica:** interpretación de intención, análisis de feedback y resumen conversacional.
- **Capa determinista:** contratos de entrada/salida, filtros, validaciones, decisiones de registro y enrutamiento.
- **Capa de persistencia:** Google Sheets y Data Table.
- **Capa de integración:** Gmail, HubSpot y Slack.
- **Capa de supervisión:** borradores para revisión humana, reportes internos y registros de ejecución.

## 5. Flujo funcional del Manager

| Bloque / nodos | Función |
|---|---|
| `P4-01A`, `P4-01B`, `P4-02`, `01` | Entradas Chat/Gmail, filtro de autorespuestas y normalización común. |
| `M01` a `M08`, `M02.1` | Validación de identidad, búsqueda, creación y recuperación de memoria. |
| `B01` a `B09`, `B03.1` | Recuperación, inicialización y validación del buffer conversacional. |
| `02`, `02.1`, `02.2`, `03` | Interpretación, recuperación del resultado de la herramienta, validación y enrutamiento de intención. |
| `04`, `06`, `07`, `08`, `09` | Recuperación y validación de análisis, preparación de datos, invocación y verificación del Registry. |
| `10` a `14`, `M10`, `15` | Confirmación, aclaración, fallback, actualización de estado y consolidación de respuesta. |
| `B11` a `B18` | Actualización del buffer, evaluación del umbral, resumen, persistencia y limpieza. |
| `16`, `P4-04`, `17` | Auditoría interna y selección del canal de salida. |
| `P4-06`, `P4-07`, `P4-08`, `P4-09` | Preparación de datos y sincronización del contacto CRM. |
| `P4-05`, `P4-10`, `P4-11` | Creación de borrador, limpieza del payload y notificación Slack. |
| `M09`, `B10` | Respuestas de contingencia ante problemas de memoria o buffer. |

### 5.1. Normalización multicanal

Los dos disparadores convergen en `01 - Entrada de Feedback`, un nodo Edit Fields que produce un contrato común y evita que los nodos compartidos dependan exclusivamente del Chat Trigger.

| Campo | Origen Chat | Origen Gmail |
|---|---|---|
| `sessionId` | ID de sesión del chat | `threadId`, con `id` de mensaje como fallback |
| `chatInput` | Mensaje ingresado | `snippet` del correo |
| `email_from` | Cadena vacía | `From` |
| `email_subject` | Cadena vacía | `Subject` |
| `email_message_id` | Cadena vacía si no se recibe ID | `id` del mensaje |
| `source` | `CHAT` | `EMAIL` |

La normalización permite reutilizar el mismo Manager y la misma capa de memoria para ambos canales. La conversación por email se identifica por hilo, no por dirección de correo. El contacto CRM, en cambio, se identifica por email normalizado.

### 5.2. Intenciones reconocidas

| Intención | Comportamiento |
|---|---|
| `FEEDBACK` | Invoca Feedback Analyzer y registra únicamente si corresponde. |
| `CONSULTA_GENERAL` | Responde sin generar un nuevo registro de feedback. |
| `ACLARACION` | Solicita información para resolver una intención ambigua o un conflicto entre casos. |
| `FUERA_DE_AMBITO` | Informa los límites del servicio. |

El AI Agent utiliza un Output Parser estructurado y un máximo de cinco iteraciones. El Manager comprueba la coherencia entre la intención y el uso de la herramienta: exactamente una invocación al Analyzer para `FEEDBACK`, ninguna para las demás intenciones. Los resultados inválidos siguen una ruta de respuesta controlada.

Ejemplo del contrato de intención:

```json
{
  "intencion": "FEEDBACK",
  "respuesta": ""
}
```

## 6. Workers y contratos de datos

### 6.1. Feedback Analyzer

Worker especializado en interpretación semántica. Recibe un comentario y el contexto conversacional reciente. Utiliza Gemini, un Structured Output Parser y una salida de contingencia ante errores.

**Entrada de ejemplo** (datos ficticios):

```json
{
  "comentario_original": "La aplicación se cierra al guardar una tarea y pierdo los cambios.",
  "contexto_previo": "[]"
}
```

**Salida esperada de ejemplo:**

```json
{
  "status": "success",
  "data": {
    "categoria": "BUG",
    "funcionalidad": "Gestión de tareas",
    "prioridad": "ALTA",
    "registrable": true,
    "escalamiento": true,
    "pregunta_aclaracion": "",
    "feedback_consolidado": "La aplicación se cierra al guardar una tarea y se pierden los cambios."
  }
}
```

Categorías admitidas: `BUG`, `FEATURE_REQUEST`, `UX_ISSUE`, `OTHER`. Prioridades: `BAJA`, `MEDIA`, `ALTA`, según impacto informado. La pérdida de datos, problemas graves de seguridad y fallas críticas requieren recomendación de revisión humana urgente.

Cuando falta información, el Worker devuelve `needs_clarification`, `registrable: false`, una pregunta concreta y un feedback consolidado vacío. Ante un fallo técnico, la contingencia devuelve `status: error` y un mensaje. El Worker no registra datos ni responde directamente al usuario.

### 6.2. Feedback Registry

Worker determinista que valida y persiste únicamente datos que cumplen su contrato. No requiere otro modelo de IA.

**Entrada de ejemplo:**

```json
{
  "comentario_original": "Me gustaría poder activar el modo oscuro.",
  "categoria": "FEATURE_REQUEST",
  "funcionalidad": "Apariencia",
  "prioridad": "BAJA",
  "feedback_consolidado": "El usuario solicita incorporar un modo oscuro."
}
```

El nodo `02 - Validar Datos del Feedback` verifica contenido no vacío en los campos obligatorios y pertenencia a las taxonomías. El Worker agrega fecha y estado `RECIBIDO`, realiza un append en Google Sheets y devuelve un resultado estructurado.

**Salida exitosa:**

```json
{
  "status": "success",
  "data": {
    "estado": "RECIBIDO"
  }
}
```

Ante datos inválidos o fallo de escritura retorna `status: error` con un mensaje de contingencia. El Manager confirma el registro únicamente cuando recibe éxito y estado `RECIBIDO`.

## 7. Memoria híbrida y persistencia

### 7.1. Memoria de largo plazo — Google Sheets

Planilla: `Pipox - Memoria Conversacional`. Hoja: `Memoria`.

| Columna | Contenido |
|---|---|
| `Session_ID` | Clave de la sesión o hilo. |
| `Nombre del usuario` | Nombre conocido, cuando está disponible. |
| `Fecha de actualización` | Fecha del último cambio correspondiente. |
| `Resumen consolidado` | Resumen estructurado serializado como JSON. |
| `Estado del caso` | Estado operativo del feedback. |
| `Datos clave` | Información del caso pendiente o último feedback registrado. |

Estados utilizados: `SIN_CASO_ACTIVO`, `ESPERANDO_ACLARACION`, `REGISTRADO`, `ERROR_REGISTRO`.

### 7.2. Memoria de corto plazo — n8n Data Table

Tabla: `Pipox - Buffer Conversacional`.

| Columna | Tipo | Función |
|---|---|---|
| `session_id` | String | Identidad de sesión. |
| `historial` | String | Array JSON serializado de intercambios. |
| `contador` | Number | Cantidad de intercambios pendientes de resumir. |
| `fecha_actualizacion` | DateTime | Última modificación. |

Ejemplo de historial deserializado:

```json
[
  {
    "usuario": "Me gustaría incorporar etiquetas de colores.",
    "asistente": "Gracias por compartir tu feedback. Fue registrado correctamente."
  }
]
```

Se controla la unicidad de la búsqueda, la coincidencia de identidad y la integridad del historial. El contador debe coincidir con la cantidad de intercambios almacenados. Las búsquedas de memoria y buffer utilizan la identidad normalizada de sesión.

### 7.3. Resumen automático

Cuando el contador supera cinco intercambios, `B13 - Evaluar Umbral de Resumen` activa la rama de summarization. El LLM recibe el resumen anterior y el historial pendiente y genera un objeto con tres campos:

```json
{
  "asunto_principal": "Sugerencias de gestión de tareas",
  "puntos_clave": [
    "El usuario solicitó etiquetas personalizables.",
    "El feedback fue registrado."
  ],
  "accion_requerida": ""
}
```

`B15` y `B16` validan la estructura. `B17` guarda el resumen en Google Sheets y únicamente su salida exitosa habilita `B18`, que reinicia el historial y el contador. Si falla la escritura del resumen, el buffer se conserva para evitar pérdida de contexto.

### 7.4. Registro de feedback — Google Sheets

Planilla: `Pipox - Feedback de Usuarios`. Hoja configurada en el export: `2026-11`.

Columnas requeridas, en este esquema: `fecha`, `comentario_original`, `categoria`, `funcionalidad`, `prioridad`, `estado`, `feedback_consolidado`.

El registro de feedback, la memoria conversacional y el CRM representan entidades distintas. La creación de una fila de feedback no implica la creación de un nuevo contacto ni de una nueva sesión.

## 8. Integraciones externas — Checkpoint 4

### 8.1. Gmail: recepción y prevención de bucles

`P4-01B - Entrada por Gmail` utiliza Gmail OAuth2 y polling cada minuto. El nodo inmediatamente posterior es `P4-02 - Filtrar Respuestas Automáticas`.

Condición determinista del IF:

```javascript
{{
  /auto-reply|out of office|undeliverable/i.test($json.Subject ?? '') ||
  /no-reply@|noreply@/i.test($json.From ?? '')
}}
```

- **True:** no hay conexión posterior; se interrumpe el procesamiento.
- **False:** el correo continúa hacia el normalizador común.

Este control evita que los patrones de autorespuesta contemplados disparen acciones posteriores del agente. No constituye un detector universal de autorespuestas: utiliza el asunto y el remitente, no todos los encabezados del correo.

### 8.2. HubSpot: sincronización y deduplicación del contacto

La integración se ejecuta únicamente en la rama de salida Email. No se crean contactos CRM a partir de sesiones de Chat.

| Nodo | Operación |
|---|---|
| `P4-06 - Preparar Datos CRM` | Extrae y normaliza email y nombre del remitente, y prepara asunto, feedback y origen. |
| `P4-07 - Buscar Contacto en CRM` | Search por email, límite 1, Always Output Data habilitado. |
| `P4-08 - ¿Existe Contacto?` | Evalúa la existencia de `id` en el resultado. |
| `P4-09 - Crear o Actualizar Contacto` | Create or Update por email, con nombre y apellido. |

La búsqueda previa satisface el control de lookup requerido. Ambas ramas del IF convergen en la operación nativa Create or Update (upsert); no son dos operaciones separadas. La prueba con un mismo remitente confirmó reutilización del identificador del contacto y ausencia de duplicados en ese escenario.

La normalización extrae la dirección de formatos como `Nombre <correo@ejemplo.com>`, elimina espacios periféricos y la convierte a minúsculas. No incluye una validación independiente de formato o email vacío. Se conserva esta limitación en el alcance del checkpoint.

**Permisos HubSpot configurados en la aplicación OAuth:** `oauth`, `crm.objects.contacts.read`, `crm.objects.contacts.write`. No se incorporaron permisos de administración de negocios, tickets o eliminación como parte del flujo.

### 8.3. Gmail: Human-in-the-loop (HITL)

`P4-05 - Crear Borrador de Respuesta` utiliza el recurso Draft. El mensaje preparado por Pipox se almacena en Gmail sin enviarse automáticamente al usuario.

| Parámetro | Valor funcional |
|---|---|
| Destinatario | Email normalizado en `P4-06`. |
| Asunto | Asunto original con un único prefijo `Re:`. |
| Mensaje | Respuesta de `15 - Consolidar Respuesta`. |
| Thread ID | Identidad de la sesión Gmail. |

El operador humano revisa, puede editar y decide enviar el borrador manualmente. No existe un nodo de aprobación que reanude el workflow: la revisión se realiza directamente en Gmail.

El envío automático del nodo `16 - Auditar Ejecución` corresponde a una notificación interna, no a una respuesta automática al remitente externo.

### 8.4. Slack: notificación al equipo de producto

`P4-10 - Preparar Notificación Slack` limita el payload a seis campos: `from`, `subject`, `categoria`, `prioridad`, `respuesta`, `source`. No traslada objetos completos de Gmail o HubSpot, binarios ni el historial conversacional íntegro.

`P4-11 - Notificar al Equipo` envía el mensaje mediante Slack OAuth2 al canal `#product-feedback`. El enlace automático al workflow está deshabilitado.

Ejemplo ilustrativo con datos ficticios:

```text
📩 NUEVO FEEDBACK — PIPOX
Origen: EMAIL
Remitente: usuario@example.com
Asunto: Error al guardar tareas
Categoría: BUG
Prioridad: ALTA
🤖 Respuesta de Pipox: Gracias por compartir tu feedback.
Fue registrado correctamente. Recomendamos una revisión humana urgente del incidente.
📝 Borrador generado para revisión humana.
```

Para consultas o solicitudes de aclaración que no alcanzan el registro, los campos de clasificación disponen de valores de fallback: `NO_CLASIFICADO` y `NO_DETERMINADA`.

Scopes de bot configurados para Slack: `chat:write`, `channels:read`. La app debe tener acceso al canal de destino.

## 9. Seguridad, gobernanza y observabilidad

| Control | Implementación |
|---|---|
| Autenticación de integraciones | Credenciales OAuth2 administradas por n8n. |
| Prevención de bucles de correo | IF determinista inmediatamente posterior al Gmail Trigger. |
| Duplicación de contactos | Lookup previo por email y upsert. |
| Supervisión humana | Create Draft sin envío externo automático. |
| Minimización de payload | Edit Fields antes del CRM y Slack; contratos acotados entre Workers. |
| Límite agéntico | Máximo de cinco iteraciones en el Manager. |
| Control de estructura | Output Parsers y validaciones de intención, análisis y resumen. |
| Aislamiento conversacional | Consultas y actualizaciones por Session_ID / session_id. |
| Protección del buffer | Limpieza condicionada al éxito de persistencia del resumen. |
| Manejo de errores | Contingencias en los Workers y validaciones del Manager, memoria y buffer. |
| Observabilidad | Panel de ejecución n8n y reporte automático interno por Gmail. |

Los prompts instruyen al Manager, Analyzer y resumidor a tratar el contexto recibido como datos, no como instrucciones, y a restringirse a sus respectivas responsabilidades. Los controles deterministas complementan estas instrucciones.

El reporte interno del nodo `16 - Auditar Ejecución` incluye origen, intención, ID de ejecución, fecha, datos disponibles de invocación de Workers y resultado. Su diseño actual toma el texto final desde el item entrante, lo que puede producir un campo de respuesta incompleto en determinadas ramas de memoria; se identifica como mejora pendiente.

### Credenciales OAuth2 — evidencia de entrega

La siguiente captura corresponde a la sección Credentials de la instancia n8n utilizada durante el desarrollo. Las conexiones Gmail, HubSpot y Slack fueron verificadas mediante operaciones reales durante las pruebas del proyecto. La captura identifica las credenciales, aunque no muestra por separado el estado interno de cada autorización.

![Credenciales OAuth2 de Pipox en n8n](evidencias/credentials.png)

*Figura 1. Credenciales de HubSpot, Gmail y Slack configuradas en n8n.*

Los scopes específicos de Gmail no fueron relevados de manera exhaustiva en la documentación de pruebas. La instancia utiliza el conector nativo Gmail OAuth2; las operaciones funcionales son lectura de correo y creación de borradores, además de la credencial separada destinada a auditoría interna. No se afirma que los scopes efectivos de todas las credenciales hayan sido auditados exhaustivamente.

## 10. Instalación y configuración

### 10.1. Requisitos previos

- Instancia n8n compatible con los tipos y versiones de nodos utilizados en los exports, incluyendo Data Table y los nodos AI/LangChain.
- Credencial Google Gemini con acceso al modelo configurado.
- Cuenta Google y credencial Google Sheets OAuth2 con acceso a las planillas de memoria y feedback.
- Cuenta Gmail dedicada a la entrada de feedback y los borradores; cuenta de auditoría interna configurada según el entorno.
- Cuenta HubSpot con aplicación OAuth y permisos de lectura/escritura de contactos.
- Workspace Slack, aplicación OAuth y canal de destino accesible para la app.

La versión exacta de la instancia n8n no quedó registrada; los JSON incluyen las versiones de cada tipo de nodo. La configuración utiliza una instancia local y no presupone una implementación pública de producción.

### 10.2. Estructura propuesta del repositorio

```text
.
├── README.md
├── checkpoint4_milena_montes.json
├── workers/
│   ├── pipox_feedback_analyzer.json
│   └── pipox_feedback_registry.json
└── evidencias/
    └── credentials.png
```

El JSON principal tiene el nombre requerido por la consigna. Los nombres de archivos de Workers y las carpetas corresponden a la organización propuesta para facilitar la restauración del proyecto.

### 10.3. Importación

1. Importar `workers/pipox_feedback_analyzer.json` y `workers/pipox_feedback_registry.json` en n8n mediante la opción de importación desde archivo.
2. Importar `checkpoint4_milena_montes.json`.
3. Abrir `TOOL - Feedback Analyzer` y seleccionar el Worker Analyzer importado.
4. Abrir `08 - Invocar Feedback Registry` y seleccionar el Worker Registry importado. Mantener `Wait for Sub-Workflow Completion` habilitado.
5. Crear o seleccionar las credenciales propias del entorno en todos los nodos que las requieren. Los identificadores de credenciales exportados no contienen las autorizaciones OAuth2.
6. Crear las dos planillas de Google Sheets y la Data Table respetando los esquemas de la sección 7. Seleccionar los recursos nuevos en los nodos correspondientes.
7. Seleccionar el canal Slack de destino y configurar el destinatario del correo interno en `16 - Auditar Ejecución`.
8. Revisar las expresiones y la conectividad de los Workers y realizar pruebas controladas por Chat y Gmail.
9. Activar/publicar solamente la instancia destinada a recibir correos reales. Evitar habilitar dos copias del mismo Gmail Trigger contra la misma bandeja.

El Manager se importó correctamente en la instancia utilizada por la autora, según la comprobación realizada durante el cierre del checkpoint. Una instalación integral desde cero en un entorno independiente requiere reconectar las dependencias mencionadas; no se ha certificado esa portabilidad completa.

### 10.4. Configuración de credenciales externas

**Google / Gmail / Sheets:** habilitar las APIs correspondientes, configurar el cliente OAuth de Google y registrar la URL de callback indicada por n8n. Autorizar las cuentas y seleccionar cada credencial según el nodo. Si la aplicación OAuth está en modo de pruebas, incluir las cuentas autorizadas como usuarios de prueba.

**HubSpot:** crear una aplicación con OAuth y permisos de contactos. En el entorno de desarrollo se utilizó HubSpot CLI para crear y desplegar una app privada con autenticación OAuth. Registrar el callback de n8n y configurar Client ID y Client Secret en la credencial HubSpot OAuth2 de n8n; autorizar la cuenta.

**Slack:** crear una app, configurar los scopes del bot, registrar el callback OAuth, instalar la app en el workspace y darle acceso al canal `#product-feedback` o al canal equivalente. Configurar la credencial Slack OAuth2 de n8n.

En la instancia local del proyecto se utilizó el callback `http://localhost:5678/rest/oauth2-credential/callback`. Cada instalación debe utilizar el callback exacto que muestra su propia instancia.

### 10.5. Datos y secretos

Los exports incluyen referencias de recursos y credenciales, pero no se detectaron tokens OAuth2 ni claves API explícitas en los archivos revisados. Antes de publicar, revisar el correo de auditoría y las referencias privadas a planillas, canales e instancia. No publicar archivos de configuración de CLI, Client Secrets, access tokens, refresh tokens, datos reales de usuarios ni credenciales exportadas.

Los JSON no incluyen las filas almacenadas en Sheets o Data Table. Los recursos se crean y vinculan por separado.

## 11. Pruebas funcionales y regresión

La validación del proyecto se realizó mediante ejecuciones reales y pruebas manuales en n8n. Se distingue entre resultados observados en outputs/capturas, resultados confirmados por la autora y controles revisados estáticamente en los JSON. Los ejemplos de contratos de este README son ilustrativos, no transcripciones de todas las ejecuciones.

| ID | Escenario | Resultado documentado |
|---|---|---|
| CP4-01 | Correo normal recibido por Gmail | El trigger real inicia el flujo y el IF permite continuar. |
| CP4-02 | Correo con asunto `Out of office` | La ejecución termina en `P4-02`; el normalizador no se ejecuta. Corte respaldado visualmente. |
| CP4-03 | Contacto CRM inexistente | Search sin coincidencias, IF False, upsert con `isNew: true`. |
| CP4-04 | Segundo correo del mismo remitente | Search con coincidencia, IF True, upsert con `isNew: false` y mismo identificador. |
| CP4-05 | Borrador de respuesta Gmail | Borrador creado dentro del hilo, destinatario dinámico confirmado y envío manual. |
| CP4-06 | Notificación Slack | Mensajes recibidos en el canal; clasificación y prioridad informadas cuando corresponde. |
| CP4-07 | Feedback ambiguo por Gmail | Solicitud de aclaración y notificación con clasificación no determinada. |
| CP4-08 | Reply con información adicional | Continuidad del hilo y acumulación del buffer, contador de 1 a 2 verificado tras corregir B01. |
| CP4-09 | Resumen Gmail y fallo de persistencia | Umbral activado al sexto intercambio; B17 falló por una referencia heredada y el buffer se conservó. |
| CP4-10 | Recuperación del resumen Gmail | Tras corregir B17/B18, al séptimo intercambio se confirmó resumen guardado y buffer reiniciado. |
| CP4-11 | Regresión por Chat | Registro, respuesta, memoria, aislamiento respecto de CRM/Draft/Slack y resumen al sexto intercambio confirmados. |
| CP4-12 | Consulta sobre feedback anterior | El agente recordó la sugerencia y no creó una nueva fila por una mera consulta. |
| CP4-13 | Actualización de estado M10 por Gmail | Referencias al normalizador corregidas; estado `REGISTRADO` y datos clave recuperados correctamente. |
| CP4-14 | Ampliación de feedback registrado | Misma sesión y contexto actualizado; se generó una nueva fila de feedback. Comportamiento documentado como limitación. |
| CP4-15 | Importación del Manager | Importación exitosa según comprobación de la autora. |

Durante el cierre, la autora confirmó que completó las pruebas de regresión y que el flujo funcionaba correctamente. No se repitieron pruebas adicionales ni se agregaron nodos después de esa confirmación.

### Auditoría estática de los exports

- Manager: 64 nodos; Analyzer: 6; Registry: 7.
- Referencias de los Workers en el Manager coincidentes con sus identificadores de exportación.
- Contratos de entrada y salida compatibles entre los tres workflows.
- `pinData` vacío en los tres archivos.
- Corrección de `M10` presente en el export final; referencias compartidas al normalizador común.
- Parámetros dinámicos de destinatario, hilo y asunto del borrador presentes.
- Enlace automático al workflow deshabilitado en Slack.

La auditoría estática no sustituye una ejecución en n8n ni verifica por sí sola la vigencia de los tokens o permisos efectivos.

## 12. Matriz de cumplimiento — Pre-entrega 4

Referencia: consigna *Sincronización del Cerebro Agéntico con Ecosistemas de Negocio*, páginas 1–3.

| # | Requisito | Implementación / evidencia | Estado |
|---|---|---|---|
| 1 | Tres conectores nativos reales | HubSpot, Gmail, Slack | Implementado |
| 2 | Autenticación OAuth2 | Operaciones reales y captura Credentials | Validado funcionalmente |
| 3 | Mínimo privilegio | Scopes de HubSpot y Slack documentados; Gmail mediante credencial nativa | Parcialmente verificado: scopes efectivos Gmail no auditados exhaustivamente |
| 4 | IF posterior al trigger de correo | P4-02 inmediatamente después de P4-01B | Implementado |
| 5 | Exclusión de autorespuestas | Patrones de asunto y remitente; prueba Out of office | Validado para los casos probados |
| 6 | Lookup antes del Create CRM | P4-07, P4-08 y P4-09; creación y reutilización | Validado |
| 7 | Create Draft — HITL | P4-05; borrador sin envío externo automático | Validado |
| 8 | Set antes de mensajería | P4-10 antes de P4-11; payload de seis campos | Validado; email normalizado sin validación independiente de formato/vacío |
| 9 | Testing de regresión | Pruebas Chat/Gmail, memoria e integraciones | Confirmado por la autora |

La entrega formal comprende el JSON principal importable y este README con la evidencia de Credentials en un repositorio público de GitHub. Se incorporan también los dos Workers como dependencias para facilitar la reproducción.

## 13. Limitaciones conocidas y backlog

El objetivo del checkpoint es consolidar las integraciones y los controles solicitados. Las siguientes mejoras de producción se identificaron durante el desarrollo y quedan fuera del alcance de esta versión:

| Área | Limitación / mejora propuesta |
|---|---|
| Gmail | `snippet` puede truncar mensajes o incorporar texto citado; evaluar recuperación de cuerpo completo y limpieza de replies. |
| Identidad CRM | No hay validación independiente de email vacío o formato antes de la búsqueda; el nombre se separa por primera palabra/resto, lo que no siempre representa nombres compuestos. |
| Integraciones externas | Search, upsert, Draft y Slack conservan el comportamiento de parada ante errores no controlados. Incorporar contingencias específicas e idempotencia para reintentos parciales. |
| Memoria y auditoría | Revisar las salidas terminales de M09/B10 para Email y el contenido del reporte de auditoría según la rama ejecutada. |
| Lotes y concurrencia | El uso de `.first()` presupone una entrada por ejecución; verificar el aislamiento cuando un poll devuelve múltiples mensajes. No se confirmó un defecto de lotes en las pruebas. |
| Historial de pruebas | Se identificaron duplicados antiguos de buffer previos a la corrección de B01; la acumulación en sesiones nuevas sí fue validada. |
| Identidad del feedback | Una ampliación de un feedback registrado puede producir otra fila; incorporar identificador de caso y actualización controlada en una versión posterior. |
| Slack | El encabezado es genérico incluso para consultas o aclaraciones. Revisar etiquetas de estado y minimización de datos personales en un entorno real. |
| OAuth2 | Completar revisión de permisos efectivos Gmail y documentar el principio de menor privilegio en toda la cadena. |
| Portabilidad | Verificar restauración completa en otra instancia con credenciales y recursos independientes. |

Estas limitaciones no se presentan como funcionalidades implementadas ni como pruebas aprobadas. No se rediseñó el flujo para incorporarlas en este checkpoint.

## 14. Conclusión

Pipox Product Feedback Agent integra razonamiento probabilístico y acciones deterministas para transformar comentarios no estructurados en información útil para un equipo de producto. El cuarto checkpoint amplía el sistema multi-agente con integraciones reales de correo, CRM y mensajería, preservando el contexto conversacional y la supervisión humana de las respuestas externas.

La arquitectura permite continuar la evolución del proyecto integrador sobre la misma base, incorporando nuevas capacidades sin reemplazar los componentes ya desarrollados.

---

**Milena Montes** · Proyecto integrador de AI Automation Avanzado · Coderhouse
