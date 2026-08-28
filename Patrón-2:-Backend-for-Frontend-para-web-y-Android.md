### Problema

El portal web y la aplicación Android consumen las mismas capacidades de negocio, pero tienen necesidades diferentes.

El portal web ofrece procesos completos para clientes, asesores y operaciones. Android necesita respuestas optimizadas para dispositivos móviles y funciones como biometría, cámara, geolocalización y modo offline.

Utilizar exactamente los mismos endpoints para ambos canales podría producir respuestas demasiado grandes, múltiples llamadas y acoplamiento entre las interfaces.

### Solución

Se utiliza el patrón **Backend for Frontend**, creando una fachada especializada para cada canal:

- **BFF Web:** atiende las operaciones del portal web.
- **BFF Móvil:** atiende las operaciones de Android.

Los BFF reciben las solicitudes, consultan los servicios del dominio y adaptan las respuestas a las necesidades del canal.

No contienen reglas del negocio asegurador. Las reglas de cotización, perfilamiento, suscripción, pólizas, pagos y siniestros permanecen en los servicios compartidos.