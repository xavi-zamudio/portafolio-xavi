# voice-agent-backend

**El backend que convierte un agente de voz con IA en una centralita de verdad.** Contesta 24/7, sabe si la empresa está abierta, da citas sin solaparlas, recoge contactos y tickets, pasa la llamada a una persona cuando toca y, si algo sale mal durante la llamada, **crea igualmente el ticket a partir de la transcripción**.

> 🇬🇧 *Backend for AI phone receptionists (Retell / Vapi custom functions): business hours in the client's time zone with split shifts and holidays, appointment slots without double booking, lead and ticket capture with phone validation and urgency detection, conditional call transfer, a post-call "safety net" that turns any unresolved call into a ticket, signed webhooks and outcome stats.*

> **Proyecto personal de aprendizaje · código privado · sin uso comercial.** Escrito desde cero, por mi cuenta y con datos ficticios, para practicar arquitectura, IA y sistemas. No contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y sus decisiones de diseño.

**Stack:** Node.js · TypeScript · Fastify · Zod · **Pruebas:** 12 tests automatizados con CI en verde

> Muchas empresas pierden una parte importante de sus llamadas fuera de horario o en horas punta, y una centralita con IA lo resuelve. Pero el modelo de voz es la parte fácil. Lo difícil es que **no invente horarios ni huecos** y que **ninguna llamada se pierda** aunque el modelo falle.

## Cómo encaja

```mermaid
sequenceDiagram
    participant C as Cliente al teléfono
    participant V as Agente de voz (Retell / Vapi)
    participant B as voice-agent-backend
    participant H as Helpdesk / Agenda
    C->>V: "Quería cita para una revisión"
    V->>B: POST /tools/find_appointment_slots (firmado HMAC)
    B-->>V: { slots, say: "Tengo el lunes 14 a las 11:30…" }
    V->>C: lee `say`
    C->>V: "El lunes me va bien"
    V->>B: POST /tools/book_appointment
    B->>H: reserva (sin solapes)
    B-->>V: { ok, say: "Reservado para el lunes 14 a las 11:30." }
    V->>B: POST /webhooks/call-ended
    B->>B: ¿se resolvió? si no → ticket con la transcripción
```

## Herramientas para el agente

| Herramienta | Qué hace | Detalle |
|---|---|---|
| `check_business_hours` | Indica si está abierto y cuándo vuelve a abrir | Usa la zona horaria del negocio, no la del servidor. Tiene en cuenta turnos partidos, festivos y fines de semana |
| `find_appointment_slots` | Propone huecos libres | Solo dentro del horario y con al menos 1 h de antelación. La duración depende del servicio: una cita de 60 min no se ofrece a las 13:30 si se cierra a las 14:00 |
| `book_appointment` | Reserva | Vuelve a comprobar el hueco en el momento de reservar: no hay dobles reservas |
| `capture_lead` | Registra un cliente potencial | Valida y normaliza el teléfono español |
| `create_ticket` | Crea una incidencia | Detecta la urgencia por palabras clave configurables y lee la referencia separada por caracteres |
| `transfer_call` | Pasa la llamada a una persona | Solo si el departamento está disponible (la guardia, siempre). Si no, propone tomar los datos |

Cada respuesta incluye `say`, una frase lista para leer en voz alta. **El modelo no tiene que redactar datos**, solo leerlos. Así se evita que se invente una hora o una referencia.

## Red de seguridad al acabar la llamada

`POST /webhooks/call-ended` recibe la llamada analizada por la plataforma de voz. Si durante la conversación no se creó ningún ticket, contacto, cita ni transferencia (porque el cliente colgó, el modelo se lió o falló una herramienta), **se crea un ticket con el resumen y la transcripción**, marcado como urgente si corresponde. Si el agente ya lo resolvió, no se duplica nada.

`GET /stats` devuelve las llamadas atendidas, cuántas fueron fuera de horario, el resultado de cada una y la `actionable_rate`, es decir, el porcentaje de llamadas que acabaron en algo útil para el equipo.

## Control desde el panel de operaciones

`POST /admin/mode` (firmado) permite forzar el estado de la centralita sin tocar la configuración: `auto` (sigue el horario), `open`, `closed`, `holiday` (mensaje de vacaciones) u `oncall_only` (solo pasa llamadas a la guardia). Lo usa [opsdeck](opsdeck.md), el panel de operaciones, para cerrar la centralita ante una caída o activar las vacaciones con un clic.

## Configuración por cliente

Todo el comportamiento cambia con un JSON: horario con turnos partidos, festivos, departamentos y teléfonos, servicios y su duración, y palabras de urgencia. Un mismo despliegue sirve para negocios muy distintos. Hay un ejemplo en `config/agent.example.json` y el prompt del agente está en `prompts/receptionist.md`.

En la plataforma de voz, cada *custom function* apunta a `POST https://tu-servidor/tools/<nombre>` y el webhook de fin de llamada a `/webhooks/call-ended`. Todas las peticiones van firmadas con HMAC-SHA256 del cuerpo en `X-Signature`.

## Calidad y pruebas automatizadas

Los tests cubren:

- La zona horaria, los turnos partidos, los festivos y la próxima apertura, cruzando el fin de semana y la pausa de mediodía.
- La firma de las peticiones.
- La frase `say` y la validación de teléfonos.
- La urgencia por palabras clave.
- Los huecos dentro del horario, las dobles reservas, y las reservas fuera de horario o en festivo.
- La transferencia condicionada y el modo forzado desde el panel de operaciones.
- La red de seguridad al acabar la llamada, sin duplicados, y las estadísticas.

> Los adaptadores de almacenamiento y de helpdesk son en memoria (`MemoryStore`). En producción se sustituyen por una base de datos y por Zammad u otro helpdesk, implementando la interfaz `Helpdesk`.

## Qué demuestra este proyecto

- Llevar la IA de voz a producción: el valor no está en el modelo, sino en las herramientas fiables que lo rodean.
- Diseño defensivo: datos que se leen y no se generan, validación, firmas y una red de seguridad para que nunca se pierda una llamada.
- Un producto configurable por cliente, medible (`/stats`) y probado con fechas reales y zonas horarias.

---

[← Volver al portafolio](../README.md)
