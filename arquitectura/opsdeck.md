# opsdeck

**El centro de operaciones de marca blanca para un proveedor IT: monitoriza los servidores de todos tus clientes, reinicia servicios caídos sin entrar en bucles, puntúa la seguridad de cada máquina y controla la centralita con IA. Todo desde un panel con tu marca.**

> 🇬🇧 *White-label operations panel for IT service providers: HTTP/TCP/TLS/systemd/disk checks, safe auto-remediation (consecutive-failure threshold, per-server allowlist, maintenance windows, restart-loop breaker, post-restart verification), security posture grading (SSH, firewall, fail2ban, pending security updates, backup age), AI voice switchboard control, role-based API keys, a hash-chained append-only audit log, and an Ansible hardening playbook whose sudoers grants exactly the commands the panel can run.*

> **Proyecto personal · código privado.** Escrito desde cero, por mi cuenta y con datos ficticios; no contiene código, datos ni información de ningún empleador ni cliente. Esta página resume su arquitectura y decisiones de diseño. El código está disponible para revisión en procesos de selección.

**Stack:** Python · FastAPI · SSH · Ansible · **Pruebas:** 15 tests automatizados con CI en verde

![Panel de opsdeck en modo demo](../assets/opsdeck/panel.png)

> Pensado para proveedores IT que gestionan decenas de servidores Linux de clientes con webs, API, bases de datos, helpdesk y centralitas con IA. Lo difícil no es detectar que algo cae. Lo difícil es **arreglarlo automáticamente sin empeorarlo** y **demostrar después quién hizo qué**.

## Arquitectura

```mermaid
flowchart LR
    subgraph Panel["opsdeck (tu marca)"]
        UI[Panel web] --> API[API FastAPI + roles]
        API --> ENG[Motor de checks]
        ENG --> REM[Auto-remediación<br/>con antibucle]
        ENG --> SEC[Auditoría de seguridad]
        API --> AUD[(Auditoría encadenada<br/>SHA-256, solo añadir)]
        REM --> AUD
    end
    ENG -- HTTP / TCP / TLS --> SRV[Servidores de clientes]
    REM -- SSH + sudoers mínimo --> SRV
    SEC -- SSH solo lectura --> SRV
    API -- HMAC --> VOICE[voice-agent-backend<br/>centralita IA]
    REM --> ALR[Teams / Slack / n8n]
```

## Qué hace

| Área | Detalle |
|---|---|
| **Monitorización** | Checks HTTP (código y latencia), TCP, caducidad TLS, unidades systemd y disco, en paralelo y con límite de concurrencia |
| **Auto-remediación segura** | Reinicia un servicio solo cuando se cumplen las 5 reglas de abajo |
| **Seguridad** | Nota A–F por servidor: SSH (root, contraseñas, intentos), firewall, fail2ban, actualizaciones de seguridad pendientes y antigüedad de la última copia |
| **Centralita IA** | Cambia el modo de [voice-agent-backend](voice-agent-backend.md) (según horario, abierta, cerrada, vacaciones o solo guardia) y muestra sus métricas: llamadas, fuera de horario, citas y tickets |
| **Roles** | Claves de API con hash: `viewer` (dirección o cliente), `operator` (guardia) y `admin` (auditoría) |
| **Auditoría** | Cada acción queda registrada con su autor en un log **encadenado con SHA-256** que la base de datos no deja modificar |
| **Marca blanca** | Nombre, color e inicial del logo desde la configuración. Un mismo despliegue para cada cliente o para tu equipo |
| **Alertas** | Teams, Slack o cualquier webhook (por ejemplo un flujo de n8n), sin duplicados y con aviso de recuperación |

## Las 5 reglas de la auto-remediación

Reiniciar un servicio automáticamente es fácil. Hacerlo sin provocar un incidente mayor, no.

1. **Solo tras N fallos consecutivos.** Un pico puntual no reinicia nada.
2. **Solo unidades de la lista permitida de ese servidor.** La configuración no valida si un check intenta reiniciar algo que no está en la lista.
3. **Nunca durante una ventana de mantenimiento.** Se activa desde el panel con un clic y queda auditada.
4. **Como máximo X reinicios por ventana de tiempo.** Si se supera, el bucle se bloquea y se avisa a una persona: reiniciar sin fin esconde el problema real (en la captura, el Elasticsearch del helpdesk).
5. **Cada reinicio se verifica** volviendo a ejecutar el check, y queda en la auditoría con el motivo.

## Seguridad por diseño

- **Sin shell libre.** El ejecutor solo acepta una lista cerrada de comandos (`executor.py`). Cualquier otro comando, una inyección como `nginx; rm -rf /` o una ruta con `..` se rechazan antes de llegar al servidor.
- **sudoers mínimo.** El playbook de Ansible genera un sudoers que concede **exactamente** esos comandos. Un test comprueba en cada commit que ambas listas coinciden, y la CI valida el fichero con `visudo`. Si alguien compromete el panel, solo puede reiniciar los servicios que gestiona.
- **SSH estricto.** Solo clave, con comprobación de host conocida, y la clave restringida por IP de origen y sin *forwarding*.
- **Auditoría que no se puede reescribir.** Hay triggers de SQLite que bloquean `UPDATE` y `DELETE`. Si alguien con acceso al fichero los salta, la verificación de la cadena señala la fila manipulada.
- **Claves de API guardadas como hash** y comparadas en tiempo constante. El panel escapa todo lo que muestra.

## Hardening con Ansible

El playbook de Ansible deja cada servidor como espera la auditoría de seguridad:

- SSH sin root ni contraseñas.
- ufw con denegación por defecto y SSH solo desde las redes de administración.
- fail2ban con `recidive`.
- Actualizaciones de seguridad automáticas y auditd.
- El usuario `opsdeck` con su sudoers mínimo.

La CI hace un `--syntax-check` del playbook, renderiza el sudoers y lo valida con `visudo`.

## Calidad y pruebas automatizadas

Los tests cubren:

- La lista de comandos permitidos y la coherencia con el sudoers.
- La configuración que rechaza remediaciones inseguras.
- La clasificación de los checks.
- Las 5 reglas de reinicio, incluidos el bloqueo del bucle y su reapertura al pasar la ventana.
- Las ventanas de mantenimiento y las alertas sin duplicados.
- La nota de seguridad.
- La auditoría: bloqueo de modificaciones y detección de manipulación.
- Los roles y la auditoría de la API.
- La firma HMAC hacia la centralita.
- La marca blanca y el escenario completo de la demo.

## Qué demuestra este proyecto

- Administración de sistemas a escala de proveedor: muchos clientes y servidores heterogéneos, y automatización que **no empeora un incidente**.
- Seguridad aplicada de verdad: privilegio mínimo de extremo a extremo (panel, ejecutor, sudoers y SSH), hardening reproducible y trazabilidad a prueba de manipulación.
- Visión de plataforma: el mismo panel une la infraestructura, la centralita con IA y las alertas que orquesta n8n, con la marca de cada cliente.

---

[← Volver al portafolio](../README.md)
