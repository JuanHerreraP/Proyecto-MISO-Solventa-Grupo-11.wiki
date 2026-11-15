# Semana 14 — Sprint 3, semana 2 (avance parcial)

Sprint 3 del Proyecto Final 2: del 2 al 22 de noviembre de 2026 (en Jira, *BPM Sprint 3*). Esta página presenta el corte al domingo 15 de noviembre, al terminar la segunda de las tres semanas del sprint.

**Objetivo del sprint:** que el cliente gestione el ciclo de vida completo de su póliza (pagos, renovación, endosos, cancelación e historial), reporte siniestros con evidencia desde el móvil y reciba su indemnización, con acceso offline, notificaciones y asistencia en sitio.

El equipo se comprometió con 12 historias de usuario, 62 puntos de historia y 37 puntos de valor de negocio, además de los escenarios de calidad EC04, EC10 y EC11.

Estado al 15 de noviembre:

- **Jira:** 7 historias están en *Listo*: HU16, HU08, HU15, HU09, HU22, HU25 y HU04. Suman 38 puntos. Esta semana pasaron a *Listo* HU25 (14 nov) y HU04 (15 nov). El escenario EC10 también quedó en *Listo* (15 nov).
- **Código:** las 7 historias están integradas en `main`. Esta semana se integraron HU25 (#111), HU04 y EC10 (#113), la parte Android de HU22 (#114) y la pantalla de perfil en Android (#112).
- **En curso:**
  - HU21, de Juan Esteban Herrera. Su PR #115 tiene dos aprobaciones y falta integrarlo.
  - HU06, de Ana María Solano.
- **Por hacer:** HU18, HU05, HU17, EC04 y EC11.
- **Ritmo:** se han completado 38 de 62 puntos, y la línea ideal marca 40,3. El sprint va 2,3 puntos por detrás de lo esperado. Al cierre de la semana 1 iba 9,4 puntos por delante: esta semana se completaron 10 puntos, frente a 21,7 de la línea ideal.

* * *

## Burndown Chart

El sprint empezó con 62 puntos pendientes. La línea ideal baja 3,1 puntos por día y llega a 0 el 22 de noviembre.

La gráfica tiene tres líneas:

1. El avance ideal.
2. El avance según Jira. Solo cuenta las historias en *Listo*.
3. Los puntos cuyo código ya está integrado en `main`.

```mermaid
xychart-beta
    title "Sprint 3 — Burndown (puntos restantes) al 15 nov"
    x-axis ["2 nov", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15 nov"]
    y-axis "Puntos restantes" 0 --> 65
    line [62, 58.9, 55.8, 52.7, 49.6, 46.5, 43.4, 40.3, 37.2, 34.1, 31, 27.9, 24.8, 21.7]
    line [62, 62, 62, 62, 62, 49, 34, 34, 34, 34, 34, 34, 32, 24]
    line [62, 62, 62, 62, 62, 49, 34, 32, 32, 32, 24, 24, 24, 24]
```

Los días de la semana 1 están en la página de la Semana 13. Así fue la semana 2:

| Día | Ideal | Jira (Listo) | Integrado en `main` | Evento principal |
|-----|------:|-------------:|--------------------:|------------------|
| 9 nov | 40,3 | 34 | 32 | Fernando Parra aprueba e integra el PR #111 de HU25. Fernando abre el PR #112 (perfil en Android) |
| 10 nov | 37,2 | 34 | 32 | HU04 y EC10 se asignan a Harold Virgüez y pasan a *En curso*. Se abre el PR #113 de HU04 |
| 11 nov | 34,1 | 34 | 32 | Juan Esteban Herrera abre el PR #114 (HU22 en Android). HU21 pasa a *En curso*. Juan integra el #112 |
| 12 nov | 31,0 | 34 | 24 | Se integra el #113 (HU04 y EC10), con la aprobación de Juan Esteban Herrera |
| 13 nov | 27,9 | 34 | 24 | No hubo integraciones |
| 14 nov | 24,8 | 32 | 24 | HU25 pasa a *Listo*. HU06 y EC04 se asignan a Ana María Solano y HU06 pasa a *En curso*. Juan abre el PR #115 (HU21). Ana María integra el #114 |
| 15 nov | 21,7 | 24 | 24 | HU04 y EC10 pasan a *Listo*. El #115 recibe su segunda aprobación |

El código integrado se adelantó varios días a Jira. HU25 se integró el 9 de noviembre y pasó a *Listo* el 14. HU04 se integró el 12 y pasó a *Listo* el 15.

Quedan 24 puntos, frente a 21,7 de la línea ideal. Para cerrar el sprint hay que completar 24 puntos en la última semana, más que la velocidad histórica de 19,5 puntos por semana.

* * *

## Velocity Chart

```mermaid
xychart-beta
    title "Sprint 3 — Velocidad por semana (puntos)"
    x-axis ["Sem 1 ideal", "Sem 1 Listo", "Sem 2 ideal", "Sem 2 Listo"]
    y-axis "Puntos" 0 --> 30
    bar [18.6, 28, 21.7, 10]
```

| Periodo | Puntos planeados | Listo en Jira | Integrado en `main` |
|---------|-----------------:|--------------:|--------------------:|
| Sprint 1 (5–18 oct) | 39 | 39 | 39 |
| Sprint 2 (19 oct–1 nov) | 39 | 39 | 39 |
| Sprint 3, semana 1 (2–8 nov) | 18,6 | 28 | 28 |
| Sprint 3, semana 2 (9–15 nov) | 21,7 | 10 | 10 |
| **Sprint 3 al 15 nov** | **62** | **38 (61 %)** | **38 (61 %)** |

En la semana 2 se completaron HU25 (2 puntos) y HU04 (8 puntos). En promedio, el Sprint 3 va en 19 puntos por semana, cerca de los 19,5 de los sprints anteriores. La semana 1 quedó por encima de ese ritmo y la semana 2, por debajo.

* * *

## Value Chart

```mermaid
xychart-beta
    title "Sprint 3 — Valor de negocio acumulado al 15 nov"
    x-axis ["2 nov", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15 nov"]
    y-axis "Valor acumulado" 0 --> 37
    line [0, 1.85, 3.7, 5.55, 7.4, 9.25, 11.1, 12.95, 14.8, 16.65, 18.5, 20.35, 22.2, 24.05]
    line [0, 0, 0, 0, 0, 5, 16, 16, 16, 16, 16, 16, 18, 23]
    line [0, 0, 0, 0, 0, 5, 16, 18, 18, 18, 23, 23, 23, 23]
```

La gráfica tiene tres líneas:

1. El valor planeado: 24,1 de 37 al 15 de noviembre y 37 al cierre.
2. El valor en *Listo* en Jira.
3. El valor integrado en `main`.

| Historia | Jira | Responsable | Puntos | Valor | Estado en Jira | Estado del código |
|----------|------|-------------|-------:|------:|----------------|-------------------|
| HU16 Modificación de coberturas y endosos | BPM-68 | Harold Virgüez | 5 | 2 | **Listo** (7 nov) | Integrada: #102 |
| HU08 Pólizas offline y sincronización | BPM-32 | Fernando Parra | 8 | 3 | **Listo** (7 nov) | Integrada: #104 |
| HU15 Desembolso automatizado de indemnizaciones | BPM-65 | Harold Virgüez | 5 | 5 | **Listo** (8 nov) | Integrada: #106 |
| HU09 Detalle y coberturas de póliza | BPM-34 | Fernando Parra | 5 | 3 | **Listo** (8 nov) | Integrada: backend #105, Android #107 y #108 |
| HU22 Renovar o cancelar póliza | BPM-35 | Juan Esteban Herrera | 5 | 3 | **Listo** (8 nov) | Integrada: backend #110, Android #114 (14 nov) |
| HU25 Historial de transacciones | BPM-72 | Ana María Solano | 2 | 2 | **Listo** (14 nov) | Integrada: #111 (9 nov) |
| HU04 Reportar siniestro con evidencia | BPM-27 | Harold Virgüez | 8 | 5 | **Listo** (15 nov) | Integrada: #113 (12 nov) |
| HU21 Pagar prima de póliza | BPM-36 | Juan Esteban Herrera | 5 | 4 | En curso | PR #115 abierto, con 2 aprobaciones |
| HU06 Prestadores cercanos y asistencia | BPM-30 | Ana María Solano | 8 | 3 | En curso | Sin PR |
| HU18 Cancelación de póliza | BPM-70 | Fernando Parra | 3 | 2 | Por hacer | Sin iniciar |
| HU17 Renovación automática | BPM-69 | Sin asignar | 3 | 3 | Por hacer | Sin iniciar |
| HU05 Notificaciones push | BPM-29 | Sin asignar | 5 | 2 | Por hacer | Sin iniciar |
| **Total Sprint 3** | | | **62** | **37** | **38 pts / 23 de valor en Listo** | **38 pts / 23 de valor integrados** |

Las siete historias cerradas acumulan 23 de los 37 puntos de valor (62 %). La línea ideal marca 24,1, así que en valor el sprint va casi al día. HU04 aportó 5 puntos de valor, la mayor entrega de valor de la semana.

De lo pendiente, la historia de mayor valor es HU21 (4), que solo espera su integración. Le siguen HU06 y HU17, con 3 cada una.

* * *

## Release Burndown chart

El alcance de los Sprints 1, 2 y 3 suma 140 puntos.

```mermaid
xychart-beta
    title "Release Burndown — Sprints 1 a 3"
    x-axis ["Inicio Sprint 1", "Cierre Sprint 1", "Mitad Sprint 2", "Cierre Sprint 2", "Semana 1 Sprint 3", "Semana 2 Sprint 3"]
    y-axis "Puntos pendientes" 0 --> 140
    line [140, 101, 91, 62, 34, 24]
    line [140, 101, 83, 62, 34, 24]
```

| Momento | Pendiente según Jira | Pendiente según código integrado |
|---------|---------------------:|---------------------------------:|
| Inicio Sprint 1 (5 oct) | 140 | 140 |
| Cierre Sprint 1 (18 oct) | 101 | 101 |
| Mitad Sprint 2 (25 oct) | 91 | 83 |
| Cierre Sprint 2 (1 nov) | 62 | 62 |
| Semana 1 Sprint 3 (8 nov) | 34 | 34 |
| Semana 2 Sprint 3 (15 nov) | 24 | 24 |

Van 116 de 140 puntos (83 %) a una semana del cierre del proyecto.

* * *

## Code Coverage Chart

Medido sobre `main` en el commit `175b140`, del 14 de noviembre, después de integrar el #114. La comparación es contra el corte de la Semana 13, que se midió en el commit `72b4727`.

| Componente | Pruebas | Cobertura | Cambio frente a Semana 13 |
|------------|--------:|----------:|---------------------------|
| Backend (Pytest) | 1.002 (0 fallos) | 93,8 % (líneas y ramas): 95,0 % líneas, 85,9 % ramas | +289 pruebas; +0,1 puntos en líneas y +1,3 en ramas |
| Web (Vitest) | 277 en 34 archivos (0 fallos) | 88,18 % líneas, 77,94 % ramas | +70 pruebas; −6,7 puntos en líneas y −4,7 en ramas |
| Android (JUnit, `testDebugUnitTest`) | 438 casos `@Test` | No medida | +115 casos |

En el backend, la cobertura de ramas superó por primera vez el 85 %. HU04 aporta 61 pruebas nuevas entre servicio, API y repositorio de evidencias. Además, sus pruebas de migración subieron `infraestructura/database.py` de 65,4 % a 79,7 %.

Cobertura de los módulos del backend que cambiaron en la semana (líneas y ramas):

| Módulo | Cobertura |
|--------|----------:|
| `siniestros` (HU04: evidencias, idempotencia y auditoría) | 97,3 % |
| `api/evidencias_siniestro.py` (HU04) | 85,7 % |
| `polizas/historial.py` y `polizas/vistas_historial.py` (HU25) | 100 % |
| `api/historial_poliza.py` (HU25) | 97,5 % |
| `infraestructura/database.py` | 79,7 % |
| `pagos/repositorio.py` (modificado por HU25) | 56,9 % |

En conjunto, los 19 archivos del backend que cambiaron en la semana tienen 92,7 % de cobertura. El más bajo es `pagos/repositorio.py`, con 56,9 %.

En la web, la cobertura bajó por código que entró sin pruebas:

- `AsesorRegistrationPage.tsx`: 2,9 % de líneas.
- `services/condicion-parametrica.ts`: 0 %.
- `HomePage.tsx`: 59,8 % de líneas y 55,2 % de ramas.

Los dos primeros llegaron con el PR #109 (registro asistido por el asesor, 8 de noviembre). `HomePage.tsx` cambió con ese PR y con el #111 (HU25).

Cobertura de ramas de las páginas web señaladas en la retrospectiva del Sprint 2 y de las páginas nuevas:

| Página | Líneas | Ramas |
|--------|-------:|------:|
| `PagosPage` | 95,0 % | 64,3 % |
| `FirmaPage` | 87,6 % | 73,4 % |
| `PolizasPage` | 90,4 % | 75,6 % |
| `ConsultaHistorialContractualPage` (HU25, nueva) | 94,7 % | 76,0 % |
| `HistorialPolizaPage` (HU25, nueva) | 95,3 % | 85,1 % |
| `ProfilePage` (perfil, nueva) | 85,0 % | 60,0 % |

* * *

## Escenarios de calidad del sprint

| EC | Jira | Historia relacionada | Responsable | Estado |
|----|------|----------------------|-------------|--------|
| EC04 Procesamiento de eventos paramétricos masivos | BPM-51 | HU15 (desembolso paramétrico) | Ana María Solano (desde el 14 nov) | Por hacer |
| EC10 Integridad y trazabilidad de pólizas y evidencias de siniestros | BPM-84 | HU04 | Harold Virgüez | **Listo** (15 nov) |
| EC11 Conmutación automática ante falla de una zona | BPM-85 | Infraestructura AWS | Sin asignar | Por hacer |

EC10 es el primer escenario del sprint que se cierra con evidencia, y se probó así:

- **Huella en el servidor:** el backend calcula el SHA-256 de cada evidencia.
- **Archivos inmutables:** las evidencias se guardan una sola vez y no se pueden modificar ni borrar.
- **Verificación en cada descarga:** se alteró a mano un archivo guardado. Al descargarlo, el backend respondió `409 EVIDENCIA_ALTERADA` y no lo entregó.
- **Bitácora de auditoría:** cada carga, consulta y falla de integridad quedó registrada con autor, rol, IP y fecha.

La evidencia está en [`docs/evidencias/hu04/README.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu04/README.md) y en el PR #113.

* * *

## Resumen de avance al 15 de noviembre

| Indicador | Comprometido | Ideal al 15 nov | Listo en Jira | Integrado en `main` |
|-----------|-------------:|----------------:|--------------:|--------------------:|
| Historias de usuario | 12 | – | 7 | 7 |
| Puntos de historia | 62 | 40,3 (65 %) | 38 (61 %) | 38 (61 %) |
| Valor de negocio | 37 | 24,1 (65 %) | 23 (62 %) | 23 (62 %) |
| Escenarios de calidad | 3 | – | 1 | 1 |

Para la última semana quedan 24 puntos y 14 de valor:

- **HU21** (5): en curso, con el PR #115 aprobado.
- **HU06** (8): en curso, sin PR.
- **HU18** (3): asignada a Fernando Parra, sin iniciar.
- **HU05** (5) y **HU17** (3): sin responsable.
- **EC04** y **EC11**: escenarios de calidad pendientes.

* * *

## Seguimiento a la retrospectiva del Sprint 2

| Compromiso | Avance al 15 de noviembre |
|------------|---------------------------|
| 1. Activar la protección de `main`: al menos una aprobación de otro integrante y el CI en verde. Nadie fusiona su propio PR. | **Parcial.** `main` sigue sin regla de protección en GitHub. En la práctica, los 4 PR integrados esta semana tuvieron la aprobación de otro integrante antes del merge. Tres los fusionó alguien distinto al autor: #111, #112 y #114. El #113 lo fusionó su autor, con la aprobación previa de Juan Esteban Herrera. |
| 2. Rotar los revisores. | **Cumplido.** Revisaron los cuatro integrantes: Fernando Parra (#111), Harold Virgüez (#112, #114 y #115), Juan Esteban Herrera (#113) y Ana María Solano (#114 y #115). |
| 3. Terminar la última historia dos días antes del cierre y pasar cada historia a *Listo* al fusionar su PR. | **Parcial.** HU25 pasó a *Listo* cinco días después de su merge y HU04, tres días después. La primera parte se mide al cierre: la última historia debe integrarse a más tardar el 20 de noviembre. |
| 4. Asignar responsable a cada escenario de calidad desde la planeación y cerrarlo con evidencia en Jira. | **Parcial.** EC10 quedó cerrado con evidencia y EC04 ya tiene responsable. EC11 sigue sin responsable. |
| 5. Recuperar la cobertura de ramas de la web a 85 % o más. | **Retroceso.** Bajó de 82,64 % a 77,94 % por código web que entró sin pruebas: registro asistido (#109) y HU25 (#111). `PagosPage` (64,3 %), `FirmaPage` (73,4 %) y `PolizasPage` (75,6 %) siguen igual. |

* * *

## Observaciones de la semana 2

| Qué funcionó | Qué mejorar | Acciones para la semana 3 |
|--------------|-------------|---------------------------|
| **HU04 y HU25 completas.** Se integraron y pasaron a *Listo*, con 10 puntos y 7 de valor.<br><br>**Primer escenario de calidad cerrado.** EC10 quedó en *Listo* con evidencia de integridad y auditoría.<br><br>**Revisión entre pares en todos los PR.** Ningún PR se integró sin la aprobación de otro integrante, y revisaron los cuatro integrantes.<br><br>**CI en verde.** Las 8 ejecuciones de la semana pasaron.<br><br>**HU22 completa en Android.** El #114 llevó la renovación y la cancelación al detalle de la póliza.<br><br>**Cobertura del backend.** 1.002 pruebas y 85,9 % en ramas. | **Velocidad.** Se completaron 10 puntos frente a 21,7 de la línea ideal, y el sprint quedó 2,3 puntos por detrás.<br><br>**Jira atrasado frente al código.** HU25 y HU04 tardaron entre tres y cinco días en pasar a *Listo* después del merge.<br><br>**Cobertura web.** Las ramas bajaron a 77,94 % por código sin pruebas.<br><br>**Protección de `main`.** Sigue sin configurarse en GitHub, y el #113 lo fusionó su autor.<br><br>**Historias sin responsable.** HU05 y HU17 (8 puntos) y EC11 siguen sin asignar a una semana del cierre. | 1. Integrar el PR #115 y pasar HU21 a *Listo* el mismo día.<br>2. Asignar HU05, HU17 y EC11 el lunes 16 de noviembre.<br>3. Abrir los PR de HU06 y HU18 a más tardar el 19 de noviembre, para integrar todo antes del 20.<br>4. Pasar cada historia a *Listo* el mismo día de su merge.<br>5. Agregar pruebas a `AsesorRegistrationPage`, `condicion-parametrica` y `HomePage` para recuperar la cobertura web.<br>6. Activar la protección de `main` en GitHub. |

* * *

## Estrategias DevOps

### Sprint Backlog y asignación por integrante

[Sprint 3 Backlog en Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)

| Historia | Jira | Responsable | Puntos | Estado al 15 nov |
|----------|------|-------------|-------:|------------------|
| HU16 Modificación de coberturas y endosos | BPM-68 | Harold Virgüez | 5 | Listo |
| HU08 Pólizas offline y sincronización | BPM-32 | Fernando Parra | 8 | Listo |
| HU15 Desembolso automatizado de indemnizaciones | BPM-65 | Harold Virgüez | 5 | Listo |
| HU09 Detalle y coberturas de póliza | BPM-34 | Fernando Parra | 5 | Listo |
| HU22 Renovar o cancelar póliza | BPM-35 | Juan Esteban Herrera | 5 | Listo |
| HU25 Historial de transacciones | BPM-72 | Ana María Solano | 2 | Listo |
| HU04 Reportar siniestro con evidencia | BPM-27 | Harold Virgüez | 8 | Listo |
| HU21 Pagar prima de póliza | BPM-36 | Juan Esteban Herrera | 5 | En curso |
| HU06 Prestadores cercanos y asistencia | BPM-30 | Ana María Solano | 8 | En curso |
| HU18 Cancelación de póliza | BPM-70 | Fernando Parra | 3 | Por hacer |
| HU17 Renovación automática | BPM-69 | Sin asignar | 3 | Por hacer |
| HU05 Notificaciones push | BPM-29 | Sin asignar | 5 | Por hacer |

| Escenario de calidad | Jira | Responsable | Estado al 15 nov |
|----------------------|------|-------------|------------------|
| EC04 | BPM-51 | Ana María Solano | Por hacer |
| EC10 | BPM-84 | Harold Virgüez | Listo |
| EC11 | BPM-85 | Sin asignar | Por hacer |

### Pull requests e integración

Las fechas están en hora de Colombia. Las aprobaciones son las revisiones registradas en GitHub. Quien integra es quien hizo el merge.

| PR | Autor del trabajo | Trabajo realizado | Aprobado por | Integrado por | Resultado |
|----|-------------------|-------------------|--------------|---------------|-----------|
| [#111](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/111) | Ana María Solano | HU25: historial detallado de transacciones y movimientos contractuales (web y móvil) | Fernando Parra | Fernando Parra | Fusionado 9 nov 07:24 |
| [#112](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/112) | Fernando Parra | Perfil y cuenta en Android; estilo de la barra de navegación | Harold Virgüez | Juan Esteban Herrera | Fusionado 11 nov 21:11 |
| [#113](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/113) | Harold Virgüez | HU04 y EC10: reporte de siniestro con fotos, video, ubicación y borrador offline; huella SHA-256 y bitácora de auditoría, con evidencias | Juan Esteban Herrera | Harold Virgüez | Fusionado 12 nov 09:53 |
| [#114](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/114) | Juan Esteban Herrera | HU22: renovar y cancelar la póliza desde el detalle en Android | Harold Virgüez y Ana María Solano | Ana María Solano | Fusionado 14 nov 23:24 |
| [#115](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/115) | Juan Esteban Herrera | HU21: pagar la prima de la póliza | Ana María Solano y Harold Virgüez | – | Abierto, pendiente de integrar |

### Distribución de Pull Requests

| Integrante | Pull requests de la semana | Revisiones hechas |
|------------|----------------------------|-------------------|
| Ana María Solano | #111 | #114, #115 |
| Fernando Parra | #112 | #111 |
| Harold Virgüez | #113 | #112, #114, #115 |
| Juan Esteban Herrera | #114, #115 | #113 |

### Peer review

- **Aprobación de otro integrante:** los 5 PR de la semana la tienen. El #114 y el #115 tienen dos aprobaciones.
- **Integrados por alguien distinto al autor:** #111 (Ana María → Fernando), #112 (Fernando → Juan) y #114 (Juan → Ana María).
- **Integrado por su autor:** #113 (Harold), después de la aprobación de Juan Esteban Herrera.
- **Protección de `main`:** la rama sigue sin regla de protección ni ruleset en GitHub. La aprobación previa se cumplió por acuerdo del equipo, no porque GitHub la exigiera.

### Ejecución de pruebas

[Estrategia de pruebas](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)

El pipeline (`.github/workflows/ci.yml`) corre en cada pull request y en cada integración a `main`:

- **Backend:** Ruff y Pytest con cobertura.
- **Web:** Vitest con cobertura.

Publica los resultados como artefacto. Esta semana hubo 8 ejecuciones, de la #89 a la #96, y todas pasaron:

| Run | Origen | Resultado |
|-----|--------|-----------|
| #89 | Fusión de #111 (HU25) en `main` | Exitosa |
| #90 | PR #112 | Exitosa |
| #91 | PR #113 (HU04) | Exitosa |
| #92 | PR #114 (HU22 Android) | Exitosa |
| #93 | Fusión de #112 en `main` | Exitosa |
| #94 | Fusión de #113 en `main` | Exitosa |
| #95 | PR #115 (HU21) | Exitosa |
| #96 | Fusión de #114 en `main` | Exitosa |

El corte de la Semana 13 terminó en la ejecución #81. Las ejecuciones #82 a #88, todas del 8 de noviembre, pasaron, excepto la #82, que se canceló porque la reemplazó la #83 un minuto después. Ese mismo día, la ejecución manual #6 del workflow `AWS Infra` falló. Esta semana no se ejecutó.

### Documentación técnica agregada

- [`docs/siniestros-evidencias.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/siniestros-evidencias.md) (HU04 y EC10).
- [`docs/evidencias/hu04/README.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/evidencias/hu04/README.md) (prueba manual de HU04 y EC10).
- [`docs/historial-poliza.md`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/historial-poliza.md) (HU25).

## Vídeo entrega parcial Sprint 3

[Vídeo entrega semana 14](PENDIENTE-ENLACE)
