# restore-drill

**Una copia de seguridad que nadie ha restaurado no es una copia: es una esperanza.** restore-drill restaura cada noche tus copias en un entorno aislado, comprueba que lo que vuelve está completo, íntegro y con datos recientes, mide cuánto tarda la recuperación (tu RTO real) y avisa si algo falla.

> 🇬🇧 *Automated backup restore drills: restores the newest backup (file archives, PostgreSQL dumps, SQLite) into a sandbox — temp directory or throwaway database that is always dropped — then verifies freshness, size, sidecar checksum, a per-file SHA-256 manifest, required paths, table row counts and business-level SQL assertions, measures the real RTO, and reports via Markdown/JSON, Prometheus textfile metrics and Teams/Slack/n8n webhooks. Ships with a hardened systemd timer and Prometheus alert rules; CI restores real dumps against PostgreSQL 16.*

> **Proyecto personal de aprendizaje · código privado · sin uso comercial.** Escrito desde cero, por mi cuenta y con datos ficticios, para practicar arquitectura, IA y sistemas. No contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y sus decisiones de diseño.

**Pruebas:** 16 tests automatizados con CI en verde

> Cualquiera que haya administrado copias de seguridad lo ha visto: el job de backup casi nunca falla de forma visible. Lo que pasa es que **termina "bien" cada noche mientras guarda un fichero vacío, un *dump* cortado a la mitad o una base de datos que dejó de recibir datos hace semanas**. Eso solo se descubre el día que hace falta restaurar, salvo que lo pruebes antes.

## Qué comprueba

| Antes de restaurar | Después de restaurar |
|---|---|
| Que la copia más reciente existe | **Ficheros**: rutas obligatorias, número mínimo de ficheros y **manifiesto SHA-256 fichero a fichero** |
| Que es reciente (`max_age_hours`) | **PostgreSQL / SQLite**: filas mínimas por tabla e integridad (`PRAGMA integrity_check`) |
| Que no está vacía y tiene el tamaño esperado | **Consultas de negocio**: "hay pedidos de las últimas 48 h" o "no hay totales negativos" |
| Que el checksum coincide con el `.sha256` generado al hacer la copia | **RTO**: el tiempo real de restauración frente al objetivo comprometido |

El ejemplo más habitual de fallo silencioso es el de la consulta de negocio: la copia se restaura perfectamente y tiene las tablas y el volumen esperados, **pero los datos son de hace un mes** porque el *dump* apunta a una réplica parada. En el informe de ejemplo es el caso de `crm-sqlite`.

## Cómo funciona

```mermaid
flowchart LR
    A[Copia más reciente<br/>tar · pg_dump · SQLite] --> B{Frescura, tamaño<br/>y checksum}
    B --> C[Restauración aislada<br/>carpeta temporal o BD desechable]
    C --> D[Verificación<br/>manifiesto · filas · consultas]
    D --> E[RTO medido]
    E --> F[Informe Markdown/JSON]
    E --> G[Métricas Prometheus]
    E --> H[Alerta Teams / Slack / n8n]
```

**Nunca se restaura sobre producción.** Los ficheros van a una carpeta temporal. Los *dumps* de PostgreSQL van a una base de datos con nombre aleatorio que se **borra siempre**, incluso si el simulacro falla, y las verificaciones se ejecutan en modo de solo lectura.

**Seguro ante copias manipuladas.** Antes de extraer nada, se rechazan los archivos con rutas que intentan salir del directorio (`../../etc/cron.d/...`), los enlaces que escapan y los ficheros de dispositivo. Además se usa el filtro `data` de `tarfile`.

## Despliegue como sysadmin

- `deploy/restore-drill.service` y `.timer`: ejecución nocturna después de las copias, con *sandboxing* de systemd (`ProtectSystem=strict`, copias en solo lectura, sin capacidades) y prioridad de E/S baja para no molestar a producción.
- `deploy/alerts.rules.yml`: reglas de Prometheus para avisar si una copia no se puede restaurar, si el simulacro deja de ejecutarse (el fallo más silencioso de todos) o si la restauración supera el RTO.
- Las métricas se escriben de forma atómica para que node_exporter nunca lea un fichero a medias, y el histórico JSONL permite ver la evolución del RTO.
- La alerta por webhook encaja con [opsdeck](opsdeck.md) o con un flujo de [n8n](n8n-automation-playbook.md).

## Calidad y pruebas automatizadas

Los tests cubren:

- Copia correcta, corrupción silenciosa detectada por el manifiesto, uso de la copia más reciente y frescura.
- Rutas que faltan y checksum externo.
- Archivo malicioso con *path traversal* que no se llega a extraer.
- RTO superado y copia inexistente.
- SQLite con consultas de negocio, datos antiguos y tabla inexistente.
- Informes, métricas, alertas y códigos de salida de la CLI.
- PostgreSQL real: *dump* en formato custom y SQL comprimido, base de datos temporal siempre eliminada y *dump* truncado que falla de forma controlada.

En CI se ejecutan con un servicio PostgreSQL 16, y un paso comprueba que los tests de PostgreSQL **no se han saltado**. La CI también se ejecuta cada semana, para que una actualización de dependencias no rompa las restauraciones sin que nadie se entere.

## Qué demuestra este proyecto

- Mentalidad de sistemas: **lo que no se prueba no existe**. Continuidad de negocio medible (RTO real) en lugar de supuesta.
- Operación segura: restauración aislada, limpieza garantizada, extracción defensiva y *hardening* de systemd.
- Integración con el ecosistema de operaciones: Prometheus y node_exporter, alertas, cron y systemd, y CI con bases de datos reales.

---

[← Volver al portafolio](../README.md)
