```sql
SELECT
    n.nspname AS esquema,
    p.proname AS funcion,
    pg_get_function_identity_arguments(p.oid) AS argumentos,
    pg_get_functiondef(p.oid) AS definicion
FROM pg_proc p
JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE n.nspname IN ('estadisticas', 'academico')
  AND p.proname IN (
      'f_matriz_compromiso_desercion',
      'f_desercion_estudiante_gestion',
      'f_desercion_estudiante_gestion_carrera',
      'f_desercion_estudiante_gestion_carrera_poblacion',
      'f_desercion_estudiante_gestion_programacion',
      'f_desercion_programados',
      'f_permanencia_anios',
      'f_permanencia_gestiones'
  )
ORDER BY n.nspname, p.proname, argumentos;
```


```sql
SELECT pg_get_viewdef(
    'academico.v_sexo_aprobado_reprobado_abandono'::regclass,
    true
);
```