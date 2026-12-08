---
aliases:
  - "Prompt: data set"
---
## Objetivo

Audita y mejora el dataset sintético existente para que reproduzca de forma realista la estructura, dominios, relaciones y comportamiento histórico del OLTP Jachasun, y sirva para probar el ETL Apache Hop y el DW del proyecto DSS UATF.

El dataset debe cubrir el periodo 2000–2025 y ser de tamaño razonable para pruebas locales. No debe conectarse ni escribir en la instancia real de Jachasun.

## Fuentes de verdad

Antes de modificar datos, inspecciona:

- El DDL del OLTP, especialmente `C:\Users\krodr\profile\private\dss-system-architecture\infra\postgres-tx\ddl\ddl_jachasun.sql`.
- Los CSV, Excel, SQL y fixtures del dataset existente.
- Los contratos y documentación DW en `C:\Users\krodr\profile\private\dss-system-architecture\docs\dw`.
- Las migraciones y pruebas de integración en `C:\Users\krodr\profile\private\dss-system-architecture\infra\dw-schema` e `C:\Users\krodr\profile\private\dss-system-architecture\infra\dw-integration`.
- La configuración Docker local que define la base de datos OLTP de prueba.

Busca primero la ubicación real de cada archivo; no supongas rutas alternativas. El DDL determina nombres, tipos, claves, restricciones y nulabilidad. La documentación funcional determina las reglas analíticas confirmadas. Si hay contradicciones, repórtalas: no las resuelvas silenciosamente.

## Reglas funcionales confirmadas

- El identificador histórico del estudiante es `id_alumno`. No inventes atributos personales históricos por periodo si la fuente no los conserva.
- La aprobación/reprobación se determina principalmente con `GREATEST(nota, nota_2da)`: mayor a 50 es aprobado; entre 1 y 50, reprobado; 0 puede representar abandono según las reglas acordadas. No sustituyas esta regla por `notas_planilla.estado` sin justificarlo.
- Para abandono, usa la definición acordada por DSA: menos de dos parciales rendidos. La continuidad se evalúa buscando cursado en el siguiente cierre académico autorizado; no asumas que el periodo siguiente es `periodo + 1`.
- En postulaciones, `estado = 'A'` representa aprobado y `estado = 'P'` reprobado, según el comentario disponible; valida esos dominios contra el DDL y los archivos existentes.
- Considera las exclusiones de programas y materias ya documentadas en las consultas de referencia del proyecto. No añadas exclusiones nuevas sin evidencia.
- Los periodos académicos deben respetar los calendarios y códigos existentes; no supongas que todas las carreras son semestrales ni que solo existen periodos 1 y 2.

## Privacidad y seguridad

- Genera únicamente datos sintéticos. No copies nombres, documentos, teléfonos, direcciones, identificadores personales ni filas de producción.
- Si existen estadísticas reales agregadas y autorizadas, puedes usarlas para aproximar distribuciones; nunca uses registros personales como plantilla.
- No muestres, guardes ni reproduzcas credenciales o archivos `.env`.
- No ejecutes inserciones contra Jachasun real. Todo seed debe apuntar explícitamente a la base local de pruebas.

## Trabajo por etapas

1. **Inventario y diagnóstico**
   - Enumera las tablas y archivos existentes, sus cantidades, cobertura temporal, claves y relaciones.
   - Contrasta el dataset con el DDL: columnas faltantes, tipos incorrectos, dominios imposibles, referencias huérfanas, duplicados y nulabilidad incompatible.
   - Evalúa la representación de facultades, carreras semestralizadas y anualizadas, estudiantes, postulaciones, materias, planillas de notas y cierres académicos.
   - Señala qué aspectos del OLTP no pueden inferirse solo con el DDL o los datos disponibles.

2. **Plan de mejora**
   - Presenta brechas priorizadas y las reglas propuestas antes de una transformación destructiva.
   - Distingue hechos confirmados, aproximaciones sintéticas y decisiones pendientes de DSA/TI.
   - Conserva el dataset original o permite regenerarlo; no sobrescribas la única copia.

3. **Generación/mejora**
   - Produce datos deterministas y reproducibles con una semilla fija.
   - Mantén integridad referencial, unicidad, tipos, nulabilidad, secuencias y restricciones del OLTP.
   - Incluye historias plausibles de carreras semestrales y anuales, cambios de planes, periodos académicos irregulares cuando el catálogo los soporte, postulaciones y trayectorias de cursado.
   - Incluye casos normales y casos límite útiles para probar el ETL: aprobados, reprobados, abandono por parciales, repetición de materias, estudiantes sin siguiente cierre, programas excluidos, notas nulas si el DDL las permite y estados desconocidos documentados.
   - Evita distribuciones artificialmente uniformes y combinaciones académicas imposibles.
   - No inventes dimensiones, columnas, estados ni reglas de negocio que no existan en las fuentes.

4. **Entregables**
   - Deja los datos y scripts en la ubicación de fixtures/dataset que corresponda según la estructura actual del repo.
   - Incluye instrucciones para cargar el dataset solo en el PostgreSQL local de pruebas.
   - Produce un reporte de perfil y validación en CSV, indicando tabla, regla, resultado esperado, resultado observado y estado.
   - Documenta cómo regenerar el dataset y cómo comprobar su versión/hash.
   - No agregues datos generados, builds, logs, dumps, secretos ni archivos temporales a Git.

## Validación obligatoria

Antes de dar el trabajo por terminado:

- Comprueba que el SQL de seed sea compatible con el DDL y se ejecute en una base de pruebas limpia.
- Valida PK, FK, unicidad, dominios, nulabilidad y referencias huérfanas.
- Comprueba que existan registros suficientes para `FACT_ADMISION`, `FACT_CURSADO` y `FACT_RETENCION_DESERCION`, sin mezclar sus granos.
- Verifica que los casos de continuidad usen cierres académicos y no aritmética sobre el código de periodo.
- Ejecuta las pruebas de integración Docker aplicables y reporta los comandos y resultados reales.
- No afirmes que el dataset replica exactamente Jachasun: explica qué fidelidad estructural y estadística se pudo validar y qué requiere datos agregados autorizados o confirmación de DSA/TI.

## Límites de alcance

No modifiques el OLTP real, el esquema DW, los workflows de producción ni servicios ajenos al alcance. No incluyas `loadmanager`, `olap-service`, `saiku-ui` u otros proyectos salvo que una prueba existente dependa explícitamente de ellos. Si una decisión requiere autorización o cambia una regla funcional, detente y solicita confirmación.