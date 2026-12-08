# Guía de Diseño ETL con Apache Hop para Esquemas en Estrella

Esta guía te ayudará a mapear los conceptos de Data Warehousing (metodología HEFESTO) a las herramientas prácticas de Apache Hop para poblar tu Sistema de Soporte a Decisiones (DSS).

---

## 1. Conceptos Básicos: Pentaho vs Apache Hop
Al ser el sucesor moderno de Pentaho, Apache Hop cambió algunos nombres para hacerlos más universales:
*   **Transformation (Transformación) ➔ Pipeline:** Archivo `.hpl`. Es donde ocurre el movimiento y limpieza de datos (nivel de fila). Son las cajas y flechas de datos reales.
*   **Job (Trabajo) ➔ Workflow:** Archivo `.hwf`. Es el orquestador. Define qué pipelines se ejecutan primero y qué hacer si algo falla (control de flujo).
*   **Step (Paso) ➔ Transform:** Cada cajita dentro de un Pipeline.
*   **Connection ➔ Relational Database Connection:** Ahora se configuran como *Metadatos* a nivel de proyecto, lo que hace muy fácil cambiar entre base de datos de "Desarrollo" y "Producción".

---

## 2. Arquitectura del ETL para un Esquema en Estrella

Para cargar un esquema en estrella (Star Schema), **siempre** debes respetar este orden de carga en tu Workflow maestro:
1.  **Tablas de Dimensiones (Dimensions):** Se cargan primero para generar las llaves subrogadas (Surrogate Keys o IDs internos del Data Warehouse).
2.  **Tablas de Hechos (Facts):** Se cargan después, ya que necesitan buscar los IDs que se generaron en el paso anterior para mantener la integridad referencial.

---

## 3. Carga de Dimensiones (Pipelines de Dimensiones)

El objetivo aquí es extraer los catálogos o entidades maestras (ej. Clientes, Productos, Tiempo) de la base de datos relacional y cargarlos en tu Data Warehouse.

### Transforms clave a utilizar en Apache Hop:
1.  **`Table Input` (Lectura):** Te conectas a tu base de datos fuente transaccional (ej. PostgreSQL, MySQL) y haces un `SELECT id_producto, nombre, categoria FROM productos`.
2.  **`Select Values` (Limpieza):** Te permite renombrar campos, eliminar columnas que no necesitas o cambiar tipos de datos.
3.  **`Dimension Lookup/Update` (¡El Transform más importante!):** Este es el núcleo de un Data Warehouse. 
    *   Este componente toma tu tabla fuente y la compara con tu tabla de dimensión en el DW.
    *   Genera automáticamente la **Llave Subrogada** (SK) autoincremental.
    *   Maneja Dimensiones Lentamente Cambiantes (SCD - Slowly Changing Dimensions). Puedes decirle si quieres sobreescribir la información cuando un nombre cambia (SCD Tipo 1) o guardar un historial creando una nueva fila con fechas de caducidad (SCD Tipo 2).

---

## 4. Carga de Hechos (Pipelines de Fact Tables)

El objetivo es extraer los eventos transaccionales (ej. Ventas, Matrículas de estudiantes, Transacciones) y cruzar sus IDs originales (Natural Keys) con tus tablas de dimensiones para obtener las llaves subrogadas (Surrogate Keys).

### Transforms clave a utilizar:
1.  **`Table Input` (Lectura de Hechos):** Traes la información de las ventas/transacciones puras de la base de datos relacional transaccional.
2.  **`Database Lookup` o `Dimension Lookup/Update` (Modo Búsqueda):** Para cada fila transaccional, necesitas ir a buscar el ID de la dimensión. 
    *   *Ejemplo:* Si la transacción tiene el `id_cliente_origen = 45`, usas este transform apuntando a tu Dimensión de Clientes en el DW para recuperar el `sk_cliente` que generó Apache Hop en el paso anterior.
3.  **`Calculator` / `Filter Rows`:** Si necesitas calcular medidas adicionales (ej. Total = Cantidad * Precio) o limpiar transacciones inválidas.
4.  **`Table Output` (Escritura):** Como la tabla de hechos suele ser masiva y no actualiza registros (solo inserta), usas `Table Output` para hacer una carga rápida (Bulk Load) directamente en el Data Warehouse.

---

## 5. Orquestación (El Workflow)

No ejecutas tus pipelines a mano. Creas un archivo Workflow (`.hwf`) que unirá todo tu proceso.

### Transforms de Workflow a utilizar:
1.  **`Start`:** El punto de inicio del cronograma.
2.  **`Pipeline`:** Llamas a tus archivos `.hpl`. Creas una secuencia:
    *   `Start` ➔ `Pipeline: Dimensión Tiempo` ➔ `Pipeline: Dimensión Usuarios` ➔ `Pipeline: Hechos Ventas` ➔ `Success`.
3.  **`Mail`:** Opcionalmente, si un Pipeline de dimensión falla, puedes desviar la flecha hacia un componente `Mail` para que Hop te envíe un correo alertando que el ETL falló.

---

## 6. Primeros pasos para arrancar tu entorno

Si levantaste Apache Hop Web en Docker:
1.  **Crear un Proyecto:** Arriba a la derecha en la barra de Hop, haz clic en `Project` > `New`. Esto aislará tus variables, conexiones y archivos.
2.  **Crear Conexiones:** Ve al explorador de Metadatos (icono a la izquierda), crea dos conexiones Relacionales: una que apunte a tu BD Transaccional (Origen) y otra a tu Data Warehouse (Destino).
3.  **Crear tu primer Pipeline:** Archivo > Nuevo > Pipeline. Empieza creando tu dimensión más simple (ej. Dimensión Tiempo/Calendario o Dimensión Sucursales).
