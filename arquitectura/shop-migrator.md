# shop-migrator

**Migra el catálogo de una tienda PrestaShop (o de cualquier CSV) a WooCommerce sin sustos.** Primero valida y enseña el plan sin escribir nada. Después migra de forma idempotente por SKU: se puede relanzar tantas veces como haga falta. Por último genera el mapa de redirecciones 301 para conservar el posicionamiento y los enlaces.

> 🇬🇧 *PrestaShop/CSV → WooCommerce catalogue migration: pre-flight validation (duplicate SKUs, broken images, inconsistent variations), dry-run plan, idempotent upsert by SKU incl. variations, retry with backoff on rate limits, and 301 redirect maps for nginx, Apache and the WordPress Redirection plugin.*

> **Proyecto personal de aprendizaje · código privado · sin uso comercial.** Escrito desde cero, por mi cuenta y con datos ficticios, para practicar arquitectura, IA y sistemas. No contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y sus decisiones de diseño.

**Pruebas:** 11 tests automatizados con CI en verde

> Pensado para tiendas con miles de productos con variaciones, clientes y pedidos. Lo que duele en una migración nunca es el *script* de copiar datos. Duele descubrir a mitad de proceso un SKU duplicado, relanzar el proceso y acabar con productos repetidos, o perder en un día el posicionamiento de años porque las URL antiguas dan 404.

## Flujo

```mermaid
flowchart LR
    A[Export de PrestaShop<br/>productos + combinaciones] --> N[Modelo neutro<br/>Product / Variation]
    G[CSV genérico] --> N
    N --> V{Validación}
    V -->|errores| B[Bloqueados<br/>no se migran]
    V --> P[plan: simulación<br/>crear / actualizar / omitir]
    P --> R[run: upsert por SKU<br/>+ variaciones en lote]
    R --> W[(WooCommerce)]
    R --> X[301: nginx · .htaccess · Redirection]
    V --> I[report.md + findings.json]
```

## Qué comprueba antes de migrar

| Nivel | Comprobación |
|---|---|
| ❌ error | Producto sin SKU: sin él no se puede relanzar el proceso sin duplicar |
| ❌ error | SKU duplicado, en productos y en variaciones. El lector **no deja que uno sobrescriba al otro en silencio**: un test lo cubre |
| ❌ error | Precio inválido, URL de imagen que no es http(s) y combinaciones de atributos repetidas |
| ⚠️ aviso | Variaciones con atributos incompletos, precio 0, producto sin categoría y slug repetido |

Los productos con errores **no se migran y no reciben redirección**: una 301 hacia una página que no existe sería peor que nada.

## Decisiones técnicas

- **Idempotencia por SKU**: antes de escribir se busca el producto por SKU. Si existe se actualiza; las variaciones se crean o actualizan con la API en lote. Lanzar el proceso dos veces deja el mismo resultado que lanzarlo una, y hay un test que lo comprueba.
- **Simulación real**: `plan` solo hace peticiones `GET`, y un test verifica que no se escribe nada.
- **Reintentos con *backoff***: los alojamientos de WooCommerce suelen limitar las importaciones masivas (HTTP 429). Los reintentos tienen espera exponencial, y la función de espera se puede inyectar para que los tests no tarden.
- **Modelo neutro**: PrestaShop y el CSV genérico se convierten al mismo modelo. Añadir otro origen, como Shopify o un ERP, es escribir un lector nuevo.

## Calidad y pruebas automatizadas

Una API de WooCommerce en memoria (`httpx.MockTransport`) permite probar:

- Que una segunda ejecución no duplica productos ni variaciones.
- Que la simulación no escribe nada.
- Los reintentos cuando la API responde 429.
- Los mapas de redirección, incluidas las URL con parámetros.
- La validación y los lectores de PrestaShop y del CSV genérico.

## Qué demuestra este proyecto

- Experiencia real de migraciones en e-commerce, convertida en una herramienta que se puede repetir sin riesgo.
- Pensar en las consecuencias de negocio: SEO, duplicados e informes que se pueden enseñar al cliente.
- Código preparado para fallar bien: validación previa, idempotencia, reintentos y un informe de lo que no se ha migrado y por qué.

---

[← Volver al portafolio](../README.md)
