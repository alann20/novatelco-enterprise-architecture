# 5G Core Architecture — NovaTelco

## 1. Introducción

La arquitectura 5G Core de NovaTelco definirá los componentes funcionales, interfaces y mecanismos de operación necesarios para soportar servicios móviles de quinta generación bajo un modelo cloud-native y basado en Service-Based Architecture (SBA). Su propósito será proporcionar una red móvil flexible, escalable y programable, capaz de soportar comunicaciones de alta velocidad, baja latencia, conectividad masiva de dispositivos y servicios empresariales diferenciados.

El diseño tomará como referencia los principios y especificaciones del 3GPP para 5G System, incorporando separación entre plano de control y plano de usuario, funciones de red desacopladas, APIs de servicios y mecanismos de orquestación. La implementación deberá considerar interoperabilidad, seguridad, disponibilidad, movilidad y evolución de los servicios.

## 2. Objetivos arquitectónicos

La arquitectura 5G Core estará orientada a habilitar una infraestructura de red moderna y programable, que permita ofrecer servicios diferenciados a consumidores, empresas y dispositivos conectados.

- Implementar una arquitectura 5G Core cloud-native.
- Adoptar Service-Based Architecture.
- Separar Control Plane y User Plane.
- Habilitar Network Slicing.
- Soportar movilidad y gestión de sesiones.
- Facilitar integración con RAN y transporte.
- Habilitar servicios empresariales y privados.
- Integrar funciones de red con Kubernetes.
- Incorporar automatización y observabilidad.
- Garantizar seguridad y resiliencia.

## 3. Principios de arquitectura 5G

Los principios arquitectónicos permitirán mantener modularidad, interoperabilidad y capacidad de evolución en las funciones del núcleo de red. La arquitectura deberá soportar la evolución independiente de sus componentes, el escalamiento por demanda y la separación de responsabilidades entre señalización, control y transporte de datos.

| Principio | Descripción |
|---|---|
| Service-Based Architecture | Comunicación entre funciones mediante servicios. |
| Control / User Plane Separation | Separación de control y tráfico de usuario. |
| Cloud-Native | Funciones desplegadas como CNFs. |
| Stateless Design | Minimizar estado local cuando corresponda. |
| Network Slicing | Segmentación lógica de servicios. |
| Automation First | Gestión automatizada del ciclo de vida. |
| Zero Trust | Seguridad basada en identidad y contexto. |
| Resilience | Alta disponibilidad y recuperación. |

## 4. Arquitectura de referencia 5G Core

La arquitectura de referencia estará compuesta por funciones de red especializadas que colaboran para gestionar el registro de dispositivos, autenticación, movilidad, sesiones y transferencia de tráfico. Las funciones del plano de control utilizarán interfaces basadas en servicios para intercambiar información, mientras que el plano de usuario se encargará del encaminamiento y procesamiento del tráfico de datos.

```mermaid
flowchart TB
    UE["User Equipment (UE)"] --> RAN["5G Radio Access Network"]
    RAN --> AMF["AMF"]
    RAN --> UPF["UPF"]

    subgraph ControlPlane["5G Control Plane"]
        AMF["Access and Mobility Management Function"]
        SMF["Session Management Function"]
        AUSF["Authentication Server Function"]
        UDM["Unified Data Management"]
        UDR["Unified Data Repository"]
        PCF["Policy Control Function"]
        NRF["Network Repository Function"]
        NSSF["Network Slice Selection Function"]
        NEF["Network Exposure Function"]
    end

    AMF <--> SMF
    AMF <--> AUSF
    AMF <--> UDM
    UDM <--> UDR
    SMF <--> PCF
    AMF <--> NRF
    SMF <--> NRF
    AMF <--> NSSF
    NEF <--> ControlPlane

    subgraph UserPlane["5G User Plane"]
        UPF["User Plane Function"]
        DN["Data Network / Internet / Enterprise"]
    end

    SMF --> UPF
    UE --> RAN
    UPF --> DN

    subgraph Management["Management and Orchestration"]
        OAM["5G OAM"]
        NFVO["Network Function Orchestrator"]
        K8S["Kubernetes / Telco Cloud"]
    end

    OAM -.-> ControlPlane
    OAM -.-> UserPlane
    NFVO -.-> K8S
    K8S -.-> ControlPlane
    K8S -.-> UserPlane
```

## 5. Funciones principales del 5G Core

Cada Network Function tendrá una responsabilidad específica dentro del núcleo de red. La interacción entre ellas permitirá gestionar la conectividad, seguridad, movilidad, políticas y sesiones de los dispositivos conectados.

| Función | Responsabilidad |
|---|---|
| AMF | Registro, acceso y movilidad. |
| SMF | Gestión de sesiones PDU. |
| UPF | Procesamiento y encaminamiento del tráfico de usuario. |
| AUSF | Autenticación de suscriptores. |
| UDM | Administración de datos de suscripción. |
| UDR | Repositorio unificado de datos. |
| PCF | Administración de políticas. |
| NRF | Descubrimiento y registro de funciones. |
| NSSF | Selección de Network Slices. |
| NEF | Exposición controlada de capacidades de red. |

## 6. Flujo de registro de un dispositivo

El procedimiento de registro permite que un dispositivo establezca su identidad y acceso a la red 5G. El dispositivo inicia la solicitud a través de la RAN, que la entrega a AMF. Esta función coordina la autenticación mediante AUSF y UDM, consulta las políticas y condiciones aplicables y determina si el dispositivo puede registrarse. Si la validación es satisfactoria, se completa el registro y se habilita el acceso a los servicios autorizados.

```mermaid
sequenceDiagram
    autonumber
    participant UE as User Equipment
    participant RAN as 5G RAN
    participant AMF
    participant AUSF
    participant UDM
    participant PCF

    UE->>RAN: Registration Request
    RAN->>AMF: Forward Registration
    AMF->>AUSF: Authentication Request
    AUSF->>UDM: Retrieve Subscription Data
    UDM-->>AUSF: Subscriber Information
    AUSF-->>AMF: Authentication Result

    alt Authentication Successful
        AMF->>UDM: Retrieve Access Subscription
        UDM-->>AMF: Subscription Profile
        AMF->>PCF: Request Policy Association
        PCF-->>AMF: Policy Decision
        AMF-->>RAN: Registration Accept
        RAN-->>UE: Registration Complete
    else Authentication Failed
        AMF-->>RAN: Registration Reject
        RAN-->>UE: Access Denied
    end
```

## 7. Establecimiento de sesión PDU

El establecimiento de una sesión PDU permitirá que un dispositivo obtenga conectividad hacia una red de datos o servicio empresarial. SMF administrará la sesión, consultará las políticas y seleccionará el UPF adecuado de acuerdo con los requisitos del servicio, la ubicación y las condiciones de red.

```mermaid
sequenceDiagram
    autonumber
    participant UE
    participant AMF
    participant SMF
    participant PCF
    participant UPF
    participant DN as Data Network

    UE->>AMF: PDU Session Establishment Request
    AMF->>SMF: Forward Session Request
    SMF->>PCF: Request Session Policy
    PCF-->>SMF: Policy Rules
    SMF->>UPF: Configure User Plane
    UPF-->>SMF: UPF Ready
    SMF-->>AMF: Session Configuration
    AMF-->>UE: PDU Session Accept
    UE->>UPF: User Data Traffic
    UPF->>DN: Forward Traffic
```

## 8. Seguridad y resiliencia

La seguridad del núcleo 5G deberá proteger la identidad de los suscriptores, las interfaces entre funciones de red, la señalización y el tráfico de usuario. Se implementarán controles de autenticación, autorización, segmentación y protección de interfaces, además de mecanismos de alta disponibilidad y recuperación para funciones críticas.

| Dominio | Control |
|---|---|
| Subscriber Identity | Protección de identidad y autenticación. |
| Network Functions | Autenticación y autorización entre funciones. |
| Service Interfaces | TLS y protección de APIs. |
| User Plane | Segmentación y políticas de tráfico. |
| Infrastructure | Hardening y protección de CNFs. |
| Signaling | Validación y control de señalización. |
| Availability | Redundancia y recuperación. |
| Monitoring | Detección de anomalías y auditoría. |

## 9. Integración con OSS/BSS

El 5G Core deberá integrarse con las plataformas OSS/BSS para conectar los servicios comerciales con las capacidades de red. Los procesos de gestión de órdenes, activación de servicios, inventario, políticas y aseguramiento deberán mantener trazabilidad entre la oferta comercial y la configuración de red.

| Dominio | Integración |
|---|---|
| Product Management | Definición de ofertas 5G. |
| Order Management | Solicitudes de activación. |
| Service Management | Gestión del ciclo de vida del servicio. |
| Resource Management | Inventario de recursos de red. |
| Network Orchestration | Configuración de funciones. |
| Billing | Medición y facturación. |
| Assurance | Supervisión de servicios y SLA. |

## 10. Indicadores

- 5G Core Availability.
- Registration Success Rate.
- PDU Session Establishment Success Rate.
- User Plane Throughput.
- Control Plane Latency.
- Session Drop Rate.
- Handover Success Rate.
- Network Function Availability.
- Service SLA Compliance.

## 11. Resultado esperado

La arquitectura 5G Core permitirá a NovaTelco establecer una plataforma de red programable y cloud-native, preparada para soportar servicios móviles avanzados, conectividad empresarial y casos de uso de baja latencia. La modularidad de sus funciones y la integración con Telco Cloud, Kubernetes y OSS/BSS facilitarán la evolución hacia servicios 5G diferenciados y operaciones de red automatizadas.
