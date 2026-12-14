# MLOps & LLMOps Architecture — NovaTelco

## 1. Introducción

La arquitectura MLOps y LLMOps establecerá las prácticas, procesos y componentes tecnológicos necesarios para administrar el ciclo de vida de modelos de Machine Learning y Large Language Models dentro de NovaTelco. Su propósito será garantizar que los modelos puedan desarrollarse, evaluarse, desplegarse, monitorearse y evolucionar de manera controlada, reproducible y alineada con los requisitos de negocio y seguridad.

MLOps proporcionará capacidades para automatizar el entrenamiento, validación, versionamiento y despliegue de modelos predictivos. LLMOps extenderá estas prácticas al ecosistema de modelos generativos, incorporando administración de prompts, evaluación de respuestas, gestión de contextos, bases vectoriales, guardrails, monitoreo de consumo y control de versiones de modelos y aplicaciones GenAI.

## 2. Objetivos

La arquitectura MLOps y LLMOps establecerá los objetivos necesarios para industrializar el desarrollo y operación de soluciones de inteligencia artificial en NovaTelco. Estos objetivos estarán orientados a automatizar los procesos de ingeniería, garantizar la reproducibilidad de los experimentos, fortalecer los mecanismos de evaluación y mantener controles de calidad, seguridad, desempeño y costos durante todo el ciclo de vida de los modelos.

- Estandarizar el ciclo de vida de modelos ML y LLM.
- Automatizar entrenamiento y despliegue.
- Implementar CI/CD y CT para Machine Learning.
- Administrar datasets, features y modelos.
- Versionar prompts y configuraciones.
- Evaluar calidad y seguridad de respuestas.
- Monitorear drift y degradación.
- Controlar costos y consumo de modelos.
- Garantizar reproducibilidad y trazabilidad.

## 3. Diferencias entre MLOps y LLMOps

MLOps y LLMOps compartirán prácticas de automatización, versionamiento, evaluación y monitoreo, pero tendrán responsabilidades específicas de acuerdo con la naturaleza de los modelos y las aplicaciones que administran. MLOps se enfocará principalmente en modelos predictivos y sus datos de entrenamiento, mientras que LLMOps incorporará capacidades adicionales para gestionar prompts, recuperación de conocimiento, inferencia generativa, calidad contextual y riesgos asociados con modelos de lenguaje.

| Dimensión | MLOps | LLMOps |
|---|---|---|
| Modelo | Modelos predictivos y estadísticos. | Modelos de lenguaje. |
| Datos | Datasets estructurados y no estructurados. | Contexto, documentos y datasets. |
| Entrenamiento | Training y retraining. | Fine-tuning cuando aplique. |
| Versionamiento | Model Registry. | Model Registry y Prompt Registry. |
| Evaluación | Accuracy, Precision, Recall. | Groundedness, Relevance, Safety. |
| Inferencia | Model Serving. | LLM Gateway / Inference API. |
| Monitoreo | Drift y performance. | Tokens, latencia, costo y calidad. |
| Seguridad | Data Protection. | Prompt Injection, leakage y tool abuse. |

## 4. Arquitectura de referencia

La arquitectura integrará repositorios de código, datos, features, modelos y prompts con mecanismos automatizados de integración, evaluación y despliegue. Los pipelines permitirán controlar los artefactos desde su creación hasta su publicación en ambientes productivos, manteniendo trazabilidad entre datasets, código, modelos, configuraciones y resultados de evaluación.

El siguiente diagrama representa la interacción entre los equipos de desarrollo, los repositorios de artefactos, los pipelines de MLOps y LLMOps, los entornos de ejecución y las capacidades de observabilidad y gobierno. Esta separación permitirá mantener procesos independientes para modelos predictivos y generativos, aprovechando servicios compartidos de infraestructura, seguridad y automatización.

```mermaid id="5vkr8p"
flowchart TB
    subgraph Development["Development"]
        A["Data Scientists"]
        B["ML Engineers"]
        C["AI Engineers"]
        D["Git Repository"]
    end

    subgraph Data["Data and Artifacts"]
        E["Data Lakehouse"]
        F["Feature Store"]
        G["Model Registry"]
        H["Prompt Registry"]
        I["Vector Database"]
    end

    subgraph Pipelines["MLOps / LLMOps Pipelines"]
        J["CI Pipeline"]
        K["Data Validation"]
        L["Training / Fine-Tuning"]
        M["Model Evaluation"]
        N["Security Testing"]
        O["CD Pipeline"]
    end

    subgraph Runtime["Production Runtime"]
        P["ML Model Serving"]
        Q["LLM Gateway"]
        R["RAG Runtime"]
        S["Agent Runtime"]
    end

    subgraph Monitoring["Observability and Governance"]
        T["Model Monitoring"]
        U["LLM Evaluation"]
        V["Drift Detection"]
        W["Cost and Token Monitoring"]
        X["AI Governance"]
    end

    A --> D
    B --> D
    C --> D

    E --> K
    F --> L
    D --> J
    J --> K
    K --> L
    L --> M
    M --> N
    G --> M
    H --> N
    I --> R
    N --> O

    O --> P
    O --> Q
    Q --> R
    R --> S

    P --> T
    Q --> U
    R --> U
    T --> V
    U --> W

    X -.-> Pipelines
    X -.-> Runtime
    X -.-> Monitoring
```

## 5. Ciclo de vida MLOps

El ciclo de vida MLOps establecerá las etapas necesarias para transformar los datos en modelos predictivos listos para operar en ambientes productivos. El proceso incluirá preparación de datos, ingeniería de características, entrenamiento, evaluación, registro, validación de seguridad y despliegue. Se incorporarán mecanismos de retroalimentación y monitoreo continuo para identificar desviaciones y activar procesos de reentrenamiento cuando el desempeño del modelo se degrade.

El siguiente diagrama representa el flujo de control y los puntos de decisión que determinarán si un modelo cumple los umbrales de desempeño y los requisitos necesarios para su publicación. También contempla la remediación de hallazgos y la retroalimentación desde producción hacia las etapas de preparación y entrenamiento.

```mermaid id="8j2f4w"
flowchart TD
    A["Data Collection"] --> B["Data Preparation"]
    B --> C["Feature Engineering"]
    C --> D["Model Training"]
    D --> E["Model Evaluation"]

    E --> F{"Performance Threshold Met?"}

    F -->|No| G["Tune Model"]
    G --> D

    F -->|Yes| H["Register Model"]
    H --> I["Security and Compliance Validation"]

    I --> J{"Approved for Deployment?"}

    J -->|No| K["Remediate Findings"]
    K --> I

    J -->|Yes| L["Deploy Model"]
    L --> M["Production Monitoring"]
    M --> N{"Drift or Performance Degradation?"}

    N -->|Yes| O["Trigger Retraining"]
    O --> B

    N -->|No| P["Continue Monitoring"]
    P --> M
```

## 6. Ciclo de vida LLMOps

El ciclo de vida LLMOps administrará las actividades necesarias para construir, evaluar y operar aplicaciones basadas en modelos de lenguaje. Además de la selección del modelo y configuración de prompts, contemplará la preparación del contexto empresarial, la integración de fuentes de conocimiento, la recuperación de información mediante RAG y la aplicación de guardrails. Las evaluaciones permitirán validar la relevancia, fundamentación, seguridad y consistencia de las respuestas antes de su despliegue.

El siguiente flujo representa las etapas de configuración, preparación de conocimiento, evaluación y publicación de una solución GenAI. Los puntos de decisión permitirán identificar cuándo es necesario ajustar los prompts, la estrategia de recuperación, el modelo o los controles de seguridad antes de autorizar su operación.

```mermaid id="2f9c6m"
flowchart TD
    A["Define GenAI Use Case"] --> B["Select Foundation Model"]
    B --> C["Configure Prompts"]
    C --> D{"Requires RAG?"}

    D -->|Yes| E["Ingest Knowledge Sources"]
    E --> F["Chunk and Generate Embeddings"]
    F --> G["Build Vector Index"]
    G --> H["Configure Retrieval"]

    D -->|No| I["Prepare Model Context"]
    H --> I

    I --> J["Configure Guardrails"]
    J --> K["Evaluate Responses"]
    K --> L{"Quality and Safety Passed?"}

    L -->|No| M["Tune Prompt / Retrieval / Model"]
    M --> K

    L -->|Yes| N["Register Model and Prompt Versions"]
    N --> O["Deploy GenAI Application"]
    O --> P["Monitor Quality, Cost and Latency"]
    P --> Q{"Performance Degradation?"}

    Q -->|Yes| R["Review and Optimize"]
    R --> C

    Q -->|No| P
```

## 7. Matriz de controles del ciclo de vida

La matriz de controles establecerá los mecanismos de validación y las evidencias que deberán generarse en cada etapa del ciclo de vida de los modelos. Su propósito será garantizar que los procesos de preparación, entrenamiento, evaluación, registro, despliegue, monitoreo y retiro se ejecuten bajo criterios verificables de calidad, reproducibilidad, seguridad y cumplimiento.

| Etapa | Control | Evidencia |
|---|---|---|
| Data Preparation | Validación y calidad de datos. | Data Quality Report. |
| Training | Reproducibilidad. | Training Metadata. |
| Evaluation | Métricas de desempeño. | Evaluation Report. |
| Registration | Versionamiento. | Model Registry. |
| Security | Pruebas de vulnerabilidad. | Security Assessment. |
| Deployment | Aprobación y rollback. | Deployment Record. |
| Monitoring | Drift y desempeño. | Monitoring Dashboard. |
| Retirement | Retiro controlado. | Model Retirement Record. |

## 8. Herramientas y tecnologías de referencia

Las herramientas y tecnologías de referencia proporcionarán las capacidades necesarias para implementar los procesos de ingeniería, automatización, ejecución y monitoreo de modelos ML y aplicaciones GenAI. La selección tecnológica deberá considerar la interoperabilidad, escalabilidad, integración con la plataforma de datos, compatibilidad con entornos cloud y mecanismos de seguridad, evitando dependencias innecesarias de un proveedor específico.

| Capacidad | Tecnologías de referencia |
|---|---|
| Source Control | Git / GitHub / GitLab |
| Data Processing | Spark / PySpark |
| Experiment Tracking | MLflow o equivalente |
| Model Registry | MLflow Model Registry o equivalente |
| Feature Store | Feast o equivalente |
| Pipeline Orchestration | Airflow / Kubeflow / equivalente |
| Containerization | Docker / OCI |
| Container Orchestration | Kubernetes |
| Model Serving | KServe / MLflow Serving / equivalente |
| LLM Gateway | Gateway empresarial de modelos |
| Vector Database | Vector DB o servicio administrado |
| Observability | OpenTelemetry / Prometheus / Grafana |

La selección tecnológica definitiva deberá evaluarse mediante criterios de interoperabilidad, costos, seguridad, capacidades operativas y compatibilidad con la plataforma cloud elegida.

## 9. Indicadores

Los indicadores permitirán evaluar la eficiencia operativa, calidad, confiabilidad, seguridad y costo de los procesos MLOps y LLMOps. Su seguimiento proporcionará visibilidad sobre la frecuencia de despliegues, estabilidad de los modelos, desempeño de los pipelines, calidad de las respuestas generativas y consumo de recursos de inferencia. Estos resultados permitirán identificar oportunidades de optimización y establecer objetivos de mejora continua.

| KPI | Descripción | Fórmula de cálculo | Fuente de información | Frecuencia |
|---|---|---|---|---|
| Model Deployment Frequency | Mide la frecuencia de despliegues de nuevas versiones de modelos en producción. | Número de despliegues exitosos por periodo. | CI/CD, Model Registry, Deployment Logs. | Semanal / Mensual |
| Model Rollback Rate | Mide el porcentaje de despliegues que requieren regresar a una versión anterior por fallas o degradación. | (Número de rollbacks / Total de despliegues) × 100. | CI/CD, Deployment Logs, Incident Management. | Mensual |
| Training Pipeline Success Rate | Evalúa la proporción de ejecuciones de pipelines de entrenamiento que finalizan correctamente. | (Ejecuciones exitosas / Total de ejecuciones) × 100. | MLflow, Kubeflow, Airflow, Pipeline Logs. | Diario / Semanal |
| Model Accuracy | Mide la proporción de predicciones correctas realizadas por un modelo respecto al total de predicciones evaluadas. | (Predicciones correctas / Total de predicciones) × 100. | Model Evaluation, MLflow, Validation Dataset. | Por versión / Mensual |
| Data Drift Detection Rate | Mide la proporción de variables monitoreadas que presentan desviaciones significativas respecto a su distribución de referencia. | (Variables con drift detectado / Total de variables monitoreadas) × 100. | Data Observability, Evidently AI, Model Monitoring. | Diario / Semanal |
| Model Latency | Mide el tiempo que tarda un modelo en procesar una solicitud y devolver una predicción. | Tiempo de respuesta por solicitud. Monitoreo de percentiles P50, P95 y P99. | Model Serving, API Gateway, OpenTelemetry. | Continuo |
| LLM Response Quality | Evalúa la calidad de las respuestas generadas por un LLM considerando relevancia, coherencia, precisión y cumplimiento de criterios de evaluación. | (Respuestas que cumplen criterios de calidad / Total de respuestas evaluadas) × 100. | LLM Evaluation, Evaluation Frameworks, User Feedback. | Diario / Semanal |
| Groundedness Score | Mide el grado en que las respuestas generadas están respaldadas por información recuperada de fuentes autorizadas. | Respuestas respaldadas por evidencia / Total de respuestas evaluadas. | RAG Evaluation, Vector Database, Knowledge Base. | Diario / Semanal |
| Token Consumption | Monitorea el volumen de tokens utilizados durante las interacciones con modelos de lenguaje. | Tokens de entrada + Tokens de salida por periodo. | LLM Gateway, Model Usage Logs, Provider Metrics. | Diario / Mensual |
| Cost per Inference | Calcula el costo promedio asociado a cada solicitud procesada por un modelo de IA. | Costo total de inferencia / Número total de inferencias. | Cloud Billing, LLM Gateway, AI Cost Monitoring. | Diario / Mensual |
| Prompt Version Adoption | Mide el porcentaje de solicitudes procesadas mediante versiones de prompts aprobadas. | (Solicitudes con prompts aprobados / Total de solicitudes) × 100. | Prompt Registry, LLM Gateway, Application Logs. | Semanal / Mensual |
| Guardrail Violation Rate | Mide el porcentaje de solicitudes o respuestas que infringen políticas de seguridad, privacidad y uso responsable de IA. | (Violaciones detectadas / Total de solicitudes evaluadas) × 100. | AI Guardrails, Security Logs, AI Observability, SIEM. | Continuo / Mensual |

Cada indicador deberá contar con una definición, fórmula de cálculo, fuente de información, responsable, periodicidad de medición y objetivo de cumplimiento. Cuando corresponda, se deberán establecer umbrales diferenciados para modelos predictivos, aplicaciones generativas y agentes inteligentes.

## 10. Resultado esperado

La implementación de MLOps y LLMOps permitirá a NovaTelco industrializar el desarrollo y operación de soluciones de inteligencia artificial, estableciendo procesos automatizados, reproducibles y gobernados. La arquitectura facilitará la evolución de modelos predictivos y generativos, mejorará su calidad y seguridad y permitirá mantener control sobre su desempeño, consumo y valor empresarial.

Como resultado, NovaTelco contará con capacidades estandarizadas para administrar modelos y aplicaciones de IA durante todo su ciclo de vida, fortaleciendo la trazabilidad, la eficiencia operativa y la adopción responsable de inteligencia artificial dentro de su estrategia Telco Cloud-Native & AI-Driven.
