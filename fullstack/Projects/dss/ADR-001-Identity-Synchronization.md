# ADR-001: Sincronización de Identidades Keycloak (Capa 5 IAM)

## 1. Contexto y Problema

El sistema **DSS-DW-ML** de la UATF requiere gestionar identidades y un sistema de permisos basado en el contexto académico (ej. un usuario es Director de la Carrera ID 12).

Según el diseño arquitectónico de la **Capa 5 (IAM)**, utilizamos **Keycloak** como Identity Provider (IdP) corporativo, el cual se encarga de la autenticación y la emisión de tokens JWT (RS256) con roles globales como `DIRECTOR`, `DECANO` o `RECTOR`.

Sin embargo, el **Auth Service** (Resource Server desarrollado en Spring Boot) tiene su propio dominio de negocio (Bounded Context) respaldado por su propia base de datos PostgreSQL. Este servicio debe mapear el UUID genérico de Keycloak con las tablas relacionales de la UATF (Facultades, Carreras) para aplicar políticas granulares de acceso a datos (ej. RLS en el Data Warehouse).

El desafío es: **¿Cómo y en qué momento se crea el registro del usuario en la base de datos del `auth-service` para que se le pueda asignar su contexto académico?**

## 2. Alternativas Consideradas

### Opción A: Fat IdP (Todo en Keycloak)
Guardar todo el contexto académico (`faculty_id`, `career_id`) como *Custom Attributes* dentro de la base de datos de Keycloak y volcarlo directamente en el payload del JWT.
*   **Pros:** Arquitectura simple. No requiere sincronización ni webhooks.
*   **Contras:** Fuga grave de la lógica de negocio hacia Keycloak. Configurar reglas de negocio complejas (ej. "Un Rector no puede tener un ID de carrera") requeriría codificar SPIs en Java dentro de Keycloak, acoplando el sistema. Impide que otros microservicios hagan cruces de datos (JOINs) eficientes si necesitan referencias de usuarios, al no existir una tabla local de usuarios en el backend.

### Opción B: Sincronización Just-in-Time (Lazy Provisioning)
No usar webhooks. Cuando el usuario se autentica en la SPA por primera vez y llama al endpoint `/api/v1/auth/me`, el `auth-service` extrae su `keycloak_id` del token JWT. Si no existe en la tabla de usuarios, lo inserta en ese mismo instante.
*   **Pros:** Cero complejidad de infraestructura. Elimina la necesidad de exponer endpoints para webhooks.
*   **Contras:** El usuario **no existe** en el backend hasta que inicia sesión. Por lo tanto, un Administrador de Sistemas de la UATF no puede asignarle una Carrera a un Director recién contratado antes de entregarle sus credenciales, rompiendo el flujo operativo deseado.

### Opción C: Sincronización Event-Driven (Webhook / Event Listener SPI)
Instalar un plugin en Keycloak que actúe como un *Event Listener*. En el momento exacto en que Keycloak emite el evento interno `REGISTER` (o `UPDATE`), el plugin dispara una petición HTTP POST segura hacia el `auth-service` (`/api/v1/auth/sync`) con el UUID y el rol del usuario.
*   **Pros:** La base de datos del `auth-service` es una réplica exacta y en tiempo real. Los administradores pueden pre-configurar el contexto académico del usuario inmediatamente después de crearlo, antes de que este haga su primer login.
*   **Contras:** Introduce complejidad de sistemas distribuidos (redes, tolerancia a fallos, reintentos). Requiere configuración de seguridad inter-servicios.

## 3. Decisión Arquitectónica

Se adopta la **Opción C**. 

**Justificación:**
A pesar de introducir complejidad distribuida y requerir manejo de idempotencia y reintentos, **el flujo operativo de la UATF es el factor decisivo**. La restricción de negocio dicta que el entorno de las autoridades académicas debe estar 100% pre-configurado y listo para usar en el momento en que reciben sus credenciales. La Opción C es la única alternativa que permite al Administrador gestionar los permisos granulares de un usuario de forma asíncrona a su primer login.

---

## 4. Diagrama de Integración Detallado (Zoom a Capa 5 - IAM)

A continuación, se detalla microscópicamente el flujo de interacciones técnicas entre los componentes de la Capa 5.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrador UATF
    box rgba(198, 40, 40, 0.1) Keycloak Container
    participant K_UI as Keycloak Admin Console
    participant K_DB as Keycloak DB (PostgreSQL)
    participant SPI as Event Listener SPI (Plugin)
    end
    participant API as API Gateway (Traefik)
    box rgba(21, 101, 192, 0.1) Auth Service Container
    participant AuthS as Auth Service (Spring Boot)
    participant Auth_DB as Auth DB (PostgreSQL)
    end

    Note over Admin, Auth_DB: FASE 1: Creación de Identidad SSO
    Admin->>K_UI: Crea usuario 'jrodriguez' y asigna rol 'DIRECTOR'
    K_UI->>K_DB: Inserta registro (UUID: 1234-abcd)
    K_DB-->>SPI: Dispara Internal Event (Action: REGISTER)
    
    Note over SPI, Auth_DB: FASE 2: Sincronización Event-Driven (Webhook)
    SPI->>API: HTTP POST /api/v1/auth/sync<br/>(Header: X-Sync-Token, Body: {uuid, email, roles})
    API->>AuthS: Enruta petición (Validación de Red Interna/TLS)
    AuthS->>AuthS: Validar Idempotencia (¿Existe 1234-abcd?)
    AuthS->>Auth_DB: INSERT INTO users (keycloak_id, email, roles)
    Auth_DB-->>AuthS: 1 row affected
    AuthS-->>SPI: HTTP 200 OK
    
    Note over Admin, Auth_DB: FASE 3: Asignación de Contexto de Negocio
    Admin->>AuthS: GET /api/v1/users (desde UATF Custom Dashboard)
    AuthS->>Auth_DB: SELECT * FROM users
    Auth_DB-->>AuthS: Lista de usuarios (incluye UUID: 1234-abcd)
    AuthS-->>Admin: Muestra a 'jrodriguez' (Status: Pendiente de Contexto)
    Admin->>AuthS: PUT /api/v1/users/1234-abcd/context<br/>(Body: {career_id: 12})
    AuthS->>Auth_DB: UPDATE users SET career_id = 12 WHERE keycloak_id = '1234-abcd'
    
    Note over Admin, Auth_DB: FASE 4: Consumo Final (Primer acceso de la Autoridad)
    actor User as Autoridad (jrodriguez)
    User->>K_UI: Login en SPA con Credenciales
    K_UI-->>User: Retorna Access Token JWT (RS256)
    User->>API: GET /api/v1/auth/me <br/>(Authorization: Bearer <JWT>)
    API->>AuthS: Request
    AuthS->>AuthS: Spring Security Resource Server valida Firma JWT usando JWK Set
    AuthS->>Auth_DB: SELECT * FROM users WHERE keycloak_id = '1234-abcd'
    Auth_DB-->>AuthS: Contexto: Carrera 12
    AuthS-->>User: Retorna Perfil Completo (Listo para renderizar KPIs de la carrera 12)
```

## 5. Consecuencias y Mitigación de Riesgos

1. **Riesgo de Fallo en Red (Webhook Perdido):** Si el `auth-service` está caído en el Paso 4, Keycloak no podrá enviar el webhook.
   * *Mitigación:* El SPI debe configurarse para soportar reintentos exponenciales. Adicionalmente, el Auth Service expondrá un job cron o un endpoint de resincronización manual que consulte la API de Keycloak para recuperar usuarios huérfanos.
2. **Riesgo de Seguridad en Endpoint Público:** Un atacante inyecta usuarios falsos llamando al endpoint `/sync`.
   * *Mitigación:* El endpoint no requiere Bearer Token de usuario, sino un API-KEY asimétrico estático (`X-Sync-Token`) que solo el SPI de Keycloak conoce. El API Gateway (Traefik) bloqueará accesos externos a esta ruta, permitiendo solo tráfico proveniente de la subred interna de Docker donde habita Keycloak.
