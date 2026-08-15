# Estructura de Desglose del Trabajo - EDT - Formato árbol

La EDT contempla el refinamiento de requisitos, el diseño y validación de la arquitectura, la experimentación, la construcción del prototipo de navegación y la preparación de los elementos necesarios para dar inicio al Proyecto Final II.

## EDT general

```mermaid
flowchart TB

    P["1.0 Proyecto Final I - Solventa"]

    P --> A["1.1 Refinamiento de requisitos"]
    P --> B["1.2 Diseño inicial de arquitectura"]
    P --> C["1.3 Diseño detallado de arquitectura<br/>y experimentación"]
    P --> D["1.4 Prueba de concepto y<br/>prototipo de navegación"]
    P --> E["1.5 Validación de arquitectura y definición<br/>del Proyecto Final II"]
    P --> F["1.6 Cierre del Proyecto Final I"]

    classDef proyecto fill:#514B8C,color:#fff,stroke:#373268,stroke-width:3px;
    classDef raiz fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef frente fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef grupo fill:#E2F0D9,color:#000,stroke:#70AD47,stroke-width:1.5px;
    classDef detalle fill:#FFF2CC,color:#000,stroke:#BF9000,stroke-width:1px;

    class P proyecto;
    class A,B,C,D,E,F frente;
```

---

## 1.1 Refinamiento de requisitos

```mermaid
flowchart TB

    A["1.1 Refinamiento de requisitos"]

    A --> A1["1.1.1 Requisitos funcionales priorizados"]
    A --> A2["1.1.2 Requisitos de calidad detallados"]
    A --> A3["1.1.3 Plan general de pruebas"]
    A --> A4["1.1.4 Video explicativo de avance"]

    A2 --> A21["1.1.2.1 Escenario de escalabilidad"]
    A2 --> A22["1.1.2.2 Escenario de latencia"]
    A2 --> A23["1.1.2.3 Escenario de facilidad de modificación"]

    classDef proyecto fill:#514B8C,color:#fff,stroke:#373268,stroke-width:3px;
    classDef raiz fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef frente fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef grupo fill:#E2F0D9,color:#000,stroke:#70AD47,stroke-width:1.5px;
    classDef detalle fill:#FFF2CC,color:#000,stroke:#BF9000,stroke-width:1px;

    class A raiz;
    class A1,A2,A3,A4 grupo;
    class A21,A22,A23 detalle;
```

---

## 1.2 Diseño inicial de arquitectura

```mermaid
flowchart TB

    B["1.2 Diseño inicial de arquitectura"]

    B --> B1["1.2.1 Modelos iniciales de arquitectura"]
    B --> B2["1.2.2 Estilos arquitectónicos seleccionados"]
    B --> B3["1.2.3 Patrones de diseño aplicados"]
    B --> B4["1.2.4 Hipótesis de diseño iniciales"]
    B --> B5["1.2.5 Estrategia inicial de experimentación"]
    B --> B6["1.2.6 Estrategia de pruebas refinada"]
    B --> B7["1.2.7 Video explicativo de avance"]

    B1 --> B11["1.2.1.1 Vista funcional"]
    B1 --> B12["1.2.1.2 Vista de despliegue"]
    B1 --> B13["1.2.1.3 Vista de información"]

    B4 --> B41["1.2.4.1 Hipótesis de escalabilidad"]
    B4 --> B42["1.2.4.2 Hipótesis de latencia"]
    B4 --> B43["1.2.4.3 Hipótesis de facilidad de modificación"]

    B5 --> B51["1.2.5.1 Propósito de los experimentos"]
    B5 --> B52["1.2.5.2 Resultados esperados y<br/>criterios de interpretación"]
    B5 --> B53["1.2.5.3 Tecnología y esfuerzo requerido"]

    classDef proyecto fill:#514B8C,color:#fff,stroke:#373268,stroke-width:3px;
    classDef raiz fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef frente fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef grupo fill:#E2F0D9,color:#000,stroke:#70AD47,stroke-width:1.5px;
    classDef detalle fill:#FFF2CC,color:#000,stroke:#BF9000,stroke-width:1px;

    class B raiz;
    class B1,B2,B3,B4,B5,B6,B7 grupo;
    class B11,B12,B13,B41,B42,B43,B51,B52,B53 detalle;
```

---

## 1.3 Diseño detallado de arquitectura y experimentación

```mermaid
flowchart TB

    C["1.3 Diseño detallado de arquitectura<br/>y experimentación"]

    C --> C1["1.3.1 Modelos detallados de arquitectura"]
    C --> C2["1.3.2 Diseño de comunicación entre componentes"]
    C --> C3["1.3.3 Patrones de diseño detallados"]
    C --> C4["1.3.4 Diseño final de experimentos"]
    C --> C5["1.3.5 Criterios de validación de hipótesis"]
    C --> C6["1.3.6 Video explicativo de avance"]

    C1 --> C11["1.3.1.1 Vista funcional detallada"]
    C1 --> C12["1.3.1.2 Vista de despliegue detallada"]
    C1 --> C13["1.3.1.3 Vista de información detallada"]

    C2 --> C21["1.3.2.1 Flujos de control"]
    C2 --> C22["1.3.2.2 Conectores síncronos"]
    C2 --> C23["1.3.2.3 Conectores asíncronos"]

    C4 --> C41["1.3.4.1 Experimento de escalabilidad"]
    C4 --> C42["1.3.4.2 Experimento de latencia"]
    C4 --> C43["1.3.4.3 Experimento de facilidad de modificación"]

    classDef proyecto fill:#514B8C,color:#fff,stroke:#373268,stroke-width:3px;
    classDef raiz fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef frente fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef grupo fill:#E2F0D9,color:#000,stroke:#70AD47,stroke-width:1.5px;
    classDef detalle fill:#FFF2CC,color:#000,stroke:#BF9000,stroke-width:1px;

    class C raiz;
    class C1,C2,C3,C4,C5,C6 grupo;
    class C11,C12,C13,C21,C22,C23,C41,C42,C43 detalle;
```

---

## 1.4 Prueba de concepto y prototipo de navegación

```mermaid
flowchart TB

    D["1.4 Prueba de concepto y prototipo de navegación"]

    D --> D1["1.4.1 Prueba de concepto para experimentación"]
    D --> D2["1.4.2 Ejecución inicial de experimentos"]
    D --> D3["1.4.3 Resultados preliminares de experimentación"]
    D --> D4["1.4.4 Primera versión del prototipo de navegación"]
    D --> D5["1.4.5 Ajustes preliminares de arquitectura"]
    D --> D6["1.4.6 Video explicativo de avance"]

    D2 --> D21["1.4.2.1 Experimento de escalabilidad"]
    D2 --> D22["1.4.2.2 Experimento de latencia"]
    D2 --> D23["1.4.2.3 Experimento de facilidad de modificación"]

    D4 --> D41["1.4.4.1 Navegación y funcionalidad"]
    D4 --> D42["1.4.4.2 Interacción y experiencia de usuario"]
    D4 --> D43["1.4.4.3 Accesibilidad"]
    D4 --> D44["1.4.4.4 Localización e internacionalización"]

    classDef proyecto fill:#514B8C,color:#fff,stroke:#373268,stroke-width:3px;
    classDef raiz fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef frente fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef grupo fill:#E2F0D9,color:#000,stroke:#70AD47,stroke-width:1.5px;
    classDef detalle fill:#FFF2CC,color:#000,stroke:#BF9000,stroke-width:1px;

    class D raiz;
    class D1,D2,D3,D4,D5,D6 grupo;
    class D21,D22,D23,D41,D42,D43,D44 detalle;
```

---

## 1.5 Validación de arquitectura y definición del Proyecto Final II

```mermaid
flowchart TB

    E["1.5 Validación de arquitectura y definición<br/>del Proyecto Final II"]

    E --> E1["1.5.1 Resultados finales de experimentación"]
    E --> E2["1.5.2 Hipótesis de diseño validadas o refutadas"]
    E --> E3["1.5.3 Modelos de arquitectura ajustados"]
    E --> E4["1.5.4 Prototipo de navegación final"]
    E --> E5["1.5.5 Plan de trabajo del Proyecto Final II"]
    E --> E6["1.5.6 Sprint Backlog del Sprint 1"]
    E --> E7["1.5.7 Video explicativo de avance"]

    E1 --> E11["1.5.1.1 Resultado de escalabilidad"]
    E1 --> E12["1.5.1.2 Resultado de latencia"]
    E1 --> E13["1.5.1.3 Resultado de facilidad de modificación"]

    E4 --> E41["1.5.4.1 Prototipo web"]
    E4 --> E42["1.5.4.2 Prototipo móvil"]

    E5 --> E51["1.5.5.1 Distribución de historias - Sprint 1"]
    E5 --> E52["1.5.5.2 Distribución de historias - Sprint 2"]
    E5 --> E53["1.5.5.3 Distribución de historias - Sprint 3"]

    E6 --> E61["1.5.6.1 Historias de usuario detalladas"]
    E6 --> E62["1.5.6.2 Criterios de aceptación"]

    classDef proyecto fill:#514B8C,color:#fff,stroke:#373268,stroke-width:3px;
    classDef raiz fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef frente fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef grupo fill:#E2F0D9,color:#000,stroke:#70AD47,stroke-width:1.5px;
    classDef detalle fill:#FFF2CC,color:#000,stroke:#BF9000,stroke-width:1px;

    class E raiz;
    class E1,E2,E3,E4,E5,E6,E7 grupo;
    class E11,E12,E13,E41,E42,E51,E52,E53,E61,E62 detalle;
```

---

## 1.6 Cierre del Proyecto Final I

```mermaid
flowchart TB

    F["1.6 Cierre del Proyecto Final I"]

    F --> F1["1.6.1 Sprint Backlog del Sprint 1 - versión final"]
    F --> F2["1.6.2 Evidencias finales del Proyecto Final I"]
    F --> F3["1.6.3 Validación de entregables con el tutor"]
    F --> F4["1.6.4 Preparación del cierre del proyecto"]
    F --> F5["1.6.5 Video de presentación final"]
    F --> F6["1.6.6 Presentación final del Proyecto Final I"]
    F --> F7["1.6.7 Condiciones de inicio del Proyecto Final II"]

    F1 --> F11["1.6.1.1 Historias de usuario revisadas"]
    F1 --> F12["1.6.1.2 Historias de usuario validadas"]
    F1 --> F13["1.6.1.3 Historias seleccionadas para el Sprint 1"]

    classDef proyecto fill:#514B8C,color:#fff,stroke:#373268,stroke-width:3px;
    classDef raiz fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef frente fill:#D9E2F3,color:#000,stroke:#4472C4,stroke-width:2px;
    classDef grupo fill:#E2F0D9,color:#000,stroke:#70AD47,stroke-width:1.5px;
    classDef detalle fill:#FFF2CC,color:#000,stroke:#BF9000,stroke-width:1px;

    class F raiz;
    class F1,F2,F3,F4,F5,F6,F7 grupo;
    class F11,F12,F13 detalle;
```


# Estructura de Desglose del Trabajo - EDT - Formato tabular


Código EDT | Elemento de la EDT
-- | --
1.0 | Proyecto Final I – Solventa
1.1 | Refinamiento de requisitos
1.1.1 | Requisitos funcionales priorizados
1.1.2 | Requisitos de calidad detallados
1.1.2.1 | Escenario de escalabilidad
1.1.2.2 | Escenario de latencia
1.1.2.3 | Escenario de facilidad de modificación
1.1.3 | Plan general de pruebas
1.1.4 | Video explicativo de avance
1.2 | Diseño inicial de arquitectura
1.2.1 | Modelos iniciales de arquitectura
1.2.1.1 | Vista funcional
1.2.1.2 | Vista de despliegue
1.2.1.3 | Vista de información
1.2.2 | Estilos arquitectónicos seleccionados
1.2.3 | Patrones de diseño aplicados
1.2.4 | Hipótesis de diseño iniciales
1.2.4.1 | Hipótesis de escalabilidad
1.2.4.2 | Hipótesis de latencia
1.2.4.3 | Hipótesis de facilidad de modificación
1.2.5 | Estrategia inicial de experimentación
1.2.5.1 | Propósito de los experimentos
1.2.5.2 | Resultados esperados y criterios de interpretación
1.2.5.3 | Tecnología y esfuerzo requerido
1.2.6 | Estrategia de pruebas refinada
1.2.7 | Video explicativo de avance
1.3 | Diseño detallado de arquitectura y experimentación
1.3.1 | Modelos detallados de arquitectura
1.3.1.1 | Vista funcional detallada
1.3.1.2 | Vista de despliegue detallada
1.3.1.3 | Vista de información detallada
1.3.2 | Diseño de comunicación entre componentes
1.3.2.1 | Flujos de control
1.3.2.2 | Conectores síncronos
1.3.2.3 | Conectores asíncronos
1.3.3 | Patrones de diseño detallados
1.3.4 | Diseño final de experimentos
1.3.4.1 | Experimento de escalabilidad
1.3.4.2 | Experimento de latencia
1.3.4.3 | Experimento de facilidad de modificación
1.3.5 | Criterios de validación de hipótesis
1.3.6 | Video explicativo de avance
1.4 | Prueba de concepto y prototipo de navegación
1.4.1 | Prueba de concepto para experimentación
1.4.2 | Ejecución inicial de experimentos
1.4.2.1 | Experimento de escalabilidad
1.4.2.2 | Experimento de latencia
1.4.2.3 | Experimento de facilidad de modificación
1.4.3 | Resultados preliminares de experimentación
1.4.4 | Primera versión del prototipo de navegación
1.4.4.1 | Navegación y funcionalidad
1.4.4.2 | Interacción y experiencia de usuario
1.4.4.3 | Accesibilidad
1.4.4.4 | Localización e internacionalización
1.4.5 | Ajustes preliminares de arquitectura
1.4.6 | Video explicativo de avance
1.5 | Validación de arquitectura y definición del Proyecto Final II
1.5.1 | Resultados finales de experimentación
1.5.1.1 | Resultado de escalabilidad
1.5.1.2 | Resultado de latencia
1.5.1.3 | Resultado de facilidad de modificación
1.5.2 | Hipótesis de diseño validadas o refutadas
1.5.3 | Modelos de arquitectura ajustados
1.5.4 | Prototipo de navegación final
1.5.4.1 | Prototipo web
1.5.4.2 | Prototipo móvil
1.5.5 | Plan de trabajo del Proyecto Final II
1.5.5.1 | Distribución de historias – Sprint 1
1.5.5.2 | Distribución de historias – Sprint 2
1.5.5.3 | Distribución de historias – Sprint 3
1.5.6 | Sprint Backlog del Sprint 1
1.5.6.1 | Historias de usuario detalladas
1.5.6.2 | Criterios de aceptación
1.5.7 | Video explicativo de avance
1.6 | Cierre del Proyecto Final I
1.6.1 | Sprint Backlog del Sprint 1 – versión final
1.6.1.1 | Historias de usuario revisadas
1.6.1.2 | Historias de usuario validadas
1.6.1.3 | Historias seleccionadas para el Sprint 1
1.6.2 | Evidencias finales del Proyecto Final I
1.6.3 | Validación de entregables con el tutor
1.6.4 | Preparación del cierre del proyecto
1.6.5 | Video de presentación final
1.6.6 | Presentación final del Proyecto Final I
1.6.7 | Condiciones de inicio del Proyecto Final II

