# TM Forum SID Information Model — NovaTelco

## 1. Introducción

El **Shared Information/Data Model (SID)** de TM Forum constituirá el modelo de referencia para estructurar, clasificar y relacionar la información empresarial de NovaTelco. Su propósito será establecer un lenguaje común entre los dominios de negocio, aplicaciones BSS/OSS, plataformas de integración y soluciones analíticas, reduciendo inconsistencias semánticas y facilitando la interoperabilidad entre los diferentes componentes del ecosistema telco.

La adopción de SID permitirá representar de manera estandarizada las entidades principales del negocio, como clientes, productos, servicios, recursos, órdenes, acuerdos y facturación. Este modelo servirá como referencia conceptual y lógica para el diseño de APIs, contratos de integración, modelos de datos operacionales y productos de datos empresariales.

## 2. Objetivos arquitectónicos

La arquitectura de información tendrá como objetivo establecer una estructura de datos consistente, reutilizable y alineada con las capacidades empresariales de NovaTelco. El modelo permitirá mejorar la calidad, trazabilidad e interoperabilidad de la información, facilitando su utilización en procesos operativos, analíticos y de inteligencia artificial.

- Adoptar TM Forum SID como referencia semántica.
- Estandarizar las entidades y relaciones empresariales.
- Reducir duplicidad e inconsistencias de información.
- Facilitar la integración entre OSS, BSS y plataformas digitales.
- Establecer trazabilidad del ciclo de vida de los datos.
- Habilitar Data Mesh y productos de datos.
- Facilitar la explotación analítica y los casos de uso de IA.
- Promover interoperabilidad mediante APIs y contratos de datos.

## 3. Dominios de información

Los dominios de información organizarán los datos de acuerdo con las principales entidades y responsabilidades del negocio. Esta clasificación permitirá identificar propietarios, consumidores, reglas de calidad y relaciones entre los diferentes conjuntos de información.

| Dominio | Entidades principales | Responsabilidad |
|---|---|---|
| Party | Individual, Organization, Customer | Personas, organizaciones y clientes. |
| Product | Product, Product Offering, Product Specification | Catálogo y ofertas comerciales. |
| Customer | Customer Account, Customer Profile | Relación y perfil del cliente. |
| Order | Product Order, Order Item | Solicitudes y órdenes comerciales. |
| Service | Service, Service Specification | Servicios contratados y activos. |
| Resource | Resource, Resource Specification | Recursos físicos y lógicos. |
| Agreement | Agreement, Contract | Acuerdos y condiciones comerciales. |
| Revenue | Invoice, Payment, Billing Account | Facturación, pagos e ingresos. |
| Location | Geographic Address, Geographic Location | Ubicaciones y cobertura. |
| Trouble | Trouble Ticket, Incident | Fallas e incidencias de servicio. |

## 4. Modelo conceptual de información

El modelo conceptual establece las relaciones principales entre los dominios de información. Una entidad Customer se relaciona con Party y puede mantener cuentas, acuerdos y órdenes. Las órdenes comerciales hacen referencia a ofertas del catálogo y pueden desencadenar la creación o modificación de servicios, los cuales requieren recursos tecnológicos para su prestación.

```mermaid
erDiagram
    PARTY ||--o{ CUSTOMER : represents
    CUSTOMER ||--o{ CUSTOMER_ACCOUNT : owns
    CUSTOMER ||--o{ AGREEMENT : signs
    CUSTOMER ||--o{ PRODUCT_ORDER : places
    PRODUCT_CATALOG ||--o{ PRODUCT_OFFERING : contains
    PRODUCT_OFFERING ||--o{ PRODUCT_ORDER : selected_in
    PRODUCT_ORDER ||--o{ SERVICE : creates
    SERVICE ||--o{ RESOURCE : depends_on
    CUSTOMER_ACCOUNT ||--o{ INVOICE : receives
    INVOICE ||--o{ PAYMENT : settled_by
    SERVICE ||--o{ TROUBLE_TICKET : generates

    PARTY {
        string party_id PK
        string party_type
        string name
        string status
    }

    CUSTOMER {
        string customer_id PK
        string party_id FK
        string segment
        string lifecycle_status
    }

    CUSTOMER_ACCOUNT {
        string account_id PK
        string customer_id FK
        string account_type
        string status
    }

    PRODUCT_CATALOG {
        string catalog_id PK
        string version
        string status
    }

    PRODUCT_OFFERING {
        string offering_id PK
        string catalog_id FK
        string name
        string lifecycle_status
    }

    PRODUCT_ORDER {
        string order_id PK
        string customer_id FK
        string offering_id FK
        string order_status
    }

    SERVICE {
        string service_id PK
        string order_id FK
        string service_status
    }

    RESOURCE {
        string resource_id PK
        string service_id FK
        string resource_type
        string status
    }

    AGREEMENT {
        string agreement_id PK
        string customer_id FK
        string agreement_status
    }

    INVOICE {
        string invoice_id PK
        string account_id FK
        decimal amount
        string status
    }

    PAYMENT {
        string payment_id PK
        string invoice_id FK
        decimal amount
        string payment_status
    }

    TROUBLE_TICKET {
        string ticket_id PK
        string service_id FK
        string severity
        string status
    }
```

## 5. Matriz de entidades y gobierno

Cada entidad empresarial deberá contar con una definición semántica, un responsable funcional, reglas de calidad y criterios de identificación. El objetivo será evitar que diferentes aplicaciones interpreten una misma entidad de manera inconsistente.

| Entidad | System of Record de referencia | Data Owner | Controles principales |
|---|---|---|---|
| Customer | Customer Management / CRM | Customer Domain Owner | Unicidad, integridad, vigencia. |
| Product | Product Catalog | Product Domain Owner | Consistencia y versionamiento. |
| Product Order | Order Management | Order Domain Owner | Integridad y trazabilidad. |
| Service | Service Inventory | Service Domain Owner | Estado y correspondencia. |
| Resource | Resource Inventory | Resource Domain Owner | Identificación y disponibilidad. |
| Invoice | Billing | Revenue Domain Owner | Exactitud y conciliación. |
| Payment | Payment Platform | Finance Domain Owner | Integridad y trazabilidad. |
| Location | Geographic Information System | Location Data Owner | Normalización y precisión. |

La asignación definitiva de los sistemas de registro deberá validarse durante el levantamiento de la arquitectura baseline.

## 6. Flujo de gestión de información

El ciclo de gestión de información contempla la identificación de una entidad, su validación semántica, la definición de sus atributos y relaciones y la posterior aprobación de su modelo. Cuando una entidad ya existe, deberá evaluarse la posibilidad de reutilizarla; si no existe, se propondrá una nueva definición sujeta a revisión arquitectónica.

```mermaid
flowchart TD
    A["Identify Business Entity"] --> B["Map to TM Forum SID"]
    B --> C{"Existing Entity?"}

    C -->|Yes| D["Reuse Existing Definition"]
    C -->|No| E["Propose New Entity"]

    D --> F["Define Attributes and Relationships"]
    E --> F

    F --> G["Define Data Owner and Steward"]
    G --> H["Data Architecture Review"]
    H --> I{"SID Alignment Approved?"}

    I -->|No| J["Refine Information Model"]
    J --> H

    I -->|Yes| K["Publish Logical Data Model"]
    K --> L["Update Data Dictionary"]
    L --> M["Register Data Contracts"]
    M --> N["Monitor Quality and Adoption"]
```

## 7. Estándares de modelado

NovaTelco establecerá un conjunto de estándares y referencias para definir, estructurar, intercambiar, administrar y gobernar la información a lo largo de los dominios empresariales, comerciales y operativos. El enfoque estará alineado con TM Forum SID como referencia para el modelo de información de telecomunicaciones y TM Forum Open APIs / OpenAPI para la definición de contratos de integración. Se utilizarán modelos conceptuales, lógicos y físicos para mantener consistencia entre las necesidades del negocio y su implementación tecnológica.

Definir criterios de calidad, gestión de metadatos, trazabilidad del linaje de datos y administración de información maestra. Los mecanismos de intercambio estarán respaldados por esquemas versionados, Schema Registry y Data Contracts, permitiendo establecer estructuras consistentes, validar compatibilidad entre productores y consumidores y reducir dependencias entre plataformas. Estos lineamientos facilitarán la interoperabilidad entre OSS, BSS, Data Platform y los servicios de analítica e inteligencia artificial.

| Categoría | Estándar / Referencia |
|---|---|
| Information Model | TM Forum SID |
| API Contracts | TM Forum Open APIs / OpenAPI |
| Data Serialization | JSON / Avro |
| Data Modeling | Conceptual, Logical, Physical |
| Data Quality | Completeness, Accuracy, Consistency |
| Metadata | Business and Technical Metadata |
| Data Lineage | End-to-End Lineage |
| Master Data | MDM Principles |
| Data Exchange | Schema Registry / Data Contracts |

## 8. Gobierno del modelo de información

El modelo SID deberá evolucionar bajo un esquema de gobierno que permita controlar nuevas entidades, cambios de atributos, relaciones y definiciones semánticas. Enterprise Data Architecture será responsable de mantener la coherencia del modelo corporativo, mientras que los Data Owners y Data Stewards validarán las definiciones correspondientes a sus dominios.

| Rol | Responsabilidad |
|---|---|
| Enterprise Data Architect | Mantener el modelo empresarial. |
| Data Owner | Aprobar definiciones y reglas del dominio. |
| Data Steward | Mantener metadatos y calidad. |
| Data Engineer | Implementar estructuras físicas y contratos. |
| Application Owner | Garantizar consistencia en las aplicaciones. |
| Architecture Review Board | Revisar decisiones de alto impacto. |

## 9. Indicadores
NovaTelco establecerá indicadores para medir el nivel de alineación del modelo de información empresarial con TM Forum SID, la reutilización de entidades de negocio y la consistencia semántica entre los diferentes dominios. Estos indicadores permitirán evaluar la madurez del modelado de datos, identificar duplicidades e inconsistencias y verificar que las entidades y sus relaciones cuenten con responsables, definiciones y trazabilidad documentada.

Se medirá el cumplimiento de los contratos de datos y la asignación de responsabilidades mediante Data Ownership, con el propósito de fortalecer la interoperabilidad entre OSS, BSS, plataformas de integración y servicios de datos. Cada indicador deberá contar con una fórmula de cálculo, fuente de información, responsable, periodicidad de medición y objetivo de cumplimiento.

- Porcentaje de entidades alineadas con SID.
- Número de entidades empresariales reutilizadas.
- Porcentaje de atributos con definición semántica.
- Número de inconsistencias entre dominios.
- Porcentaje de entidades con Data Owner asignado.
- Nivel de cumplimiento de contratos de datos.
- Porcentaje de relaciones con trazabilidad documentada.

## 10. Resultado esperado

La adopción de TM Forum SID permitirá a NovaTelco disponer de un modelo de información empresarial consistente, interoperable y reutilizable. Esta capacidad facilitará la integración entre dominios BSS/OSS, fortalecerá el gobierno de datos y establecerá una base semántica común para Data Mesh, analítica avanzada e inteligencia artificial.
