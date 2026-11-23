### Problema

Solventa será consumida por el portal web, Android y sistemas externos de socios. Permitir que estos clientes accedan directamente a los servicios internos dificultaría la seguridad, el control del tráfico y el versionamiento de las APIs.

### Solución

Se utiliza el patrón **API Gateway** como punto único de entrada. En AWS, el tráfico llega por **CloudFront**, que reenvía las rutas de la API a un **API Gateway HTTP API**. El gateway las envía por un **VPC Link** a un balanceador interno y a la API de Solventa en ECS Fargate.

El gateway se encarga de:

- Recibir las solicitudes por HTTPS.
- Aplicar límites de consumo (por defecto, 100 solicitudes por segundo, con ráfagas de 200).
- Registrar los accesos en CloudWatch.
- Ocultar los servicios internos: el balanceador no es accesible desde internet.
- Enrutar las solicitudes a la API.

El gateway **no autentica ni autoriza**. Esas responsabilidades están en la API:

- **Clientes y personal interno:** JWT firmado con RS256, con los roles verificados en cada endpoint.
- **Socios:** credenciales OAuth con scopes por endpoint.
- **Sistemas externos:** la telemetría usa `X-API-Key` y el job interno de notificaciones usa `X-Clave-Interna`.
- **Pasarela de pagos:** el webhook va firmado.

### Aplicación en Solventa

- Web, Android y socios entran por el mismo gateway y llegan a la misma API. Los contratos están versionados con el prefijo `/api/v1`.
- Una sola ruta comodín reenvía todo al backend. No hay rutas por canal ni BFF (ver el Patrón 2).
- Las solicitudes de seguros embebidos se identifican con las credenciales y los scopes del socio, y las atiende el módulo Distribución y Socios dentro de la misma API.

El API Gateway no contiene reglas de cotización, pagos o pólizas. Estas permanecen en los servicios de dominio.

### Razonamiento

El patrón fue seleccionado porque Solventa expone funcionalidades a clientes con necesidades y permisos diferentes. Un punto único de entrada permite controlar el tráfico, ocultar la arquitectura interna e incorporar nuevos socios sin exponer los servicios.

Además, AWS API Gateway es un servicio administrado, por lo cual reduce el esfuerzo de implementación y operación para el equipo.

### Relación con los ASR

- **EC07 – Seguridad:** las comunicaciones están cifradas en CloudFront y en API Gateway. La autenticación se valida en la API.
- **EC08 – Control de acceso:** los roles y los scopes se validan en la API antes de ejecutar cada operación.
- **EC13 – Facilidad de integración:** contratos versionados (`/api/v1`) y una API para socios con credenciales y scopes.
- **EC03 – Escalabilidad:** el gateway aplica límites de consumo. La ingesta de telemetría usa además una cola SQS (EC04).

### Ventajas

- Punto único de acceso.
- Servicios internos ocultos.
- APIs versionadas (`/api/v1`).
- Control del tráfico.
- Servicio administrado, con poco esfuerzo de operación.

### Limitaciones

- El gateway se convierte en un componente crítico.
- Una configuración incorrecta puede bloquear todos los canales.
- No debe acumular reglas del negocio.
- No valida tokens: el tráfico sin autenticar llega hasta la API y consume sus recursos.
- Con una sola ruta no hay límites ni políticas distintas por canal.
- El gateway tiene además una URL directa, que se reserva para diagnóstico.

### Decisión de arquitectura (Sprint 3)

- **Contexto:** el diseño inicial planteaba un gateway que validara la autenticación y los permisos, y que enrutara a un BFF Web, un BFF Móvil y Distribución y Socios.
- **Decisión:** se mantuvo un gateway que enruta, limita y registra, con la autenticación y la autorización dentro de la API, y una API única para todos los canales.
- **Razón:** se priorizó completar las 12 historias del sprint y mantener estable el MVP desplegado. Pasar la autenticación al gateway y crear los BFF exigía cambiar la web, Android, el backend y la infraestructura, con una estimación de 16 a 26 días-persona.
- **Consecuencias:** las limitaciones descritas arriba. La seguridad no se pierde, porque la API valida cada solicitud, pero queda en una sola capa.

### Evolución prevista

- **Autorizador JWT en el gateway.** Requiere agregar `iss`, `aud` y `kid` a los tokens y publicar un documento OIDC y un JWKS. El gateway rechazaría las solicitudes sin un token válido antes de llegar a la API.
- **Rutas por canal** (`/api/v1/web` y `/api/v1/movil`), con límites de consumo propios. Se mantendrían las rutas actuales durante la migración.
- **Los permisos por rol seguirían en la API:** el autorizador nativo no evalúa roles.

### Diagrama

```mermaid
flowchart TD
    Web["Portal Web"]
    Mobile["Aplicación Android"]
    Partners["Sistemas de Socios"]

    Gateway["API Gateway (HTTP API)<br/>Límites de consumo, registro<br/>de accesos y ruteo"]
    Link["VPC Link"]
    ALB["Balanceador interno"]
    API["API de Solventa (ECS Fargate)<br/>JWT y roles, scopes de socios,<br/>API Key y firmas de webhooks"]

    Web -->|HTTPS| Gateway
    Mobile -->|HTTPS| Gateway
    Partners -->|HTTPS / API versionada| Gateway

    Gateway --> Link --> ALB --> API

    Future["Evolución prevista:<br/>autorizador JWT y rutas por canal"]
    Gateway -.-> Future
```
