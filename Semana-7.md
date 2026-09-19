# 1. Versión final del prototipo
## 1.a Versión web
* [Figma - Mockup Web](https://www.figma.com/design/WfWpJkBrdidUfZjplclpfj/Solventa-Mockups-Web?node-id=0-1&t=fRkdMYH4BLlraAoU-1)

## 1.b Versión móvil
* [Figma - Mockup Web](https://www.figma.com/design/ibu2T0pX4DMuA0j0jCf7hS/Solventa-Mockups-Mobile?node-id=0-1&t=BaJqFBDEWeYFXrC4-1)

# 2. Resultados finales de experimentación
## 2.a Evidencias de la experimentación
* [Resultados Experimento 1 - Latencia del perfilamiento mediante Cache-Aside](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Resultados-Experimento-1-%E2%80%90-Latencia-del-perfilamiento-mediante-Cache%E2%80%90Aside)
* [Resultados Experimento 3 - Facilidad de modificación mediante Puertos y Adaptadores](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Resultados-Experimento-3-%E2%80%90-Facilidad-de-modificación-mediante-Puertos-y-Adaptadores)

## 2.b Análisis de resultados

# 3. Documento de arquitectura ajustado
La arquitectura definida durante la Semana 5 se mantiene vigente para la Semana 6. Esto corresponde a que los experimentos realizados cumplieron con las hipótesis esperadas reforzando así nuestras decisiones arquitectónicas de semanas anteriores.

A pesar de que no se realizaron cambios adicionales a la arquitectura. Las decisiones documentadas permanecen abiertas a refinamiento posterior, especialmente a partir de los resultados del experimento de arquitectura restante y de la implementación.

## 3.a Vista funcional

La vista funcional general y la vista funcional móvil incluyen los componentes principales de Solventa, sus responsabilidades, los conectores entre canales, BFF, servicios de dominio, adaptadores y proveedores externos, así como los flujos de control síncronos y asíncronos.

[Modelos de Arquitectura](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Modelos-de-Arquitectura)

## 3.b Vista de despliegue

La vista de despliegue incluye la asignación de componentes y conectores a sus nodos de ejecución: canales, API Gateway, Application Load Balancer, ECS Fargate, SNS/SQS, Aurora PostgreSQL, ElastiCache Redis, AWS Lambda y zonas de disponibilidad.

[Modelos de Arquitectura](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Modelos-de-Arquitectura)

## 3.c Vista de información

La vista de información incluye los modelos de datos, relaciones, estructuras y flujos principales entre clientes, consentimientos, perfiles de riesgo, cotizaciones, suscripciones, pólizas, pagos, siniestros, evidencias e indemnizaciones.

La estrategia de réplica está representada en la arquitectura mediante Aurora PostgreSQL Multi-AZ, mientras que Redis se utiliza como almacenamiento temporal para caché e idempotencia.

[Modelos de Arquitectura](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Modelos-de-Arquitectura)

## 3.d Patrones de diseño detallado

Se mantienen los patrones detallados de la Semana 4 y su relación con los ASR del proyecto. Estos patrones continúan siendo pertinentes para las decisiones de seguridad, modificabilidad, disponibilidad, integridad, latencia y escalabilidad de Solventa.

- [Patrón 1: API Gateway para centralizar el acceso](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-1:-API-Gateway-para-centralizar-el-acceso)
- [Patrón 2: Backend for Frontend para web y Android](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-2:-Backend-for-Frontend-para-web-y-Android)
- [Patrón 3: Puertos y Adaptadores](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-3:-Puertos-y-Adaptadores)
- [Patrón 4: Offline-First con sincronización](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patr%C3%B3n-4:-Offline%E2%80%90First-con-sincronizaci%C3%B3n)
- [Patrón 5: Mensajería asíncrona con consumidor idempotente](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-5:-Mensajería-asíncrona-con-consumidor-idempotente)
- [Patrón 6: Cache-Aside](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patr%C3%B3n-6:-Cache%E2%80%90Aside)
- [Patrón 7: Redundancia Multi-AZ y Autoescalado](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patr%C3%B3n-7:-Redundancia-Multi%E2%80%90AZ-y-Autoescalado)

Los modelos y patrones se conservarán bajo revisión durante las siguientes iteraciones, según la evidencia obtenida de los experimentos y del desarrollo del proyecto.


# 4. Versión inicial del plan de trabajo
## 4.a Versión inicial del plan de trabajo para los sprints 1, 2 y 3
## 4.b Versión inicial del detalle de historias de usuario

# 5. Plan de Trabajo y Tablero
* [Plan de Trabajo](https://github.com/users/JuanHerreraP/projects/2)
* [Tablero](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog?epics=visible&jql=type%20%3D%20Story%20AND%20labels%20%3D%20Seleccionado)

# 6. Showcase
- [Video Semana 4](https://voicethread.com/myvoice/thread/34186424/195344130)
- [Video Semana 5](https://voicethread.com/myvoice/thread/34225634/195603264)
- [Video Semana 6](https://voicethread.com/myvoice/thread/34255166/195822649)
