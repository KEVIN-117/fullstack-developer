# Metodología HEFESTO: Caso Práctico - Proceso de Ventas

El siguiente documento detalla la aplicación paso a paso de la Metodología HEFESTO para la construcción de un Data Warehouse (DW) basado en un caso práctico enfocado en el proceso de **Ventas** de una empresa.

---

## 1. Análisis de Requerimientos

El objetivo de esta fase es identificar las necesidades de información de los usuarios para la toma de decisiones.

### a) Identificar Preguntas de Negocio
Tras indagar con los usuarios del proceso de ventas, se definieron las siguientes preguntas clave de negocio:
1. *¿Cuántas unidades de cada producto fueron vendidas a sus clientes en un periodo determinado?* (Unidades vendidas de cada producto a cada cliente en un tiempo determinado).
2. *¿Cuál fue el monto total de ventas de productos a cada cliente en un periodo determinado?* (Monto total de ventas de cada producto a cada cliente en un tiempo determinado).

### b) Identificar Indicadores y Perspectivas
De las preguntas anteriores, se descomponen los indicadores (valores numéricos a analizar) y las perspectivas (los objetos mediante los cuales se examinarán los indicadores).

**Indicadores:**
- Unidades vendidas.
- Monto total de ventas.

**Perspectivas:**
- Clientes.
- Productos.
- Tiempo.

### c) Modelo Conceptual
Se construye el modelo conceptual que relaciona las perspectivas con los indicadores a través de un área de estudio central (Venta).

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    C[Clientes]:::perspectiva
    P[Productos]:::perspectiva
    T[Tiempo]:::perspectiva
    V((Venta)):::relacion
    I1[Unidades Vendidas]:::indicador
    I2[Monto Total de Ventas]:::indicador

    %% Relaciones
    C --> V
    P --> V
    T --> V
    V --> I1
    V --> I2
```

---

## 2. Análisis de los OLTP

En esta fase se examinan las fuentes de datos operacionales (OLTP) para determinar cómo calcular los indicadores y de dónde extraer la información.

### a) Conformar Indicadores
Se define la fórmula matemática y la función de sumarización para cada indicador:
- **Unidades Vendidas:**
  - Hechos: Unidades Vendidas.
  - Función de sumarización: `SUM`.
- **Monto Total de Ventas:**
  - Hechos: (Unidades Vendidas) * (Precio de Venta).
  - Función de sumarización: `SUM`.

### b) Establecer Correspondencias
Se identifica qué tablas y campos del sistema OLTP corresponden a los elementos del modelo conceptual.
- **Perspectiva "Productos":** Tabla `Productos`.
- **Perspectiva "Clientes":** Tabla `Clientes`.
- **Perspectiva "Tiempo":** Campo `Fecha` de la tabla `Facturas_Venta`.
- **Indicador "Unidades Vendidas":** Campo `cantidad` de la tabla `Detalles_Venta`.
- **Indicador "Monto Total de Ventas":** Campo `cantidad` multiplicado por `precio_Fact` de la tabla `Detalles_Venta`.

### c) Nivel de Granularidad
Se seleccionan los atributos específicos que conformarán cada perspectiva basándose en los datos disponibles en el OLTP.
- **Perspectiva "Clientes":** Se selecciona `Razon_Soc` (que hace referencia al nombre del cliente).
- **Perspectiva "Productos":** Se selecciona `Detalle` (de la tabla `Productos`) y `Nombre` (de la tabla `Marcas`).
- **Perspectiva "Tiempo":** Se decide agrupar la información por `Mes`, `Trimestre` y `Año`.

### d) Modelo Conceptual Ampliado
El modelo conceptual se amplía incorporando los campos seleccionados para cada perspectiva y la fórmula de cálculo de cada indicador.

```mermaid
graph LR
    %% Definición de estilos
    classDef perspectiva fill:#d3d3d3,stroke:#333,stroke-width:2px;
    classDef indicador fill:#424242,stroke:#333,stroke-width:2px,color:#fff;
    classDef relacion fill:#fff,stroke:#333,stroke-width:1px,shape:ellipse;

    %% Nodos
    C["Clientes<br/><i>Razon_Soc</i>"]:::perspectiva
    P["Productos<br/><i>Marca<br/>Detalle</i>"]:::perspectiva
    T["Tiempo<br/><i>Año<br/>Trimestre<br/>Mes</i>"]:::perspectiva
    V((Venta)):::relacion
    I1["Unidades Vendidas<br/><i>SUM(Unidades Vendidas)</i>"]:::indicador
    I2["Monto Total de Ventas<br/><i>SUM(Unidades Vendidas * Precio de Venta)</i>"]:::indicador

    %% Relaciones
    C --> V
    P --> V
    T --> V
    V --> I1
    V --> I2
```

---

## 3. Modelo Lógico del DW

En esta fase se traduce el modelo conceptual ampliado a un modelo lógico de base de datos.

### a) Tipo de Modelo Lógico
Se elige el **Esquema en Estrella** por sus características y facilidad de consulta.

### b) Tablas de Dimensiones
Se diseñan las tablas de dimensiones basándose en las perspectivas:
- **Dimensión CLIENTE:**
  - Clave principal: `idCliente`
  - Campos: `Cliente` (antes `Razon_Soc`)
- **Dimensión PRODUCTO:**
  - Clave principal: `idProducto`
  - Campos: `Marca`, `Producto` (antes `Detalle`)
- **Dimensión FECHA:**
  - Clave principal: `idFecha`
  - Campos: `Año`, `Trimestre`, `Mes`

### c) Tablas de Hechos
Se diseña la tabla de hechos basándose en el área de estudio (Ventas) y los indicadores:
- **Tabla de Hechos VENTAS:**
  - Clave principal compuesta por las claves foráneas: `idCliente`, `idProducto`, `idFecha`.
  - Campos de hechos: `Cantidad` (para Unidades Vendidas) y `MontoTotal` (para Monto Total de Ventas).

### d) Uniones
Se establecen las relaciones 1 a N entre las dimensiones y la tabla de hechos.

```mermaid
erDiagram
    VENTAS {
        int idCliente FK
        int idProducto FK
        int idFecha FK
        int Cantidad
        float MontoTotal
    }
    CLIENTE {
        int idCliente PK
        string Cliente
    }
    PRODUCTO {
        int idProducto PK
        string Marca
        string Producto
    }
    FECHA {
        int idFecha PK
        int Ano
        string Trimestre
        string Mes
    }

    CLIENTE ||--o{ VENTAS : ""
    PRODUCTO ||--o{ VENTAS : ""
    FECHA ||--o{ VENTAS : ""
```

---

## 4. Integración de Datos (ETL)

Fase dedicada a la limpieza, transformación y carga de datos desde el OLTP hacia el DW.

### a) Carga Inicial
El proceso ETL de carga inicial sigue un flujo ordenado, cargando primero las dimensiones y luego los hechos.

```mermaid
graph TD
    A([Inicio]) --> B[Establecer variables<br/>Fecha_Desde y Fecha_Hasta]
    B --> C[Carga de Dimensión CLIENTE]
    C --> D[Carga de Dimensión PRODUCTO]
    D --> E[Carga de Dimensión FECHA]
    E --> F[(Carga de Tabla de<br/>Hechos VENTAS)]
```

**Consultas SQL (Extract) destacadas:**

- **Dimensión CLIENTE:** (Se filtran clientes eliminados o inhabilitados).
  ```sql
  SELECT
      Clientes.id_Cliente AS idCliente,
      Clientes.Razon_Soc AS Cliente
  FROM Clientes
  WHERE (Clientes.Eliminado <> 1) AND (Clientes.Cta_Habilitada <> 0)
  ORDER BY Clientes.id_Cliente, Clientes.Razon_Soc
  ```

- **Dimensión PRODUCTO:** (Se realiza un JOIN con la tabla Marcas).
  ```sql
  SELECT
      Productos.id_prod AS idProducto,
      Marcas.Nombre AS Marca,
      Productos.Detalle AS Producto
  FROM Productos LEFT OUTER JOIN Marcas ON Productos.id_Marca = Marcas.id_Marca
  ORDER BY Productos.id_prod, Marcas.Nombre, Productos.Detalle
  ```

- **Tabla de Hechos VENTAS:** (Se realiza un GROUP BY para preagregar la información, utilizando las mismas claves de las dimensiones generadas).
  ```sql
  SELECT
      Facturas_Venta.id_Cliente AS idCliente,
      Detalles_Venta.id_prod AS idProducto,
      ((YEAR(Facturas_Venta.Fecha)*10000) + (MONTH(Facturas_Venta.Fecha)*100) + (DAY(Facturas_Venta.Fecha))) AS idFecha,
      SUM(Detalles_Venta.cantidad) AS Cantidad,
      SUM(Detalles_Venta.cantidad * Detalles_Venta.precio_Fact) AS MontoTotal
  FROM Facturas_Venta
  INNER JOIN Detalles_Venta ON Facturas_Venta.id_Fact = Detalles_Venta.id_fact
  WHERE (Facturas_Venta.Anulada <> 1)
  GROUP BY Facturas_Venta.id_Cliente, Detalles_Venta.id_prod, Facturas_Venta.Fecha
  ORDER BY Facturas_Venta.id_Cliente, Detalles_Venta.id_prod, idFecha, Cantidad, MontoTotal
  ```

### b) Actualización
Se definen políticas para mantener el DW sincronizado con el OLTP:
- Frecuencia: Diaria (medianoche).
- Dimensiones PRODUCTO y CLIENTE: Carga total (se truncan y recargan).
- Dimensión FECHA: Carga incremental basada en el último registro.
- Hechos VENTAS: Carga incremental filtrando facturas en el intervalo `{Fecha_Desde}` y `{Fecha_Hasta}` (añadiendo el filtro `WHERE Facturas_Venta.Fecha >= {Fecha_Desde} AND Facturas_Venta.Fecha <= {Fecha_Hasta}` en la extracción).

---

## 5. Creación de Cubos Multidimensionales

Una vez poblado el DW lógico (Esquema en Estrella), se diseña el cubo multidimensional en la herramienta de explotación (OLAP/BI).

- **Indicadores (Measures):**
  - "Unidades Vendidas" = `SUM(VENTAS.Cantidad)`
  - "Monto Total de Ventas" = `SUM(VENTAS.MontoTotal)`
- **Atributos (Levels):**
  - Clientes (`CLIENTE.Cliente`)
  - Marcas (`PRODUCTO.Marca`)
  - Productos (`PRODUCTO.Producto`)
  - Años (`FECHA.Año`)
  - Trimestres (`FECHA.Trimestre`)
  - Meses (`FECHA.Mes`)
- **Jerarquías (Hierarchies):**
  - *Jerarquía Productos:* Marca -> Producto.
  - *Jerarquía Fechas:* Año -> Trimestre -> Mes.

Con esto, el usuario final puede analizar gráficamente (por ejemplo, en barras o tablas dinámicas) métricas como el *Monto Total por Mes*, o el *Porcentaje de Ventas Anual* navegando a través de las jerarquías construidas.
