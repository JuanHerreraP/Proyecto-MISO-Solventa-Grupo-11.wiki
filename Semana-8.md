# 1. Arquitectura
La arquitectura de Solventa soporta los canales web y móvil mediante un núcleo de servicios de negocio, APIs, adaptadores y proveedores externos. Su diseño contempla la seguridad, disponibilidad, escalabilidad y continuidad operativa del sistema.

La solución combina comunicación síncrona para las operaciones que requieren respuesta inmediata con mensajería asíncrona para procesar eventos y solicitudes de alta demanda. Además, incorpora mecanismos de disponibilidad, caché, persistencia y adaptación a servicios externos para soportar una operación robusta y escalable.

## 1.a Vistas de Arquitectura
Las [vistas de arquitectura](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Modelos-de-Arquitectura) presentan la solución desde diferentes perspectivas complementarias. En conjunto, muestran cómo se organiza el sistema, dónde se ejecutan sus componentes y cómo se gestionan los datos y flujos principales de Solventa.

* **La vista funcional general y la vista funcional móvil** incluyen los componentes principales de Solventa, sus responsabilidades, los conectores entre canales, BFF, servicios de dominio, adaptadores y proveedores externos, así como los flujos de control síncronos y asíncronos.

* **La vista de despliegue** incluye la asignación de componentes y conectores a sus nodos de ejecución: canales, API Gateway, Application Load Balancer, ECS Fargate, SNS/SQS, Aurora PostgreSQL, ElastiCache Redis, AWS Lambda y zonas de disponibilidad.

* **La vista de información** incluye los modelos de datos, relaciones, estructuras y flujos principales entre clientes, consentimientos, perfiles de riesgo, cotizaciones, suscripciones, pólizas, pagos, siniestros, evidencias e indemnizaciones. 
La estrategia de réplica está representada en la arquitectura mediante Aurora PostgreSQL Multi-AZ, mientras que Redis se utiliza como almacenamiento temporal para caché e idempotencia.

## 1.b Patrones de Arquitectura

Los patrones de diseño definen las soluciones estructurales utilizadas en Solventa para organizar sus componentes y responder a los ASR del proyecto. En conjunto, contribuyen a la seguridad, modificabilidad, disponibilidad, integridad, latencia y escalabilidad de la arquitectura.

- [Patrón 1: API Gateway para centralizar el acceso](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-1:-API-Gateway-para-centralizar-el-acceso)
- [Patrón 2: Backend for Frontend para web y Android](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-2:-Backend-for-Frontend-para-web-y-Android)
- [Patrón 3: Puertos y Adaptadores](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-3:-Puertos-y-Adaptadores)
- [Patrón 4: Offline-First con sincronización](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patr%C3%B3n-4:-Offline%E2%80%90First-con-sincronizaci%C3%B3n)
- [Patrón 5: Mensajería asíncrona con consumidor idempotente](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-5:-Mensajería-asíncrona-con-consumidor-idempotente)
- [Patrón 6: Cache-Aside](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patr%C3%B3n-6:-Cache%E2%80%90Aside)
- [Patrón 7: Redundancia Multi-AZ y Autoescalado](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patr%C3%B3n-7:-Redundancia-Multi%E2%80%90AZ-y-Autoescalado)

## 1.c Experimentos de Arquitectura

Los experimentos de arquitectura se diseñaron para validar las principales decisiones técnicas de Solventa mediante evidencia observable. En conjunto, evalúan el comportamiento del caché, la capacidad de respuesta ante picos de carga y la facilidad de integración con proveedores externos mediante el patrón de Puertos y Adaptadores.

* [Resultados Experimento 1 - Latencia del perfilamiento mediante Cache-Aside](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Resultados-Experimento-1-%E2%80%90-Latencia-del-perfilamiento-mediante-Cache%E2%80%90Aside)
* [Resultados Experimento 2 - Escalabilidad del servicio de cotización](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Resultados-Experimento-2-%E2%80%90-Escalabilidad-del-servicio-de-cotizaci%C3%B3n)
* [Resultados Experimento 3 - Facilidad de modificación mediante Puertos y Adaptadores](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Resultados-Experimento-3-%E2%80%90-Facilidad-de-modificación-mediante-Puertos-y-Adaptadores)

# 2. Historias de Usuario - Sprint 1

El Sprint 1 del Proyecto Final tiene las historias de usuario y actividades de arquitectura priorizadas para iniciar el desarrollo de Solventa. Estas incluyen funcionalidades de onboarding, autenticación, perfilamiento de riesgo, incorporación de socios y los ASR asociados.

Las historias están detalladas, estimadas y organizadas en el [tablero de Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog?jql=labels%20IN%20%28ASR%2C%20Seleccionado%29) del proyecto.

# 3. Mockup Final Web/Móvil
Esta sección presenta la versión final de los prototipos web y móvil de Solventa, junto con la documentación técnica y la guía de usuario que explican su estructura, funcionamiento y navegación.

## 3.a Prototipo Final
- **Style Tile – UX/UI:** define la identidad visual de Solventa, incluyendo colores, tipografías, iconografía, botones, campos y otros elementos reutilizables de la interfaz.  
  [Style Tile – UX/UI](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Style-Tile-%E2%80%90-UX-UI)

- **Mockup web:** presenta el prototipo final para el canal web, con sus pantallas, navegación y flujos principales para clientes y socios.  
  [Mockup Web en Figma](https://www.figma.com/design/WfWpJkBrdidUfZjplclpfj/Solventa-Mockups-Web?node-id=0-1&t=fRkdMYH4BLlraAoU-1)

- **Mockup móvil:** presenta el prototipo final de la aplicación Android, incluyendo la navegación móvil y los flujos principales para los clientes.  
  [Mockup Móvil en Figma](https://www.figma.com/design/ibu2T0pX4DMuA0j0jCf7hS/Solventa-Mockups-Mobile?node-id=0-1&t=BaJqFBDEWeYFXrC4-1)

## 3.b Documentación Técnica

La [documentación técnica](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Documentación-Técnica) tiene cómo están organizados los prototipos web y móvil de Solventa, qué elementos comparten y cómo se estructuran sus pantallas y flujos de navegación.

## 3.c Guía de Usuario

La [guía de usuario](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Guía-de-Usuario) explica de forma clara cómo navegar y utilizar las principales funcionalidades de los prototipos web y móvil de Solventa.

# 4. Estrategia de pruebas 

La [estrategia pruebas](https://uniandes-my.sharepoint.com/:b:/g/personal/f_parrav_uniandes_edu_co/IQDIvkKzJb-WSbHKIotKOaBMASUZ3S9qYnZHLK9lCSleQwY?e=qFZmt3) define cómo se validará la calidad de Solventa, incluyendo el alcance, los tipos de prueba y los componentes a evaluar.

# 5. Lecciones Aprendidas

A continuación presentamos tres aprendizajes del proyecto relacionados con la escalabilidad, los experimentos de arquitectura y la coordinación del equipo.

- [PDF de lecciones aprendidas](https://uniandes-my.sharepoint.com/:b:/g/personal/f_parrav_uniandes_edu_co/IQBYnWe6cofCQKWzyK83hCIaAa4TLcxcmia51buVI71YPA8?e=NjFpo3)
- [Video de sustentación](https://uniandes-my.sharepoint.com/:v:/g/personal/f_parrav_uniandes_edu_co/IQCQyCP7k8iiQomHJGVs9Y2XARa-4tv1Y5LsuUv-KQ0stdE?e=ZbEZjC)

# 6. Plan de Trabajo y Tablero
* [Plan de Trabajo](https://github.com/users/JuanHerreraP/projects/2)
* [Tablero](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog?epics=visible&jql=type%20%3D%20Story%20AND%20labels%20%3D%20Seleccionado)

# 7. Showcase

- [Video Semana 4](https://voicethread.com/myvoice/thread/34186424/195344130)
- [Video Semana 5](https://voicethread.com/myvoice/thread/34225634/195603264)
- [Video Semana 6](https://voicethread.com/myvoice/thread/34255166/195822649)
- [Video Semana 7](https://voicethread.com/myvoice/thread/34405086/196392793)
- [Video Semana 8](https://voicethread.com/myvoice/thread/34445874/196657942)