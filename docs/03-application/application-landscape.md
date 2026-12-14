# Application Landscape — NovaTelco

## 1. Introducción

La arquitectura de aplicaciones de NovaTelco establece el modelo para identificar, clasificar, administrar y evolucionar el portafolio tecnológico de la organización.

El Application Landscape permitirá mantener una visión integral de las aplicaciones que soportan las capacidades empresariales, los procesos operativos, la experiencia del cliente y los servicios de telecomunicaciones.

El modelo estará alineado con TOGAF 10 y TM Forum ODA, proporcionando trazabilidad entre aplicaciones, capacidades de negocio, procesos e información empresarial.

## 2. Objetivos

- Consolidar el inventario corporativo de aplicaciones.
- Identificar dependencias e integraciones.
- Detectar duplicidad funcional y tecnológica.
- Evaluar obsolescencia y deuda técnica.
- Identificar oportunidades de modernización.
- Optimizar costos de operación y licenciamiento.
- Establecer una arquitectura objetivo de aplicaciones.

## 3. Clasificación del portafolio

| Categoría | Descripción |
|---|---|
| BSS | Aplicaciones comerciales y administrativas. |
| OSS | Aplicaciones de operación y gestión de redes. |
| Digital Channels | Canales digitales y experiencia del cliente. |
| Integration | Middleware, APIs y mensajería. |
| Data Platforms | Plataformas de datos y analítica. |
| AI Platforms | Plataformas de inteligencia artificial. |
| Cloud Platforms | Infraestructura y servicios cloud. |
| Enterprise Systems | Aplicaciones corporativas. |

## 4. Vista del Application Landscape

La vista del Application Landscape proporciona una representación integral del ecosistema de aplicaciones de NovaTelco, organizando sus componentes de acuerdo con las capacidades de negocio, operación y plataformas tecnológicas que soportan la prestación de servicios de telecomunicaciones. En la capa de Digital Channels se concentran los puntos de interacción con clientes, empleados y socios comerciales mediante canales web, móviles, centros de contacto y portales de partners. Estas interfaces consumen las capacidades empresariales a través de una capa centralizada de API Management, que facilita la exposición, protección y gobernanza de los servicios de integración. La capa de Business Applications agrupa las soluciones responsables de la gestión de clientes, catálogo de productos, comercio digital, órdenes y facturación, permitiendo administrar el ciclo comercial desde la oferta hasta la generación de ingresos. Por su parte, la capa de Operations Applications integra las capacidades de OSS, inventario de servicios y gestión de red, encargadas de soportar el aprovisionamiento, supervisión y operación de los servicios de telecomunicaciones. Finalmente, la capa de Technology Platforms proporciona servicios transversales de API Management, Event Streaming, Data Platform y AI Platform, habilitando la interoperabilidad entre aplicaciones, el intercambio de eventos, la consolidación y explotación de datos, así como la incorporación de capacidades de inteligencia artificial. *La interacción entre estas capas establece una arquitectura integrada y evolutiva, orientada a reducir silos tecnológicos, mejorar la trazabilidad de los procesos y facilitar la transición hacia un ecosistema cloud-native, automatizado y basado en datos.*

```mermaid
flowchart TB
    subgraph Channels["Digital Channels"]
        A["Web / Mobile"]
        B["Contact Center"]
        C["Partner Portal"]
    end

    subgraph Business["Business Applications"]
        D["CRM / Customer Management"]
        E["Product Catalog"]
        F["Commerce"]
        G["Order Management"]
        H["Billing"]
    end

    subgraph Operations["Operations Applications"]
        I["OSS"]
        J["Service Inventory"]
        K["Network Management"]
    end

    subgraph Platforms["Technology Platforms"]
        L["API Management"]
        M["Event Streaming"]
        N["Data Platform"]
        O["AI Platform"]
    end

    A --> L
    B --> L
    C --> L
    L --> D
    L --> E
    E --> F
    F --> G
    G --> I
    I --> J
    J --> K
    D --> M
    G --> M
    I --> M
    M --> N
    N --> O
```

## 5. Modelo de inventario de aplicaciones

Cada aplicación deberá documentarse mediante los siguientes atributos:

| Atributo | Descripción |
|---|---|
| Application ID | Identificador único. |
| Application Name | Nombre de la aplicación. |
| Business Owner | Responsable funcional. |
| Technical Owner | Responsable técnico. |
| Business Capability | Capacidad empresarial soportada. |
| Business Process | Proceso relacionado. |
| Data Domain | Dominio de datos asociado. |
| Technology Stack | Tecnologías utilizadas. |
| Deployment Model | Cloud, on-premises, híbrido o SaaS. |
| Integration Interfaces | APIs, eventos y conexiones. |
| Criticality | Nivel de criticidad. |
| Lifecycle Status | Estado de ciclo de vida. |
| Security Classification | Clasificación de seguridad. |
| TCO | Costo total de propiedad. |

## 6. Evaluación del portafolio

Las aplicaciones serán evaluadas considerando cuatro dimensiones:

1. Valor de negocio.
2. Salud tecnológica.
3. Riesgo operacional.
4. Costo y complejidad de mantenimiento.

### Flujo de evaluación

```mermaid
flowchart TD
    A["Application Inventory"] --> B["Business Assessment"]
    B --> C["Technical Assessment"]
    C --> D["Risk Assessment"]
    D --> E["Cost Assessment"]
    E --> F["Portfolio Evaluation"]

    F --> G{"Strategic Value?"}

    G -->|"High"| H["Invest / Modernize"]
    G -->|"Medium"| I["Maintain / Optimize"]
    G -->|"Low"| J["Consolidate / Retire"]

    H --> K["Target Architecture"]
    I --> K
    J --> K
```

## 7. Estrategia de racionalización

La estrategia de racionalización del portafolio de aplicaciones de NovaTelco tiene como objetivo optimizar el ecosistema tecnológico, reducir la complejidad operativa, eliminar redundancias y asegurar que las inversiones estén alineadas con las prioridades estratégicas del negocio. Para ello, se adoptará un modelo de evaluación que permita determinar el tratamiento adecuado para cada aplicación en función de su valor empresarial, criticidad, costos de operación, nivel de obsolescencia, riesgos tecnológicos y alineación con la arquitectura objetivo. Las aplicaciones estratégicas que aporten ventajas competitivas recibirán inversiones bajo el enfoque Invest, mientras que aquellas con oportunidades de mejora evolucionarán mediante iniciativas de Modernize. El **enfoque Migrate** facilitará su transición hacia plataformas tecnológicas objetivo,  Replace permitirá sustituir soluciones obsoletas o que ya no respondan a las necesidades del negocio. **Consolidate** buscará unificar aplicaciones con funcionalidades duplicadas, Retire permitirá retirar aquellas que hayan perdido su valor o vigencia operativa, y Retain contemplará el mantenimiento temporal de soluciones que continúen siendo necesarias por dependencias funcionales, regulatorias o de negocio. La aplicación de estas estrategias estará respaldada por criterios de evaluación y decisiones arquitectónicas documentadas, con el propósito de construir un portafolio más eficiente, sostenible, interoperable y preparado para la transformación digital de NovaTelco.

| Estrategia | Descripción |
|---|---|
| Invest | Invertir en aplicaciones estratégicas. |
| Modernize | Modernizar aplicaciones existentes. |
| Migrate | Migrar hacia plataformas objetivo. |
| Replace | Sustituir soluciones obsoletas. |
| Consolidate | Consolidar capacidades duplicadas. |
| Retire | Retirar aplicaciones sin valor vigente. |
| Retain | Mantener temporalmente aplicaciones necesarias. |

## 8. Gobierno

Enterprise Architecture será responsable de mantener la visión integral del portafolio, mientras que los Application Owners y Technical Owners deberán garantizar la actualización de sus respectivas fichas.

El Architecture Review Board revisará las iniciativas de alto impacto, excepciones tecnológicas y decisiones de racionalización.

```mermaid
flowchart TD
    A["Enterprise Architecture"] --> B["Mantener la visión integral del Application Portfolio"]
    A --> C["Definir estándares y lineamientos arquitectónicos"]

    B --> D["Application Owners"]
    B --> E["Technical Owners"]

    D --> F["Actualizar fichas funcionales de aplicaciones"]
    E --> G["Actualizar fichas técnicas de aplicaciones"]

    F --> H["Application Portfolio Repository"]
    G --> H

    H --> I["Architecture Review Board (ARB)"]

    I --> J{"¿Requiere revisión arquitectónica?"}

    J -->|Alto impacto| K["Evaluar iniciativa"]
    J -->|Excepción tecnológica| L["Evaluar excepción"]
    J -->|Racionalización| M["Evaluar consolidación o retiro"]

    K --> N["Validar alineación con arquitectura objetivo"]
    L --> N
    M --> N

    N --> O{"¿Cumple los principios arquitectónicos?"}

    O -->|Sí| P["Aprobar y registrar decisión"]
    O -->|No| Q["Definir acciones correctivas o alternativa"]

    P --> R["Actualizar arquitectura y ADR"]
    Q --> R

    R --> H
```
---
## 9. Indicadores

El desempeño y la evolución del portafolio de aplicaciones de NovaTelco se medirán mediante un conjunto de indicadores clave de desempeño (KPIs) orientados a evaluar su nivel de gobierno, alineación estratégica, eficiencia operativa y madurez tecnológica. **Entre los principales indicadores se contempla el porcentaje de aplicaciones con responsables funcionales y técnicos asignados**, así como el nivel de alineación de las aplicaciones con las capacidades empresariales definidas en el modelo de arquitectura. También se supervisará el porcentaje de aplicaciones fuera de soporte, el número de integraciones punto a punto y la reducción de duplicidades funcionales, con el propósito de identificar riesgos tecnológicos y oportunidades de simplificación. Desde una perspectiva financiera, se evaluará el Total Cost of Ownership (TCO) para determinar el costo integral de operación, mantenimiento y evolución de las soluciones. Se dará seguimiento al avance de las iniciativas de modernización y al porcentaje de aplicaciones que cuentan con documentación arquitectónica vigente. Estos indicadores permitirán establecer líneas base, definir objetivos de mejora, monitorear la efectividad de la estrategia de racionalización y proporcionar información objetiva para la toma de decisiones del **Enterprise Architecture Governance y del Architecture Review Board (ARB)**.

- Aplicaciones con propietario asignado.
- Aplicaciones alineadas con capacidades empresariales.
- Porcentaje de aplicaciones fuera de soporte.
- Número de integraciones punto a punto.
- Reducción de duplicidad funcional.
- Costo total de propiedad.
- Avance de modernización.
- Porcentaje de aplicaciones con arquitectura documentada.

## 10. Resultado esperado

Un portafolio tecnológico gobernado, optimizado y alineado con la estrategia Telco to TechCo, que permita evolucionar hacia un ecosistema de aplicaciones cloud-native, interoperable y orientado a servicios.
