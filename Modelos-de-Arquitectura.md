# 1. Vista funcional general

## Descripción

La vista funcional general muestra cómo se divide Solventa en componentes y cómo estos colaboran para atender el portal web, la aplicación Android y los sistemas de socios.

Los tres canales ingresan mediante un API Gateway. Desde allí, las solicitudes se dirigen al BFF Web, al BFF Móvil o al componente de Distribución y Socios. Estos componentes utilizan los mismos servicios de dominio para evitar duplicar las reglas de cotización, perfilamiento, suscripción, pólizas, pagos y siniestros.

**diagrama de la vista funcional general**.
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
---
### [Patrón 1: API Gateway para centralizar el acceso](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-1:-API-Gateway-para-centralizar-el-acceso)
### [Patrón 2: Backend for Frontend para web y Android](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-2:-Backend-for-Frontend-para-web-y-Android)
### [Patrón 3: Puertos y Adaptadores](https://github.com/JuanHerreraP/Proyecto-MISO-Solventa-Grupo-11/wiki/Patrón-3:-Puertos-y-Adaptadores)




