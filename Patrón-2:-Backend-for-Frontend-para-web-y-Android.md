### Problema

El portal web y la aplicación Android consumen las mismas capacidades de negocio, pero tienen necesidades diferentes.

El portal web ofrece procesos completos para clientes, asesores y operaciones. Android necesita respuestas optimizadas para dispositivos móviles y funciones como biometría, cámara, geolocalización y modo offline.

Utilizar exactamente los mismos endpoints para ambos canales podría producir respuestas demasiado grandes, múltiples llamadas y acoplamiento entre las interfaces.

### Solución prevista

Se plantea el patrón **Backend for Frontend**, con una fachada especializada para cada canal:

- **BFF Web:** atiende las operaciones del portal web.
- **BFF Móvil:** atiende las operaciones de Android.

Los BFF recibirían las solicitudes, consultarían los servicios del dominio y adaptarían las respuestas a las necesidades del canal. No contendrían reglas del negocio asegurador: las reglas de cotización, perfilamiento, suscripción, pólizas, pagos y siniestros permanecerían en los servicios compartidos.

Para reducir el esfuerzo, los BFF se implementarían inicialmente como módulos o controladores separados dentro del mismo despliegue en ECS Fargate.

### Estado actual

Solventa expone una **API única compartida** por el portal web, Android y los socios. Todavía no hay BFF separados. Las diferencias entre canales se resuelven así:

- **Autenticación:** la web usa un refresh en cookie HttpOnly con protección CSRF (`/api/v1/auth/web/*`). Android usa tokens bearer (`/api/v1/auth/*`).
- **Endpoints propios de cada canal:**
  - Android: notificaciones, asistencias, prestadores, certificados y enlaces, evidencias.
  - Web: operaciones, desembolsos, socios y auditoría.
- **Necesidades móviles en el cliente:** la biometría, la cámara, la ubicación y la caché offline cifrada con sincronización viven en la app, no en el servidor.
- **Servicios de dominio compartidos:** identidad, perfilamiento, cotización, pólizas, pagos, siniestros y socios son módulos de un mismo backend. La decisión de suscripción vive dentro del perfilamiento.

### Tácticas

| Táctica | Estado |
|---------|--------|
| Validar entradas | Aplicada: cada solicitud se valida en la API |
| Ocultar componentes internos | Aplicada: los clientes llegan solo a través del gateway |
| Mantener contratos estables | Aplicada: contratos versionados con `/api/v1` |
| Separar interfaces por canal | Parcial: sesión y endpoints propios de cada canal |
| Agregar solicitudes | No aplicada |
| Reducir viajes de red | No aplicada: Android hace varias llamadas |

### Razonamiento

El patrón fue seleccionado porque web y Android representan experiencias diferentes. Separar sus fachadas permitiría modificar cada canal sin alterar el otro y reducir la cantidad de solicitudes realizadas por Android.

No se seleccionaron backends completamente independientes porque duplicarían reglas, datos y esfuerzo de mantenimiento.

### Relación con los ASR

- **EC01 – Latencia:** hoy no hay agregación en el servidor. Un BFF Móvil con respuestas agregadas reduciría los viajes de red de Android.
- **EC07 – Seguridad:** se resuelve en la API y en el gateway, no en el BFF.
- **EC08 – Control de acceso:** los roles y scopes se validan en la API.
- **Facilidad de modificación:** los endpoints y la sesión propios de cada canal permiten cambios parcialmente independientes.

### Ventajas

- Servicios del dominio compartidos, sin duplicar reglas.
- Una sola API que mantener.
- Endpoints propios para las necesidades de cada canal.
- Contratos versionados que se mantienen estables.

### Limitaciones

- Android hace varias solicitudes donde un BFF podría entregar una sola respuesta.
- Los cambios de un canal pueden afectar a los demás, porque comparten los endpoints comunes.
- Con los BFF habría que mantener dos fachadas y vigilar que no dupliquen lógica.

### Decisión de arquitectura

- **Contexto:** el diseño inicial planteaba un BFF Web y un BFF Móvil detrás del API Gateway.
- **Decisión:** se mantuvo una API única compartida por todos los canales, con endpoints y sesión propios de cada uno.
- **Razón:** se priorizó completar las historias de usuario comprometidas y mantener estable el MVP desplegado. Crear los BFF exigía cambiar la web, Android, el backend y la infraestructura, con una estimación de 16 a 26 días-persona.
- **Consecuencias:** las limitaciones descritas arriba. El patrón queda documentado como evolución, no como una parte implementada.

### Evolución prevista

- **Módulos `bff/web` y `bff/movil`** dentro del mismo backend, con las rutas `/api/v1/web/…` y `/api/v1/movil/…`. Llamarían a los servicios de dominio dentro del proceso.
- **Respuestas agregadas para Android**, por ejemplo un resumen de inicio con pólizas, siniestros recientes y notificaciones sin leer.
- **Migración gradual:** primero el backend, luego los clientes. Se mantendrían las rutas actuales mientras las versiones instaladas de Android sigan en uso.
- **Rutas por canal en el API Gateway**, con límites de consumo propios (ver el Patrón 1).

### Diagrama

```mermaid
flowchart TD
    Web["Portal Web"]
    Mobile["Aplicación Android"]
    Gateway["API Gateway"]

    subgraph API["API única de Solventa (un solo backend)"]
        Identity["Identidad y Consentimiento"]
        Risk["Perfilamiento"]
        Rating["Cotización"]
        Policy["Pólizas"]
        Payments["Pagos"]
        Claims["Siniestros"]
        Partners["Distribución y Socios"]
    end

    Web -->|HTTPS| Gateway
    Mobile -->|HTTPS| Gateway
    Gateway --> API

    Rating --> Risk
    Rating --> Policy
    Payments --> Policy

    Future["Evolución prevista:<br/>BFF Web y BFF Móvil<br/>como módulos del mismo backend"]
    Gateway -.-> Future
    Future -.-> API
```
