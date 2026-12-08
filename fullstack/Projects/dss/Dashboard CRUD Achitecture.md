Next.js sigue siendo una muy buena base: App Router, Server Components, streaming, caching y separación entre Server/Client Components encajan bien con un dashboard interno de este tipo. ([nextjs.org](https://nextjs.org/docs?utm_source=chatgpt.com "Next.js Docs | Next.js"))

La arquitectura final que propondría es esta:

```text
                         ┌───────────────────────────────┐
                         │          Keycloak             │
                         │        OAuth2 / OIDC          │
                         └───────────────┬───────────────┘
                                         │
                                         │ JWT / Session
                                         ▼
┌──────────────────────────────────────────────────────────────────────┐
│                         NEXT.JS DSS FRONTEND                         │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                    Presentation Layer                        │    │ 
│  │                                                              │    │
│  │  Atomic Design                                               │    │
│  │  Atoms → Molecules → Organisms → Templates → Pages           │    │
│  │                                                              │    │
│  │  shadcn/ui + Tailwind CSS                                    │    │
│  │  Dark/Light Theme                                            │    │
│  │  Accessibility                                               │    │
│  └──────────────────────────────────────────────────────────────┘    │
│                              │                                       │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                    Feature Layer                             │    │
│  │                                                              │    │
│  │  Dashboard │ OLAP │ Analytics │ Predictions │ Users          │    │
│  │  Roles │ Permissions │ Reports │ Administration              │    │
│  └──────────────────────────────────────────────────────────────┘    │
│                              │                                       │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                    Application Layer                         │    │
│  │                                                              │    │
│  │  Query Hooks          State         Permissions              │    │
│  │  Filters              URL State      Auth Context            │    │
│  │  Dashboard Builder    Command/Query  Feature Flags           │    │
│  └──────────────────────────────────────────────────────────────┘    │
│                              │                                       │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                    Data Access Layer                         │    │
│  │                                                              │    │
│  │                 BFF / API Gateway                            │    │
│  │                                                              │    │
│  │  GraphQL Client / Typed Fetch                                │    │
│  │  GraphQL Code Generator                                      │    │
│  │  TanStack Query                                              │    │
│  └──────────────────────────────────────────────────────────────┘    │
└───────────────────────────────┬──────────────────────────────────────┘
                                │
                                ▼
                     ┌──────────────────────┐
                     │         BFF          │
                     │ Backend For Frontend │
                     └──────────┬───────────┘
                                │
          ┌─────────────────────┼─────────────────────┐
          ▼                     ▼                     ▼
 ┌────────────────┐    ┌─────────────────┐    ┌──────────────────┐
 │ Auth Service   │    │   OLAP Service  │    │ Prediction       │
 │                │    │                 │    │ Service          │
 │ Users          │    │ MOLAP           │    │                  │
 │ Roles          │    │ ROLAP           │    │ Python / ML      │
 │ Permissions    │    │ Cubes           │    │ Inference        │
 └────────────────┘    │ Dimensions      │    │ Models           │
                       │ Facts           │    └──────────────────┘
                       └─────────────────┘
                                │
                       ┌────────┴────────┐
                       ▼                 ▼
                 Data Warehouse     OLAP Engine
```

### 1. Stack base

Yo consolidaría la base en:

| Área                   | Tecnología                                |
| ---------------------- | ----------------------------------------- |
| Framework              | **Next.js + React + TypeScript**          |
| Routing                | **Next.js App Router**                    |
| Styling                | **Tailwind CSS**                          |
| Design System          | **shadcn/ui**                             |
| Component architecture | **Atomic Design**                         |
| Charts                 | **Apache ECharts**                        |
| Server-state           | **TanStack Query**                        |
| Client-state           | **Redux Toolkit**                         |
| Forms                  | **React Hook Form**                       |
| Validation             | **Zod**                                   |
| API                    | **BFF**                                   |
| API protocol           | **GraphQL** como interfaz principal       |
| GraphQL typing         | **GraphQL Code Generator**                |
| Authorization UI       | **RBAC/ABAC basado en claims/permisos**   |
| Auth                   | **Keycloak / OIDC**                       |
| i18n                   | **next-intl**                             |
| Testing                | **Vitest + Testing Library + Playwright** |
| Documentation          | **Storybook**                             |
| Visualization          | **Apache ECharts**                        |

Hay una decisión importante aquí: eliminaría **Recharts** del stack principal.

ECharts está mucho más alineado con el problema que estás resolviendo. Soporta múltiples tipos de gráficos, rendering Canvas/SVG, progressive rendering, streaming y transformaciones como filtering, clustering, regression y aggregation. Eso resulta especialmente interesante para visualizaciones multidimensionales y grandes volúmenes de datos. ([echarts.apache.org](https://echarts.apache.org/en/?utm_source=chatgpt.com "Apache ECharts"))

Por ejemplo, para tu DSS:

```text
ECharts
 ├── Line
 ├── Bar
 ├── Pie
 ├── Scatter
 ├── Heatmap
 ├── Treemap
 ├── Sankey
 ├── Radar
 ├── Boxplot
 ├── Gauge
 ├── Geographic
 ├── Parallel Coordinates
 └── Custom Charts
```

Esto es mucho más conveniente para OLAP que mantener dos librerías de visualización simultáneamente.

---
### 2. Una de las decisiones más importantes: Apollo vs TanStack Query

No recomiendo:

```text
Apollo Client
        +
TanStack Query
```

para manejar el mismo conjunto de datos.

Los dos pueden convertirse en dos mecanismos de cache, fetching, loading, invalidation y sincronización. Para un proyecto grande eso aumenta innecesariamente la complejidad.

En tu caso escogería:

```text
GraphQL
   ↓
GraphQL Code Generator
   ↓
TanStack Query
   ↓
React
```

GraphQL Code Generator actualmente permite generar operaciones y tipos TypeScript a partir del schema y de tus queries/mutations/fragments; además, su documentación recomienda el `client-preset` para aplicaciones cliente. ([The Guild](https://the-guild.dev/graphql/codegen/plugins/typescript/typescript-operations?utm_source=chatgpt.com "TypeScript Operations (GraphQL-Codegen)"))

El resultado sería algo como:

```text
src/
└── shared/
    └── api/
        ├── graphql/
        │   ├── schema.graphql
        │   ├── documents/
        │   │   ├── dashboard.graphql
        │   │   ├── cube.graphql
        │   │   ├── users.graphql
        │   │   └── predictions.graphql
        │   │
        │   └── generated/
        │       ├── types.ts
        │       ├── graphql.ts
        │       └── index.ts
        │
        └── client/
            └── graphql-fetcher.ts
```

Entonces un feature puede terminar simplemente haciendo:

```text
useQuery(...)
```

sobre operaciones GraphQL tipadas.

TanStack Query además tiene soporte específico para SSR, hydration, streaming y App Router, por lo que encaja bien con Next.js moderno. ([TanStack](https://tanstack.com/query/latest/docs/framework/react/examples/nextjs-app-prefetching?utm_source=chatgpt.com "React TanStack Query Nextjs App Prefetching Example | TanStack Query Docs"))

Apollo únicamente tendría sentido si quieres explícitamente aprovechar el ecosistema de Apollo como cliente GraphQL, especialmente su cache normalizada y herramientas específicas. Apollo también soporta App Router y Server Components, pero en tu arquitectura no veo una necesidad fuerte de mantener esa segunda capa de cache. ([apollographql.com](https://www.apollographql.com/docs/deploy-preview/51a61d70ee8dc9ee7205e04d/react/integrations/nextjs?utm_source=chatgpt.com "Next.js App Router - Apollo GraphQL Docs"))

---
### 3. Papel de Redux Toolkit

Redux sí tiene sentido, pero no debe almacenar la respuesta completa de los microservicios.

La separación debería ser:

```text
TanStack Query
    ↓
Server State
    ├── users
    ├── cubes
    ├── dimensions
    ├── measures
    ├── OLAP results
    ├── predictions
    └── analytics

Redux Toolkit
    ↓
Client State
    ├── selected dashboard
    ├── UI preferences
    ├── sidebar state
    ├── active workspace
    ├── dashboard builder state
    ├── selected visualization
    └── temporary analysis configuration
```

Y para filtros analíticos hay una tercera categoría muy importante:

```text
URL Search Params
    ↓
Filtros reproducibles
```

Por ejemplo:

```text
/dashboard/rendimiento
    ?periodo=2026-1
    &programa=sistemas
    &materia=matematica
    &sede=central
```

Esto es particularmente útil en un DSS porque permite compartir exactamente el mismo análisis mediante una URL.

La regla sería:

```text
Server data      → TanStack Query
UI state         → Redux Toolkit
Navigation state → URL
Form state       → React Hook Form
Validation       → Zod
```

Eso deja la arquitectura bastante limpia.

---

### 4. El BFF debe ser una pieza central

Aquí haría un cambio conceptual importante respecto a tu descripción inicial.

El frontend **no debería conocer directamente todos los microservicios**.

No:

```text
Next.js
 ├── Auth Service
 ├── OLAP Service
 ├── Prediction Service
 ├── User Service
 ├── Reporting Service
 └── ...
```

Preferiría:

```text
Next.js
     │
     ▼
    BFF
     │
     ├── Auth Service
     ├── OLAP Service
     ├── Prediction Service
     ├── Reporting Service
     └── Analytics Service
```

El BFF puede encargarse de:

```text
Authentication propagation
Authorization context
API aggregation
Response composition
DTO mapping
Error normalization
Rate limiting
Request correlation
Pagination
Filtering
Caching
```

Y especialmente de agregación.

Por ejemplo, el frontend puede pedir:

```graphql
query DashboardRendimiento(
    $filters: RendimientoFilters!
) {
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

El BFF podría internamente llamar:

```text
OLAP Service
        ↓
Auth Service
        ↓
Prediction Service
        ↓
Aggregation
        ↓
GraphQL response
```

El frontend recibe una estructura optimizada para la pantalla, no para cada microservicio.

Eso es exactamente donde el patrón BFF aporta valor.

---

### 5. OLAP merece una capa específica en frontend

No deberíamos modelar OLAP simplemente como un CRUD.

Crearía un módulo:

```text
features/
└── olap/
    ├── components/
    ├── hooks/
    ├── services/
    ├── types/
    ├── models/
    └── utils/
```

Y conceptualmente:

```text
Cube
 ├── Measures
 ├── Dimensions
 │    ├── Hierarchies
 │    │    ├── Level
 │    │    └── Members
 │    └── Attributes
 │
 ├── Filters
 ├── Rows
 ├── Columns
 └── Aggregations
```

El usuario podría construir una consulta:

```text
                 CUBE
                  │
        ┌─────────┴─────────┐
        │                   │
     Measures           Dimensions
        │                   │
   ┌────┴────┐         ┌────┴────┐
   │         │         │         │
Promedio   Aprobación Periodo  Programa
```

Y luego realizar:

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

Esto es una razón adicional para que ECharts sea el principal motor de visualización.

---

### 6. Feature-based architecture

No organizaría el frontend únicamente por tipo de archivo:

```text
components/
hooks/
services/
pages/
utils/
```

Porque el proyecto terminaría creciendo demasiado.

Prefiero una arquitectura híbrida:

```text
src/
│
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

Esto permite que cada módulo evolucione prácticamente como un bounded context del frontend.

Por ejemplo:

```text
features/olap
```

puede contener:

```text
olap/
├── components/
│   ├── CubeSelector.tsx
│   ├── DimensionSelector.tsx
│   ├── MeasureSelector.tsx
│   ├── FilterPanel.tsx
│   ├── PivotTable.tsx
│   └── DrilldownControls.tsx
│
├── hooks/
│   ├── useCube.ts
│   ├── useDimensions.ts
│   └── useOlapQuery.ts
│
├── services/
│   └── olap.service.ts
│
├── types/
│   └── olap.types.ts
│
└── utils/
    └── transformOlapResult.ts
```

---

### 7. Atomic Design + Design System

Aquí sí mantendría tu idea de Atomic Design.

```text
Design System
│
├── Atoms
│   ├── Button
│   ├── Input
│   ├── Badge
│   ├── Label
│   └── Icon
│
├── Molecules
│   ├── SearchInput
│   ├── FilterSelect
│   ├── DateRangePicker
│   └── KPIIndicator
│
├── Organisms
│   ├── Sidebar
│   ├── FilterPanel
│   ├── DataTable
│   ├── ChartCard
│   └── DashboardToolbar
│
├── Templates
│   ├── DashboardLayout
│   ├── AnalyticsLayout
│   └── AdministrationLayout
│
└── Pages
    ├── Dashboard
    ├── OLAP Explorer
    ├── Predictions
    └── Users
```

Y aquí:

```text
shadcn/ui
      +
Tailwind CSS
      +
Radix primitives
      +
Storybook
```

forman el Design System.

No usaría simultáneamente Headless UI y Radix salvo que exista una necesidad concreta. También es mejor mantener una única base primitiva para reducir inconsistencias.

---

### 8. Seguridad y permisos

El frontend debe conocer permisos, pero **nunca ser la autoridad de seguridad**.

La arquitectura:

```text
Keycloak
   │
   │ JWT
   ▼
BFF
   │
   │ validated permissions
   ▼
Next.js
```

En frontend:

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

Y componentes como:

```tsx
<Can permission="olap.export">
    <ExportButton />
</Can>
```

Pero esto es solamente UX.

La autorización real debe mantenerse en:

```text
BFF
 ↓
Microservice
```

Nunca confiar en:

```tsx
if (user.permissions.includes("admin"))
```

como mecanismo real de seguridad.

---

### 9. Capa de Machine Learning

Aquí la arquitectura que tienes es especialmente buena:

```text
                     ┌───────────────────┐
                     │ Python ML Service │
                     │                   │
                     │ Model Registry    │
                     │ Inference         │
                     │ Prediction        │
                     └─────────▲─────────┘
                               │
                               │
                Next.js → BFF → Prediction API
```

El frontend no debería saber si detrás existe:

```text
Python
FastAPI
TensorFlow
PyTorch
Scikit-learn
XGBoost
LightGBM
```

Simplemente consume:

```graphql
prediction {
    studentId
    probability
    risk
    confidence
    modelVersion
    generatedAt
}
```

Esto además permite cambiar el modelo sin modificar el frontend.

Para predicciones masivas o procesos largos, la interfaz debería soportar:

```text
REQUEST
   ↓
Prediction Job
   ↓
PROCESSING
   ↓
COMPLETED
   ↓
RESULT
```

y el frontend puede utilizar polling, SSE o WebSocket según el comportamiento del backend.

---

### 10. Dashboard Engine

Una parte que agregaría a tu arquitectura y que será muy valiosa más adelante es un pequeño **Dashboard Configuration Engine**.

En lugar de hardcodear:

```tsx
<BarChart />
<LineChart />
<PieChart />
```

puedes almacenar configuraciones:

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

Entonces:

```text
Dashboard
    ↓
Widget Configuration
    ↓
OLAP Query
    ↓
Normalized Result
    ↓
Chart Adapter
    ↓
ECharts
```

Esto permite posteriormente desarrollar un:

```text
Dashboard Builder
```

donde un usuario autorizado pueda construir su propio tablero.

---

### 11. Arquitectura completa del frontend

En términos de responsabilidades quedaría:

```text
                    ┌──────────────────────────┐
                    │        Next.js App       │
                    │                          │
                    │       Presentation       │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼─────────────┐
                    │       Feature Layer      │
                    │                          │
                    │ Dashboard                │
                    │ OLAP                     │
                    │ Analytics                │
                    │ Predictions              │
                    │ Administration           │
                    └────────────┬─────────────┘
                                 │
               ┌─────────────────┼─────────────────┐
               │                 │                 │
               ▼                 ▼                 ▼
          Redux Toolkit     TanStack Query      URL State
          Client State       Server State       Filters
               │                 │                 │
               └─────────────────┼─────────────────┘
                                 │
                    ┌────────────▼─────────────┐
                    │      Data Access         │
                    │                          │
                    │ GraphQL                  │
                    │ Code Generator           │
                    │ Typed Fetch              │
                    └────────────┬─────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │           BFF            │
                    └────────────┬─────────────┘
                                 │
          ┌──────────────────────┼─────────────────────┐
          ▼                      ▼                     ▼
   Auth Service             OLAP Service         ML Service
   Keycloak                 MOLAP/ROLAP          Python
   Users                    Cubes                Predictions
   Roles                    Dimensions
   Permissions              Measures
```

Y sobre todo esto:

```text
                DESIGN SYSTEM
                     │
        ┌────────────┴────────────┐
        │                         │
    shadcn/ui                Atomic Design
        │                         │
        └────────────┬────────────┘
                     │
                Tailwind CSS
                     │
                  Storybook
```

### Stack final que dejaría como definitivo

```text
Frontend
─────────────────────────────────────
Next.js
React
TypeScript

UI / Design System
─────────────────────────────────────
Tailwind CSS
shadcn/ui
Radix UI
Atomic Design
Storybook

Data Visualization
─────────────────────────────────────
Apache ECharts

Data Access
─────────────────────────────────────
GraphQL
TanStack Query
GraphQL Code Generator

State Management
─────────────────────────────────────
Redux Toolkit
URL Search Params

Forms / Validation
─────────────────────────────────────
React Hook Form
Zod

Authentication
─────────────────────────────────────
Keycloak
OIDC
OAuth2

Architecture
─────────────────────────────────────
BFF
Feature-based architecture
Atomic Design
Server Components
Client Components

Analytics
─────────────────────────────────────
OLAP
MOLAP
ROLAP
Slice
Dice
Drill-down
Roll-up
Pivot

Machine Learning
─────────────────────────────────────
Python ML Service
Prediction API
Async Prediction Jobs

Testing
─────────────────────────────────────
Vitest
Testing Library
Playwright

Internationalization
─────────────────────────────────────
next-intl
```

La decisión más importante de esta consolidación es esta:

```text
Next.js
   +
BFF
   +
GraphQL
   +
GraphQL Code Generator
   +
TanStack Query
   +
Redux Toolkit
   +
ECharts
   +
shadcn/ui
   +
Tailwind
   +
Atomic Design
```

---

### BFF

```text
                           INTERNET
                              │
                              ▼
                         ┌─────────┐
                         │ Traefik │
                         │ Gateway │
                         └────┬────┘
                              │
                  ┌───────────┴───────────┐
                  │                       │
                  ▼                       ▼
          /                         /api/*
     Next.js UI                  Next.js BFF
                                      │
                                      │ internal HTTP
                                      ▼
                                  Traefik
                                      │
             ┌────────────────────────┼─────────────────────┐
             ▼                        ▼                     ▼
       Auth Service              OLAP Service         Prediction
       Spring Boot              MOLAP / ROLAP         Python
```

En producción, por tanto, el navegador normalmente debería hablar únicamente con Next.js:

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
   │ server-to-server
   ▼
Traefik
   │
   ├── auth-service
   ├── olap-service
   ├── analytics-service
   └── prediction-service
```

Esto es muy importante porque evita exponer al frontend directamente la topología de tus microservicios.

### Entonces, ¿qué sería tu “local” y tu “remote”?

Yo los definiría así:

```text
BFF Client
│
├── Local/Development Transport
│      │
│      └── http://localhost:3000/api/...
│
└── Server/Internal Transport
       │
       └── http://traefik/api/...
```

Pero conceptualmente ambos forman parte del mismo BFF.

El frontend podría tener:

```text
features/
shared/
    api/
        bff/
            client.ts
            routes.ts
            types.ts
```

Y el comportamiento sería:

```text
React Component
      │
      ▼
TanStack Query
      │
      ▼
BFF Client
      │
      ├── Browser → /api/...
      │
      └── Server → internal BFF implementation
```

La diferencia importante es que `/api/...` no es necesariamente el microservicio. Es la interfaz del frontend con el BFF.

### El patrón que evitaría

No recomiendo esto:

```text
Browser
 ├── /api/auth       → Next.js
 ├── /api/olap       → Next.js
 ├── /api/prediction → Next.js
 │
 └── https://api.xxx.com
          ├── auth
          ├── olap
          └── prediction
```

porque entonces el frontend puede terminar teniendo dos caminos de acceso:

```text
Frontend → Next BFF
Frontend → API Gateway
```

y perderíamos buena parte del propósito del BFF.

El BFF debería ocultar esa topología.

### El flujo correcto

Para una consulta OLAP:

```text
Usuario
  │
  │ selecciona:
  │ periodo = 2026
  │ programa = Sistemas
  │ measure = promedio
  ▼
React
  │
  ▼
TanStack Query
  │
  ▼
GET /api/olap/query
  │
  ▼
Next.js Route Handler
  │
  │ obtiene contexto de sesión
  │ obtiene access token
  │ construye request
  ▼
Traefik
  │
  ▼
OLAP Service
  │
  ▼
ROLAP / MOLAP
  │
  ▼
OLAP Service
  │
  ▼
BFF
  │
  │ normaliza respuesta
  ▼
Next.js
  │
  ▼
TanStack Query
  │
  ▼
ECharts
```

Aquí aparece una de las razones más importantes para tener BFF: el frontend puede trabajar con un contrato orientado a UI y no con el contrato interno de cada microservicio.

Por ejemplo, el microservicio OLAP puede devolver algo complejo como:

```json
{
  "cube": "...",
  "dimensions": [...],
  "axes": [...],
  "members": [...],
  "cells": [...]
}
```

Pero el BFF puede convertirlo en:

```json
{
  "series": [
    {
      "name": "Sistemas",
      "data": [
        { "period": "2025-1", "value": 72.4 },
        { "period": "2025-2", "value": 74.1 },
        { "period": "2026-1", "value": 76.8 }
      ]
    }
  ]
}
```

Eso es un BFF de verdad: no solamente proxy, sino composición y adaptación.

### ¿Dónde entra Traefik?

Traefik debe seguir siendo el punto de entrada de la infraestructura. Su responsabilidad es routing, middleware, TLS, balanceo, políticas de tráfico y, dependiendo de la edición/configuración, mecanismos de seguridad adicionales. ([doc.traefik.io](https://doc.traefik.io/traefik-hub/api-gateway/expose/expose-overview?utm_source=chatgpt.com "Expose your APIs and applications | Traefik Hub Documentation"))

Por ejemplo:

```text
api.example.com
       │
       ▼
    Traefik
       │
       ├── /auth/**         → auth-service
       ├── /olap/**         → olap-service
       ├── /predictions/**  → prediction-service
       └── /analytics/**    → analytics-service
```

Pero el BFF no tiene por qué exponer todas esas rutas al navegador.

Podemos tener:

```text
Traefik
│
├── dashboard.example.com
│       └── Next.js
│
└── internal API
        ├── auth-service
        ├── olap-service
        ├── prediction-service
        └── analytics-service
```

Y que solamente Next.js utilice internamente las APIs de los servicios.

Eso incluso permite que los microservicios estén en una red interna sin exposición pública directa.

### Arquitectura del BFF

Yo definiría el BFF en cuatro capas:

```text
BFF
│
├── Presentation
│     └── Route Handlers / GraphQL endpoint
│
├── Application
│     └── Use cases / orchestration
│
├── Infrastructure
│     ├── Auth Client
│     ├── OLAP Client
│     ├── Prediction Client
│     └── Analytics Client
│
└── DTO / Mappers
      └── Backend → Frontend contracts
```

Por ejemplo:

```text
src/
├── app/
│   └── api/
│       ├── auth/
│       ├── olap/
│       ├── predictions/
│       └── analytics/
│
├── bff/
│   ├── application/
│   │   ├── get-dashboard.ts
│   │   ├── execute-olap-query.ts
│   │   └── get-prediction.ts
│   │
│   ├── infrastructure/
│   │   ├── auth/
│   │   │   └── auth-client.ts
│   │   ├── olap/
│   │   │   └── olap-client.ts
│   │   ├── prediction/
│   │   │   └── prediction-client.ts
│   │   └── analytics/
│   │       └── analytics-client.ts
│   │
│   ├── dto/
│   └── mappers/
│
└── shared/
    └── api/
```

Hay una separación que considero especialmente importante:

```text
app/api
```

no debería contener toda la lógica.

Debe funcionar como adaptador HTTP:

```text
Route Handler
    ↓
Application Use Case
    ↓
Service Client
    ↓
Microservice
```

Por ejemplo:

```text
GET /api/olap/query
       │
       ▼
executeOlapQuery()
       │
       ▼
olapClient.query()
       │
       ▼
OLAP Service
```

Esto evita convertir los Route Handlers en un enorme bloque de lógica.

### ¿Y el “local BFF”?

Aquí tu idea es bastante buena para desarrollo.

Podemos tener:

```text
Development

Browser
   │
   ▼
localhost:3000
   │
   ├── /dashboard
   └── /api/*
          │
          ▼
       Local BFF
          │
          ▼
   localhost / Docker network
          │
          ▼
      Microservices
```

Y en producción:

```text
Production

Browser
   │
   ▼
https://dss.example.com
   │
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
   ├── prediction-service
   └── analytics-service
```

Así el código del frontend no cambia.

Solamente cambia la configuración:

```text
BFF_INTERNAL_BASE_URL
GRAPHQL_INTERNAL_URL
AUTH_SERVICE_URL
OLAP_SERVICE_URL
PREDICTION_SERVICE_URL
```

### Hay otra decisión que debemos tomar: REST vs GraphQL en el BFF

Para este proyecto yo mantendría GraphQL como **contrato externo del BFF**, especialmente porque tenemos dashboards, OLAP, predicciones y múltiples fuentes.

El esquema sería:

```text
React
  │
  │ GraphQL
  ▼
Next.js BFF
  │
  ├── REST → Auth Service
  ├── REST → OLAP Service
  ├── REST → Prediction Service
  └── REST → Analytics Service
```

No necesitas que todos los microservicios sean GraphQL.

Eso es una de las ventajas del BFF.

El BFF puede hablar:

```text
GraphQL ←→ REST
GraphQL ←→ gRPC
GraphQL ←→ event/query services
```

y presentar un único contrato al frontend.

### Y para autenticación

Aquí encaja particularmente bien con tu arquitectura anterior de Keycloak.

```text
Browser
   │
   │ OIDC
   ▼
Keycloak
   │
   │ session / tokens
   ▼
Next.js
   │
   ▼
BFF
   │
   │ Authorization header
   ▼
Microservices
```

El navegador no debería estar construyendo manualmente:

```http
Authorization: Bearer <token>
```

para cada microservicio.

El BFF se convierte en el punto donde se propaga el contexto de identidad.

Entonces:

```text
Keycloak
   ↓
User Session
   ↓
BFF
   ↓
Access Token
   ↓
Microservice
```

Además, esto encaja muy bien con el modelo de roles y permisos que estás diseñando.

### El contrato que propondría

En consecuencia, el contrato arquitectónico del BFF sería:

```text
                    DSS FRONTEND
                         │
                         │ GraphQL
                         ▼
                 ┌───────────────┐
                 │      BFF      │
                 │   Next.js     │
                 └───────┬───────┘
                         │
             ┌───────────┼───────────┐
             │           │           │
             ▼           ▼           ▼
          Auth        OLAP       Prediction
          Client      Client       Client
             │           │           │
             └───────────┼───────────┘
                         ▼
                       Traefik
                         │
          ┌──────────────┼───────────────┐
          ▼              ▼               ▼
      Auth Service   OLAP Service   ML Service
          │              │               │
      Keycloak        MOLAP/ROLAP     Python ML
```

La regla fundamental quedaría:

> **El navegador conoce al BFF. El BFF conoce a los microservicios. Traefik conoce la infraestructura.**

Y no:

> navegador → BFF + navegador → microservicios.

Tu intuición de tener una lógica local y otra remota es correcta como concepto de **transporte/configuración**, pero yo no las llamaría dos BFF. Serían dos estrategias de comunicación de la misma capa BFF dependiendo de dónde se esté ejecutando el código.

Además, esta separación deja preparada una evolución muy buena: posteriormente podemos introducir un **BFF GraphQL federado o un API Composition Layer** sin tener que modificar los componentes de OLAP, Analytics o Predictions del frontend.