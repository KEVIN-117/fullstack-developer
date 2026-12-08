# Plan: Componente Declarativo `<Can>` para RBAC

Este plan **complementa** `libs/rbac` del [plan Issue #82](file:///C:/Users/krodr/.gemini/antigravity/brain/8d777ffb-3550-42bd-8601-635a92da5aa0/implementation_plan.md). Reemplaza el `RoleGate` básico con un sistema `<Can>` más expresivo que soporta los tres niveles de protección definidos en el [README](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/README.md#L1388-L1396):

```
RBAC
│
├── Route protection      →  middleware.ts + <Can> a nivel de layout
├── Feature protection    →  <Can> envolviendo secciones completas
└── Component/action      →  <Can> en botones, inputs, acciones
```

---

## Decisiones Técnicas

> [!IMPORTANT]
> **`not` ignora la jerarquía de roles.**
> Sin esta corrección, `<Can not role="DIRECTOR">` ocultaría contenido a **todos** los usuarios porque SUPERADMIN, RECTOR y DECANO incluyen DIRECTOR en su jerarquía.
>
> **Regla:** `not` siempre verifica por **rol exacto**, no jerárquico.
>
> | Usuario | `<Can role="DIRECTOR">` | `<Can not role="DIRECTOR">` |
> |---------|:-:|:-:|
> | DIRECTOR | ✅ visible (jerarquía) | ❌ oculto (exacto) |
> | DECANO | ✅ visible (jerarquía) | ✅ visible (no es DIRECTOR) |
> | RECTOR | ✅ visible (jerarquía) | ✅ visible |
> | SUPERADMIN | ✅ visible (jerarquía) | ✅ visible |

> [!IMPORTANT]
> **Sub-export `@dss-monorepo/rbac/server` para el BFF.**
> Las funciones puras (`hasRole`, `hasPermission`, `ROLE_HIERARCHY`, `ROLE_PERMISSIONS`) se exportan desde un entry point separado sin dependencia de React. El BFF y los API routes server-side importan desde `/server`.
>
> ```typescript
> // Client (dashboards):
> import { Can, useCan } from '@dss-monorepo/rbac';
>
> // Server (BFF API routes):
> import { hasPermission, ROLE_HIERARCHY } from '@dss-monorepo/rbac/server';
> ```

---

## Diseño del API: ¿Cómo se usaría?

### Uso básico — por rol

```tsx
import { Can } from '@dss-monorepo/rbac';

// Mostrar solo si es RECTOR (o superior por jerarquía)
<Can role="RECTOR">
  <InstitutionalMetrics />
</Can>

// Múltiples roles (OR — cualquiera de los listados)
<Can roles={['RECTOR', 'SUPERADMIN']}>
  <DeleteInstitutionButton />
</Can>
```

### Uso avanzado — por permiso granular

```tsx
// Verificar permiso específico
<Can permission="analytics:global">
  <GlobalDashboard />
</Can>

// Múltiples permisos (OR)
<Can permissions={['analytics:faculty', 'analytics:global']}>
  <FacultyComparisonChart />
</Can>
```

### Con fallback

```tsx
<Can permission="users:write" fallback={<span className="text-muted">Sin permisos</span>}>
  <EditUserButton />
</Can>
```

### Invertido — ocultar de un rol específico (sin jerarquía)

```tsx
// Ocultar del DIRECTOR (pero DECANO, RECTOR, SUPERADMIN SÍ ven)
<Can not role="DIRECTOR">
  <CrossCareerComparison />
</Can>
```

### Render prop — control total

```tsx
<Can permission="pipelines:execute">
  {(allowed) => (
    <Button disabled={!allowed} variant={allowed ? 'default' : 'ghost'}>
      {allowed ? 'Ejecutar Pipeline' : 'Sin acceso'}
    </Button>
  )}
</Can>
```

### Hook imperativo

```tsx
import { useCan } from '@dss-monorepo/rbac';

function PipelineActions() {
  const canExecute = useCan({ permission: 'pipelines:execute' });
  const canWrite = useCan({ permission: 'connectors:write' });

  const handleRun = () => {
    if (!canExecute) return;
    // ejecutar pipeline...
  };

  return (
    <div>
      <Button onClick={handleRun} disabled={!canExecute}>Ejecutar</Button>
      {canWrite && <ConnectorConfig />}
    </div>
  );
}
```

### Server-side (BFF API routes)

```typescript
import { hasPermission, hasRole, ROLE_HIERARCHY } from '@dss-monorepo/rbac/server';

// En un API route del BFF:
const roles = auth.roles; // ['RECTOR']
hasPermission(roles, 'analytics:global'); // true
hasRole(roles, 'DIRECTOR');              // true (jerarquía)
```

---

## Modelo de Permisos

```mermaid
flowchart LR
    subgraph JWT["Token JWT (Keycloak)"]
        R["realm_access.roles<br/>['RECTOR']"]
    end

    subgraph RBAC["libs/rbac"]
        RP["ROLE_PERMISSIONS map"]
        CAN["&lt;Can&gt; component"]
        SERVER["server.ts<br/>(pure helpers)"]
    end

    subgraph Client["Dashboard Apps"]
        C1["&lt;Can permission='analytics:global'&gt;"]
        C2["useCan({ role: 'SUPERADMIN' })"]
    end

    subgraph BFF["BFF API Routes"]
        B1["hasPermission(roles, 'analytics:global')"]
    end

    R -->|"useAuth()"| RP
    RP -->|"resolve"| CAN
    CAN --> C1 & C2
    RP --> SERVER
    SERVER --> B1
```

---

## Proposed Changes

Todos los cambios son dentro de `libs/rbac`. Se **reemplaza** el `RoleGate` simplificado del plan anterior con este sistema más completo.

---

### [NEW] `libs/rbac/src/lib/permission-map.ts`
Mapa de permisos granulares por rol:

```typescript
import type { DSSRole } from '@dss-monorepo/auth';

// ─── Permisos del DSS ───────────────────────────────────────────
/**
 * Permisos granulares del sistema DSS.
 * Formato: "recurso:acción"
 *
 * Basado en la sección 14 del README del monorepo.
 */
export type DSSPermission =
  // Analytics
  | 'analytics:read'
  | 'analytics:global'
  | 'analytics:faculty'
  | 'analytics:career'
  // Connectors
  | 'connectors:read'
  | 'connectors:write'
  // Pipelines
  | 'pipelines:read'
  | 'pipelines:execute'
  // Users
  | 'users:read'
  | 'users:write';

/**
 * Permisos asignados a cada rol.
 * ADITIVOS por jerarquía: RECTOR hereda de DECANO, que hereda de DIRECTOR.
 */
const DIRECTOR_PERMISSIONS: readonly DSSPermission[] = [
  'analytics:read',
  'analytics:career',
] as const;

const DECANO_PERMISSIONS: readonly DSSPermission[] = [
  ...DIRECTOR_PERMISSIONS,
  'analytics:faculty',
  'pipelines:read',
] as const;

const RECTOR_PERMISSIONS: readonly DSSPermission[] = [
  ...DECANO_PERMISSIONS,
  'analytics:global',
  'connectors:read',
] as const;

const ALL_PERMISSIONS: readonly DSSPermission[] = [
  ...RECTOR_PERMISSIONS,
  'connectors:write',
  'pipelines:execute',
  'users:read',
  'users:write',
] as const;

export const ROLE_PERMISSIONS: Record<DSSRole, readonly DSSPermission[]> = {
  DIRECTOR: DIRECTOR_PERMISSIONS,
  DECANO: DECANO_PERMISSIONS,
  RECTOR: RECTOR_PERMISSIONS,
  SUPERADMIN: ALL_PERMISSIONS,
} as const;

/** Resuelve todos los permisos efectivos de un conjunto de roles */
export function resolvePermissions(roles: DSSRole[]): Set<DSSPermission> {
  const permissions = new Set<DSSPermission>();
  for (const role of roles) {
    const rolePerms = ROLE_PERMISSIONS[role];
    if (rolePerms) {
      for (const perm of rolePerms) permissions.add(perm);
    }
  }
  return permissions;
}

/** ¿El usuario tiene el permiso indicado? */
export function hasPermission(roles: DSSRole[], permission: DSSPermission): boolean {
  return resolvePermissions(roles).has(permission);
}

/** ¿El usuario tiene AL MENOS UNO de los permisos? */
export function hasAnyPermission(roles: DSSRole[], permissions: DSSPermission[]): boolean {
  const resolved = resolvePermissions(roles);
  return permissions.some((p) => resolved.has(p));
}
```

---

### [NEW] `libs/rbac/src/lib/Can.tsx`
Componente declarativo central con **`not` sin jerarquía**:

```tsx
'use client';

import type { DSSRole } from '@dss-monorepo/auth';
import { useAuth } from '@dss-monorepo/auth';
import type { DSSPermission } from './permission-map';
import { hasAnyPermission, hasPermission } from './permission-map';
import { hasRole, hasAnyRole } from './permissions';

// ─── Props ──────────────────────────────────────────────────────
type CanChildren =
  | React.ReactNode
  | ((allowed: boolean) => React.ReactNode);

interface CanBaseProps {
  /**
   * Invertir la condición: mostrar cuando NO tiene acceso.
   *
   * IMPORTANTE: cuando `not` es true, la verificación de roles
   * se hace por ROL EXACTO (sin jerarquía) para evitar que
   * `<Can not role="DIRECTOR">` oculte contenido a TODOS.
   */
  not?: boolean;
  /** Contenido a mostrar si no tiene acceso (default: null) */
  fallback?: React.ReactNode;
  children: CanChildren;
}

interface CanRoleProps extends CanBaseProps {
  role: DSSRole;
  roles?: never;
  permission?: never;
  permissions?: never;
}

interface CanRolesProps extends CanBaseProps {
  roles: DSSRole[];
  role?: never;
  permission?: never;
  permissions?: never;
}

interface CanPermissionProps extends CanBaseProps {
  permission: DSSPermission;
  permissions?: never;
  role?: never;
  roles?: never;
}

interface CanPermissionsProps extends CanBaseProps {
  permissions: DSSPermission[];
  permission?: never;
  role?: never;
  roles?: never;
}

export type CanProps =
  | CanRoleProps
  | CanRolesProps
  | CanPermissionProps
  | CanPermissionsProps;

/**
 * Componente declarativo de autorización.
 *
 * Renderiza su children SOLO si el usuario cumple la condición.
 *
 * **Comportamiento de `not`:**
 * - `<Can role="X">` → usa jerarquía (RECTOR puede ver contenido de DIRECTOR)
 * - `<Can not role="X">` → usa rol EXACTO (oculta solo de X, no de sus superiores)
 *
 * @example
 * <Can role="RECTOR"><Metrics /></Can>
 * <Can not role="DIRECTOR"><CrossCareerView /></Can>
 * <Can permission="analytics:global"><GlobalDashboard /></Can>
 * <Can permission="pipelines:execute">
 *   {(allowed) => <Button disabled={!allowed}>Ejecutar</Button>}
 * </Can>
 */
export function Can(props: CanProps) {
  const { not = false, fallback = null, children } = props;
  const { user, isAuthenticated } = useAuth();

  if (!isAuthenticated || !user) {
    return renderResult(false, not, children, fallback);
  }

  const userRoles = user.roles;
  let allowed: boolean;

  if ('role' in props && props.role) {
    // ────────────────────────────────────────────────────────────
    // CLAVE: cuando `not` es true, verificar ROL EXACTO.
    // Sin esto, <Can not role="DIRECTOR"> ocultaría a TODOS
    // porque SUPERADMIN/RECTOR/DECANO incluyen DIRECTOR en jerarquía.
    // ────────────────────────────────────────────────────────────
    allowed = not
      ? userRoles.includes(props.role)  // exacto (para inversión)
      : hasRole(userRoles, props.role); // jerárquico (para permitir)
  } else if ('roles' in props && props.roles) {
    allowed = not
      ? props.roles.some((r) => userRoles.includes(r))
      : hasAnyRole(userRoles, props.roles);
  } else if ('permission' in props && props.permission) {
    allowed = hasPermission(userRoles, props.permission);
  } else if ('permissions' in props && props.permissions) {
    allowed = hasAnyPermission(userRoles, props.permissions);
  } else {
    allowed = false;
  }

  return renderResult(allowed, not, children, fallback);
}

function renderResult(
  allowed: boolean,
  not: boolean,
  children: CanChildren,
  fallback: React.ReactNode
): React.ReactNode {
  const effective = not ? !allowed : allowed;

  if (typeof children === 'function') {
    return <>{children(effective)}</>;
  }

  return effective ? <>{children}</> : <>{fallback}</>;
}
```

---

### [NEW] `libs/rbac/src/lib/useCan.ts`
Hook imperativo:

```typescript
'use client';

import type { DSSRole } from '@dss-monorepo/auth';
import { useAuth } from '@dss-monorepo/auth';
import type { DSSPermission } from './permission-map';
import { hasPermission, hasAnyPermission, resolvePermissions } from './permission-map';
import { hasRole, hasAnyRole } from './permissions';

interface UseCanRoleCheck { role: DSSRole }
interface UseCanRolesCheck { roles: DSSRole[] }
interface UseCanPermissionCheck { permission: DSSPermission }
interface UseCanPermissionsCheck { permissions: DSSPermission[] }

type UseCanCheck =
  | UseCanRoleCheck
  | UseCanRolesCheck
  | UseCanPermissionCheck
  | UseCanPermissionsCheck;

/**
 * Hook imperativo de autorización.
 *
 * @example
 * const canExecute = useCan({ permission: 'pipelines:execute' });
 * const isRector = useCan({ role: 'RECTOR' });
 */
export function useCan(check: UseCanCheck): boolean {
  const { user, isAuthenticated } = useAuth();
  if (!isAuthenticated || !user) return false;

  const userRoles = user.roles;

  if ('role' in check) return hasRole(userRoles, check.role);
  if ('roles' in check) return hasAnyRole(userRoles, check.roles);
  if ('permission' in check) return hasPermission(userRoles, check.permission);
  if ('permissions' in check) return hasAnyPermission(userRoles, check.permissions);

  return false;
}

/**
 * Hook que retorna todos los permisos efectivos del usuario.
 *
 * @example
 * const permissions = useMyPermissions();
 * // Set { 'analytics:read', 'analytics:career' }
 */
export function useMyPermissions(): Set<DSSPermission> {
  const { user } = useAuth();
  if (!user) return new Set();
  return resolvePermissions(user.roles);
}
```

---

### [NEW] `libs/rbac/src/server.ts`
Entry point server-safe — **cero dependencia de React**:

```typescript
/**
 * Sub-export server-safe de @dss-monorepo/rbac.
 *
 * Importar como: import { hasPermission } from '@dss-monorepo/rbac/server'
 *
 * Contiene SOLO funciones puras y constantes — sin React, sin hooks,
 * sin 'use client'. Diseñado para uso en:
 * - BFF API routes (apps/bff/src/app/api/)
 * - Edge middleware
 * - Server Components
 * - Unit tests
 */

// ─── Role-based (jerarquía) ─────────────────────────────────────
export {
  ROLE_HIERARCHY,
  ROLE_WEIGHT,
  hasRole,
  hasAnyRole,
  hasAllRoles,
  getHighestRole,
} from './lib/permissions';

// ─── Permission-based (granular) ────────────────────────────────
export {
  ROLE_PERMISSIONS,
  resolvePermissions,
  hasPermission,
  hasAnyPermission,
} from './lib/permission-map';
export type { DSSPermission } from './lib/permission-map';
```

---

### [MODIFY] `libs/rbac/src/lib/RoleGate.tsx` → Wrapper de `<Can>` (deprecated)

```tsx
'use client';

import type { DSSRole } from '@dss-monorepo/auth';
import { Can } from './Can';

interface RoleGateProps {
  roles: DSSRole[];
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

/**
 * @deprecated Usa <Can role="..." /> o <Can roles={[...]} /> en su lugar.
 */
export function RoleGate({ roles, children, fallback }: RoleGateProps) {
  return (
    <Can roles={roles} fallback={fallback}>
      {children}
    </Can>
  );
}
```

---

### [MODIFY] `libs/rbac/src/index.ts`
Exports client-side (incluye todo + React components):

```typescript
// ─── Permissions (role-based, puras) ────────────────────────────
export {
  ROLE_HIERARCHY,
  ROLE_WEIGHT,
  hasRole,
  hasAnyRole,
  hasAllRoles,
  getHighestRole,
} from './lib/permissions';

// ─── Permission Map (granular, puras) ───────────────────────────
export {
  ROLE_PERMISSIONS,
  resolvePermissions,
  hasPermission,
  hasAnyPermission,
} from './lib/permission-map';
export type { DSSPermission } from './lib/permission-map';

// ─── Components (client-only, React) ────────────────────────────
export { Can } from './lib/Can';
export type { CanProps } from './lib/Can';
export { RoleGate } from './lib/RoleGate'; // @deprecated

// ─── Hooks (client-only, React) ─────────────────────────────────
export { usePermission } from './lib/usePermission';
export { useCan, useMyPermissions } from './lib/useCan';
```

---

### [MODIFY] [package.json](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/rbac/package.json)
Añadir sub-export `./server`:

```json
{
  "name": "@dss-monorepo/rbac",
  "version": "0.0.1",
  "type": "module",
  "main": "./dist/index.js",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    "./package.json": "./package.json",
    ".": {
      "@dss-monorepo/source": "./src/index.ts",
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "default": "./dist/index.js"
    },
    "./server": {
      "@dss-monorepo/source": "./src/server.ts",
      "types": "./dist/server.d.ts",
      "import": "./dist/server.js",
      "default": "./dist/server.js"
    }
  }
}
```

---

### [MODIFY] [vite.config.mts](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/rbac/vite.config.mts)
Múltiples entry points para generar ambos bundles:

```typescript
build: {
  outDir: './dist',
  emptyOutDir: true,
  reportCompressedSize: true,
  commonjsOptions: {
    transformMixedEsModules: true,
  },
  lib: {
    // Múltiples entry points: index (client) + server
    entry: {
      index: 'src/index.ts',
      server: 'src/server.ts',
    },
    name: '@dss-monorepo/rbac',
    formats: ['es' as const],
  },
  rolldownOptions: {
    external: ['react', 'react-dom', 'react/jsx-runtime', '@dss-monorepo/auth'],
  },
},
```

---

## Diagrama: Flujo de Resolución de `<Can>` (con fix de `not`)

```mermaid
flowchart TD
    START["&lt;Can not role='DIRECTOR'&gt;"]
    AUTH["useAuth() → user.roles = ['DECANO']"]
    CHECK_NOT{"¿prop 'not'<br/>es true?"}
    EXACT{"¿'DECANO'.includes('DIRECTOR')?<br/>(exacto, sin jerarquía)"}
    HIER{"¿hasRole(['DECANO'], 'DIRECTOR')?<br/>(jerárquico)"}
    INVERT["Invertir: !false = true"]
    RENDER_YES["Render children ✅"]
    RENDER_NO["Render fallback ❌"]

    START --> AUTH
    AUTH --> CHECK_NOT
    CHECK_NOT -->|"Sí (not=true)"| EXACT
    CHECK_NOT -->|"No (not=false)"| HIER
    EXACT -->|"false (DECANO ≠ DIRECTOR)"| INVERT
    INVERT --> RENDER_YES
    HIER -->|"true (DECANO incluye DIRECTOR)"| RENDER_YES
```

---

## Tabla: Permisos por Rol

| Permiso | DIRECTOR | DECANO | RECTOR | SUPERADMIN |
|---------|:--------:|:------:|:------:|:----------:|
| `analytics:read` | ✅ | ✅ | ✅ | ✅ |
| `analytics:career` | ✅ | ✅ | ✅ | ✅ |
| `analytics:faculty` | ❌ | ✅ | ✅ | ✅ |
| `analytics:global` | ❌ | ❌ | ✅ | ✅ |
| `pipelines:read` | ❌ | ✅ | ✅ | ✅ |
| `pipelines:execute` | ❌ | ❌ | ❌ | ✅ |
| `connectors:read` | ❌ | ❌ | ✅ | ✅ |
| `connectors:write` | ❌ | ❌ | ❌ | ✅ |
| `users:read` | ❌ | ❌ | ❌ | ✅ |
| `users:write` | ❌ | ❌ | ❌ | ✅ |

---

## Resumen de Archivos

| Acción | Archivo | Descripción |
|--------|---------|-------------|
| **NEW** | `libs/rbac/src/lib/permission-map.ts` | Mapa de permisos + resolución |
| **NEW** | `libs/rbac/src/lib/Can.tsx` | Componente `<Can>` con fix de `not` |
| **NEW** | `libs/rbac/src/lib/useCan.ts` | Hooks `useCan()` + `useMyPermissions()` |
| **NEW** | `libs/rbac/src/server.ts` | Entry point server-safe (sin React) |
| **MOD** | `libs/rbac/src/lib/RoleGate.tsx` | Deprecar → wrapper de `<Can>` |
| **MOD** | `libs/rbac/src/index.ts` | Actualizar exports |
| **MOD** | `libs/rbac/package.json` | Sub-export `./server` |
| **MOD** | `libs/rbac/vite.config.mts` | Múltiples entry points |

---

## Relación con los Planes Anteriores

```mermaid
flowchart TB
    subgraph "Plan 1 — Issue #82"
        A1["libs/auth: AuthProvider, useAuth"]
        A2["libs/rbac: permissions.ts, RoleGate"]
    end

    subgraph "Plan 2 — BFF"
        B1["connectors/auth: JWT verify"]
        B2["BFF auth-guard → import rbac/server"]
    end

    subgraph "Plan 3 — Can (este)"
        C1["permission-map.ts<br/>DSSPermission, ROLE_PERMISSIONS"]
        C2["Can.tsx<br/>not sin jerarquía"]
        C3["useCan.ts + useMyPermissions"]
        C4["server.ts<br/>sub-export puro"]
    end

    A1 -->|"useAuth()"| C2
    A2 -->|"hasRole(), hasAnyRole()"| C2
    C1 -->|"resolvePermissions()"| C2
    C1 -->|"hasPermission()"| C3
    C4 -->|"import @dss-monorepo/rbac/server"| B2
    A2 -.->|"RoleGate se depreca"| C2
```

**Orden de implementación:** 1 (Issue #82) → 3 (Can) → 2 (BFF)
