# Experiencia por áreas

Resumen del tipo de trabajo que he hecho a lo largo de mi carrera, agrupado por competencias. Por confidencialidad **no menciono clientes, proyectos concretos ni datos de ningún empleador**. Los proyectos enlazados son **personales**: los he escrito desde cero, por mi cuenta y con datos ficticios. Su código es privado; cada enlace lleva a un resumen de arquitectura.

Sectores con los que he trabajado: administración pública, sanidad, seguros y transporte, comercio electrónico, industria, educación, servicios profesionales y consultoría.

---

## 🏗️ Plataformas a medida

- Aplicaciones web de gestión con React y Node.js: flujos de trabajo con estados, permisos por rol, auditoría, paneles de indicadores y búsquedas avanzadas.
- Integraciones con *webservices* y API de terceros, con análisis de requisitos, desarrollo por fases y pruebas con Postman.
- Migraciones de datos desde sistemas heredados: análisis del origen, transformación, validación y carga.
- ERP/CRM a medida: nuevos módulos, fichas técnicas, listados y permisos.
- Facturación electrónica con Verifactu: generación de registros, encadenamiento de huellas e integración en aplicaciones de gestión.

> Proyectos personales relacionados: [incident-manager](arquitectura/incident-manager.md) y [verifactu-kit](arquitectura/verifactu-kit.md).

## 🛒 Comercio electrónico

- Desarrollos a medida en WooCommerce y PrestaShop: suscripciones, atributos y variaciones, precios por tipo de cliente B2B, catálogos generados automáticamente y facturas en PDF.
- Integración de pasarelas de pago y TPV bancarios.
- Migraciones completas de tiendas (productos con variaciones, usuarios, pedidos y atributos) cuidando el SEO con redirecciones.
- Webs multicatálogo y multiidioma, y campañas comerciales.

> Proyecto personal relacionado: [shop-migrator](arquitectura/shop-migrator.md).

## 📈 SEO técnico y marketing digital

He diseñado y desarrollado herramientas de trabajo para auditar y mejorar el SEO de parques de webs WordPress, y las uso en el día a día con equipos de contenido y marketing. Mi método:

```mermaid
flowchart LR
    A[Rastreo de la web real<br/>sitemap · robots · HTML publicado] --> B[Auditoría priorizada<br/>plan de acción en Excel]
    B --> C[Cambios masivos<br/>vista previa y confirmación]
    C --> D[Historial y reversión<br/>quién, qué y cuándo]
    D --> E[Medición<br/>Search Console antes / después]
    E --> F[Estrategia con IA<br/>revisión humana]
    F --> A
```

- **Auditoría técnica sobre la web publicada**, no solo sobre la base de datos: códigos de estado y redirecciones del sitemap, *noindex* incoherentes, canonical, titles y H1 reales (también con constructores visuales), imágenes sin ALT tal como se ven, datos estructurados, Open Graph y hreflang.
- **Plan de acción que entiende cualquier equipo**: tareas ordenadas por prioridad, dónde se arregla cada una, quién puede hacerlo y un ejemplo.
- **Cambios masivos seguros**: importación desde Excel/CSV con vista previa, cambios de indexación solo con confirmación explícita, historial por lote y por página y reversión.
- **Compatibilidad con los plugins SEO habituales** (Yoast, Rank Math, SEOPress, The SEO Framework y All in One SEO) y webs multilingües y multisitio.
- **Visibilidad en buscadores con IA (GEO/AEO)**: exportación del contenido a Markdown, `llms.txt` y mejoras de citabilidad para que las IA entiendan y citen la web.
- **SEO local, IndexNow, velocidad (PageSpeed) y redirecciones 301** automáticas al cambiar una URL.
- **Canibalización de keywords** con búsquedas reales de Search Console y propuestas asistidas por IA.
- **Estrategia y contenidos con IA**: estrategias medidas con Search Console comparando el mismo periodo antes y después, ideas para el blog y borradores con traducciones e imagen, siempre revisados por una persona antes de publicar.

## 🤖 IA aplicada

- Asistentes y automatizaciones con LLMs integrados en plataformas existentes, con control de costes y protección de datos personales.
- Centralitas telefónicas con IA: atención fuera de horario, citas, tickets y paso a una persona.
- Chat sobre documentación y agentes sobre bases de datos con garantías de seguridad.

> Proyectos personales relacionados: [llm-gateway](arquitectura/llm-gateway.md), [sql-guard-agent](arquitectura/sql-guard-agent.md), [docs-rag-service](arquitectura/docs-rag-service.md), [helpdesk-triage](arquitectura/helpdesk-triage.md) y [voice-agent-backend](arquitectura/voice-agent-backend.md).

## ⚙️ Automatización (n8n)

- Flujos de integración entre helpdesk, ERP, extranets y centralitas con IA.
- Resúmenes diarios de copias de seguridad, monitorización con reinicio automático controlado y avisos en Teams.
- Generación de contenido con IA con aprobación humana.

> Proyecto personal relacionado: [n8n-automation-playbook](arquitectura/n8n-automation-playbook.md).

## 🔐 Sistemas, seguridad y mantenimiento

- Administración de servidores Linux (Ubuntu/Debian) con webs, API, bases de datos, helpdesk (Zammad y Elasticsearch) y servicios de IA.
- *Hardening* (SSH, firewall, fail2ban), Cloudflare, copias completas e incrementales con verificación y monitorización.
- Respuesta a incidentes: detección de infecciones, limpieza, restauración y refuerzo posterior.
- Migraciones de servidor, de CMS y de datos con corte planificado y sin pérdida de servicio.
- Mantenimiento continuado de parques de webs: actualizaciones, seguridad, rendimiento (PageSpeed, caché) y RGPD.
- Administración de plataformas de formación (Moodle, BigBlueButton) y de helpdesk.

> Proyectos personales relacionados: [opsdeck](arquitectura/opsdeck.md), [restore-drill](arquitectura/restore-drill.md) y [wp-fleet-guardian](arquitectura/wp-fleet-guardian.md).

## Stack

SEO: Yoast · Rank Math · SEOPress · Search Console · PageSpeed · IndexNow · `llms.txt` · Schema.org

React · Node.js · TypeScript · PHP · Python · WordPress / WooCommerce · PrestaShop · Joomla · Moodle · MySQL · PostgreSQL · Zammad · Elasticsearch · Linux · Nginx / Apache · Docker · Ansible · Cloudflare · n8n · Verifactu · pasarelas de pago
