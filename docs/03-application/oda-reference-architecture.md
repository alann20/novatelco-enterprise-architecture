# ODA Reference Architecture — NovaTelco

## 1. Introducción

NovaTelco adoptará **TM Forum Open Digital Architecture (ODA)** como modelo de referencia para evolucionar su ecosistema de aplicaciones hacia una arquitectura modular, 
interoperable, desacoplada y orientada a capacidades de negocio.

La arquitectura ODA permitirá transformar progresivamente las plataformas tradicionales OSS/BSS en componentes digitales reutilizables, facilitando 
la integración mediante APIs estandarizadas, arquitecturas orientadas a eventos y servicios cloud-native.

Esta arquitectura estará alineada con **TOGAF 10 , los modelos TM Forum eTOM, SID y Open APIs**, estableciendo una conexión entre los procesos empresariales, 
las capacidades funcionales y los componentes tecnológicos.

## 2. Objetivos arquitectónicos
La arquitectura tiene como objetivo establecer un ecosistema de aplicaciones modular, escalable e interoperable, basado 
en los principios de **TM Forum Open Digital Architecture (ODA)**, que permita desacoplar los sistemas mediante interfaces y 
contratos estandarizados, promover la reutilización de capacidades empresariales y habilitar un modelo de integración API-first
complementado con Event-Driven Architecture. Busca facilitar la modernización progresiva de las aplicaciones legadas mediante una evolución
controlada hacia servicios desacoplados y arquitecturas cloud-native, incorporando capacidades de automatización e inteligencia artificial para optimizar
los procesos de negocio y operación. Todo ello bajo un marco transversal de seguridad, observabilidad, interoperabilidad y gobierno tecnológico que 
garantice la sostenibilidad, eficiencia y evolución continua del ecosistema digital de NovaTelco.


- Establecer una arquitectura modular basada en TM Forum ODA.
- Desacoplar las aplicaciones mediante interfaces y contratos estandarizados.
- Promover la reutilización de capacidades empresariales.
- Habilitar integración API-first y Event-Driven Architecture.
- Facilitar la modernización progresiva de aplicaciones legadas.
- Incorporar capacidades de automatización e inteligencia artificial.
- Garantizar seguridad, observabilidad y gobierno tecnológico.

## 3. Principios de diseño
El diseño de la arquitectura se fundamenta en un conjunto de principios orientados a garantizar la modularidad, interoperabilidad,
escalabilidad y evolución continua del ecosistema tecnológico de NovaTelco. Bajo un enfoque *API-First*, las capacidades empresariales 
se exponen mediante interfaces estandarizadas y gobernadas, mientras que el principio Cloud-Native promueve aplicaciones preparadas para
operar en entornos distribuidos y escalables. Se adopta **Loose Coupling** para minimizar las dependencias entre componentes,
Reusability para maximizar el aprovechamiento de componentes y capacidades definidos por TM Forum ODA,  Event-Driven Architecture para 
facilitar la comunicación asíncrona y el desacoplamiento de procesos. De manera transversal, **Security by Design** incorpora controles de 
seguridad desde las primeras etapas del ciclo de vida arquitectónico, y Automation First prioriza la automatización de procesos de desarrollo,
despliegue, operación y gobierno tecnológico, reduciendo la intervención manual y mejorando la eficiencia operativa.

| Principio | Descripción |
|---|---|
| API-First | Las capacidades se exponen mediante APIs gobernadas. |
| Cloud-Native | Las aplicaciones se diseñan para entornos cloud-native. |
| Loose Coupling | Se minimizan las dependencias entre componentes. |
| Reusability | Se promueve la reutilización de componentes ODA. |
| Event-Driven | Se utilizan eventos para desacoplar procesos. |
| Security by Design | La seguridad se integra desde el diseño. |
| Automation First | Se prioriza la automatización operativa. |

## 4. Arquitectura de referencia

La arquitectura de referencia de NovaTelco establece un modelo estructurado por dominios funcionales que representan las principales capacidades empresariales, 
comerciales y operativas de la organización, tomando como base los principios de *TM Forum Open Digital Architecture (ODA)*.
El flujo arquitectónico inicia en los canales digitales, mediante los cuales clientes, empleados y partners interactúan con los servicios de la 
compañía a través del dominio de Engagement Management. Las solicitudes son gestionadas por una capa de API Gateway / API Management, 
responsable de controlar, proteger y estandarizar el acceso a las capacidades empresariales, para posteriormente ser procesadas por los mecanismos de orquestación de
procesos de negocio y los componentes funcionales ODA. Estos componentes se distribuyen en dominios especializados como 
Party, Product, Order, Service, Resource y Revenue Management, **promoviendo la separación de responsabilidades y la reutilización de servicios**. 
La información generada y consumida por los dominios se integra con la plataforma de datos bajo el modelo de información TM Forum SID, habilitando capacidades de gobierno, 
integración y explotación analítica mediante Data Mesh, inteligencia artificial y analítica avanzada. De forma complementaria, 
Event Streaming facilita la comunicación asíncrona entre los dominios de gestión de órdenes, servicios y recursos, así como su interacción con OSS y 
las operaciones de red. Finalmente, capacidades transversales de Zero Trust, IAM, Observability y DevSecOps proporcionan los controles de seguridad, monitoreo, trazabilidad y 
automatización necesarios para garantizar una operación integrada, resiliente y gobernada.

```mermaid
flowchart TB
    A["Clientes, empleados y partners"] --> B["Digital Channels"]
    B --> C["Engagement Management"]
    C --> D["API Gateway / API Management"]
    D --> E["Business Process Orchestration"]
    E --> F["ODA Functional Components"]

    F --> G["Party Management"]
    F --> H["Product Management"]
    F --> I["Order Management"]
    F --> J["Service Management"]
    F --> K["Resource Management"]
    F --> L["Revenue Management"]

    G --> M["Data Platform / TM Forum SID"]
    H --> M
    I --> N["Event Streaming"]
    J --> N
    K --> N

    N --> O["OSS / Network Operations"]
    M --> P["AI / Analytics / Data Mesh"]

    Q["Zero Trust / IAM"] -.-> D
    R["Observability"] -.-> F
    S["DevSecOps"] -.-> F
```

## 5. Dominios funcionales
La arquitectura funcional de NovaTelco se organiza en dominios especializados que representan las principales capacidades del negocio y 
permiten estructurar el ecosistema de aplicaciones bajo un modelo modular, interoperable y alineado con TM Forum ODA. 
**Engagement Management** gestiona los canales de interacción y la experiencia digital; **Party Management** centraliza la
administración de clientes, personas y organizaciones; **Product Management** controla el catálogo, las ofertas y el
ciclo de vida de los productos;  **Order Management** coordina el registro, seguimiento y orquestación de las órdenes comerciales. 
Por su parte, Service Management administra el ciclo de vida de los servicios de telecomunicaciones, **Resource Management**
gestiona los recursos físicos y lógicos necesarios para su prestación. Revenue Management concentra las capacidades de facturación, 
pagos y administración de ingresos, **Intelligence Management** incorpora analítica avanzada, automatización e inteligencia artificial
para generar conocimiento, optimizar operaciones y habilitar decisiones basadas en datos. La interacción coordinada entre estos dominios 
permite reducir dependencias, favorecer la reutilización de capacidades y mantener una visión integral de los procesos empresariales.

| Dominio | Responsabilidad |
|---|---|
| Engagement Management | Gestión de canales y experiencia digital. |
| Party Management | Administración de clientes y organizaciones. |
| Product Management | Gestión del catálogo y ciclo de vida de productos. |
| Order Management | Gestión y orquestación de órdenes. |
| Service Management | Administración de servicios de telecomunicaciones. |
| Resource Management | Administración de recursos físicos y lógicos. |
| Revenue Management | Facturación, pagos y gestión de ingresos. |
| Intelligence Management | Analítica, automatización e inteligencia artificial. |

## 6. Integración mediante APIs y eventos

La arquitectura utilizará TM Forum Open APIs como referencia para estandarizar la comunicación entre componentes y habilitar la interoperabilidad con sistemas internos y externos.

La integración combinará:

- REST APIs para interacciones síncronas.
- Event Streaming para comunicación asíncrona.
- API Gateway para exposición y gobierno.
- Schema Registry para control de contratos de eventos.
- OAuth 2.0 y OpenID Connect para autenticación y autorización.
- Observabilidad distribuida para seguimiento transaccional.

### Secuencia de creación de una orden
El proceso de creación de una orden inicia cuando el cliente solicita un nuevo servicio a través de un canal digital, el 
cual envía la petición al API Gateway para su validación y posterior procesamiento por el dominio de Order Management. 
Este dominio verifica la disponibilidad y las condiciones comerciales del producto mediante la consulta al Product Catalog , 
una vez validada la solicitud, genera y acepta la orden, devolviendo un identificador único al canal de atención. 
Pública el evento ProductOrderCreated en la plataforma de Event Streaming,notificando al dominio de OSS para iniciar las
actividades de aprovisionamiento y activación del servicio. Una vez completada la provisión, OSS emite el evento 
ServiceActivationCompleted, que permite actualizar el estado de la orden y mantener la trazabilidad del proceso de extremo a extremo.
Este mecanismo de integración asíncrona favorece el desacoplamiento entre dominios, la escalabilidad operativa y la visibilidad del ciclo de vida de las órdenes.
```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant Channel as Digital Channel
    participant API as API Gateway
    participant Order as Order Management
    participant Catalog as Product Catalog
    participant Bus as Event Streaming
    participant OSS as OSS

    Customer->>Channel: Solicitar servicio
    Channel->>API: Create Product Order
    API->>Order: Validar solicitud
    Order->>Catalog: Validar producto y oferta
    Catalog-->>Order: Producto válido
    Order-->>API: Orden aceptada
    API-->>Channel: Order ID
    Order->>Bus: ProductOrderCreated
    Bus->>OSS: Notificar nueva orden
    OSS->>OSS: Provisionar servicio
    OSS->>Bus: ServiceActivationCompleted
    Bus->>Order: Actualizar estado
```

## 7. Requisitos no funcionales
La arquitectura de NovaTelco deberá cumplir con un conjunto de requisitos no funcionales que garanticen la calidad, continuidad y sostenibilidad de los servicios 
digitales y tecnológicos. En términos de disponibilidad, se establecerán **Service Level Objectives (SLO)** de acuerdo con la criticidad de cada capacidad y 
su impacto en el negocio. La escalabilidad se habilitará mediante mecanismos de crecimiento horizontal que permitan responder dinámicamente a las variaciones de demanda.
La seguridad se implementará bajo un enfoque Zero Trust, incorporando controles de Identity and Access Management (IAM), autenticación, autorización y
cifrado de información en tránsito y en reposo. La interoperabilidad se garantizará mediante el uso de TM Forum Open APIs y contratos estandarizados, 
mientras que la observabilidad se sustentará en la centralización de logs, métricas y trazas distribuidas. Asimismo, se incorporarán mecanismos de resiliencia,
como Circuit Breakers, reintentos controlados y estrategias de recuperación ante fallos, para minimizar interrupciones y mantener la continuidad operativa. 
Finalmente, se promoverá la portabilidad tecnológica mediante contenedores y Kubernetes cuando las características de la solución lo justifiquen, 
evitando dependencias innecesarias con proveedores y plataformas específicas.

| Atributo | Requisito |
|---|---|
| Disponibilidad | SLO definidos por capacidad y criticidad. |
| Escalabilidad | Escalamiento horizontal. |
| Seguridad | Zero Trust, IAM y cifrado. |
| Interoperabilidad | TM Forum Open APIs. |
| Observabilidad | Logs, métricas y trazas distribuidas. |
| Resiliencia | Circuit Breakers, retries y mecanismos de recuperación. |
| Portabilidad | Contenedores y Kubernetes cuando corresponda. |

## 8. Gobierno arquitectónico

El gobierno arquitectónico de NovaTelco establecerá los mecanismos de control, supervisión y evolución necesarios para asegurar que cada componente tecnológico 
mantenga su alineación con los principios empresariales y la arquitectura objetivo. Para ello, cada componente deberá contar con responsables 
funcionales y técnicos claramente definidos, contratos de integración documentados, modelos de información asociados, clasificación de seguridad,
requisitos de disponibilidad y documentación arquitectónica actualizada. Las decisiones relevantes de diseño, selección tecnológica e 
implementación deberán registrarse mediante **Architecture Decision Records (ADR)**, acompañadas de métricas que permitan evaluar su operación, desempeño y
nivel de adopción. El cumplimiento de estos lineamientos será evaluado mediante el Architecture Review Board (ARB), responsable de revisar las propuestas 
arquitectónicas, validar su conformidad con los estándares establecidos, identificar desviaciones y definir acciones de remediación. Este modelo permitirá mantener la
consistencia arquitectónica, fortalecer la trazabilidad de las decisiones y asegurar una evolución tecnológica controlada y alineada con los objetivos estratégicos de NovaTelco.

Cada componente deberá contar con:

- Responsable funcional y técnico.
- Contrato de integración.
- Modelo de información asociado.
- Clasificación de seguridad.
- Requisitos de disponibilidad.
- Documentación de arquitectura.
- Decisiones arquitectónicas (ADR).
- Métricas de operación y adopción.

La arquitectura será revisada mediante el **Architecture Review Board (ARB)**, asegurando su alineación con los principios empresariales y la arquitectura objetivo.

## 9. Resultado esperado

La adopción de ODA permitirá a NovaTelco construir un ecosistema digital interoperable, modular y preparado para incorporar nuevos servicios, automatización inteligente, capacidades 5G y modelos de negocio digitales.
