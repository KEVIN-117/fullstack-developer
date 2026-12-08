# Diseño Arquitectónico y Plan de Implementación: Data Warehouse Académico UATF

## 1. Resumen Ejecutivo
Este informe presenta el análisis, auditoría y propuesta de rediseño para el **Academic Data Warehouse** de la Universidad Autónoma Tomás Frías (UATF). Tras auditar la base de datos operacional **Jachasun**, evaluar el plan preliminar y revisar la implementación de Apache Hop, se han detectado vulnerabilidades arquitectónicas críticas: **modelo dimensional con granularidad mixta, ausencia de historial SCD tipo 2, falta de capa Staging y cargas masivas sin control incremental**. La nueva arquitectura propuesta corrige estos problemas introduciendo Constelación de Hechos (Fact Constellation), procesamiento híbrido (ETL/ELT con Go y Apache Hop) orientado a la resiliencia y separación clara entre capas analíticas y modelos de Machine Learning (ML).

## 2. Contexto y Objetivos
Construir el núcleo analítico de un Sistema de Soporte a Decisiones (DSS) para analizar el rendimiento, repitencia, deserción y demanda estudiantil en la UATF. Se requiere un DW robusto que sirva como fuente única de verdad y preparación directa para modelos predictivos (ML).

## 3. Alcance
Auditoría y diseño técnico para las capas de extracción, transformación, persistencia analítica (Star Schema Postgres + Grafo Neo4j) y calidad de datos. **No incluye diseño de dashboards interactivos**.

## 4. Análisis de la Base de Datos Transaccional (Jachasun)
El sistema operacional presenta un diseño fuertemente normalizado. Se identificaron las siguientes entidades clave dentro de un contexto mayormente dividido en esquemas:

- **Estudiantes y Admisión:** `public.uatf_datos` (demografía), `academico.alumnos` (estado académico de pregrado), `public.postulantes` (candidatos). 
- **Estructura Orgánica:** `academico.alm_programas` (Maneja Carreras), `academico.alm_programas_facultades` (Facultades). Se encontró una mezcla de tipos en programas (CAR, PRO, EXT) que requiere filtrado explícito.
- **Rendimiento:** `academico.notas_planilla` (registro fino de cursado y calificaciones con nivel de granularidad muy granular: semestre, materia, alumno).
- **Malla Curricular:** `academico.pln_materias` y sus recursividades. Hay tablas adyacentes de prerequisitos.
- **Calidad de Datos Encontrada:** Hay uso de "0", nulos explícitos y distintos tipos de representación binaria. Existen fechas inconsistentes. La granularidad operacional es correcta para operaciones por transacción, pero carece de llaves foráneas consistentes referenciales duras en ciertos saltos inter-esquemas.

## 5. Evaluación del Diseño Preliminar
El diseño en `DATA_WAREHOUSE_CONSTRUCTION_IMPLEMENTATION_PLAN.md` plantea el modelo basándose en la metodología **HEFESTO v2.0**.
- **Acertado:** Uso del Modelo Estrella y Neo4j para el análisis de mallas.
- **Error Crítico:** Propone **una única** "Monster Fact Table" (`FACT_RENDIMIENTO_ACADEMICO`) que agrupa hechos con métricas incompatibles (admisión [1 vez por carrera], notas [1 vez por materia/semestre], dependencia [meta-curricular]).
- **Error Crítico:** Almacena métricas futuras predictivas (ej. `probabilidad_riesgo`, `importancia_variable`) dentro del historial de rendimiento académico operacional.

## 6. Evaluación de los pipelines/workflows Apache Hop
Revisión del proyecto en `project-uatf`:
- **Problema:** En `pl_dim_estudiante.hpl`, se utiliza `InsertUpdate` para sobrescribir (SCD Tipo 1). Esto destruye permanentemente la capacidad de evaluar demográficamente a un estudiante al momento preciso de desertar.
- **Problema:** El pipeline `pl_fact_rendimiento_academico.hpl` realiza consultas sobre la base OLTP añadiendo `0` quemado en código (`hardcoded`) para columnas que no aplican a la granularidad de las notas (ej. demandas, repitencias, etc.).
- **Problema:** Cargas masivas (`TableOutput`) sin un control de *Watermark* o *CDC*. Ejecutar este pipeline dos veces duplicará los registros de toda la universidad.
- **Problema:** No hay capa ODS / Staging física, colisionando operaciones analíticas intensas directo sobre `DSS_TRANSACTIONAL`.

## 7. Requerimientos Analíticos (DSS + ML)
El DW debe soportar:
1. Análisis de Admisión.
2. Análisis de Rendimiento en aula (Notas, índice de arrastre).
3. Análisis de Flujo de Retención y Deserción.
4. Input de matrices balanceadas (SMOTE) para XGBoost/RandomForest.

## 8. Arquitectura Propuesta (Lógica Híbrida DW + ML)

```mermaid
graph TD
    subgraph Fuentes \n[Jachasun OLTP]
        DB[PostgreSQL OLTP]
    end

    subgraph Extracción e Ingesta \n[Microservicio Load Manager]
        Go[Go Concurrent Ingester <br> con Graceful Shutdown]
        Go --> DB
    end
    
    subgraph Capa ODS / Staging \n[PostgreSQL Staging]
        STG[(Staging Area)]
        Go -- CDC / Watermark --> STG
    end

    subgraph Transformación \n[Apache Hop ETL]
        HOP(Pipelines & Workflows)
        STG --> HOP
    end

    subgraph Capa Servidora - Data Warehouse \n[PostgreSQL / Neo4j]
        DW[(Relational Star Schema)]
        GDB[(Neo4j Graph DB)]
        HOP -- Surrogate Keys & SCD2 --> DW
        HOP -- Nodos/Relaciones --> GDB
    end

    subgraph DSS & Machine Learning
        SS[Apache Superset Dashboard]
        ML[Python / Model Training]
        DW --> SS
        GDB --> SS
        DW --> ML
    end
```

## 9. Modelo Dimensional: Constelación de Hechos (Fact Constellation)
Debemos fragmentar la "Monster Fact" en hechos específicos que respeten la **Granularidad**.

### Dimensiones Conformadas
- `DIM_ESTUDIANTE` (SCD Tipo 2): Almacena perfil sociodemográfico (estado civil, becas concurrentes, colegioOrigen). PK: `id_estudiante_sk`. Atributos SCD: Vigencia Desde, Vigencia Hasta, Activo_Flag.
- `DIM_MATERIA`: (SCD Tipo 1). PK: `id_materia_sk`.
- `DIM_PROGRAMA`: (SCD Tipo 1). Carreras y Facultades. PK: `id_programa_sk`.
- `DIM_PERIODO_ACADEMICO`: Dimensión tiempo adaptada (Gestión/Semestre). PK: `id_periodo_sk`.
- `DIM_ADMISION`: Tipos de ingreso. PK: `id_admision_sk`.

### Tabla de Hechos 1: FACT_ADMISION (Grano: Nivel Postulante/Programa)
- **Granularidad:** Un registro por cada intento de postulación a un programa por año.
- **Dimensiones:** Estudiante, Programa, Periodo, Admisión.
- **Métricas:** `es_admitido` (1/0), `puntaje_obtenido`.

### Tabla de Hechos 2: FACT_CURSADO (Rendimiento) (Grano: Nivel Materia cursada en un Semestre)
- **Granularidad:** Un registro por alumno, materia y semestre (intento).
- **Dimensiones:** Estudiante, Programa, Materia, Periodo.
- **Métricas:** `nota_final`, `es_aprobado` (1/0), `es_reprobado` (1/0).
- **NOTA:** Ya no forzamos pre-cálculos ML ni métricas vacías.

### Tabla de Hechos 3: FACT_RETENCION_DESERCION (Grano: Nivel Estudiante/Semestre Académico)
- **Granularidad:** Resumen periódico. Un registro por estudiante al cierre del Periodo (Snapshot Fact).
- **Métricas:** `es_desercion` (1/0), `materias_arrastradas_count`, `ppa_acumulado` (Promedio Ponderado Acumulado).

## 10. Estrategia SCD (Slowly Changing Dimensions)
- **SCD Tipo 2 para `DIM_ESTUDIANTE`:** Los alumnos de la UATF sufren cambios vitales durante su carrera. Ejemplo: Un estudiante empezó como "Soltero, sin trabajo", falló 2 veces e interrumpió y luego vuelve como "Casado, trabaja". Si sobrescribimos (Tipo 1), el modelo ML inferirá que los "Casados" fallan en primer año. Necesitamos historial con `fecha_inicio`, `fecha_fin`, y `is_current`.

## 11. Estrategia ETL y Procesamiento Incremental
La arquitectura propueta desplaza la recolección ruda desde Hop hacia un microservicio **Golang (Load Manager)**.
1. **Extraction (Go):** Se conecta a Jachasun con `sql.DB`, recuperando lotes mediante `Goroutines`.
2. **Incremental Strategy (Watermark):** Go registra en tabla `etl_watermarks` el último timestamp o último `id_matricula` leído. 
3. **Staging (PostgreSQL RAW):** Se inserta directo a nivel 1:1 replicado (evita colapsar OLTP).
4. **Transform & Load (Hop):** Lee del Staging, resuelve *Surrogate Keys* vía `DBLookup` e implementa inserción para Hechos incrementales.

## 12. Preparación para Analítica y Machine Learning
1. **Entrenamiento (Train):** Los Data Scientists no consumirán datos operativos `Jachasun` mezclados. El query consumirá `FACT_RETENCION_DESERCION` junto al estado exacto SCD2 de `DIM_ESTUDIANTE` en esa fecha (Time-Travel query) evitando `Data Leakage`.
2. **Resultados de Predicción:** Deben persistirse en una arquitectura aparte, ej. tabla `prediction_scores_ml` asociando `id_estudiante_nk`, y presentados en dashboard.

## 13. Auditoría, Observabilidad y Calidad de Datos
- Imponer validación estricta de dominios (Ej. `nota` solo entre [0, 100], materias fantasma nulas irán a una `DIM_MATERIA_SK = -1 (Desconocido)`).
- Registro logístico por lote en tabla `audit_etl_runs`: 
  - `start_ts, end_ts, pipeline_name, records_read, records_inserted, error_count`.

## 14. Plan de Implementación Consolidado

### Fase 1: Remodelado Físico y ODS (Refactoring)
- Eliminar la "Monster Fact Table". 
- Scripts de creación (DDL) para Dimensiones Conformadas y 3 esquemas de Hechos.
- Configurar base ODS/Staging intermedia. (1 Semana)

### Fase 2: Construcción de Integración Continua (Go Load Manager)
- Programar el servicio de Ingesta OLTP -> Staging en Go.
- Parametrizar Watermarks, pooling y apagado gradual (Graceful Shutdown) pidiendo transaccionalidad total (Commit/Rollback). (2 Semanas)

### Fase 3: Modificación y Optimización de Apache Hop
- Corregir `pl_dim_estudiante.hpl` de SCD1 a Dimension Lookup / Update tipo SCD2 (usando validadores temporales).
- Separar flujos de `pl_fact_rendimiento_academico` a Cursado y Admisión. (2 Semanas)

### Fase 4: Despliegue Neo4j (Mallas) y Calidad
- Subir catálogos `pln_materias` a nodos Neo4j con sus dependencias (Aristas/Relationships).
- Auditoría final de la higienización de nulos. (1 Semana)

## 15. Recomendaciones Finales
La preexistencia del plan en Markdown y Hop es una excelente base conceptual, sin embargo las deficiencias de granularidad podrían condenar el proyecto DSS. Ajustar los Pipelines de Apache Hop ahora requiere menos esfuerzo comparado con deshacer años de transaccionalidad empantanados en una tabla de doble cuenta. Se recomienda proceder con urgencia al mapeo de `FACT_CURSADO` y `FACT_RETENCION_DESERCION` por separado.
