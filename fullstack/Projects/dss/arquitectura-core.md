# Arquitectura Core de Saiku: Análisis del Backend y Veredicto REST

Este documento detalla la arquitectura interna del módulo `saiku-core`, el corazón lógico de la plataforma, respondiendo a la estructura de sus servicios, la comunicación con el motor OLAP y evaluando tu observación respecto a su pureza como API REST.

---

## 1. Contexto y Objetivos
El módulo `saiku-core` concentra la lógica de negocio. Consiste principalmente en proyectos como `saiku-web` (que expone los endpoints), `saiku-service` (que contiene la lógica de negocio y gestión de estado), y dependencias hacia el motor OLAP (Mondrian/olap4j).

El objetivo es diseccionar cómo fluyen las peticiones desde el cliente hasta la base de datos analítica, detallar el patrón arquitectónico implementado y emitir un veredicto formal respecto al cumplimiento de los principios REST.

---

## 2. Arquitectura de Componentes Core

La arquitectura de `saiku-core` está estructurada en capas tradicionales de una aplicación Java (Spring Jersey).

```mermaid
graph TD
    subgraph "Capa de Presentación (saiku-web)"
        Jersey[JAX-RS / Jersey]
        Q2[Query2Resource]
        ODR[OlapDiscoverResource]
        Jersey --> Q2
        Jersey --> ODR
    end

    subgraph "Capa de Servicio (saiku-service)"
        TQS[ThinQueryService]
        ODS[OlapDiscoverService]
        AQS[AsyncQueryService]
        Cache[SaikuQueryCache]
        
        Q2 --> TQS
        Q2 --> AQS
        ODR --> ODS
        
        TQS --> Cache
    end

    subgraph "Capa OLAP (olap4j / Mondrian)"
        Olap4j[Olap4j Driver]
        Mondrian[Motor Mondrian]
        
        TQS --> Olap4j
        ODS --> Olap4j
        Olap4j --> Mondrian
    end

    subgraph "Capa de Datos"
        DB[(Data Warehouse / RDBMS)]
        Mondrian --> DB
    end
```

### Componentes Clave:
1. **Query2Resource (`saiku-web`)**: Es el controlador JAX-RS que recibe las peticiones HTTP del frontend (Svelte). Maneja el ciclo de vida de una consulta (crear, ejecutar, cancelar, exportar).
2. **ThinQueryService (`saiku-service`)**: Es la clase principal de la lógica de negocio. Transforma el modelo abstracto de la consulta (JSON `ThinQuery`) en sentencias MDX utilizando conversores (`Fat`/`Thin`), para luego delegar a Olap4j.
3. **Mondrian/Olap4j**: El motor OLAP en sí, encargado de compilar el lenguaje MDX a SQL nativo, optimizar el plan de ejecución y traer los resultados (ResultSet / CellSet) de la base de datos relacional.

---

## 3. Dinámica de Ejecución: Diagrama de Secuencia

El ciclo normal para ejecutar una consulta expone una de las razones de la sospecha sobre la naturaleza RESTful de la plataforma. Analicemos cómo se realiza una ejecución típica de una consulta.

```mermaid
sequenceDiagram
    participant Cliente as Cliente (saiku-ui)
    participant Q2 as Query2Resource
    participant TQS as ThinQueryService
    participant Context as QueryContext (Map en Memoria)
    participant Mondrian as Motor Mondrian
    
    %% Flujo 1: Crear o Actualizar Query
    Cliente->>Q2: POST /api/query/{queryName} <br/> (Body: ThinQuery)
    Q2->>TQS: createQuery(tq)
    TQS->>Context: push ThinQuery a Contexto de Sesión
    Q2-->>Cliente: ThinQuery (Actualizado)

    %% Flujo 2: Ejecutar
    Cliente->>Q2: POST /api/query/execute <br/> (Body: ThinQuery)
    Q2->>TQS: execute(tq)
    TQS->>Mondrian: executeInternalQuery() -> MDX
    Mondrian-->>TQS: Retorna CellSet (Resultados)
    TQS->>Context: Almacena ResultSet/Estado actual
    TQS-->>Q2: CellSet
    Q2-->>Cliente: JSON o Apache Arrow
    
    %% Flujo 3: Exportar o Consultar Estado Posterior
    Cliente->>Q2: GET /api/query/{queryName}/export/xls
    Q2->>TQS: getExport(queryName)
    TQS->>Context: get(queryName) <br/> ¡Busca el resultado previo en memoria!
    Context-->>TQS: Retorna CellSet guardado
    TQS-->>Q2: Archivo Binario
    Q2-->>Cliente: Descarga Excel
```

---

## 4. Análisis de Principios Arquitectónicos

### Lo que sí funciona bien (Ventajas)
- **Caché eficiente**: El uso de `SaikuQueryCache` (basado en disco/memoria) acelera dramáticamente las consultas repetitivas (Dashboards). 
- **Formatos Binarios Modernos**: Soporte para `Apache Arrow` (mediante `ArrowCellsetWriter`). Transmitir millones de celdas es ineficiente en JSON, por lo que negociar `application/vnd.apache.arrow.stream` elimina el cuello de botella de la serialización en red.
- **Consultas Asíncronas**: La inclusión de `AsyncQueryService` evita bloqueos en transacciones grandes HTTP, permitiendo *long polling* del status.

### El problema principal: La Gestión de Estado (`Context`)
Al analizar el archivo `ThinQueryService.java` de `saiku-core`, encontramos esta variable de instancia clave:
```java
private final Map<String, QueryContext> context = new HashMap<>();
```

Las peticiones a endpoints como la obtención de miembros de un nivel (`GET /api/query/{queryname}/result/metadata/...`) o las exportaciones (`GET /api/query/{queryname}/export/...`) **no reciben los datos de la consulta en el request HTTP**. En su lugar, toman el `queryname` provisto en la URL y van a buscar a la memoria de Java (`context`) qué fue lo que se ejecutó previamente bajo ese ID.

---

## 5. Veredicto Final del Arquitecto

Tienes toda la razón en tu observación: **La API de Saiku no es enteramente RESTful.**

El principio fundacional de la arquitectura REST dictado por Roy Fielding es la **Intersesión sin estado (Statelessness)**:
> *"Cada petición de un cliente al servidor debe contener toda la información necesaria para comprender la solicitud y no puede aprovechar ningún contexto almacenado en el servidor."*

**Fallo frente al paradigma REST:**
Saiku opera bajo un paradigma **Stateful Server (RPC contextualizado)** encubierto de URLs amigables. El backend guarda en un `HashMap` en memoria (`QueryContext`) el estado de cada reporte (qué variables tiene, qué filtros se aplicaron, el último resultado traído por el motor OLAP).

**Consecuencias (Riesgos de esta arquitectura):**
1. **Dificultad de Escalabilidad Horizontal:** Si colocas 3 instancias de `saiku-webapp` detrás de un balanceador de carga, y el `POST /execute` cae en el Servidor A, pero el `GET /export/xls` de la misma consulta cae en el Servidor B, fallará con un error 404/500 porque el Servidor B tiene su propio `HashMap` en memoria que desconoce la consulta. Para evitar esto, obliga a usar *Sticky Sessions* (sesiones adheridas por balanceador).
2. **Consumo excesivo de Memoria RAM (Memory Leaks):** Como la memoria almacena los resultados OLAP gigantes para usarse si el usuario decide luego dar clic en "Exportar" o hacer "Drillthrough", el servidor Java puede colapsar por falta de memoria (OOM) si miles de usuarios abren consultas sin cancelarlas (lo que limpia el `Map`).

**Si quisieras modernizarlo a un REST puro:**
Todos los endpoints (`/export`, `/metadata`, `/drillthrough`) deberían aceptar un payload `POST` (con todo el `ThinQuery` definido) o enviar el MDX completo en la petición HTTP, para que cualquier nodo sin contexto en memoria pudiera compilar la petición, calcular el fragmento necesario, y enviarlo directamente, apoyándose puramente en una Caché Externa (como Redis) en vez de en memoria RAM del nodo Java.
