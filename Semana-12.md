# Semana 12: cierre del Sprint 2 (1 de noviembre de 2026)

**Periodo del sprint:** 19 de octubre al 1 de noviembre de 2026.

## Objetivo del sprint

Permitir que un cliente cotice, pague, firme y reciba su póliza, consulte su billetera digital y registre un siniestro.

**Compromiso:** 7 historias de usuario, 39 puntos de historia y 35 de valor de negocio.

## Avance al cierre

Las 7 historias comprometidas están integradas en `main`.

| Historia | Jira | Puntos | Estado | Integración |
| --- | --- | --- | --- | --- |
| HU03 Cotizar un seguro | BPM-25 | 8 | Listo | `main` |
| HU07 Consultar billetera digital | BPM-31 | 5 | Listo | `main` |
| HU13 Procesamiento del recaudo inicial | BPM-59 | 5 | Listo | `main` |
| HU14 Firma electrónica del contrato | BPM-60 | 5 | Listo | PR #99 |
| HU23 Aceptar cotización, pagar y firmar | BPM-26 | 8 | Listo | PR #90 y PR #100 |
| HU20 Registro estructurado de siniestro | BPM-62 | 3 | Listo | PR #98 |
| HU12 Generación instantánea y envío del documento de la póliza | BPM-61 | 5 | Listo | PR #101 |


- **Puntos de historia:** 39 de 39 integrados en `main` y en *Listo* en Jira. [PENDIENTE: confirmar contra el burndown de Jira al cierre.]
- **Valor de negocio:** [PENDIENTE: valor integrado de 35 comprometidos. En la semana 11 eran 15 de 35 con HU03, HU07 y HU13; falta el valor de HU14, HU12, HU23 y HU20.]
- **Burndown:** [PENDIENTE: imagen o tabla del burndown al cierre.]

## Escenarios de calidad

| Escenario | Estado |
| --- | --- |
| EC01 | Listo |
| EC03 | [PENDIENTE: estado y responsable] |
| EC05 | [PENDIENTE: estado y responsable] |

## Pruebas y cobertura

| Componente | Pruebas | Cobertura |
| --- | --- | --- |
| Backend | [PENDIENTE: total en `main` al cierre] | [PENDIENTE] |
| Web | [PENDIENTE] | [PENDIENTE: líneas y ramas] |
| Android | [PENDIENTE] | [PENDIENTE: o "sin medir"] |

Referencia de la semana 11: backend 467 pruebas y 93 % de cobertura, web 101 pruebas con 97,6 % de líneas y 90,3 % de ramas, Android 232 pruebas sin medir cobertura.

- **Aporte de HU12:** 52 pruebas de backend (emisión, PDF, descarga, almacenamiento, repositorios) y 8 de web (pantalla de firma y descarga).
- **Verificaciones manuales de HU12:** flujo completo (cotizar, pagar, firmar, descargar) con la aplicación real y una base temporal, también con S3 sin respuesta; el PDF se revisó visualmente; `cfn-lint` sin errores sobre las plantillas.
- **CI de la semana:** [PENDIENTE: estado de los pipelines al cierre.]
- **Prueba conocida que falla en Windows:** `test_entrypoint_materializa_secretos_y_codifica_password` comprueba permisos de archivo `0o600`. No está relacionada con las historias del sprint.

## Pull requests del sprint

| PR | Contenido | Estado | Aprobaciones |
| --- | --- | --- | --- |
| #85 | BPM-25: cotizar seguro desde el móvil | Fusionado | [PENDIENTE] |
| #86 | Corrección de autenticación | Fusionado | [PENDIENTE] |
| #90 | HU23: aceptar, pagar y firmar | Fusionado | [PENDIENTE] |
| #98 | HU20: registro estructurado de siniestro asistido | Fusionado | [PENDIENTE] |
| #99 | HU14: firma electrónica (BPM-60) | Fusionado | [PENDIENTE] |
| #100 | HU23 con la emisión de la póliza (incluye los commits de HU12) | Fusionado | [PENDIENTE] |
| [PENDIENTE] | HU12: infraestructura de AWS (bucket de PDF y workflow) | [PENDIENTE] | [PENDIENTE] |

## Riesgos

**Resueltos desde la semana 11**
- La cadena HU14 → HU12 → HU23 quedó integrada completa.
- HU20, que estaba en revisión sin código en el repositorio, se fusionó con el PR #98.
- HU12 tiene responsable y está integrada.

**Siguen abiertos**
- `web/coverage/` sigue versionado en `main`, y aparece un archivo `solventa.db` en la raíz del repositorio. [PENDIENTE: confirmar y decidir quién lo retira.]
- El workflow de AWS y los cambios de infraestructura de HU12 viven en `feat/hu12-generacion-documento` hasta que se fusione su PR.
- Revisión de los PR del sprint: [PENDIENTE: indicar si alguno se fusionó sin aprobación registrada, como #83 y #89 en la semana 11.]

**Nuevos**
- Proveedor de firma (SMS y correo del OTP), correo de bienvenida y notificación son simulados: no hay envío real.
- El stack de AWS no define `PAGOS_WEBHOOK_SECRET` ni `FIRMA_OTP_SECRET`. El primero es obligatorio para el endpoint de confirmaciones de la pasarela.
- El almacenamiento en S3 se probó con un S3 simulado y contra un endpoint caído, pero no contra un bucket real desplegado.
- Si falla el envío del correo no hay reintento automático. Requiere una cola (SQS, según la arquitectura).

## Asignación por integrante

| Integrante | Historias |
| --- | --- |
| [PENDIENTE] | [PENDIENTE: completar con la asignación de Jira] |

## Retrospectiva

- **Qué funcionó:** [PENDIENTE]
- **Qué mejorar:** [PENDIENTE]
- **Acuerdos para el siguiente sprint:** [PENDIENTE]

## Siguiente paso

- [PENDIENTE: alcance y fechas del siguiente sprint o del cierre del proyecto final.]
- Adaptador real de correo (SES o SMTP) y de firma electrónica.
- Secretos de pagos y firma en el stack de AWS.
- Cola con reintentos para la entrega de correos.
- Vista de pólizas del asesor en el portal (el endpoint ya permite la descarga).
- [PENDIENTE: EC03 y EC05.]