# Plan de Migración: saiku-ui (Svelte) → dss-monorepo (React/Next.js)

## Resumen Ejecutivo

Migrar la aplicación OLAP **saiku-ui** (Svelte 5 + SvelteKit 2) al **dss-monorepo** (Nx + Next.js 16 + React 19). Esta no es una migración trivial: implica un cambio completo de framework UI, patrones de estado, y arquitectura de componentes.

> [!IMPORTANT]
> **Escala del proyecto**: saiku-ui contiene ~25+ vistas, ~25 modales OLAP, un motor de dashboards, un App Builder, un Cube Designer visual, integración con Monaco Editor, Apache Arrow, ECharts 6, y un sistema de embeddings como Web Component. Es una aplicación empresarial madura.

---

## Inventario Comparativo

| Aspecto | saiku-ui (Origen) | dss-monorepo (Destino) |
|---|---|---|
| **Framework** | Svelte 5 (Runes) + SvelteKit 2 | React 19 + Next.js 16 (App Router) |
| **Build** | Vite 8 + adapter-static (SPA) | Nx 23 + Vite 8 / Next.js |
| **Estado** | Svelte 5 Runes (`$state`, `$derived`, `$effect`) | React hooks (`useState`, `useMemo`, `useEffect`) |
| **Routing** | SvelteKit file-based routing | Next.js App Router |
| **UI Primitives** | bits-ui (headless Svelte) | Radix UI + Base UI (headless React) |
| **Iconos** | `@lucide/svelte` | `lucide-react` |
| **Estilos** | Tailwind v4 + tokens CSS 3-tier | Tailwind v4 + tokens CSS (academic palette) |
| **Charts** | ECharts 6 directo | ECharts 6 via `libs/charts` (React wrappers) |
| **Design System** | `@concepttocloud/saiku-design-system` | `@dss-monorepo/design-system` (Atomic Design) |
| **Auth** | Session cookies (JSESSIONID + XSRF) | Keycloak OIDC via BFF + JWT |
| **i18n** | Custom store con JSON (en, de, es, fr) | (No implementado aún) |
| **Testing** | Vitest + Playwright + Bombadil | Vitest + Playwright |
| **Storybook** | Storybook 10 (Svelte) | Storybook 10 (React-Vite) |

---

## Arquitectura Destino Propuesta

```mermaid
graph TD
    subgraph "dss-monorepo (Nx)"
        subgraph "apps/"
            LP["landing<br/>(existente)"]
            AP["admin-portal<br/>(existente)"]
            DD["decano-dashboard<br/>(existente)"]
            DRD["director-dashboard<br/>(existente)"]
            RD["rector-dashboard<br/>(existente)"]
            BFF["bff<br/>(existente)"]
            DOC["docs-portal<br/>(existente)"]
            OLAP["olap-workspace<br/>(NUEVA APP)"]
        end

        subgraph "libs/"
            DS["ui/design-system<br/>(existente)"]
            CH["charts<br/>(existente, ampliar)"]
            AUTH["auth<br/>(existente)"]
            RBAC["rbac<br/>(existente)"]

            subgraph "NUEVAS LIBS"
                OLAP_CORE["olap/core<br/>(query engine, cellset)"]
                OLAP_UI["olap/ui<br/>(workspace components)"]
                DASH_ENGINE["dashboard/engine<br/>(grid, tiles, filters)"]
                DASH_UI["dashboard/ui<br/>(editor, toolbar)"]
                CUBE_DES["cube-designer<br/>(flow canvas, schema)"]
                I18N["shared/i18n<br/>(motor de traducción)"]
                EMBED["embed<br/>(Web Component wrapper)"]
            end
        end

        OLAP --> DS & CH & AUTH & RBAC
        OLAP --> OLAP_CORE & OLAP_UI & DASH_ENGINE & DASH_UI & I18N
        AP --> CUBE_DES
        OLAP_UI --> OLAP_CORE
        DASH_UI --> DASH_ENGINE & CH
        OLAP_CORE --> |"connectors"| OC["connectors/olap-connector"]
    end
```

---

## Clasificación del Código a Migrar

### Nivel 1 — Framework-Agnostic (migración directa)

Código que **no depende de Svelte** y puede copiarse/adaptarse con cambios mínimos:

| Módulo | Ruta Origen | Cambios Necesarios |
|---|---|---|
| API clients (`http.ts`, `session.ts`, `query.ts`, `arrow.ts`, `dashboards.ts`, `admin.ts`, `aiAsk.ts`) | `src/lib/api/` | Mínimos: solo el interceptor fetch (no usa runes) |
| Apache Arrow IPC parser | `src/lib/api/arrow.ts` | Ninguno — puro TypeScript |
| Cellset utilities | `src/lib/cellset/` | Ninguno — lógica pura |
| i18n JSON bundles | `src/lib/i18n/*.json` | Ninguno — datos estáticos |
| Chart config builders | `src/lib/charts/` (builders, no componentes) | Adaptación mínima |
| CSS tokens | `design-system/src/lib/styles/tokens.css` | Merge con `globals.css` existente |
| GeoJSON data | `static/geo/` | Copiar |
| TypeScript types/interfaces | Diversos `types.ts` | Copiar |

### Nivel 2 — Patrón por Patrón (reescritura guiada)

Código que usa **patrones Svelte con equivalente directo en React**:

| Patrón Svelte | Equivalente React | Alcance |
|---|---|---|
| `$state(value)` | `useState(value)` o `useRef` | ~12 stores |
| `$derived(expr)` | `useMemo(() => expr, deps)` | Generalizado |
| `$effect(() => {...})` | `useEffect(() => {...}, deps)` | Generalizado |
| `$props()` | Destructuring de props del componente | Todos los componentes |
| `{#if}`, `{#each}`, `{#await}` | JSX condicional, `.map()`, Suspense | Todos los templates |
| `{#snippet}` / `{@render}` | Render props o children | Selectivo |
| `bind:value` | `value` + `onChange` (controlled) | Formularios |
| `on:click` → `onclick` | `onClick` | Eventos |
| Svelte stores (`.subscribe`) | React Context + hooks | ~12 stores |
| `use:action` (Svelte actions) | `useRef` + `useEffect` | Directivas DOM |
| bits-ui `<Dialog.Root>` | Radix `<Dialog.Root>` | 1:1 mapping |

### Nivel 3 — Reescritura Compleja (arquitectura diferente)

| Módulo | Complejidad | Razón |
|---|---|---|
| **Cube Designer** (canvas interactivo con `@xyflow/svelte`) | 🔴 Alta | Requiere migrar a `@xyflow/react` (ReactFlow) |
| **Monaco Editor integration** | 🟡 Media | Usar `@monaco-editor/react` en lugar de carga manual |
| **Web Component embed** (`<saiku-embed>`) | 🔴 Alta | Requiere solución diferente (iframe, micro-frontend, o React portal) |
| **Dashboard tile drag/resize** | 🟡 Media | Implementar con `react-grid-layout` o similar |
| **SSE streaming (AI)** | 🟢 Baja | La lógica es pura JS, solo adaptar el consumo en componentes |

---

## Fases de Migración

### Fase 0 — Preparación de Infraestructura
**Duración estimada: 1-2 días**

```
□ Crear las nuevas libs en el monorepo con Nx generators
  □ bun nx g @nx/react:library olap-core    --directory=libs/olap/core
  □ bun nx g @nx/react:library olap-ui      --directory=libs/olap/ui
  □ bun nx g @nx/react:library dash-engine  --directory=libs/dashboard/engine
  □ bun nx g @nx/react:library dash-ui      --directory=libs/dashboard/ui
  □ bun nx g @nx/react:library i18n         --directory=libs/shared/i18n
□ Crear la nueva app OLAP workspace
  □ bun nx g @nx/next:application olap-workspace --directory=apps/olap-workspace
□ Configurar module boundary tags en project.json de cada nueva lib
□ Actualizar eslint.config.mjs con las nuevas reglas de scope
□ Merge de tokens CSS (saiku tokens → design-system globals.css)
```

### Fase 1 — Capas sin UI (Foundation)
**Duración estimada: 3-5 días**

> [!TIP]
> Empezar aquí porque estas capas no tienen dependencia de Svelte y desbloquean todo lo demás.

```
□ 1.1 — Migrar API clients a libs/olap/core
  □ http.ts (fetch interceptor, XSRF, auth retry queue)
  □ session.ts
  □ query.ts (OLAP query execution)
  □ arrow.ts (Apache Arrow IPC decoder)
  □ dashboards.ts (JCR repository CRUD)
  □ apps.ts
  □ admin.ts
  □ aiAsk.ts / aiDashboard.ts (SSE streaming)
  □ schemaGen.ts
  □ repository.ts
  □ Adaptar: reemplazar interceptor monkey-patch por un wrapper de fetch configurable

□ 1.2 — Migrar cellset utilities a libs/olap/core
  □ Formateo de celdas
  □ Drill operations
  □ Export utilities (CSV, Excel, PDF)

□ 1.3 — Migrar tipos TypeScript a libs/shared/olap-models
  □ Query models, cellset types, dimension types
  □ Dashboard document model
  □ App document model

□ 1.4 — Crear libs/shared/i18n
  □ Motor de traducción (adaptar de Svelte store a React Context + hook)
  □ Copiar JSON bundles (en, de, es, fr)
  □ Hook: useTranslation() → { t, locale, setLocale }

□ 1.5 — Ampliar libs/charts
  □ Integrar chart builders de saiku-ui
  □ Agregar nuevos chart types que falten (Sparklines, GeoJSON map)
  □ Asegurar que theme bridge use los mismos tokens
```

### Fase 2 — Componentes UI Base
**Duración estimada: 5-7 días**

```
□ 2.1 — Audit del design system
  □ Comparar primitivos saiku (bits-ui) vs monorepo (Radix UI)
  □ Identificar componentes faltantes en @dss-monorepo/design-system:
    - DropdownMenu ← probablemente ya existe
    - Switch, Checkbox, Radio ← verificar
    - ContextMenu ← agregar si falta
    - EmptyState ← agregar
    - Toast/Sonner ← agregar si falta
    - Kbd ← agregar
  □ Crear los componentes faltantes con Storybook

□ 2.2 — Migrar Modal system a libs/olap/ui
  □ Crear componente base OlapModal usando Dialog de design-system
  □ Migrar los 25+ modales OLAP uno a uno
  □ Priorizar: MDXModal, SelectionsModal, FilterModal, SaveQueryModal

□ 2.3 — Migrar vistas OLAP core a libs/olap/ui
  □ CubePicker → React component
  □ DimensionList → React component
  □ QueryCanvas → React component
  □ CellsetTable → React component (tabla OLAP con Apache Arrow)
  □ WorkspaceToolbar → React component
  □ StatsView → React component
```

### Fase 3 — Dashboard Engine
**Duración estimada: 5-7 días**

```
□ 3.1 — Motor de dashboard en libs/dashboard/engine
  □ Document model (tile layout, positions, sizes)
  □ URL state encoding/decoding (?f=... filters)
  □ Cross-tile filtering logic
  □ Undo/redo stack
  □ Export to PDF/Image

□ 3.2 — Tiles en libs/dashboard/ui
  □ ChartTile, TableTile, KpiTile, TextTile
  □ ImageTile, GraphTile, PluginTile
  □ EChartsOptionTile, RankedListTile
  □ TileEditorModal

□ 3.3 — Dashboard Editor
  □ DashboardGrid (drag/resize con react-grid-layout)
  □ DashboardToolbar
  □ DashboardFilterBar / FilterPanel
  □ Presentation mode
```

### Fase 4 — App Builder + Admin
**Duración estimada: 5-7 días**

```
□ 4.1 — App Builder en libs/olap/ui o nueva lib
  □ AppShell, AppEditor, AppHeader
  □ Navigation rail/top nav
  □ Theme inspector panels
  □ Page routing dentro del app

□ 4.2 — Admin views
  □ UsersAdmin, DatasourcesAdmin, SchemasAdmin
  □ LogsAdmin, StatsAdmin, EvalsAdmin
  □ AgentSpacesAdmin, ApiAccessAdmin
  □ Integrar en admin-portal existente
```

### Fase 5 — Módulos Avanzados
**Duración estimada: 7-10 días**

```
□ 5.1 — Cube Designer (Alta complejidad)
  □ Migrar @xyflow/svelte → @xyflow/react (ReactFlow)
  □ Schema canvas con nodos de tabla
  □ Join relationship editor
  □ Dimension/Hierarchy workbench
  □ Mondrian 4 XML export

□ 5.2 — Monaco Editor integration
  □ Usar @monaco-editor/react
  □ MDX syntax highlighting
  □ SQL editor para admin

□ 5.3 — AI/NLQ features
  □ OssieSchemaTree, OssieQueryCanvas
  □ AiQueryDrawer (SSE streaming)
  □ AiDashboardBuildingOverlay

□ 5.4 — Schema Generator
  □ SchemaTree, SuggestionsFeed
  □ Long-polling status
```

### Fase 6 — Integración y Routing
**Duración estimada: 3-5 días**

```
□ 6.1 — App olap-workspace routing (Next.js App Router)
  □ / → Workspace (OLAP principal)
  □ /dashboards/[...path] → Dashboard editor
  □ /apps/[...path] → App Builder
  □ /preview → Dashboard preview
  □ /share → Public viewer

□ 6.2 — Integrar admin views en admin-portal existente
  □ /admin/cube-designer/[dataSourceId]
  □ /admin/schema-generator/[dataSourceId]
  □ Tabs de admin OLAP en admin-portal

□ 6.3 — Auth integration
  □ Adaptar API client para usar BFF tokens (JWT) en lugar de JSESSIONID
  □ O mantener session cookies si el backend Saiku lo requiere
  □ Configurar proxy rules en Next.js para /rest/saiku/*

□ 6.4 — Chrome control / embed mode
  □ Parámetros ?chrome=none, ?embed=1
  □ Evaluar si el Web Component embed es necesario o si un iframe basta
```

### Fase 7 — QA, Testing y Polish
**Duración estimada: 3-5 días**

```
□ 7.1 — Testing
  □ Unit tests con Vitest para nuevas libs
  □ Storybook stories para componentes migrados
  □ E2E tests con Playwright

□ 7.2 — Performance
  □ Code splitting por ruta
  □ Lazy loading de Monaco, ECharts, ReactFlow
  □ Optimizar bundle size

□ 7.3 — Merge de design tokens
  □ Reconciliar paleta saiku (cardinal, clay, slate) con paleta DSS (navy, cyan, gold)
  □ Decidir: ¿adoptar paleta DSS o mantener dual?
```

---

## Diagrama de Dependencias de Fases

```mermaid
flowchart LR
    F0["Fase 0<br/>Infraestructura"] --> F1["Fase 1<br/>Foundation"]
    F1 --> F2["Fase 2<br/>UI Base"]
    F1 --> F3["Fase 3<br/>Dashboard Engine"]
    F2 --> F4["Fase 4<br/>App Builder + Admin"]
    F2 --> F5["Fase 5<br/>Módulos Avanzados"]
    F3 --> F4
    F4 --> F6["Fase 6<br/>Integración"]
    F5 --> F6
    F6 --> F7["Fase 7<br/>QA + Polish"]
```

---

## Riesgos y Decisiones Clave

### 🔴 Decisiones Bloqueantes

1. **¿Mantener saiku-ui como app Svelte standalone dentro del monorepo o migrar a React?**
   - **Opción A**: Migración completa a React (este plan)
   - **Opción B**: Integrar saiku-ui como app Svelte en el monorepo Nx (`@nx/vite`) sin reescribir — solo adaptar auth, theming, y shared types
   - **Opción C**: Híbrido — migrar solo las capas compartibles (API, types, i18n, tokens) y mantener el UI Svelte como micro-frontend

   > [!WARNING]
   > La Opción A es la más costosa (~35-50 días de desarrollo) pero da la mejor cohesión. La Opción B es la más rápida (~5-10 días) pero crea un monorepo multi-framework. La Opción C es un punto medio (~15-20 días).

2. **¿Cómo manejar la autenticación dual?**
   - saiku-ui usa session cookies (JSESSIONID) con un backend Java/Spring
   - dss-monorepo usa Keycloak OIDC via BFF con JWT
   - ¿El BFF intermediará ambos? ¿O se configurará Keycloak como IdP para Saiku Server?

3. **¿Qué hacer con el embed Web Component `<saiku-embed>`?**
   - No tiene equivalente directo en React
   - Opciones: iframe-based embed, Module Federation, o mantener un build Svelte separado solo para el embed

### 🟡 Riesgos Técnicos

| Riesgo | Impacto | Mitigación |
|---|---|---|
| bits-ui → Radix UI no es 1:1 | Medio | Auditar cada primitivo antes de migrar |
| Svelte reactivity granularity > React re-renders | Medio | Usar `React.memo`, `useMemo`, `useCallback` agresivamente en cellset/dashboard |
| Apache Arrow performance en React | Bajo | La lógica es pura TS, no depende del framework |
| Monaco Editor bundle size | Medio | Dynamic import + React.lazy |
| ReactFlow vs XYFlow/Svelte API differences | Medio | ReactFlow es más maduro, pero API difiere |

---

## Recomendación de Inicio

> [!IMPORTANT]
> **Empezar por la Fase 0 + Fase 1** (infraestructura + foundation sin UI). Esto permite:
> 1. Validar que la arquitectura de libs funciona dentro de Nx
> 2. Tener las capas de datos listas antes de tocar UI
> 3. Descubrir temprano cualquier incompatibilidad con el backend Saiku
> 4. El API client y cellset engine son los módulos de mayor valor y menor riesgo

**Primer archivo a crear**: `libs/olap/core/src/api/http.ts` — el fetch wrapper adaptado para el monorepo.

---

## Estimación Total

| Escenario | Duración | Esfuerzo |
|---|---|---|
| **Opción A** — Migración completa React | 35-50 días | 1 dev senior full-time |
| **Opción B** — Integración Svelte as-is | 5-10 días | 1 dev senior full-time |
| **Opción C** — Híbrido (shared layers + Svelte UI) | 15-20 días | 1 dev senior full-time |
