# Identity and Access Management — IAM & CIAM — NovaTelco

## 1. Introducción

La arquitectura de Identity and Access Management (IAM) y Customer Identity and Access Management (CIAM) de NovaTelco establecerá las capacidades para gestionar identidades, autenticación, autorización, privilegios y ciclo de vida de acceso de colaboradores, clientes, proveedores, socios comerciales, dispositivos y workloads. El modelo diferenciará las necesidades de identidad corporativa y de clientes, integrando SSO, MFA, federación, gestión de privilegios, autenticación adaptativa y estándares como OAuth 2.0, OpenID Connect, SAML 2.0 y SCIM.

## 2. Objetivos

Los objetivos de la arquitectura IAM y CIAM definirán las capacidades necesarias para establecer un modelo centralizado de gestión de identidades, proteger los recursos empresariales y digitales, y garantizar que cada usuario o sistema tenga únicamente los permisos requeridos para realizar sus actividades. Estas capacidades estarán alineadas con los principios de Zero Trust, Least Privilege y Security by Design.

- Centralizar la gestión del ciclo de vida de identidades.
- Implementar autenticación segura y escalable.
- Habilitar Single Sign-On para usuarios corporativos.
- Proteger canales digitales y aplicaciones de clientes.
- Gestionar accesos privilegiados.
- Automatizar altas, modificaciones y bajas.
- Aplicar RBAC y ABAC.
- Integrar identidades humanas, técnicas y de workloads.

## 3. Diferencias entre IAM y CIAM

La arquitectura distinguirá entre IAM y CIAM debido a que ambos dominios administran identidades con necesidades operativas, funcionales y de experiencia diferentes. IAM estará orientado a la protección de los recursos corporativos y la administración de accesos internos, mientras que CIAM estará enfocado en proporcionar experiencias digitales seguras, escalables y de baja fricción para clientes y usuarios externos.

| Dimensión | IAM | CIAM |
|---|---|---|
| Usuarios | Colaboradores, proveedores | Clientes y usuarios externos |
| Propósito | Seguridad empresarial | Experiencia digital segura |
| Autenticación | SSO, MFA | Adaptive Authentication |
| Autorización | RBAC, ABAC | Customer Entitlements |
| Escalabilidad | Controlada por organización | Alta concurrencia |
| Integración | HR, ERP, aplicaciones | CRM, Commerce, canales |
| Identidad | Workforce Identity | Customer Identity |
| Ciclo de vida | Joiner, Mover, Leaver | Registration, Update, Deletion |

## 4. Arquitectura de referencia

La arquitectura de referencia establecerá la distribución de los componentes responsables de administrar las identidades corporativas y de clientes, así como los servicios compartidos de federación, autorización, directorios y aprovisionamiento. La separación de dominios permitirá mantener controles específicos para cada tipo de identidad, mientras que los servicios compartidos facilitarán la integración segura con aplicaciones empresariales, APIs, plataformas cloud y sistemas OSS/BSS.

El siguiente diagrama representa la interacción entre Workforce Identity, Customer Identity, Shared Identity Services y el ecosistema de aplicaciones de NovaTelco, mostrando los principales flujos de autenticación, federación, autorización y aprovisionamiento.

```mermaid
flowchart TB
    subgraph Workforce["Workforce Identity"]
        EMP["Employees"]
        PART["Partners / Vendors"]
        IDP["Enterprise Identity Provider"]
        SSO["SSO / MFA"]
        PAM["Privileged Access Management"]
        IGA["Identity Governance"]
    end

    subgraph Customer["Customer Identity"]
        CUST["Customers"]
        REG["Registration / Login"]
        AUTH["Adaptive Authentication"]
        CONSENT["Consent Management"]
        PROFILE["Customer Identity Profile"]
    end

    subgraph IdentityServices["Shared Identity Services"]
        FED["Identity Federation"]
        POLICY["Authorization Policies"]
        DIR["Directory Services"]
        SCIM["SCIM Provisioning"]
    end

    subgraph Applications["Enterprise and Digital Ecosystem"]
        APP["Enterprise Applications"]
        API["API Gateway"]
        CRM["CRM / Customer Platforms"]
        CLOUD["Cloud / Kubernetes"]
        OSS["OSS / BSS"]
    end

    EMP --> IDP
    PART --> IDP
    IDP --> SSO
    IDP --> IGA
    IDP --> PAM

    CUST --> REG
    REG --> AUTH
    AUTH --> PROFILE
    PROFILE --> CONSENT

    SSO --> FED
    PROFILE --> FED
    FED --> POLICY
    POLICY --> APP
    POLICY --> API
    POLICY --> CRM
    POLICY --> CLOUD
    POLICY --> OSS

    IGA --> DIR
    DIR --> SCIM
    SCIM --> APP
```

## 5. Gestión del ciclo de vida de identidades

La gestión del ciclo de vida de identidades permitirá administrar de forma controlada las altas, modificaciones, revisiones y bajas de usuarios corporativos y cuentas técnicas. Este proceso estará alineado con el modelo Joiner, Mover y Leaver, integrando eventos de Recursos Humanos, cambios organizacionales, asignación de responsabilidades y políticas de acceso para mantener actualizados los privilegios durante toda la relación de una identidad con NovaTelco.

La siguiente matriz describe los principales eventos del ciclo de vida y las acciones que deberán ejecutarse para garantizar que los accesos se asignen, modifiquen o revoquen de acuerdo con las necesidades operativas y los principios de mínimo privilegio.

| Proceso | Evento | Acción |
|---|---|---|
| Joiner | Incorporación | Crear identidad y asignar roles |
| Mover | Cambio de puesto | Reevaluar y modificar permisos |
| Leaver | Baja | Revocar sesiones, credenciales y accesos |
| Contractor | Alta temporal | Acceso con expiración |
| Privileged User | Elevación | JIT y aprobación |
| Service Account | Creación | Identidad técnica y propietario |

### 5.1. Flujo Joiner-Mover-Leaver

El flujo Joiner-Mover-Leaver automatizará las actividades relacionadas con la creación, modificación y desactivación de identidades a partir de eventos organizacionales o administrativos. Cada evento deberá activar las validaciones correspondientes, aplicar las políticas de aprovisionamiento y conservar evidencias de las acciones realizadas para facilitar auditorías y revisiones de acceso.

El siguiente diagrama representa el proceso de gestión de identidades desde la recepción del evento hasta la provisión o revocación de permisos, incluyendo las actividades de certificación y validación de accesos.

```mermaid
flowchart TD
    A["HR or Identity Lifecycle Event"] --> B{"Event Type"}

    B -->|Joiner| C["Create Identity"]
    B -->|Mover| D["Review Existing Access"]
    B -->|Leaver| E["Disable Identity"]

    C --> F["Assign Roles and Groups"]
    D --> G["Update Entitlements"]
    E --> H["Revoke Sessions and Credentials"]

    F --> I["Access Certification"]
    G --> I
    H --> J["Audit and Evidence"]

    I --> K{"Approved?"}
    K -->|Yes| L["Provision Access"]
    K -->|No| M["Remove or Adjust Access"]

    L --> J
    M --> J
```

## 6. Autenticación y autorización

Las capacidades de autenticación y autorización permitirán verificar la identidad de los usuarios, aplicaciones y servicios, así como determinar los recursos y operaciones a los que podrán acceder. La arquitectura combinará protocolos de federación, mecanismos de autenticación robusta y modelos de autorización basados en roles, atributos y contexto, garantizando controles consistentes en los canales digitales y corporativos.

La siguiente matriz presenta los principales estándares y tecnologías de referencia que permitirán implementar estas capacidades dentro del ecosistema NovaTelco.

| Capacidad | Estándar / Tecnología | Uso |
|---|---|---|
| Federation | SAML 2.0, OIDC | SSO |
| Authentication | MFA, FIDO2 | Validación de identidad |
| Authorization | OAuth 2.0, RBAC, ABAC | Acceso a recursos |
| Provisioning | SCIM 2.0 | Gestión de cuentas |
| API Security | OAuth 2.0 scopes | Autorización de APIs |
| Privileged Access | PAM, JIT | Cuentas privilegiadas |
| Workload Identity | mTLS, SPIFFE/SPIRE | Servicios y workloads |

## 7. Modelo RBAC y ABAC

El modelo de control de acceso combinará Role-Based Access Control (RBAC) y Attribute-Based Access Control (ABAC) para administrar permisos de acuerdo con las funciones organizacionales y las características del usuario, recurso, acción y contexto. RBAC proporcionará una estructura de asignación de permisos basada en roles, mientras que ABAC permitirá establecer restricciones dinámicas según atributos como departamento, clasificación de información, ubicación y ambiente tecnológico.

La siguiente matriz presenta ejemplos de aplicación de ambos modelos en los dominios funcionales y tecnológicos de NovaTelco.

| Modelo | Ejemplo | Aplicación |
|---|---|---|
| RBAC | Network Engineer | Acceso a herramientas de red |
| RBAC | Data Engineer | Acceso a pipelines de datos |
| ABAC | Department = Finance | Restringir información financiera |
| ABAC | Resource Classification = Confidential | Exigir autorización adicional |
| ABAC | Environment = Production | Limitar operaciones críticas |

## 8. Customer Identity Management

Customer Identity Management permitirá administrar las identidades digitales de los clientes durante su interacción con los canales comerciales y de atención de NovaTelco. Esta capacidad integrará los procesos de registro, autenticación, administración de perfiles, preferencias, consentimiento y recuperación de cuentas, proporcionando una experiencia consistente y segura en aplicaciones móviles, portales web y servicios digitales.

Las principales capacidades funcionales que conformarán el dominio CIAM serán las siguientes:

- Customer Registration and Login.
- Passwordless Authentication.
- MFA y Adaptive Authentication.
- Customer Profile Management.
- Identity Federation.
- Consent and Preference Management.
- Account Recovery.
- Fraud Detection.
- Customer Access Analytics.

## 9. Gestión de accesos privilegiados

La gestión de accesos privilegiados establecerá controles reforzados para las cuentas administrativas y las identidades con permisos de alto impacto sobre aplicaciones, infraestructura, plataformas cloud, bases de datos y componentes de red. El modelo PAM aplicará los principios de Just-in-Time Access y Just-Enough Access, complementados con custodia de credenciales, aprobación de solicitudes, registro de sesiones y mecanismos controlados de acceso de emergencia.

La siguiente matriz describe los controles que deberán implementarse para reducir la exposición de cuentas privilegiadas y mantener trazabilidad sobre las actividades administrativas.

| Control | Descripción |
|---|---|
| Just-in-Time Access | Elevación temporal |
| Just-Enough Access | Permisos mínimos |
| Credential Vaulting | Custodia de credenciales |
| Session Recording | Registro de sesiones |
| Approval Workflow | Aprobación de accesos |
| Credential Rotation | Rotación periódica |
| Break Glass | Acceso de emergencia controlado |

## 10. Integración con el ecosistema NovaTelco

La integración de IAM y CIAM con el ecosistema empresarial permitirá centralizar la autenticación, autorización y administración de identidades en los diferentes dominios tecnológicos y funcionales. Los mecanismos de integración facilitarán el intercambio seguro de información de identidad con aplicaciones corporativas, plataformas comerciales, APIs, infraestructura cloud, Kubernetes y sistemas OSS/BSS, manteniendo políticas consistentes de acceso y trazabilidad.

La siguiente matriz identifica los principales sistemas y las capacidades de integración que deberán habilitarse para conectar los servicios de identidad con las plataformas de NovaTelco.

| Sistema | Integración |
|---|---|
| HR / ERP | Ciclo de vida de colaboradores |
| CRM | Identidad y perfil de clientes |
| Commerce | Login y customer entitlements |
| API Gateway | OAuth 2.0 / OIDC |
| Kubernetes | Workload Identity |
| Cloud Platforms | Federated Identity |
| OSS/BSS | Accesos operativos |
| SIEM | Eventos de autenticación y autorización |

## 11. Seguridad y cumplimiento

La seguridad y el cumplimiento establecerán los requisitos necesarios para proteger las identidades, credenciales, sesiones y mecanismos de autorización durante todo el ciclo de vida de los accesos. La arquitectura deberá contemplar segregación de funciones, revisión periódica de permisos, protección de credenciales, autenticación resistente al phishing cuando sea posible, trazabilidad y alineación con los estándares de seguridad y gestión de identidades aplicables.

La siguiente matriz presenta los principales estándares y marcos de referencia que servirán como base para definir controles, políticas y mecanismos de validación de la arquitectura IAM y CIAM.

| Framework | Aplicación |
|---|---|
| NIST SP 800-63 | Digital Identity Guidelines |
| NIST SP 800-207 | Zero Trust |
| ISO/IEC 27001 | Controles de acceso |
| ISO/IEC 27002 | Identity and Access Management |
| OAuth 2.0 | Authorization Framework |
| OpenID Connect | Authentication Layer |
| FIDO2 | Passwordless Authentication |
| SCIM 2.0 | Identity Provisioning |

## 12. KPIs

Los indicadores clave de desempeño permitirán medir la efectividad de las capacidades IAM y CIAM, evaluar la cobertura de los controles de autenticación y autorización, y monitorear la eficiencia de los procesos de aprovisionamiento y revocación de accesos. Su seguimiento facilitará identificar brechas de seguridad, oportunidades de automatización y mejoras en la experiencia de autenticación de clientes y colaboradores.

La siguiente matriz establece los principales KPI que NovaTelco deberá monitorear para evaluar la madurez y el desempeño de su arquitectura de gestión de identidades.

| KPI | Objetivo |
|---|---|
| MFA Coverage | Cobertura de autenticación multifactor |
| SSO Adoption | Adopción de Single Sign-On |
| Orphan Accounts | Reducir cuentas sin propietario |
| Access Review Completion | Revisiones de acceso completadas |
| Provisioning Time | Reducir tiempo de aprovisionamiento |
| Deprovisioning Time | Reducir tiempo de revocación |
| Privileged Account Coverage | Cobertura de PAM |
| Customer Authentication Success | Experiencia de autenticación CIAM |

## 13. Resultado esperado

La implementación de la arquitectura IAM/CIAM permitirá a NovaTelco establecer una gestión centralizada, escalable y gobernada de identidades, diferenciando las necesidades de usuarios corporativos, clientes digitales, proveedores y servicios tecnológicos. La integración de autenticación robusta, autorización contextual, gestión de privilegios, automatización del ciclo de vida y monitoreo continuo habilitará un modelo de acceso seguro, auditable y alineado con los principios de Zero Trust, Least Privilege y Security by Design.
