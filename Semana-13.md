# Semana 13 — Sprint 3, semana 1 (avance parcial)

Sprint 3 del Proyecto Final 2: del 2 al 22 de noviembre de 2026 (en Jira, *BPM Sprint 3*, iniciado el 2 de noviembre). Esta página es el corte al domingo 8 de noviembre, primera de las tres semanas del sprint.

**Objetivo del sprint:** un cliente puede gestionar el ciclo de vida completo de su póliza (pagos, renovación, endosos, cancelación e historial), reportar siniestros con evidencia desde el móvil y recibir su indemnización, con acceso offline, notificaciones y asistencia en sitio.

El compromiso del sprint es de 12 historias de usuario, 62 puntos de historia y 37 puntos de valor de negocio, más los escenarios de calidad EC04, EC10 y EC11.

Al 8 de noviembre:

- **En Jira** hay 5 historias en *Listo* (HU16, HU08, HU15, HU09 y HU22, 28 puntos) y HU25 se encuentra *En revisión*, asignada a Ana María Solano (2 puntos). Las 6 historias restantes y los 3 escenarios de calidad siguen en *Por hacer*.
- **En `main`** están integradas HU16 (#102), HU08 (#104), HU09 (#105, #107 y #108), HU15 (#106) y HU22 (#110).
- **HU25 está en *En revisión*** y cuenta con el PR #111 creado por Ana María Solano. Sus 2 puntos todavía no se contabilizan como completados hasta que la historia pase a *Listo* y su PR sea integrado en `main`.
- El sprint va en 28 de 62 puntos frente a 18,6 de la línea ideal, por lo que se encuentra 9,4 puntos por encima del avance esperado para el cierre de la primera semana.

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
    line [62, 62, 62, 62, 62, 49, 34]
    line [62, 62, 62, 62, 62, 49, 34]
```

| Día | Ideal | Jira (Listo) | Integrado en `main` | Evento principal |
|-----|------:|-------------:|--------------------:|------------------|
| 2 nov | 62 | 62 | 62 | Inicio del Sprint 3 en Jira |
| 3 nov | 58,9 | 62 | 62 | Cierre del Sprint 2 en Jira; EC03 pasa a *Listo* |
| 4 nov | 55,8 | 62 | 62 | PR #102 de HU16 (endosos) abierto; despliegue manual en AWS (`AWS Infra` #4) |
| 5 nov | 52,7 | 62 | 62 | Sin integraciones |
| 6 nov | 49,6 | 62 | 62 | Infraestructura de secretos y URL pública integrada (#103); despliegue en AWS (`AWS Infra` #5) |
| 7 nov | 46,5 | 49 | 49 | HU16 (#102) y HU08 (#104) integradas en `main` y en *Listo* el mismo día (13 puntos); PR #106 de HU15 abierto y HU15 pasa a *En revisión* |
| 8 nov | 43,4 | 34 | 34 | HU09 queda integrada con backend (#105) y Android (#107 y #108); HU15 se integra mediante #106 y HU22 mediante #110. Las tres historias pasan a *Listo*. HU25 queda *En revisión* con el PR #111 creado |

Jira y el código integrado alcanzan 28 puntos completados al cierre de la semana. Con 34 puntos restantes frente a los 43,4 de la línea ideal, el sprint termina la primera semana 9,4 puntos por delante del avance esperado.

* * *

## Velocity Chart

```mermaid
xychart-beta
    title "Sprint 3 — Velocidad semana 1 (puntos)"
    x-axis ["Planeado (ideal)", "Listo en Jira", "Integrado en main"]
    y-axis "Puntos" 0 --> 30
    bar [18.6, 28, 28]
```

| Periodo | Puntos planeados | Listo en Jira | Integrado en `main` |
|---------|-----------------:|--------------:|--------------------:|
| Sprint 1 (5–18 oct) | 39 | 39 | 39 |
| Sprint 2 (19 oct–1 nov) | 39 | 39 | 39 |
| Sprint 3, semana 1 (2–8 nov) | 18,6 | 28 | 28 |
| **Sprint 3 al 8 nov** | **62** | **28 (45 %)** | **28 (45 %)** |

La velocidad de los sprints anteriores fue de 19,5 puntos por semana. En la primera semana del Sprint 3 se completaron 28 puntos, superando en 9,4 puntos el avance ideal de 18,6 puntos. Quedan 34 puntos por completar durante las dos semanas restantes.

* * *

## Value Chart

```mermaid
xychart-beta
    title "Sprint 3 — Valor de negocio acumulado al 8 nov"
    x-axis ["2 nov", "3 nov", "4 nov", "5 nov", "6 nov", "7 nov", "8 nov"]
    y-axis "Valor acumulado" 0 --> 37
    line [0, 1.85, 3.7, 5.55, 7.4, 9.25, 11.1]
    line [0, 0, 0, 0, 0, 5, 16]
    line [0, 0, 0, 0, 0, 5, 16]
```

Primera línea: valor planeado (11,1 de 37 al 8 de noviembre y 37 al cierre). Segunda: valor en *Listo* en Jira. Tercera: valor integrado en `main`.

| Historia | Jira | Puntos | Valor | Estado en Jira | Estado del código |
|----------|------|-------:|------:|----------------|-------------------|
| HU16 Modificación de coberturas y endosos | BPM-68 | 5 | 2 | **Listo** (7 nov) | Integrada: #102 |
| HU08 Pólizas offline y sincronización | BPM-32 | 8 | 3 | **Listo** (7 nov) | Integrada: #104 |
| HU15 Desembolso automatizado de indemnizaciones | BPM-65 | 5 | 5 | **Listo** (8 nov) | Integrada: #106 |
| HU09 Detalle y coberturas de póliza | BPM-34 | 5 | 3 | **Listo** (8 nov) | Integrada: backend #105; Android #107 y #108 |
| HU22 Renovar o cancelar póliza | BPM-35 | 5 | 3 | **Listo** (8 nov) | Integrada: #110 |
| HU25 Historial de transacciones | BPM-72 | 2 | 2 | **En revisión** | PR #111 creado por Ana María Solano |
| HU18 Cancelación de póliza | BPM-70 | 3 | 2 | Por hacer | Sin iniciar |
| HU04 Reportar siniestro con evidencia | BPM-27 | 8 | 5 | Por hacer | Sin iniciar |
| HU21 Pagar prima de póliza | BPM-36 | 5 | 4 | Por hacer | Sin iniciar |
| HU06 Prestadores cercanos y asistencia | BPM-30 | 8 | 3 | Por hacer | Sin iniciar |
| HU17 Renovación automática | BPM-69 | 3 | 3 | Por hacer | Sin iniciar |
| HU05 Notificaciones push | BPM-29 | 5 | 2 | Por hacer | Sin iniciar |
| **Total Sprint 3** | | **62** | **37** | **28 pts / 16 de valor en Listo** | **28 pts / 16 de valor integrados** |

Las cinco historias cerradas acumulan 16 puntos de valor de negocio. HU25 aporta 2 puntos adicionales de valor y actualmente se encuentra en revisión mediante el PR #111. Las historias de mayor valor todavía pendientes son HU04 (5) y HU21 (4).

* * *

## Release Burndown chart

El alcance de los Sprints 1, 2 y 3 suma 140 puntos.

```mermaid
xychart-beta
    title "Release Burndown — Sprints 1 a 3"
    x-axis ["Inicio Sprint 1", "Cierre Sprint 1", "Mitad Sprint 2", "Cierre Sprint 2", "Semana 1 Sprint 3"]
    y-axis "Puntos pendientes" 0 --> 140
    line [140, 101, 91, 62, 34]
    line [140, 101, 83, 62, 34]
```

| Momento | Pendiente según Jira | Pendiente según código integrado |
|---------|---------------------:|---------------------------------:|
| Inicio Sprint 1 (5 oct) | 140 | 140 |
| Cierre Sprint 1 (18 oct) | 101 | 101 |
| Mitad Sprint 2 (25 oct) | 91 | 83 |
| Cierre Sprint 2 (1 nov) | 62 | 62 |
| Semana 1 Sprint 3 (8 nov) | 34 | 34 |

Van 106 de 140 puntos (76 %) a dos semanas del cierre del proyecto.

* * *

## Code Coverage Chart

Medido sobre `main` en el commit `72b4727` (8 de noviembre, después de integrar #105). Esta medición se realizó antes de las integraciones posteriores de HU09 Android (#107 y #108), HU15 (#106) y HU22 (#110), por lo que los valores de cobertura de esta sección se conservan según el corte originalmente medido. El backend de HU22 aporta 117 pruebas nuevas (46 de cancelación y 71 de renovación) y sus 11 módulos nuevos tienen 96 % de cobertura (líneas y ramas), medida con sus propias pruebas.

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
| Historias de usuario | 12 | – | 5 | 5 |
| Puntos de historia | 62 | 18,6 (30 %) | 28 (45 %) | 28 (45 %) |
| Valor de negocio | 37 | 11,1 (30 %) | 16 (43 %) | 16 (43 %) |
| Escenarios de calidad | 3 | – | 0 | 0 |

HU25 se encuentra adicionalmente en *En revisión*, con 2 puntos de historia y 2 puntos de valor de negocio y con el PR #111 ya creado. Estos puntos no se contabilizan dentro de los completados hasta que la historia pase a *Listo* y el PR sea integrado en `main`.

* * *

## Seguimiento a la retrospectiva del Sprint 2

| Compromiso | Avance al 8 de noviembre |
|------------|--------------------------|
| 1. Activar la protección de `main`: al menos una aprobación de otro integrante y el CI en verde. Nadie fusiona su propio PR. | **No cumplido.** Según el historial de merges, #102 fue fusionado por Harold Virgüez, #103 por Juan Esteban Herrera, #105 por Fernando Parra y #110 por Juan Esteban Herrera, coincidiendo con sus autores. En cambio, #104 fue integrado por Harold Virgüez y #106 y #108 por Juan Esteban Herrera. |
| 2. Rotar los revisores. | **Parcial.** Hubo integración cruzada en #104, #106 y #108. Ana María Solano asumió HU25 y creó el PR #111, actualmente en revisión. |
| 3. Terminar la última historia dos días antes del cierre y pasar cada historia a *Listo* al fusionar su PR. | **Cumplido en lo que va.** HU16, HU08, HU15, HU09 y HU22 se encuentran en *Listo*. HU25 está en *En revisión* mediante el PR #111. La primera parte se mide al cierre. |
| 4. Asignar responsable a cada escenario de calidad desde la planeación y cerrarlo con evidencia en Jira. | **No cumplido.** EC04, EC10 y EC11 siguen sin responsable. |
| 5. Recuperar la cobertura de ramas de la web a 85 % o más. | **En progreso.** Subió de 81,9 % a 82,64 %. `PagosPage` (64,3 %), `FirmaPage` (73,4 %) y `PolizasPage` (75,6 %) siguen por debajo de 85 %. |

* * *

## Observaciones de la semana 1

| Qué funcionó | Qué mejorar | Acciones para la semana 2 |
|--------------|-------------|---------------------------|
| **Cinco historias completadas.** HU16, HU08, HU15, HU09 y HU22 quedaron en *Listo*, acumulando 28 puntos.<br><br>**Jira al día con el código.** Las historias integradas están reflejadas como *Listo* en el backlog.<br><br>**HU15 integrada.** El PR #106 incorporó el desembolso automatizado e idempotente de indemnizaciones.<br><br>**HU09 completa.** El detalle de póliza quedó integrado mediante backend (#105) y Android (#107 y #108).<br><br>**HU22 completa.** Renovación y cancelación de póliza quedó integrada mediante #110.<br><br>**HU25 en revisión.** Ana María Solano tiene asignada la historia y creó el PR #111, actualmente en revisión. | **Protección de `main`.** Continúan existiendo PR fusionados por su propio autor (#102, #103, #105 y #110).<br><br>**Historias aún sin responsable.** HU04, HU05, HU06, HU21 y HU17 continúan sin asignación, sumando 29 puntos.<br><br>**Escenarios de calidad sin dueño.** EC04, EC10 y EC11 siguen sin responsable.<br><br>**Cobertura web.** `PagosPage` continúa siendo la página con menor cobertura de ramas en el último corte medido. | 1. Revisar e integrar el PR #111 de HU25 y llevar la historia de *En revisión* a *Listo*.<br>2. Activar la protección de `main` en GitHub.<br>3. Asignar HU04, HU05, HU06, HU21 y HU17 entre los integrantes disponibles.<br>4. Asignar EC04, EC10 y EC11 y definir la evidencia de cada uno.<br>5. Subir la cobertura de ramas de `PagosPage`, la más baja de la web. |

* * *

## Estrategias DevOps

### Sprint Backlog y asignación por integrante

[Sprint 3 Backlog en Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)

| Historia | Jira | Responsable | Puntos | Estado al 8 nov |
|----------|------|-------------|-------:|-----------------|
| HU16 Modificación de coberturas y endosos | BPM-68 | Harold Virgüez | 5 | Listo |
| HU08 Pólizas offline y sincronización | BPM-32 | Fernando Parra | 8 | Listo |
| HU15 Desembolso automatizado de indemnizaciones | BPM-65 | Harold Virgüez | 5 | Listo |
| HU09 Detalle y coberturas de póliza | BPM-34 | Fernando Parra | 5 | Listo |
| HU22 Renovar o cancelar póliza | BPM-35 | Juan Esteban Herrera | 5 | Listo |
| HU25 Historial de transacciones | BPM-72 | Ana María Solano | 2 | En revisión |
| HU18 Cancelación de póliza | BPM-70 | Fernando Parra | 3 | Por hacer |
| HU04 Reportar siniestro con evidencia | BPM-27 | Sin asignar | 8 | Por hacer |
| HU06 Prestadores cercanos y asistencia | BPM-30 | Sin asignar | 8 | Por hacer |
| HU21 Pagar prima de póliza | BPM-36 | Sin asignar | 5 | Por hacer |
| HU05 Notificaciones push | BPM-29 | Sin asignar | 5 | Por hacer |
| HU17 Renovación automática | BPM-69 | Sin asignar | 3 | Por hacer |

### Pull requests e integración

Las fechas corresponden a la hora de Colombia. Para esta tabla se toma como responsable de la aprobación/integración a la persona registrada como autora del merge en el historial de Git.

| PR | Autor del trabajo | Trabajo realizado | Aprobado / fusionado por | Resultado |
|----|-------------------|-------------------|---------------------------|-----------|
| [#102](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/102) | Harold Virgüez | HU16 — Modificación de coberturas, beneficiarios y endosos, con evidencias de prueba manual | Harold Virgüez | Fusionado 7 nov 20:48 |
| [#103](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/103) | Juan Esteban Herrera | Infraestructura AWS: secretos de la aplicación y URL pública | Juan Esteban Herrera | Fusionado 6 nov 00:13 |
| [#104](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/104) | Fernando Parra | HU08 — Billetera offline en Android: caché cifrada, sincronización y aislamiento entre usuarios | Harold Virgüez | Fusionado 7 nov 20:49 |
| [#105](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/105) | Fernando Parra | HU09 — Exclusiones principales de las pólizas (backend) | Fernando Parra | Fusionado 8 nov 08:22 |
| [#106](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/106) | Harold Virgüez | HU15 — Desembolso automatizado e idempotente de indemnizaciones, con evidencias | Juan Esteban Herrera | Fusionado 8 nov 14:52 |
| [#107](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/107) | Fernando Parra | HU09 — Pantalla de detalle de póliza en Android y caché offline del detalle | Integración final en #108 | Contenido integrado en `main` mediante #108 |
| [#108](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/108) | Fernando Parra | HU09 — Integración Android, barra de navegación persistente e iconografía | Juan Esteban Herrera | Fusionado 8 nov 14:51 |
| [#110](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/110) | Juan Esteban Herrera | HU22 — Renovación y cancelación de pólizas | Juan Esteban Herrera | Fusionado 8 nov 20:13 |
| [#111](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/111) | **Ana María Solano** | **HU25 — Consulta del Historial Detallado de Transacciones y Movimientos Contractuales** | **Pendiente de aprobación** | **PR creado; En revisión** |

### Distribución de Pull Requests

| Integrante | Pull requests de la semana |
|------------|----------------------------|
| Ana María Solano | #111 (HU25, en revisión) |
| Fernando Parra | #104, #105, #107, #108 |
| Harold Virgüez | #102, #106 |
| Juan Esteban Herrera | #103, #110 |

### Peer review

Tomando como responsable de aprobación/integración a quien realizó el merge:

- **Integración cruzada entre integrantes:** #104 (Fernando → Harold), #106 (Harold → Juan) y #108 (Fernando → Juan).
- **Fusionados por el mismo autor:** #102 (Harold), #103 (Juan), #105 (Fernando) y #110 (Juan).
- **HU09 Android:** el contenido de #107 quedó integrado finalmente en `main` mediante #108.
- **HU25:** el PR #111 fue creado por Ana María Solano y se encuentra actualmente *En revisión*, pendiente de aprobación e integración.

### Ejecución de pruebas

[Estrategia de pruebas](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)

El pipeline (`.github/workflows/ci.yml`) ejecuta Ruff y Pytest con cobertura en cada pull request y publica sus resultados como artefacto. El corte detallado de ejecuciones utilizado para esta sección corresponde a los runs #70 a #81: 8 en verde, 3 fallidas y 1 cancelada.

| Run | Origen | Resultado | Causa |
|-----|--------|-----------|-------|
| #71 y #72 | PR #103 y su fusión en `main` | Fallidas | Los trabajos de detección, backend e infraestructura fallaron sin ejecutar ningún paso |
| #74 | PR #105 | Fallida | Paso de formato (`ruff format`); se corrigió con un commit de formato y la #75 pasó |
| #76 | Fusión de #102 en `main` | Cancelada | La reemplazó la #77 por la fusión de #104 un minuto después |

Las 5 ejecuciones desde la #77 terminaron en verde. Los PR #106, #107 y #108 quedaron posteriormente integrados.

El workflow manual `AWS Infra` se ejecutó dos veces, el 4 de noviembre (#4) y el 6 de noviembre (#5), las dos con éxito.

### Documentación técnica agregada

- [`docs/endosos.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/endosos.md) (HU16).
- [`docs/evidencias/hu16/README.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu16/README.md) (prueba manual de HU16).
- [`docs/desembolsos.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/desembolsos.md) (HU15).
- [`docs/evidencias/hu15/README.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu15/README.md) (prueba manual de HU15).
- [`docs/ciclo-vida-poliza.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/ciclo-vida-poliza.md) (HU22: renovación y cancelación de pólizas).

## Vídeo entrega parcial Sprint 3
[Vídeo entrega semana 5](https://voicethread.com/myvoice/thread/34677475)
