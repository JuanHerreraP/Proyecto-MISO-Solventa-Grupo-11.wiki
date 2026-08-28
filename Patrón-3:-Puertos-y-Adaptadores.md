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

Se utiliza el patrón **Puertos y Adaptadores** para separar los servicios del dominio de las tecnologías externas. Los **puertos** son interfaces internas que expresan las operaciones requeridas por Solventa, sin depender de un proveedor particular. Los **adaptadores** implementan estas interfaces y traducen entre el modelo interno de Solventa y el contrato de cada proveedor.

### Aplicación en Solventa

El servicio de Perfilamiento solicita información financiera mediante un puerto interno. El adaptador de Open Finance convierte la solicitud al formato del proveedor y transforma su respuesta al modelo común de Solventa.

De manera similar:

- Identidad utiliza el adaptador KYC.
- Pagos utiliza el adaptador de la pasarela.
- Pólizas utiliza el adaptador de firma electrónica.
- Siniestros utiliza el adaptador de telemetría.
- Perfilamiento utiliza adaptadores de Open Finance y Open Data.

Los servicios del dominio no conocen las URLs, SDK, credenciales o formatos específicos de los proveedores.

### Razonamiento

El patrón fue seleccionado porque una parte importante de Solventa depende de servicios que se encuentran fuera de su control.

Aislarlos detrás de interfaces estables permite sustituir proveedores, incorporar nuevas fuentes de datos y utilizar simuladores durante las pruebas sin modificar los servicios consumidores.

También reduce el riesgo de que cambios regulatorios o tecnológicos se propaguen por toda la aplicación.
