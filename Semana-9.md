# Semana 9 — Sprint 1, entrega intermedia

Sprint 1 del Proyecto Final 2: del 5 al 18 de octubre de 2026. Compromiso del sprint: 6 historias, 39 puntos y 28 de valor de negocio. Datos con corte al 10 de octubre.

## Burndown Chart

Al corte quedan 29 de los 39 puntos: el 8 de octubre se cerraron HU10 y HU11 (10 puntos). La línea ideal para esa fecha marca 24, así que el sprint va 5 puntos por detrás.

```mermaid
xychart-beta
    title "Sprint 1 — Burndown (puntos restantes)"
    x-axis ["5 oct", "6 oct", "7 oct", "8 oct", "9 oct", "10 oct"]
    y-axis "Puntos restantes" 0 --> 40
    line [39, 36, 33, 30, 27, 24]
    line [39, 39, 39, 29, 29, 29]
```

Primera línea: ideal. Segunda línea: real.

| Día | Ideal | Real |
|---|---:|---:|
| 5 oct | 39 | 39 |
| 6 oct | 36 | 39 |
| 7 oct | 33 | 39 |
| 8 oct | 30 | 29 |
| 9 oct | 27 | 29 |
| 10 oct | 24 | 29 |

<!-- PENDIENTE: pegar aquí la captura del burndown de Jira (Informes → Gráfico de trabajo pendiente) -->

## Velocity Chart

En la semana 1 se planearon 21 puntos y se completaron 10.

```mermaid
xychart-beta
    title "Sprint 1 — Velocidad por semana (puntos)"
    x-axis ["Semana 1 (5–11 oct)", "Semana 2 (12–18 oct)"]
    y-axis "Puntos" 0 --> 25
    bar [21, 18]
    bar [10, 0]
```

Primera serie: planeado. Segunda serie: completado.

| Semana | Historias planeadas | Puntos planeados | Puntos completados |
|---|---|---:|---:|
| 1 (5–11 oct) | HU19, HU10, HU24, HU01 | 21 | 10 |
| 2 (12–18 oct) | HU11, HU02 | 18 | Por ejecutar |
| **Sprint 1** | 6 historias | **39** | **10** |

HU11 estaba planeada para la semana 2 y se terminó en la semana 1. HU19 y HU24 tienen el código listo y están en pull request; HU01 sigue en curso.

## Value Chart

El valor de negocio se repartió entre las 25 historias del proyecto hasta sumar 100. El Sprint 1 compromete 28; al corte se han entregado 12 (HU10 con 5 y HU11 con 7), frente a 18 planeados para la semana 1.

```mermaid
xychart-beta
    title "Valor de negocio acumulado"
    x-axis ["Inicio", "Semana 1", "Semana 2"]
    y-axis "Valor acumulado" 0 --> 30
    line [0, 18, 28]
    line [0, 12, 12]
```

Primera línea: planeado. Segunda línea: entregado (la semana 2 aún no se ejecuta).

| Historia | Puntos | Valor | Estado |
|---|---:|---:|---|
| HU10 Enriquecimiento con Open Finance / Open Data | 5 | 5 | Listo |
| HU11 Perfil de riesgo y pricing | 5 | 7 | Listo |
| HU19 Registro y autenticación por token | 5 | 5 | En curso |
| HU24 Onboarding técnico de socios | 3 | 4 | En revisión |
| HU01 Registro con verificación biométrica | 8 | 4 | En curso |
| HU02 Inicio de sesión biométrico | 13 | 3 | Por hacer |
| **Total Sprint 1** | **39** | **28** | **12 entregado** |

## Estrategias DevOps

### Sprint Backlog y asignación por integrante

[Sprint 1 Backlog en Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)

| Historia | Jira | Responsable | Puntos | Estado |
|---|---|---|---:|---|
| HU19 Registro y autenticación por token | BPM-54 | Ana María Solano | 5 | En curso |
| HU10 Enriquecimiento con Open Finance / Open Data | BPM-56 | Harold Virgüez | 5 | Listo |
| HU11 Perfil de riesgo y pricing | BPM-57 | Harold Virgüez | 5 | Listo |
| HU24 Onboarding técnico de socios | BPM-76 | Fernando Parra | 3 | En revisión |
| HU01 Registro con verificación biométrica | BPM-22 | Juan Esteban Herrera | 8 | En curso |
| HU02 Inicio de sesión biométrico | BPM-23 | PENDIENTE: asignar | 13 | Por hacer |

Cada historia está desglosada en 10 u 11 subtareas en Jira.

### Commits y pull requests

| Integrante | Commits (5–10 oct) | Pull requests |
|---|---:|---|
| Ana María Solano | 14 | [#66](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/66) HU19, cerrado|
| Fernando Parra | 8 | [#65](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/65) HU24, cerrado|
| Harold Virgüez | 3 | [#63](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/63) HU11 y [#64](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/64) HU10, fusionados |
| Juan Esteban Herrera | 8 | [#67](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/67) HU01, cerrado |

- [Histórico de commits](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/commits/main)
- [Pull requests](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pulls?q=is%3Apr)
- [Contribuciones por integrante](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/graphs/contributors)

### Flujo de trabajo y estrategia de versionamiento

Documento completo: [CONTRIBUTING.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/CONTRIBUTING.md)

- **Ramas:** desarrollo basado en trunk con ramas cortas. `main` es la única rama permanente; cada cambio sale de `main` y vuelve por pull request.
- **Nombre de rama:** `<tipo>/BPM-<número>-<descripción-corta>`, con tipos `feature`, `fix`, `chore` y `docs`. La clave de Jira enlaza la rama con la incidencia.
- **Commits:** Conventional Commits con la clave de Jira, por ejemplo `feat(socios): modelo de datos del socio BPM-141`.
- **Pull requests:** contra `main`, con la plantilla del repositorio, pipeline en verde y al menos una aprobación de otro integrante.
- **Versionamiento:** semántico (`MAYOR.MENOR.PARCHE`) con etiquetas sobre `main`.

| Momento | Versión |
|---|---|
| Cierre del Sprint 1 | `v0.1.0` |
| Cierre del Sprint 2 | `v0.2.0` |
| Cierre del Sprint 3 | `v0.3.0` |
| Entrega final | `v1.0.0` |

### Integración y despliegue continuo

[Prácticas CI/CD](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Prácticas-CI-CD) · [Pipeline `ci.yml`](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/.github/workflows/ci.yml) · [Ejecuciones en GitHub Actions](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/actions/workflows/ci.yml)

El pipeline corre en cada pull request y en cada push a `main`: lint y formato con Ruff, y pruebas del backend con Pytest y cobertura. Los trabajos de web y Android se activan cuando sus proyectos llegan a `main`. El despliegue automático a AWS aún no hace parte del pipeline.

<img width="1230" height="905" alt="image" src="https://github.com/user-attachments/assets/0035c64c-b657-49f5-8ce6-b768654974c7" />

### Ejecución de pruebas

[Estrategia de pruebas](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)

Las pruebas unitarias y de API del backend se ejecutan con Pytest dentro del pipeline, que publica el reporte JUnit y el de cobertura como artefactos de cada ejecución.

<img width="919" height="674" alt="image" src="https://github.com/user-attachments/assets/65e41eff-904e-4d54-a72e-9db95814c9cd" />

### Peer review

Los pull requests #63 y #64 fueron fusionados por una integrante distinta a su autor.

<img width="955" height="133" alt="image" src="https://github.com/user-attachments/assets/76a5e9c6-8040-4bb3-a08f-da52e40e0675" />

<img width="1230" height="702" alt="image" src="https://github.com/user-attachments/assets/bcc75bde-678b-49bd-9231-9d45dc79d6ae" />


### Revisión automática de código

[Revisión automática de código](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Revisión-automática-de-código): Ruff analiza el backend en cada pull request.

## Tablero del proyecto

[Tablero del Sprint 1 en Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3)

## Video con evidencias

[Video Semana 1](https://voicethread.com/myvoice/thread/34541994/197413022)


* ### [Sprint 1 Backlog](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)
* ### [Prácticas CI/CD](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Prácticas-CI-CD)
* ### [Revisión automática de código](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Revisión-automática-de-código)
* ### [Estrategia de pruebas](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)