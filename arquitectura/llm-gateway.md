# llm-gateway

**Gateway multicliente para LLMs**: una única API compatible con OpenAI delante de OpenAI, Anthropic y modelos locales, con presupuesto, cuotas, enmascarado de datos personales, caché, *fallback* entre proveedores y métricas por cliente.

> 🇬🇧 *Multi-tenant LLM gateway (OpenAI-compatible) with per-tenant budgets, rate limits, PII redaction validated by checksum (Spanish DNI/NIE, IBAN, cards), tenant-isolated cache, provider fallback with circuit breaker and Prometheus metrics.*

> **Proyecto personal de aprendizaje · código privado · sin uso comercial.** Escrito desde cero, por mi cuenta y con datos ficticios, para practicar arquitectura, IA y sistemas. No contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y sus decisiones de diseño.

**Pruebas:** 38 tests automatizados con CI en verde

> Cuando una empresa pasa de un chatbot a decenas de asistentes para distintos clientes, el problema deja de ser el *prompt* y pasa a ser la plataforma: **quién gasta cuánto, qué datos salen de casa y qué pasa cuando un proveedor se cae**. Este proyecto resuelve esa capa.

---

## Qué resuelve

| Problema en producción | Solución en el gateway |
|---|---|
| Un cliente dispara la factura del proveedor | Presupuesto mensual por cliente (HTTP 402 al agotarse) y tope de `max_tokens` por petición |
| Un script en bucle satura la API | *Rate limiting* por cliente con *token bucket* y `Retry-After` |
| Se envían DNI, IBAN o teléfonos a un tercero | Enmascarado de PII **antes** de salir: DNI/NIE con letra de control, IBAN mod-97, tarjetas Luhn, e-mails y teléfonos |
| El proveedor principal tiene una caída | *Fallback* ordenado y *circuit breaker* por proveedor |
| Preguntas repetidas cuestan dinero | Caché TTL/LRU **aislada por cliente** |
| "¿Cuánto nos cuesta el cliente X?" | Registro de uso en SQLite (tokens, coste, latencia) y `/v1/usage` |
| Cambiar de modelo obliga a tocar el código de cada cliente | Los clientes usan *alias* (`chat-fast`, `chat-smart`...); el enrutado se cambia en la configuración |
| Hay que ver qué pasa en producción | Métricas Prometheus, `X-Request-ID` y cabeceras de diagnóstico |

## Arquitectura

```mermaid
flowchart LR
    C[Cliente / SDK OpenAI / n8n] -->|Bearer key| A[Auth<br/>hash SHA-256]
    A --> P[Política de modelos<br/>allowed_models]
    P --> R[Rate limit<br/>token bucket]
    R --> B[Presupuesto<br/>mensual]
    B --> X[Enmascarado PII]
    X --> K{Caché<br/>por cliente}
    K -->|HIT| C
    K -->|MISS| RT[Router<br/>fallback + circuit breaker]
    RT --> O[OpenAI]
    RT --> AN[Anthropic]
    RT --> L[Modelo local<br/>Ollama / vLLM]
    RT --> U[(Registro de uso<br/>SQLite)]
    RT -.-> M[/metrics Prometheus/]
```

## Decisiones técnicas

- **API compatible con OpenAI.** El SDK de OpenAI, LangChain o el nodo OpenAI de n8n funcionan cambiando solo la `base_url`. No hay que integrar nada nuevo en cada cliente.
- **Solo se reintenta lo que tiene sentido reintentar.** Un `429`, un `5xx` o un error de red pasan al siguiente proveedor. Un `400` o un `401` se devuelven tal cual, porque fallarían igual en todos y solo se gastaría dinero.
- **Circuit breaker con estado *half-open*.** Tras N fallos seguidos el proveedor se salta durante un periodo de enfriamiento. Después se deja pasar una petición de prueba, que cierra el circuito si va bien o lo reabre si falla.
- **PII validada, no solo con regex.** Se comprueban la letra del DNI/NIE, el mod-97 del IBAN y el algoritmo de Luhn de las tarjetas. Así no se destrozan números legítimos del prompt, como pedidos o importes.
- **Privacidad por diseño.** El registro guarda tokens, coste y latencia, nunca el texto de prompts ni de respuestas. Las API keys se guardan como hash SHA-256.
- **Caché con la clave de cliente dentro del hash.** Es imposible que un cliente reciba una respuesta generada para otro.
- **Componentes intercambiables.** El rate limiter y la caché son *in-process* (una réplica). Sus interfaces son mínimas para sustituirlos por Redis al escalar horizontalmente.

## Calidad y pruebas automatizadas

Cubren el flujo completo de la API (auth, políticas, PII, caché aislada, fallback, circuit breaker, 402/429/503 y coste), los adaptadores de OpenAI y Anthropic con `httpx.MockTransport` y la clasificación de errores. Los detectores de PII tienen casos positivos y casos de falso positivo. Los componentes con tiempo usan un reloj inyectable, así que los tests son deterministas y no tienen `sleep`.

## Qué demuestra este proyecto

- Diseño de plataforma: una capa común para muchos clientes y proveedores, sin tocar el código de cada cliente.
- Gestión de riesgos reales de la IA: costes descontrolados, fuga de datos personales y caídas del proveedor.
- Criterio de ingeniería: qué errores se reintentan y cuáles no, estado *half-open* del circuit breaker y relojes inyectables para tests deterministas.

---

[← Volver al portafolio](../README.md)
