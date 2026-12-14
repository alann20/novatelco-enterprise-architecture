# Design Authority — NovaTelco

## 1. Introducción

El modelo de Design Authority de NovaTelco establecerá las autoridades, niveles de responsabilidad y mecanismos de aprobación que participarán en la evaluación de diseños tecnológicos y arquitectónicos. Su objetivo será asegurar que las soluciones propuestas mantengan coherencia con la arquitectura empresarial, cumplan los estándares corporativos y satisfagan los requisitos de negocio, seguridad, datos, integración, operación y regulación. El modelo diferenciará las decisiones estratégicas, de dominio y de solución, estableciendo criterios de escalamiento y mecanismos de resolución de conflictos para evitar decisiones aisladas o incompatibles.

## 2. Objetivos

La Design Authority tendrá como propósito garantizar la calidad y consistencia de los diseños durante todo el ciclo de vida de las iniciativas tecnológicas.

- Definir autoridades de diseño por nivel arquitectónico.
- Establecer responsabilidades de revisión y aprobación.
- Garantizar alineación con la arquitectura objetivo.
- Validar estándares y patrones de diseño.
- Evaluar riesgos tecnológicos y operativos.
- Controlar desviaciones y excepciones.
- Facilitar decisiones entre dominios.
- Asegurar trazabilidad mediante ADR.
- Reducir retrabajo y deuda técnica.

## 3. Niveles de Design Authority

La autoridad de diseño se organizará en diferentes niveles para que las decisiones sean tomadas por el órgano más cercano al contexto, sin perder alineación con las políticas empresariales.

| Nivel | Autoridad | Alcance |
|---|---|---|
| Level 1 | Enterprise Design Authority | Estrategia, principios y arquitectura empresarial |
| Level 2 | Domain Design Authority | Decisiones específicas de dominio |
| Level 3 | Solution Design Authority | Diseño de soluciones e iniciativas |
| Level 4 | Technical Design Authority | Implementación y decisiones técnicas |

## 4. Modelo organizacional

La estructura de Design Authority establecerá relaciones entre la autoridad empresarial, las autoridades de dominio y los equipos responsables de diseñar e implementar soluciones.

```mermaid
flowchart TB
    EXEC["Executive Steering Committee"]

    EDA["Enterprise Design Authority"]

    subgraph Domain["Domain Design Authorities"]
        BIZ["Business Architecture"]
        APP["Application Architecture"]
        DATA["Data & AI Architecture"]
        CLOUD["Cloud & Network Architecture"]
        SEC["Security Architecture"]
        INT["Integration Architecture"]
    end

    subgraph Solution["Solution Design Authorities"]
        SA1["Digital Channels"]
        SA2["OSS / BSS"]
        SA3["Data and AI Platforms"]
        SA4["Network Transformation"]
    end

    TECH["Technical Design Authority"]
    TEAMS["Engineering and Delivery Teams"]

    EXEC --> EDA
    EDA --> Domain
    BIZ --> Solution
    APP --> Solution
    DATA --> Solution
    CLOUD --> Solution
    SEC --> Solution
    INT --> Solution

    Solution --> TECH
    TECH --> TEAMS
```

## 5. Responsabilidades por nivel

Cada nivel tendrá responsabilidades claramente delimitadas para evitar duplicidad de aprobaciones y establecer una ruta formal de escalamiento.

| Nivel | Responsabilidades |
|---|---|
| Enterprise | Definir principios, aprobar arquitectura empresarial, resolver conflictos estratégicos |
| Domain | Definir patrones de dominio, validar estándares y dependencias |
| Solution | Diseñar soluciones, evaluar alternativas y documentar decisiones |
| Technical | Validar implementación, configuraciones y decisiones de ingeniería |

## 6. Autoridad y derechos de decisión

La autoridad de diseño deberá establecer qué decisiones puede tomar cada rol y cuáles requieren aprobación de un órgano superior.

| Decisión | Responsable principal | Aprobación / escalamiento |
|---|---|---|
| Enterprise Architecture Principles | Chief Enterprise Architect | Enterprise Design Authority |
| Target Architecture | Enterprise Architect | Enterprise Design Authority |
| Domain Reference Architecture | Domain Architect | Domain Design Authority |
| Application Design | Solution Architect | Domain Design Authority cuando aplique |
| API Contract | Integration Architect / API Owner | Domain Authority |
| Data Model | Data Architect | Data Governance / Domain Authority |
| Cloud Platform Pattern | Cloud Architect | Technology Council |
| Security Exception | Security Architect | CISO o autoridad delegada |
| AI Risk Acceptance | AI Governance Lead | AI Governance Board |
| Implementation Detail | Technical Lead | Technical Design Authority |

## 7. Proceso de revisión y aprobación

El proceso de revisión permitirá evaluar las propuestas de diseño, validar su cumplimiento y emitir una decisión formal antes de avanzar a etapas críticas de implementación.

```mermaid
flowchart TD
    A["Design Proposal"] --> B["Solution Architect Preparation"]
    B --> C["Initial Design Assessment"]
    C --> D{"Within Existing Standards?"}

    D -->|Yes| E["Domain Design Review"]
    D -->|No| F["Enterprise or Specialist Review"]

    E --> G["Security, Data and Operations Review"]
    F --> G

    G --> H["Design Authority Evaluation"]
    H --> I{"Approved?"}

    I -->|Yes| J["Record Design Approval"]
    I -->|Conditional| K["Document Conditions"]
    I -->|No| L["Redesign"]

    K --> M["Resolve Conditions"]
    M --> N["Approval Validation"]

    L --> B
    N --> J

    J --> O["Implementation"]
    O --> P["Design Compliance Review"]
```

## 8. Criterios de evaluación de diseños

La evaluación de diseños utilizará criterios comunes para determinar si una solución es viable, segura, interoperable, escalable y sostenible.

| Criterio | Aspectos evaluados |
|---|---|
| Business Fit | Requerimientos y capacidades |
| Architecture Fit | Alineación con Target Architecture |
| Functional Fit | Cobertura funcional |
| Integration Fit | APIs, eventos y contratos |
| Data Fit | Modelos, calidad y linaje |
| Security Fit | Identidad, cifrado y Zero Trust |
| Cloud Fit | Escalabilidad y resiliencia |
| Operational Fit | Observabilidad y soporte |
| Financial Fit | TCO, licencias y FinOps |
| Regulatory Fit | Obligaciones aplicables |
| AI Fit | Riesgos y controles de IA, cuando corresponda |

## 9. Artefactos requeridos para la revisión

Las propuestas deberán incluir la documentación suficiente para que las autoridades puedan evaluar la solución y emitir una decisión sustentada.

| Artefacto | Descripción |
|---|---|
| Architecture Overview | Visión general |
| Business Requirements | Necesidades de negocio |
| Context Diagram | Contexto de solución |
| Component Diagram | Componentes y dependencias |
| Data Flow Diagram | Flujos de datos |
| Integration Specification | Contratos de integración |
| Security Architecture | Controles de seguridad |
| Deployment Architecture | Despliegue e infraestructura |
| NFR Matrix | Requisitos no funcionales |
| Risk Assessment | Riesgos identificados |
| ADRs | Decisiones relevantes |
| Cost Estimate | Estimación de costos |

## 10. Clasificación de decisiones

Las decisiones se clasificarán según su impacto para determinar el nivel de autoridad requerido y el grado de revisión necesario.

| Clasificación | Impacto | Autoridad |
|---|---|---|
| Strategic | Afecta estrategia o arquitectura empresarial | Enterprise |
| Cross-Domain | Afecta varios dominios | Enterprise / Domain |
| Domain | Afecta un dominio específico | Domain |
| Solution | Afecta una solución | Solution |
| Technical | Afecta una implementación | Technical |

## 11. Gestión de escalamiento

Los conflictos o decisiones que excedan las facultades de una autoridad deberán escalarse al nivel correspondiente, manteniendo documentados el contexto, las alternativas y los riesgos.

```mermaid
flowchart TD
    A["Design Issue Identified"] --> B["Solution Design Authority"]
    B --> C{"Can Resolve Locally?"}

    C -->|Yes| D["Document Decision"]
    C -->|No| E["Escalate to Domain Authority"]

    E --> F{"Cross-Domain Impact?"}
    F -->|No| G["Domain Decision"]
    F -->|Yes| H["Escalate to Enterprise Authority"]

    H --> I["Enterprise Decision"]
    G --> J["Record ADR"]
    I --> J
    D --> J
    J --> K["Communicate and Implement"]
```

## 12. Gestión de excepciones y desviaciones

Las desviaciones deberán documentarse y someterse a evaluación de impacto, riesgos y controles compensatorios. Las aprobaciones deberán establecer vigencia y condiciones de regularización.

| Elemento | Descripción |
|---|---|
| Deviation ID | Identificador |
| Design Area | Dominio afectado |
| Standard | Estándar no cumplido |
| Justification | Justificación |
| Impact | Impacto arquitectónico |
| Risk | Evaluación de riesgos |
| Mitigation | Controles compensatorios |
| Approval Authority | Autoridad responsable |
| Validity | Vigencia |
| Remediation | Plan de regularización |

## 13. RACI de Design Authority

La matriz RACI establecerá la participación de las autoridades en los principales procesos de diseño y aprobación.

| Actividad | Enterprise Authority | Domain Authority | Solution Architect | Technical Authority | Security |
|---|---|---|---|---|---|
| Enterprise Principles | A/R | C | I | I | C |
| Target Architecture | A | R | C | C | C |
| Domain Architecture | C | A/R | C | C | C |
| Solution Design | I | A | R | C | C |
| Technical Design | I | C | A | R | C |
| Security Review | I | C | R | C | A |
| Architecture Exception | A | R | C | C | C |
| Compliance Review | A | R | R | R | C |

La asignación deberá adaptarse a las facultades formales de cada comité y a la segregación de responsabilidades definida por NovaTelco.

## 14. Métricas de Design Authority

Los indicadores permitirán evaluar la eficiencia de las revisiones, la calidad de los diseños y el nivel de cumplimiento de las decisiones aprobadas.

| KPI | Descripción |
|---|---|
| Design Review Lead Time | Tiempo de revisión |
| Design Approval Rate | Diseños aprobados |
| Conditional Approval Rate | Aprobaciones condicionadas |
| Design Rework Rate | Diseños que requieren reproceso |
| Exception Rate | Desviaciones solicitadas |
| First-Pass Approval Rate | Diseños aprobados en primera revisión |
| Architecture Defect Rate | Defectos atribuibles a decisiones de diseño |
| ADR Traceability | Decisiones documentadas |

## 15. Resultado esperado

El modelo de Design Authority permitirá a NovaTelco establecer una estructura clara de responsabilidades y facultades para evaluar, aprobar y supervisar diseños tecnológicos. Su implementación reducirá decisiones aisladas, fortalecerá la coherencia entre dominios y garantizará que las soluciones evolucionen de acuerdo con la arquitectura empresarial y los estándares aprobados.
