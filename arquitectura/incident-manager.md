# incident-manager

**Plataforma de gestión de siniestros e incidencias para flotas de vehículos**, como reparto, logística o vehículos de servicio. Gestiona el registro del conductor, la revisión, la reparación o el parte al seguro y el cierre. Incluye control de permisos por rol, auditoría inalterable, panel de siniestralidad y resumen automático con IA.

> 🇬🇧 *Fleet incident & claims management platform (React + Node/TypeScript + PostgreSQL): role-based state machine, tamper-proof audit log enforced by a DB trigger, row-level locking, Spanish full-text search, KPI dashboard and an AI summary that degrades gracefully.*

> **Proyecto personal de aprendizaje · código privado · sin uso comercial.** Escrito desde cero, por mi cuenta y con datos ficticios, para practicar arquitectura, IA y sistemas. No contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y sus decisiones de diseño.

**Stack:** React · Node · TypeScript · PostgreSQL · **Pruebas:** 25 tests automatizados con CI en verde

![Panel](../assets/incident-manager/dashboard.png)

| Listado con filtros y búsqueda | Detalle, flujo y auditoría |
|---|---|
| ![Listado](../assets/incident-manager/incidents.png) | ![Detalle](../assets/incident-manager/detail.png) |

## Funcionalidades

- **Registro desde el puesto del conductor**: vehículo, tipo, gravedad, lugar, heridos y descripción. Si hay heridos, la gravedad sube automáticamente como mínimo a *Alta*.
- **Flujo de estados con permisos por rol**: los estados son `reportada → en revisión → en reparación | parte al seguro | rechazada → resuelta → cerrada`. Rechazar o reabrir exige una nota justificativa. Solo gerencia resuelve partes al seguro, porque implican dinero.
- **Visibilidad por rol**: el conductor solo ve sus incidencias. Las de otros devuelven 404, no 403, para no revelar que existen.
- **Auditoría inalterable**: cada creación, cambio de estado y edición queda registrada con autor y diferencia campo a campo. Un *trigger* de PostgreSQL impide modificar o borrar el registro, también desde SQL directo.
- **Panel de siniestralidad**: incidencias abiertas, críticas, tiempo medio de resolución (MTTR), coste estimado, evolución mensual y vehículos con más incidencias. Se calcula en una sola consulta con CTEs.
- **Búsqueda de texto completo en español**: columna `tsvector` generada e índice GIN.
- **Resumen con IA**: llama a cualquier endpoint compatible con OpenAI, ya sea OpenAI, un modelo local o mi [`llm-gateway`](llm-gateway.md). Si la IA no está configurada o falla, genera un resumen por reglas. **Una caída del proveedor de IA nunca bloquea la gestión de una incidencia.**

## Arquitectura

```mermaid
flowchart LR
    W[React + Vite<br/>SPA] -->|/api JWT| N[nginx]
    N --> A[API Node.js<br/>Express 5 + Zod]
    A --> P[(PostgreSQL 16<br/>tsvector · triggers · CTEs)]
    A -.->|opcional| L[LLM compatible OpenAI<br/>o llm-gateway]
```

## Decisiones técnicas

| Decisión | Motivo |
|---|---|
| Máquina de estados en un módulo puro (`domain/workflow.ts`) | Las reglas se leen en un solo sitio y se prueban sin base de datos. La API devuelve `allowedTransitions` y la interfaz solo pinta los botones permitidos, sin duplicar lógica. |
| `SELECT … FOR UPDATE` en los cambios de estado | Si dos supervisores actúan a la vez, solo uno gana y el otro recibe un 409. Hay un test que lo comprueba con peticiones concurrentes. |
| SQL explícito con `pg`, sin ORM | Consultas analíticas (CTEs, `generate_series`, funciones ventana) y búsqueda de texto completo sin pelearse con una abstracción. Todo va parametrizado. |
| Migraciones SQL con *advisory lock* | Varias réplicas pueden arrancar a la vez sin aplicar dos veces la misma migración. |
| Auditoría protegida por *trigger* | La garantía no depende de que el código de la aplicación sea correcto. |
| Tests de integración contra PostgreSQL real | Los *mocks* de base de datos no detectan errores de SQL, de bloqueo ni de *triggers*. En CI se usa un contenedor de servicio de GitHub Actions. |
| Seguridad por defecto | `helmet`, CORS restringido, límite de intentos en el login, error idéntico para usuario inexistente y contraseña incorrecta, bcrypt, JWT con algoritmo fijado y el secreto obligatorio en producción. |
| Apagado ordenado (SIGTERM) | Termina las peticiones en curso antes de cerrar el *pool*, necesario detrás de Docker o Kubernetes. |

## Calidad y pruebas automatizadas

Hay 25 tests: reglas del flujo (incluido que todo estado pueda llegar a *cerrada*), autenticación, validación, visibilidad por rol, búsqueda y paginación, ciclo de vida completo con permisos, concurrencia, auditoría campo a campo, inmutabilidad del registro, comentarios, resumen IA con *fallback* y KPIs.

## Qué demuestra este proyecto

- Producto completo: frontend, API, base de datos, Docker y CI, con datos de demo y capturas reales.
- Reglas de negocio explícitas y testeadas: máquina de estados, permisos por rol y escalado automático de la gravedad.
- Garantías en la base de datos, no solo en el código: *trigger* de auditoría, `FOR UPDATE` contra la concurrencia y migraciones con *advisory lock*.

---

[← Volver al portafolio](../README.md)
