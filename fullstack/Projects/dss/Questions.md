### Lo que ya está construido

- Esquema, roles, calendario de cierres y control de ejecuciones.
- Cinco dimensiones, soporte físico para SCD2 de estudiante y las tres tablas de hechos.
- Extracción Hop de las nueve fuentes y preparación de dimensiones, `fact_admision` y `fact_cursado`.
- Publisher atómico y pruebas Docker con fixtures.

La evidencia actual es **sintética**. El smoke prepara nueve manifiestos, cinco lotes dimensionales y dos lotes de hechos, pero termina intencionalmente sin publicar porque falta `fact_retencion_desercion`. Por eso, `fact_admision` y `fact_cursado` están preparados en el área privada de publicación, no demostrados todavía como una carga completa visible en `dw`.

### Qué falta para completar el MVP

1. **Implementar `fact_retencion_desercion`** a partir de cursado y cierres DSA. La tabla existe; falta la transformación, sus reglas aprobadas y sus pruebas.
2. **Completar y probar el workflow de extremo a extremo**: una ejecución exitosa que publique los tres hechos, y fallos/reintentos que demuestren que la publicación previa se conserva y que un nuevo intento usa otro `run_id`.
3. **Validar los contratos contra Jachasun real.** El registro [validation-dw-001.md](C:/Users/krodr/profile/private/dss-system-architecture/docs/dw/source-contracts/validation-dw-001.md) dice que esta validación sigue pendiente. Confirmar que un login funcione no demuestra tipos, cardinalidades, volúmenes, permisos de todas las fuentes ni planes de consulta.
4. **Ejecutar y conciliar la carga histórica 2000–2025.** La prueba descrita actualmente cubre fixtures y el corte 2025/2; no acredita aún una carga histórica completa.
5. **Cerrar la preparación operativa**: credenciales y permisos productivos mínimos, procedimiento de ejecución/reproceso, límites y tiempos, monitoreo, respaldo y recuperación.

Hay además una decisión de documentación que conviene resolver antes de cerrar #133: se afirma que el flujo no usa `etl_work`, pero el publisher actual sí depende de `etl_work` como landing privado para preparar y validar los lotes antes de publicarlos. No es la antigua capa de extracción RAW de Go, pero hay que definir explícitamente si esa área transaccional interna está permitida en el MVP; de lo contrario, habría que rediseñar el publisher.

### Preguntas para DSA

- ¿Qué significa exactamente **abandono** en los datos? 
	- 
- ¿Qué valores de `notas_planilla.estado` significan aprobado, reprobado y otros estados? 
	- observacion
		- 
	- ¿Cómo prevalecen nota complementaria, segundo turno y examen de mesa?
		-  
- ¿Qué valores de `postulantes.estado` representan admisión efectiva y cuáles deben quedar como desconocidos?
```sql
  COMMENT ON COLUMN public.postulantes.estado IS 'P = ''EN CASO DE REPROBADOS''
                                                 A = ''EN CASO DE APROBADOS''
```

- ¿Cómo se define continuidad entre cierres: qué pasa con pausas, cambios de carrera, transferencias o estudiantes sin inscripción posterior?
	- 
- ¿Cuál es la fórmula institucional de PPA, materias arrastradas y repetición?
	- 
- Para el histórico, ¿qué atributos del estudiante se pueden afirmar en cada periodo? Una fotografía actual no reconstruye por sí sola su perfil de años anteriores.
- ¿Se aprueba formalmente el filtro de programas y su interpretación de actividad para el DW?
### Preguntas para TI/DBA

- ¿Confirman en la instancia real `public.postulantes` como fuente operativa y la unicidad/grano de `id_alumno`?
	- 
- ¿Qué tipos, nulos y restricciones reales tienen las nueve fuentes? En particular, ¿cómo se relacionan los tipos de `notas_planilla.id_materia` y `pln_materias.id_materia`?
	- 
- ¿Puede TI proporcionar evidencia acotada de permisos de solo lectura, cardinalidades, volúmenes y `EXPLAIN`, con límites y horario aprobados?
	- 
- ¿Cómo se obtendrá una lectura multisource suficientemente consistente durante una ejecución, dado que varias conexiones con el mismo `run_id` no comparten automáticamente una única fotografía?
	- 
- ¿Qué cuenta tendrá Hop en producción y qué funciones/escrituras se le permitirá ejecutar? ¿Quién provisionará secretos y operará cierres y reprocesos?

Abandono -> 

porcentage de materia aprobadas

Desercion -> matriculado 4 anios  anio 5 no se puede desde cero.


