Sprint 2 del Proyecto Final 2: del 19 de octubre al 1 de noviembre de 2026 (en Jira, *BPM Sprint 2*, iniciado el 20 de octubre).

**Objetivo del sprint:** un cliente puede cotizar un seguro, pagar la prima inicial, firmar electrónicamente y recibir su póliza emitida en un único flujo de compra, consultarla en su billetera digital y registrar un siniestro desde el portal web.

El compromiso del sprint fue de 7 historias de usuario, 39 puntos de historia y 35 puntos de valor de negocio, más los escenarios de calidad EC01, EC03 y EC05.

Al cierre del 1 de noviembre:

- **En Jira** las 7 historias están en *Listo* (39 puntos). De los escenarios de calidad, EC01 y EC05 están en *Listo* y EC03 sigue *Por hacer*.
- **En `main`** están integradas las 7 historias (39 puntos). HU20 entró el 28 de octubre (#98), HU14 el 29 de octubre (#99), y HU23 y HU12 quedaron completas el 1 de noviembre con #100 y #101, esta última 49 minutos antes del cierre del sprint.
- El sprint cierra con 39 de 39 puntos, igual a la velocidad demostrada en el Sprint 1.

* * *

## Burndown Chart

El sprint inició con 39 puntos pendientes.

La primera línea es el avance ideal, la segunda el avance según Jira (solo historias en *Listo*) y la tercera los puntos cuyo código ya está integrado en `main`. La línea ideal llega a 0 el 1 de noviembre.

```mermaid
xychart-beta
    title "Sprint 2 — Burndown (puntos restantes) al 1 nov"
    x-axis ["19 oct", "20 oct", "21 oct", "22 oct", "23 oct", "24 oct", "25 oct", "26 oct", "27 oct", "28 oct", "29 oct", "30 oct", "31 oct", "1 nov"]
    y-axis "Puntos restantes" 0 --&gt; 40
    line [39, 36, 33, 30, 27, 24, 21, 18, 15, 12, 9, 6, 3, 0]
    line [39, 39, 39, 39, 34, 34, 29, 29, 29, 29, 5, 5, 5, 0]
    line [39, 39, 39, 26, 26, 21, 21, 21, 21, 18, 13, 13, 13, 0]
</code></pre></div>
Día | Ideal | Jira (Listo) | Integrado en main | Evento principal
-- | -- | -- | -- | --
19 oct | 39 | 39 | 39 | Planeación del Sprint 2; ajuste de título del login web (#83)
20 oct | 36 | 39 | 39 | Inicio del sprint en Jira; modelo, catálogo de ramos, tarifación y persistencia de HU03
21 oct | 33 | 39 | 39 | Backend de cotización (#85) e interfaz Android de HU03; EC01 cerrado; PR #87 de la billetera HU07 abierto
22 oct | 30 | 39 | 26 | Android de cotización (#88) y billetera HU07 (#87) integrados en main
23 oct | 27 | 34 | 26 | HU07 pasa a Listo en Jira
24 oct | 24 | 34 | 21 | Recaudo idempotente HU13 integrado (#89); PR #90 de HU23 abierto
25 oct | 21 | 29 | 21 | Corte de mitad de sprint; HU13 pasa a Listo en Jira
26 oct | 18 | 29 | 21 | PR #98 de HU20 abierto
27 oct | 15 | 29 | 21 | Sin integraciones
28 oct | 12 | 29 | 18 | HU23 (cotizar, aceptar y pagar, #90) y HU20 (#98) integradas en main; HU12 pasa a En curso
29 oct | 9 | 5 | 13 | HU03, HU23, HU14 y HU20 pasan a Listo en Jira (24 puntos en el día); firma electrónica HU14 integrada (#99)
30 oct | 6 | 5 | 13 | Sin integraciones
31 oct | 3 | 5 | 13 | Sin integraciones
1 nov | 0 | 0 | 0 | Emisión de la póliza (#100) y generación y entrega del documento HU12 (#101) integradas; HU12 pasa a Listo; cierre del sprint

<h3 aria-level="6" style="unicode-bidi: plaintext; color: rgb(191, 191, 191); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(25, 26, 27); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Peer review</h3><ul style="padding-inline-start: 2em; color: rgb(191, 191, 191); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(25, 26, 27); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="unicode-bidi: plaintext;"><strong>Con aprobación formal de otro integrante:</strong><span> </span>#90, #98, #99 y #100.</li><li style="unicode-bidi: plaintext;"><strong>Fusionado sin aprobación registrada en GitHub:</strong><span> </span>#101, fusionado por su propio autor.</li><li style="unicode-bidi: plaintext;">Juan Esteban Herrera aprobó y fusionó 4 de los 5 PR de la semana; las aprobaciones de Harold Virgüez y Fernando Parra fueron una y una, respectivamente.</li></ul><h3 aria-level="6" style="unicode-bidi: plaintext; color: rgb(191, 191, 191); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(25, 26, 27); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Ejecución de pruebas</h3><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; unicode-bidi: plaintext; color: rgb(191, 191, 191); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(25, 26, 27); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199); text-decoration: rgb(72, 160, 199);">Estrategia de pruebas</a></p><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; unicode-bidi: plaintext; color: rgb(191, 191, 191); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(25, 26, 27); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">El pipeline (<code style="font-family: monospace; color: rgb(140, 140, 140); background: none 0% 0% / auto repeat scroll padding-box border-box rgb(38, 38, 38); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">.github/workflows/ci.yml</code>) ejecuta Ruff y Pytest con cobertura en cada pull request y publica sus resultados como artefacto. Las 10 ejecuciones de CI de la semana (runs #60 a #69) terminaron en verde, salvo la #65, cancelada por un nuevo push y reemplazada por la #66. En el Sprint 2 completo (runs #41 a #69) fueron 28 en verde y 1 cancelada.</p><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; unicode-bidi: plaintext; color: rgb(191, 191, 191); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(25, 26, 27); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">El workflow <code style="font-family: monospace; color: rgb(140, 140, 140); background: none 0% 0% / auto repeat scroll padding-box border-box rgb(38, 38, 38); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">aws-infra.yml</code>, que en la semana 11 solo existía en <code style="font-family: monospace; color: rgb(140, 140, 140); background: none 0% 0% / auto repeat scroll padding-box border-box rgb(38, 38, 38); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">feat/cloud-deployment</code>, se integró en <code style="font-family: monospace; color: rgb(140, 140, 140); background: none 0% 0% / auto repeat scroll padding-box border-box rgb(38, 38, 38); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">main</code> con el PR #101 y ahora es una acción manual (<code style="font-family: monospace; color: rgb(140, 140, 140); background: none 0% 0% / auto repeat scroll padding-box border-box rgb(38, 38, 38); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">workflow_dispatch</code>) para provisionar o eliminar el MVP, en lugar de ejecutarse con cada push. No hubo ejecuciones de ese workflow esta semana. Su eliminación también borra el bucket de PDF de pólizas.</p><h3 aria-level="6" style="unicode-bidi: plaintext; color: rgb(191, 191, 191); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(25, 26, 27); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Documentación técnica agregada</h3><ul style="padding-inline-start: 2em; color: rgb(191, 191, 191); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(25, 26, 27); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="unicode-bidi: plaintext;"><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/emision-poliza.md" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199);"><code style="font-family: monospace; color: inherit; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 37, 38); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">docs/emision-poliza.md</code></a><span> </span>(HU12).</li><li style="unicode-bidi: plaintext;"><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/firma-electronica.md" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199);"><code style="font-family: monospace; color: inherit; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 37, 38); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">docs/firma-electronica.md</code></a><span> </span>(HU14).</li><li style="unicode-bidi: plaintext;"><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/compra-web.md" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199);"><code style="font-family: monospace; color: inherit; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 37, 38); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">docs/compra-web.md</code></a><span> </span>(HU23).</li><li style="unicode-bidi: plaintext;"><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/siniestros.md" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199);"><code style="font-family: monospace; color: inherit; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 37, 38); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">docs/siniestros.md</code></a><span> </span>(HU20).</li><li style="unicode-bidi: plaintext;">Actualización de<span> </span><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/DESPLIEGUE.md" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199);"><code style="font-family: monospace; color: inherit; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 37, 38); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">infra/aws/DESPLIEGUE.md</code></a><span> </span>y<span> </span><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/README.md" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199);"><code style="font-family: monospace; color: inherit; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 37, 38); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">infra/aws/README.md</code></a><span> </span>con el bucket de PDF.</li></ul><h2 aria-level="5" style="unicode-bidi: plaintext; color: rgb(191, 191, 191); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(25, 26, 27); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Tablero del proyecto</h2><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; unicode-bidi: plaintext; color: rgb(191, 191, 191); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(25, 26, 27); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a href="https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199); text-decoration: rgb(72, 160, 199);">Tablero del Sprint 2 en Jira</a></p><ul style="padding-inline-start: 2em; color: rgb(191, 191, 191); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(25, 26, 27); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="unicode-bidi: plaintext;"><h3 aria-level="6" style="unicode-bidi: plaintext; margin-top: 0px;"><a href="https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199);">Sprint 2 Backlog</a></h3></li><li style="unicode-bidi: plaintext;"><h3 aria-level="6" style="unicode-bidi: plaintext; margin-top: 0px;"><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Pr%C3%A1cticas-CI-CD" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199);">Prácticas CI/CD</a></h3></li><li style="unicode-bidi: plaintext;"><h3 aria-level="6" style="unicode-bidi: plaintext; margin-top: 0px;"><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Revisi%C3%B3n-autom%C3%A1tica-de-c%C3%B3digo" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199);">Revisión automática de código</a></h3></li><li style="unicode-bidi: plaintext;"><h3 aria-level="6" style="unicode-bidi: plaintext; margin-top: 0px;"><a href="https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas" target="_blank" rel="noopener noreferrer" style="color: rgb(72, 160, 199);">Estrategia de pruebas</a></h3></li></ul><!--EndFragment-->
</body>
</html># Semana 12 — Sprint 2, cierre de sprint

Sprint 2 del Proyecto Final 2: del 19 de octubre al 1 de noviembre de 2026 (en Jira, *BPM Sprint 2*, iniciado el 20 de octubre).

**Objetivo del sprint:** un cliente puede cotizar un seguro, pagar la prima inicial, firmar electrónicamente y recibir su póliza emitida en un único flujo de compra, consultarla en su billetera digital y registrar un siniestro desde el portal web.

El compromiso del sprint fue de 7 historias de usuario, 39 puntos de historia y 35 puntos de valor de negocio, más los escenarios de calidad EC01, EC03 y EC05.

Al cierre del 1 de noviembre:

- **En Jira** las 7 historias están en *Listo* (39 puntos). De los escenarios de calidad, EC01 y EC05 están en *Listo* y EC03 sigue *Por hacer*.
- **En `main`** están integradas las 7 historias (39 puntos). HU20 entró el 28 de octubre (#98), HU14 el 29 de octubre (#99), y HU23 y HU12 quedaron completas el 1 de noviembre con #100 y #101, esta última 49 minutos antes del cierre del sprint.
- El sprint cierra con 39 de 39 puntos, igual a la velocidad demostrada en el Sprint 1.

* * *

## Burndown Chart

El sprint inició con 39 puntos pendientes.

La primera línea es el avance ideal, la segunda el avance según Jira (solo historias en *Listo*) y la tercera los puntos cuyo código ya está integrado en `main`. La línea ideal llega a 0 el 1 de noviembre.

```mermaid
xychart-beta
    title "Sprint 2 — Burndown (puntos restantes) al 1 nov"
    x-axis ["19 oct", "20 oct", "21 oct", "22 oct", "23 oct", "24 oct", "25 oct", "26 oct", "27 oct", "28 oct", "29 oct", "30 oct", "31 oct", "1 nov"]
    y-axis "Puntos restantes" 0 --> 40
    line [39, 36, 33, 30, 27, 24, 21, 18, 15, 12, 9, 6, 3, 0]
    line [39, 39, 39, 39, 34, 34, 29, 29, 29, 29, 5, 5, 5, 0]
    line [39, 39, 39, 26, 26, 21, 21, 21, 21, 18, 13, 13, 13, 0]
Día	Ideal	Jira (Listo)	Integrado en main	Evento principal
19 oct	39	39	39	Planeación del Sprint 2; ajuste de título del login web (#83)
20 oct	36	39	39	Inicio del sprint en Jira; modelo, catálogo de ramos, tarifación y persistencia de HU03
21 oct	33	39	39	Backend de cotización (#85) e interfaz Android de HU03; EC01 cerrado; PR #87 de la billetera HU07 abierto
22 oct	30	39	26	Android de cotización (#88) y billetera HU07 (#87) integrados en main
23 oct	27	34	26	HU07 pasa a Listo en Jira
24 oct	24	34	21	Recaudo idempotente HU13 integrado (#89); PR #90 de HU23 abierto
25 oct	21	29	21	Corte de mitad de sprint; HU13 pasa a Listo en Jira
26 oct	18	29	21	PR #98 de HU20 abierto
27 oct	15	29	21	Sin integraciones
28 oct	12	29	18	HU23 (cotizar, aceptar y pagar, #90) y HU20 (#98) integradas en main; HU12 pasa a En curso
29 oct	9	5	13	HU03, HU23, HU14 y HU20 pasan a Listo en Jira (24 puntos en el día); firma electrónica HU14 integrada (#99)
30 oct	6	5	13	Sin integraciones
31 oct	3	5	13	Sin integraciones
1 nov	0	0	0	Emisión de la póliza (#100) y generación y entrega del documento HU12 (#101) integradas; HU12 pasa a Listo; cierre del sprint
Jira y el código integrado convergen a 0 el 1 de noviembre. El avance se concentró en el tramo final: el 29 de octubre Jira cerró 24 puntos en un solo día, aunque en main todavía faltaban la emisión de la póliza (HU23) y HU12, que sumaban 13 puntos y se integraron el último día.

Velocity Chart

xychart-beta
    title "Sprint 2 — Velocidad semana 2 (puntos)"
    x-axis ["Planeado (ideal)", "Listo en Jira", "Integrado en main"]
    y-axis "Puntos" 0 --> 30
    bar [21, 29, 21]
Semana	Puntos planeados	Listo en Jira	Integrado en main
Semana 1 (19–25 oct)	18	10	18
Semana 2 (26 oct–1 nov)	21	29	21
Sprint 2	39	39 (100%)	39 (100%)
En la semana 2 Jira registró 29 puntos porque, además de los 21 integrados en esa semana, HU03 y HU13 —integradas en la semana 1— pasaron a Listo. La velocidad del Sprint 2 (39 puntos) iguala la del Sprint 1.

Value Chart

xychart-beta
    title "Sprint 2 — Valor de negocio acumulado"
    x-axis ["Inicio", "Semana 1 (25 oct)", "Semana 2 (1 nov)"]
    y-axis "Valor acumulado" 0 --> 35
    line [0, 15, 35]
    line [0, 8, 35]
    line [0, 15, 35]
Primera línea: valor planeado (15 de 35 a mitad de sprint y 35 al cierre). Segunda: valor en Listo en Jira. Tercera: valor integrado en main.

Historia	Jira	Puntos	Valor	Estado en Jira	Estado del código
HU03 Cotizar un seguro	BPM-25	8	7	Listo (29 oct)	Integrada: backend #85, Android #88
HU07 Billetera digital de pólizas	BPM-31	5	3	Listo (23 oct)	Integrada: #87
HU13 Recaudo inicial idempotente	BPM-59	5	5	Listo (25 oct)	Integrada: #89
HU23 Aceptar, pagar y firmar	BPM-26	8	7	Listo (29 oct)	Integrada: cotizar, aceptar y pagar en #90; emisión de la póliza en #100
HU14 Firma electrónica	BPM-60	5	4	Listo (29 oct)	Integrada: #99
HU12 Generación de la póliza	BPM-61	5	5	Listo (1 nov)	Integrada: emisión y PDF en #100; infraestructura y documentación en #101
HU20 Registro de siniestro	BPM-62	3	4	Listo (29 oct)	Integrada: #98
Total Sprint 2		39	35	39 pts / 35 de valor en Listo	39 pts / 35 de valor integrados
Release Burndown chart
El alcance de los Sprints 1 y 2 suma 78 puntos.


xychart-beta
    title "Release Burndown — Sprints 1 y 2"
    x-axis ["Inicio Sprint 1", "Cierre Sprint 1", "Mitad Sprint 2", "Cierre Sprint 2"]
    y-axis "Puntos pendientes" 0 --> 80
    line [78, 39, 29, 0]
    line [78, 39, 21, 0]
Momento	Pendiente según Jira	Pendiente según código integrado
Inicio Sprint 1 (5 oct)	78	78
Cierre Sprint 1 (18 oct)	39	39
Mitad Sprint 2 (25 oct)	29	21
Cierre Sprint 2 (1 nov)	0	0
Code Coverage Chart
Backend medido sobre main en el commit a04857b (1 de noviembre), a partir de los resultados que publica el CI.

Componente	Pruebas	Cobertura	Cambio frente a Semana 11
Backend (Pytest)	650 (0 fallos)	93% (líneas y ramas); 94,4% líneas, 83,8% ramas	+183 pruebas; sin cambio en la cobertura
Web (Vitest)	[PENDIENTE]	[PENDIENTE: líneas y ramas]	[PENDIENTE]
Android (JUnit, testDebugUnitTest)	[PENDIENTE]	[PENDIENTE: o "No medida"]	[PENDIENTE]
Cobertura de los módulos del backend que cambiaron en el sprint (líneas y ramas):

Módulo	Cobertura
siniestros (HU20)	100,0%
polizas (HU12, HU07)	96,3%
firmas (HU14)	94,4%
cotizaciones (HU03)	91,6%
pagos (HU13)	85,5%
El módulo con menor cobertura es infraestructura (62,0%, conexión a la base). Del aporte de HU12 al backend, 52 de las 650 pruebas están en tests/emision (emisión, PDF, descarga, almacenamiento en S3 con respaldo en disco y repositorios).

Escenarios de calidad del sprint
EC	Jira	Historia	Estado
EC01 Cotización embebida en tiempo real	BPM-48	HU03	Listo (21 oct), con escenario de carga k6
EC03 Campañas masivas de socios	BPM-50	HU03	Por hacer, sin responsable
EC05 Lanzamiento de nuevos ramos	BPM-52	HU03	Listo (1 nov), sin responsable [CONFIRMAR: pasó a Listo el 1 de noviembre sin estados intermedios; indicar la evidencia que respalda el cierre]
Resumen de cumplimiento al cierre
Indicador	Comprometido	Listo en Jira	Integrado en main
Historias de usuario	7	7	7
Puntos de historia	39	39 (100%)	39 (100%)
Valor de negocio	35	35 (100%)	35 (100%)
Escenarios de calidad	3	2	1 [CONFIRMAR: EC05]
Seguimiento a la retrospectiva del Sprint 1
Compromiso	Avance al cierre del Sprint 2
Trabajar los EC en paralelo con cada HU	Parcial. EC01 se cerró el mismo día que la HU03 backend. EC05 pasó a Listo el último día [CONFIRMAR evidencia] y EC03 no se inició.
Distribuir mejor la carga desde la planeación	Parcial. HU12 pasó a En curso el 28 de octubre, pero la cadena HU14 → HU12 → HU23 se cerró en los últimos tres días: 24 puntos pasaron a Listo el 29 de octubre y HU12 el 1 de noviembre.
Agilizar la revisión de PR	Cumplido en tiempos: #99 y #100 se integraron el mismo día; #90 y #98 tardaron entre 2 y 4 días. Pendiente en formalidad: #86, #89 y #101 se fusionaron sin aprobación registrada.
Validar formato, lint, pruebas y cobertura antes de subir	Cumplido: de las 10 ejecuciones de CI de la semana, 9 pasaron en verde y 1 fue cancelada por un nuevo push (#65, reemplazada por #66 dos minutos después). main cierra con 650 pruebas de backend en verde.
Retrospectiva del Sprint 2
Qué funcionó	Qué mejorar	Compromisos para el Sprint 3
[PENDIENTE]	[PENDIENTE]	[PENDIENTE]
Riesgos y plan para el Sprint 3 (2–23 nov)
Proveedores simulados. La pasarela de pagos (con PSE), el proveedor de firma (SMS y correo del OTP), el correo de bienvenida y la notificación de la póliza son simulados. Falta conectar los proveedores reales, empezando por un adaptador de correo (SES o SMTP).
Secretos del despliegue en AWS. El stack no define PAGOS_WEBHOOK_SECRET ni FIRMA_OTP_SECRET. El primero es obligatorio para el endpoint de confirmaciones de la pasarela.
PDF de la póliza en S3 sin probar en AWS. El almacenamiento se probó con un S3 simulado y contra un endpoint caído, pero no contra el bucket desplegado. El workflow AWS Infra ahora es manual y necesita los secrets de AWS del repositorio.
Entrega del correo sin reintentos. Si falla el envío, queda pendiente hasta el siguiente intento manual. Requiere una cola con reintentos (SQS, según la arquitectura).
Higiene del repositorio. main sigue versionando solventa.db en la raíz y 28 archivos de web/coverage/, que no deberían versionarse.
Revisión de PR. #86, #89 y #101 se fusionaron sin aprobación registrada, y #100 tiene una sola. #101 se fusionó dos minutos después de abrirse. Para el Sprint 3, ningún PR debería fusionarse sin la aprobación de otro integrante.
EC03 y EC05. EC03 sigue sin responsable ni inicio. EC05 está en Listo sin responsable: confirmar su evidencia.
Vista de pólizas del asesor. El endpoint de descarga ya existe, pero el portal aún no tiene la vista.
Alcance del Sprint 3. [PENDIENTE: objetivo, historias y valor comprometido del BPM Sprint 3, del 2 al 23 de noviembre.]
Estrategias DevOps
Sprint Backlog y asignación por integrante
[Sprint 2 Backlog en Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)

Historia	Jira	Responsable	Puntos	Estado al 1 nov
HU03 Cotizar un seguro	BPM-25	Fernando Parra	8	Listo (29 oct)
HU07 Billetera digital de pólizas	BPM-31	Harold Virgüez	5	Listo (23 oct)
HU13 Recaudo inicial idempotente	BPM-59	Juan Esteban Herrera	5	Listo (25 oct)
HU23 Aceptar cotización, pagar y firmar	BPM-26	Ana María Solano	8	Listo (29 oct)
HU14 Firma electrónica del contrato	BPM-60	Harold Virgüez	5	Listo (29 oct)
HU12 Generación y envío de la póliza	BPM-61	Juan Esteban Herrera	5	Listo (1 nov)
HU20 Registro estructurado de siniestro	BPM-62	Ana María Solano	3	Listo (29 oct)
Pull requests e integración
Las fechas corresponden a la hora de Colombia.

PR	Integrante	Trabajo realizado	Aprobación	Fusionado por	Resultado
[#90](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/90)	Ana María Solano	HU23 — Cotizar, aceptar y pagar (tarjeta y PSE simulado) en web y Android	Harold Virgüez, Juan Esteban Herrera	Juan Esteban Herrera	Fusionado 28 oct 20:10
[#98](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/98)	Ana María Solano	HU20 — Registro estructurado de siniestro asistido o autoservicio	Harold Virgüez, Juan Esteban Herrera	Juan Esteban Herrera	Fusionado 28 oct 20:13
[#99](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/99)	Harold Virgüez	HU14 — Firma electrónica del contrato con OTP, huella del documento y pantalla web	Fernando Parra, Juan Esteban Herrera	Juan Esteban Herrera	Fusionado 29 oct 23:57
[#100](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/100)	Ana María Solano	HU23 — Emisión de la póliza en el flujo de compra; incluye el backend de HU12 (emisión, PDF y almacenamiento en S3 con respaldo en disco)	Juan Esteban Herrera	Juan Esteban Herrera	Fusionado 1 nov 21:16
[#101](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/pull/101)	Juan Esteban Herrera	HU12 — Bucket de PDF y permisos en AWS, workflow AWS Infra manual, log del correo simulado y documentación	Sin aprobación registrada	Juan Esteban Herrera	Fusionado 1 nov 22:41
Distribución de Pull Requests
Integrante	Pull requests de la semana
Ana María Solano	#90, #98, #100
Fernando Parra	— (revisó #99)
Harold Virgüez	#99
Juan Esteban Herrera	#101
Peer review
Con aprobación formal de otro integrante: #90, #98, #99 y #100.
Fusionado sin aprobación registrada en GitHub: #101, fusionado por su propio autor.
Juan Esteban Herrera aprobó y fusionó 4 de los 5 PR de la semana; las aprobaciones de Harold Virgüez y Fernando Parra fueron una y una, respectivamente.
Ejecución de pruebas
[Estrategia de pruebas](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)

El pipeline (.github/workflows/ci.yml) ejecuta Ruff y Pytest con cobertura en cada pull request y publica sus resultados como artefacto. Las 10 ejecuciones de CI de la semana (runs #60 a #69) terminaron en verde, salvo la #65, cancelada por un nuevo push y reemplazada por la #66. En el Sprint 2 completo (runs #41 a #69) fueron 28 en verde y 1 cancelada.

El workflow aws-infra.yml, que en la semana 11 solo existía en feat/cloud-deployment, se integró en main con el PR #101 y ahora es una acción manual (workflow_dispatch) para provisionar o eliminar el MVP, en lugar de ejecutarse con cada push. No hubo ejecuciones de ese workflow esta semana. Su eliminación también borra el bucket de PDF de pólizas.

Documentación técnica agregada
[docs/emision-poliza.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/emision-poliza.md) (HU12).
[docs/firma-electronica.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/firma-electronica.md) (HU14).
[docs/compra-web.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/compra-web.md) (HU23).
[docs/siniestros.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/docs/siniestros.md) (HU20).
Actualización de [infra/aws/DESPLIEGUE.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/DESPLIEGUE.md) y [infra/aws/README.md](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/blob/main/infra/aws/README.md) con el bucket de PDF.
Tablero del proyecto
[Tablero del Sprint 2 en Jira](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3)

[Sprint 2 Backlog](https://proyecto-miso-grupo-11.atlassian.net/jira/software/projects/BPM/boards/3/backlog)
[Prácticas CI/CD](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Pr%C3%A1cticas-CI-CD)
[Revisión automática de código](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Revisi%C3%B3n-autom%C3%A1tica-de-c%C3%B3digo)
[Estrategia de pruebas](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Estrategia-de-pruebas)