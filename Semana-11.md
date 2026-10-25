# Semana 11 — Sprint 2, corte de mitad de sprint

Sprint 2 del Proyecto Final 2: del 19 de octubre al 1 de noviembre de 2026 (en Jira, *BPM Sprint 2*, iniciado el 20 de octubre).

**Objetivo del sprint:** un cliente puede cotizar un seguro, pagar la prima inicial, firmar electrónicamente y recibir su póliza emitida en un único flujo de compra, consultarla en su billetera digital y registrar un siniestro desde el portal web.

El compromiso del sprint es de 7 historias de usuario, 39 puntos de historia y 35 puntos de valor de negocio, más los escenarios de calidad EC01, EC03 y EC05.

Al corte del 25 de octubre (fin de la primera semana):

- **En Jira** hay 1 historia en *Listo* (HU07, 5 puntos), 4 en *En revisión*, 1 en *En curso* y 1 en *Por hacer*.
- **En `main`** ya están integradas HU03, HU07 y HU13 (18 puntos), y HU23 tiene su PR abierto (#90).
- Quedan 21 puntos que dependen de la cadena HU14 → HU12 → HU23 y de HU20, que se trabajan en la segunda semana.

* * *

## Burndown Chart

El sprint inició con 39 puntos pendientes.

El gráfico cubre la primera semana; la línea ideal llega a 0 el 1 de noviembre. La primera línea es el avance ideal, la segunda el avance según Jira (solo historias en *Listo*) y la tercera los puntos cuyo código ya está integrado en `main`.

```mermaid
xychart-beta
    title "Sprint 2 — Burndown (puntos restantes) al 25 oct"
    x-axis ["19 oct", "20 oct", "21 oct", "22 oct", "23 oct", "24 oct", "25 oct"]
    y-axis "Puntos restantes" 0 --> 40
    line [39, 36, 33, 30, 27, 24, 21]
    line [39, 39, 39, 39, 34, 34, 29]
    line [39, 39, 39, 26, 26, 21, 21]
```

| Día    | Ideal | Jira (Listo) | Integrado en `main` | Evento principal |
|--------|------:|-------------:|--------------------:|------------------|
| 19 oct | 39 | 39 | 39 | Planeación del Sprint 2; ajuste de título del login web (#83) |
| 20 oct | 36 | 39 | 39 | Inicio del sprint en Jira; modelo, catálogo de ramos, tarifación y persistencia de HU03 |
| 21 oct | 33 | 39 | 39 | Backend de cotización (#85) e interfaz Android de HU03; EC01 cerrado; PR #87 de la billetera HU07 abierto |
| 22 oct | 30 | 39 | 26 | Android de cotización (#88) y billetera HU07 (#87) integrados en `main` |
| 23 oct | 27 | 34 | 26 | HU07 pasa a *Listo* en Jira |
| 24 oct | 24 | 34 | 21 | Recaudo idempotente HU13 integrado (#89); PR #90 de HU23 abierto |
| 25 oct | 21 | 29 | 21 | Corte de mitad de sprint |

El código integrado va exactamente sobre la línea ideal (21 puntos pendientes el 25 de octubre). El tablero de Jira va 13 puntos por detrás de ese avance porque HU03 y HU13 están integradas pero siguen en *En revisión*.

* * *

## Velocity Chart

```mermaid
xychart-beta
    title "Sprint 2 — Velocidad semana 1 (puntos)"
    x-axis ["Planeado (ideal)", "Listo en Jira", "Integrado en main"]
    y-axis "Puntos" 0 --> 20
    bar [18, 10, 18]
```

| Semana | Puntos planeados | Listo en Jira | Integrado en `main` |
|--------|-----------------:|--------------:|--------------------:|
| Semana 1 (19–25 oct) | 18 | 10 | 18 |
| Semana 2 (26 oct–1 nov) | 21 | — | — |
| **Sprint 2** | **39** | **10 (26%)** | **18 (46%)** |

Como referencia, la velocidad del Sprint 1 fue de 39 puntos, por lo que el compromiso del Sprint 2 es igual a la velocidad demostrada.

* * *

## Value Chart

```mermaid
xychart-beta
    title "Sprint 2 — Valor de negocio acumulado"
    x-axis ["Inicio", "Semana 1 (25 oct)"]
    y-axis "Valor acumulado" 0 --> 35
    line [0, 15]
    line [0, 8]
    line [0, 15]
```

Primera línea: valor planeado a mitad de sprint (15 de 35). Segunda: valor en *Listo* en Jira. Tercera: valor integrado en `main`.

| Historia | Jira | Puntos | Valor | Estado en Jira | Estado del código |
|----------|------|-------:|------:|----------------|-------------------|
| HU03 Cotizar un seguro | BPM-25 | 8 | 7 | En revisión (10/10 subtareas en Listo) | Integrada: backend #85, Android #88 |
| HU07 Billetera digital de pólizas | BPM-31 | 5 | 3 | **Listo** | Integrada: #87 |
| HU13 Recaudo inicial idempotente | BPM-59 | 5 | 5 | **Listo** | Integrada: #89 |
| HU23 Aceptar, pagar y firmar | BPM-26 | 8 | 7 | En revisión | PR #90 abierto; cubre cotizar, aceptar y pagar; falta firma y emisión |
| HU14 Firma electrónica | BPM-60 | 5 | 4 | En curso | Sin código en el repositorio |
| HU12 Generación de la póliza | BPM-61 | 5 | 5 | Por hacer, sin responsable | Sin código en el repositorio |
| HU20 Registro de siniestro | BPM-62 | 3 | 4 | En revisión | Sin código en el repositorio |
| **Total Sprint 2** | | **39** | **35** | **10 pts / 8 de valor en Listo** | **18 pts / 15 de valor integrados** |

* * *

## Release Burndown chart

El alcance de los Sprints 1 y 2 suma 78 puntos.

```mermaid
xychart-beta
    title "Release Burndown — Sprints 1 y 2"
    x-axis ["Inicio Sprint 1", "Cierre Sprint 1", "Mitad Sprint 2"]
    y-axis "Puntos pendientes" 0 --> 80
    line [78, 39, 29]
    line [78, 39, 21]
```

| Momento | Pendiente según Jira | Pendiente según código integrado |
|---------|---------------------:|---------------------------------:|
| Inicio Sprint 1 (5 oct) | 78 | 78 |
| Cierre Sprint 1 (18 oct) | 39 | 39 |
| Mitad Sprint 2 (25 oct) | 29 | 21 |

* * *

## Code Coverage Chart

Medido sobre `main` en el commit `85a7758` (25 de octubre).

| Componente | Pruebas | Cobertura | Cambio frente a Semana 10 |
|------------|--------:|----------:|---------------------------|
| Backend (Pytest) | 467 (0 fallos) | 93% (líneas y ramas) | +129 pruebas; −1 punto |
| Web (Vitest) | 101 (0 fallos) | 97,6% líneas, 90,3% ramas | +37 pruebas; −2,4 puntos en líneas |
| Android (JUnit, `testDebugUnitTest`) | 232 | No medida | — |

Los módulos nuevos del sprint (`cotizaciones`, `pagos`, `polizas`) tienen 100% de cobertura en sus servicios. Las líneas sin cubrir del backend están en `socios` (repositorios y tokens).

* * *

## Escenarios de calidad del sprint

| EC | Jira | Historia | Estado |
|----|------|----------|--------|
| EC01 Cotización embebida en tiempo real | BPM-48 | HU03 | **Listo** (21 oct), con escenario de carga k6 |
| EC03 Campañas masivas de socios | BPM-50 | HU03 | Por hacer, sin responsable |
| EC05 Lanzamiento de nuevos ramos | BPM-52 | HU03 | Por hacer, sin responsable; el catálogo de ramos ya es configurable |

* * *

## Resumen de cumplimiento al corte

| Indicador | Comprometido | Listo en Jira | Integrado en `main` |
|-----------|-------------:|--------------:|--------------------:|
| Historias de usuario | 7 | 1 | 3 |
| Puntos de historia | 39 | 10 (26%) | 18 (46%) |
| Valor de negocio | 35 | 8 (23%) | 15 (43%) |
| Escenarios de calidad | 3 | 1 | 1 |

* * *

## Seguimiento a la retrospectiva del Sprint 1

| Compromiso | Avance en la semana 11 |
|------------|------------------------|
| Trabajar los EC en paralelo con cada HU | Cumplido para EC01, cerrado el mismo día que la HU03 backend. EC03 y EC05 siguen sin iniciar. |
| Distribuir mejor la carga desde la planeación | Parcial. HU12 sigue sin responsable y la cadena HU14 → HU12 → HU23 concentra 18 puntos en la segunda semana. |
| Agilizar la revisión de PR | Cumplido en tiempos: los PR se integraron el mismo día o al día siguiente. Pendiente en formalidad: #83, #86 y #89 se fusionaron sin aprobación registrada. |
| Validar formato, lint, pruebas y cobertura antes de subir | Cumplido: las 18 ejecuciones de CI de la semana pasaron al primer intento, y `main` tiene 467 pruebas de backend y 101 de web en verde. |

* * *

## Riesgos y plan para la semana 12 (26 oct–1 nov)

1. **Cadena de dependencias.** HU14 (firma) bloquea HU12 (póliza), y ambas bloquean el cierre de HU23. Ninguna de las dos tiene código aún. HU14 debe quedar integrada a más tardar el 28 de octubre para dejar margen a HU12 y HU23.
2. **HU12 sin responsable.** Asignarla el lunes 26 de octubre.
3. **HU20 en *En revisión* sin código en el repositorio.** Subir el PR o devolverla a *En curso*.
4. **Estados de Jira desactualizados.** HU03 y HU13 están integradas en `main`; si cumplen su Definition of Done, pasan a *Listo*.
5. **EC03 y EC05** siguen sin iniciar ni responsable.
6. **PR #90.** Tiene la aprobación de Harold y faltan las revisiones de Juan y Fernando. Su lista de verificación (pruebas, pipeline, criterios de aceptación, secretos) está sin marcar, aunque el CI pasó. Incluye 16 archivos de `web/coverage/` que no deberían versionarse.
7. **Higiene del repositorio.** `solventa.db` sigue versionado en la raíz pese al ajuste de `.gitignore` en #86, y los commits del workflow de AWS en `feat/cloud-deployment` no están en `main`.
8. **Revisión de PR.** #83 y #89 se fusionaron sin aprobación registrada. Para el resto del sprint, ningún PR debería fusionarse sin al menos una aprobación.

* * *

## Estrategias DevOps

### Sprint Backlog y asignación por integrante

[Sprint 2 Backlog en Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)

| Historia | Jira | Responsable | Puntos | Estado al 25 oct |
|----------|------|-------------|-------:|------------------|
| HU03 Cotizar un seguro | BPM-25 | Fernando Parra | 8 | En revisión |
| HU07 Billetera digital de pólizas | BPM-31 | Harold Virgüez | 5 | Listo |
| HU13 Recaudo inicial idempotente | BPM-59 | Juan Esteban Herrera | 5 | En revisión |
| HU23 Aceptar cotización, pagar y firmar | BPM-26 | Ana María Solano | 8 | En revisión |
| HU14 Firma electrónica del contrato | BPM-60 | Harold Virgüez | 5 | En curso |
| HU12 Generación y envío de la póliza | BPM-61 | Sin asignar | 5 | Por hacer |
| HU20 Registro estructurado de siniestro | BPM-62 | Ana María Solano | 3 | En revisión |

### Pull requests e integración

Las fechas corresponden a la hora de Colombia.

| PR | Integrante | Trabajo realizado | Aprobación | Fusionado por | Resultado |
|----|-----------|-------------------|------------|---------------|-----------|
| [#83](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/83) | Harold Virgüez | Ajuste del login web (demo) | Sin aprobación registrada | Ana María Solano | Fusionado 19 oct |
| [#84](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/84) | Harold Virgüez | Cierre de sesión con soporte biométrico | Fernando Parra (con comentario de prueba de Touch ID) | Fernando Parra | Fusionado 21 oct |
| [#85](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/85) | Fernando Parra | HU03 — Cotización backend: ramos, tarifación, perfil de riesgo, persistencia, autorización y EC01 | Harold Virgüez | Fernando Parra | Fusionado 21 oct |
| [#86](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/86) | Fernando Parra | Excluir la base SQLite local del repositorio | Sin revisión | Fernando Parra | Fusionado 21 oct |
| [#87](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/87) | Harold Virgüez | HU07 — Billetera digital, certificado con QR y enlace temporal | Juan Esteban Herrera | Juan Esteban Herrera | Fusionado 22 oct |
| [#88](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/88) | Fernando Parra | HU03 — Cotización Android: ramos, formularios dinámicos, resultado e historial | Juan Esteban Herrera | Juan Esteban Herrera | Fusionado 22 oct |
| [#89](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/89) | Juan Esteban Herrera | HU13 — Recaudo inicial idempotente con pasarela simulada y pantalla de pagos web | Sin aprobación registrada | Ana María Solano | Fusionado 24 oct |
| [#90](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/90) | Ana María Solano | HU23 — Cotizar, aceptar y pagar (tarjeta y PSE simulado) en web y Android | Harold Virgüez; pendientes Juan Esteban Herrera y Fernando Parra | — | Abierto |

### Distribución de Pull Requests

| Integrante | Pull requests de la semana |
|------------|----------------------------|
| Ana María Solano | #90 |
| Fernando Parra | #85, #86, #88 |
| Harold Virgüez | #83, #84, #87 |
| Juan Esteban Herrera | #89 |

### Peer review

- **Con aprobación formal de otro integrante:** #84, #85, #87, #88 y el PR abierto #90.
- **Fusionados por otro integrante sin aprobación registrada en GitHub:** #83 y #89.
- **Sin revisión:** #86, un cambio de una línea en `.gitignore` fusionado por su propio autor.

### Ejecución de pruebas

[Estrategia de pruebas](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)

El pipeline (`.github/workflows/ci.yml`) ejecuta Ruff y Pytest con cobertura en cada pull request. Las 18 ejecuciones de CI de la semana (runs #42 a #59) terminaron en verde, tanto en los PR como en los push a `main`.

En la rama `feat/cloud-deployment` se agregó el workflow `aws-infra.yml`, que provisiona el MVP en AWS al hacer push a esa rama. Tuvo 3 ejecuciones el 19 de octubre (una fallida, corregida en la siguiente). Esos 3 commits no están integrados en `main`. En esta semana se agregaron las suites de `cotizaciones`, `pagos` y `billetera`, y el escenario de carga k6 de EC01.

### Documentación técnica agregada

- [`docs/billetera-digital.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/billetera-digital.md) con evidencias en `docs/evidencias/hu07/`.
- [`docs/recaudo-pagos.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/recaudo-pagos.md).

## Tablero del proyecto

[Tablero del Sprint 2 en Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3)

- ### [Sprint 2 Backlog](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)
- ### [Prácticas CI/CD](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Pr%C3%A1cticas-CI-CD)
- ### [Revisión automática de código](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Revisi%C3%B3n-autom%C3%A1tica-de-c%C3%B3digo)
- ### [Estrategia de pruebas](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)
