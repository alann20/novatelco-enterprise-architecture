# Enterprise Architecture Baseline — NovaTelco

## 1. Introducción

La arquitectura Baseline de NovaTelco documentará el estado actual de las capacidades empresariales, procesos, aplicaciones, información, infraestructura y controles tecnológicos existentes.

El objetivo será establecer una referencia arquitectónica As-Is que permita comprender el ecosistema tecnológico, identificar dependencias, evaluar limitaciones y determinar las brechas que deberán atenderse para alcanzar la arquitectura objetivo.

La Baseline será desarrollada mediante levantamiento de información, entrevistas con stakeholders, análisis de sistemas, revisión de integraciones, inventarios tecnológicos y evaluación de capacidades operativas.

**Nota de modelado:** En ausencia de inventarios técnicos y evidencias de implementación, este documento establece una estructura de evaluación y una línea base de referencia para NovaTelco. Los componentes específicos deberán validarse durante el Architecture Assessment; no representan tecnologías cuya implementación actual se haya confirmado.

## 2. Objetivos

- Documentar el estado actual de la arquitectura empresarial.
- Identificar sistemas, aplicaciones y plataformas existentes.
- Entender los flujos de información y las integraciones.
- Evaluar la infraestructura y los entornos tecnológicos.
- Identificar riesgos, dependencias y deuda técnica.
- Evaluar la madurez de los dominios arquitectónicos.
- Establecer una referencia para el análisis de brechas.

## 3. Alcance de evaluación

| Dominio | Elementos evaluados |
|---|---|
| Business Architecture | Capacidades, procesos, organización y KPIs. |
| Data Architecture | Fuentes, modelos, bases de datos, calidad y gobierno. |
| Application Architecture | Aplicaciones, servicios, integraciones y APIs. |
| Technology Architecture | Infraestructura, redes, plataformas y middleware. |
| Security Architecture | IAM, seguridad de aplicaciones, infraestructura y datos. |
| AI Architecture | Modelos, soluciones de IA y automatización existentes. |

## 4. Baseline de arquitectura de negocio

La evaluación del dominio de negocio permitirá identificar las capacidades que soportan la operación de telecomunicaciones y su nivel de madurez.

| Dominio | Capacidad | Elementos de evaluación |
|---|---|---|
| Strategy | Strategic Planning | Planeación y gestión de objetivos. |
| Customer | Customer Management | Gestión de clientes y experiencia. |
| Product | Product Management | Catálogo y ciclo de vida de productos. |
| Commerce | Order Management | Ventas y procesamiento de órdenes. |
| Service | Service Management | Activación y administración de servicios. |
| Resource | Resource Management | Gestión de recursos de red. |
| Operations | Operations Management | Monitoreo e incidentes. |
| Enterprise | Enterprise Management | Finanzas, recursos humanos y gobierno. |

### 4.1 Evaluación de procesos

Se utilizará TM Forum eTOM para clasificar los procesos empresariales e identificar duplicidades, actividades manuales y oportunidades de automatización.

| Dimensión | Evaluación |
|---|---|
| Process Documentation | Existencia de documentación. |
| Process Ownership | Responsables definidos. |
| Process Integration | Integración entre procesos. |
| Process Automation | Nivel de automatización. |
| Process Performance | Existencia de KPIs. |

## 5. Baseline de arquitectura de datos

La evaluación de datos identificará cómo se generan, almacenan, integran, transforman, consumen y gobiernan los activos de información.

| Capacidad | Elementos de evaluación |
|---|---|
| Data Sources | OSS/BSS, CRM, ERP y sistemas de red. |
| Data Integration | ETL, ELT, APIs y streaming. |
| Data Storage | Bases relacionales, NoSQL y repositorios analíticos. |
| Data Modeling | Modelos físicos, lógicos y conceptuales. |
| Data Governance | Ownership, stewardship y políticas. |
| Data Quality | Reglas, métricas y controles. |
| Data Analytics | BI, reporting y analítica avanzada. |
| Data Security | Clasificación, cifrado y acceso. |

### 5.1 Modelo de flujo de información actual

```mermaid
flowchart TD
    A["OSS / BSS Systems"] --> D["Integration Layer"]
    B["CRM / ERP"] --> D
    C["Network Systems"] --> D
    D --> E["Data Processing"]
    E --> F["Operational Databases"]
    E --> G["Analytical Repositories"]
    F --> H["Business Applications"]
    G --> I["BI and Reporting"]
    H --> J["Business Users"]
    I --> J
```

*El diagrama representa un patrón de referencia para evaluar los flujos existentes, no una topología confirmada.*

## 6. Baseline de arquitectura de aplicaciones

Se elaborará un inventario de aplicaciones empresariales para identificar funciones, propietarios, tecnologías, dependencias e integraciones.

| Categoría | Aplicaciones o sistemas de referencia | Evaluación |
|---|---|---|
| OSS | Fault, Performance, Configuration Management | Funcionalidad y cobertura. |
| BSS | Billing, Charging, Order Management | Integración y modernización. |
| CRM | Customer Relationship Management | Visión unificada del cliente. |
| ERP | Enterprise Resource Planning | Integración financiera y administrativa. |
| Digital Channels | Web, Mobile, Self-Service | Experiencia omnicanal. |
| Integration | ESB, API Gateway, Middleware | Acoplamiento e interoperabilidad. |
| Analytics | BI and Reporting Platforms | Capacidades analíticas. |
| AI | ML and GenAI Applications | Madurez y gobierno de IA. |

### 6.1 Evaluación de integración

| Dimensión | Aspecto a evaluar |
|---|---|
| API Management | Catálogo, seguridad y versionamiento. |
| Messaging | Integración síncrona y asíncrona. |
| Event Streaming | Eventos y procesamiento en tiempo real. |
| Data Exchange | Contratos y formatos de intercambio. |
| Legacy Integration | Dependencias con sistemas heredados. |

## 7. Baseline de arquitectura tecnológica

Se evaluará la infraestructura que soporta los servicios empresariales y digitales.

| Dominio | Componentes de referencia | Aspectos de evaluación |
|---|---|---|
| Cloud | AWS, Azure, GCP o infraestructura privada | Madurez y gobierno. |
| Compute | Virtual Machines, Bare Metal | Capacidad y utilización. |
| Containers | Docker, Kubernetes | Orquestación y madurez. |
| Storage | Object, Block, File Storage | Rendimiento y disponibilidad. |
| Networking | VPC, VLAN, VPN, Firewalls | Segmentación y conectividad. |
| Middleware | API Gateway, ESB, Message Brokers | Integración y operación. |
| DevOps | CI/CD, Repositories | Automatización de despliegues. |
| Monitoring | Logging, Metrics, Tracing | Observabilidad. |
| Backup | Backup and Disaster Recovery | Recuperación y continuidad. |

## 8. Baseline de seguridad

La evaluación de seguridad permitirá identificar los controles existentes y las brechas de protección.

| Dominio | Controles evaluados |
|---|---|
| IAM | Identidades, roles, autenticación y autorización. |
| Network Security | Firewalls, segmentación y protección perimetral. |
| Data Security | Cifrado, clasificación y protección. |
| Application Security | SAST, DAST y gestión de vulnerabilidades. |
| Cloud Security | CSPM, configuración y protección de workloads. |
| Secrets Management | Gestión de credenciales y secretos. |
| Security Operations | SIEM, SOC y respuesta a incidentes. |
| AI Security | Protección de modelos, prompts y agentes. |

## 9. Baseline de inteligencia artificial

Se identificarán las soluciones de IA existentes y su nivel de madurez operacional.

| Capacidad | Aspecto de evaluación |
|---|---|
| Machine Learning | Modelos y pipelines de entrenamiento. |
| MLOps | Registro, despliegue y monitoreo de modelos. |
| Generative AI | Aplicaciones basadas en LLMs. |
| RAG | Recuperación y fundamentación de información. |
| Agentic AI | Agentes, herramientas y ejecución de tareas. |
| LLMOps | Evaluación, seguridad y monitoreo de LLMs. |
| AI Governance | Inventario, riesgos y aprobación de sistemas. |
| AI FinOps | Costos de inferencia y consumo. |

## 10. Evaluación de madurez arquitectónica

NovaTelco utilizará un modelo de madurez de cinco niveles para evaluar las capacidades de cada dominio.

| Nivel | Nombre | Características |
|---|---|---|
| L1 | Initial | Procesos informales y dependientes de personas. |
| L2 | Developing | Procesos documentados parcialmente. |
| L3 | Defined | Capacidades estandarizadas y gobernadas. |
| L4 | Managed | Capacidades medidas y optimizadas. |
| L5 | Optimized | Mejora continua y automatización avanzada. |

### 10.1 Matriz de evaluación

| Dominio | Madurez actual | Madurez objetivo | Brecha |
|---|---|---|---|
| Business Architecture | Por evaluar | L4 | Por determinar |
| Data Architecture | Por evaluar | L4 | Por determinar |
| Application Architecture | Por evaluar | L4 | Por determinar |
| Technology Architecture | Por evaluar | L4 | Por determinar |
| Security Architecture | Por evaluar | L4 | Por determinar |
| AI Architecture | Por evaluar | L4 | Por determinar |

*Los niveles actuales deberán determinarse mediante evidencias y entrevistas; los niveles objetivo son referencias iniciales de planeación.*

## 11. Proceso de levantamiento de arquitectura Baseline

El levantamiento iniciará con la identificación de stakeholders y fuentes de información. Posteriormente se construirán los inventarios, modelos y diagramas, se validarán con los responsables de cada dominio y se documentarán los hallazgos.

```mermaid
flowchart TD
    A["Initiate Architecture Assessment"] --> B["Identify Stakeholders"]
    B --> C["Collect Architecture Information"]
    C --> D["Inventory Business Capabilities"]
    D --> E["Inventory Applications and Data"]
    E --> F["Inventory Infrastructure and Security"]
    F --> G["Document Current Architecture"]
    G --> H["Assess Architecture Maturity"]
    H --> I["Identify Risks and Technical Debt"]
    I --> J["Domain Owner Validation"]
    J --> K{"Information Validated?"}
    K -->|No| L["Collect Additional Evidence"]
    L --> C
    K -->|Yes| M["Approve Baseline Architecture"]
    M --> N["Publish Architecture Repository"]
```

## 12. Artefactos de arquitectura Baseline

| Artefacto | Descripción |
|---|---|
| Business Architecture Inventory | Capacidades y procesos existentes. |
| Application Portfolio | Inventario de aplicaciones. |
| Data Inventory | Fuentes y activos de información. |
| Integration Inventory | APIs, interfaces y eventos. |
| Technology Inventory | Infraestructura y plataformas. |
| Security Assessment | Controles y riesgos identificados. |
| AI Inventory | Modelos y aplicaciones de IA. |
| Architecture Dependency Map | Dependencias entre componentes. |
| Technical Debt Register | Deuda tecnológica. |
| Architecture Assessment | Evaluación de madurez y brechas. |

## 13. Resultado esperado

La arquitectura Baseline proporcionará una visión estructurada y verificable del estado actual de NovaTelco, permitiendo identificar capacidades existentes, dependencias tecnológicas, riesgos, limitaciones y oportunidades de modernización.

Esta línea base constituirá el punto de referencia para el diseño de la arquitectura Target y la definición de las arquitecturas de transición.
