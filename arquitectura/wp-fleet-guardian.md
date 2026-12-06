# wp-fleet-guardian

**Auditoría automática de seguridad y salud para un parque de webs WordPress.** Revisa decenas de sitios en paralelo y genera un informe HTML priorizado, con nota de la A a la F, recomendación concreta por hallazgo y comparación con la auditoría anterior. Se ejecuta cada semana en GitHub Actions y avisa si aparece algo grave.

> 🇬🇧 *Weekly security & health audit for fleets of WordPress sites: TLS expiry, security headers, exposed versions, XML-RPC, user enumeration, public debug.log, outdated core/plugins — with A–F grades, week-over-week diff and CI alerts.*

> **Proyecto personal de aprendizaje · código privado · sin uso comercial.** Escrito desde cero, por mi cuenta y con datos ficticios, para practicar arquitectura, IA y sistemas. No contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y sus decisiones de diseño.

**Pruebas:** 16 tests automatizados con CI en verde

> Cuando mantienes webs para muchos clientes, el riesgo no está en una web concreta, sino en **la que nadie ha mirado este mes**: un certificado que caduca el viernes, un `debug.log` público o un plugin con una vulnerabilidad conocida. Esta herramienta convierte esa revisión manual en un informe semanal automático.

![Informe de ejemplo](../assets/wp-fleet-guardian/report.png)

*Informe generado con datos simulados (`examples/report.html`).*

## Qué comprueba

| Área | Comprobaciones |
|---|---|
| **Disponibilidad** | Respuesta de la portada, códigos 4xx/5xx, tiempo de respuesta |
| **TLS** | Días hasta la caducidad del certificado (avisos a 21 y 7 días), certificado inválido, sitio sin HTTPS, redirección HTTP → HTTPS |
| **Cabeceras** | HSTS, CSP, protección contra *clickjacking*, `nosniff`, `Referrer-Policy`, versiones expuestas en `Server` y `X-Powered-By` |
| **WordPress** | Versión expuesta, `readme.html`, XML-RPC activo, enumeración de usuarios por la REST API, listado de `/uploads/`, `debug.log` público |
| **Actualizaciones** | Núcleo y plugins detectados, comparados con la última versión publicada en la API de WordPress.org |

Todas las comprobaciones son **pasivas**: son peticiones GET normales, como las de un navegador o un buscador. No hay fuerza bruta, ni explotación, ni escritura. **Úsala solo en sitios que administres o mantengas por contrato.**

## Auditoría semanal automática

Un workflow de GitHub Actions se ejecuta cada lunes y hace lo siguiente:

1. Lee la lista de webs del *secret* `SITES_YAML`, así las URL de los clientes no quedan en el repositorio público.
2. Descarga el informe de la semana anterior para calcular los hallazgos nuevos y los resueltos.
3. Publica una tabla resumen en la página de la ejecución (`GITHUB_STEP_SUMMARY`).
4. Guarda el HTML y el JSON como artefacto durante 90 días.
5. Falla si aparece algo `high` o `critical`, y GitHub envía la notificación.

## Diseño

- **Asíncrono y acotado**: audita decenas de webs en segundos sin saturar ningún servidor. La concurrencia es configurable.
- **Comparación de versiones semántica**: `3.0` y `3.0.0` cuentan como la misma versión. No hay falsos "desactualizado".
- **El informe trata el HTML de las webs como no fiable**: todo se escapa. Hay un test que comprueba que un `<script>` de una web auditada no se ejecuta en el informe.
- **Tests sin red**: `httpx.MockTransport` simula una web vulnerable, una bastionada, una caída y la API de WordPress.org. La sonda TLS se inyecta para probar los umbrales de caducidad de forma determinista.
- **Sin dependencias pesadas**: solo `httpx`, `pydantic` y `pyyaml`. El HTML es un único fichero, sin JavaScript, fácil de adjuntar en un correo al cliente.

## Calidad y pruebas automatizadas

## Qué demuestra este proyecto

- Automatizar el trabajo repetitivo de mantener decenas de webs de clientes.
- Seguridad aplicada con criterio: comprobaciones pasivas, prioridades y una recomendación concreta para cada hallazgo.
- Herramienta de equipo lista para usar: GitHub Actions programado, informes que se pueden enviar al cliente y lista de sitios guardada como *secret*.

---

[← Volver al portafolio](../README.md)
