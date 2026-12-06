# helpdesk-triage

**Triaje automático de tickets de soporte con IA para Zammad.** Cada ticket nuevo recibe categoría, prioridad, equipo, idioma, un resumen interno y un borrador de respuesta en el idioma del cliente (castellano, catalán o inglés). Todo se escribe en Zammad como grupo, prioridad, etiquetas y nota interna.

> 🇬🇧 *AI ticket triage for Zammad (TypeScript/Fastify): strict structured output validated with Zod, rules-engine fallback, guardrail so the AI can never downgrade an outage or security incident, PII masking, HMAC-verified webhook, eval set and n8n alert workflow.*

> **Proyecto personal de aprendizaje · código privado · sin uso comercial.** Escrito desde cero, por mi cuenta y con datos ficticios, para practicar arquitectura, IA y sistemas. No contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y sus decisiones de diseño.

**Stack:** Node.js · TypeScript · Fastify · Zod · **Pruebas:** 16 tests automatizados con CI en verde

> Pensado para un equipo de soporte técnico típico: webs caídas, webs comprometidas, correo, tiendas online, accesos y facturación. Lo importante no es que la IA acierte el 95 % de las veces, sino que **el 5 % restante nunca esconda una web caída ni un ataque**.

## Cómo funciona

```mermaid
flowchart LR
    Z[Zammad<br/>ticket nuevo] -->|webhook firmado HMAC| W[/webhooks/zammad/]
    W --> P[Enmascarado de PII<br/>DNI, IBAN, contraseñas…]
    P --> L{LLM<br/>salida estructurada}
    L -->|JSON válido| G[Controles]
    L -->|error / JSON inválido| R[Motor de reglas]
    R --> G
    G -->|prioridad mínima P1 si hay<br/>caída o incidente de seguridad| U[Zammad API<br/>grupo · prioridad · etiquetas · nota]
    G --> N[n8n: alerta de guardia si P1]
```

## Decisiones técnicas

- **Salida estructurada y validada**: se pide al modelo un `json_schema` estricto y la respuesta se valida con Zod. Una categoría inventada, un campo que falta o un JSON roto no llegan a Zammad: se aplica el motor de reglas.
- **La IA puede subir la prioridad, nunca bajarla por debajo de lo evidente**: si el texto indica una web caída o un incidente de seguridad, la prioridad mínima es P1, diga lo que diga el modelo. Cada vez que se aplica un control queda registrado en el resultado (`priority_raised_P4_to_P1`).
- **El triaje no se detiene nunca**: si el proveedor de IA falla o no está configurado, el motor de reglas (castellano y catalán) sigue funcionando.
- **Privacidad**: antes de salir hacia el modelo se enmascaran los e-mails, teléfonos, DNI/NIE, IBAN, tarjetas y las contraseñas que los clientes escriben en los tickets.
- **Webhook autenticado**: la firma `X-Hub-Signature` (HMAC-SHA1 del cuerpo exacto recibido) se comprueba con una comparación en tiempo constante.
- **Solo mensajes del cliente**: las notas internas y las respuestas de los agentes no se triagean.
- **Revisión humana**: con confianza baja, el ticket recibe la etiqueta `revisar`. El borrador de respuesta va siempre como nota interna; nunca se envía solo.

## Evaluación

`eval/` contiene 30 tickets etiquetados (castellano, catalán e inglés) y un script que mide la precisión por campo y lista cada fallo. Sirve para comparar el motor de reglas y el LLM con los mismos datos.

> Las reglas se ajustaron con este mismo conjunto, así que es un **test de regresión** y no un *benchmark*: en CI evita que un cambio en las reglas empeore casos que ya funcionaban. Para medir el LLM de verdad hay que añadir tickets reales anonimizados.

## Calidad y pruebas automatizadas

Los tests cubren:

- El conjunto de regresión y la detección de idioma.
- El enmascarado de PII, comprobando que no llega al modelo.
- La salida estructurada y el *fallback* ante un error HTTP, un JSON inválido o un error de red.
- El control que impide bajar la prioridad y la revisión humana.
- La firma HMAC y el filtrado de notas internas.
- La actualización de Zammad y el flujo completo del webhook con `fastify.inject`.

## Qué demuestra este proyecto

- IA integrada en un proceso real de soporte, con controles que hacen que sea segura en producción.
- Ingeniería de fiabilidad: *fallback* determinista, validación de esquema y revisión humana cuando la confianza es baja.
- Medir en lugar de suponer: conjunto de evaluación por campo y transparencia sobre qué significa ese dato.

---

[← Volver al portafolio](../README.md)
