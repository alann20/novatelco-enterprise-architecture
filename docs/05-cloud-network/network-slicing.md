# Network Slicing Architecture — NovaTelco

## 1. Introducción

La arquitectura Network Slicing de NovaTelco permitirá crear redes lógicas independientes sobre una infraestructura física compartida, proporcionando servicios de conectividad diferenciados de acuerdo con los requisitos de cada segmento de negocio. Su propósito será habilitar una asignación flexible de recursos de red, políticas de calidad de servicio y niveles de aislamiento para clientes empresariales, aplicaciones industriales, servicios IoT y consumidores móviles.

La estrategia estará alineada con las capacidades de 5G Core y los mecanismos de selección, configuración y administración de Network Slices definidos por 3GPP. El modelo considerará el ciclo de vida de cada slice, desde su diseño y creación hasta su activación, monitoreo, optimización y retiro.

## 2. Objetivos arquitectónicos

Network Slicing permitirá ofrecer servicios diferenciados sobre una infraestructura compartida, optimizando el uso de recursos y proporcionando niveles de servicio adecuados a las necesidades de cada consumidor.

- Crear redes lógicas independientes.
- Diferenciar servicios por QoS y SLA.
- Aislar tráfico y recursos de red.
- Soportar servicios empresariales 5G.
- Habilitar conectividad IoT.
- Optimizar asignación de recursos.
- Automatizar aprovisionamiento y operación.
- Integrar slicing con OSS/BSS.
- Facilitar monitoreo y cumplimiento de SLA.
- Habilitar escalamiento dinámico.

## 3. Tipos de Network Slicing

La clasificación de slices permitirá establecer perfiles de servicio diferenciados, de acuerdo con las necesidades de latencia, ancho de banda, disponibilidad, densidad de dispositivos y confiabilidad.

| Tipo de Slice | Características | Casos de uso |
|---|---|---|
| eMBB | Alto ancho de banda y capacidad. | Video, broadband, servicios multimedia. |
| URLLC | Baja latencia y alta confiabilidad. | Automatización industrial, control crítico. |
| mMTC | Conectividad masiva de dispositivos. | IoT, sensores y telemetría. |
| Enterprise Slice | Conectividad dedicada y políticas específicas. | Empresas, campus y redes privadas. |

Estos perfiles representan categorías de servicio de referencia; los parámetros reales deberán definirse mediante ingeniería de red, capacidades disponibles y acuerdos de nivel de servicio.

## 4. Arquitectura de referencia

La arquitectura de Network Slicing integrará las capacidades de 5G Core, RAN, transporte, orquestación y administración de servicios. Cada slice estará asociado con un perfil lógico que definirá sus características de conectividad, políticas, recursos y requisitos de desempeño.

```mermaid
flowchart TB
    subgraph Consumers["Service Consumers"]
        A["Enterprise Customers"]
        B["Industrial IoT"]
        C["Mobile Broadband"]
        D["Critical Applications"]
    end

    subgraph ServiceLayer["Network Slice Services"]
        E["eMBB Slice"]
        F["URLLC Slice"]
        G["mMTC Slice"]
        H["Enterprise Slice"]
    end

    subgraph Orchestration["Slice Management and Orchestration"]
        I["Communication Service Management"]
        J["Network Slice Management"]
        K["Resource Orchestration"]
        L["Policy and SLA Management"]
    end

    subgraph Network["5G Network Infrastructure"]
        M["5G RAN"]
        N["5G Core"]
        O["Transport Network"]
        P["UPF / User Plane"]
    end

    subgraph Infrastructure["Shared Infrastructure"]
        Q["Telco Cloud"]
        R["Kubernetes"]
        S["Compute / Storage / Network"]
        T["Edge Sites"]
    end

    A --> H
    B --> G
    C --> E
    D --> F

    E --> I
    F --> I
    G --> I
    H --> I

    I --> J
    J --> K
    J --> L

    K --> M
    K --> N
    K --> O
    K --> P

    M --> Q
    N --> R
    O --> S
    P --> T
```

## 5. Componentes principales

Los componentes de Network Slicing deberán permitir definir servicios, administrar recursos y garantizar que cada slice mantenga sus políticas de operación. La arquitectura deberá proporcionar mecanismos de supervisión y control sobre el uso de infraestructura compartida.

| Componente | Responsabilidad |
|---|---|
| Communication Service Management | Administración del servicio solicitado. |
| Network Slice Management | Gestión del ciclo de vida del slice. |
| NSSF | Selección de Network Slice. |
| SMF | Gestión de sesiones y selección de UPF. |
| UPF | Procesamiento del tráfico de usuario. |
| PCF | Aplicación de políticas. |
| RAN | Acceso radioeléctrico y configuración asociada. |
| Transport Network | Transporte del tráfico. |
| Resource Orchestrator | Asignación y coordinación de recursos. |
| Assurance | Monitoreo y cumplimiento de SLA. |

## 6. Matriz de perfiles de servicio

Cada perfil de slice deberá contar con requisitos de rendimiento, disponibilidad, aislamiento y seguridad. Los valores específicos deberán establecerse mediante acuerdos de servicio y validaciones técnicas, evitando asumir que todos los perfiles pueden utilizar la misma configuración.

| Atributo | eMBB | URLLC | mMTC | Enterprise |
|---|---|---|---|---|
| Ancho de banda | Alto | Según aplicación | Bajo por dispositivo | Definido por contrato |
| Latencia | Moderada | Muy baja | No prioritaria en general | Según servicio |
| Densidad de dispositivos | Media | Variable | Muy alta | Variable |
| Disponibilidad | Alta | Muy alta | Alta según caso | Según SLA |
| Aislamiento | Lógico | Reforzado | Lógico | Según contrato |
| Prioridad | Throughput | Latencia y confiabilidad | Escala de conexión | Requisitos empresariales |

## 7. Ciclo de vida de un Network Slice

El ciclo de vida comenzará con una solicitud comercial o técnica que definirá el perfil de conectividad requerido. La plataforma validará si la infraestructura dispone de capacidad y si el perfil cumple con las políticas de seguridad y operación. Si las condiciones son satisfactorias, el orquestador aprovisionará los recursos y activará el slice; de lo contrario, se deberá rechazar, rediseñar o programar la solicitud.

```mermaid
flowchart TD
    A["Network Slice Request"] --> B["Define Service Requirements"]
    B --> C["Select Slice Profile"]
    C --> D["Map SLA and QoS Requirements"]

    D --> E["Check Network Capacity"]
    E --> F{"Capacity Available?"}

    F -->|No| G["Capacity Planning / Alternative Design"]
    G --> E

    F -->|Yes| H["Security and Isolation Assessment"]
    H --> I{"Policy Approved?"}

    I -->|No| J["Redesign Slice Configuration"]
    J --> H

    I -->|Yes| K["Allocate Network Resources"]
    K --> L["Configure RAN / Core / Transport"]
    L --> M["Activate Network Slice"]
    M --> N["Monitor Performance and SLA"]

    N --> O{"SLA Violation?"}

    O -->|Yes| P["Optimize Resources / Remediate"]
    P --> N

    O -->|No| Q["Continue Service Operation"]
    Q --> N
```

## 8. Seguridad y aislamiento

La arquitectura deberá garantizar que los slices mantengan los niveles de separación y protección definidos para cada servicio. El aislamiento podrá aplicarse mediante políticas de red, segmentación, control de tráfico, identidad y mecanismos de protección de infraestructura.

| Dominio | Control |
|---|---|
| Slice Isolation | Separación lógica y políticas de acceso. |
| Identity | Autenticación y autorización. |
| Traffic Management | QoS y priorización. |
| Network Security | Firewall y segmentación. |
| Resource Isolation | Cuotas y asignación controlada. |
| Data Protection | Cifrado y protección de información. |
| Monitoring | Detección de anomalías y eventos. |
| Access Control | Políticas por servicio y consumidor. |

## 9. Integración con OSS/BSS

Network Slicing deberá integrarse con los dominios comerciales y operativos para traducir una oferta empresarial en una configuración técnica de red. Product Management definirá los perfiles comerciales, Order Management gestionará las solicitudes y los sistemas OSS coordinarán la asignación, activación y supervisión de los recursos.

| Dominio | Función |
|---|---|
| Product Management | Catálogo de servicios y perfiles de slice. |
| Commerce | Comercialización de ofertas. |
| Order Management | Gestión de solicitudes. |
| Service Management | Administración del servicio. |
| Resource Management | Inventario de recursos. |
| Network Orchestration | Aprovisionamiento del slice. |
| Assurance | Monitoreo de SLA. |
| Billing | Medición y facturación. |

## 10. Indicadores

- Network Slice Availability.
- SLA Compliance.
- Latency per Slice.
- Throughput per Slice.
- Resource Utilization.
- Slice Activation Time.
- Number of Active Slices.
- SLA Violation Rate.
- Isolation Policy Compliance.
- Service Provisioning Success Rate.

## 11. Resultado esperado

Network Slicing permitirá a NovaTelco ofrecer servicios de conectividad diferenciados sobre una infraestructura 5G compartida, habilitando nuevas oportunidades comerciales y modelos de servicio empresarial. La gestión automatizada del ciclo de vida y la integración con OSS/BSS facilitarán la asignación dinámica de recursos, el cumplimiento de SLA y la evolución hacia una red programable y orientada a servicios.
