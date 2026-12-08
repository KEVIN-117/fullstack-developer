# METODOLOGÍA HEFESTO (v2.0)

## 5.1. Introducción

En esta sección se presentará la metodología HEFESTO, que permitirá la construcción de Data Warehouse de forma sencilla, ordenada e intuitiva. Su nombre fue inspirado en el dios griego de la construcción y el fuego.

HEFESTO es una metodología propia, cuya propuesta está fundamentada en una muy amplia investigación, comparación de metodologías existentes, experiencias propias en procesos de confección de almacenes de datos. Cabe destacar que HEFESTO está en continua evolución, y se han tenido en cuenta, como gran valor agregado, todos los feedbacks que han aportado quienes han utilizado esta metodología en diversos países y con diversos fines.

La idea principal, es comprender cada paso que se realizará, para no caer en el tedio de tener que seguir un método al pie de la letra sin saber exactamente qué se está haciendo, ni por qué.

La construcción e implementación de un DW puede adaptarse muy bien a cualquier ciclo de vida de desarrollo de software, con la salvedad de que para algunas fases en particular, las acciones que se han de realizar serán muy diferentes. Lo que se debe tener muy en cuenta, es no entrar en la utilización de metodologías que requieran fases extensas de reunión de requerimientos y análisis, fases de desarrollo monolítico que conlleve demasiado tiempo y fases de despliegue muy largas. Lo que se busca, es entregar una primera implementación que satisfaga una parte de las necesidades, para demostrar las ventajas del DW y motivar a los usuarios.

La metodología HEFESTO puede ser embebida en cualquier ciclo de vida que cumpla con la condición antes declarada.

## 5.2. Descripción

La metodología HEFESTO puede resumirse a través de los siguientes grandes pasos:

1. **ANÁLISIS DE REQUERIMIENTOS**
   - a) Identificar preguntas
   - b) Identificar indicadores y perspectivas
   - c) Modelo Conceptual
2. **ANÁLISIS DE LOS OLTP**
   - a) Conformar indicadores
   - b) Establecer correspondencias
   - c) Nivel de granularidad
   - d) Modelo Conceptual ampliado
3. **MODELO LÓGICO DEL DW**
   - a) Tipo de Modelo Lógico del DW
   - b) Tablas de dimensiones
   - c) Tablas de hechos
   - d) Uniones
4. **INTEGRACIÓN DE DATOS**
   - a) Carga Inicial
   - b) Actualización

Como se puede apreciar, se comienza recolectando las necesidades de información de los usuarios y se obtienen las preguntas claves del negocio. Luego, se deben identificar los indicadores resultantes de los interrogativos y sus respectivas perspectivas de análisis, mediante las cuales se construirá el modelo conceptual de datos del DW.

Después, se analizarán los OLTP para determinar cómo se construirán los indicadores, señalar las correspondencias con los datos fuentes y para seleccionar los campos de estudio de cada perspectiva. 

Una vez hecho esto, se pasará a la construcción del modelo lógico del depósito, en donde se definirá cuál será el tipo de esquema que se implementará. Seguidamente, se confeccionarán las tablas de dimensiones y las tablas de hechos, para luego efectuar sus respectivas uniones.

Por último, utilizando técnicas de limpieza y calidad de datos, procesos ETL, etc, se definirán políticas y estrategias para la Carga Inicial del DW y su respectiva actualización.

## 5.3. Características

Esta metodología cuenta con las siguientes características:
- Los objetivos y resultados esperados en cada fase se distinguen fácilmente y son sencillos de comprender.
- Se basa en los requerimientos de los usuarios, por lo cual su estructura es capaz de adaptarse con facilidad y rapidez ante los cambios en el negocio.
- Reduce la resistencia al cambio, ya que involucra a los usuarios finales en cada etapa para que tome decisiones respecto al comportamiento y funciones del DW.
- Utiliza modelos conceptuales y lógicos, los cuales son sencillos de interpretar y analizar.
- Es independiente del tipo de ciclo de vida que se emplee para contener la metodología.
- Es independiente de las herramientas que se utilicen para su implementación.
- Es independiente de las estructuras físicas que contengan el DW y de su respectiva distribución.
- Cuando se culmina con una fase, los resultados obtenidos se convierten en el punto de partida para llevar a cabo el paso siguiente.
- Se aplica tanto para Data Warehouse como para Data Mart.

## 5.4. Empresa analizada

Antes de comenzar con el primer paso, es menester describir las características principales de la empresa a la cual se le aplicará la metodología HEFESTO, así se podrá tener como base un ámbito predefinido y se comprenderá mejor cada decisión que se tome con respecto a la implementación y diseño del DW. (La descripción de la empresa se encuentra en el Apéndice de la obra original).

## 5.5. Pasos y aplicación metodológica

### 5.5.1. PASO 1) ANÁLISIS DE REQUERIMIENTOS

Lo primero que se hará será identificar los requerimientos de los usuarios a través de preguntas que expliciten los objetivos de su organización. Luego, se analizarán estas preguntas a fin de identificar cuáles serán los indicadores y perspectivas que serán tomadas en cuenta para la construcción del DW. Finalmente se confeccionará un modelo conceptual en donde se podrá visualizar el resultado obtenido en este primer paso.

**a) Identificar preguntas**
El primer paso comienza con el acopio de las necesidades de información, el cual puede llevarse a cabo a través de muy variadas y diferentes técnicas (entrevistas, cuestionarios, observaciones, etc.). El objetivo es formular preguntas complejas sobre el negocio que incluyan variables de análisis consideradas relevantes. Es importante que la información esté soportada por algún OLTP.

**b) Identificar indicadores y perspectivas**
Una vez establecidas las preguntas, se descomponen para descubrir los indicadores y las perspectivas de análisis.
- **Indicadores:** Son valores numéricos que representan lo que se desea analizar concretamente (saldos, promedios, cantidades, sumatorias, fórmulas).
- **Perspectivas:** Son los objetos mediante los cuales se quiere examinar los indicadores (clientes, productos, tiempo, etc.).

**c) Modelo Conceptual**
Se construye un modelo conceptual a partir de los indicadores y perspectivas obtenidos. A la izquierda se colocan las perspectivas seleccionadas, que serán unidas a un óvalo central que representa la relación entre ellas (proceso/área de estudio). De dicha relación, se desprenden los indicadores a la derecha del esquema.

### 5.5.2. PASO 2) ANÁLISIS DE LOS OLTP

Se analizan las fuentes OLTP para determinar cómo serán calculados los indicadores y establecer correspondencias.

**a) Conformar indicadores**
Se explicita cómo se calcularán los indicadores definiendo:
- Hecho/s que lo componen y su fórmula.
- Función de sumarización (SUM, AVG, COUNT, etc.).

**b) Establecer correspondencias**
Se examinan los OLTP disponibles para identificar las correspondencias entre el modelo conceptual y las fuentes de datos. La idea es que todos los elementos del modelo conceptual estén correspondidos en los OLTP.

**c) Nivel de granularidad**
Una vez establecidas las relaciones con los OLTP, se deben seleccionar los campos que contendrá cada perspectiva (filtrado de información). Es importante conocer en detalle qué significa cada campo en el sistema origen para elegir adecuadamente. Al seleccionar los campos de la perspectiva "Tiempo", esto determinará la granularidad del DW.

**d) Modelo Conceptual ampliado**
Se amplía el modelo conceptual gráfico, colocando bajo cada perspectiva los campos seleccionados y bajo cada indicador su respectiva fórmula de cálculo.

### 5.5.3. PASO 3) MODELO LÓGICO DEL DW

Se confeccionará el modelo lógico de la estructura del DW basándose en el modelo conceptual.

**a) Tipo de Modelo Lógico del DW**
Se selecciona el tipo de esquema (Estrella, Constelación o Copo de Nieve) que mejor se adapte a los requerimientos.

**b) Tablas de dimensiones**
Para cada perspectiva definida, se crea una tabla de dimensión. 
- Se elige un nombre que la identifique.
- Se añade una clave principal (surrogate key o natural según convenga).
- Se redefinen los nombres de los campos para que sean intuitivos para los usuarios.
- En esquemas copo de nieve, las jerarquías dentro de una dimensión se normalizan en tablas separadas (ej. País -> Provincia -> Ciudad).

**c) Tablas de hechos**
Se definen las tablas de hechos que contendrán los indicadores.
- Se asigna un nombre que represente el área de investigación.
- Se define su clave primaria como la combinación de las claves principales de las tablas de dimensión relacionadas (claves foráneas).
- Se crean los campos de hechos correspondientes a los indicadores.
- Si existen preguntas con distintos indicadores o perspectivas, pueden crearse múltiples tablas de hechos (Constelación). Si las perspectivas son las mismas, pueden unificarse.

**d) Uniones**
Se realizan las uniones correspondientes (relaciones 1 a N) entre las tablas de dimensiones y sus tablas de hechos.

### 5.5.4. PASO 4) INTEGRACIÓN DE DATOS

Una vez construido el modelo lógico, se procede a poblarlo con datos (ETL).

**a) Carga Inicial**
Se realiza la primera carga del DW utilizando técnicas de limpieza y transformación de datos.
- Se debe evitar cargar valores faltantes o anómalos.
- Primero se cargan las dimensiones (del nivel más general al detallado si hay jerarquías normalizadas) y luego la tabla de hechos.
- Es posible utilizar preagregaciones (`GROUP BY`) al cargar la tabla de hechos.
- El proceso incluye obtener datos del OLTP mediante consultas SQL específicas para cada tabla objetivo.

**b) Actualización**
Se establecen políticas y estrategias para mantener el DW actualizado (refresco de datos).
- Definir la periodicidad (ej. todos los días a medianoche).
- Establecer cargas totales para dimensiones pequeñas o cargas incrementales para tablas históricas y tablas de hechos, filtrando por rangos de fecha desde el OLTP.

## 5.6. Creación de Cubos Multidimensionales

A partir del modelo lógico planteado en el DW, se crean los cubos multidimensionales en la herramienta analítica para la consulta de los usuarios.

### 5.6.1. Creación de Indicadores
Se crean los indicadores del cubo (Measures) a partir de los hechos sumarizados (ej. `SUM(VENTAS.Cantidad)` para Unidades Vendidas).

### 5.6.2. Creación de Atributos
Se añaden atributos al cubo tomando los campos de las tablas de dimensiones (ej. el campo "Nombre" de la tabla de dimensión CLIENTE).

### 5.6.3. Creación de Jerarquías
Se crean agrupaciones jerárquicas sobre los atributos para permitir la navegación de datos (Drill-down / Roll-up).
- Jerarquías de producto: (ej. Marca -> Producto).
- Jerarquías de tiempo: (ej. Año -> Trimestre -> Mes).

### 5.6.4. Otros ejemplos
El diseño en estrella o constelación permite que múltiples cubos analíticos convivan tomando las partes de la base de datos que necesiten para diferentes tipos de análisis (ej. Cubo de Ventas por Cliente, Cubo de Porcentaje de Ventas Anual, etc.).
