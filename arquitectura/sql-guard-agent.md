# sql-guard-agent

**Agente de IA que responde preguntas de negocio consultando tu base de datos SQL, sin poder romper nada ni ver lo que no debe.** Antes de ejecutar cada consulta que propone el modelo, la analiza a nivel de árbol sintáctico (AST) y la reescribe según una política. Además se ejecuta sobre una conexión de solo lectura con límite de tiempo.

> 🇬🇧 *AI agent that answers business questions over SQL with AST-level guardrails (sqlglot): read-only, allow-listed tables/columns, automatic tenant scoping of every table reference, enforced LIMIT — plus a read-only DB connection with timeouts as a second layer.*

> **Proyecto personal de aprendizaje · código privado · sin uso comercial.** Escrito desde cero, por mi cuenta y con datos ficticios, para practicar arquitectura, IA y sistemas. No contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y sus decisiones de diseño.

**Pruebas:** 37 tests automatizados con CI en verde

> Pedirle al modelo "solo consultas SELECT" en el *prompt* no es seguridad. Un modelo puede equivocarse, o alguien puede convencerlo con una pregunta bien escrita. Aquí la seguridad no depende del modelo: cualquier consulta que no cumpla la política se rechaza antes de llegar a la base de datos.

## Dos capas de protección

```mermaid
flowchart LR
    Q[Pregunta] --> A[Agente<br/>tool calling]
    A -->|run_sql| G{Guard AST}
    G -->|rechazo + motivo| A
    G -->|SQL reescrito| E[Executor<br/>solo lectura + timeout]
    E --> DB[(PostgreSQL / SQLite)]
    E --> L[(Auditoría JSONL)]
    E -->|filas| A
    A --> R[Respuesta + consultas usadas]
```

**Capa 1: guard sobre el AST** (`sqlguard/guard.py`, con [sqlglot](https://github.com/tobymao/sqlglot)):

| Regla | Ejemplo que se rechaza |
|---|---|
| Una única sentencia, y de lectura | `SELECT 1 FROM orders; DELETE FROM orders` |
| Ninguna escritura, DDL ni sesión en todo el árbol | `SELECT * INTO copia FROM orders`, `DROP TABLE …` |
| Funciones peligrosas bloqueadas | `pg_sleep`, `pg_read_file`, `dblink`, `load_extension` |
| Solo tablas de la lista blanca, también en subconsultas y `UNION` | `… UNION SELECT secret FROM api_keys` |
| Columnas protegidas: ni seleccionarlas, ni filtrar por ellas, ni alcanzarlas con `*` | `SELECT email …`, `WHERE email LIKE …`, `SELECT c.* …` |
| `LIMIT` obligatorio y acotado | `LIMIT 100000` pasa a `LIMIT 200` |

**Aislamiento por cliente.** Cada referencia a una tabla con `tenant_column` se sustituye por una subconsulta filtrada. Eso incluye los `JOIN` y las subconsultas, así que es imposible leer filas de otro cliente.

**Capa 2: la conexión** (`sqlguard/executor.py`):

- **PostgreSQL**: cada consulta corre en una transacción `READ ONLY` con `SET LOCAL statement_timeout`.
- **SQLite**: el fichero se abre en `mode=ro` con `PRAGMA query_only`, y un *progress handler* corta las consultas que superan el tiempo.

Aunque el guard tuviera un fallo, la base de datos seguiría sin aceptar escrituras ni consultas eternas. Hay tests que lo comprueban saltándose el guard a propósito.

## El agente

- **Tres herramientas**: `list_tables`, `describe_table` (oculta las columnas protegidas y la del cliente) y `run_sql`.
- **Errores que el modelo entiende**: cuando el guard rechaza una consulta, el motivo vuelve al modelo como resultado de la herramienta y este la corrige solo. Hay un test que lo cubre.
- **Cifras verificables**: la respuesta incluye todas las consultas ejecutadas, así que cualquier número se puede comprobar.
- **Independiente del proveedor**: funciona con cualquier endpoint compatible con OpenAI, ya sea OpenAI, Ollama, vLLM o [`llm-gateway`](llm-gateway.md) con presupuesto y enmascarado de PII.
- **Auditoría**: cada intento queda en un fichero JSONL con el cliente, la SQL pedida, la SQL ejecutada, el estado, las filas y el tiempo.

## Calidad y pruebas automatizadas

Los tests cubren:

- Una batería de ataques: escrituras, varias sentencias, `UNION` y subconsultas hacia tablas prohibidas, columnas protegidas, `*`, funciones peligrosas, esquemas cualificados y SQL inválido.
- Que el filtro de cliente reescribe cada referencia, incluido un intento de inyección en el propio valor del cliente.
- El aislamiento comprobado contra datos reales.
- La conexión de solo lectura y el *timeout*, probados sin pasar por el guard.
- El bucle del agente con un LLM simulado (*scripted*) que primero se equivoca y después corrige la consulta.

En CI se ejecutan con Python 3.11, 3.12 y 3.13 y un PostgreSQL 16 de servicio.

## Qué demuestra este proyecto

- Seguridad de agentes de IA hecha bien: la protección no depende del *prompt*, sino de analizar y reescribir el SQL.
- Defensa en profundidad: guard sobre el AST y conexión de solo lectura con *timeout*, cada capa probada por separado.
- Agente práctico: recupera los errores, sus cifras se pueden verificar, deja auditoría y funciona con cualquier proveedor de LLM.

---

[← Volver al portafolio](../README.md)
