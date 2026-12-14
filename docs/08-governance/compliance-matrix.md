# Compliance Matrix — NovaTelco

## 1. Introducción

La Compliance Matrix de NovaTelco establecerá el mecanismo para identificar, relacionar, evaluar y monitorear los requisitos regulatorios, estándares, políticas y controles que deberán cumplir los procesos, aplicaciones, datos, redes, infraestructura y servicios tecnológicos de la organización. La matriz permitirá vincular cada obligación con su dominio responsable, control técnico u organizacional, evidencia verificable, frecuencia de revisión y estado de cumplimiento. El modelo se alineará con ISO/IEC 27001, NIST CSF 2.0, COBIT, ISO/IEC 27701, ISO/IEC 42001, estándares de telecomunicaciones y las obligaciones legales aplicables en cada jurisdicción.

## 2. Objetivos

El modelo de compliance tendrá como propósito establecer una visión centralizada del cumplimiento y permitir que NovaTelco gestione de manera proactiva sus obligaciones regulatorias y de control.

- Identificar obligaciones legales y regulatorias.
- Relacionar frameworks con controles internos.
- Establecer responsables de cumplimiento.
- Mantener evidencia verificable.
- Identificar brechas y riesgos.
- Gestionar planes de remediación.
- Automatizar evaluaciones cuando sea posible.
- Facilitar auditorías internas y externas.
- Monitorear cumplimiento de forma continua.

## 3. Alcance de cumplimiento

La matriz abarcará los dominios tecnológicos y operativos de NovaTelco, considerando que las obligaciones específicas dependerán de las entidades legales, servicios, jurisdicciones y tratamientos de datos que finalmente se encuentren dentro del alcance.

| Dominio | Alcance |
|---|---|
| Business | Procesos, contratos y controles empresariales |
| Applications | Aplicaciones, APIs y servicios |
| Data | Gobierno y protección de datos |
| AI | Modelos, GenAI y agentes |
| Cloud | Infraestructura y servicios cloud |
| Network | Redes, 5G y Edge |
| Security | Ciberseguridad y gestión de riesgos |
| Operations | Continuidad y operación |
| Vendors | Terceros y proveedores |
| Privacy | Datos personales y derechos de titulares |

## 4. Frameworks y referencias de cumplimiento

El catálogo de referencias permitirá identificar los estándares y marcos de control que servirán como base para diseñar las políticas y evaluar el cumplimiento de NovaTelco.

| ID | Framework / Regulación | Dominio | Propósito |
|---|---|---|---|
| CMP-01 | ISO/IEC 27001 | Security | Sistema de gestión de seguridad |
| CMP-02 | ISO/IEC 27002 | Security | Controles de seguridad |
| CMP-03 | NIST CSF 2.0 | Cybersecurity | Gestión de ciberseguridad |
| CMP-04 | NIST SP 800-207 | Zero Trust | Arquitectura Zero Trust |
| CMP-05 | COBIT | IT Governance | Gobierno y control de TI |
| CMP-06 | ISO/IEC 27701 | Privacy | Gestión de privacidad |
| CMP-07 | NIST Privacy Framework | Privacy | Gestión de riesgos de privacidad |
| CMP-08 | ISO/IEC 42001 | AI Governance | Sistema de gestión de IA |
| CMP-09 | NIST AI RMF | AI Governance | Gestión de riesgos de IA |
| CMP-10 | NIST SSDF | Software Security | Desarrollo seguro |
| CMP-11 | OWASP ASVS | Application Security | Verificación de aplicaciones |
| CMP-12 | OWASP API Security Top 10 | API Security | Riesgos de APIs |
| CMP-13 | OWASP Top 10 for LLM Applications | AI Security | Riesgos de aplicaciones LLM |
| CMP-14 | 3GPP Security Specifications | Telecom | Seguridad de redes móviles |
| CMP-15 | TM Forum ODA / Open APIs | Telecom Architecture | Interoperabilidad |
| CMP-16 | Legislación mexicana aplicable en protección de datos personales | Privacy | Protección de datos personales |

Las referencias constituyen un catálogo de evaluación. Su inclusión no significa que todas sean obligatorias para todas las operaciones. Legal, Compliance y los responsables de cada dominio deberán determinar aplicabilidad, alcance y versión vigente.

## 5. Modelo de control y cumplimiento

El modelo de compliance conectará requisitos externos e internos con políticas, controles, responsables, evidencias y actividades de monitoreo.

```mermaid
flowchart TB
    REG["Regulations and Frameworks"]

    subgraph Governance["Compliance Governance"]
        OBL["Obligation Register"]
        POLICY["Policies and Standards"]
        RISK["Risk Assessment"]
        CTRL["Control Framework"]
    end

    subgraph Execution["Control Implementation"]
        SEC["Security Controls"]
        DATA["Data and Privacy Controls"]
        CLOUD["Cloud Controls"]
        APP["Application Controls"]
        AI["AI Controls"]
        OPS["Operational Controls"]
    end

    subgraph Assurance["Compliance Assurance"]
        EVID["Evidence Collection"]
        TEST["Control Testing"]
        AUDIT["Internal / External Audit"]
        GAP["Gap Assessment"]
    end

    subgraph Remediation["Remediation Management"]
        PLAN["Corrective Action Plans"]
        TRACK["Remediation Tracking"]
        REPORT["Compliance Reporting"]
    end

    REG --> OBL
    OBL --> POLICY
    POLICY --> RISK
    RISK --> CTRL

    CTRL --> SEC
    CTRL --> DATA
    CTRL --> CLOUD
    CTRL --> APP
    CTRL --> AI
    CTRL --> OPS

    SEC --> EVID
    DATA --> EVID
    CLOUD --> EVID
    APP --> EVID
    AI --> EVID
    OPS --> EVID

    EVID --> TEST
    TEST --> AUDIT
    AUDIT --> GAP
    GAP --> PLAN
    PLAN --> TRACK
    TRACK --> REPORT
    REPORT --> Governance
```

## 6. Compliance Control Matrix

La matriz de controles relacionará los requisitos de cumplimiento con los mecanismos que deberán implementarse para reducir riesgos y demostrar conformidad.

| Control ID | Dominio | Requisito | Control propuesto | Evidencia |
|---|---|---|---|---|
| SEC-001 | Identity | Acceso autorizado | IAM, MFA, RBAC | Access logs |
| SEC-002 | Privileged Access | Protección de privilegios | PAM, JIT | PAM reports |
| SEC-003 | Network | Segmentación | Network Policies | Network configurations |
| SEC-004 | Application | Desarrollo seguro | SAST, DAST, SCA | Pipeline reports |
| SEC-005 | Cloud | Configuración segura | CSPM, IaC scanning | Compliance reports |
| SEC-006 | Data | Protección de información | Encryption, DLP | Encryption evidence |
| SEC-007 | Operations | Gestión de incidentes | Incident Response | Incident records |
| SEC-008 | Resilience | Recuperación | Backup and DR testing | Recovery test reports |
| DAT-001 | Data | Calidad de información | Data Quality Rules | Quality dashboards |
| DAT-002 | Data | Trazabilidad | Data Lineage | Lineage records |
| PRV-001 | Privacy | Finalidad del tratamiento | Purpose Registry | Processing records |
| PRV-002 | Privacy | Derechos de titulares | DSAR Process | Request evidence |
| AI-001 | AI | Evaluación de riesgos | AI Risk Assessment | Risk register |
| AI-002 | AI | Control de modelos | Model Governance | Model registry |
| AI-003 | AI | Seguridad de GenAI | Guardrails and Testing | AI security reports |
| DEV-001 | DevSecOps | Integridad de artefactos | SBOM and Signing | Build provenance |
| TEL-001 | Telecom | Seguridad de red | 3GPP-aligned controls | Network audit evidence |

## 7. Matriz de trazabilidad Framework-Control

La trazabilidad permitirá relacionar los controles internos con las referencias externas y evitar duplicidad en las evaluaciones. Las correspondencias deberán validarse contra las versiones oficiales de cada estándar y su alcance de aplicación.

| Control interno | ISO 27001 / 27002 | NIST CSF 2.0 | COBIT | Dominio |
|---|---|---|---|---|
| Identity Management | Access Control | PR.AA | DSS05 | IAM |
| Asset Management | Asset Management | ID.AM | APO01 | Technology |
| Vulnerability Management | Technical Vulnerabilities | ID.RA / PR.PS | DSS05 | Security |
| Incident Management | Incident Management | RS.MA | DSS02 | Operations |
| Business Continuity | ICT Readiness | RC.RP | DSS04 | Resilience |
| Supplier Security | Supplier Relationships | GV.SC | APO10 | Third Party |
| Security Monitoring | Logging and Monitoring | DE.CM | DSS05 | SOC |
| Data Protection | Information Protection | PR.DS | APO14 | Data |

## 8. Matriz de privacidad

La matriz de privacidad permitirá evaluar los procesos que tratan datos personales, relacionando sus finalidades, bases jurídicas, responsables y medidas de protección.

| ID | Requisito | Control | Evidencia |
|---|---|---|---|
| PRV-01 | Inventario de tratamientos | Registro de actividades | Processing Inventory |
| PRV-02 | Finalidad del tratamiento | Purpose Management | Purpose Registry |
| PRV-03 | Base jurídica | Validación legal | Legal Assessment |
| PRV-04 | Transparencia | Avisos de privacidad | Privacy Notices |
| PRV-05 | Derechos de titulares | DSAR Management | Request Logs |
| PRV-06 | Retención | Retention Schedule | Retention Records |
| PRV-07 | Protección | Encryption / Masking | Security Evidence |
| PRV-08 | Terceros | Vendor Privacy Assessment | Supplier Assessment |
| PRV-09 | Incidentes | Privacy Incident Management | Incident Reports |
| PRV-10 | Evaluación de impacto | DPIA / PIA cuando aplique | Assessment Records |

## 9. Matriz de AI Governance

El gobierno de IA permitirá evaluar riesgos, documentar modelos y controlar el ciclo de vida de sistemas de inteligencia artificial, considerando su propósito, impacto, usuarios, datos y nivel de autonomía.

| ID | Requisito | Control | Evidencia |
|---|---|---|---|
| AI-01 | Inventario de sistemas IA | AI System Registry | AI Inventory |
| AI-02 | Evaluación de riesgos | AI Risk Assessment | Risk Assessment |
| AI-03 | Calidad de datos | Dataset Validation | Data Quality Reports |
| AI-04 | Trazabilidad de modelos | Model Registry | Model Metadata |
| AI-05 | Transparencia | Model Documentation | Model Cards |
| AI-06 | Seguridad de LLM | Prompt Injection Testing | Security Test Results |
| AI-07 | Seguridad de agentes | Tool Permission Controls | Agent Policies |
| AI-08 | Supervisión humana | Human Oversight | Approval Records |
| AI-09 | Monitoreo | Model and LLM Monitoring | Monitoring Reports |
| AI-10 | Gestión de cambios | Model Versioning | Change Records |

## 10. Evaluación de cumplimiento

La evaluación permitirá determinar si cada control se encuentra implementado, parcialmente implementado, pendiente o fuera del alcance, utilizando evidencias verificables.

| Estado | Descripción |
|---|---|
| Compliant | Control implementado y validado |
| Partially Compliant | Implementación incompleta |
| Non-Compliant | Control incumplido |
| Not Assessed | Sin evaluación |
| Not Applicable | No aplica con justificación documentada |
| Remediation in Progress | En proceso de corrección |

### Flujo de evaluación

```mermaid
flowchart TD
    A["Compliance Requirement"] --> B["Determine Applicability"]
    B --> C{"Applicable?"}

    C -->|No| D["Document Not Applicable Justification"]
    C -->|Yes| E["Identify Required Control"]

    E --> F["Collect Evidence"]
    F --> G["Perform Control Testing"]

    G --> H{"Control Effective?"}
    H -->|Yes| I["Mark Compliant"]
    H -->|No| J{"Partially Implemented?"}

    J -->|Yes| K["Mark Partially Compliant"]
    J -->|No| L["Mark Non-Compliant"]

    K --> M["Create Remediation Plan"]
    L --> M

    M --> N["Assign Owner and Due Date"]
    N --> O["Track Corrective Actions"]
    O --> P["Retest Control"]
    P --> G

    I --> Q["Compliance Reporting"]
    D --> Q
```

## 11. Risk Assessment y priorización

La priorización de brechas deberá considerar probabilidad, impacto, exposición, criticidad del activo y obligaciones regulatorias, para concentrar esfuerzos en los riesgos más relevantes.

| Nivel | Descripción | Acción |
|---|---|---|
| Critical | Riesgo inaceptable o incumplimiento grave | Escalamiento inmediato |
| High | Exposición significativa | Plan prioritario |
| Medium | Riesgo controlable | Remediación planificada |
| Low | Impacto limitado | Seguimiento |
| Informational | Oportunidad de mejora | Documentación |

La clasificación deberá seguir la metodología corporativa de riesgos y las obligaciones específicas que resulten aplicables.

## 12. Evidencias de cumplimiento

Las evidencias deberán ser suficientes, verificables, trazables y conservarse de acuerdo con las políticas de retención y los requerimientos legales aplicables.

| Dominio | Evidencia |
|---|---|
| IAM | Access Reviews, MFA Reports |
| Security | Vulnerability Scans, SIEM Reports |
| Cloud | CSPM Reports, IaC Scans |
| Application | SAST, DAST, SCA Reports |
| Data | Data Quality and Lineage Reports |
| Privacy | Processing Records, DSAR Logs |
| AI | Model Cards, Risk Assessments |
| Network | Configuration and Security Audits |
| Operations | Incident and DR Reports |
| Governance | ADRs, Approvals, Meeting Records |

## 13. Compliance Ownership y responsabilidades

El modelo de responsabilidades establecerá quién identifica obligaciones, implementa controles, valida evidencias y aprueba la aceptación de riesgos.

| Rol | Responsabilidad |
|---|---|
| Board / Executive Management | Supervisión y accountability |
| CISO | Gobierno de ciberseguridad |
| Compliance Officer | Seguimiento de obligaciones |
| Legal | Interpretación regulatoria |
| Privacy Officer / DPO | Supervisión de privacidad cuando aplique |
| Chief Enterprise Architect | Alineación arquitectónica |
| Data Owner | Gobierno de datos |
| AI Governance Lead | Riesgos y controles de IA |
| Control Owner | Implementación del control |
| Internal Audit | Evaluación independiente |
| Risk Owner | Gestión y aceptación del riesgo |

## 14. Remediation Management

La gestión de remediación permitirá convertir las brechas identificadas en acciones correctivas con responsables, prioridades, fechas objetivo y evidencias de cierre.

| Campo | Descripción |
|---|---|
| Finding ID | Identificador |
| Requirement | Requisito incumplido |
| Risk Level | Nivel de riesgo |
| Root Cause | Causa raíz |
| Corrective Action | Acción correctiva |
| Control Owner | Responsable |
| Target Date | Fecha objetivo |
| Status | Estado |
| Evidence | Evidencia de cierre |
| Validation | Resultado de retest |

## 15. Compliance Dashboard KPIs

Los indicadores permitirán monitorear el estado global de cumplimiento, la efectividad de controles y la velocidad de remediación.

| KPI | Descripción | Fórmula |
|---|---|---|
| Overall Compliance Rate | Cumplimiento general | Controles conformes / controles aplicables evaluados × 100 |
| Control Effectiveness | Efectividad de controles | Controles efectivos / controles probados × 100 |
| Assessment Coverage | Cobertura de evaluación | Requisitos evaluados / requisitos aplicables × 100 |
| Open Findings | Brechas abiertas | Número de hallazgos pendientes |
| High-Risk Findings | Hallazgos de alto riesgo | Número de hallazgos High y Critical |
| Remediation Completion | Remediación completada | Acciones cerradas / acciones comprometidas × 100 |
| Evidence Coverage | Cobertura de evidencias | Controles con evidencia válida / controles evaluados × 100 |
| Overdue Findings | Hallazgos vencidos | Hallazgos fuera de fecha |
| Audit Finding Recurrence | Recurrencia | Hallazgos repetidos / hallazgos totales × 100 |

## 16. Ciclo de auditoría y mejora continua

El ciclo de auditoría permitirá verificar periódicamente la efectividad de los controles y actualizar políticas, procedimientos y mecanismos de protección conforme cambien los riesgos y obligaciones.

```mermaid
flowchart LR
    A["Identify Obligations"] --> B["Define Controls"]
    B --> C["Implement Controls"]
    C --> D["Collect Evidence"]
    D --> E["Test and Audit"]
    E --> F["Identify Gaps"]
    F --> G["Remediate"]
    G --> H["Validate Effectiveness"]
    H --> I["Update Compliance Baseline"]
    I --> A
```

## 17. Roadmap de implementación

El despliegue de la capacidad de compliance se realizará progresivamente, comenzando por el inventario de obligaciones y la definición de responsables, para avanzar hacia evidencia centralizada, monitoreo y automatización.

| Fase | Periodo | Iniciativas |
|---|---|---|
| Foundation | Meses 1–3 | Obligations Inventory, Compliance Scope |
| Standardization | Meses 4–6 | Control Library, Ownership |
| Integration | Meses 7–12 | Evidence Repository, Risk Management |
| Automation | Meses 13–18 | Continuous Controls Monitoring |
| Optimization | Meses 19–24 | Audit Analytics, Continuous Assurance |

## 18. Resultado esperado

La Compliance Matrix proporcionará a NovaTelco un mecanismo estructurado para identificar, relacionar, evaluar y demostrar el cumplimiento de sus obligaciones y estándares. Su implementación permitirá mejorar la trazabilidad de controles, gestionar riesgos, fortalecer auditorías y mantener una visión consolidada del cumplimiento en los dominios de negocio, tecnología, seguridad, datos e inteligencia artificial.
