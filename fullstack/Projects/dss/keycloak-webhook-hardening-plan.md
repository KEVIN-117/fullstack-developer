# Plan de Arquitectura: Hardening de Sincronización de Usuarios (Keycloak SPI)

## 1. Contexto y Objetivos de Negocio (Business Goals)
El sistema actual utiliza un Event Listener SPI en Keycloak (`keycloak-webhook`) que realiza una petición HTTP POST síncrona hacia `auth-service` cada vez que ocurre un evento de usuario (ej. `USER_CREATED`, `USER_UPDATED`). 
El objetivo de este plan es **endurecer (hardening)** este componente para garantizar la escalabilidad, tolerancia a fallos y resiliencia del sistema IAM (Keycloak) y evitar que fallos en el `auth-service` afecten la disponibilidad global.

## 2. Requerimientos y Atributos de Calidad (Architecture Drivers)
- **Desacoplamiento (Decoupling):** Keycloak no debe depender de la disponibilidad inmediata de `auth-service`.
- **Resiliencia (Resilience):** Si `auth-service` está caído, los eventos de usuario no deben perderse (requiere política de reintentos o almacenamiento persistente).
- **Prevención de Fallos en Cascada (Fault Tolerance):** Evitar el agotamiento del pool de hilos en Keycloak si `auth-service` responde lento.
- **Consistencia Eventual (Eventual Consistency):** Aceptamos un ligero retraso entre la creación del usuario en Keycloak y su réplica en `auth-service`.

---

## 3. Alternativas Arquitectónicas, Diagramas y Análisis de Trade-offs

A continuación se evalúan gráficamente dos estrategias para evolucionar hacia una arquitectura orientada a eventos segura.

### Opción A: Hardening del Webhook actual (Síncrono Asíncrono con Resilience4j)
Consiste en mantener el Webhook HTTP, pero introducir la librería **Resilience4j** en el SPI de Keycloak para implementar *Circuit Breaker* y *Retry*. Para no bloquear el hilo principal de Keycloak, el envío HTTP se delegará a un pool de hilos asíncrono (`CompletableFuture`).

#### Diagrama de Arquitectura de Software
```mermaid
flowchart LR
    A((Usuario)) -->|Registra/Edita| B[Keycloak Core]
    
    subgraph "Contenedor: uatf-keycloak"
        B -->|Evento interno| C(Webhook SPI)
        C <-->|Gestiona Reintentos| D{Resilience4j}
        D -.->|Hilo Asíncrono| E((Executor Service))
    end
    
    E ==>|HTTP POST /auth/sync| F[Auth Service]
    
    subgraph "Contenedor: uatf-auth-service"
        F --> G[(PostgreSQL)]
    end
```

#### Diagrama de Secuencia
```mermaid
sequenceDiagram
    participant User as Usuario
    participant KC as Keycloak Core
    participant SPI as Webhook SPI (Asíncrono)
    participant Auth as Auth Service

    User->>KC: Registrar usuario
    KC->>SPI: Dispara evento (USER_CREATED)
    
    Note right of KC: El SPI recibe el evento y lo pasa al ExecutorService
    KC-->>User: Respuesta HTTP 200 (Inmediato)
    
    rect rgb(240, 248, 255)
        Note over SPI,Auth: Ejecución en Hilo Asíncrono (Desacoplado)
        SPI->>Auth: HTTP POST /auth/sync
        alt Falla (Timeout o 500)
            Auth-->>SPI: Error
            Note over SPI: Resilience4j inicia Retry (1s, 2s, 4s...)
            SPI->>Auth: HTTP POST (Reintento)
            Auth-->>SPI: HTTP 200 OK
        else Muchos fallos continuos
            Note over SPI: Circuit Breaker pasa a OPEN (Corta peticiones para no saturar)
        end
    end
```

* **Ventajas:** Menor complejidad de infraestructura (no requiere levantar servicios nuevos). Curva de aprendizaje baja.
* **Desventajas:** Si el contenedor de Keycloak se reinicia mientras hay eventos reintentándose en memoria, esos eventos se perderán.

---

### Opción B: Migración a un Event Message Broker (Recomendado para EDA)
Consiste en reemplazar el cliente HTTP del SPI por un productor de mensajes (ej. **RabbitMQ** o **Apache Kafka**). Keycloak simplemente publica el evento en un tópico/cola de forma inmediata. El `auth-service` actuará de forma pasiva como consumidor.

#### Diagrama de Arquitectura de Software
```mermaid
flowchart LR
    A((Usuario)) -->|Registra/Edita| B[Keycloak Core]
    
    subgraph "Contenedor: uatf-keycloak"
        B -->|Evento interno| C(Message Broker SPI)
    end
    
    C ==>|Produce Mensaje - (AMQP/TCP)| D{RabbitMQ / Kafka}
    
    subgraph "Infraestructura Base"
        D[(Broker / Cola)]
    end
    
    D ==>|Consume Mensaje| E[Auth Service Listener]
    
    subgraph "Contenedor: uatf-auth-service"
        E --> F[(PostgreSQL)]
    end
```

#### Diagrama de Secuencia
```mermaid
sequenceDiagram
    participant User as Usuario
    participant KC as Keycloak Core
    participant SPI as Broker SPI
    participant Broker as Message Broker (RabbitMQ)
    participant Auth as Auth Service

    User->>KC: Registrar usuario
    KC->>SPI: Dispara evento (USER_CREATED)
    SPI->>Broker: Publica Mensaje en Cola (user-events)
    Broker-->>SPI: ACK (Recibido)
    KC-->>User: Respuesta HTTP 200 (Inmediato)
    
    rect rgb(245, 255, 245)
        Note over Broker,Auth: Consumo Desacoplado con Resiliencia Nativa
        Auth->>Broker: Consume Mensaje
        Broker-->>Auth: Mensaje (USER_CREATED)
        
        alt Procesa con Éxito
            Auth->>Auth: Guarda en Base de Datos
            Auth-->>Broker: ACK (Mensaje completado)
        else Error al procesar
            Auth-->>Broker: NACK (No completado)
            Note over Broker: El Broker lo reencola o lo manda a Dead Letter Queue (DLQ)
        end
    end
```

* **Ventajas:** Desacoplamiento 100% real. Si `auth-service` cae, los mensajes quedan persistidos en el Broker. Resiliencia empresarial out-of-the-box (DLQ, backpressure, retries nativos).
* **Desventajas:** Mayor complejidad operativa (requiere agregar un Broker al `docker-compose.yml` y mantenerlo).

---

## 4. Decisión Arquitectónica Propuesta

> [!TIP]
> **Recomendación Inicial:** Analizando gráficamente ambos esquemas, la **Opción B (Message Broker)** es la arquitectura por excelencia para escalar un sistema moderno. Sin embargo, para mantener el Delivery Rápido, propongo iniciar con la **Fase 1 (Opción A: Resilience4j)**, lo que nos dará un nivel de hardening robusto sin modificar los contenedores actuales. Y dejar la **Opción B** como mejora para el futuro.

### Propuesta: Fase 1 (Inmediata) - Hardening con Resilience4j
1. Envolver la llamada HTTP en un `ExecutorService` para no bloquear a Keycloak.
2. Configurar Resilience4j para reintentar hasta 3 veces con retroceso exponencial.
3. Añadir Circuit Breaker para fallar rápido en caso de interrupción del `auth-service`.

---

## 5. Cambios Propuestos (Fase 1)

#### [MODIFY] `keycloak-webhook/pom.xml`
- Agregar dependencias de `io.github.resilience4j:resilience4j-circuitbreaker` y `resilience4j-retry`.

#### [MODIFY] `keycloak-webhook/src/main/java/uatf/keycloak/WebhookEventListenerProvider.java`
- Configurar un hilo asíncrono para despachar el evento.
- Envolver la invocación del `HttpClient` dentro de un decorador de Retry y Circuit Breaker.

---

## 6. Verification Plan

### Automated Tests
* Escribir pruebas unitarias en `keycloak-webhook` para simular caídas de `auth-service` y verificar que el *Retry* se ejecuta el número de veces configurado.

### Manual Verification
1. Apagar temporalmente el contenedor de `auth-service`.
2. Crear un usuario en Keycloak.
3. Observar los logs de Keycloak: Deberíamos ver los intentos asíncronos sin que la UI se congele.
4. Encender `auth-service` y verificar la sincronización exitosa.

---
> [!IMPORTANT]
> **Revisión Requerida:**
> Ahora que puedes observar el flujo y la arquitectura de ambas opciones: ¿Continuamos con la creación de la Issue para la **Opción A (Resilience4j en Webhook)**, o prefieres que directamente creemos la Issue para refactorizar hacia la **Opción B (RabbitMQ/Message Broker)**? 
