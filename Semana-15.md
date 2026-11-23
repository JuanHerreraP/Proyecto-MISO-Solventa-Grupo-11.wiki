# Semana 15 — Entrega final del Sprint 3 (cierre)

Sprint 3 del Proyecto Final 2: del 2 al 22 de noviembre de 2026 (en Jira, *BPM Sprint 3*). Esta página presenta el cierre del sprint, al domingo 22 de noviembre, y reúne las evidencias de la entrega final.

**Objetivo del sprint:** que el cliente gestione el ciclo de vida completo de su póliza (pagos, renovación, endosos, cancelación e historial), reporte siniestros con evidencia desde el móvil y reciba su indemnización, con acceso offline, notificaciones y asistencia en sitio.

El equipo se comprometió con 12 historias de usuario, 62 puntos de historia y 37 puntos de valor de negocio, además de los escenarios de calidad EC04, EC10 y EC11.

**Fuente de los datos.** Las cifras de esta página salen de GitHub: los pull requests integrados en `main`, las ejecuciones de CI y las mediciones de pruebas y cobertura hechas sobre `main` en el commit `7bfa8bc` (fusión del PR #121, 22 de noviembre, 20:35). Las fechas están en hora de Colombia. El estado de cada historia en Jira se consulta en el [tablero](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog).

Estado al 22 de noviembre:

- **Código:** las 12 historias están integradas en `main`. En la última semana se integraron HU18 (#117), HU06 (#116), HU17 (#119) y HU05 (#120). HU21 (#115) se integró el domingo 15 por la noche. El escenario EC04 se integró con el #121.
- **Puntos:** 62 de 62 puntos de historia y 37 de 37 de valor de negocio están integrados en `main`.
- **Escenarios de calidad:** EC10 se cerró en la semana 14 y EC04 se integró en esta. Para EC11 no hay un pull request integrado.
- **Despliegue:** el MVP quedó desplegado en AWS con el workflow *AWS Infra*, en la ejecución #9 (ver [Ejecución de pruebas](#ejecución-de-pruebas)).
- **Pruebas:** el backend tiene 1.463 pruebas, la web 328 y Android 593. Todas pasan en `main`.

* * *

# Evidencias de avance DevOps

## Commits y pull requests

[Pull requests del repositorio](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pulls?q=is%3Apr+is%3Amerged)

Desde el corte de la Semana 14 se integraron 7 pull requests (#115 a #121), con +24.400 y −221 líneas. Las aprobaciones son las revisiones registradas en GitHub. Quien integra es quien hizo el merge.

| PR | Trabajo realizado | Autor | Aprobado por | Integrado por | Fusionado | Cambios |
|----|-------------------|-------|--------------|---------------|-----------|---------|
| [#115](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/115) | HU21: pagar la prima de la póliza | Juan Esteban Herrera | Ana María Solano y Harold Virgüez | Juan Esteban Herrera | 15 nov 19:03 | +3.882 −122, 46 archivos |
| [#118](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/118) | Corrección de diseño de las acciones en la celda de pagos | Juan Esteban Herrera | Sin revisión | Juan Esteban Herrera | 15 nov 19:39 | +12 −2, 3 archivos |
| [#117](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/117) | HU18: cancelación de póliza | Fernando Parra | Juan Esteban Herrera | Juan Esteban Herrera | 17 nov 22:53 | +830 −19, 9 archivos |
| [#116](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/116) | HU06: prestadores cercanos y solicitud de asistencia | Ana María Solano | Juan Esteban Herrera | Juan Esteban Herrera | 19 nov 23:48 | +5.863 −7, 45 archivos |
| [#120](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/120) | HU05: notificaciones push (backend, Android, infraestructura y documentación) | Juan Esteban Herrera | Fernando Parra | Juan Esteban Herrera | 22 nov 11:14 | +7.959 −48, 72 archivos |
| [#119](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/119) | HU17: renovación automática de pólizas | Harold Virgüez | Ana María Solano y Fernando Parra | Harold Virgüez | 22 nov 18:55 | +3.749 −8, 30 archivos |
| [#121](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/121) | EC04: procesamiento de eventos paramétricos masivos | Ana María Solano | Juan Esteban Herrera | Juan Esteban Herrera | 22 nov 20:35 | +2.105 −15, 20 archivos |

### Distribución del trabajo

| Integrante | PR de su autoría | Revisiones aprobadas | Merges realizados |
|------------|------------------|----------------------|-------------------|
| Ana María Solano | #116, #121 | #115, #119 | – |
| Fernando Parra | #117 | #119, #120 | – |
| Harold Virgüez | #119 | #115 | #119 |
| Juan Esteban Herrera | #115, #118, #120 | #116, #117, #121 | #115, #116, #117, #118, #120, #121 |

Desde el 15 de noviembre hay 31 commits en `main`, sin contar los merges, y 11 merges de pull request. Por autor del commit: Juan Esteban Herrera 21, Ana María Solano 4, Harold Virgüez 3 y Fernando Parra 3. En total, `main` tiene 251 commits.

Los commits siguen el formato Conventional Commits, en español y por alcance (por ejemplo `feat(notificaciones): …`, `fix(infra): …`, `test(android): …`, `docs(notificaciones): …`).

## Flujo de trabajo y estrategia de versionamiento

La estrategia completa está en [`CONTRIBUTING.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/CONTRIBUTING.md). En resumen:

- **Ramas:** desarrollo basado en trunk. `main` es la única rama permanente y siempre debe compilar y pasar las pruebas. Cada cambio sale de `main` en una rama corta (`feature/`, `fix/`, `chore/` o `docs/`, con la clave de Jira) y vuelve por pull request.
- **Commits:** Conventional Commits, con la clave de Jira (`feat`, `fix`, `test`, `refactor`, `docs`, `chore`, `ci`).
- **Pull requests:** se abren contra `main` con la [plantilla del repositorio](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/.github/pull_request_template.md), con el CI en verde y al menos una aprobación de otro integrante. Después de fusionar se borra la rama.
- **Definición de terminado:** cumple los criterios de aceptación, tiene pruebas automatizadas con el pipeline en verde, su PR fue revisado y fusionado, quedó desplegada en el ambiente de pruebas y la incidencia está finalizada en Jira.
- **Versionamiento semántico** con etiquetas de Git sobre `main`:

| Momento | Versión | Estado de la etiqueta |
|---------|---------|-----------------------|
| Cierre del Sprint 1 | `v0.1.0` | PENDIENTE de crear |
| Cierre del Sprint 2 | `v0.2.0` | PENDIENTE de crear |
| Cierre del Sprint 3 | `v0.3.0` | PENDIENTE de crear |
| Entrega final | `v1.0.0` | Por definir |

Cómo se aplicó en el sprint:

- **Ramas cortas desde `main`:** todos los cambios llegaron por pull request. Los 7 de esta semana pasaron por el CI.
- **Forma de fusión:** los pull requests se fusionaron con *merge commit* y no con *squash and merge*, que es lo que pide `CONTRIBUTING.md`. Por eso `main` conserva los commits de cada rama y un merge por pull request.
- **Nombres de rama:** no siempre siguen el formato `<tipo>/BPM-<número>-…`. Por ejemplo, `feature/HU-05-Notificaciones-Push` y `EC04_Eventos_Masivos_Parametricos`.
- **Protección de `main`:** sigue sin regla de protección en GitHub.

## Ejecución de pruebas

[Estrategia de pruebas](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)

El pipeline (`.github/workflows/ci.yml`) corre en cada pull request y en cada integración a `main`. Tiene cuatro trabajos:

| Trabajo | Qué ejecuta |
|---------|-------------|
| Infraestructura | `cfn-lint` sobre las plantillas de CloudFormation (`stack.json` y `ecr.json`) |
| Backend | `ruff check`, `ruff format --check` y Pytest con cobertura |
| Web | ESLint, Vitest con cobertura y compilación de producción |
| Android | `./gradlew lint testDebugUnitTest` |

### Resultado de las pruebas sobre `main`

Medido en el commit `7bfa8bc`, el 22 de noviembre, con las mismas herramientas del pipeline:

| Componente | Pruebas | Fallos | Cobertura | Cambio frente a la Semana 14 |
|------------|--------:|-------:|-----------|------------------------------|
| Backend (Pytest) | 1.463 | 0 | 93,0 % (líneas y ramas): 94,33 % líneas, 84,62 % ramas | +461 pruebas; −0,7 puntos en líneas y −1,3 en ramas |
| Web (Vitest) | 328 en 38 archivos | 0 | 88,73 % líneas, 78,17 % ramas | +51 pruebas; +0,6 puntos en líneas y +0,2 en ramas |
| Android (JUnit, `testDebugUnitTest`) | 593 en 63 clases | 0 | No medida | +155 casos |

La medición del backend se hizo en Windows. No incluye una prueba que verifica permisos de archivo de Linux (`test_entrypoint`) ni los casos parametrizados de `test_errores_de_archivo`, cuyo identificador no se puede crear en Windows. El pipeline de GitHub, que corre en Linux, sí los ejecuta.

### Ejecuciones del CI

Entre el corte de la Semana 14 y el cierre hubo 19 ejecuciones del CI, de la #97 a la #115. Pasaron 16 y fallaron 3.

| Run | Origen | Resultado |
|-----|--------|-----------|
| #97 | PR #116 (HU06) | Exitosa |
| #98 | PR #117 (HU18) | Exitosa |
| #99 | PR #115 (HU21) | Exitosa |
| #100 | Fusión de #115 en `main` | Exitosa |
| #101 | PR #118 | Exitosa |
| #102 | Fusión de #118 en `main` | Exitosa |
| #103 | Fusión de #117 en `main` | Exitosa |
| #104 | PR #116 (HU06) | Exitosa |
| #105 | Fusión de #116 en `main` | Exitosa |
| #106 | PR #119 (HU17) | Exitosa |
| #107 | PR #120 (HU05) | **Fallida**: Ruff marcó una línea de más de 100 caracteres |
| #108 | PR #120 (HU05) | Exitosa, con la línea corregida |
| #109 | Fusión de #120 en `main` | Exitosa |
| #110 | PR #119 (HU17) | Exitosa |
| #111 | Fusión de #119 en `main` | Exitosa |
| #112 | PR #121 (EC04) | **Fallida** |
| #113 | PR #121 (EC04) | **Fallida** |
| #114 | PR #121 (EC04) | Exitosa |
| #115 | Fusión de #121 en `main` | Exitosa |

Las tres fallas se corrigieron antes de integrar: ninguna llegó a `main`.

### Despliegue en AWS

El workflow manual *AWS Infra* provisiona el MVP (VPC, RDS PostgreSQL, ECS Fargate, API Gateway, S3 y CloudFront). Esta semana se ejecutó cuatro veces:

| Run | Rama | Resultado |
|-----|------|-----------|
| #7 | `main` | Fallida. El log solo decía que no se pudo crear el stack |
| #8 | `fix/infra-diagnostico-despliegue` | Fallida. El paso de diagnóstico agregado mostró la causa: RDS ya no ofrecía PostgreSQL 16.9 |
| #9 | `fix/infra-diagnostico-despliegue` | **Exitosa**, con la versión de PostgreSQL elegida automáticamente |
| #10 | `fix/infra-diagnostico-despliegue` | **Exitosa** |

Los dos arreglos (mostrar en el log por qué falla el stack y elegir la 16.x más reciente disponible de PostgreSQL) están en esa rama. Además, la infraestructura de la HU05 agrega la credencial de Firebase Cloud Messaging y una regla de EventBridge que avisa cada día las pólizas por vencer.

## Peer review

- **Aprobación de otro integrante:** 6 de los 7 pull requests la tienen. El #115 y el #119 tienen dos aprobaciones. El #118, un ajuste de 12 líneas, se integró sin revisión.
- **Integrados por alguien distinto al autor:** #116, #117 y #121 (los fusionó Juan Esteban Herrera).
- **Integrados por su autor:** #115, #118, #119 y #120. El #115, el #119 y el #120 tenían aprobación previa; el #118 no.
- **Rotación de revisores:** revisaron los cuatro integrantes. Ana María Solano (#115 y #119), Fernando Parra (#119 y #120), Harold Virgüez (#115) y Juan Esteban Herrera (#116, #117 y #121).
- **Protección de `main`:** la rama sigue sin regla de protección. La aprobación previa se cumplió por acuerdo del equipo, no porque GitHub la exigiera.

## Revisión automática de código

[Revisión automática de código](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Revisión-automática-de-código)

Cada pull request pasa por estas revisiones automáticas:

- **Backend:** Ruff (calidad y formato).
- **Web:** ESLint.
- **Android:** Android Lint.
- **Infraestructura:** `cfn-lint` sobre las plantillas de CloudFormation.

Esta semana la revisión automática detectó un hallazgo antes de integrar: en el #120, Ruff marcó una línea de 103 caracteres (el límite es 100). El CI falló en la ejecución #107, se corrigió y el siguiente CI pasó.

* * *

# Evidencias de cierre de sprint

Las gráficas se calculan con el código integrado en `main`: cada historia cuenta como terminada el día que se fusionó su pull request. Para el 15 de noviembre se usa el cierre del día, que incluye HU21 (fusionada a las 19:03). La Semana 14 la reportó como pendiente porque su corte fue antes.

## Burndown Chart

El sprint empezó con 62 puntos pendientes. La línea ideal baja 3,1 puntos por día y llega a 0 el 22 de noviembre. La gráfica muestra el avance ideal y el código integrado en `main`.

```mermaid
xychart-beta
    title "Sprint 3 — Burndown (puntos restantes) al 22 nov"
    x-axis ["2 nov", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22 nov"]
    y-axis "Puntos restantes" 0 --> 65
    line [62, 58.9, 55.8, 52.7, 49.6, 46.5, 43.4, 40.3, 37.2, 34.1, 31, 27.9, 24.8, 21.7, 18.6, 15.5, 12.4, 9.3, 6.2, 3.1, 0]
    line [62, 62, 62, 62, 62, 49, 34, 32, 32, 32, 24, 24, 24, 19, 19, 16, 16, 8, 8, 8, 0]
```

Los días de las semanas 1 y 2 están en las páginas de las Semanas 13 y 14. Así fue la semana 3:

| Día | Ideal | Integrado en `main` | Evento principal |
|-----|------:|--------------------:|------------------|
| 15 nov | 21,7 | 19 | Se integra el #115 (HU21, 5 puntos) y el #118 |
| 16 nov | 18,6 | 19 | No hubo integraciones |
| 17 nov | 15,5 | 16 | Se integra el #117 (HU18, 3 puntos) |
| 18 nov | 12,4 | 16 | No hubo integraciones |
| 19 nov | 9,3 | 8 | Se integra el #116 (HU06, 8 puntos) |
| 20 nov | 6,2 | 8 | Se abre el #119 (HU17) |
| 21 nov | 3,1 | 8 | Se abre el #120 (HU05) |
| 22 nov | 0 | 0 | Se integran el #120 (HU05, 5 puntos), el #119 (HU17, 3 puntos) y el #121 (EC04) |

El código integrado estuvo por delante de la línea ideal el 15 y el 19 de noviembre, y por detrás los demás días. La mayor distancia fue de 4,9 puntos el 21 de noviembre. Los últimos 8 puntos (HU17 y HU05) se integraron el último día, y el sprint cerró en 0 como marcaba la línea ideal.

## Velocity Chart

```mermaid
xychart-beta
    title "Sprint 3 — Velocidad por semana (puntos)"
    x-axis ["Sem 1 ideal", "Sem 1 integrado", "Sem 2 ideal", "Sem 2 integrado", "Sem 3 ideal", "Sem 3 integrado"]
    y-axis "Puntos" 0 --> 30
    bar [18.6, 28, 21.7, 15, 21.7, 19]
```

| Periodo | Puntos planeados | Integrado en `main` |
|---------|-----------------:|--------------------:|
| Sprint 1 (5–18 oct) | 39 | 39 |
| Sprint 2 (19 oct–1 nov) | 39 | 39 |
| Sprint 3, semana 1 (2–8 nov) | 18,6 | 28 |
| Sprint 3, semana 2 (9–15 nov) | 21,7 | 15 |
| Sprint 3, semana 3 (16–22 nov) | 21,7 | 19 |
| **Sprint 3** | **62** | **62 (100 %)** |

En la semana 3 se integraron HU18 (3 puntos), HU06 (8), HU17 (3) y HU05 (5). El promedio del Sprint 3 es de 20,7 puntos por semana, por encima de los 19,5 de los sprints anteriores.

## Value Chart

```mermaid
xychart-beta
    title "Sprint 3 — Valor de negocio acumulado al 22 nov"
    x-axis ["2 nov", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22 nov"]
    y-axis "Valor acumulado" 0 --> 37
    line [0, 1.85, 3.7, 5.55, 7.4, 9.25, 11.1, 12.95, 14.8, 16.65, 18.5, 20.35, 22.2, 24.05, 25.9, 27.75, 29.6, 31.45, 33.3, 35.15, 37]
    line [0, 0, 0, 0, 0, 5, 16, 18, 18, 18, 23, 23, 23, 27, 27, 29, 29, 32, 32, 32, 37]
```

La gráfica muestra el valor planeado y el valor integrado en `main`.

| Historia | Jira | Responsable | Puntos | Valor | Estado del código |
|----------|------|-------------|-------:|------:|-------------------|
| HU16 Modificación de coberturas y endosos | BPM-68 | Harold Virgüez | 5 | 2 | Integrada: #102 |
| HU08 Pólizas offline y sincronización | BPM-32 | Fernando Parra | 8 | 3 | Integrada: #104 |
| HU15 Desembolso automatizado de indemnizaciones | BPM-65 | Harold Virgüez | 5 | 5 | Integrada: #106 |
| HU09 Detalle y coberturas de póliza | BPM-34 | Fernando Parra | 5 | 3 | Integrada: #105, #107 y #108 |
| HU22 Renovar o cancelar póliza | BPM-35 | Juan Esteban Herrera | 5 | 3 | Integrada: #110 y #114 |
| HU25 Historial de transacciones | BPM-72 | Ana María Solano | 2 | 2 | Integrada: #111 |
| HU04 Reportar siniestro con evidencia | BPM-27 | Harold Virgüez | 8 | 5 | Integrada: #113 |
| HU21 Pagar prima de póliza | BPM-36 | Juan Esteban Herrera | 5 | 4 | Integrada: #115 (15 nov) |
| HU06 Prestadores cercanos y asistencia | BPM-30 | Ana María Solano | 8 | 3 | Integrada: #116 (19 nov) |
| HU18 Cancelación de póliza | BPM-70 | Fernando Parra | 3 | 2 | Integrada: #117 (17 nov) |
| HU17 Renovación automática | BPM-69 | Harold Virgüez (autor del PR) | 3 | 3 | Integrada: #119 (22 nov) |
| HU05 Notificaciones push | BPM-29 | Juan Esteban Herrera (autor del PR) | 5 | 2 | Integrada: #120 (22 nov) |
| **Total Sprint 3** | | | **62** | **37** | **62 puntos y 37 de valor integrados** |

Desde el corte de la Semana 14 se integraron 14 puntos de valor: HU21 (4), HU06 (3), HU18 (2), HU17 (3) y HU05 (2). El 22 de noviembre se integraron HU17 y HU05, que aportaron 5 puntos de valor.

## Release Burndown chart

El alcance de los Sprints 1, 2 y 3 suma 140 puntos.

```mermaid
xychart-beta
    title "Release Burndown — Sprints 1 a 3"
    x-axis ["Inicio Sprint 1", "Cierre Sprint 1", "Mitad Sprint 2", "Cierre Sprint 2", "Semana 1 Sprint 3", "Semana 2 Sprint 3", "Cierre Sprint 3"]
    y-axis "Puntos pendientes" 0 --> 140
    line [140, 101, 83, 62, 34, 19, 0]
```

| Momento | Pendiente según el código integrado |
|---------|------------------------------------:|
| Inicio Sprint 1 (5 oct) | 140 |
| Cierre Sprint 1 (18 oct) | 101 |
| Mitad Sprint 2 (25 oct) | 83 |
| Cierre Sprint 2 (1 nov) | 62 |
| Semana 1 Sprint 3 (8 nov) | 34 |
| Semana 2 Sprint 3 (15 nov, cierre del día) | 19 |
| Cierre Sprint 3 (22 nov) | 0 |

Los 140 puntos del alcance están integrados en `main`.

## Code Coverage Chart

Medido sobre `main` en el commit `7bfa8bc`, del 22 de noviembre. La comparación es contra el corte de la Semana 14, que se midió en el commit `175b140`.

| Componente | Pruebas | Cobertura | Cambio frente a la Semana 14 |
|------------|--------:|----------:|------------------------------|
| Backend (Pytest) | 1.463 (0 fallos) | 93,0 % (líneas y ramas): 94,33 % líneas, 84,62 % ramas | −0,8 puntos en el total, −0,7 en líneas y −1,3 en ramas |
| Web (Vitest) | 328 en 38 archivos (0 fallos) | 88,73 % líneas, 78,17 % ramas | +0,6 puntos en líneas y +0,2 en ramas |
| Android (JUnit, `testDebugUnitTest`) | 593 en 63 clases (0 fallos) | No medida | +155 casos |

El backend pasó de 1.002 a 1.463 pruebas, pero la cobertura bajó un poco. Una parte viene de los módulos nuevos de HU06 y HU17, que tienen menos cobertura de ramas. La cobertura de ramas quedó 0,4 puntos por debajo del 85 % que se había alcanzado en la Semana 14.

Cobertura de los módulos del backend que cambiaron en la semana (líneas y ramas):

| Módulo | Líneas | Ramas |
|--------|-------:|------:|
| `notificaciones` (HU05) | 99,4 % | 98,0 % |
| `api/notificaciones.py` (HU05) | 100 % | 100 % |
| `polizas/primas_pendientes.py` (HU21) | 100 % | 100 % |
| `siniestros` (EC04 y HU05) | 89,8 % | 84,2 % |
| `polizas/renovacion_automatica*` (HU17) | 86,3 % | 70,8 % |
| `asistencias` (HU06) | 86,5 % | 64,1 % |

Los módulos de HU05 y HU21 tienen la mayor cobertura. Los de menor cobertura de ramas son los de HU06 (`asistencias`, 64,1 %) y los de HU17 (70,8 %).

En la web, la cobertura de ramas sigue en 78,17 %, por debajo del 85 % comprometido en la retrospectiva del Sprint 2.

## Escenarios de calidad del sprint

| EC | Jira | Historia relacionada | Responsable | Estado del código |
|----|------|----------------------|-------------|-------------------|
| EC04 Procesamiento de eventos paramétricos masivos | BPM-51 | HU15 (desembolso paramétrico) | Ana María Solano | Integrado: #121 (22 nov) |
| EC10 Integridad y trazabilidad de pólizas y evidencias de siniestros | BPM-84 | HU04 | Harold Virgüez | Integrado: #113 (12 nov) |
| EC11 Conmutación automática ante falla de una zona | BPM-85 | Infraestructura AWS | Sin asignar | Sin pull request integrado |

La documentación de EC04 está en [`docs/ec-contrapresion-telemetria.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/ec-contrapresion-telemetria.md). La evidencia de EC10 está en [`docs/evidencias/hu04/README.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu04/README.md).

## Seguimiento a la retrospectiva del Sprint 2

| Compromiso | Resultado al cierre |
|------------|---------------------|
| 1. Activar la protección de `main`: al menos una aprobación de otro integrante y el CI en verde. Nadie fusiona su propio PR. | **No cumplido.** `main` sigue sin regla de protección. De los 7 PR, 4 los fusionó su autor (#115, #118, #119 y #120) y el #118 no tuvo revisión. |
| 2. Rotar los revisores. | **Cumplido.** Revisaron los cuatro integrantes. |
| 3. Terminar la última historia dos días antes del cierre (20 de noviembre) y pasar cada historia a *Listo* al fusionar su PR. | **No cumplido.** HU18 (17 nov) y HU06 (19 nov) llegaron a tiempo. HU17, HU05 y EC04 se integraron el 22 de noviembre, el último día. |
| 4. Asignar responsable a cada escenario de calidad desde la planeación y cerrarlo con evidencia. | **Parcial.** EC10 y EC04 se cerraron con su documentación. EC11 sigue sin responsable ni pull request. |
| 5. Recuperar la cobertura de ramas de la web a 85 % o más. | **No cumplido.** Quedó en 78,17 % (+0,2 puntos frente a la Semana 14). |

## Retrospectiva del Sprint 3

*Borrador elaborado con los datos del sprint, para validar con el equipo.*

| Qué funcionó | Qué mejorar | Acciones |
|--------------|-------------|----------|
| **Alcance completo.** Las 12 historias, los 62 puntos y los 37 de valor están integrados en `main`.<br><br>**Revisión entre pares.** 6 de 7 pull requests tuvieron aprobación de otro integrante, y revisaron los cuatro.<br><br>**Calidad.** Las 2.384 pruebas de los tres componentes pasan en `main`. `notificaciones` tiene 99 % de cobertura.<br><br>**Despliegue.** El MVP quedó desplegado en AWS con el workflow, tras agregar un diagnóstico que mostró la causa de la falla.<br><br>**Documentación por historia.** Se agregaron seis documentos técnicos en la semana. | **Cierre concentrado.** Tres entregas (HU17, HU05 y EC04) se integraron el último día, sin el colchón de dos días comprometido.<br><br>**Integración sin control.** 4 de 7 PR los fusionó su autor, uno sin revisión, y `main` no está protegida.<br><br>**Cobertura de ramas.** La web (78,17 %), HU06 (64,1 %) y HU17 (70,8 %) están por debajo del 85 %.<br><br>**CI.** 3 de 19 ejecuciones fallaron.<br><br>**Despliegue.** Hicieron falta cuatro ejecuciones de *AWS Infra* hasta que pasó. El workflow tenía fija una versión de PostgreSQL que ya no existía.<br><br>**Versionamiento.** Las etiquetas `v0.1.0` a `v0.3.0` definidas en `CONTRIBUTING.md` no se han creado.<br><br>**Concentración.** 21 de 31 commits y 6 de 7 merges son de una sola persona. | 1. Activar la protección de `main` antes de la entrega final.<br>2. Crear las etiquetas de versión y el *release* del Sprint 3.<br>3. Subir la cobertura de ramas de la web, HU06 y HU17 a 85 %.<br>4. Terminar los PR dos días antes del cierre y no fusionar el propio.<br>5. Repartir los merges y los commits entre los cuatro integrantes.<br>6. Asignar responsable a EC11 o decidir su alcance. |

* * *

# Documentación del producto final

## Documentación técnica

La documentación técnica está en la carpeta [`docs/`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/tree/main/docs) del repositorio, con un [índice](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/README.md) por tema. La arquitectura y las entregas están en esta wiki: [Documentación técnica](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Documentación-Técnica) y [Modelos de arquitectura](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Modelos-de-Arquitectura).

Documentos agregados o actualizados desde el corte de la Semana 14:

| Documento | Historia | Contenido |
|-----------|----------|-----------|
| [`docs/notificaciones.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/notificaciones.md) | HU05 | Tipos de aviso, agrupación diaria, preferencia de push, endpoints, configuración de Firebase y de AWS, y prueba con un push real |
| [`docs/asistencia-prestadores.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/asistencia-prestadores.md) y [`docs/evidencias/hu06/README.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu06/README.md) | HU06 | Prestadores cercanos, solicitudes de asistencia y la evidencia de la prueba |
| [`docs/renovacion-automatica.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/renovacion-automatica.md) | HU17 | Renovación automática de pólizas |
| [`docs/pago-prima.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/pago-prima.md) | HU21 | Primas pendientes, comprobante del pago y garantías contra el doble cobro |
| [`docs/ec-contrapresion-telemetria.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/ec-contrapresion-telemetria.md) | EC04 | Procesamiento de eventos paramétricos masivos |
| [`docs/ciclo-vida-poliza.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/ciclo-vida-poliza.md) y [`docs/recaudo-pagos.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/recaudo-pagos.md) | HU17, HU18, HU21 | Actualizados con la cancelación, la renovación y el pago de renovaciones |
| [`infra/aws/README.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/README.md) y [`infra/aws/DESPLIEGUE.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/DESPLIEGUE.md) | Infraestructura | Despliegue del MVP en AWS, con los secretos de la aplicación y la versión de PostgreSQL |

## Instructivo de usuario

[Guía de usuario](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Guía-de-Usuario)

La guía tiene dos partes: el prototipo web (secciones 1.1 a 1.9) y el prototipo móvil (2.1 a 2.13). Las secciones de la app móvil que corresponden a las historias de este sprint son:

| Sección | Qué explica |
|---------|-------------|
| 2.7 Pago de una prima pendiente | HU21 |
| 2.8 Renovación y cancelación | HU17, HU18 y HU22 |
| 2.9 Reportar un siniestro y 2.10 Seguimiento del siniestro | HU04 |
| 2.11 Solicitar asistencia | HU06 |
| 2.12 Notificaciones | HU05 |
| 2.13 Perfil y configuración | Preferencias, incluido el interruptor de notificaciones push |

* * *

# Tablero del proyecto

[Sprint 3 Backlog en Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)

| Historia | Jira | Responsable | Puntos | Pull request |
|----------|------|-------------|-------:|--------------|
| HU16 Modificación de coberturas y endosos | BPM-68 | Harold Virgüez | 5 | #102 |
| HU08 Pólizas offline y sincronización | BPM-32 | Fernando Parra | 8 | #104 |
| HU15 Desembolso automatizado de indemnizaciones | BPM-65 | Harold Virgüez | 5 | #106 |
| HU09 Detalle y coberturas de póliza | BPM-34 | Fernando Parra | 5 | #105, #107 y #108 |
| HU22 Renovar o cancelar póliza | BPM-35 | Juan Esteban Herrera | 5 | #110 y #114 |
| HU25 Historial de transacciones | BPM-72 | Ana María Solano | 2 | #111 |
| HU04 Reportar siniestro con evidencia | BPM-27 | Harold Virgüez | 8 | #113 |
| HU21 Pagar prima de póliza | BPM-36 | Juan Esteban Herrera | 5 | #115 |
| HU06 Prestadores cercanos y asistencia | BPM-30 | Ana María Solano | 8 | #116 |
| HU18 Cancelación de póliza | BPM-70 | Fernando Parra | 3 | #117 |
| HU17 Renovación automática | BPM-69 | Harold Virgüez (autor del PR) | 3 | #119 |
| HU05 Notificaciones push | BPM-29 | Juan Esteban Herrera (autor del PR) | 5 | #120 |

| Escenario de calidad | Jira | Responsable | Pull request |
|----------------------|------|-------------|--------------|
| EC04 | BPM-51 | Ana María Solano | #121 |
| EC10 | BPM-84 | Harold Virgüez | #113 |
| EC11 | BPM-85 | Sin asignar | – |

* * *

# Vídeo con evidencias

[Vídeo entrega final Sprint 3](PENDIENTE-ENLACE)
