### Problema

La cotización y el perfilamiento consultan proveedores externos que pueden responder lentamente o dejar de funcionar. Esto podría aumentar la latencia o bloquear el recorrido de compra.

### Solución

Se utiliza el patrón **Cache-Aside** con ElastiCache Redis.

Antes de consultar Open Finance u Open Data, el servicio busca un perfil vigente en caché. Si no existe, consulta al proveedor, procesa la respuesta y guarda el resultado con un tiempo de expiración.