### Problema

Solventa depende de múltiples proveedores externos:

- Open Finance.
- Open Data.
- KYC y validación de identidad.
- Pasarelas de pago.
- Firma electrónica.
- Telemetría e IoT.

Cada proveedor utiliza contratos, formatos, protocolos y mecanismos de autenticación diferentes. Si los servicios del dominio consumieran directamente estas APIs, cualquier cambio de proveedor afectaría la lógica de perfilamiento, pagos, identidad, pólizas o siniestros.

### Solución

Se utiliza el patrón **Puertos y Adaptadores** para separar los servicios del dominio de las tecnologías externas.

Los **puertos** son interfaces internas que expresan las operaciones requeridas por Solventa, sin depender de un proveedor particular.

Los **adaptadores** implementan estas interfaces y traducen entre el modelo interno de Solventa y el contrato de cada proveedor.
