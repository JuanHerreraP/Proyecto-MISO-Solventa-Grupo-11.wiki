### Problema

La cotización y el perfilamiento consultan proveedores externos que pueden responder lentamente o dejar de funcionar. Esto podría aumentar la latencia o bloquear el recorrido de compra.

### Solución

Se utiliza el patrón **Cache-Aside** con ElastiCache Redis.

Antes de consultar Open Finance u Open Data, el servicio busca un perfil vigente en caché. Si no existe, consulta al proveedor, procesa la respuesta y guarda el resultado con un tiempo de expiración.

### Aplicación en Solventa

Los servicios de Perfilamiento y Cotización administran la caché:

1. Consultan Redis.
2. Si existe información vigente, la utilizan.
3. Si no existe, llaman al adaptador correspondiente.
4. Guardan el resultado con un tiempo de expiración.
5. Si el proveedor falla, pueden utilizar el último perfil permitido y registrar la degradación.

### Razonamiento

El patrón reduce llamadas externas, mejora los tiempos de respuesta y permite continuar temporalmente cuando un proveedor presenta fallas.

Solo se almacenará la información necesaria y asociada a un consentimiento vigente.