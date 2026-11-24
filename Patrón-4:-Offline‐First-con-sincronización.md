### Problema

El usuario puede necesitar consultar su póliza o guardar una evidencia cuando no tiene conexión. Si Android dependiera siempre del backend, estas funciones quedarían bloqueadas.

### Solución

Se utiliza el patrón **Offline-First** para la consulta: la aplicación muestra primero lo guardado en el almacenamiento local y lo refresca con Solventa cuando existe conexión. Para el reporte de siniestros, la aplicación guarda un borrador local, que el cliente envía cuando tiene conexión.

### Aplicación en Solventa

La app guarda localmente:

- **Pólizas de la billetera**, junto con el certificado y el historial de cada póliza, en una caché cifrada con AES-256-GCM. La llave está en el Android Keystore y la caché es de cada usuario.
- **Fecha de la última actualización**, que la aplicación muestra junto con un aviso de que no hay conexión. Los datos de más de 30 días se marcan como antiguos.
- **Borradores del reporte de siniestro**, con sus fotos y videos, en el almacenamiento privado de la aplicación, hasta que se envían o el cliente los descarta.
- **La sesión:** el refresh token, cifrado con el Keystore, que se desbloquea con la biometría.

Cómo se sincroniza:

- Un monitor de conexión detecta que volvió la red y descarga de nuevo las pólizas, con hasta 3 intentos y esperas crecientes. Si la falla persiste, la aplicación lo avisa.
- La caché de pólizas se reemplaza completa con lo que responde el servidor, que es la fuente de verdad.
- Los borradores no se reenvían solos: sin conexión, la aplicación avisa que guardó el reporte como borrador y el cliente lo envía cuando la conexión vuelva.
- Al cerrar sesión se borra la caché de pólizas. Los borradores se guardan separados por usuario y se conservan hasta que se envían o el cliente los descarta.

### Razonamiento

Este patrón permite utilizar funciones importantes de Android en lugares con conexión inestable. También evita que el usuario pierda información mientras reporta un siniestro.

### Relación con los ASR

- **Disponibilidad:** permite consultar pólizas, certificados e historial, y guardar borradores, cuando no existe conexión.
- **EC07 – Seguridad:** la caché de pólizas se cifra con una llave del Keystore y se borra al cerrar sesión.
- **EC10 – Integridad:** el borrador conserva las evidencias hasta enviarlas, y el servidor calcula su huella SHA-256 al recibirlas.

También soporta HU08 (pólizas offline y sincronización) y HU04 (reporte de siniestro con evidencia y borrador).

### Ventajas

- Consulta de pólizas, certificados e historial sin conexión.
- No se pierden los borradores del reporte.
- Mejor experiencia con redes inestables.
- Actualización automática de las pólizas al recuperar la conexión.
- Caché de pólizas por usuario, cifrada y borrada al cerrar sesión, y borradores separados por usuario.

### Limitaciones

- La información local puede estar desactualizada: la aplicación muestra la fecha de la última actualización y marca como antiguos los datos de más de 30 días.
- Sin conexión solo se consulta. No hay escrituras offline, por lo que no hay conflictos que resolver: el servidor siempre gana.
- Los borradores no se envían solos: el cliente debe volver a enviarlos.
- Los borradores se guardan en el almacenamiento privado de la aplicación, sin cifrado propio.
- No todas las operaciones pueden ejecutarse offline: los pagos, la cotización y el envío del reporte necesitan conexión.

### Decisión de arquitectura

- **Contexto:** el diseño inicial planteaba una cola de operaciones pendientes que la aplicación sincronizaba de forma automática al recuperar la conexión.
- **Decisión:** el modelo offline-first se aplica a la consulta. Para el reporte de siniestros se guardan borradores locales, que el cliente envía de forma manual.
- **Razón:** se priorizó completar las historias de usuario comprometidas y mantener estable el MVP desplegado. Una cola de operaciones pendientes exige reintentos, idempotencia en el backend y manejo de conflictos.
- **Consecuencias:** las limitaciones descritas arriba.

### Evolución prevista

- **Envío automático de borradores:** la aplicación reenviaría el reporte al recuperar la conexión. El backend ya acepta la cabecera `Idempotency-Key` al registrar un siniestro, para no duplicarlo si el envío se repite.
- **Cifrado de los borradores** en el almacenamiento local.
- **Resolución de conflictos**, si se permitieran escrituras sin conexión.

### Diagrama

```mermaid
flowchart TB
    UI["Interfaz Android"]
    Coord["Coordinadores (billetera y siniestros)"]
    Cache[("Caché cifrada: pólizas, certificados e historial")]
    Drafts[("Borradores de reportes de siniestro")]
    Monitor["Monitor de conexión"]
    Sync["Sincronizador de pólizas"]
    Gateway["API Gateway"]
    API["API de Solventa"]
    Future["Evolución prevista:<br/>envío automático de borradores"]

    UI --> Coord
    Coord -->|Consulta inmediata| Cache
    Cache --> UI
    Coord -->|Guarda el borrador sin conexión| Drafts

    Monitor -->|Red disponible| Sync
    Sync -.->|Descarga de pólizas| Gateway
    Gateway --> API
    API -->|Pólizas actualizadas| Sync
    Sync -->|Reemplaza la caché| Cache

    Coord -.->|El cliente envía el reporte con conexión| Gateway
    Drafts -.-> Future
```
