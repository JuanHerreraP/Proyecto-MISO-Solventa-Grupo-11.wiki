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

### Tácticas aplicadas

- **Reducir acoplamiento:** los servicios dependen de interfaces y no de proveedores concretos.
- **Encapsular cambios:** cada contrato externo queda aislado dentro de su adaptador.
- **Mantener interfaces estables:** el modelo interno no cambia cuando cambia un proveedor.
- **Realizar sustitución:** un adaptador puede reemplazarse por otro.
- **Normalizar información:** las respuestas externas se convierten a un formato común.
- **Utilizar simuladores:** los puertos permiten adaptadores falsos para pruebas y experimentos.

### Relación con los ASR

- **EC06 – Facilidad de modificación:** permite cambiar el proveedor de KYC o pagos sin modificar los componentes consumidores.
- **EC07 – Seguridad:** concentra la autenticación y protección de las comunicaciones externas.
- **EC12 – Disponibilidad:** permite aplicar mecanismos de degradación ante la caída de un proveedor.
- **EC14 – Facilidad de integración:** permite incorporar nuevas fuentes de Open Finance u Open Data sin afectar el motor de perfilamiento.
- **EC13 – Integración de socios:** ayuda a traducir contratos externos al modelo interno de Solventa.

### Relación con las historias de usuario

El patrón soporta especialmente:

- HU10: enriquecimiento del perfil con Open Finance y Open Data.
- HU13: procesamiento del recaudo mediante pasarela de pagos.
- HU14: firma electrónica.
- HU15: desembolso de indemnizaciones.
- HU20: recepción de eventos externos.
- HU01: verificación de identidad biométrica.

### Ventajas 

- Facilita sustituir proveedores.
- Evita cambios en los servicios del dominio.
- Permite agregar nuevas fuentes de información.
- Simplifica las pruebas mediante simuladores.
- Centraliza la transformación de formatos externos.
- Reduce el acoplamiento tecnológico.

### Limitaciones

- Requiere mantener una interfaz y un adaptador por integración.
- Agrega código de transformación.
- Puede ocultar capacidades particulares de algunos proveedores.
- Las interfaces deben diseñarse cuidadosamente para mantenerse estables.

Para controlar estos riesgos, los puertos tendrán operaciones pequeñas y orientadas a las necesidades del negocio, no a las características particulares de cada proveedor.