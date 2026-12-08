This file contains a detailed summary of the academic context of a student such that:  

### 1. Program & Degree Level: **`academico.alm_programas`**
This is the primary table defining academic programs and their educational level/degree.

* **Key Columns:**
  * `id_nivel` (`smallint`): Numeric identifier for the degree level.
  * `nivel` (`varchar(45)`): Degree level denomination (e.g., `LICENCIATURA`, `TEC. SUPERIOR`, `TEC. MEDIO`, `AUXILIAR`).
  * `_tipo_academico` (`char(3)`): Academic program classification:
    * `CAR`: Carrera
    * `PRO`: Programa
    * `TEM`: Técnico Medio
    * `TES`: Técnico Superior
    * `EXT`: Extensión Libre
    * `CUR`: Curso
  * `tipo` (`varchar`): Academic delivery regimen (`A` = Anual, `S` = Semestral, `P` = Programa) linked to `academico.carreras_tipos`.
  * `titulo` (`varchar(45)`): Academic title / degree granted.

---

### 2. Academic Level & Progression: **`academico.niveles_programaciones`**
Manages the progression levels (semesters / years) defined for each program.

* **Key Columns:**
  * `id_programa` (`char(3)`): Program code.
  * `nivel_academico` (`integer`): Academic level (Semester `1..10` or Year `1..5`).
  * `cantidad_materias_arrastre` (`integer`): Maximum allowed pending subjects for that level.

---

### 3. Study Plans & Subject Levels: **`academico.planes`**
Contains the curriculum structures and maps subjects to specific academic levels.

* **Key Columns:**
  * `id_plan` (`smallint`): Study plan code.
  * `id_programa` (`char(3)`): Program code.
  * `id_materia_eqv` (`integer`): Subject code.
  * `nivel_academico` (`smallint`): The academic year or semester level assigned to the course.

---

### 4. Degree Certification Info: **`academico.alm_programas_informacion`**
* **Key Column:**
  * `diploma_academico` (`varchar`): Full academic diploma title issued to graduates.

---

### 5. Academic Regimen Types: **`academico.carreras_tipos`**
* **Values:**
  * `A` → **Anual** (40 weeks)
  * `S` → **Semestral** (20 weeks)
  * `P` → **Programa** (40 weeks)

---

### Example SQL Query to Retrieve Academic Level Context:
```sql
SELECT 
    p.id_programa,
    p.programa,
    p.nivel AS nivel_grado,
    p._tipo_academico,
    t.descripcion AS regimen_academico,
    info.diploma_academico
FROM academico.alm_programas p
LEFT JOIN academico.carreras_tipos t ON p.tipo = t.tipo
LEFT JOIN academico.alm_programas_informacion info ON p.id_programa = info.id_programa
WHERE p.activo = '1';
```