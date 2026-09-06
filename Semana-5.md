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
