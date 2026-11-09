<html><head></head><body><h1><span>Semana 13 — Sprint 3, semana 1 (avance parcial)</span></h1><p><span>Sprint 3 del Proyecto Final 2: del 2 al 22 de noviembre de 2026 (en Jira, </span><em><span>BPM Sprint 3</span></em><span>, iniciado el 2 de noviembre). Esta página es el corte al domingo 8 de noviembre, primera de las tres semanas del sprint.</span></p><p><strong><span>Objetivo del sprint:</span></strong><span> un cliente puede gestionar el ciclo de vida completo de su póliza (pagos, renovación, endosos, cancelación e historial), reportar siniestros con evidencia desde el móvil y recibir su indemnización, con acceso offline, notificaciones y asistencia en sitio.</span></p><p><span>El compromiso del sprint es de 12 historias de usuario, 62 puntos de historia y 37 puntos de valor de negocio, más los escenarios de calidad EC04, EC10 y EC11.</span></p><p><span>Al 8 de noviembre:</span></p><ul><li><p><strong><span>En Jira</span></strong><span> hay 4 historias en </span><em><span>Listo</span></em><span> (HU16, HU08, HU15 y HU09, 23 puntos). HU22 está </span><em><span>En curso</span></em><span> (Jira, desde el 8 de noviembre). Las 7 restantes y los 3 escenarios de calidad siguen en </span><em><span>Por hacer</span></em><span>.</span></p></li><li><p><strong><span>En </span></strong><code><strong><span>main</span></strong></code><span> están integradas HU16 (#102), HU08 (#104), HU09 (#105, #107 y #108) y HU15 (#106). El backend de HU22 (#110, cancelación y renovación de pólizas) también se integró el 8 de noviembre; su parte Android sigue pendiente, por eso la historia aún no está en </span><em><span>Listo</span></em><span>.</span></p></li><li><p><span>El sprint va en 23 de 62 puntos frente a 18,6 de la línea ideal, por lo que se encuentra 4,4 puntos por encima del avance esperado para el cierre de la primera semana.</span></p></li></ul><div><hr></div><h2><span>Burndown Chart</span></h2><p><span>El sprint inició con 62 puntos pendientes.</span></p><p><span>La primera línea es el avance ideal, la segunda el avance según Jira (solo historias en </span><em><span>Listo</span></em><span>) y la tercera los puntos cuyo código ya está integrado en </span><code><span>main</span></code><span>. La línea ideal baja 3,1 puntos por día y llega a 0 el 22 de noviembre.</span></p><pre><code><span>xychart-beta
    title "Sprint 3 — Burndown (puntos restantes) al 8 nov"
    x-axis <span>["2 nov", "3 nov", "4 nov", "5 nov", "6 nov", "7 nov", "8 nov"]</span>
    y-axis "Puntos restantes" 0 --&gt; 65
    line <span>[62, 58.9, 55.8, 52.7, 49.6, 46.5, 43.4]</span>
    line <span>[62, 62, 62, 62, 62, 49, 39]</span>
    line <span>[62, 62, 62, 62, 62, 49, 39]</span></span></code></pre>
Día | Ideal | Jira (Listo) | Integrado en main | Evento principal
-- | -- | -- | -- | --
2 nov | 62 | 62 | 62 | Inicio del Sprint 3 en Jira
3 nov | 58,9 | 62 | 62 | Cierre del Sprint 2 en Jira; EC03 pasa a Listo
4 nov | 55,8 | 62 | 62 | PR #102 de HU16 (endosos) abierto; despliegue manual en AWS (AWS Infra #4)
5 nov | 52,7 | 62 | 62 | Sin integraciones
6 nov | 49,6 | 62 | 62 | Infraestructura de secretos y URL pública integrada (#103); despliegue en AWS (AWS Infra #5)
7 nov | 46,5 | 49 | 49 | HU16 (#102) y HU08 (#104) integradas en main y en Listo el mismo día (13 puntos); PR #106 de HU15 abierto y HU15 pasa a En revisión
8 nov | 43,4 | 39 | 39 | HU09 queda integrada con backend (#105) y Android (#107 y #108); HU15 se integra mediante #106. HU22 mantiene su backend integrado (#110) y continúa En curso por la parte Android pendiente

<p><span>Las 5 ejecuciones desde la #77 terminaron en verde. Los PR #106, #107 y #108 quedaron posteriormente integrados con sus comprobaciones de GitHub en verde.</span></p><p><span>El workflow manual </span><code><span>AWS Infra</span></code><span> se ejecutó dos veces, el 4 de noviembre (#4) y el 6 de noviembre (#5), las dos con éxito.</span></p><h3><span>Documentación técnica agregada</span></h3><ul><li><p><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/endosos.md"><code><span>docs/endosos.md</span></code></a><span> (HU16).</span></p></li><li><p><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu16/README.md"><code><span>docs/evidencias/hu16/README.md</span></code></a><span> (prueba manual de HU16).</span></p></li><li><p><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/desembolsos.md"><code><span>docs/desembolsos.md</span></code></a><span> (HU15).</span></p></li><li><p><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu15/README.md"><code><span>docs/evidencias/hu15/README.md</span></code></a><span> (prueba manual de HU15).</span></p></li><li><p><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/ciclo-vida-poliza.md"><code><span>docs/ciclo-vida-poliza.md</span></code></a><span> (HU22: renovación y cancelación de pólizas).</span></p></li><li><p><span>Actualización de </span><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/recaudo-pagos.md"><code><span>docs/recaudo-pagos.md</span></code></a><span>.</span></p></li><li><p><span>Actualización de </span><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/DESPLIEGUE.md"><code><span>infra/aws/DESPLIEGUE.md</span></code></a><span> y </span><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/README.md"><code><span>infra/aws/README.md</span></code></a><span> con los secretos y la URL pública.</span></p></li></ul><h2><span>Tablero del proyecto</span></h2><p><a href="https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3"><span>Tablero del Sprint 3 en Jira</span></a></p><h2><span>Video de la semana</span></h2><p><a><span>Video VoiceThread</span></a></p><ul><li><p><br></p><h3><a href="https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog"><span>Sprint 3 Backlog</span></a></h3></li><li><p><br></p><h3><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Pr%C3%A1cticas-CI-CD"><span>Prácticas CI/CD</span></a></h3></li><li><p><br></p><h3><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Revisi%C3%B3n-autom%C3%A1tica-de-c%C3%B3digo"><span>Revisión automática de código</span></a></h3></li><li><p><br></p><h3><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas"><span>Estrategia de pruebas</span></a></h3></li></ul></body></html># Semana 13 — Sprint 3, semana 1 (avance parcial)

Sprint 3 del Proyecto Final 2: del 2 al 22 de noviembre de 2026 (en Jira, *BPM Sprint 3*, iniciado el 2 de noviembre). Esta página es el corte al domingo 8 de noviembre, primera de las tres semanas del sprint.

**Objetivo del sprint:** un cliente puede gestionar el ciclo de vida completo de su póliza (pagos, renovación, endosos, cancelación e historial), reportar siniestros con evidencia desde el móvil y recibir su indemnización, con acceso offline, notificaciones y asistencia en sitio.

El compromiso del sprint es de 12 historias de usuario, 62 puntos de historia y 37 puntos de valor de negocio, más los escenarios de calidad EC04, EC10 y EC11.

Al 8 de noviembre:

- **En Jira** hay 4 historias en *Listo* (HU16, HU08, HU15 y HU09, 23 puntos). HU22 está *En curso* (Jira, desde el 8 de noviembre). Las 7 restantes y los 3 escenarios de calidad siguen en *Por hacer*.
- **En `main`** están integradas HU16 (#102), HU08 (#104), HU09 (#105, #107 y #108) y HU15 (#106). El backend de HU22 (#110, cancelación y renovación de pólizas) también se integró el 8 de noviembre; su parte Android sigue pendiente, por eso la historia aún no está en *Listo*.
- El sprint va en 23 de 62 puntos frente a 18,6 de la línea ideal, por lo que se encuentra 4,4 puntos por encima del avance esperado para el cierre de la primera semana.

* * *

## Burndown Chart

El sprint inició con 62 puntos pendientes.

La primera línea es el avance ideal, la segunda el avance según Jira (solo historias en *Listo*) y la tercera los puntos cuyo código ya está integrado en `main`. La línea ideal baja 3,1 puntos por día y llega a 0 el 22 de noviembre.

```mermaid
xychart-beta
    title "Sprint 3 — Burndown (puntos restantes) al 8 nov"
    x-axis ["2 nov", "3 nov", "4 nov", "5 nov", "6 nov", "7 nov", "8 nov"]
    y-axis "Puntos restantes" 0 --> 65
    line [62, 58.9, 55.8, 52.7, 49.6, 46.5, 43.4]
    line [62, 62, 62, 62, 62, 49, 39]
    line [62, 62, 62, 62, 62, 49, 39]
```

| Día | Ideal | Jira (Listo) | Integrado en `main` | Evento principal |
|-----|------:|-------------:|--------------------:|------------------|
| 2 nov | 62 | 62 | 62 | Inicio del Sprint 3 en Jira |
| 3 nov | 58,9 | 62 | 62 | Cierre del Sprint 2 en Jira; EC03 pasa a *Listo* |
| 4 nov | 55,8 | 62 | 62 | PR #102 de HU16 (endosos) abierto; despliegue manual en AWS (`AWS Infra` #4) |
| 5 nov | 52,7 | 62 | 62 | Sin integraciones |
| 6 nov | 49,6 | 62 | 62 | Infraestructura de secretos y URL pública integrada (#103); despliegue en AWS (`AWS Infra` #5) |
| 7 nov | 46,5 | 49 | 49 | HU16 (#102) y HU08 (#104) integradas en `main` y en *Listo* el mismo día (13 puntos); PR #106 de HU15 abierto y HU15 pasa a *En revisión* |
| 8 nov | 43,4 | 39 | 39 | HU09 queda integrada con backend (#105) y Android (#107 y #108); HU15 se integra mediante #106. HU22 mantiene su backend integrado (#110) y continúa *En curso* por la parte Android pendiente |

Jira y el código integrado alcanzan 23 puntos completados al cierre de la semana. Con 39 puntos restantes frente a los 43,4 de la línea ideal, el sprint termina la primera semana 4,4 puntos por delante del avance esperado.

* * *

## Velocity Chart

```mermaid
xychart-beta
    title "Sprint 3 — Velocidad semana 1 (puntos)"
    x-axis ["Planeado (ideal)", "Listo en Jira", "Integrado en main"]
    y-axis "Puntos" 0 --> 25
    bar [18.6, 23, 23]
```

| Periodo | Puntos planeados | Listo en Jira | Integrado en `main` |
|---------|-----------------:|--------------:|--------------------:|
| Sprint 1 (5–18 oct) | 39 | 39 | 39 |
| Sprint 2 (19 oct–1 nov) | 39 | 39 | 39 |
| Sprint 3, semana 1 (2–8 nov) | 18,6 | 23 | 23 |
| **Sprint 3 al 8 nov** | **62** | **23 (37 %)** | **23 (37 %)** |

La velocidad de los sprints anteriores fue de 19,5 puntos por semana. En la primera semana del Sprint 3 se completaron 23 puntos, superando en 4,4 puntos el avance ideal de 18,6 puntos. Quedan 39 puntos por completar durante las dos semanas restantes.

* * *

## Value Chart

```mermaid
xychart-beta
    title "Sprint 3 — Valor de negocio acumulado al 8 nov"
    x-axis ["2 nov", "3 nov", "4 nov", "5 nov", "6 nov", "7 nov", "8 nov"]
    y-axis "Valor acumulado" 0 --> 37
    line [0, 1.85, 3.7, 5.55, 7.4, 9.25, 11.1]
    line [0, 0, 0, 0, 0, 5, 13]
    line [0, 0, 0, 0, 0, 5, 13]
```

Primera línea: valor planeado (11,1 de 37 al 8 de noviembre y 37 al cierre). Segunda: valor en *Listo* en Jira. Tercera: valor integrado en `main`.

| Historia | Jira | Puntos | Valor | Estado en Jira | Estado del código |
|----------|------|-------:|------:|----------------|-------------------|
| HU16 Modificación de coberturas y endosos | BPM-68 | 5 | 2 | **Listo** (7 nov) | Integrada: #102 |
| HU08 Pólizas offline y sincronización | BPM-32 | 8 | 3 | **Listo** (7 nov) | Integrada: #104 |
| HU15 Desembolso automatizado de indemnizaciones | BPM-65 | 5 | 5 | **Listo** (8 nov) | Integrada: #106 |
| HU09 Detalle y coberturas de póliza | BPM-34 | 5 | 3 | **Listo** (8 nov) | Integrada: backend #105; Android #107 y #108 |
| HU18 Cancelación de póliza | BPM-70 | 3 | 2 | Por hacer | Sin iniciar |
| HU04 Reportar siniestro con evidencia | BPM-27 | 8 | 5 | Por hacer | Sin iniciar |
| HU21 Pagar prima de póliza | BPM-36 | 5 | 4 | Por hacer | Sin iniciar |
| HU22 Renovar o cancelar póliza | BPM-35 | 5 | 3 | En curso | Backend integrado (#110); Android pendiente |
| HU06 Prestadores cercanos y asistencia | BPM-30 | 8 | 3 | Por hacer | Sin iniciar |
| HU17 Renovación automática | BPM-69 | 3 | 3 | Por hacer | Sin iniciar |
| HU05 Notificaciones push | BPM-29 | 5 | 2 | Por hacer | Sin iniciar |
| HU25 Historial de transacciones | BPM-72 | 2 | 2 | Por hacer | Sin iniciar |
| **Total Sprint 3** | | **62** | **37** | **23 pts / 13 de valor en Listo** | **23 pts / 13 de valor integrados** |

Las cuatro historias cerradas acumulan 13 puntos de valor de negocio. Las historias de mayor valor pendientes de cerrar son HU04 (5), HU21 (4) y HU22, HU06 y HU17 (3 cada una).

* * *

## Release Burndown chart

El alcance de los Sprints 1, 2 y 3 suma 140 puntos.

```mermaid
xychart-beta
    title "Release Burndown — Sprints 1 a 3"
    x-axis ["Inicio Sprint 1", "Cierre Sprint 1", "Mitad Sprint 2", "Cierre Sprint 2", "Semana 1 Sprint 3"]
    y-axis "Puntos pendientes" 0 --> 140
    line [140, 101, 91, 62, 39]
    line [140, 101, 83, 62, 39]
```

| Momento | Pendiente según Jira | Pendiente según código integrado |
|---------|---------------------:|---------------------------------:|
| Inicio Sprint 1 (5 oct) | 140 | 140 |
| Cierre Sprint 1 (18 oct) | 101 | 101 |
| Mitad Sprint 2 (25 oct) | 91 | 83 |
| Cierre Sprint 2 (1 nov) | 62 | 62 |
| Semana 1 Sprint 3 (8 nov) | 39 | 39 |

Van 101 de 140 puntos (72 %) a dos semanas del cierre del proyecto.

* * *

## Code Coverage Chart

Medido sobre `main` en el commit `72b4727` (8 de noviembre, después de integrar #105). Esta medición se realizó antes de las integraciones posteriores de HU09 Android (#107 y #108), HU15 (#106) y el backend de HU22 (#110), por lo que los valores de cobertura de esta sección se conservan según el corte originalmente medido. El backend de HU22 aporta 117 pruebas nuevas (46 de cancelación y 71 de renovación) y sus 11 módulos nuevos tienen 96 % de cobertura (líneas y ramas), medida con sus propias pruebas.

| Componente | Pruebas | Cobertura | Cambio frente a Semana 12 |
|------------|--------:|----------:|---------------------------|
| Backend (Pytest) | 713 (0 fallos) | 93 % (líneas y ramas); 94,9 % líneas, 84,6 % ramas | +63 pruebas; +0,5 puntos en líneas y +0,8 en ramas |
| Web (Vitest) | 207 (0 fallos) | 94,85 % líneas, 82,64 % ramas | +21 pruebas; sin cambio en líneas y +0,7 en ramas |
| Android (JUnit, `testDebugUnitTest`) | 323 | No medida | +42 pruebas |

Cobertura de los módulos del backend que cambiaron en la semana (líneas y ramas):

| Módulo | Cobertura |
|--------|----------:|
| `polizas` (HU16 endosos, HU09 exclusiones) | 96,8 % |
| `firmas` (ajustes al contrato) | 94,5 % |
| `api/endosos.py` (HU16) | 90,0 % |

En conjunto, los 15 archivos del backend que cambiaron en la semana tienen 94,3 % de cobertura. El módulo con menor cobertura sigue siendo `infraestructura` (65,4 %, conexión a la base). De las 63 pruebas nuevas del backend, 52 son de endosos (HU16).

Cobertura de ramas de las páginas web señaladas en la retrospectiva del Sprint 2:

| Página | Líneas | Ramas |
|--------|-------:|------:|
| `ModificarPolizaPage` (HU16, nueva) | 94,0 % | 88,5 % |
| `PolizasPage` | 92,2 % | 75,6 % |
| `FirmaPage` | 87,6 % | 73,4 % |
| `PagosPage` | 95,0 % | 64,3 % |

* * *

## Escenarios de calidad del sprint

| EC | Jira | Historia relacionada | Estado |
|----|------|----------------------|--------|
| EC04 Procesamiento de eventos paramétricos masivos | BPM-51 | HU15 (desembolso paramétrico) | Por hacer, sin responsable |
| EC10 Integridad y trazabilidad de pólizas y evidencias de siniestros | BPM-84 | HU04 | Por hacer, sin responsable |
| EC11 Conmutación automática ante falla de una zona | BPM-85 | Infraestructura AWS | Por hacer, sin responsable |

EC03, que quedó *Por hacer* en la página de la Semana 12, pasó a *Listo* el 3 de noviembre, antes de que el Sprint 2 se cerrara en Jira.

* * *

## Resumen de avance al 8 de noviembre

| Indicador | Comprometido | Ideal al 8 nov | Listo en Jira | Integrado en `main` |
|-----------|-------------:|---------------:|--------------:|--------------------:|
| Historias de usuario | 12 | – | 4 | 4 |
| Puntos de historia | 62 | 18,6 (30 %) | 23 (37 %) | 23 (37 %) |
| Valor de negocio | 37 | 11,1 (30 %) | 13 (35 %) | 13 (35 %) |
| Escenarios de calidad | 3 | – | 0 | 0 |

* * *

## Seguimiento a la retrospectiva del Sprint 2

| Compromiso | Avance al 8 de noviembre |
|------------|--------------------------|
| 1. Activar la protección de `main`: al menos una aprobación de otro integrante y el CI en verde. Nadie fusiona su propio PR. | **No cumplido.** Se mantienen fusiones realizadas por el propio autor (#102, #103, #105 y #110). Además, #107 no registra una aprobación formal. |
| 2. Rotar los revisores. | **Parcial.** Aprobaron Fernando Parra (#102), Harold Virgüez (#104 y #105) y Juan Esteban Herrera (#106 y #108). #107 no registra aprobación formal. |
| 3. Terminar la última historia dos días antes del cierre y pasar cada historia a *Listo* al fusionar su PR. | **Cumplido en lo que va.** HU16, HU08, HU15 y HU09 están integradas y en *Listo*. La primera parte se mide al cierre. |
| 4. Asignar responsable a cada escenario de calidad desde la planeación y cerrarlo con evidencia en Jira. | **No cumplido.** EC04, EC10 y EC11 siguen sin responsable. |
| 5. Recuperar la cobertura de ramas de la web a 85 % o más. | **En progreso.** Subió de 81,9 % a 82,64 %. `PagosPage` (64,3 %), `FirmaPage` (73,4 %) y `PolizasPage` (75,6 %) siguen por debajo de 85 %. |

* * *

## Observaciones de la semana 1

| Qué funcionó | Qué mejorar | Acciones para la semana 2 |
|--------------|-------------|---------------------------|
| **Historias completas.** HU16, HU08, HU15 y HU09 quedaron integradas durante la primera semana. HU15 incorporó el desembolso automatizado e idempotente de indemnizaciones (#106), y HU09 completó el detalle de póliza con backend (#105) y Android (#107 y #108).<br><br>**Jira al día con el código.** Las historias completadas pasaron a *Listo* al integrarse.<br><br>**Más pruebas.** +63 en backend, +21 en web y +42 en Android según el último corte de cobertura realizado.<br><br>**HU22 con el backend integrado.** Cancelación y renovación de pólizas en `main` (#110), con 117 pruebas nuevas y documentación en `docs/ciclo-vida-poliza.md`; falta la parte Android. | **Protección de `main`.** Continúan existiendo fusiones realizadas por el propio autor y #107 no registra aprobación formal.<br><br>**Carga concentrada.** Solo 3 integrantes tienen historias. Juan Esteban Herrera trabajó en infraestructura y asumió HU22; Ana María Solano no tiene ítems del sprint.<br><br>**Alcance sin dueño.** 6 historias (31 puntos) y los 3 escenarios de calidad no tienen responsable a dos semanas del cierre.<br><br>**HU20 (BPM-62) reabierta.** Está *En curso* pero solo pertenece al Sprint 2, que ya se cerró. | 1. Activar la protección de `main` en GitHub.<br>2. Asignar HU04, HU21, HU06, HU17, HU05 y HU25 entre los cuatro integrantes, empezando por Juan Esteban Herrera y Ana María Solano (HU22 ya la tiene Juan Esteban Herrera).<br>3. Asignar EC04, EC10 y EC11 y definir la evidencia de cada uno.<br>4. Decidir si HU20 entra al Sprint 3 o se vuelve a cerrar.<br>5. Subir la cobertura de ramas de `PagosPage`, la más baja de la web.<br>6. Terminar la parte Android de HU22 (pantallas de renovar y cancelar póliza) y pasarla a *Listo*. |

* * *

## Estrategias DevOps

### Sprint Backlog y asignación por integrante

[[Sprint 3 Backlog en Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)

| Historia | Jira | Responsable | Puntos | Estado al 8 nov |
|----------|------|-------------|-------:|-----------------|
| HU16 Modificación de coberturas y endosos | BPM-68 | Harold Virgüez | 5 | Listo (7 nov) |
| HU08 Pólizas offline y sincronización | BPM-32 | Fernando Parra | 8 | Listo (7 nov) |
| HU15 Desembolso automatizado de indemnizaciones | BPM-65 | Harold Virgüez | 5 | Listo (8 nov) |
| HU09 Detalle y coberturas de póliza | BPM-34 | Fernando Parra | 5 | Listo (8 nov) |
| HU18 Cancelación de póliza | BPM-70 | Fernando Parra | 3 | Por hacer |
| HU04 Reportar siniestro con evidencia | BPM-27 | Sin asignar | 8 | Por hacer |
| HU06 Prestadores cercanos y asistencia | BPM-30 | Sin asignar | 8 | Por hacer |
| HU21 Pagar prima de póliza | BPM-36 | Sin asignar | 5 | Por hacer |
| HU22 Renovar o cancelar póliza | BPM-35 | Juan Esteban Herrera | 5 | En curso (backend integrado en #110) |
| HU05 Notificaciones push | BPM-29 | Sin asignar | 5 | Por hacer |
| HU17 Renovación automática | BPM-69 | Sin asignar | 3 | Por hacer |
| HU25 Historial de transacciones | BPM-72 | Sin asignar | 2 | Por hacer |

### Pull requests e integración

Las fechas corresponden a la hora de Colombia.

| PR | Integrante | Trabajo realizado | Aprobación | Fusionado por | Resultado |
|----|-----------|-------------------|------------|---------------|-----------|
| [[#102](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/102)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/102) | Harold Virgüez | HU16 — Modificación de coberturas, beneficiarios y endosos, con evidencias de prueba manual | Fernando Parra | Harold Virgüez | Fusionado 7 nov 20:48 |
| [[#103](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/103)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/103) | Juan Esteban Herrera | Infraestructura AWS: secretos de la aplicación y URL pública | Sin aprobación registrada | Juan Esteban Herrera | Fusionado 6 nov 00:13, con el CI fallido |
| [[#104](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/104)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/104) | Fernando Parra | HU08 — Billetera offline en Android: caché cifrada, sincronización y aislamiento entre usuarios | Harold Virgüez | Harold Virgüez | Fusionado 7 nov 20:49 |
| [[#105](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/105)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/105) | Fernando Parra | HU09 — Exclusiones principales de las pólizas (backend) | Harold Virgüez | Fernando Parra | Fusionado 8 nov 08:22 |
| [[#106](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/106)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/106) | Harold Virgüez | HU15 — Desembolso automatizado e idempotente de indemnizaciones, con evidencias | Juan Esteban Herrera | No verificado | Fusionado 8 nov 14:52 |
| [[#107](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/107)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/107) | Fernando Parra | HU09 — Pantalla de detalle de póliza en Android y caché offline del detalle | Sin aprobación registrada | No verificado | Fusionado 8 nov |
| [[#108](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/108)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/108) | Fernando Parra | Contiene el detalle de póliza de HU09, más barra de navegación persistente e iconografía en Android | Juan Esteban Herrera | No verificado | Fusionado 8 nov 14:51 |
| [[#110](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/110)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/110) | Juan Esteban Herrera | HU22 — Cancelación y renovación de pólizas (backend): endpoints, pago aprobado que renueva la póliza, 117 pruebas y documentación | Sin aprobación registrada | Juan Esteban Herrera | Fusionado 8 nov 20:13, con el CI en verde |

### Distribución de Pull Requests

| Integrante | Pull requests de la semana |
|------------|----------------------------|
| Ana María Solano | — |
| Fernando Parra | #104, #105, #107, #108 (revisó #102) |
| Harold Virgüez | #102, #106 (revisó #104 y #105) |
| Juan Esteban Herrera | #103, #110 (revisó #106 y #108) |

### Peer review

- **Con aprobación formal de otro integrante:** #102, #104, #105, #106 y #108.
- **Sin aprobación formal registrada:** #103, #107 y #110.
- **Fusionados por su propio autor según el registro previamente validado:** #102, #103, #105 y #110.

### Ejecución de pruebas

[[Estrategia de pruebas](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)

El pipeline (`.github/workflows/ci.yml`) ejecuta Ruff y Pytest con cobertura en cada pull request y publica sus resultados como artefacto. El corte detallado de ejecuciones utilizado para esta sección corresponde a los runs #70 a #81: 8 en verde, 3 fallidas y 1 cancelada.

| Run | Origen | Resultado | Causa |
|-----|--------|-----------|-------|
| #71 y #72 | PR #103 y su fusión en `main` | Fallidas | Los trabajos de detección, backend e infraestructura fallaron sin ejecutar ningún paso |
| #74 | PR #105 | Fallida | Paso de formato (`ruff format`); se corrigió con un commit de formato y la #75 pasó |
| #76 | Fusión de #102 en `main` | Cancelada | La reemplazó la #77 por la fusión de #104 un minuto después |

Las 5 ejecuciones desde la #77 terminaron en verde. Los PR #106, #107 y #108 quedaron posteriormente integrados con sus comprobaciones de GitHub en verde.

El workflow manual `AWS Infra` se ejecutó dos veces, el 4 de noviembre (#4) y el 6 de noviembre (#5), las dos con éxito.

### Documentación técnica agregada

- [`[docs/endosos.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/endosos.md)`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/endosos.md) (HU16).
- [`[docs/evidencias/hu16/README.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu16/README.md)`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu16/README.md) (prueba manual de HU16).
- [`[docs/desembolsos.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/desembolsos.md)`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/desembolsos.md) (HU15).
- [`[docs/evidencias/hu15/README.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu15/README.md)`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu15/README.md) (prueba manual de HU15).
- [`[docs/ciclo-vida-poliza.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/ciclo-vida-poliza.md)`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/ciclo-vida-poliza.md) (HU22: renovación y cancelación de pólizas).
- Actualización de [`[docs/recaudo-pagos.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/recaudo-pagos.md)`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/recaudo-pagos.md).
- Actualización de [`[infra/aws/DESPLIEGUE.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/DESPLIEGUE.md)`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/DESPLIEGUE.md) y [`[infra/aws/README.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/README.md)`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/README.md) con los secretos y la URL pública.

## Tablero del proyecto

[[Tablero del Sprint 3 en Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3)](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3)

## Video de la semana

[Video VoiceThread](agregar-enlace)

- ### [[Sprint 3 Backlog](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)
- ### [[Prácticas CI/CD](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Pr%C3%A1cticas-CI-CD)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Pr%C3%A1cticas-CI-CD)
- ### [[Revisión automática de código](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Revisi%C3%B3n-autom%C3%A1tica-de-c%C3%B3digo)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Revisi%C3%B3n-autom%C3%A1tica-de-c%C3%B3digo)
- ### [[Estrategia de pruebas](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)