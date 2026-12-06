# n8n-automation-playbook

**Automatizaciones de n8n tratadas como código.** Siete flujos listos para importar, con los patrones que necesita cualquier equipo de operaciones IT, más un **linter en CI** que impide publicar un flujo con secretos escritos dentro, sin gestión de errores o con peticiones que pueden quedarse colgadas. La lógica JavaScript de los nodos *Code* tiene sus propios tests.

> 🇬🇧 *Seven production-pattern n8n workflows (AI ticket triage, AI voice agent → helpdesk, self-healing without restart loops, backup digest, idempotent ERP sync, human-approved AI content) plus a CI linter and unit tests for Code-node logic.*

> **Proyecto personal de aprendizaje · código privado · sin uso comercial.** Escrito desde cero, por mi cuenta y con datos ficticios, para practicar arquitectura, IA y sistemas. No contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y sus decisiones de diseño.

**Pruebas:** 26 tests automatizados con CI en verde

Con n8n, cualquiera del equipo puede montar una automatización en una tarde. El problema llega a los seis meses: un token de API pegado en un nodo, un flujo que falla en silencio desde hace semanas o un reinicio automático que entra en bucle de madrugada. Este repositorio aplica a las automatizaciones las mismas reglas que al resto del código.

## Los flujos

| # | Flujo | Qué resuelve | Detalle clave |
|---|---|---|---|
| 00 | Gestor de errores global | Ningún fallo pasa desapercibido | Todos los flujos lo tienen como `errorWorkflow`: avisa en Teams con el flujo, el nodo, el error y el enlace a la ejecución |
| 01 | Triaje de tickets con IA | Clasificar y priorizar el soporte | Llama a [helpdesk-triage](helpdesk-triage.md), escribe una nota interna en Zammad y avisa si es P1 |
| 02 | Resumen diario de backups | Saber cada mañana qué copias fallaron | Un único mensaje con OK, avisos y fallos por cliente, en lugar de 200 correos |
| 03 | Auto-reparación sin bucles | Recuperar servicios caídos sin intervención | Como máximo 2 reinicios en 30 minutos por servicio; después **escala a una persona**. Verifica la salud después de reiniciar |
| 04 | Centralita IA fuera de horario → ticket | Que ninguna llamada se pierda | El agente de voz atiende, resume y clasifica; el flujo crea el ticket y avisa a la guardia si es urgente |
| 05 | Sincronización extranet → ERP | Integrar sistemas sin duplicados | Cursor incremental y `Idempotency-Key`: reintentar nunca duplica entregas |
| 06 | Borrador de blog con IA y aprobación | Contenido con IA sin riesgos | La IA genera un **borrador** con una imagen libre citada; nunca publica sola y siempre pide revisión |

```mermaid
flowchart LR
    M[Monitor: servicio caído] --> C{¿Menos de 2 reinicios<br/>en 30 min?}
    C -->|sí| R[Reiniciar] --> W[Esperar 90 s] --> V{¿Responde?}
    V -->|sí| OK[✅ Avisar: recuperado]
    C -->|no| E[🛑 Escalar a guardia:<br/>posible bucle]
    V -->|no| ERR[Gestor de errores global]
```

## El linter

Un linter propio se ejecuta en CI en cada *push*:

| Regla | Qué comprueba |
|---|---|
| `S001` | Secretos escritos en los parámetros: claves de OpenAI, tokens de GitHub, Slack, AWS o Zammad, *bearer tokens* y URL de webhooks de Teams o Slack |
| `S002` | Valores literales en campos sensibles (`password`, `token`, `api_key`…): deben ir en credenciales o en `$env` |
| `W003` | `settings.errorWorkflow` sin configurar |
| `W002` | Datos de prueba (`pinData`) incluidos en el commit |
| `H001` / `H002` | Peticiones HTTP sin *timeout* o sin reintentos |
| `H003` | URL escritas a mano: el flujo debe poder llevarse a otro entorno solo cambiando variables |
| `K001` | Webhooks sin autenticación |
| `N001` / `N002` | Nombres de nodo duplicados o por defecto ("HTTP Request", "Code"…): cada paso debe decir qué hace |
| `C001`–`C003` | Conexiones rotas y nodos huérfanos |

## Tests de la lógica de los nodos

Un pequeño ejecutor de pruebas lanza el JavaScript de un nodo *Code* fuera de n8n, con `$json`, `$input`, `$getWorkflowStaticData` y `$` simulados. Así se prueban las partes de las que depende el negocio:

- Auto-reparación: permite 2 reinicios, bloquea el tercero y lleva la cuenta por separado para cada servicio.
- Resumen de backups: recuentos y listado de fallos por cliente.
- Sincronización con el ERP: clave de idempotencia y mapeo de líneas.
- Centralita IA: extracción de los datos de la llamada.
- Blog: se rechaza la respuesta del modelo si le falta algún campo.

## Qué demuestra este proyecto

- Automatización que aguanta en producción: control de errores centralizado, idempotencia, *timeouts* y límites antibucle en cada flujo.
- Gobierno de las automatizaciones: el mismo rigor que el código, con revisión automática en CI, tests de la lógica y sin secretos en los flujos.
- Integración de extremo a extremo: centralita IA, helpdesk, ERP, copias de seguridad y monitorización conectados con n8n como orquestador. Los servicios están publicados en [helpdesk-triage](helpdesk-triage.md), [voice-agent-backend](voice-agent-backend.md) y [opsdeck](opsdeck.md).

---

[← Volver al portafolio](../README.md)
