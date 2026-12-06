# verifactu-kit

**Librería en Python para generar registros de facturación VERI\*FACTU**, el sistema de facturación verificable de la AEAT (RD 1007/2023 y Orden HAC/1177/2024). Calcula la huella SHA-256 de cada factura y la encadena con la anterior, guarda los registros sin posibilidad de modificarlos, verifica la integridad de la cadena y genera el código QR y el XML de alta y de anulación.

> 🇬🇧 *Python toolkit for Spain's VERI*FACTU e-invoicing records: SHA-256 fingerprint chain per issuer, append-only storage, tamper detection, AEAT verification QR and RegistroAlta/RegistroAnulacion XML.*

> **Proyecto personal de aprendizaje · código privado · sin uso comercial.** Escrito desde cero, por mi cuenta y con datos ficticios, para practicar arquitectura, IA y sistemas. No contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y sus decisiones de diseño.

**Pruebas:** 19 tests automatizados con CI en verde

> Reúne lo que hay que tener bien resuelto en cualquier software de facturación español que deba cumplir VERI\*FACTU.

## Qué incluye

| Pieza | Detalle |
|---|---|
| **Huella** (`huella.py`) | SHA-256 sobre la cadena `Campo=valor&…` en el orden que fija la AEAT, para altas y anulaciones. Resultado en hexadecimal en mayúsculas (64 caracteres). `canonical()` devuelve la cadena exacta que se calcula, para depurar con el validador de la AEAT. |
| **Encadenamiento** (`chain.py`) | Cada registro lleva la huella del anterior del mismo emisor. Se rechazan duplicados, anulaciones de facturas inexistentes y marcas de tiempo que retroceden. |
| **Almacenamiento inalterable** | Registros en SQLite con *triggers* que impiden `UPDATE` y `DELETE`. |
| **Verificación** | `verify()` recalcula todas las huellas y enlaces y detecta cualquier manipulación, incluso si alguien desactiva los *triggers* y edita la base de datos a mano. Hay un test que lo simula. |
| **QR** (`qr.py`) | URL del servicio de cotejo con `nif`, `numserie` (codificado), `fecha` (DD-MM-AAAA) e `importe`, para producción o preproducción y para sistemas VERI\*FACTU o no VERI\*FACTU. Imagen PNG con corrección de errores nivel M. |
| **XML** (`xml.py`) | `RegistroAlta` y `RegistroAnulacion` con el espacio de nombres `SuministroInformacion`: desglose de IVA, destinatario, encadenamiento (`PrimerRegistro` / `RegistroAnterior`), `SistemaInformatico`, `TipoHuella` y `Huella`. |
| **Modelo validado** | NIF de 9 caracteres, número de serie en ASCII imprimible de hasta 60 caracteres, destinatario obligatorio salvo en facturas simplificadas (F2), importes con `Decimal` redondeados por línea y fechas con zona horaria obligatoria. |

## Fuera de alcance

- **Envío SOAP a la AEAT y firma con certificado**: corresponden a la capa de transporte de cada integración, porque dependen del certificado del cliente y del entorno.
- **Registros de evento** de los sistemas no VERI\*FACTU.

> **Antes de usarlo en producción**, valida los XML contra el XSD oficial y las huellas con el entorno de pruebas de la AEAT. Las especificaciones se actualizan; consulta siempre la versión vigente en la sede electrónica.

## Calidad y pruebas automatizadas

Los tests cubren:

- El formato exacto de la cadena de la huella y que cambie al modificar cualquier campo.
- El redondeo de importes y las validaciones del modelo.
- El encadenamiento de altas y anulaciones y las reglas de la cadena.
- Los *triggers* que impiden modificar registros y la detección de manipulación.
- Los parámetros y entornos del QR y la estructura del XML.

## Qué demuestra este proyecto

- Dominio regulatorio español resuelto con rigor: formatos de la AEAT, redondeo con `Decimal` y validaciones.
- Integridad de datos verificable: encadenamiento, almacenamiento que no se puede modificar y detección de manipulación probada.
- Honestidad técnica: alcance y límites documentados, como el envío SOAP y la firma con certificado.

---

[← Volver al portafolio](../README.md)
