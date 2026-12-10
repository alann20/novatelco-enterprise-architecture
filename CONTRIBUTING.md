# Guía de contribución — NovaTelco Enterprise Architecture

¡Gracias por tu interés en contribuir al proyecto **NovaTelco Enterprise Architecture**!

Este documento establece las directrices, estándares y procedimientos para colaborar en el desarrollo, mantenimiento y evolución de la arquitectura empresarial de referencia de NovaTelco.

El objetivo es mantener una documentación arquitectónica consistente, estructurada, técnicamente fundamentada y alineada con las mejores prácticas de la industria de telecomunicaciones.

## 1. Objetivo del proyecto

NovaTelco Enterprise Architecture es un modelo de referencia que integra las siguientes disciplinas:

- Arquitectura Empresarial (Enterprise Architecture).
- Arquitectura de Negocio (Business Architecture).
- Arquitectura de Aplicaciones (TM Forum ODA).
- Arquitectura de Datos (TM Forum SID y Data Mesh).
- Inteligencia Artificial y Automatización (MLOps, LLMOps, AIOps y AgentOps).
- Arquitectura Cloud y Telco Cloud.
- Infraestructura 5G Standalone y Autonomous Networks.
- Arquitectura de Seguridad (Zero Trust y Telco Security).
- Gobierno Tecnológico y Gestión de Transformación.

Las contribuciones deberán fortalecer la coherencia, interoperabilidad, seguridad y evolución de estos dominios.

## 2. Tipos de contribuciones

Se aceptan contribuciones relacionadas con:

| Tipo de contribución | Descripción |
|---|---|
| Arquitectura empresarial | Capacidades, procesos, modelos operativos y gobierno. |
| Arquitectura de aplicaciones | Componentes ODA, microservicios, APIs e integración. |
| Arquitectura de datos | SID, Data Mesh, Data Lakehouse, gobierno y calidad. |
| Inteligencia artificial | GenAI, agentes autónomos, MLOps, LLMOps y AIOps. |
| Cloud y DevSecOps | Kubernetes, infraestructura como código, GitOps y automatización. |
| Telecomunicaciones | 5G Core, Network Slicing, Telco Cloud y Autonomous Networks. |
| Ciberseguridad | Zero Trust, IAM, seguridad cloud, AI Security y cumplimiento. |
| Diagramas y modelos | Mermaid, UML, ArchiMate y modelos de referencia. |
| Documentación | Correcciones, mejoras, nuevas secciones y referencias técnicas. |

## 3. Estructura de documentación

Las contribuciones deberán respetar la organización general del repositorio:

```text
NovaTelco-Enterprise-Architecture/
│
├── README.md
├── CONTRIBUTING.md
├── LICENSE
│
├── docs/
│   ├── 01-enterprise-architecture/
│   ├── 02-application-architecture/
│   ├── 03-data-architecture/
│   ├── 04-ai-and-automation/
│   ├── 05-cloud-and-5g/
│   ├── 06-security-architecture/
│   └── 07-roadmap-and-governance/
│
├── diagrams/
│   ├── business/
│   ├── applications/
│   ├── data/
│   ├── ai/
│   ├── cloud/
│   ├── network/
│   └── security/
│
├── adr/
│   └── architecture-decisions/
│
└── references/
    ├── standards/
    ├── frameworks/
    └── technical-documentation/
```

La estructura es una organización de referencia y podrá evolucionar conforme crezca el proyecto.

## 4. Estándares de documentación

Toda contribución deberá cumplir los siguientes lineamientos:

- Utilizar Markdown compatible con GitHub.
- Mantener los títulos y subtítulos con una jerarquía consistente.
- Utilizar tablas para documentar capacidades, componentes, responsabilidades y tecnologías.
- Incorporar diagramas Mermaid cuando faciliten la comprensión de la arquitectura.
- Mantener una redacción técnica, clara y orientada a arquitectura empresarial.
- Documentar siglas y conceptos técnicos cuando aparezcan por primera vez.
- Evitar duplicidad de información entre dominios.
- Identificar claramente los supuestos, dependencias y restricciones arquitectónicas.
- Incorporar referencias técnicas cuando se utilicen estándares o especificaciones externas.

## 5. Estándares de diagramación

Los diagramas deberán utilizar convenciones visuales consistentes y representar correctamente las relaciones entre componentes.

Se aceptan los siguientes formatos:

| Formato | Uso recomendado |
|---|---|
| Mermaid | Diagramas de arquitectura, flujos, secuencias y dependencias. |
| UML | Diagramas de componentes, despliegue y secuencia. |
| ArchiMate | Modelado de arquitectura empresarial. |
| C4 Model | Contexto, contenedores, componentes y despliegue de software. |
| PlantUML | Diagramas técnicos y modelos UML. |

Los diagramas deberán:

- Incluir un título descriptivo.
- Identificar dominios, capas y componentes.
- Mostrar relaciones y flujos de comunicación.
- Evitar conexiones ambiguas o elementos sin propósito arquitectónico.
- Mantener consistencia con las matrices y descripciones asociadas.
- Ser compatibles con las herramientas de visualización documentadas.

## 6. Referencias y estándares técnicos

Las propuestas deberán utilizar referencias reconocidas y vigentes cuando sean aplicables.

| Dominio | Marcos y estándares de referencia |
|---|---|
| Enterprise Architecture | TOGAF 10, ArchiMate, COBIT. |
| Business Architecture | TM Forum eTOM, BIAN, ARTS. |
| Telecomunicaciones | TM Forum ODA, SID, Open APIs, 3GPP. |
| Data Architecture | DAMA-DMBOK, DCAM, TM Forum SID. |
| Cloud Architecture | AWS Well-Architected, Azure Well-Architected, Google Cloud Architecture Framework. |
| AI Governance | ISO/IEC 42001, NIST AI RMF. |
| AI Security | OWASP Top 10 for LLM Applications, OWASP Top 10 for Agentic Applications, MITRE ATLAS. |
| Cybersecurity | ISO/IEC 27001, NIST CSF, NIST SP 800-207. |
| Risk Management | NIST RMF, COBIT, ISO 31000. |
| FinOps | FinOps Framework
