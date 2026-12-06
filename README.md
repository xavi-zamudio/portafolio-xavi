# Portafolio · Xavier Zamudio Grau

**Technical Lead & Senior Full Stack Developer** · Barcelona · Remoto

Más de 10 años desarrollando software. Hoy lidero el desarrollo a medida, la infraestructura de servidores y la integración de IA en una empresa de software y servicios IT.

## Proyectos personales

Todos están escritos desde cero, por mi cuenta y con datos ficticios. No contienen código, datos ni información de ningún empleador ni cliente. **El código es privado:** cada enlace lleva a un resumen de su arquitectura, con diagramas, decisiones de diseño y pruebas. Son proyectos de aprendizaje, sin uso comercial.

| Proyecto | Resumen |
|---|---|
| [llm-gateway](arquitectura/llm-gateway.md) | Gateway multicliente para LLMs: presupuestos, *rate limiting*, enmascarado de PII, caché, *fallback* entre proveedores y métricas |
| [incident-manager](arquitectura/incident-manager.md) | Gestión de siniestros para flotas: React + Node/TypeScript + PostgreSQL, flujo con permisos por rol, auditoría y resumen con IA |
| [wp-fleet-guardian](arquitectura/wp-fleet-guardian.md) | Auditoría semanal automática de seguridad y salud para decenas de webs WordPress |
| [sql-guard-agent](arquitectura/sql-guard-agent.md) | Agente de IA sobre SQL con validación a nivel AST, aislamiento por cliente y conexión de solo lectura |
| [helpdesk-triage](arquitectura/helpdesk-triage.md) | Triaje con IA de tickets de Zammad, con reglas como respaldo, enmascarado de PII, evaluación y n8n |
| [verifactu-kit](arquitectura/verifactu-kit.md) | Registros VERI*FACTU de la AEAT: huella encadenada, verificación, QR y XML |
| [n8n-automation-playbook](arquitectura/n8n-automation-playbook.md) | 7 flujos de n8n listos para importar, con linter en CI y tests de la lógica de los nodos |
| [docs-rag-service](arquitectura/docs-rag-service.md) | RAG multicliente con búsqueda híbrida (BM25 + embeddings), citas verificadas, respuesta "no lo sé" y evaluación en CI |
| [shop-migrator](arquitectura/shop-migrator.md) | Migración PrestaShop/CSV → WooCommerce con validación previa, upsert idempotente por SKU y redirecciones 301 |
| [voice-agent-backend](arquitectura/voice-agent-backend.md) | Backend para centralitas con IA de voz: horario, citas, tickets, transferencia y red de seguridad tras la llamada |
| [opsdeck](arquitectura/opsdeck.md) | Laboratorio de operaciones y seguridad: monitorización, auto-reinicio seguro con antibucle, nota de seguridad por servidor, control de la centralita IA y auditoría encadenada |
| [restore-drill](arquitectura/restore-drill.md) | Simulacros automáticos de restauración: copias restauradas en entorno aislado, integridad, datos recientes y RTO medido, con systemd y Prometheus |

## Cómo encajan

No son ejercicios sueltos: forman una plataforma en la que cada pieza resuelve un problema habitual de un proveedor de servicios IT.

```mermaid
flowchart TB
    subgraph A["📞 Atención al cliente con IA"]
        direction LR
        CALL([Llamadas]) --> VOICE[voice-agent-backend]
        MAIL([Correo y web]) --> HD[(Helpdesk)]
        VOICE -- ticket --> HD
        HD --> TRIAGE[helpdesk-triage]
    end
    subgraph B["🤖 IA con garantías"]
        direction LR
        RAG[docs-rag-service] --> GW[llm-gateway]
        SQL[sql-guard-agent] --> GW
        GW --> LLM[(OpenAI · Anthropic · local)]
    end
    subgraph C["🛡️ Sistemas y operaciones"]
        direction LR
        OPS[opsdeck] -- vigila y repara --> SRV[(Servidores de clientes)]
        DRILL[restore-drill] -- prueba las copias --> SRV
        WPG[wp-fleet-guardian] -- audita las webs --> SRV
    end
    TRIAGE --> GW
    OPS -- modo de la centralita --> VOICE
    N8N{{n8n-automation-playbook}} -. orquesta .-> A
    N8N -. alertas .-> C
```

## Qué aporto

- **Liderazgo técnico**: coordino el equipo de desarrollo, defino la arquitectura y los estándares (plantillas de proyecto React + Node, revisión de código, despliegues) y respondo ante el cliente.
- **Plataformas a medida**: aplicaciones de gestión, ERP/CRM, facturación con Verifactu, suscripciones y pasarelas de pago, integraciones con *webservices* y migraciones masivas de datos.
- **Sistemas y seguridad**: administración de servidores Linux, *hardening* (SSH, firewall, fail2ban), copias automatizadas y verificadas, monitorización con reinicio automático controlado, Cloudflare y respuesta a incidentes.
- **SEO técnico y marketing digital**: auditorías sobre la web publicada, planes de acción para equipos de contenido, cambios masivos con historial y reversión, visibilidad en buscadores con IA (GEO/AEO, `llms.txt`), SEO local y medición con Search Console.
- **IA en producción**: asistentes y automatizaciones integrados en plataformas existentes, con control de costes y protección de datos personales.

## Sectores

Administración pública · Sanidad · Seguros y transporte · Comercio electrónico · Industria · Educación · Servicios profesionales

El detalle de mi experiencia por áreas técnicas está en [PROYECTOS.md](PROYECTOS.md).

## Experiencia

| Periodo | Puesto |
|---|---|
| 2022 – actualidad | **Gestinet** · Responsable del departamento de programación y de la infraestructura de servidores |
| 2016 – 2021 | **SMILICS Technologies** · IT Developer / Front-End |
| 2015 – 2016 | **e-GreenRabbit** · Webmaster |
| — | **Freelance** · Desarrollo y mantenimiento de más de 10 webs |
| 2014 – 2015 | **OpenDomo** · Prácticas |
| 2011 – 2012 | **Gestinet** · Prácticas |

## Formación

- Máster universitario en Desarrollo de Sitios y Aplicaciones Web, Frontend y Backend (2020–2021)
- CFGS Administración de Sistemas Informáticos en Red (ASIX) · Institut Joaquim Mir (2021–2022)
- CFGS Desarrollo de Aplicaciones Web (DAW) · Institut Joaquim Mir (2013–2015)
- CFGM Sistemas Microinformáticos y Redes (SMX) · Institut Joaquim Mir (2010–2012)
- Cisco Networking Academy: redes y mantenimiento

## Stack

**Lenguajes**: TypeScript / JavaScript, PHP, Python, Java, SQL · **Frameworks**: React, Node.js (Express), FastAPI, AngularJS · **Datos**: PostgreSQL, MySQL, MongoDB, Oracle · **CMS**: WordPress, PrestaShop, Joomla · **Sistemas**: Linux (Ubuntu/Debian), systemd, Docker, Nginx, Apache, Ansible, Cloudflare, CI/CD · **Seguridad**: SSH y sudoers de privilegio mínimo, ufw, fail2ban, Wordfence, *hardening*, copias automatizadas

**Idiomas**: catalán y castellano (nativos) · inglés técnico

## Contacto

[LinkedIn](https://www.linkedin.com/in/xavier-zamudio-grau/)
