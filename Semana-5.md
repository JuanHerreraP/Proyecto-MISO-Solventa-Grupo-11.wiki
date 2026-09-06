# 1. Arquitectura
Durante la Semana 5 se reutilizan los modelos, patrones y decisiones de arquitectura definidos en la Semana 4. No se realizaron cambios estructurales a la arquitectura propuesta; el avance consiste en refinar la documentación de responsabilidades, conectores, flujos de control, asignación a nodos de ejecución, manejo de información y trazabilidad con los ASR.

## 1.a Vista funcional: componentes, flujos de control y conectores

Se mantienen la vista funcional general y la vista funcional móvil definidas durante la Semana 4.

[Modelos de Arquitectura](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Modelos-de-Arquitectura)

Como refinamiento, se explicitan las responsabilidades de los conectores principales:

| Conector | Flujo de control | Responsabilidad |
|---|---|---|
| Portal Web / App Móvil / Socios → API Gateway | HTTPS | Recibir solicitudes de los canales, aplicar autenticación, control de acceso mediante scopes y limitación de tráfico. |
| API Gateway → BFF Web / BFF Móvil | Enrutamiento HTTP interno | Dirigir cada solicitud al BFF correspondiente según el canal de origen. |
| BFF Web → servicios de dominio | Llamadas síncronas | Componer la información requerida por el portal web para cotización, suscripción, pólizas y socios. |
| BFF Móvil → servicios de dominio | Llamadas síncronas | Atender autenticación, cotización, pólizas y siniestros desde Android. |
| Siniestros → Event Bus → Cobros y Pagos | Evento asíncrono | Desacoplar la detección de un evento paramétrico de la ejecución de un pago automático. |
| Servicios de dominio → Adaptadores → proveedores externos | HTTPS mediante adaptadores | Aislar Open Finance, Open Data, KYC, pagos, firma electrónica y telemetría de las reglas del negocio. |
| Almacenamiento local móvil → Sincronizador → API Gateway | Sincronización al recuperar conexión | Enviar los cambios realizados desde Android cuando vuelve la conectividad. |

**Refinamiento:** se documenta que los BFF organizan la información para cada canal, pero las reglas de negocio permanecen en los servicios de dominio. Esto evita duplicar lógica entre Web y Android.

## 1.b Vista de despliegue: asignación de componentes y conectores a nodos

Se mantiene la vista de despliegue definida durante la Semana 4.

[Modelos de Arquitectura](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Modelos-de-Arquitectura)

Como refinamiento, se explicita la asignación de componentes a cada nodo de ejecución:

| Nodo de ejecución | Componentes asignados | Responsabilidad |
|---|---|---|
| Portal Web / App Móvil Nativa | Interfaz web, almacenamiento local offline y biometría local | Proveer la interacción con el usuario y conservar información móvil temporalmente cuando no hay conexión. |
| API Gateway | Autenticación OAuth 2.0, rate limiting y ruteo | Centralizar el acceso externo a Solventa. |
| Application Load Balancer | Distribución de solicitudes | Distribuir el tráfico recibido entre las tareas disponibles en ECS Fargate. |
| AWS ECS Fargate | BFF Web, BFF Móvil, Identidad, Perfilamiento, Cotización, Suscripción, Pólizas, Pagos, Siniestros y Socios | Ejecutar los componentes de negocio con capacidad de escalamiento horizontal. |
| Amazon SNS y Amazon SQS | Eventos de negocio, pagos automáticos y telemetría | Transportar eventos asíncronos entre Siniestros y Pagos. |
| Aurora PostgreSQL Multi-AZ | Información transaccional del negocio | Mantener la fuente principal y persistente de datos de Solventa. |
| ElastiCache Redis | Caché e idempotencia | Reducir consultas repetidas y prevenir el procesamiento duplicado de eventos. |
| AWS Lambda | Adaptadores de Open Finance, Open Data, KYC, pagos y firma electrónica | Traducir las solicitudes internas al contrato de cada proveedor externo. |
| Zona de disponibilidad secundaria | Réplica en caliente | Mantener continuidad del servicio ante una falla en la zona principal. |

**Refinamiento:** se aclara que los conectores externos ingresan por API Gateway y Load Balancer, mientras que SNS/SQS se usa exclusivamente para flujos asíncronos. Esto diferencia las comunicaciones síncronas de las orientadas a eventos.
