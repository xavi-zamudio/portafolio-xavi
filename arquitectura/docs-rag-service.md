# docs-rag-service

**Chat de documentos multi-tenant que cita sus fuentes y prefiere decir "no lo sé" antes que inventar.** Cada cliente sube sus manuales, fichas técnicas o guías y pregunta en lenguaje natural. La respuesta llega con las fuentes exactas (documento, sección y página), y si el modelo cita algo que no existe, la respuesta se descarta.

![Retrieval](https://img.shields.io/badge/hit%403-100%25-brightgreen)

> 🇬🇧 *Multi-tenant document Q&A: SQLite FTS5 (BM25) + optional embeddings fused with RRF, heading-aware chunking, mandatory citations that are validated before returning, "I don't know" when retrieval finds nothing, and a retrieval evaluation (hit@k, MRR) in CI.*

> **Proyecto personal de aprendizaje · código privado · sin uso comercial.** Escrito desde cero, por mi cuenta y con datos ficticios, para practicar arquitectura, IA y sistemas. No contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y sus decisiones de diseño.

**Pruebas:** 13 tests automatizados con CI en verde

> Un RAG que responde bien el 90 % de las veces y se inventa el 10 % restante es peor que no tener RAG: el cliente deja de fiarse de todo. Aquí la prioridad es que **cada respuesta se pueda comprobar**.

## Cómo responde

```mermaid
flowchart LR
    Q[Pregunta + API key] --> T[Cliente<br/>según la key]
    T --> B[BM25 · FTS5<br/>solo docs del cliente]
    T --> E[Embeddings<br/>opcional]
    B --> F[Fusión RRF]
    E --> F
    F -->|ninguna fuente relevante| N[«No lo sé»<br/>sin llamar al LLM]
    F --> L[LLM con fuentes numeradas]
    L --> C{¿Cita las fuentes?<br/>¿Existen esas fuentes?}
    C -->|sí| R[Respuesta + fuentes]
    C -->|no, tras 1 reintento| N
```

## Decisiones técnicas

| Decisión | Por qué |
|---|---|
| **El cliente sale de la API key, nunca de la petición** | Aunque el que llama ponga otro identificador, no puede leer documentos ajenos. Cada consulta filtra por cliente y hay un test de aislamiento. |
| **Fragmentos que respetan los títulos** | Cada fragmento conserva su ruta de secciones (`Ortodoncia invisible > Garantía`) y la página en los PDF. La cita lleva al punto exacto. |
| **BM25 con FTS5, sin servidor vectorial** | Para cientos de documentos por cliente, SQLite basta: no hay infraestructura extra, se despliega con un solo fichero y las búsquedas ignoran acentos. |
| **Embeddings opcionales con Reciprocal Rank Fusion** | Las palabras clave fallan con los sinónimos ("devolver" frente a "periodo de prueba"). La búsqueda semántica los encuentra, y RRF combina los dos rankings sin calibrar puntuaciones. Hay un test que lo demuestra. |
| **Citas obligatorias y verificadas** | Una respuesta sin citas, o con citas a fuentes inexistentes, se reintenta una vez y después se sustituye por "no lo sé". |
| **Sin fuentes, no se llama al modelo** | Si no hay nada relevante, se responde sin LLM: no hay coste ni tentación de inventar. |
| **Volver a subir un documento es idempotente** | Se compara un hash del contenido: si no ha cambiado, no se reindexa; si ha cambiado, sus fragmentos se sustituyen. |

## Evaluación de la búsqueda

Una evaluación automática mide la búsqueda con preguntas etiquetadas sobre documentos ficticios de dos clientes: una clínica y una empresa industrial. Se ejecuta en CI.

La CI falla si la calidad baja de `hit@3 ≥ 0.9`. Los casos de sinónimos, donde las palabras de la pregunta no aparecen en el texto, los cubre la búsqueda híbrida y tienen su propio test (`test_hybrid_retrieval_finds_synonyms`). Es un conjunto pequeño y sirve para detectar regresiones. Para cada cliente real conviene crear su propio conjunto de preguntas.

## Calidad y pruebas automatizadas

Los tests cubren:

- La fragmentación por títulos y que la consulta FTS sea segura frente a la entrada del usuario.
- La calidad mínima de la búsqueda y el aislamiento entre clientes.
- La idempotencia al volver a subir un documento.
- RRF y la búsqueda híbrida.
- La validación de citas, con su reintento y su rechazo.
- Que no se llama al LLM cuando no hay fuentes.
- La API completa con dos clientes.

## Qué demuestra este proyecto

- RAG con criterio de producción: la fiabilidad y la trazabilidad pesan más que la demo vistosa.
- Elegir la herramienta justa: SQLite FTS5 en lugar de infraestructura vectorial cuando el volumen no la necesita, dejando abierto el camino híbrido.
- Medir la búsqueda con hit@k y MRR y explicar con honestidad qué significan esas cifras.

---

[← Volver al portafolio](../README.md)
