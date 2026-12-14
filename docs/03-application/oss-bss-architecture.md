# OSS/BSS Architecture — NovaTelco

## 1. Introducción

La arquitectura OSS/BSS de NovaTelco establecerá el modelo tecnológico para integrar las capacidades comerciales, operativas y de gestión de redes de telecomunicaciones.

La evolución de estas plataformas permitirá transitar de modelos operativos tradicionales hacia un ecosistema digital automatizado, basado en TM Forum ODA, eTOM, SID y Open APIs.

El objetivo será habilitar una operación integrada de extremo a extremo, conectando la experiencia del cliente con la administración de productos, servicios, recursos y redes.

## 2. Business Support Systems (BSS)

El dominio BSS soportará las capacidades comerciales y administrativas de NovaTelco.

| Capacidad | Responsabilidad |
|---|---|
| CRM | Gestión de relaciones con clientes. |
| Customer Management | Administración de clientes y cuentas. |
| Product Catalog | Gestión de productos y ofertas. |
| Order Management | Gestión de órdenes comerciales. |
| Billing | Facturación. |
| Revenue Management | Administración de ingresos. |
| Payment Management | Gestión de pagos. |
| Customer Care | Atención al cliente. |

## 3. Operations Support Systems (OSS)

El dominio OSS administrará las capacidades operativas y técnicas de los servicios y recursos de telecomunicaciones.

| Capacidad | Responsabilidad |
|---|---|
| Service Management | Gestión del ciclo de vida de servicios. |
| Service Inventory | Inventario de servicios. |
| Resource Inventory | Inventario de recursos. |
| Fault Management | Gestión de fallas. |
| Performance Management | Monitoreo de desempeño. |
| Network Management | Administración de redes. |
| Service Assurance | Aseguramiento de servicios. |
| Network Orchestration | Automatización de redes. |

## 4. Arquitectura OSS/BSS

El diagrama representa la arquitectura de referencia OSS/BSS de NovaTelco, separando los sistemas comerciales (BSS), la capa de integración y los sistemas operativos (OSS). Para complementar la vista, conviene incorporar los flujos de eventos y la relación entre la gestión comercial, la provisión de servicios y la operación de red.

```mermaid
flowchart TB
    subgraph BSS["Business Support Systems"]
        A["CRM"]
        B["Product Catalog"]
        C["Commerce"]
        D["Order Management"]
        E["Billing & Revenue"]
        F["Customer Care"]
    end

    subgraph Integration["Integration Layer"]
        G["API Management"]
        H["Event Streaming"]
    end

    subgraph OSS["Operations Support Systems"]
        I["Service Order Management"]
        J["Service Inventory"]
        K["Resource Inventory"]
        L["Fault Management"]
        M["Performance Management"]
        N["Network Orchestration"]
    end

    A --> G
    B --> G
    C --> G
    D --> G
    G --> I
    I --> J
    J --> K
    K --> N
    N --> L
    N --> M

    BSS <--> H
    OSS <--> H
```

## 5. Flujo de activación de servicios

```mermaid
sequenceDiagram
    autonumber
    participant BSS
    participant Order as Order Orchestrator
    participant SOM as Service Order Management
    participant Inventory as Resource Inventory
    participant Network as Network Orchestrator
    participant Bus as Event Bus

    BSS->>Order: Product Order Accepted
    Order->>SOM: Create Service Order
    SOM->>Inventory: Validate Resources
    Inventory-->>SOM: Availability Result

    SOM->>Network: Activate Service
    Network->>Network: Configure Resources
    Network-->>SOM: Activation Result

    SOM->>Bus: Service Activation Event
    Bus->>Order: Update Order Status
    Order->>BSS: Product Order Completed
```

## 6. Evolución hacia Autonomous Networks

NovaTelco incorporará progresivamente capacidades de automatización inteligente para mejorar la eficiencia operacional y la disponibilidad de los servicios de telecomunicaciones.

La evolución estará basada en:

- Network Analytics.
- AIOps.
- Fault Prediction.
- Automated Incident Management.
- Intelligent Service Assurance.
- Closed-Loop Automation.
- AI-Driven Network Optimization.

### Flujo de automatización inteligente
El flujo representa el ciclo de automatización inteligente de las operaciones de red de NovaTelco, desde la captura de telemetría hasta la ejecución de acciones correctivas y la retroalimentación continua.
```mermaid
flowchart TD
    A["Network Telemetry"] --> B["Data Ingestion"]
    B --> C["Analytics and Correlation"]
    C --> D["AI Anomaly Detection"]
    D --> E["Recommended Action"]
    E --> F{"Approval Required?"}

    F -->|Yes| G["Human Validation"]
    F -->|No| H["Policy-Based Automation"]

    G --> H
    H --> I["Network Orchestration"]
    I --> J["Validate Network State"]
    J --> K["Feedback Loop"]
    K --> C
```

## 7. Seguridad
La arquitectura de seguridad de NovaTelco establecerá un modelo integral de protección para los dominios OSS/BSS, plataformas de integración, aplicaciones y componentes de infraestructura, basado en un enfoque de Security by Design y Zero Trust Architecture. Este modelo permitirá gestionar de manera centralizada las identidades, controlar los accesos, proteger las comunicaciones y garantizar la trazabilidad de las operaciones mediante políticas de seguridad consistentes. Asimismo, incorporará mecanismos de segregación de dominios, protección de APIs, administración de privilegios, auditoría de cambios, monitoreo continuo y gestión de vulnerabilidades, con el propósito de reducir la superficie de ataque, prevenir accesos no autorizados y fortalecer la capacidad de detección y respuesta ante incidentes. Los controles deberán alinearse con los estándares y marcos de referencia corporativos, particularmente ISO/IEC 27001 y NIST Cybersecurity Framework.
```mermaid
flowchart TB
    A["Security Governance<br/>ISO 27001 / NIST"] --> B["Zero Trust Architecture"]

    B --> C["Identity & Access Management"]
    B --> D["Domain Segmentation"]
    B --> E["Communications Encryption"]
    B --> F["API Security"]

    C --> G["IAM / Authentication / Authorization"]
    C --> H["Privileged Access Management"]

    D --> I["BSS Domain"]
    D --> J["OSS Domain"]
    D --> K["Integration Domain"]
    D --> L["Data & Network Domain"]

    F --> M["API Gateway / TM Forum Open APIs"]

    E --> N["TLS / mTLS / Secure Protocols"]

    H --> O["Privileged Accounts & Administrative Access"]

    I --> P["OSS/BSS Applications"]
    J --> P
    K --> P
    L --> P
    M --> P
    N --> P
    O --> P

    P --> Q["Security Monitoring & Audit"]

    Q --> R["Continuous Monitoring"]
    Q --> S["Change Auditing"]
    Q --> T["Vulnerability Management"]

    R --> U["SIEM / SOC"]
    S --> U
    T --> V["Risk Assessment & Remediation"]

    U --> W["Security Incident Response"]
    V --> W

    W -.-> B
```
| Control de seguridad | Descripción | Aplicación en OSS/BSS |
|---|---|---|
| Zero Trust Architecture | Verificar continuamente cada identidad, dispositivo y solicitud, sin confiar implícitamente en la ubicación o red de origen. | Validación de accesos entre aplicaciones, servicios, usuarios y componentes de red. |
| IAM y gestión de identidades | Centralizar la autenticación, autorización y administración del ciclo de vida de identidades. | Gestión de usuarios, operadores, administradores, aplicaciones y cuentas de servicio. |
| Segregación de dominios | Separar los dominios funcionales, tecnológicos y de seguridad para limitar accesos y movimientos laterales. | Aislamiento de entornos BSS, OSS, integración, datos y operaciones de red. |
| Cifrado de comunicaciones | Proteger la información en tránsito mediante protocolos y mecanismos criptográficos seguros. | Comunicaciones entre APIs, microservicios, plataformas, sistemas legados y componentes OSS/BSS. |
| Protección de APIs | Aplicar autenticación, autorización, validación de solicitudes, control de tráfico y protección contra amenazas. | API Gateway, TM Forum Open APIs e interfaces de integración. |
| Gestión de privilegios (PAM) | Controlar, limitar y supervisar las cuentas privilegiadas y accesos administrativos. | Administración de infraestructura, bases de datos, plataformas cloud y sistemas críticos. |
| Auditoría de cambios | Registrar y mantener trazabilidad de modificaciones sobre configuraciones, aplicaciones e infraestructura. | Cambios en servicios, reglas comerciales, inventarios, configuraciones y componentes de red. |
| Monitoreo continuo | Supervisar eventos, accesos, actividad de usuarios y comportamiento de los sistemas para detectar anomalías. | SIEM, SOC, monitoreo de aplicaciones, infraestructura y operaciones de red. |
| Gestión de vulnerabilidades | Identificar, evaluar, priorizar y remediar vulnerabilidades de manera continua. | Aplicaciones, contenedores, APIs, sistemas operativos, infraestructura cloud y sistemas legados. |

## 8. Indicadores operativos
El desempeño operativo de la arquitectura OSS/BSS de NovaTelco será evaluado mediante un conjunto de indicadores clave (KPIs) orientados a medir la disponibilidad, confiabilidad, eficiencia y capacidad de respuesta de los servicios y procesos de telecomunicaciones. El Mean Time to Repair (MTTR) permitirá medir el tiempo promedio requerido para recuperar un servicio después de una falla, mientras que el Mean Time Between Failures (MTBF) proporcionará información sobre la confiabilidad de los componentes y la frecuencia de interrupciones. El indicador Service Availability medirá la disponibilidad de los servicios tecnológicos y de red, complementándose con SLA Compliance, que permitirá evaluar el cumplimiento de los niveles de servicio comprometidos con clientes y áreas de negocio. Por su parte, Activation Success Rate medirá la proporción de activaciones de servicios completadas satisfactoriamente, mientras que Incident Resolution Time permitirá monitorear la eficiencia en la atención y resolución de incidentes. Asimismo, Automation Rate evaluará el porcentaje de actividades operativas ejecutadas mediante mecanismos automatizados,  **First Contact Resolution** medirá la capacidad de resolver solicitudes e incidencias durante el primer contacto, sin requerir escalaciones adicionales. Estos indicadores deberán contar con fórmulas de cálculo, fuentes de información, responsables, periodicidad de medición y objetivos definidos, permitiendo establecer líneas base, identificar oportunidades de optimización y fortalecer la mejora continua de las operaciones OSS/BSS.

| Indicador | Descripción |
|---|---|
| MTTR | Tiempo medio de recuperación. |
| MTBF | Tiempo medio entre fallas. |
| Service Availability | Disponibilidad de servicios. |
| SLA Compliance | Cumplimiento de acuerdos de servicio. |
| Activation Success Rate | Tasa de éxito de activaciones. |
| Incident Resolution Time | Tiempo de resolución de incidentes. |
| Automation Rate | Porcentaje de tareas automatizadas. |
| First Contact Resolution | Resolución en primer contacto. |

## 9. Resultado esperado

Una arquitectura OSS/BSS integrada, automatizada y preparada para soportar servicios 5G, operaciones inteligentes, experiencias digitales y modelos de operación autónoma.
