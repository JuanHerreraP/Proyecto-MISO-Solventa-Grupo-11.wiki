### Problema

El usuario puede necesitar consultar su póliza o guardar una evidencia cuando no tiene conexión. Si Android dependiera siempre del backend, estas funciones quedarían bloqueadas.

### Solución

Se utiliza el patrón **Offline-First**. La aplicación consulta primero el almacenamiento local y sincroniza la información con Solventa cuando existe conexión.

### Aplicación en Solventa

La app guarda localmente:

- Pólizas necesarias para la billetera.
- Fecha de la última actualización.
- Borradores de evidencias.
- Operaciones pendientes de sincronización.
