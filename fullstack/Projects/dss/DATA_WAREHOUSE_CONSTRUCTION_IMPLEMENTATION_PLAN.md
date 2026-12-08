# DATA WAREHOUSE CONSTRUCTION IMPLEMENTATION PLAN

## Objective 
Migrate and centralize the information from the current OLTP database (fragmented across multiple PostgreSQL schemas, like Jachasun) into a unified Data Warehouse (DW) built on a **PostgreSQL Data Mart**. Establish this DW as the **Single Source of Truth (SSOT)** for institutional analytics, comprehensive reporting, historical tracking, and data-driven decision-making for the UATF. 

Implement a **Relational OLAP (ROLAP)** architecture utilizing **Star Schemas** to optimize analytical query performance, maintain referential integrity, and preserve business logic.

## Scope
Focus exclusively on digitized records related to students' academic performance and admission statistics. Socioeconomic factors and psychological behavior data are completely out of scope.

## Steps: following the Hefesto methodology 

### Step 1: Requirements Analysis 
Analyze and define the business needs by formulating concrete business questions based on historical academic and admission bulletins, bypassing the interview phase.

#### Step 1.1: Identify Business Questions
Define the key analytical and predictive questions that the Data Warehouse and Machine Learning models must answer. Focus on admission data, academic performance, and future forecasting:

**Descriptive & Analytical Questions (Admission & Performance):**
1. What is the total number of applicants (postulantes) and admitted students (admitidos) per gender and academic year?
2. What is the annual growth rate of applicants and admitted students?
3. How are applicants and admitted students distributed across different areas of knowledge, faculties, and specific careers?
4. What is the number of applicants and admitted students based on their geographic location (central city vs. regional branches/sedes)?
5. Which high schools (educational origin) contribute the highest number of applicants and successfully admitted students?
6. How does the type of high school (public/fiscal vs. private/particular) influence the admission rates?
7. What are the most common admission modalities used by students to enter the university?
8. What is the average academic performance (GPA, failure rates, repetition rates) of students per faculty and program?
9. What is the dropout rate per faculty and program?

**Predictive Questions (Machine Learning & Graph Analytics):**
10. What is the probability of dropout (binary risk classification: "En Riesgo" / "Sin Riesgo") for currently enrolled students in their first and second academic years?
11. Which subjects act as "bottlenecks" (high failure rate and high dependency) within the curriculum mesh of each faculty?
12. What is the projected demand for course enrollments (cupos por materia) in the upcoming semester to optimize teaching load and classroom allocation?
13. Which strictly digitized academic and demographic factors (excluding socioeconomic/psychological variables) are the most significant predictors of early university dropout?

#### Step 1.2: Identify Indicators and Perspectives
Extract the measurable indicators and dimensions from the business questions formulated above.

- **Identify Indicators:** Define the exact numerical values or metrics to be analyzed (e.g., number of applicants, dropout rate, enrollment count, bottleneck severity index, predicted risk probability).
- **Identify Perspectives:** Define the analytical dimensions through which indicators will be examined (e.g., Gender, Career, Faculty, High School Origin, Admission Modality, Subject/Course, Academic Level).
- **Time Perspective:** Ensure Time is always modeled as a core perspective. Evaluate the appropriate granularity (e.g., academic year, semester, month) to align with the university's academic cycles.


##### Breakdown of Questions:

In this section we will focus on breaking down the questions to discover indicators and perspectives.

1. **What is the total number of applicants and admitted students per gender and academic year?**
    - Indicators: 
        - Number of applicants
        - Number of admitted students
    - Perspectives:
        - Gender
        - Academic year

2. **What is the annual growth rate of applicants and admitted students?**
    - Indicators: 
        - Annual growth rate of applicants
        - Annual growth rate of admitted students
    - Perspectives:
        - Gender
        - Academic year

3. **How are applicants and admitted students distributed across different areas of knowledge, faculties, and specific careers?**
    - Indicators: 
        - Number of applicants
        - Number of admitted students
    - Perspectives:
        - Area of knowledge
        - Faculty
        - Career
        - Academic year

4. **What is the number of applicants and admitted students based on their geographic location (central city vs. regional branches/sedes)?**
    - Indicators:
        - Number of applicants
        - Number of admitted students
    - Perspectives:
        - Geographic location (Central City / Sede)
        - Academic year

5. **Which high schools (educational origin) contribute the highest number of applicants and successfully admitted students?**
    - Indicators:
        - Number of applicants
        - Number of admitted students
    - Perspectives:
        - High school (Educational Origin)
        - Academic year

6. **How does the type of high school (public/fiscal vs. private/particular) influence the admission rates?**
    - Indicators:
        - Number of applicants
        - Number of admitted students
        - Admission rate
    - Perspectives:
        - High school type (Public / Private)
        - Academic year

7. **What are the most common admission modalities used by students to enter the university?**
    - Indicators:
        - Number of admitted students
    - Perspectives:
        - Admission Modality
        - Faculty
        - Career
        - Academic year

8. **What is the average academic performance (GPA, failure rates, repetition rates) of students per faculty and program?**
    - Indicators:
        - Average GPA
        - Failure rate
        - Repetition rate
    - Perspectives:
        - Faculty
        - Career
        - Subject/Course
        - Academic year

9. **What is the dropout rate per faculty and program?**
    - Indicators:
        - Dropout rate
        - Number of dropouts
    - Perspectives:
        - Faculty
        - Career
        - Academic year

10. **What is the probability of dropout (binary risk classification: "En Riesgo" / "Sin Riesgo") for currently enrolled students in their first and second academic years?**
    - Indicators:
        - Predicted risk probability
        - Number of students in "High Risk"
    - Perspectives:
        - Student (1st / 2nd year level)
        - Career
        - Faculty
        - Academic year

11. **Which subjects act as "bottlenecks" (high failure rate and high dependency) within the curriculum mesh of each faculty?**
    - Indicators:
        - Failure rate
        - Course Dependency Index
        - Bottleneck Severity Score
    - Perspectives:
        - Subject/Course
        - Faculty
        - Career
        - Academic year

12. **What is the projected demand for course enrollments (cupos por materia) in the upcoming semester to optimize teaching load and classroom allocation?**
    - Indicators:
        - Projected enrollment count (cupos)
    - Perspectives:
        - Subject/Course
        - Faculty
        - Career
        - Academic Period (Semester)

13. **Which strictly digitized academic and demographic factors (excluding socioeconomic/psychological variables) are the most significant predictors of early university dropout?**
    - Indicators:
        - Feature Importance Score
    - Perspectives:
        - Academic and Demographic Factor
        - Faculty
        - Career

#### Step 1.3: Conceptual Design of the Data Warehouse


In this section we will design the conceptual model of the data warehouse, from the indicators and perspectives we identified in the previous section. We will use mermaid to create a visual representation of the conceptual model, following this example

- Example Conceptual Model

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    P1[Perspectiva 1]:::perspectiva
    P2[Perspectiva 2]:::perspectiva
    PN[Perspectiva N]:::perspectiva
    AE((Area de Estudio)):::relacion
    I1[Indicador 1]:::indicador
    I2[Indicador 2]:::indicador
    IN[Indicador N]:::indicador

    %% Relaciones
    P1 --> AE
    P2 --> AE
    PN --> AE
    AE --> I1
    AE --> I2
    AE --> IN
```

##### Conceptual Design for all questions

1. Number of Applicants and Admitted Students per Gender and Academic Year
    - Indicators: Number of Applicants, Number of Admitted Students
    - Perspectives: Gender, Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    G[Gender]:::perspectiva
    AY[Academic Year]:::perspectiva
    Adm((Admission)):::relacion
    NA[Number of Applicants]:::indicador
    NAA[Number of Admitted Students]:::indicador

    %% Relaciones
    G --> Adm
    AY --> Adm
    Adm --> NA
    Adm --> NAA
```

2. Growth Rate of Applicants and Admitted Students
    - Indicators: Growth Rate of Applicants, Growth Rate of Admitted Students
    - Perspectives: Gender, Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    G[Gender]:::perspectiva
    AY[Academic Year]:::perspectiva
    Gr((Growth)):::relacion
    GRA[Growth Rate of Applicants]:::indicador
    GRAD[Growth Rate of Admitted Students]:::indicador

    %% Relaciones
    G --> Gr
    AY --> Gr
    Gr --> GRA
    Gr --> GRAD
```

3. Distribution of Applicants and Admitted Students across Areas of Knowledge, Faculties, and Careers
    - Indicators: Number of Applicants, Number of Admitted Students
    - Perspectives: Area of Knowledge, Faculty, Career, Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    AK[Area of Knowledge]:::perspectiva
    F[Faculty]:::perspectiva
    C[Career]:::perspectiva
    AY[Academic Year]:::perspectiva
    Adm((Admission)):::relacion
    NA[Number of Applicants]:::indicador
    NAA[Number of Admitted Students]:::indicador

    %% Relaciones
    AK --> Adm
    F --> Adm
    C --> Adm
    AY --> Adm
    Adm --> NA
    Adm --> NAA
```

4. Number of Applicants and Admitted Students based on Geographic Location
    - Indicators: Number of Applicants, Number of Admitted Students
    - Perspectives: Geographic Location, Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    GL[Geographic Location]:::perspectiva
    AY[Academic Year]:::perspectiva
    Adm((Admission)):::relacion
    NA[Number of Applicants]:::indicador
    NAA[Number of Admitted Students]:::indicador

    %% Relaciones
    GL --> Adm
    AY --> Adm
    Adm --> NA
    Adm --> NAA
```

5. High Schools Contribution to Applicants and Admitted Students
    - Indicators: Number of Applicants, Number of Admitted Students
    - Perspectives: High School (Educational Origin), Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    HS[High School]:::perspectiva
    AY[Academic Year]:::perspectiva
    Adm((Admission)):::relacion
    NA[Number of Applicants]:::indicador
    NAA[Number of Admitted Students]:::indicador

    %% Relaciones
    HS --> Adm
    AY --> Adm
    Adm --> NA
    Adm --> NAA
```

6. Influence of High School Type on Admission Rates
    - Indicators: Number of Applicants, Number of Admitted Students, Admission Rate
    - Perspectives: High School Type, Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    HST[High School Type]:::perspectiva
    AY[Academic Year]:::perspectiva
    Adm((Admission)):::relacion
    NA[Number of Applicants]:::indicador
    NAA[Number of Admitted Students]:::indicador
    AR[Admission Rate]:::indicador

    %% Relaciones
    HST --> Adm
    AY --> Adm
    Adm --> NA
    Adm --> NAA
    Adm --> AR
```

7. Common Admission Modalities
    - Indicators: Number of Admitted Students
    - Perspectives: Admission Modality, Faculty, Career, Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    AM[Admission Modality]:::perspectiva
    F[Faculty]:::perspectiva
    C[Career]:::perspectiva
    AY[Academic Year]:::perspectiva
    Adm((Admission)):::relacion
    NAA[Number of Admitted Students]:::indicador

    %% Relaciones
    AM --> Adm
    F --> Adm
    C --> Adm
    AY --> Adm
    Adm --> NAA
```

8. Average Academic Performance per Faculty and Program
    - Indicators: Average GPA, Failure Rate, Repetition Rate
    - Perspectives: Faculty, Career, Subject/Course, Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    F[Faculty]:::perspectiva
    C[Career]:::perspectiva
    S[Subject/Course]:::perspectiva
    AY[Academic Year]:::perspectiva
    Perf((Performance)):::relacion
    AGPA[Average GPA]:::indicador
    FR[Failure Rate]:::indicador
    RR[Repetition Rate]:::indicador

    %% Relaciones
    F --> Perf
    C --> Perf
    S --> Perf
    AY --> Perf
    Perf --> AGPA
    Perf --> FR
    Perf --> RR
```

9. Dropout Rate per Faculty and Program
    - Indicators: Dropout Rate, Number of Dropouts
    - Perspectives: Faculty, Career, Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    F[Faculty]:::perspectiva
    C[Career]:::perspectiva
    AY[Academic Year]:::perspectiva
    Drop((Dropout)):::relacion
    DR[Dropout Rate]:::indicador
    ND[Number of Dropouts]:::indicador

    %% Relaciones
    F --> Drop
    C --> Drop
    AY --> Drop
    Drop --> DR
    Drop --> ND
```

10. Probability of Dropout for Currently Enrolled Students in First/Second Year
    - Indicators: Predicted Risk Probability, Number of Students in High Risk
    - Perspectives: Student (1st / 2nd Year Level), Career, Faculty, Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    ST[Student Level]:::perspectiva
    C[Career]:::perspectiva
    F[Faculty]:::perspectiva
    AY[Academic Year]:::perspectiva
    Risk((Risk Assessment)):::relacion
    PRP[Predicted Risk Probability]:::indicador
    NSHR[Number of Students in High Risk]:::indicador

    %% Relaciones
    ST --> Risk
    C --> Risk
    F --> Risk
    AY --> Risk
    Risk --> PRP
    Risk --> NSHR
```

11. Bottleneck Subjects within Curriculum Mesh of each Faculty
    - Indicators: Failure Rate, Course Dependency Index, Bottleneck Severity Score
    - Perspectives: Subject/Course, Faculty, Career, Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    S[Subject/Course]:::perspectiva
    F[Faculty]:::perspectiva
    C[Career]:::perspectiva
    AY[Academic Year]:::perspectiva
    Flow((Academic Flow)):::relacion
    FR[Failure Rate]:::indicador
    CDI[Course Dependency Index]:::indicador
    BSS[Bottleneck Severity Score]:::indicador

    %% Relaciones
    S --> Flow
    F --> Flow
    C --> Flow
    AY --> Flow
    Flow --> FR
    Flow --> CDI
    Flow --> BSS
```

12. Projected Demand for Course Enrollments (Cupos por Materia)
    - Indicators: Projected Enrollment Count
    - Perspectives: Subject/Course, Faculty, Career, Academic Period

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    S[Subject/Course]:::perspectiva
    F[Faculty]:::perspectiva
    C[Career]:::perspectiva
    AP[Academic Period]:::perspectiva
    Dem((Enrollment Demand)):::relacion
    PEC[Projected Enrollment Count]:::indicador

    %% Relaciones
    S --> Dem
    F --> Dem
    C --> Dem
    AP --> Dem
    Dem --> PEC
```

13. Significant Predictors of Early University Dropout
    - Indicators: Feature Importance Score
    - Perspectives: Academic and Demographic Factor, Faculty, Career

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    ADF[Academic & Demographic Factor]:::perspectiva
    F[Faculty]:::perspectiva
    C[Career]:::perspectiva
    Pred((Predictor Importance)):::relacion
    FIS[Feature Importance Score]:::indicador

    %% Relaciones
    ADF --> Pred
    F --> Pred
    C --> Pred
    Pred --> FIS
```


#### Step 1.4: Identify Data Sources


### Step 2: OLTP System Analysis

In this step, we analyze the source transactional database (`jachasun`) to establish how to calculate our analytical and predictive metrics, define relationships, and determine the logical mapping for the Data Warehouse.

#### Step 2.1: Establish indicators
Following the HEFESTO methodology, the indicators will be calculated as follows:

- **Number of Applicants**:
  - Hechos: Number of Applicants
  - Función de sumarización: SUM
  - Aclaración: This indicator represents the total sum of applicants who applied to the university in a given academic period.

- **Number of Admitted Students**:
  - Hechos: Number of Admitted Students
  - Función de sumarización: SUM
  - Aclaración: This indicator represents the total sum of applicants who successfully passed the admission process.

- **Growth Rate of Applicants**:
  - Hechos: (Applicants in Current Period - Applicants in Previous Period) / Applicants in Previous Period
  - Función de sumarización: N/A
  - Aclaración: This indicator represents the calculated percentage difference in applicant volume between the current period and the previous period.

- **Growth Rate of Admitted Students**:
  - Hechos: (Admitted in Current Period - Admitted in Previous Period) / Admitted in Previous Period
  - Función de sumarización: N/A
  - Aclaración: This indicator represents the calculated percentage difference in admitted student volume between the current period and the previous period.

- **Admission Rate**:
  - Hechos: Number of Admitted Students / Number of Applicants
  - Función de sumarización: N/A
  - Aclaración: This indicator represents the calculated percentage of applicants who successfully got admitted to the university.

- **Average GPA**:
  - Hechos: Grade
  - Función de sumarización: AVG
  - Aclaración: This indicator represents the average of the grades obtained by students in their academic courses.

- **Failure Rate**:
  - Hechos: Failed Flag (1 if Grade < 51, 0 otherwise)
  - Función de sumarización: AVG
  - Aclaración: This indicator represents the percentage of course enrollments that resulted in a failing grade.

- **Repetition Rate**:
  - Hechos: Repeating Flag (1 if student has enrolled in the course more than once, 0 otherwise)
  - Función de sumarización: AVG
  - Aclaración: This indicator represents the percentage of enrollments consisting of students repeating a course they previously failed or dropped.

- **Dropout Rate**:
  - Hechos: Dropout Flag (1 if student is classified as dropout, 0 otherwise)
  - Función de sumarización: AVG
  - Aclaración: This indicator represents the percentage of enrolled students who dropped out of their academic programs.

- **Number of Dropouts**:
  - Hechos: Dropout Flag (1 if student is classified as dropout, 0 otherwise)
  - Función de sumarización: SUM
  - Aclaración: This indicator represents the total count of students who dropped out of the university.

- **Predicted Risk Probability**:
  - Hechos: Risk Probability Score
  - Función de sumarización: AVG
  - Aclaración: This indicator represents the average likelihood of student dropout predicted by the Machine Learning model.

- **Number of Students in High Risk**:
  - Hechos: High Risk Flag (1 if Risk Probability Score >= 0.70, 0 otherwise)
  - Función de sumarización: SUM
  - Aclaración: This indicator represents the total count of students whose predicted probability of dropping out is critically high.

- **Course Dependency Index**:
  - Hechos: Number of Prerequisites (descendant nodes in curriculum graph)
  - Función de sumarización: SUM
  - Aclaración: This indicator represents the total count of subsequent courses in the curriculum mesh that depend on a specific course.

- **Bottleneck Severity Score**:
  - Hechos: (Failure Rate) * (Course Dependency Index)
  - Función de sumarización: AVG
  - Aclaración: This indicator represents the severity of a course acting as a bottleneck, calculated by multiplying its failure rate by its dependency index.

- **Projected Enrollment Count**:
  - Hechos: Projected Student Count
  - Función de sumarización: SUM
  - Aclaración: This indicator represents the forecasted enrollment demand for a specific subject in the upcoming semester.

- **Feature Importance Score**:
  - Hechos: Gini Importance Score (or gain weight of academic variables)
  - Función de sumarización: AVG
  - Aclaración: This indicator represents the relative importance of educational and demographic factors in predicting student dropout.

#### Step 2.2: Establish Correspondences

The goal of this step is to examine the available OLTP systems that contain the required information, as well as their characteristics, to be able to identify the correspondences between the conceptual model and the data sources.

The identified relations were the following:

- The table `academico.alm_programas_facultades` relates to the perspective "Faculty".
- The table `academico.alm_programas` relates to the perspective "Career (Program)".
- The table `public.areas` relates to the perspective "Area of Knowledge".
- The table `public.prs_colegios` relates to the perspectives "High School (Educational Origin)" and "High School Type".
- The table `public.prs_examen` relates to the perspective "Admission Modality". 
- The table `academico.pln_materias` relates to the perspective "Subject/Course".
- The table `academico.alumnos` relates to the perspective "Student (Level)".
- The field `id_sexo` of the table `public.uatf_datos` relates to the perspective "Gender".
- The fields `id_gestion` and `id_periodo` of the transactional tables (`academico.notas_planilla`, `public.postulantes`, `academico.alm_programaciones`) relate to the perspective "Academic Year / Time".
- The fields `sede` from the table `academico.alm_programas` and `cod_loc` from the table `public.prs_colegios` relate to the perspective "Geographic Location".
- The fields `estado_civil` and `nac_pais` from the table `public.uatf_datos`, along with `tipo_alumno` from the table `academico.alumnos`, relate to the perspective "Academic and Demographic Factor".

- The count of the field `id_ra` of the table `public.postulantes` relates to the indicator "Number of Applicants".
- The count of the field `id_alumno` of the table `academico.alumnos` (linked to admission records) relates to the indicator "Number of Admitted Students".
- The difference in the count of the field `id_ra` of the table `public.postulantes` across periods relates to the indicator "Growth Rate of Applicants".
- The difference in the count of the field `id_alumno` of the table `academico.alumnos` across periods relates to the indicator "Growth Rate of Admitted Students".
- The ratio between "Number of Admitted Students" and "Number of Applicants" relates to the indicator "Admission Rate".
- The field `nota` of the table `academico.notas_planilla` relates to the indicator "Average GPA".
- The field `nota` of the table `academico.notas_planilla` evaluated under the condition `< 51` relates to the indicator "Failure Rate".
- The multiple occurrences of the field `id_materia` for the same `id_alumno` in the table `academico.notas_planilla` relate to the indicator "Repetition Rate".
- The absence of recent records in the transactional tables for a student from the table `academico.alumnos` relates to the indicators "Dropout Rate" and "Number of Dropouts".
- The output of the machine learning model derived from the tables `academico.notas_planilla`, `academico.alumnos`, and `public.uatf_datos` relates to the indicator "Predicted Risk Probability".
- The count of students whose calculated predicted risk probability is >= 0.70 relates to the indicator "Number of Students in High Risk".
- The field `id_materia_padre` forming the curriculum structure in the table `academico.pln_materias` relates to the indicator "Course Dependency Index".
- The product of "Failure Rate" and "Course Dependency Index" relates to the indicator "Bottleneck Severity Score".
- The forecasted count of `id_alumno` per `id_materia` from historical data relates to the indicator "Projected Enrollment Count".
- The output weights of the machine learning model relates to the indicator "Feature Importance Score".

#### Step 2.3: Granularity level

According to the established correspondences, the resident fields in each referenced table were analyzed to intuit the meanings of each field.

- With respect to the perspective **"Gender"**, the data available in `public.uatf_datos` are the following:
  - `id_ra`: unique registration number.
  - `nro_dip`: ID document number.
  - `paterno`: paternal last name.
  - `materno`: maternal last name.
  - `nombres`: given names.
  - `id_sexo`: gender character ('M' or 'F').
  - `fec_nacimiento`: date of birth.
  - `nac_pais`: country of birth.
  - `estado_civil`: marital status.

- With respect to the perspective **"Academic Year / Time"**, the data available in the transactional tables (e.g., `academico.notas_planilla`) are the following:
  - `id_gestion`: year of the academic period.
  - `id_periodo`: semester or sub-period.
  - `id_matricula`: enrollment ID.
  - `_fecha_creacion`: creation timestamp.

- With respect to the perspective **"Faculty"**, the data available in `academico.alm_programas_facultades` are the following:
  - `id_facultad`: primary key of the faculty.
  - `facultad`: full name of the faculty.
  - `facu_abre`: abbreviation of the faculty name.
  - `direccion`, `telefono`, `email`: contact information.
  - `decano`: dean identifier.

- With respect to the perspective **"Career (Program)"**, the data available in `academico.alm_programas` are the following:
  - `id_programa`: primary key (code) of the career.
  - `programa`: full name of the career.
  - `id_facultad`: foreign key to the faculty.
  - `id_nivel`: academic level of the program.
  - `sede`: university branch (e.g. central vs regional).

- With respect to the perspective **"Area of Knowledge"**, the data available in `public.area` are the following:
  - `codigo_area`: primary key.
  - `sigla_area`: abbreviation.
  - `nombre`: full name of the area of knowledge.

- With respect to the perspectives **"Geographic Location"**, **"High School"** and **"High School Type"**, the data available in `public.prs_colegios` are the following:
  - `id_colegio`: primary key.
  - `colegio`: name of the high school.
  - `tipo`: type of high school (Fiscal, Particular, Convenio).
  - `area`: rural or urban area indicator.
  - `cod_loc`, `cod_dep`, `cod_prov`: locality, department and province codes.

- With respect to the perspective **"Admission Modality"**, the data available in `public.prs_examen` are the following:
  - `id_examen`: primary key.
  - `examen`: name of the admission exam/modality.
  - `costo`: cost of the exam.
  - `abreviacion`: short name.

- With respect to the perspective **"Subject/Course"**, the data available in `academico.pln_materias` are the following:
  - `id_materia`: primary key.
  - `sigla`: course code.
  - `materia`: name of the subject.
  - `hrs_teoricas`, `hrs_practicas`, `hrs_laboratorio`: hour allocations.
  - `nivel_academico`: semester/level in the curriculum.
  - `id_materia_padre`: prerequisite identifier.

- With respect to the perspectives **"Student Level"** and **"Academic and Demographic Factor"**, the data available in `academico.alumnos` are the following:
  - `id_alumno`: primary key.
  - `id_programa`: foreign key to career.
  - `fec_inscripcion`, `fec_egreso`: enrollment and graduation dates.
  - `estado`: current status (e.g. Active, Passive).
  - `tipo_alumno`: classification of the student.
  - `nivel_acad`: current academic level/year of the student.

Once all the pertinent information was collected and the data considered of interest to analyze the indicators was evaluated, the obtained results were the following:

- Perspective **"Gender"**:
  - `"id_sexo"` from the table `"public.uatf_datos"`. Since this references the gender of the student.
- Perspective **"Academic Year / Time"**:
  - `"id_gestion"` from the transactional tables. Since it references the year.
  - `"id_periodo"` from the transactional tables. Since it references the semester or period.
- Perspective **"Faculty"**:
  - `"facultad"` from the table `"academico.alm_programas_facultades"`. Since this references the full name of the faculty.
  - `"facu_abre"` from the table `"academico.alm_programas_facultades"`. Since it references the abbreviated name.
- Perspective **"Career (Program)"**:
  - `"programa"` from the table `"academico.alm_programas"`. Since this references the name of the career.
- Perspective **"Area of Knowledge"**:
  - `"nombre"` from the table `"public.area"`. Since this references the area of knowledge.
- Perspective **"Geographic Location"**:
  - `"cod_loc"` from the table `"public.prs_colegios"`. Since it references the high school locality.
  - `"sede"` from the table `"academico.alm_programas"`. Since it references the university branch location.
- Perspective **"High School (Educational Origin)"**:
  - `"colegio"` from the table `"public.prs_colegios"`. Since this references the name of the high school.
- Perspective **"High School Type"**:
  - `"tipo"` from the table `"public.prs_colegios"`. Since it indicates if the school is public, private or mixed.
- Perspective **"Admission Modality"**:
  - `"examen"` from the table `"public.prs_examen"`. Since this references the admission modality name.
- Perspective **"Subject/Course"**:
  - `"sigla"` from the table `"academico.pln_materias"`. Since it references the course code.
  - `"materia"` from the table `"academico.pln_materias"`. Since it references the course name.
- Perspective **"Student (Level)"**:
  - `"nivel_acad"` from the table `"academico.alumnos"`. Since it references the academic year level of the student.
- Perspective **"Academic and Demographic Factor"**:
  - `"estado_civil"`, `"nac_pais"` from `"public.uatf_datos"` and `"tipo_alumno"` from `"academico.alumnos"`. Since these are the strictly digitized factors allowed in the scope.

#### Step 2.4: Expanded Conceptual Model

In this step, the conceptual model is expanded by incorporating the fields selected for each perspective and the calculation formula for each indicator.

1. Number of Applicants and Admitted Students per Gender and Academic Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    G["Gender<br/><i>id_sexo</i>"]:::perspectiva
    AY["Academic Year<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Adm((Admission)):::relacion
    NA["Number of Applicants<br/><i>SUM(Number of Applicants)</i>"]:::indicador
    NAA["Number of Admitted Students<br/><i>SUM(Number of Admitted Students)</i>"]:::indicador

    %% Relaciones
    G --> Adm
    AY --> Adm
    Adm --> NA
    Adm --> NAA
```

2. Growth Rate of Applicants and Admitted Students

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    G["Gender<br/><i>id_sexo</i>"]:::perspectiva
    AY["Academic Year<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Gr((Growth)):::relacion
    GRA["Growth Rate of Applicants<br/><i>% Diff (Current - Previous)</i>"]:::indicador
    GRAD["Growth Rate of Admitted<br/><i>% Diff (Current - Previous)</i>"]:::indicador

    %% Relaciones
    G --> Gr
    AY --> Gr
    Gr --> GRA
    Gr --> GRAD
```

3. Distribution of Applicants and Admitted Students across Areas of Knowledge, Faculties, and Careers

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    AK["Area of Knowledge<br/><i>nombre</i>"]:::perspectiva
    F["Faculty<br/><i>facultad<br/>facu_abre</i>"]:::perspectiva
    C["Career<br/><i>programa</i>"]:::perspectiva
    AY["Academic Year<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Adm((Admission)):::relacion
    NA["Number of Applicants<br/><i>SUM(Number of Applicants)</i>"]:::indicador
    NAA["Number of Admitted<br/><i>SUM(Number of Admitted)</i>"]:::indicador

    %% Relaciones
    AK --> Adm
    F --> Adm
    C --> Adm
    AY --> Adm
    Adm --> NA
    Adm --> NAA
```

4. Number of Applicants and Admitted Students based on Geographic Location

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    GL["Geographic Location<br/><i>cod_loc<br/>sede</i>"]:::perspectiva
    AY["Academic Year<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Adm((Admission)):::relacion
    NA["Number of Applicants<br/><i>SUM(Number of Applicants)</i>"]:::indicador
    NAA["Number of Admitted<br/><i>SUM(Number of Admitted)</i>"]:::indicador

    %% Relaciones
    GL --> Adm
    AY --> Adm
    Adm --> NA
    Adm --> NAA
```

5. High Schools Contribution to Applicants and Admitted Students

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    HS["High School<br/><i>colegio</i>"]:::perspectiva
    AY["Academic Year<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Adm((Admission)):::relacion
    NA["Number of Applicants<br/><i>SUM(Number of Applicants)</i>"]:::indicador
    NAA["Number of Admitted<br/><i>SUM(Number of Admitted)</i>"]:::indicador

    %% Relaciones
    HS --> Adm
    AY --> Adm
    Adm --> NA
    Adm --> NAA
```

6. Influence of High School Type on Admission Rates

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    HST["High School Type<br/><i>tipo</i>"]:::perspectiva
    AY["Academic Year<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Adm((Admission)):::relacion
    NA["Number of Applicants<br/><i>SUM(Number of Applicants)</i>"]:::indicador
    NAA["Number of Admitted<br/><i>SUM(Number of Admitted)</i>"]:::indicador
    AR["Admission Rate<br/><i>Admitted / Applicants</i>"]:::indicador

    %% Relaciones
    HST --> Adm
    AY --> Adm
    Adm --> NA
    Adm --> NAA
    Adm --> AR
```

7. Common Admission Modalities

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    AM["Admission Modality<br/><i>examen</i>"]:::perspectiva
    F["Faculty<br/><i>facultad<br/>facu_abre</i>"]:::perspectiva
    C["Career<br/><i>programa</i>"]:::perspectiva
    AY["Academic Year<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Adm((Admission)):::relacion
    NAA["Number of Admitted<br/><i>SUM(Number of Admitted)</i>"]:::indicador

    %% Relaciones
    AM --> Adm
    F --> Adm
    C --> Adm
    AY --> Adm
    Adm --> NAA
```

8. Average Academic Performance per Faculty and Program

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    F["Faculty<br/><i>facultad<br/>facu_abre</i>"]:::perspectiva
    C["Career<br/><i>programa</i>"]:::perspectiva
    S["Subject/Course<br/><i>sigla<br/>materia</i>"]:::perspectiva
    AY["Academic Year<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Perf((Performance)):::relacion
    AGPA["Average GPA<br/><i>AVG(Grade)</i>"]:::indicador
    FR["Failure Rate<br/><i>AVG(Failed Flag)</i>"]:::indicador
    RR["Repetition Rate<br/><i>AVG(Repeating Flag)</i>"]:::indicador

    %% Relaciones
    F --> Perf
    C --> Perf
    S --> Perf
    AY --> Perf
    Perf --> AGPA
    Perf --> FR
    Perf --> RR
```

9. Dropout Rate per Faculty and Program

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    F["Faculty<br/><i>facultad<br/>facu_abre</i>"]:::perspectiva
    C["Career<br/><i>programa</i>"]:::perspectiva
    AY["Academic Year<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Drop((Dropout)):::relacion
    DR["Dropout Rate<br/><i>AVG(Dropout Flag)</i>"]:::indicador
    ND["Number of Dropouts<br/><i>SUM(Dropout Flag)</i>"]:::indicador

    %% Relaciones
    F --> Drop
    C --> Drop
    AY --> Drop
    Drop --> DR
    Drop --> ND
```

10. Probability of Dropout for Currently Enrolled Students in First/Second Year

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    ST["Student Level<br/><i>nivel_acad</i>"]:::perspectiva
    C["Career<br/><i>programa</i>"]:::perspectiva
    F["Faculty<br/><i>facultad<br/>facu_abre</i>"]:::perspectiva
    AY["Academic Year<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Risk((Risk Assessment)):::relacion
    PRP["Predicted Risk<br/><i>AVG(Risk Prob Score)</i>"]:::indicador
    NSHR["Students in High Risk<br/><i>SUM(High Risk Flag)</i>"]:::indicador

    %% Relaciones
    ST --> Risk
    C --> Risk
    F --> Risk
    AY --> Risk
    Risk --> PRP
    Risk --> NSHR
```

11. Bottleneck Subjects within Curriculum Mesh of each Faculty

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    S["Subject/Course<br/><i>sigla<br/>materia</i>"]:::perspectiva
    F["Faculty<br/><i>facultad<br/>facu_abre</i>"]:::perspectiva
    C["Career<br/><i>programa</i>"]:::perspectiva
    AY["Academic Year<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Flow((Academic Flow)):::relacion
    FR["Failure Rate<br/><i>AVG(Failed Flag)</i>"]:::indicador
    CDI["Course Dependency<br/><i>SUM(Prerequisites)</i>"]:::indicador
    BSS["Bottleneck Severity<br/><i>AVG(Fail * Dependency)</i>"]:::indicador

    %% Relaciones
    S --> Flow
    F --> Flow
    C --> Flow
    AY --> Flow
    Flow --> FR
    Flow --> CDI
    Flow --> BSS
```

12. Projected Demand for Course Enrollments

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    S["Subject/Course<br/><i>sigla<br/>materia</i>"]:::perspectiva
    F["Faculty<br/><i>facultad<br/>facu_abre</i>"]:::perspectiva
    C["Career<br/><i>programa</i>"]:::perspectiva
    AP["Academic Period<br/><i>id_gestion<br/>id_periodo</i>"]:::perspectiva
    Dem((Demand)):::relacion
    PEC["Projected Enrollment<br/><i>SUM(Projected Count)</i>"]:::indicador

    %% Relaciones
    S --> Dem
    F --> Dem
    C --> Dem
    AP --> Dem
    Dem --> PEC
```

13. Significant Predictors of Early University Dropout

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    ADF["Demographic Factor<br/><i>estado_civil<br/>nac_pais<br/>tipo_alumno</i>"]:::perspectiva
    F["Faculty<br/><i>facultad<br/>facu_abre</i>"]:::perspectiva
    C["Career<br/><i>programa</i>"]:::perspectiva
    Pred((Predictor)):::relacion
    FIS["Feature Importance<br/><i>Gini Importance Score</i>"]:::indicador

    %% Relaciones
    ADF --> Pred
    F --> Pred
    C --> Pred
    Pred --> FIS
```

### Step 3: Data Warehouse logical model 

#### Step 3.1: Logical Model Type of the Data Warehouse

The selected schema will be the **Star Schema (Esquema en Estrella)**.

**Justification:** The Star Schema is exactly the right choice for the UATF academic DSS. As recommended by our data engineering standards, it separates quantitative facts from descriptive dimensions perfectly without over-complicating queries with excessive `JOIN` operations (as a Snowflake schema would). Furthermore, it allows us to consolidate several related conceptual perspectives into unified, wide dimension tables (e.g., grouping all student demographics into a single `DIM_ESTUDIANTE`), which maximizes read performance in PostgreSQL and makes the resulting OLAP cubes extremely intuitive for end-users.

#### Step 3.2: Dimension Tables

In this step, we design the physical dimension tables based on our previously defined perspectives. For a Star Schema, perspectives that are hierarchically or conceptually related to the same entity are consolidated (denormalized) into a single wide dimension to optimize performance. 

Every dimension will strictly use a **Surrogate Key (SK)** (e.g., `id_estudiante_sk` as auto-incremental) as its primary key, to isolate the Data Warehouse from changes in the OLTP systems.

- **Perspectives "Gender", "Geographic Location", "High School", "High School Type", "Student Level", and "Academic and Demographic Factor":**
  - All these perspectives describe the student's profile and origin. They will be consolidated into a single dimension named `DIM_ESTUDIANTE`.
  - A surrogate primary key named `id_estudiante_sk` will be added.
  - The names of the fields will be modified to be intuitive (e.g., `id_sexo` becomes `genero`, `tipo` becomes `tipo_colegio`).

```mermaid
graph LR
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef dimension fill:#bbf,stroke:#333,stroke-width:2px;

    P["Perspectivas:<br/>Gender<br/>Geographic Loc<br/>High School..."]:::perspectiva
    D["DIM_ESTUDIANTE<br/><i>🔑 id_estudiante_sk</i><br/>id_alumno (NK)<br/>genero<br/>estado_civil<br/>nacionalidad<br/>colegio_origen<br/>tipo_colegio<br/>localidad<br/>sede_universitaria<br/>nivel_academico<br/>tipo_alumno"]:::dimension

    P --> D
```

- **Perspectives "Faculty", "Career (Program)", and "Area of Knowledge":**
  - These perspectives are part of the academic structure hierarchy. They will be consolidated into a single dimension named `DIM_PROGRAMA`.
  - A surrogate primary key named `id_programa_sk` will be added.
  - The fields will be renamed for clarity (e.g., `facu_abre` becomes `facultad_abrev`).

```mermaid
graph LR
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef dimension fill:#bbf,stroke:#333,stroke-width:2px;

    P["Perspectivas:<br/>Faculty<br/>Career<br/>Area of Knowledge"]:::perspectiva
    D["DIM_PROGRAMA<br/><i>🔑 id_programa_sk</i><br/>id_programa (NK)<br/>carrera<br/>facultad<br/>facultad_abrev<br/>area_conocimiento"]:::dimension

    P --> D
```

- **Perspective "Subject/Course":**
  - The new dimension table will be named `DIM_MATERIA`.
  - A surrogate primary key named `id_materia_sk` will be added.
  - Field names will be adapted for clarity.

```mermaid
graph LR
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef dimension fill:#bbf,stroke:#333,stroke-width:2px;

    P["Perspectiva:<br/>Subject/Course"]:::perspectiva
    D["DIM_MATERIA<br/><i>🔑 id_materia_sk</i><br/>id_materia (NK)<br/>sigla<br/>nombre_materia"]:::dimension

    P --> D
```

- **Perspective "Admission Modality":**
  - The new dimension table will be named `DIM_ADMISION`.
  - A surrogate primary key named `id_admision_sk` will be added.
  - The field `examen` will be renamed to `modalidad_ingreso`.

```mermaid
graph LR
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef dimension fill:#bbf,stroke:#333,stroke-width:2px;

    P["Perspectiva:<br/>Admission Modality"]:::perspectiva
    D["DIM_ADMISION<br/><i>🔑 id_admision_sk</i><br/>id_examen (NK)<br/>modalidad_ingreso"]:::dimension

    P --> D
```

- **Perspective "Academic Year / Time":**
  - The new dimension table will be named `DIM_PERIODO_ACADEMICO`.
  - A surrogate primary key named `id_periodo_sk` will be added.
  - *Note on Time Dimension*: Since the university tracks academic events primarily by term (not by specific daily timestamps), this dimension focuses on the academic timeline rather than traditional calendar dates. We consolidate "Gestión" (Year) and "Periodo" (Semester/Annual) into logical groupings.

```mermaid
graph LR
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef dimension fill:#bbf,stroke:#333,stroke-width:2px;

    P["Perspectiva:<br/>Academic Year / Time"]:::perspectiva
    D["DIM_PERIODO_ACADEMICO<br/><i>🔑 id_periodo_sk</i><br/>gestion (Año)<br/>periodo (Nro)<br/>tipo_periodo<br/>descripcion"]:::dimension

    P --> D
```

#### Step 3.3: Fact Tables

In this step, we define the fact table that will contain the measurements (facts) through which the study indicators will be built and calculated. 

According to the HEFESTO methodology for Star Schemas, the following steps are performed:
- A name is assigned to the fact table representing the analyzed information area. In our case: `FACT_RENDIMIENTO_ACADEMICO`.
- The primary key is defined as the combination of the primary keys of each related dimension table (`id_estudiante_sk`, `id_programa_sk`, `id_materia_sk`, `id_periodo_sk`, `id_admision_sk`).
- Fact fields are created to store the atomic measurements necessary to compute the indicators defined in the conceptual model. Following the `hefesto-dw-engineer` data engineering standards, some of these facts will be numerical measures (e.g., grades, probabilities), and others will be calculated boolean flags (0 or 1) to enable fast `SUM` and `AVG` aggregation for rates.

The established facts based on our indicators are:
- "Number of Applicants" and "Number of Admitted Students" -> `postulante`, `admitido` (Flags 1/0)
- "Average GPA" -> `nota_final` (Numeric)
- "Failure Rate" -> `reprobado` (Flag 1/0)
- "Repetition Rate" -> `repitente` (Flag 1/0)
- "Dropout Rate" and "Number of Dropouts" -> `desertor` (Flag 1/0)
- "Predicted Risk Probability" -> `probabilidad_riesgo` (Numeric)
- "Number of Students in High Risk" -> `alto_riesgo` (Flag 1/0)
- "Course Dependency Index" -> `indice_dependencia` (Numeric)
- "Projected Enrollment Count" -> `demanda_proyectada` (Numeric)
- "Feature Importance Score" -> `importancia_variable` (Numeric)

Visually, the consolidation of these indicators into the fact table is represented as follows:

```mermaid
graph LR
    %% Definición de estilos
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef hechos fill:#000,stroke:#333,stroke-width:2px,color:#fff,text-align:left;

    %% Nodos
    R((Rendimiento<br/>Académico)):::relacion
    I1["Admitted Students<br/><i>SUM(admitido)</i>"]:::indicador
    I2["Average GPA<br/><i>AVG(nota_final)</i>"]:::indicador
    I3["Failure Rate<br/><i>AVG(reprobado)</i>"]:::indicador
    I4["Dropout Rate<br/><i>AVG(desertor)</i>"]:::indicador
    I5["Risk Probability<br/><i>AVG(prob_riesgo)</i>"]:::indicador
    IN["..."]:::indicador

    H["<b>FACT_RENDIMIENTO_ACADEMICO</b><hr/><i>🔑 id_estudiante_sk<br/>🔑 id_programa_sk<br/>🔑 id_materia_sk<br/>🔑 id_periodo_sk<br/>🔑 id_admision_sk</i><hr/>postulante<br/>admitido<br/>nota_final<br/>reprobado<br/>repitente<br/>desertor<br/>probabilidad_riesgo<br/>alto_riesgo<br/>indice_dependencia<br/>demanda_proyectada<br/>importancia_variable"]:::hechos

    %% Relaciones
    R --> I1
    R --> I2
    R --> I3
    R --> I4
    R --> I5
    R --> IN
    
    I1 --> H
    I2 --> H
    I3 --> H
    I4 --> H
    I5 --> H
    IN --> H
```

#### Step 3.4: Joins

For the Star Schema defined, the corresponding joins must be made between the dimension tables and the fact table. This solidifies the logical model into an Entity-Relationship (ER) schema.

The pertinent joins are established as follows:
- The dimension `DIM_ESTUDIANTE` relates `1` to `N` with `FACT_RENDIMIENTO_ACADEMICO` via `id_estudiante_sk`.
- The dimension `DIM_PROGRAMA` relates `1` to `N` with `FACT_RENDIMIENTO_ACADEMICO` via `id_programa_sk`.
- The dimension `DIM_MATERIA` relates `1` to `N` with `FACT_RENDIMIENTO_ACADEMICO` via `id_materia_sk`.
- The dimension `DIM_ADMISION` relates `1` to `N` with `FACT_RENDIMIENTO_ACADEMICO` via `id_admision_sk`.
- The dimension `DIM_PERIODO_ACADEMICO` relates `1` to `N` with `FACT_RENDIMIENTO_ACADEMICO` via `id_periodo_sk`.

Graphically, the final Logical Model (Star Schema) of the Data Warehouse looks like this:

```mermaid
erDiagram
    FACT_RENDIMIENTO_ACADEMICO {
        int id_estudiante_sk FK
        int id_programa_sk FK
        int id_materia_sk FK
        int id_periodo_sk FK
        int id_admision_sk FK
        int postulante
        int admitido
        float nota_final
        int reprobado
        int repitente
        int desertor
        float probabilidad_riesgo
        int alto_riesgo
        int indice_dependencia
        int demanda_proyectada
        float importancia_variable
    }
    
    DIM_ESTUDIANTE {
        int id_estudiante_sk PK
        string id_alumno "Natural Key"
        string genero
        string estado_civil
        string nacionalidad
        string colegio_origen
        string tipo_colegio
        string localidad
        string sede_universitaria
        string nivel_academico
        string tipo_alumno
    }
    
    DIM_PROGRAMA {
        int id_programa_sk PK
        string id_programa "Natural Key"
        string carrera
        string facultad
        string facultad_abrev
        string area_conocimiento
    }
    
    DIM_MATERIA {
        int id_materia_sk PK
        string id_materia "Natural Key"
        string sigla
        string nombre_materia
    }
    
    DIM_ADMISION {
        int id_admision_sk PK
        string id_examen "Natural Key"
        string modalidad_ingreso
    }
    
    DIM_PERIODO_ACADEMICO {
        int id_periodo_sk PK
        int gestion
        int periodo
        string tipo_periodo
        string descripcion
    }

    DIM_ESTUDIANTE ||--o{ FACT_RENDIMIENTO_ACADEMICO : "has"
    DIM_PROGRAMA ||--o{ FACT_RENDIMIENTO_ACADEMICO : "has"
    DIM_MATERIA ||--o{ FACT_RENDIMIENTO_ACADEMICO : "has"
    DIM_ADMISION ||--o{ FACT_RENDIMIENTO_ACADEMICO : "has"
    DIM_PERIODO_ACADEMICO ||--o{ FACT_RENDIMIENTO_ACADEMICO : "has"
```


### Step 4: Data Integration

#### Step 4.1: Initial Load

#### Step 4.2: Update Strategy