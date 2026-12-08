# Arquitectura y Diseño a Nivel Microscópico: Auditoría y Rediseño del Data Warehouse Académico UATF

Este documento consolida una auditoría a bajo nivel (microscópico) de los sistemas operacionales de la UATF (`jachasun`), la ingeniería ETL existente (Apache Hop) y el modelo dimensional diseñado previamente. Basado en estos hallazgos críticos, se define con precisión quirúrgica el rediseño físico, lógico y arquitectónico necesario para asegurar un sistema DSS y ML tolerante a fallos, robusto y académicamente exacto.

---

## 1. Auditoría Microscópica de Origen (Base de Datos `jachasun`)

La base de datos `jachasun` posee una estructura altamente normalizada y segmentada por esquemas (`academico`, `public`, `matriculas`, etc.). Su comportamiento es netamente OLTP transaccional (altas tasas de lectura/escritura por fila, pero alta dispersión estructural para OLAP).

### 1.1 Inconsistencias DDL y Semánticas Encontradas:
1. **Entidad Estudiante (Fragmentación Demográfica/Académica):**
   - El estado del estudiante está dividido físicamente entre `academico.alumnos` (datos de trayectoria intra-carrera) y `public.uatf_datos` (demografía).
   - El campo `tipo_alumno` en `academico.alumnos` (Valores 'A' [Activo], 'P' [Pasivo]) muta constantemente. Consultar esta tabla en tiempo real sobrescribe los estados históricos del alumno en trimestres o semestres pasados, creando **Falsos Positivos/Negativos** al entrenar modelos predictivos (Data Leakage).
   - Campos en `public.uatf_datos` como `estado_civil` y `nacionalidad` presentan dispersión de nulos e inconsistencias ortográficas crónicas.
2. **Entidad Programa/Carrera:**
   - La tabla `academico.alm_programas` contiene una mezcla laxa bajo la columna `_tipo_academico`. Registra Carreras ('CAR'), Programas ('PRO'), Técnicos Medios ('TEM') o Extensión Libre ('EXT'). 
   - **Riesgo Analítico:** De no aplicar un filtro estricto por `tipo_academico IN ('CAR', 'PRO', 'TES')`, las métricas de deserción se sesgarán fuertemente al incluir cursos de extensión cortos (donde la deserción es irrelevante).
3. **Entidad Calificaciones y Granularidad:**
   - La tabla `academico.notas_planilla` define un nivel de granularidad hiper-específico: **1 intento por alumno, por materia, por periodo**. 
   - Se observan registros históricos con estructuras incompatibles (fechas faltantes, llaves foráneas implícitas sin constraint físico real hacia `alumnos`).

---

## 2. Auditoría a Nivel de Nodo: Defectos en Apache Hop

Se evaluó la estructura local de Apache Hop en el directorio `project-uatf`. Las transformaciones presentan "Anti-Patrones de Ingeniería de Datos" letales para el DSS.

### 2.1 Inspección a `pl_dim_estudiante.hpl` (Pérdida de Historial)
El componente de carga `LOD - dim_estudiante` utiliza el transformado `<type>InsertUpdate</type>`.
- **Efecto de Código:** Implementa un `SCD Tipo 1` (Sobrescritura Total). 
- **Consecuencia Microscópica:** Si un estudiante ingresó en 2021 cursando el Nivel 1, y hoy (2024) cursa el Nivel 4 y se casa. Al ejecutar Apache Hop, **todos** los registros de años pasados del estudiante apuntarán a Nivel 4 y "Casado". 
- **Impacto para ML:** Al construir un modelo de Machine Learning que intente predecir por qué el estudiante falló en 2021 basándose en "Nivel" o "Estado", el DW indicará que en 2021 estaba en "Nivel 4", destruyendo la correlación de abandono de los Primeros Años universitarios.

### 2.2 Inspección a `pl_fact_rendimiento_academico.hpl` (La "Monster Fact Table")
El nodo `<type>TableInput</type>` llamado `EXT - Notas Planilla` invoca el siguiente SQL directo sobre la base OLTP `DSS_TRANSACTIONAL`:

```sql
SELECT np.id_alumno, a.id_programa, np.id_materia, np.id_gestion, np.id_periodo,
    np.nota AS nota_final,
    CASE WHEN np.nota < 51 THEN 1 ELSE 0 END AS reprobado,
    0 AS repitente, 0 AS desertor, 
    0.0 AS probabilidad_riesgo, 0 AS demanda_proyectada,
    0 AS postulante, 1 AS admitido ...
```
- **Fallo Fundamental de Granularidad:** Se fuerza a la base transaccional a inventar datos constantes (`0`, `0.0`, `1`) para encajar artificialmente en el diseño plano de la Fact Table (que mezcla métricas predictivas ML, estatus de admisión, estatus de cursado final y estatus del programa completo). 
- **Impacto del `<type>TableOutput</type>`:** Este nodo inyecta datos masivos al DW _por lotes ciegos_ y transacciones largas (commit=5000), sin Checkpoints, ni reconciliación delta incremental, ni limpieza lógica. Cada invocación provocará un efecto bola de nieve duplicador masivo.

---

## 3. Arquitectura Objetivo: Diseño "Constelación de Hechos" (Fact Constellation)

Para corregir los errores estructurales y cumplir con HEFESTO y las normas de escalabilidad, el esquema dimensional Estrella único (Star Schema único) se fragmentará jerárquicamente acorde a su Grano Analítico, permitiendo agrupar indicadores de forma matemáticamente aditiva y trazable.

### 3.1 DW Modelado Físico Aislado y Limpio:
- **`FACT_ADMISION`** (Grano: Nivel Postulante):
  - **Métricas:** `puntaje_examen`, `es_admitido_flag`, `lugar_en_ranking`.
  - **Uso:** Analizar exclusión académica inicial.
- **`FACT_CURSADO_MATERIA`** (Grano: Nivel Materia individual / Semestre):
  - **Métricas:** `nota_final_cuantitativa`, `aprobado_flag`, `reprobado_flag`, `abandono_materia_flag`, `es_repitente_flag` (Este campo se calula mediante funciones analíticas RANK() OVER particionando por alumno/materia en el Staging, no asignando un "0" quemado).
  - **Uso:** Determinar los "Cuellos de Botella" y las materias con mayor nivel de arrastre y repetición.
- **`FACT_RETENCION_SEMESTRAL`** (Grano: Cierre Cuantitativo Total / Semestre):
  - **Métricas:** `materias_arrastradas_count`, `ppa_acumulado` (Prom. Ponderado Acum.), `desertor_semestral_flag`, `abandono_carrera_flag`.
  - **Uso:** Este Snapshot temporal transversal es la base *exacta* para el algoritmo SMOTE y la predicción de Deserción Final.

### 3.2 Modelado Restrictivo SCD-2 (Dimensión Estudiante)
Para subsanar el error de la dimensión demográfica, `DIM_ESTUDIANTE` en el DW de Postgres implementará atributos obligatorios físicos orientados al estado para habilitar Point-In-Time recovery de la demografía del alumno:
- `id_estudiante_sk` (SERIAL / Surrogate Key, Primary Key Constante y Unica)
- Atributos Históricos: `id_alumno_nk`, `genero`, `tipo_colegio`, `nivel_academico_momento`, `estado_civil_momento`, ...
- Controles de Temporalidad SCD2:
  - `is_current` (BOOLEAN): Agiliza joins sobre la demografía actual.
  - `valid_from` (DATE): Inicio temporal que detonó un gran cambio de perfil.
  - `valid_to` (DATE): Fin de la vida de este registro específico (NULL si `is_current=True`).
- Toda Fact temporal unirá su llave foránea `id_estudiante_sk` con la PK que dictamine la línea de tiempo correcta del cursado (E.J. Se une con el SK del estudiante que existía en "Gestión 2021").

---

## 4. Reingeniería Pipeline Híbrida: `Go` + `Apache Hop` (Capa Staging)

La lectura OLTP (`DSS_TRANSACTIONAL`) ejecutada por Apache Hop es frágil frente a un entorno universitario altamente transaccionado en fechas cumbre de matriculación.

### Fase 1: Load Manager Extractor (Lenguaje `Go` / Concurrent)
El despliegue analítico iniciará en un microservicio compilado en `Golang`.
- **Estructura Interna:** Crea un Worker Pool (`goroutines` limitadas a CPU/Cores activos) que invoca transacciones controladas `tx.Begin()` a `jachasun`.
- **Canales (`channels`):** Lee datos sueltos particionados mediante cláusulas offset o fecha y alimenta estructuradamente un puente Staging interno. Evita saturar la memoria RAM.
- **Watermarking Físico (Estado de Carga Delta):** Go consulta tablas internas referenciadas (`etl_states`) obteniendo la última traza temporal analizada, y extrae desde allí a futuro.
- **Graceful Shutdown + Panic Recovery:** En Golang se incorpora lógica defer (`defer recover()`, `signal.Notify(os.Interrupt)`) para pausar los buffers sin corromper el DW en caso de cierre.

### Fase 2: ODS / Servidor Staging (SQL Intermedio)
Capa espejo sucia (PostgreSQL Staging):
- Tablas idénticas al raw de base pero desacopladas, sin validaciones y transaccionales para procesamientos analíticos pesados, donde Apache Hop puede aplicar analíticas de ventana transaccional intensivas (`OVER()`) sin tirar el core universitario de los de la DSA UATF.

### Fase 3: Modernización Componentes Apache Hop
- Reemplezar `TableOutput` absoluto con componentes robustos de `<type>DimensionLookup</type>` para actualizar históricamente dimensiones SCD2.
- Desglose del Workflow Principal a tres canales ramificados asíncronos (`wf_admision`, `wf_cursado`, `wf_retencion_semestral`).
- Registro lógico mandatorio: Entidad `audit_etl_runs` en Postgres registrará para cada run de Hop: ID Flujo, Status, Registros Leídos OLTP, N° Líneas de Nulos Transformadas, Registros Insertados DW, Timestamps, Logs de Fallo.

---

## 5. Separación del Entorno Analítico ML Predictivo

La analítica avanzada no interactuará bajo ninguna forma insertando datos en las Fact Tables del flujo académico retrospectivo para el DSS (Ej. El "0" de `importancia_variable`).

1. **Feature Store Analítica:** Para Machine Learning se define capa física separada (Schema `ml_workspace`), alimentada con vistas desnormalizadas Materializadas o Tablas planas extraídas del Data Warehouse tras el ETL que unifican demografía retrospectiva + retención. 
2. **SMOTE & Balanceo de Clases:** El código Python implementará el `oversampling` solo sobre el modelo *Entrenamiento* de esta Snapshot aislada predictiva.
3. **Persistencia del Modelo Predictivo Final (Output):** Los resultados del scoring estudiantil/probabilidad semestral de alerta se guardarán en un modelo relacional paralelo, ej. `ml_resultados_prediccion_desercion (id_alumno_nk, periodo_obj, score_riesgo_perc, fecha_prediccion)`. Apache Superset (BI UI) unirá la tabla analítica con las predicciones independientemente.

---

## Resumen Ejecutivo de Implementación Inmediata Exigida:
- **Detener y re-ensamblar los pipelines HPL de Apache Hop presentes:** Están diseñados bajo preceptos anti-pattern que duplicarán y corromperán todo el historial vital estudiantil y romperán los tableros analíticos.
- **Aislar:** Capa Transaccional → Microservicio Go Incremental → ODS Staging → Apache Hop Dim Lookup → DW Constellation Schema (Postgres+Neo4j) → Dashboard BI + Modelos Predictivos en capas separadas.