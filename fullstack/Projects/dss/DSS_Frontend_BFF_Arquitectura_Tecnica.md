# Informe Técnico: Arquitectura del Frontend y BFF para el Dashboard del Sistema de Soporte a Decisiones (DSS)

**Estado:** Propuesta arquitectónica consolidada  
**Fecha:** 21 de agosto de 2026  
**Ámbito:** Frontend Web, BFF, integración con microservicios, analítica OLAP y capa predictiva ML  
**Tecnologías centrales:** Next.js, React, TypeScript, GraphQL, TanStack Query, Redux Toolkit, Apache ECharts, Tailwind CSS, shadcn/ui, Keycloak y Traefik

---

## 1. Resumen ejecutivo

El Dashboard del Sistema de Soporte a Decisiones (DSS) no debe tratarse como una aplicación CRUD convencional. Su responsabilidad principal es ofrecer una interfaz de explotación analítica para información proveniente de múltiples microservicios, con capacidades de consulta OLAP, visualización multidimensional, administración de usuarios/roles/permisos, construcción de dashboards y consumo de predicciones producidas por una plataforma de Machine Learning desarrollada en Python.

La arquitectura propuesta adopta **Next.js + React + TypeScript** como plataforma principal del frontend y organiza el sistema mediante una combinación de **arquitectura orientada a features**, **Atomic Design** y separación explícita entre estado de servidor, estado de cliente y estado de navegación. Next.js se utiliza con App Router y la frontera Server/Client Components para ubicar el procesamiento en el entorno más adecuado. La documentación oficial describe Next.js como un framework React para aplicaciones web full-stack y señala que App Router soporta las capacidades modernas de React, incluidos Server Components. [1][2]

La comunicación externa del frontend se centraliza mediante un **Backend For Frontend (BFF)**. El BFF constituye el contrato específico del dashboard y oculta la topología interna de los microservicios. **Traefik permanece como API Gateway / reverse proxy de infraestructura**: enruta tráfico, aplica middlewares y conecta los servicios. No deben confundirse ambos componentes. El navegador conoce al BFF; el BFF conoce a los microservicios; Traefik conoce la infraestructura.

Para la comunicación funcional entre frontend y BFF se propone **GraphQL** como contrato principal, complementado con **GraphQL Code Generator** para mantener tipado estático a partir del schema. El cliente de datos será **TanStack Query**, encargado del server state, caching, deduplicación, revalidación e invalidación. Redux Toolkit se reserva para client state y no para almacenar respuestas completas de los microservicios. [3][4]

Para visualización se consolida **Apache ECharts** como biblioteca principal y se elimina la necesidad de mantener Recharts simultáneamente. ECharts dispone de más de veinte tipos de gráficos, renderizado Canvas/SVG, progressive rendering, streaming y transformaciones de datasets como filtering, clustering y regression, capacidades especialmente alineadas con escenarios de analítica multidimensional. [5]

La solución se completa con **Tailwind CSS + shadcn/ui + Radix UI + Storybook** para construir un Design System basado en Atomic Design; **Keycloak** como proveedor de identidad y autorización mediante OAuth 2.0 / OpenID Connect; **React Hook Form + Zod** para formularios y validación; **next-intl** para internacionalización; y **Vitest + Testing Library + Playwright** para las diferentes capas de pruebas.

---

## 2. Contexto y objetivos arquitectónicos

El sistema se plantea como un DSS orientado a una entidad educativa y tendrá que proporcionar al usuario capacidades de consulta, análisis, comparación y toma de decisiones sobre información académica y operacional.

Los principales dominios funcionales previstos son:

- Dashboard ejecutivo.
- Analítica descriptiva.
- Exploración OLAP.
- Cubos MOLAP y ROLAP.
- Dimensiones, jerarquías, niveles y medidas.
- Operaciones slice, dice, drill-down, roll-up y pivot.
- Visualización de KPIs y series temporales.
- Administración de usuarios.
- Gestión de roles.
- Gestión de permisos.
- Reportes y exportaciones.
- Consumo de predicciones producidas por servicios ML en Python.
- Dashboards configurables.

La arquitectura debe satisfacer los siguientes objetivos:

1. **Modularidad:** cada capacidad funcional debe poder evolucionar sin convertir el frontend en un monolito de componentes interdependientes.
2. **Separación de responsabilidades:** presentación, estado, acceso a datos, orquestación y seguridad deben permanecer claramente diferenciados.
3. **Seguridad:** el frontend puede aplicar controles de experiencia de usuario, pero la autoridad real de autorización debe permanecer en backend.
4. **Abstracción de microservicios:** el navegador no debe depender directamente de la topología interna de servicios.
5. **Analítica de alto nivel:** la arquitectura debe modelar explícitamente conceptos OLAP, no solamente endpoints CRUD.
6. **Integración con ML:** el frontend debe poder consumir predicciones y trabajos asíncronos independientemente de la tecnología concreta del modelo.
7. **Tipado:** los contratos entre BFF y frontend deben estar fuertemente tipados.
8. **Trazabilidad y mantenibilidad:** los errores, peticiones y operaciones de negocio deben poder correlacionarse a través de las capas.
9. **Evolución:** la arquitectura debe permitir agregar nuevos microservicios y nuevos modelos predictivos sin rediseñar todo el frontend.
10. **Experiencia analítica:** filtros, URL reproducibles, drill-down, dashboards configurables y visualizaciones interactivas deben ser ciudadanos de primera clase.

---

## 3. Principios arquitectónicos

### 3.1. El frontend es un consumidor de capacidades, no de infraestructura

El frontend no debe conocer qué servicios existen internamente ni qué mecanismo de almacenamiento utiliza cada uno. No debería depender de rutas como `/olap-service/v1/...` ni saber si el motor analítico es MOLAP, ROLAP o una combinación de ambos.

El frontend debe conocer contratos orientados a sus casos de uso:

```text
DashboardRendimiento
OlapCube
OlapQuery
Prediction
User
Role
Permission
Report
```

La implementación interna puede cambiar mientras el contrato del BFF permanezca estable.

### 3.2. El BFF es una capa de adaptación y composición

El BFF no debe convertirse en un simple proxy HTTP. Sus responsabilidades incluyen:

- Composición de datos provenientes de distintos servicios.
- Adaptación de DTOs.
- Normalización de errores.
- Propagación del contexto de identidad.
- Aplicación de reglas de acceso del borde de aplicación.
- Orquestación de casos de uso orientados a la UI.
- Traducción de contratos internos a contratos apropiados para el dashboard.

### 3.3. Traefik y BFF tienen responsabilidades diferentes

Esta distinción es fundamental:

```text
Traefik
    = infraestructura de entrada y tráfico

BFF
    = interfaz de aplicación específica para el frontend
```

Traefik puede enrutar `/auth`, `/olap`, `/predictions` y `/analytics`; sin embargo, el navegador no debería necesitar conocer esas rutas internas.

Traefik dispone de routers y middlewares para modificar y controlar peticiones antes de reenviarlas a los servicios, incluyendo autenticación, cabeceras y redirecciones. [6]

### 3.4. El estado de servidor no es estado de interfaz

Se distinguen explícitamente:

```text
Server State
    -> TanStack Query

Client/UI State
    -> Redux Toolkit

Navigation State
    -> URL Search Params

Form State
    -> React Hook Form

Validation State
    -> Zod
```

TanStack Query está diseñado para cachear, compartir, revalidar y sincronizar server state. [3]

---

## 4. Arquitectura lógica general

```text
                                    ┌─────────────────────┐
                                    │      Keycloak       │
                                    │    OAuth2 / OIDC    │
                                    └──────────┬──────────┘
                                               │
                                      Authentication
                                      Authorization
                                               │
                                               ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                              DSS FRONTEND                                     │
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────────┐  │
│  │ PRESENTATION / DESIGN SYSTEM                                            │  │
│  │ Atomic Design + shadcn/ui + Radix UI + Tailwind + Storybook             │  │
│  └─────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                        │
│  ┌─────────────────────────────────────────────────────────────────────────┐  │
│  │ FEATURE LAYER                                                           │  │
│  │ Dashboard | OLAP | Analytics | Predictions | Users | Roles | Reports    │  │
│  └─────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                        │
│  ┌─────────────────────────────────────────────────────────────────────────┐  │
│  │ APPLICATION / STATE                                                     │  │
│  │ TanStack Query | Redux Toolkit | URL State | Forms | Permissions        │  │
│  └─────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                        │
│  ┌─────────────────────────────────────────────────────────────────────────┐  │
│  │ DATA ACCESS                                                             │  │
│  │ GraphQL | GraphQL Code Generator | Typed Client                         │  │
│  └─────────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────┬────────────────────────────────────────┘
                                       │
                               GraphQL / BFF
                                       │
                                       ▼
                              ┌─────────────────┐
                              │       BFF       │
                              │    Next.js      │
                              └────────┬────────┘
                                       │
                              Internal HTTP/gRPC/etc.
                                       │
                                       ▼
                               ┌───────────────┐
                               │    Traefik    │
                               │  API Gateway  │
                               └───────┬───────┘
                                       │
              ┌────────────────────────┼────────────────────────┐
              │                        │                        │
              ▼                        ▼                        ▼
       Auth Service             OLAP Service             ML Service
       Spring Boot              MOLAP / ROLAP            Python
       Users                    Cubes                    Inference
       Roles                    Dimensions               Predictions
       Permissions              Measures                 Jobs
              │                        │                        │
              ▼                        ▼                        ▼
          Keycloak              DW / OLAP Engine         Model Registry
```

---

## 5. Stack tecnológico consolidado

| Capa | Tecnología | Responsabilidad principal |
|---|---|---|
| Framework web | Next.js | Aplicación web, routing, rendering y server capabilities |
| UI | React | Construcción de interfaz |
| Lenguaje | TypeScript | Tipado estático extremo a extremo |
| Routing | Next.js App Router | Rutas, layouts y composición de páginas |
| Styling | Tailwind CSS | Sistema de estilos utilitario |
| Design System | shadcn/ui | Componentes reutilizables y composables |
| Primitivas accesibles | Radix UI | Comportamiento/accessibility de componentes complejos |
| Arquitectura visual | Atomic Design | Organización de componentes |
| Documentación UI | Storybook | Desarrollo y documentación aislada |
| Visualización | Apache ECharts | Gráficos analíticos e interactivos |
| API contract | GraphQL | Contrato externo del BFF |
| Code generation | GraphQL Code Generator | Tipado de operaciones GraphQL |
| Server state | TanStack Query | Cache, fetching, sincronización y mutations |
| Client state | Redux Toolkit | Estado global de UI |
| Formularios | React Hook Form | Gestión eficiente de formularios |
| Validación | Zod | Validación runtime y derivación de tipos |
| Identidad | Keycloak | OAuth2 / OIDC, identidad y roles |
| Gateway | Traefik | Routing, middleware y entrada de tráfico |
| i18n | next-intl | Internacionalización |
| Testing unitario | Vitest | Tests de lógica y componentes |
| Testing UI | Testing Library | Tests orientados al comportamiento |
| E2E | Playwright | Pruebas de flujos completos |
| ML | Python | Inference y serving de modelos predictivos |

---

## 6. Justificación de Next.js

Next.js es adecuado porque el dashboard necesita una combinación de renderizado del lado servidor, componentes interactivos, endpoints server-side y acceso a recursos protegidos.

La documentación actual define Next.js como un framework de React para aplicaciones web full-stack y señala que App Router es el router moderno que soporta nuevas capacidades de React, incluidos Server Components. [1]

Los Server Components son relevantes para el DSS porque permiten mantener en servidor determinados accesos a datos y reducir la cantidad de JavaScript enviado al cliente. Next.js utiliza Server Components por defecto en App Router y permite incorporar Client Components únicamente donde la interfaz necesita interactividad. [2]

Esto es especialmente útil para separar:

```text
Server Component
    - layout
    - carga inicial
    - user context
    - metadata
    - datos no interactivos

Client Component
    - filtros interactivos
    - gráficos ECharts
    - tablas dinámicas
    - drag & drop
    - dashboard builder
```

### Decisión

**Next.js + App Router** será la plataforma base del frontend.

### No utilizar SEO como argumento principal

El dashboard es una aplicación autenticada. Por tanto, SEO no es un requisito arquitectónico central. La justificación correcta es el modelo híbrido server/client, la integración server-side, el routing, el rendering y la capacidad de alojar el BFF dentro del mismo proyecto.

---

## 7. TypeScript como lenguaje principal

TypeScript se utiliza para disminuir errores entre UI, modelos de dominio, contratos GraphQL, filtros OLAP y respuestas de predicción.

La importancia aumenta cuando existen objetos como:

```text
Cube
Dimension
Hierarchy
Level
Member
Measure
OlapQuery
OlapResult
Prediction
RiskLevel
DashboardWidget
Permission
```

El tipado debe evitar que componentes gráficos dependan de respuestas anónimas o de `any`.

### Decisión

Los modelos compartidos del frontend deben escribirse en TypeScript y los contratos externos deben generarse a partir del schema GraphQL cuando sea posible.

---

## 8. Tailwind CSS + shadcn/ui + Radix UI

El DSS necesita consistencia visual, facilidad para crear layouts analíticos y componentes altamente composables.

### Tailwind CSS

Se utilizará como sistema de estilos para:

- layouts responsivos;
- spacing;
- typography;
- dark mode;
- estados visuales;
- composición de páginas analíticas;
- theming.

### shadcn/ui

Se utilizará como catálogo de componentes base reutilizables, sin convertir la aplicación en una caja cerrada de componentes visuales.

### Radix UI

Se utilizará como capa de primitivas accesibles para patrones como dialogs, menus, popovers, tabs, tooltips, dropdowns y otros elementos complejos.

### Decisión de no combinar Headless UI y Radix por defecto

No se recomienda mantener simultáneamente Headless UI y Radix como fuentes principales de primitivas. Ambas resuelven problemas similares y su combinación incrementaría la superficie de mantenimiento y el riesgo de inconsistencias.

---

## 9. Atomic Design y Design System

El sistema de diseño seguirá una jerarquía basada en:

```text
Atoms
   ↓
Molecules
   ↓
Organisms
   ↓
Templates
   ↓
Pages
```

Ejemplo:

```text
Atoms
    Button
    Input
    Badge
    Label
    Icon

Molecules
    FilterSelect
    SearchInput
    KPIIndicator
    DateRangePicker

Organisms
    FilterPanel
    ChartCard
    DataTable
    DashboardToolbar
    Sidebar

Templates
    DashboardLayout
    AnalyticsLayout
    AdministrationLayout
```

Atomic Design debe utilizarse para el **sistema visual y los componentes compartidos**, mientras que la arquitectura por features organiza la lógica funcional.

Esta distinción evita mezclar dos conceptos distintos:

```text
Atomic Design
    -> cómo componemos UI

Feature Architecture
    -> cómo aislamos capacidades del negocio
```

---

## 10. Apache ECharts como motor principal de visualización

Se propone eliminar Recharts del stack principal y utilizar Apache ECharts como biblioteca estándar para analítica.

La documentación oficial de ECharts indica que incluye más de veinte tipos de gráficos, permite combinar componentes, alternar entre Canvas y SVG y cuenta con progressive rendering y stream loading. También ofrece datasets con transformaciones de filtrado, clustering y regresión. [5]

Estas capacidades encajan con el DSS por tres motivos:

1. Los dashboards necesitan variedad de visualizaciones.
2. OLAP genera datos multidimensionales.
3. La analítica y las predicciones pueden requerir interacciones avanzadas.

Tipos de visualización previstos:

```text
Line
Bar
Pie
Scatter
Heatmap
Treemap
Sankey
Radar
Boxplot
Gauge
Geographic
Parallel Coordinates
Custom
```

### Adaptación entre OLAP y ECharts

No se debe acoplar directamente el resultado bruto del motor OLAP a ECharts.

Debe existir un adapter:

```text
OLAP Result
     ↓
Normalization
     ↓
Visualization Model
     ↓
ECharts Adapter
     ↓
Chart
```

Esto permite cambiar el motor OLAP sin que los componentes de gráficos conozcan la estructura interna de MOLAP o ROLAP.

---

## 11. GraphQL como contrato externo del BFF

GraphQL es apropiado como interfaz del BFF debido a que el dashboard consulta agregaciones y conjuntos de datos que no necesariamente corresponden uno a uno con recursos CRUD.

Un dashboard puede requerir simultáneamente:

```text
KPIs
Evolution
Distribution
Comparisons
Predictions
Metadata
Permissions
```

Un único caso de uso puede componerse de varios servicios.

Por ejemplo:

```graphql
query DashboardRendimiento($filters: RendimientoFilters!) {
  dashboardRendimiento(filters: $filters) {
    kpis {
      promedio
      aprobacion
      reprobacion
      desercion
    }
    evolution {
      periodo
      promedio
      aprobacion
    }
    distribution {
      categoria
      cantidad
    }
    prediction {
      riskLevel
      probability
    }
  }
}
```

El BFF puede resolver internamente este contrato mediante múltiples llamadas REST, gRPC o clientes específicos.

```text
GraphQL
   ↓
BFF Resolver / Use Case
   ├── Auth Client
   ├── OLAP Client
   ├── Analytics Client
   └── Prediction Client
```

### Importante: GraphQL no obliga a que los microservicios sean GraphQL

La razón para usar GraphQL en esta capa es presentar un contrato adecuado para la UI. Los microservicios pueden mantener REST, gRPC u otro protocolo apropiado.

---

## 12. GraphQL Code Generator

GraphQL Code Generator debe formar parte del pipeline de desarrollo.

La documentación actual del proyecto recomienda `client-preset` para aplicaciones cliente y permite generar operaciones GraphQL tipadas para clientes como React Query en combinación con `graphql-request`. [7]

El flujo recomendado es:

```text
BFF GraphQL Schema
        ↓
GraphQL Code Generator
        ↓
Generated Types / Operations
        ↓
TanStack Query
        ↓
React Components
```

Estructura propuesta:

```text
shared/api/graphql/
├── schema.graphql
├── documents/
│   ├── dashboard.graphql
│   ├── cube.graphql
│   ├── users.graphql
│   ├── roles.graphql
│   └── predictions.graphql
└── generated/
    ├── graphql.ts
    └── index.ts
```

### Beneficio

La UI deja de construir estructuras arbitrarias y empieza a consumir contratos versionables y comprobables en compilación.

---

## 13. TanStack Query como capa de Server State

TanStack Query será la solución de estado remoto.

La documentación oficial lo presenta como una librería de server state que gestiona caché, lifecycle, fetching, sharing, refetching y mutations. [3]

Para el DSS será responsable de:

```text
users
roles
permissions
cubes
dimensions
measures
OLAP results
analytics
predictions
reports
```

Además, la documentación actual incluye una guía específica sobre integración con Server Components y Next.js App Router, incluyendo patrones de SSR, hydration y streaming. [4]

### Política de cache

Los query keys deben ser determinísticos y contener los parámetros funcionalmente relevantes.

Ejemplo conceptual:

```text
[
  "olap",
  "rendimiento",
  {
    "periodo": "2026-1",
    "programa": "sistemas",
    "measure": "promedio"
  }
]
```

Esto permite que dos widgets que soliciten exactamente el mismo análisis puedan compartir resultados.

---

## 14. Redux Toolkit como Client State

Redux Toolkit se utilizará únicamente cuando exista estado global de cliente que no deba pertenecer al cache del servidor.

Ejemplos:

```text
selectedDashboard
sidebarState
activeWorkspace
selectedVisualization
temporaryDashboardBuilderState
uiPreferences
```

No se deben almacenar en Redux las entidades completas que provienen del backend si TanStack Query ya puede resolver ese estado.

### Regla arquitectónica

```text
TanStack Query  -> server state
Redux Toolkit   -> client state
```

Esta separación evita duplicar caches y evita tener que sincronizar manualmente dos fuentes de verdad.

---

## 15. Estado de navegación mediante URL

Los filtros analíticos que describen un análisis deben ser reproducibles y compartibles.

Por eso los filtros relevantes deben representarse en URL cuando sea razonable:

```text
/dashboard/rendimiento
    ?periodo=2026-1
    &programa=sistemas
    &sede=central
```

Ventajas:

- reproducibilidad;
- compartir análisis;
- bookmarks;
- navegación atrás/adelante;
- trazabilidad de contexto;
- integración natural con filtros de dashboard.

Redux no debe usarse como única fuente para este tipo de estado navegable.

---

## 16. Formularios y validación

### React Hook Form

Se utilizará para formularios de:

- usuarios;
- roles;
- permisos;
- configuración de dashboards;
- filtros complejos;
- configuración de predicciones;
- administración.

### Zod

Se utilizará para validar entradas en runtime y definir schemas explícitos.

El principio será:

```text
Form Input
    ↓
React Hook Form
    ↓
Zod Validation
    ↓
Typed DTO
    ↓
BFF
```

La validación del frontend mejora la experiencia del usuario, pero no reemplaza la validación del backend.

---

## 17. Arquitectura por features

El frontend no debe organizarse únicamente como:

```text
components/
hooks/
services/
pages/
utils/
```

porque este patrón hace que todos los módulos dependan de directorios globales y facilita el crecimiento de un frontend difícil de mantener.

Se propone:

```text
src/
├── app/
│   ├── (auth)/
│   ├── (dashboard)/
│   ├── administration/
│   ├── analytics/
│   ├── olap/
│   └── predictions/
│
├── features/
│   ├── authentication/
│   ├── authorization/
│   ├── dashboard/
│   ├── olap/
│   ├── analytics/
│   ├── predictions/
│   ├── users/
│   ├── roles/
│   ├── permissions/
│   └── reports/
│
├── shared/
│   ├── ui/
│   ├── charts/
│   ├── api/
│   ├── hooks/
│   ├── lib/
│   ├── utils/
│   └── types/
│
├── store/
│   ├── slices/
│   └── store.ts
│
└── styles/
```

Cada feature encapsula su propio comportamiento funcional.

Ejemplo:

```text
features/olap/
├── components/
│   ├── CubeSelector.tsx
│   ├── DimensionSelector.tsx
│   ├── MeasureSelector.tsx
│   ├── FilterPanel.tsx
│   ├── PivotTable.tsx
│   └── DrilldownControls.tsx
├── hooks/
│   ├── useCube.ts
│   ├── useDimensions.ts
│   └── useOlapQuery.ts
├── services/
│   └── olap.service.ts
├── types/
│   └── olap.types.ts
└── utils/
    └── transformOlapResult.ts
```

---

## 18. Modelado funcional de OLAP en frontend

OLAP no debe exponerse como un CRUD con filtros simples. El frontend debe entender el concepto de cubo y sus elementos.

Modelo conceptual:

```text
Cube
├── Measures
├── Dimensions
│   ├── Hierarchies
│   │   ├── Levels
│   │   └── Members
│   └── Attributes
├── Filters
├── Rows
├── Columns
└── Aggregations
```

Operaciones soportadas:

```text
Slice
Dice
Drill-down
Roll-up
Pivot
Filter
Sort
Aggregate
```

La interfaz de exploración OLAP puede componerse de:

```text
CubeSelector
DimensionSelector
MeasureSelector
HierarchySelector
FilterPanel
PivotBuilder
ResultTable
ChartView
DrilldownControls
```

Esto permite evolucionar desde dashboards preconstruidos hacia una herramienta de exploración analítica.

---

## 19. Dashboard Engine y configuración de widgets

Para evitar que todos los dashboards estén codificados de forma estática, se propone un motor de configuración.

En lugar de:

```tsx
<BarChart />
<LineChart />
<PieChart />
```

se puede persistir una definición:

```json
{
  "widget": "bar",
  "title": "Aprobación por periodo",
  "cube": "rendimiento_academico",
  "dimensions": ["periodo"],
  "measures": ["aprobacion"],
  "filters": {
    "programa": "sistemas"
  }
}
```

La ejecución sería:

```text
Dashboard
    ↓
Widget Configuration
    ↓
OLAP Query
    ↓
Normalized Result
    ↓
Visualization Adapter
    ↓
ECharts
```

Esta capacidad permite posteriormente construir un **Dashboard Builder** para usuarios autorizados.

---

## 20. Contrato arquitectónico del BFF

### 20.1. Definición

El BFF será una capa de aplicación específica para el DSS que se ejecutará junto con Next.js y expondrá al frontend un contrato estable y orientado a los casos de uso del dashboard.

El BFF no será un segundo API Gateway.

```text
Traefik
    -> gateway de infraestructura

BFF
    -> gateway de aplicación para el frontend
```

### 20.2. Responsabilidades

El BFF tendrá las siguientes responsabilidades:

- Exponer el contrato GraphQL del frontend.
- Resolver casos de uso orientados a pantallas.
- Componer datos de varios microservicios.
- Adaptar DTOs internos.
- Normalizar errores.
- Propagar el contexto de autenticación.
- Aplicar validaciones de entrada del borde.
- Aplicar autorización de endpoint/caso de uso cuando corresponda.
- Correlacionar peticiones mediante IDs de tracing.
- Controlar timeouts y errores de upstream.
- Evitar que la topología de microservicios sea responsabilidad del navegador.

### 20.3. Estructura interna

```text
bff/
├── presentation/
│   └── graphql/
├── application/
│   ├── get-dashboard.ts
│   ├── execute-olap-query.ts
│   ├── get-prediction.ts
│   ├── list-users.ts
│   └── manage-role.ts
├── infrastructure/
│   ├── auth/
│   │   └── auth-client.ts
│   ├── olap/
│   │   └── olap-client.ts
│   ├── prediction/
│   │   └── prediction-client.ts
│   └── analytics/
│       └── analytics-client.ts
├── dto/
└── mappers/
```

### 20.4. Regla de Route Handlers

Los Route Handlers no deben contener la lógica de negocio completa.

El flujo correcto es:

```text
GraphQL Resolver / Route Handler
            ↓
Application Use Case
            ↓
Service Client
            ↓
Microservice
```

En otras palabras, la capa HTTP es un adaptador; no es el lugar donde debe concentrarse toda la orquestación.

---

## 21. Local vs remoto: aclaración arquitectónica

La idea de tener una estrategia local y otra remota es correcta, pero debe modelarse como **configuración de transporte**, no como dos BFF distintos.

### Desarrollo

```text
Browser
   │
   ▼
localhost:3000
   │
   └── /api/graphql
          │
          ▼
       Next.js BFF
          │
          ▼
   Docker network / localhost
          │
          ├── auth-service
          ├── olap-service
          ├── analytics-service
          └── prediction-service
```

### Producción

```text
Browser
   │
   │ HTTPS
   ▼
Traefik
   │
   ▼
Next.js
   │
   ▼
BFF
   │
   ▼
Traefik / internal network
   │
   ├── auth-service
   ├── olap-service
   ├── analytics-service
   └── prediction-service
```

### Configuración

Variables conceptuales:

```text
BFF_INTERNAL_BASE_URL
AUTH_SERVICE_URL
OLAP_SERVICE_URL
ANALYTICS_SERVICE_URL
PREDICTION_SERVICE_URL
GRAPHQL_INTERNAL_URL
```

El código funcional no debería cambiar entre entornos; cambia la configuración de infraestructura.

---

## 22. Una sola interfaz para el navegador

Debe evitarse este diseño:

```text
Browser
 ├── Next.js BFF
 └── API Gateway / microservices directos
```

Porque introduce dos caminos de acceso y rompe el objetivo de encapsulamiento.

El patrón objetivo es:

```text
Browser
    ↓
Next.js / BFF
    ↓
Traefik / internal routing
    ↓
Microservices
```

### Regla

> El navegador conoce al BFF. El BFF conoce a los microservicios. Traefik conoce la infraestructura.

Esta regla debe quedar documentada como una decisión arquitectónica.

---

## 23. Server Components y acceso al BFF

Existe una distinción importante dentro de Next.js.

### Desde el navegador

Los Client Components deben comunicarse con el BFF a través de la interfaz HTTP/GraphQL expuesta por Next.js:

```text
Client Component
      ↓
TanStack Query
      ↓
/api/graphql
      ↓
BFF
```

### Desde Server Components

Cuando un Server Component ya se encuentra dentro del servidor Next.js, no es recomendable introducir innecesariamente un salto HTTP de servidor hacia el mismo Next.js.

En esos casos, cuando el diseño lo permita, se debe reutilizar directamente la capa de aplicación del BFF:

```text
Server Component
      ↓
Application Use Case
      ↓
Service Client
      ↓
Microservice
```

Esto mantiene la misma lógica y evita el patrón:

```text
Next.js Server
      ↓
HTTP
      ↓
Next.js /api
      ↓
HTTP
      ↓
Microservice
```

La interfaz `/api` continúa existiendo para consumidores del navegador; la capa de aplicación no debe obligarse a pasar por HTTP cuando está en el mismo proceso.

---

## 24. Traefik como API Gateway e infraestructura

Traefik deberá actuar como punto de entrada de infraestructura.

Responsabilidades:

```text
TLS / HTTPS
Routing
Load balancing
Middleware
Headers
Redirects
Access policies donde corresponda
Observabilidad del tráfico
```

Ejemplo:

```text
api.example.com
       │
       ▼
    Traefik
       │
       ├── /auth/**        → auth-service
       ├── /olap/**        → olap-service
       ├── /predictions/** → prediction-service
       └── /analytics/**   → analytics-service
```

Sin embargo, estas rutas no tienen por qué ser parte del contrato público del navegador. El BFF puede utilizarlas internamente.

La documentación de Traefik describe sus middlewares como piezas que modifican o controlan requests antes de enviarlos a los servicios y permite encadenarlos. [6]

---

## 25. Autenticación y autorización

Keycloak será el proveedor central de identidad utilizando OAuth 2.0 / OpenID Connect.

Keycloak documenta soporte de OpenID Connect y endpoints para autorización, tokens, UserInfo, claves públicas e introspección. [8][9]

Flujo conceptual:

```text
Browser
    │
    │ OIDC
    ▼
Keycloak
    │
    │ Identity / Tokens
    ▼
Next.js
    │
    ▼
BFF
    │
    │ propagated access context
    ▼
Microservice
```

### Frontend

El frontend utiliza permisos para controlar la experiencia de usuario.

Ejemplo:

```text
Permission
├── dashboard.view
├── analytics.view
├── olap.view
├── olap.export
├── prediction.view
├── users.read
├── users.write
├── roles.manage
└── permissions.manage
```

Componente conceptual:

```tsx
<Can permission="olap.export">
  <ExportButton />
</Can>
```

Pero esto es control de UX, no seguridad.

### Regla de seguridad

La autorización real siempre debe verificarse en backend:

```text
BFF
  ↓
Microservice
```

Nunca debe asumirse que ocultar un botón es equivalente a proteger la operación.

---

## 26. Capa de Machine Learning

La capa predictiva se desarrollará en Python y permanecerá desacoplada del frontend.

El frontend no debe depender de si el servicio utiliza:

```text
scikit-learn
XGBoost
LightGBM
PyTorch
TensorFlow
FastAPI
Otro serving framework
```

El contrato deberá representar el resultado de la predicción:

```graphql
type Prediction {
  entityId: ID!
  probability: Float!
  riskLevel: RiskLevel!
  confidence: Float
  modelVersion: String!
  generatedAt: DateTime!
}
```

### Predicciones sincrónicas

Para predicciones rápidas:

```text
UI
 ↓
BFF
 ↓
Prediction Service
 ↓
Prediction
```

### Predicciones asíncronas

Para inferencias masivas o pesadas:

```text
REQUEST
   ↓
Prediction Job
   ↓
PROCESSING
   ↓
COMPLETED / FAILED
   ↓
RESULT
```

La UI puede consultar el estado mediante polling o utilizar SSE/WebSocket si la infraestructura lo requiere.

---

## 27. Contratos de errores

El BFF debe normalizar errores procedentes de los microservicios.

En lugar de exponer estructuras heterogéneas:

```text
Spring error
FastAPI error
OLAP error
Gateway error
```

el frontend debe recibir un formato homogéneo.

Ejemplo conceptual:

```json
{
  "code": "OLAP_QUERY_INVALID",
  "message": "The selected measure is not valid for this cube.",
  "details": {},
  "traceId": "01J..."
}
```

Esto permite que la UI tenga una estrategia consistente de:

- mensajes al usuario;
- errores de validación;
- errores transitorios;
- errores de autorización;
- errores de upstream;
- correlación con logs.

---

## 28. Timeouts, resiliencia y composición

Como el BFF puede llamar múltiples servicios para construir una respuesta, se deben definir timeouts y estrategias de degradación.

Ejemplo:

```text
Dashboard
   ├── KPI Service     500 ms
   ├── OLAP             2 s
   └── Prediction       3 s
```

No debe permitirse que una dependencia lenta bloquee indefinidamente la respuesta.

Para casos donde la predicción no sea indispensable para mostrar el dashboard, el contrato podría diferenciar:

```text
Core Dashboard
Prediction Panel
```

permitiendo que el dashboard siga siendo útil aunque el servicio ML esté temporalmente degradado.

---

## 29. Observabilidad del BFF

Cada request debería disponer de un identificador de correlación.

```text
Browser
  │
  │ traceId / correlationId
  ▼
BFF
  │
  ├── Auth Service
  ├── OLAP Service
  └── Prediction Service
```

El trace debe poder seguir la misma operación en los diferentes servicios.

Se recomienda que el BFF registre como mínimo:

```text
requestId
traceId
userId / subject cuando sea seguro y apropiado
route / operation
timestamp
duration
upstream service
upstream status
result status
```

Nunca deben registrarse tokens, passwords u otros secretos.

---

## 30. Organización final del proyecto

Una estructura de referencia completa sería:

```text
src/
├── app/
│   ├── (auth)/
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── analytics/
│   │   ├── olap/
│   │   └── predictions/
│   ├── administration/
│   │   ├── users/
│   │   ├── roles/
│   │   └── permissions/
│   └── api/
│       └── graphql/
│
├── bff/
│   ├── presentation/
│   │   └── graphql/
│   ├── application/
│   │   ├── dashboard/
│   │   ├── olap/
│   │   ├── predictions/
│   │   ├── users/
│   │   └── roles/
│   ├── infrastructure/
│   │   ├── auth/
│   │   ├── olap/
│   │   ├── analytics/
│   │   └── prediction/
│   ├── dto/
│   └── mappers/
│
├── features/
│   ├── authentication/
│   ├── authorization/
│   ├── dashboard/
│   ├── olap/
│   ├── analytics/
│   ├── predictions/
│   ├── users/
│   ├── roles/
│   ├── permissions/
│   └── reports/
│
├── shared/
│   ├── ui/
│   │   ├── atoms/
│   │   ├── molecules/
│   │   ├── organisms/
│   │   └── templates/
│   ├── charts/
│   ├── api/
│   │   ├── graphql/
│   │   │   ├── documents/
│   │   │   └── generated/
│   │   └── client/
│   ├── hooks/
│   ├── lib/
│   ├── utils/
│   └── types/
│
├── store/
│   ├── slices/
│   └── store.ts
│
└── styles/
```

---

## 31. Flujo completo de una consulta OLAP

```text
Usuario
  │
  │ selecciona filtros
  ▼
OLAP Explorer
  │
  ▼
URL State / local UI state
  │
  ▼
TanStack Query
  │
  │ GraphQL
  ▼
Next.js BFF
  │
  ▼
executeOlapQuery()
  │
  ▼
OLAP Client
  │
  ▼
Traefik
  │
  ▼
OLAP Service
  │
  ├── MOLAP
  └── ROLAP
  │
  ▼
Normalized Result
  │
  ▼
BFF DTO
  │
  ▼
TanStack Query Cache
  │
  ▼
OLAP Result Model
  │
  ├── Table Adapter
  └── Chart Adapter
          │
          ▼
       ECharts
```

---

## 32. Flujo completo de una predicción

```text
Usuario
  │
  ▼
Prediction Feature
  │
  ▼
TanStack Query / Mutation
  │
  ▼
GraphQL
  │
  ▼
BFF
  │
  ▼
Prediction Client
  │
  ▼
Traefik
  │
  ▼
Python ML Service
  │
  ▼
Inference
  │
  ▼
Prediction DTO
  │
  ▼
BFF
  │
  ▼
TanStack Query
  │
  ▼
Risk / Prediction Components
```

---

## 33. Flujo de una operación administrativa

Ejemplo: asignar un rol.

```text
UI
  ↓
React Hook Form
  ↓
Zod
  ↓
GraphQL Mutation
  ↓
BFF
  ↓
Authorization Check
  ↓
Auth Service
  ↓
Keycloak / local authorization data
  ↓
Response
  ↓
TanStack Query invalidation
  ↓
UI refresh
```

La mutación debe invalidar únicamente los query keys afectados, evitando refrescar todo el estado de la aplicación.

---

## 34. Consideraciones de seguridad

### 34.1. No exponer microservicios innecesariamente

El diseño preferido es:

```text
Internet
   ↓
Traefik
   ↓
Next.js
   ↓
BFF
   ↓
Internal services
```

No:

```text
Internet
   ├── auth-service
   ├── olap-service
   ├── prediction-service
   └── next.js
```

salvo que un servicio concreto tenga una razón explícita y documentada para ser público.

### 34.2. Nunca confiar en el frontend como autoridad

Todo permiso crítico debe verificarse en BFF y/o microservicio.

### 34.3. Evitar filtrado inseguro

Los filtros OLAP enviados desde el frontend deben ser validados contra el metadata/schema permitido por el servicio. Nunca debe permitirse que el cliente construya arbitrariamente expresiones que puedan transformarse en consultas peligrosas.

### 34.4. Protección de secretos

Las variables como:

```text
AUTH_SERVICE_URL
OLAP_SERVICE_URL
PREDICTION_SERVICE_URL
CLIENT_SECRET
INTERNAL_TOKEN
```

son server-only cuando corresponda y nunca deben enviarse al bundle del navegador.

---

## 35. Rendimiento

La arquitectura favorece el rendimiento mediante varias estrategias:

### 35.1. Server Components

Se mantiene en servidor todo lo que no requiere interactividad. [2]

### 35.2. Caching con TanStack Query

Se reutilizan resultados y se evita repetir llamadas idénticas. [3]

### 35.3. Query Keys por contexto

Los filtros forman parte del cache key.

### 35.4. Lazy loading de visualizaciones

ECharts y widgets complejos pueden cargarse solamente cuando sean necesarios.

### 35.5. Paginación y agregación en backend

El frontend no debe solicitar conjuntos masivos de registros solamente para calcular una métrica que el backend puede devolver agregada.

### 35.6. BFF como agregador

El BFF puede transformar varias peticiones en una respuesta optimizada para la pantalla.

---

## 36. Observación importante sobre OLAP y grandes volúmenes

La capacidad de renderizar muchos puntos en ECharts no significa que el frontend deba descargar indiscriminadamente todos los datos de un cubo.

La responsabilidad de agregación debe permanecer principalmente en el motor analítico.

Patrón recomendado:

```text
Warehouse / OLAP Engine
      ↓
Aggregation
      ↓
OLAP Service
      ↓
BFF
      ↓
Frontend
```

El navegador debe recibir la representación necesaria para la visualización, no el almacén de datos completo.

---

## 37. Testing

### Unit tests

**Vitest** para:

- mappers;
- transformaciones OLAP;
- query builders;
- reducers;
- funciones de autorización de UX;
- utilidades.

### Component tests

**Testing Library** para comprobar comportamiento de componentes.

### End-to-end

**Playwright** para escenarios como:

```text
Login
→ Dashboard
→ Filter
→ OLAP Query
→ Drill-down
→ Export
→ Prediction
→ Administration
```

### Storybook

Storybook se utilizará para desarrollar y documentar el Design System en aislamiento.

---

## 38. Internacionalización

Se propone `next-intl` como solución de internacionalización porque el proyecto puede requerir soporte multilingüe.

El sistema debe evitar textos de interfaz hardcodeados:

```tsx
<Button>Exportar</Button>
```

y utilizar claves de traducción:

```text
common.export
analytics.average
olap.drillDown
predictions.riskLevel
```

---

## 39. Decisiones explícitas y alternativas descartadas

### Apollo Client

No se incluye como cliente de datos principal porque introduciría una segunda capa importante de caching y sincronización cuando TanStack Query ya cubre el server state requerido.

Apollo sigue siendo tecnológicamente válido, pero no ofrece una ventaja suficiente que justifique mantener dos sistemas de estado/cache para este proyecto.

### Recharts

No se incluye en el stack principal porque ECharts cubre mejor la necesidad de visualizaciones analíticas avanzadas y reduce la cantidad de librerías de visualización simultáneas.

### Headless UI

No se incluye como segunda biblioteca de primitivas principal. Se prefiere Radix UI como base única junto con shadcn/ui.

### Acceso directo Browser → microservicio

Se descarta como patrón general porque expone topología y multiplica responsabilidades de autenticación, autorización y manejo de errores en el cliente.

### BFF como simple proxy

Se descarta. Un BFF útil para el DSS debe aportar composición, adaptación de contratos y orquestación.

### Redux como cache de backend

Se descarta. El cache de server state debe quedar en TanStack Query.

---

## 40. Contrato de responsabilidades por componente

| Componente | Debe hacer | No debe hacer |
|---|---|---|
| Next.js | Routing, rendering, server/client boundary, BFF host | Lógica de negocio distribuida en componentes |
| React | UI e interacción | Acceso directo a microservicios |
| TanStack Query | Server state | Ser store global de UI |
| Redux Toolkit | Client/UI state | Cache completo de APIs |
| GraphQL | Contrato externo del BFF | Definir infraestructura de microservicios |
| BFF | Componer, adaptar y orquestar | Convertirse en base de datos central |
| Traefik | Routing, gateway y middleware | Implementar lógica de negocio |
| Auth Service | Identidad, roles/permisos según su dominio | Renderizar UI |
| OLAP Service | Cubos, consultas y agregaciones | Decidir presentación gráfica |
| ML Service | Inferencia y modelos | Conocer componentes React |
| ECharts | Visualizar | Consultar microservicios |
| Keycloak | Identidad/autorización IAM | Administrar el estado visual del dashboard |
| Storybook | Documentar UI | Reemplazar pruebas E2E |

---

## 41. Contrato de despliegue por entorno

### Desarrollo local

```text
Developer Machine
│
├── Browser
├── Next.js
├── Traefik
├── Keycloak
├── Auth Service
├── OLAP Service
└── Prediction Service
```

La red Docker puede permitir que Next.js alcance los servicios por nombre DNS interno.

### Staging / UAT

```text
DNS
 ↓
Traefik
 ↓
Next.js
 ↓
Internal API
 ├── Auth
 ├── OLAP
 ├── Analytics
 └── Prediction
```

### Producción

La topología debe mantener el mismo contrato lógico y cambiar únicamente los parámetros de infraestructura.

---

## 42. Variables de entorno conceptuales

```env
NEXT_PUBLIC_APP_NAME=DSS
NEXT_PUBLIC_APP_ENV=...

KEYCLOAK_ISSUER=...
KEYCLOAK_CLIENT_ID=...
KEYCLOAK_CLIENT_SECRET=...

BFF_INTERNAL_BASE_URL=...
AUTH_SERVICE_URL=...
OLAP_SERVICE_URL=...
ANALYTICS_SERVICE_URL=...
PREDICTION_SERVICE_URL=...

GRAPHQL_SCHEMA_URL=...
```

Las variables con secretos deben mantenerse exclusivamente server-side.

---

## 43. Decisión arquitectónica final

La arquitectura final queda definida de la siguiente manera:

```text
                           ┌──────────────────┐
                           │    Keycloak      │
                           │ OAuth2 / OIDC    │
                           └────────┬─────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                              NEXT.JS                                    │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ Design System                                                     │  │
│  │ Atomic Design + shadcn/ui + Radix + Tailwind + Storybook         │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                    │                                    │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ Features                                                          │  │
│  │ Dashboard | OLAP | Analytics | Predictions | Admin              │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                    │                                    │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ State                                                             │  │
│  │ TanStack Query | Redux Toolkit | URL State | RHF | Zod           │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                    │                                    │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ API / BFF                                                         │  │
│  │ GraphQL | Code Generator | Application Use Cases | Clients       │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
                            ┌──────────┐
                            │ Traefik  │
                            │ Gateway  │
                            └────┬─────┘
                                 │
             ┌───────────────────┼────────────────────┐
             ▼                   ▼                    ▼
       Auth Service         OLAP Service         ML Service
       Spring Boot          MOLAP / ROLAP         Python
             │                   │                    │
             ▼                   ▼                    ▼
         Keycloak          DW / OLAP Engine      Models / Registry
```

### Regla maestra

```text
Browser
   ↓
BFF
   ↓
Microservices
```

Mientras que:

```text
Traefik
   = infraestructura de entrada y routing

BFF
   = contrato de aplicación para el frontend
```

---

## 44. Conclusiones

La solución no debe plantearse como un conjunto de librerías independientes. Las tecnologías fueron seleccionadas para cubrir responsabilidades diferentes y complementarias.

**Next.js** proporciona el runtime web y la frontera server/client. **TypeScript** proporciona contratos tipados. **Tailwind, shadcn/ui, Radix y Atomic Design** establecen una capa de diseño reusable. **ECharts** cubre la visualización analítica. **GraphQL + Code Generator** establece un contrato específico para el frontend. **TanStack Query** gestiona server state. **Redux Toolkit** gestiona client state. La URL representa el estado de navegación. **React Hook Form + Zod** cubren formularios. **Keycloak** centraliza identidad. **Traefik** resuelve gateway y routing. **Next.js BFF** conecta todas estas piezas con los microservicios y permite adaptar sus contratos.

La decisión arquitectónica de mayor impacto es separar claramente **BFF** y **API Gateway**. Traefik no debe convertirse en el contrato de negocio del frontend y Next.js BFF no debe duplicar las responsabilidades de Traefik. La combinación de ambas capas produce un sistema con mejor encapsulamiento:

```text
Internet
   ↓
Traefik
   ↓
Next.js / BFF
   ↓
Microservices
```

La estrategia de comunicación local/remota también queda validada, con una precisión: no se deben construir dos BFF diferentes. Se mantiene una única capa BFF y se cambia la configuración de sus transportes y URLs según el entorno.

Finalmente, la arquitectura está preparada para crecer desde dashboards predefinidos hacia una plataforma de analítica más avanzada, incorporando un OLAP Explorer, Dashboard Builder, reportes, predicciones y nuevas capacidades analíticas sin obligar al frontend a conocer la implementación interna de los servicios.

---

## 45. Referencias técnicas

[1] Next.js Documentation. *Next.js Docs*.  
https://nextjs.org/docs

[2] Next.js Documentation. *Server and Client Components*.  
https://nextjs.org/learn/react-foundations/server-and-client-components

[3] TanStack Query Documentation. *TanStack Query*.  
https://tanstack.com/query/latest

[4] TanStack Query Documentation. *Advanced Server Rendering / Next.js App Router*.  
https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr

[5] Apache ECharts. *Apache ECharts*.  
https://echarts.apache.org/en/

[6] Traefik Documentation. *HTTP Middleware Overview*.  
https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/overview/

[7] The Guild. *GraphQL Code Generator Client Preset*.  
https://the-guild.dev/graphql/codegen/plugins/presets/preset-client

[8] Keycloak Documentation. *Securing applications and services with OpenID Connect*.  
https://www.keycloak.org/securing-apps/oidc-layers

[9] Keycloak Documentation. *Planning for securing applications and services*.  
https://www.keycloak.org/securing-apps/overview

---

## 46. Resumen ejecutivo de decisiones

```text
FRAMEWORK
Next.js + React + TypeScript

DESIGN SYSTEM
Tailwind CSS + shadcn/ui + Radix UI + Atomic Design + Storybook

VISUALIZATION
Apache ECharts

DATA
GraphQL + GraphQL Code Generator + TanStack Query

CLIENT STATE
Redux Toolkit

NAVIGATION STATE
URL Search Params

FORMS
React Hook Form + Zod

IAM
Keycloak + OAuth2 / OIDC

GATEWAY
Traefik

BFF
Next.js BFF con Application Use Cases + Service Clients + DTO Mappers

OLAP
MOLAP / ROLAP + Slice / Dice / Drill-down / Roll-up / Pivot

ML
Python Prediction Service

TESTING
Vitest + Testing Library + Playwright

I18N
next-intl
```

**Decisión final:** el frontend se construirá como una aplicación Next.js modular, orientada a features y analítica, con un BFF integrado que ofrezca un contrato GraphQL específico para la experiencia DSS, mientras Traefik se mantiene como gateway de infraestructura y los microservicios permanecen desacoplados del navegador.
