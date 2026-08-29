# 1. Vista funcional general

## Descripción

La vista funcional general muestra cómo se divide Solventa en componentes y cómo estos colaboran para atender el portal web, la aplicación Android y los sistemas de socios.

Los tres canales ingresan mediante un API Gateway. Desde allí, las solicitudes se dirigen al BFF Web, al BFF Móvil o al componente de Distribución y Socios. Estos componentes utilizan los mismos servicios de dominio para evitar duplicar las reglas de cotización, perfilamiento, suscripción, pólizas, pagos y siniestros.

**Diagrama**
```mermaid
classDiagram
    direction TB

    class SocioDistribucion {
        +String idSocio
        +String nombre
        +String categoria
        +Double comisionPorcentaje
        +Boolean activo
    }

    class ClienteAsegurado {
        +String idCliente
        +String nombreCompleto
        +String tipoIdentificacion
        +String numeroIdentificacion
        +String correoElectronico
        +String numeroCelular
        +String hashHuellaBiometrica
        +DateTime fechaRegistro
    }

    class ConsentimientoHabeasData {
        +String idConsentimiento
        +String idCliente
        +DateTime fechaOtorgado
        +DateTime fechaVencimiento
        +String ambitosAutorizadosJson
        +String estadoConsentimiento
    }

    class PerfilRiesgoIndividual {
        +String idPerfil
        +String idCliente
        +String idConsentimiento
        +String clasificacionRiesgo
        +Integer puntajeRiesgo
        +String señalesOpenFinanceCifradas
        +String señalesOpenDataCifradas
        +DateTime fechaCalculo
    }

    class Cotizacion {
        +String idCotizacion
        +String idSocio
        +String idCliente
        +String idPerfil
        +Double primaCalculada
        +String codigoRamo
        +String coberturasSolicitadasJson
        +DateTime fechaCreacion
        +String estado
    }

    class Suscripcion {
        +String idSuscripcion
        +String idCotizacion
        +String dictamenSuscripcion
        +DateTime fechaEvaluacion
        +String justificacionExplicable
        +String evaluadorResponsable
    }

    class Poliza {
        +String numeroPoliza
        +String idSuscripcion
        +DateTime fechaEmision
        +DateTime inicioVigencia
        +DateTime finVigencia
        +String estadoContrato
    }

    class Endoso {
        +String idEndoso
        +String numeroPoliza
        +DateTime fechaEndoso
        +String tipoModificacion
        +String coberturasAjustadasJson
        +String estado
    }

    class Factura {
        +String idFactura
        +String numeroPoliza
        +Double valorTotal
        +DateTime fechaEmision
        +DateTime fechaVencimiento
        +String estadoPago
    }

    class Recaudo {
        +String idRecaudo
        +String idFactura
        +Double valorPagado
        +String claveIdempotencia
        +String idTransaccionPasarela
        +DateTime fechaPago
        +String estadoTransaccion
    }

    class Siniestro {
        +String radicadoSiniestro
        +String numeroPoliza
        +DateTime fechaOcurrencia
        +String descripcionHechos
        +Double estimacionDañosPreliminar
        +String tipoSiniestro
        +String estadoSiniestro
    }

    class EvidenciaDigital {
        +String idEvidencia
        +String radicadoSiniestro
        +String urlArchivoSeguro
        +String metadataGeoetiquetado
        +DateTime fechaCarga
        +String tipoArchivo
    }

    class EventoExterno {
        +String idEvento
        +String fuenteProveedor
        +String tipoEvento
        +Double parametroMedido
        +Double umbralDefinido
        +DateTime fechaEvento
        +String numeroPolizaAfectada
    }

    class Indemnizacion {
        +String idIndemnizacion
        +String radicadoSiniestro
        +Double valorIndemnizado
        +String cuentaDestinoTokenizada
        +String idTransaccionDispersora
        +DateTime fechaDispersión
        +String estadoPago
    }

    class Notificacion {
        +String idNotificacion
        +String idCliente
        +String tipoCanal
        +String contenidoCifrado
        +DateTime fechaEnvio
        +String estadoEntrega
    }

    %% Relaciones de Dominio Lineales y Limpias
    SocioDistribucion "1" --> "*" Cotizacion : Origina
    ClienteAsegurado "1" --> "*" ConsentimientoHabeasData : Otorga
    ConsentimientoHabeasData "1" --> "1" PerfilRiesgoIndividual : Habilita
    PerfilRiesgoIndividual "1" --> "1" Cotizacion : Alimenta
    ClienteAsegurado "1" --> "*" Cotizacion : Solicita

    Cotizacion "1" --> "0..1" Suscripcion : Se evalua en
    Suscripcion "1" --> "1" Poliza : Emite
    Poliza "1" --> "*" Endoso : Registra cambios con
    Poliza "1" --> "*" Factura : Ampara cobros de
    Factura "1" --> "*" Recaudo : Liquidada por

    Poliza "1" --> "*" Siniestro : Registra reclamacion de
    Siniestro "1" --> "*" EvidenciaDigital : Soportado por
    Siniestro "1" --> "0..1" Indemnizacion : Genera pago de

    EventoExterno "1" --> "0..1" Siniestro : Gatilla automaticamente
    ClienteAsegurado "1" --> "*" Notificacion : Recibe
```

### [Patrón 1: API Gateway para centralizar el acceso](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-1:-API-Gateway-para-centralizar-el-acceso)
### [Patrón 2: Backend for Frontend para web y Android](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-2:-Backend-for-Frontend-para-web-y-Android)
### [Patrón 3: Puertos y Adaptadores](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-3:-Puertos-y-Adaptadores)

---

# 2. Vista funcional móvil

## Descripción

La vista funcional móvil muestra cómo se organizan los componentes de la aplicación Android y cómo se comunican con los servicios de Solventa.

La aplicación utiliza capacidades locales como cámara, GPS, biometría, notificaciones y almacenamiento offline. Las operaciones en línea ingresan mediante el API Gateway y son atendidas por el BFF Móvil.

Cuando no existe conexión, la información se guarda localmente y se sincroniza automáticamente al recuperar el acceso a internet.

```mermaid
flowchart TD

    ApiGW["API Gateway"]
    BFF_Movil["BFF Móvil"]

    subgraph AppMovil["App Móvil Nativa (Android)"]
        UI["Interfaz de Usuario"]

        subgraph OnDevice["Capacidades locales (on-device)"]
            Cam["Cámara"]
            GPS["Geolocalización / GPS"]
            Bio["Biometría (Face ID / Touch ID)"]
            Push["Notificaciones push"]
        end

        DB_Off["Almacenamiento local (modo offline)"]
        Sync["Sincronizador offline"]
    end

    UI --> OnDevice
    UI --> DB_Off
    DB_Off --> Sync

    UI -->|"operación en línea"| ApiGW
    Sync -.->|"sincroniza al reconectar"| ApiGW
    ApiGW --> BFF_Movil

    Cam -.->|"evidencia de siniestro"| BFF_Movil
    GPS -.->|"asistencia y prestadores cercanos"| BFF_Movil
    Bio -.->|"onboarding y autenticación"| BFF_Movil
    Push -.->|"aviso de pago / estado de siniestro"| BFF_Movil

    classDef canal fill:#eef2f8,stroke:#5b6b8c,stroke-width:1.5px,color:#233047;
    classDef ondevice fill:#f4f7fb,stroke:#7c8aa8,stroke-width:1.5px,color:#2d3752;
    classDef gateway fill:#eaf1fb,stroke:#3866a3,stroke-width:1.5px,color:#173252;

    class UI,DB_Off,Sync canal;
    class Cam,GPS,Bio,Push ondevice;
    class ApiGW,BFF_Movil gateway;

```


### [Patrón 4: Offline-First con sincronización](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-4:-Offline%E2%80%90First-con-sincronización)

---


# 3. Vista de despliegue

## Descripción

La vista de despliegue muestra dónde se ejecutan los componentes de Solventa y cómo se comunican dentro de AWS.

El portal web y Android ingresan por el API Gateway. Los BFF y servicios de dominio se ejecutan en ECS Fargate, mientras PostgreSQL, Redis y SNS/SQS soportan persistencia, caché y mensajería.

La infraestructura se distribuye en varias zonas de disponibilidad para mejorar la continuidad y permitir el escalamiento automático.