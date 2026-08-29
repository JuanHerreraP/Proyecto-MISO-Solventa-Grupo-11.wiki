### Problema

Solventa debe procesar eventos masivos, como siniestros paramétricos, sin bloquear la aplicación ni perder mensajes. Además, un mensaje repetido no debe generar pagos duplicados.

### Solución

Se utilizan **SNS y SQS** para publicar, almacenar y procesar eventos de forma asíncrona.

Cada evento tendrá un identificador único. Antes de realizar un pago, el consumidor verifica si ese identificador ya fue procesado. Si está repetido, no ejecuta nuevamente la operación.

### Aplicación en Solventa

El servicio de Siniestros publica el evento paramétrico en SNS. SNS lo envía a la cola SQS de pagos y el servicio de Cobros y Pagos lo procesa cuando tenga capacidad.

Los mensajes fallidos se reintentan y, después del límite definido, se envían a una cola de mensajes fallidos o DLQ.