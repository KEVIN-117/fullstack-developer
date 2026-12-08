# Plan: Integración de Auth/RBAC en el BFF

Este plan **complementa** el [plan anterior de Issue #82](file:///C:/Users/krodr/.gemini/antigravity/brain/8d777ffb-3550-42bd-8601-635a92da5aa0/implementation_plan.md) (libs/auth + libs/rbac para dashboards). Aquí diseñamos cómo el **BFF** actúa como gateway de seguridad entre los dashboards y los servicios backend.

---

## Arquitectura Objetivo

```mermaid
flowchart TB
    subgraph Browser
        AD["admin-portal :3001"]
        RD["rector-dashboard :3004"]
        DD["decano-dashboard :3002"]
        DirD["director-dashboard :3003"]
    end

    subgraph Auth["libs/auth (client-side)"]
        KC_JS["keycloak-js<br/>login + token mgmt"]
    end

    subgraph RBAC_LIB["libs/rbac (client-side)"]
        RG["RoleGate<br/>usePermission"]
    end

    subgraph BFF_APP["apps/bff :3006 (server-side)"]
        MW_BFF["middleware.ts<br/>JWT verification"]
        API["API Routes<br/>/api/auth/me<br/>/api/olap/*<br/>/api/predictions/*<br/>/api/etl/*"]
        RBAC_MW["RBAC Layer<br/>role-based filtering"]
    end

    subgraph Connectors["libs/connectors"]
        CA["connector-auth<br/>→ auth-service :8000"]
        CO["connector-olap<br/>→ olap-service"]
        CP["connector-prediction<br/>→ prediction-service"]
        CE["connector-etl<br/>→ etl-service"]
    end

    subgraph Backend["Backend Services"]
        AS["auth-service :8000"]
        OLAP["olap-service"]
        PRED["prediction-service"]
        ETL["etl-service"]
    end

    AD & RD & DD & DirD --> KC_JS
    AD & RD & DD & DirD --> RG
    AD & RD & DD & DirD -->|"Bearer JWT"| MW_BFF
    MW_BFF --> API
    API --> RBAC_MW
    RBAC_MW --> CA & CO & CP & CE
    CA --> AS
    CO --> OLAP
    CP --> PRED
    CE --> ETL
```

---

## El Problema: Module Boundaries

> [!CAUTION]
> **Conflicto de boundaries descubierto.** Las reglas actuales de Nx impiden que el BFF importe las librerías de auth/rbac directamente.

### Reglas actuales en [eslint.config.mjs](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/eslint.config.mjs):

```
type:bff  →  solo puede importar  →  type:connector, type:util
type:app  →  puede importar       →  type:feature, type:ui, type:data-access, type:domain, type:util
```

### Situación de las libs:

| Librería | Tags actuales | ¿BFF puede importar? |
|----------|--------------|---------------------|
| `@dss-monorepo/auth` | `type:util, type:data-access, scope:shared` | ⚠️ Parcial — `type:util` sí, `type:data-access` no |
| `@dss-monorepo/rbac` | `type:util, scope:shared` | ✅ Sí (es `type:util`) |
| `@dss-monorepo/connectors` | `type:connector, scope:infrastructure` | ✅ Sí |

### El dilema:
- `libs/auth` tiene `type:data-access` porque interactúa con un servicio externo (Keycloak) — esto es correcto arquitectónicamente
- Pero el BFF necesita validar tokens JWT server-side y obtener el perfil del usuario
- El BFF **no debería importar componentes React** (`AuthProvider`, `useAuth`) — esos son para el frontend

---

## Dos Alternativas

### Alternativa A — Connector de Auth (Recomendada ✅)

Crear un **connector específico para auth** (`libs/connectors/auth` o dentro del mismo `libs/connectors`) que encapsule la comunicación server-side con el auth-service. El BFF usa este connector, no `libs/auth`.

```mermaid
flowchart LR
    subgraph "Frontend (Browser)"
        APPS["Dashboard Apps"]
        AUTH["libs/auth<br/>type:data-access<br/>keycloak-js, AuthProvider"]
        RBAC["libs/rbac<br/>type:util<br/>RoleGate, usePermission"]
    end

    subgraph "Server (BFF)"
        BFF["apps/bff<br/>type:bff"]
        CONN_AUTH["libs/connectors → auth<br/>type:connector<br/>JWT verify, fetchProfile"]
        CONN_OLAP["libs/connectors → olap<br/>type:connector"]
    end

    APPS --> AUTH
    APPS --> RBAC
    APPS -->|"Bearer JWT"| BFF
    BFF --> CONN_AUTH
    BFF --> CONN_OLAP
```

**Ventajas:**
- ✅ Respeta 100% las module boundaries existentes
- ✅ Separación limpia: `libs/auth` = client-side (React), `connectors/auth` = server-side (Node.js)
- ✅ El connector puede validar JWT sin depender de `keycloak-js` (usa JWKS directamente)
- ✅ No requiere cambiar reglas de ESLint

**Desventajas:**
- ⚠️ Cierta duplicación de tipos (`DSSRole`, `AuthUser`) entre libs/auth y connectors
- ⚠️ Se necesita una lib `type:util` compartida para los tipos comunes

---

### Alternativa B — Relajar Boundaries

Modificar las reglas de ESLint para que `type:bff` también pueda importar `type:data-access`:

```javascript
// En eslint.config.mjs:
{
  sourceTag: 'type:bff',
  onlyDependOnLibsWithTags: ['type:connector', 'type:util', 'type:data-access'],
}
```

**Ventajas:**
- ✅ Más simple — el BFF importa directamente los tipos de `@dss-monorepo/auth`
- ✅ No hay duplicación de tipos

**Desventajas:**
- ❌ El BFF podría importar componentes React de auth (AuthProvider, useAuth) que no tienen sentido server-side
- ❌ Abre la puerta a que el BFF dependa de cualquier `data-access` (no solo auth)
- ❌ Viola el principio del README: "BFF → Connectors → External Systems"

---

## Propuesta: Alternativa A con tipos compartidos

La solución más limpia combina ambas ideas:

1. **Tipos compartidos** → Extraer `DSSRole`, `AuthUser` a un módulo `type:util` (dentro de `libs/auth` como sub-export)
2. **Connector de auth** → Nuevo módulo en `libs/connectors` que valida JWT server-side y consulta al auth-service
3. **BFF API routes** → Usa el connector para auth + los otros connectors para datos

```
libs/auth/src/lib/types.ts          ← tipo:util, importable por todos
libs/auth/src/lib/AuthProvider.tsx   ← tipo:data-access, solo frontend
libs/connectors/src/lib/auth/       ← tipo:connector, solo BFF
```

> [!IMPORTANT]
> **Decisión de diseño:** `libs/auth` ya tiene tag `type:util` además de `type:data-access`. Por las reglas de Nx, si un proyecto tiene **múltiples tags**, se evalúa cada uno independientemente. El BFF puede importar lo que sea `type:util` de `@dss-monorepo/auth` — eso incluye los tipos. Pero las reglas evalúan a nivel de **proyecto**, no de archivo, así que en la práctica el BFF podría importar cualquier export. La separación se aplica por convención + el connector como capa intermedia.

---

## Proposed Changes

### Componente A — Tipos compartidos (extraer de libs/auth)

Los tipos ya están en `libs/auth/src/lib/types.ts` (del plan anterior). Para que sean importables tanto por el frontend como por el BFF/connectors, los re-exportamos desde un sub-path:

#### [MODIFY] [package.json](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/auth/package.json)
Añadir un sub-export para tipos server-safe:

```json
{
  "exports": {
    "./package.json": "./package.json",
    ".": {
      "@dss-monorepo/source": "./src/index.ts",
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "default": "./dist/index.js"
    },
    "./types": {
      "@dss-monorepo/source": "./src/lib/types.ts",
      "types": "./dist/lib/types.d.ts",
      "import": "./dist/lib/types.js",
      "default": "./dist/lib/types.js"
    }
  }
}
```

Esto permite:
```typescript
// Frontend (apps de dashboard):
import { AuthProvider, useAuth } from '@dss-monorepo/auth';

// Server-side (connectors, BFF):
import type { DSSRole, AuthUser } from '@dss-monorepo/auth/types';
```

---

### Componente B — Auth Connector (Server-Side JWT)

Nuevo módulo dentro de `libs/connectors` que maneja la autenticación server-side. Usa el endpoint JWKS de Keycloak para validar JWTs sin depender de `keycloak-js`.

#### [NEW] `libs/connectors/src/lib/auth/jwt-verifier.ts`
Verificación de JWT server-side usando el JWK Set de Keycloak:

```typescript
import { jwtVerify, createRemoteJWKSet } from 'jose';
import type { DSSRole } from '@dss-monorepo/auth/types';

interface JWTPayload {
  sub: string;
  preferred_username: string;
  email: string;
  given_name: string;
  family_name: string;
  realm_access?: { roles: string[] };
  resource_access?: Record<string, { roles: string[] }>;
}

const DSS_ROLES = new Set<string>(['SUPERADMIN', 'RECTOR', 'DECANO', 'DIRECTOR']);

let jwks: ReturnType<typeof createRemoteJWKSet> | null = null;

function getJWKS(keycloakUrl: string, realm: string) {
  if (!jwks) {
    const url = new URL(`/realms/${realm}/protocol/openid-connect/certs`, keycloakUrl);
    jwks = createRemoteJWKSet(url);
  }
  return jwks;
}

/**
 * Verifica un JWT de Keycloak server-side.
 * Valida la firma contra el JWK Set, verifica issuer y expiration.
 *
 * @returns El payload decodificado con roles DSS filtrados
 * @throws Si el token es inválido o expirado
 */
export async function verifyKeycloakJWT(
  token: string,
  keycloakUrl: string,
  realm: string
): Promise<{ payload: JWTPayload; roles: DSSRole[] }> {
  const JWKS = getJWKS(keycloakUrl, realm);
  const issuer = `${keycloakUrl}/realms/${realm}`;

  const { payload } = await jwtVerify(token, JWKS, {
    issuer,
  });

  const jwtPayload = payload as unknown as JWTPayload;

  // Extraer roles DSS
  const realmRoles = jwtPayload.realm_access?.roles ?? [];
  const clientRoles = jwtPayload.resource_access?.['uatf-auth-service']?.roles ?? [];
  const allRoles = [...new Set([...realmRoles, ...clientRoles])];
  const dssRoles = allRoles.filter((r) => DSS_ROLES.has(r)) as DSSRole[];

  return { payload: jwtPayload, roles: dssRoles };
}
```

#### [NEW] `libs/connectors/src/lib/auth/auth-service-client.ts`
Client HTTP para comunicarse con el auth-service desde el server:

```typescript
import type { AuthUser } from '@dss-monorepo/auth/types';

/**
 * Obtiene el perfil enriquecido del usuario desde el auth-service.
 * Se usa desde el BFF (server-side) para obtener academicContexts
 * (careerId, facultyId) necesarios para filtrar queries OLAP.
 */
export async function fetchUserProfile(
  authServiceUrl: string,
  bearerToken: string
): Promise<AuthUser> {
  const response = await fetch(`${authServiceUrl}/api/v1/auth/me`, {
    headers: {
      Authorization: `Bearer ${bearerToken}`,
      'Content-Type': 'application/json',
    },
  });

  if (!response.ok) {
    throw new Error(`auth-service /me failed: ${response.status}`);
  }

  return response.json();
}
```

#### [NEW] `libs/connectors/src/lib/auth/index.ts`
```typescript
export { verifyKeycloakJWT } from './jwt-verifier';
export { fetchUserProfile } from './auth-service-client';
```

#### [MODIFY] [index.ts](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/connectors/src/index.ts)
```typescript
// Antes: export * from './lib/connectors';
// Después:
export * from './lib/auth';
// Futuros: export * from './lib/olap';
// Futuros: export * from './lib/prediction';
```

#### [MODIFY] [package.json](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/connectors/package.json)
Añadir dependencia de `jose` (librería de JWT para server-side, sin deps nativas):

```json
{
  "dependencies": {
    "jose": "^6.0.0"
  }
}
```

O instalar en root: `bun add jose`

---

### Componente C — BFF API Routes

El BFF es una app Next.js que **solo expone API Routes** (Route Handlers del App Router). Los dashboards llaman al BFF con el Bearer token, y el BFF:

1. **Verifica** el JWT server-side (vía connector-auth)
2. **Obtiene** el perfil del usuario (roles, academicContexts)
3. **Filtra** los datos según RBAC
4. **Agrega** datos de múltiples fuentes (olap, prediction, etl)

---

#### [NEW] `apps/bff/src/app/api/_lib/auth-guard.ts`
Helper compartido para todas las API routes del BFF:

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { verifyKeycloakJWT, fetchUserProfile } from '@dss-monorepo/connectors';
import type { DSSRole, AuthUser } from '@dss-monorepo/auth/types';
import { hasAnyRole, hasPermission } from '@dss-monorepo/rbac/server';
import type { DSSPermission } from '@dss-monorepo/rbac/server';

const KEYCLOAK_URL = process.env.KEYCLOAK_URL!;
const KEYCLOAK_REALM = process.env.KEYCLOAK_REALM!;
const AUTH_SERVICE_URL = process.env.AUTH_SERVICE_URL!;

export interface AuthenticatedRequest {
  user: AuthUser;
  roles: DSSRole[];
  token: string;
}

/**
 * Extrae y verifica el Bearer token de la request.
 * Si es válido, devuelve el usuario autenticado con sus roles y contexto académico.
 * Si no, devuelve un NextResponse con el error apropiado.
 */
export async function authenticateRequest(
  request: NextRequest
): Promise<AuthenticatedRequest | NextResponse> {
  const authHeader = request.headers.get('Authorization');
  if (!authHeader?.startsWith('Bearer ')) {
    return NextResponse.json(
      { error: 'Missing or invalid Authorization header' },
      { status: 401 }
    );
  }

  const token = authHeader.slice(7);

  try {
    const { roles } = await verifyKeycloakJWT(token, KEYCLOAK_URL, KEYCLOAK_REALM);
    const user = await fetchUserProfile(AUTH_SERVICE_URL, token);

    return { user: { ...user, roles }, roles, token };
  } catch (error) {
    console.error('[BFF auth-guard] Token verification failed:', error);
    return NextResponse.json(
      { error: 'Invalid or expired token' },
      { status: 401 }
    );
  }
}

/**
 * Verifica que el usuario tenga al menos uno de los roles requeridos.
 * Usa hasAnyRole de @dss-monorepo/rbac/server (con jerarquía).
 *
 * ⚠️ Prefiere requirePermission() para checks granulares.
 */
export function requireRoles(
  auth: AuthenticatedRequest,
  required: DSSRole[]
): NextResponse | null {
  // Importado desde @dss-monorepo/rbac/server — UNA fuente de verdad
  if (!hasAnyRole(auth.roles, required)) {
    return NextResponse.json(
      { error: 'Insufficient permissions', requiredRoles: required },
      { status: 403 }
    );
  }
  return null;
}

/**
 * Verifica que el usuario tenga el permiso granular requerido.
 * Los permisos se resuelven desde los roles vía ROLE_PERMISSIONS.
 *
 * @example
 * const check = requirePermission(auth, 'analytics:global');
 * if (check) return check; // 403
 */
export function requirePermission(
  auth: AuthenticatedRequest,
  permission: DSSPermission
): NextResponse | null {
  if (!hasPermission(auth.roles, permission)) {
    return NextResponse.json(
      { error: 'Insufficient permissions', requiredPermission: permission },
      { status: 403 }
    );
  }
  return null;
}
```

---

#### [NEW] `apps/bff/src/app/api/auth/me/route.ts`
Proxy del perfil de usuario — el dashboard obtiene su perfil vía BFF:

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { authenticateRequest } from '../../_lib/auth-guard';

/**
 * GET /api/auth/me
 *
 * Proxy al auth-service. El dashboard llama aquí en lugar de directamente
 * al auth-service, permitiendo que el BFF agregue información adicional
 * o transforme la respuesta en el futuro.
 */
export async function GET(request: NextRequest) {
  const auth = await authenticateRequest(request);
  if (auth instanceof NextResponse) return auth;

  return NextResponse.json({
    user: auth.user,
    roles: auth.roles,
  });
}
```

---

#### [NEW] `apps/bff/src/app/api/olap/query/route.ts`
Ejemplo de endpoint OLAP protegido con RBAC y filtrado por contexto académico:

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { authenticateRequest, requirePermission } from '../../_lib/auth-guard';
import { hasPermission } from '@dss-monorepo/rbac/server';

/**
 * POST /api/olap/query
 *
 * Ejecuta una consulta OLAP contra Mondrian, filtrada automáticamente
 * por el contexto académico del usuario (carrera/facultad).
 */
export async function POST(request: NextRequest) {
  // 1. Autenticar
  const auth = await authenticateRequest(request);
  if (auth instanceof NextResponse) return auth;

  // 2. Verificar permiso granular (en lugar de listar 4 roles)
  const permCheck = requirePermission(auth, 'analytics:read');
  if (permCheck) return permCheck;

  // 3. Extraer contexto académico para filtrado
  const { academicContexts } = auth.user;
  const body = await request.json();

  // 4. Segregación de datos basada en permisos granulares
  let dataFilter = {};
  if (hasPermission(auth.roles, 'analytics:global')) {
    // RECTOR/SUPERADMIN: acceso total, sin filtros
    dataFilter = {};
  } else if (hasPermission(auth.roles, 'analytics:faculty')) {
    // DECANO: filtrar por facultyId
    const facultyIds = academicContexts
      ?.filter((ctx) => ctx.facultyId)
      .map((ctx) => ctx.facultyId);
    dataFilter = { facultyIds };
  } else if (hasPermission(auth.roles, 'analytics:career')) {
    // DIRECTOR: filtrar por careerId
    const careerIds = academicContexts
      ?.filter((ctx) => ctx.careerId)
      .map((ctx) => ctx.careerId);
    dataFilter = { careerIds };
  }

  // 5. Llamar al servicio OLAP con filtros (futuro: via connector-olap)
  // const result = await olapConnector.query({ ...body, filters: dataFilter });

  return NextResponse.json({
    message: 'OLAP query endpoint ready',
    appliedFilters: dataFilter,
    userRole: auth.roles,
  });
}
```

---

#### [NEW] `apps/bff/src/middleware.ts`
Middleware del BFF para verificación rápida de token en todas las API routes:

```typescript
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

/**
 * Middleware del BFF.
 * Verifica presencia del Bearer token antes de llegar a las API routes.
 * La validación completa del JWT se hace en auth-guard.ts.
 */
export function middleware(request: NextRequest) {
  // Solo aplicar a API routes
  if (!request.nextUrl.pathname.startsWith('/api')) {
    return NextResponse.next();
  }

  // Verificar presencia del Authorization header
  const authHeader = request.headers.get('Authorization');
  if (!authHeader?.startsWith('Bearer ')) {
    return NextResponse.json(
      { error: 'Authorization header required' },
      { status: 401 }
    );
  }

  // El token será validado completamente en auth-guard.ts
  return NextResponse.next();
}

export const config = {
  matcher: ['/api/:path*'],
};
```

---

#### [MODIFY] `apps/bff/.env` — Variables de entorno server-side

```bash
BFF_PORT=3006

# ── Keycloak (server-side, docker network) ─────────
KEYCLOAK_URL=http://localhost:8080
KEYCLOAK_REALM=uatf-dss-realm

# ── Auth Service (server-side) ─────────────────────
AUTH_SERVICE_URL=http://localhost:8000

# ── OLAP Service (futuro) ──────────────────────────
# OLAP_SERVICE_URL=http://localhost:xxxx

# ── Prediction Service (futuro) ────────────────────
# PREDICTION_SERVICE_URL=http://localhost:xxxx
```

> [!NOTE]
> Las variables del BFF son **server-side** (sin `NEXT_PUBLIC_` prefix) porque el BFF nunca expone JavaScript al browser. Solo procesa requests HTTP en Route Handlers.

---

### Componente D — Dashboard → BFF Communication

Los dashboards necesitan un helper para hacer requests al BFF con el Bearer token.

#### [NEW] `libs/auth/src/lib/bff-client.ts`
Client HTTP para que los dashboards llamen al BFF:

```typescript
'use client';

import { getKeycloak } from './keycloak';

const TOKEN_REFRESH_MARGIN = 60;

/**
 * Realiza una request autenticada al BFF.
 * Automáticamente obtiene/renueva el token de Keycloak
 * y lo envía como Bearer en el Authorization header.
 *
 * @example
 * const data = await bffFetch('/api/olap/query', {
 *   method: 'POST',
 *   body: JSON.stringify({ cube: 'rendimiento', measures: ['promedio'] }),
 * });
 */
export async function bffFetch<T = unknown>(
  path: string,
  options: RequestInit = {}
): Promise<T> {
  const bffUrl = process.env.NEXT_PUBLIC_BFF_URL;
  if (!bffUrl) throw new Error('NEXT_PUBLIC_BFF_URL not configured');

  // Obtener token fresco
  const kc = getKeycloak();
  await kc.updateToken(TOKEN_REFRESH_MARGIN);
  const token = kc.token;

  if (!token) throw new Error('No authentication token available');

  const response = await fetch(`${bffUrl}${path}`, {
    ...options,
    headers: {
      ...options.headers,
      Authorization: `Bearer ${token}`,
      'Content-Type': 'application/json',
    },
  });

  if (!response.ok) {
    const error = await response.json().catch(() => ({}));
    throw new Error(error.error || `BFF request failed: ${response.status}`);
  }

  return response.json();
}
```

Añadir al export de `libs/auth/src/index.ts`:
```typescript
export { bffFetch } from './lib/bff-client';
```

---

## Flujo Completo: Dashboard → BFF → Backend

```mermaid
sequenceDiagram
    participant D as Dashboard App
    participant KC_JS as keycloak-js<br/>(libs/auth)
    participant BFF as BFF :3006<br/>(middleware + routes)
    participant JV as connector-auth<br/>(jose JWT verify)
    participant RBAC as rbac/server<br/>(hasPermission)
    participant AS as auth-service :8000
    participant KC as Keycloak :8080
    participant OLAP as olap-service

    Note over D: Usuario ya autenticado con Keycloak

    D->>KC_JS: bffFetch('/api/olap/query', { body })
    KC_JS->>KC_JS: updateToken(60s margin)
    KC_JS->>D: Bearer token

    D->>BFF: POST /api/olap/query<br/>Authorization: Bearer <token>

    BFF->>BFF: middleware.ts: ¿Tiene Authorization header?

    BFF->>JV: verifyKeycloakJWT(token)
    JV->>KC: GET /realms/.../certs (JWKS, cached)
    JV->>JV: Verify signature + expiry
    JV-->>BFF: { payload, roles: ['DIRECTOR'] }

    BFF->>AS: fetchUserProfile(token)
    AS-->>BFF: { academicContexts: [{careerId: 5}] }

    BFF->>RBAC: requirePermission('analytics:read')
    RBAC->>RBAC: resolvePermissions(['DIRECTOR'])<br/>→ Set { analytics:read, analytics:career }
    RBAC-->>BFF: ✅ tiene analytics:read

    BFF->>RBAC: hasPermission(roles, 'analytics:career')
    RBAC-->>BFF: true → filtrar por careerId

    BFF->>OLAP: Query con filtro careerId=5
    OLAP-->>BFF: Datos filtrados

    BFF-->>D: Response JSON (datos del DIRECTOR)
```

---

## Cambios en Module Boundaries

#### [MODIFY] [project.json](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/apps/bff/project.json)
Actualizar scope del BFF (actualmente `scope:shared`, debería ser `scope:infrastructure` según el README):

```json
{
  "name": "@dss-monorepo/bff",
  "tags": ["type:bff", "scope:shared"]
}
```

> [!NOTE]
> Dejamos `scope:shared` porque `scope:infrastructure` solo puede importar `scope:infrastructure` y `scope:shared`, y los connectors son `scope:infrastructure`. El BFF con `scope:shared` puede importar libs `scope:shared` (como los tipos de auth). Si se cambia a `scope:infrastructure`, sigue siendo compatible porque `scope:infrastructure → scope:infrastructure, scope:shared`.

#### [MODIFY] [project.json](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/connectors/project.json)
Verificar/actualizar tags:

```json
{
  "name": "@dss-monorepo/connectors",
  "tags": ["type:connector", "scope:infrastructure"]
}
```

**No se necesita modificar las reglas de ESLint.** La cadena de dependencias es:
```
BFF (type:bff) → Connectors (type:connector)      → ✅ permitido
BFF (type:bff) → Auth types (type:util)            → ✅ permitido
BFF (type:bff) → RBAC/server (type:util)           → ✅ permitido (funciones puras, sin React)
```

> [!TIP]
> El sub-export `@dss-monorepo/rbac/server` (del [plan Can](file:///C:/Users/krodr/.gemini/antigravity/brain/8d777ffb-3550-42bd-8601-635a92da5aa0/can_component_plan.md)) es clave aquí: permite que el BFF importe `hasRole`, `hasPermission`, `ROLE_HIERARCHY` y `ROLE_PERMISSIONS` desde una **única fuente de verdad**, sin duplicar código ni importar componentes React.

---

## Resumen de Archivos Nuevos (BFF)

| Acción | Archivo | Descripción |
|--------|---------|-------------|
| **NEW** | `libs/connectors/src/lib/auth/jwt-verifier.ts` | Verificación JWT server-side con `jose` |
| **NEW** | `libs/connectors/src/lib/auth/auth-service-client.ts` | HTTP client para auth-service |
| **NEW** | `libs/connectors/src/lib/auth/index.ts` | Re-exports del connector |
| **NEW** | `libs/auth/src/lib/bff-client.ts` | `bffFetch()` helper para dashboards |
| **NEW** | `apps/bff/src/app/api/_lib/auth-guard.ts` | Guard de autenticación/RBAC |
| **NEW** | `apps/bff/src/app/api/auth/me/route.ts` | Proxy de perfil de usuario |
| **NEW** | `apps/bff/src/app/api/olap/query/route.ts` | Endpoint OLAP con RBAC |
| **NEW** | `apps/bff/src/middleware.ts` | Middleware de verificación de token |
| **MOD** | `libs/connectors/src/index.ts` | Re-export del connector auth |
| **MOD** | `libs/auth/src/index.ts` | Añadir bffFetch export |
| **MOD** | `libs/auth/package.json` | Sub-export `./types` |
| **MOD** | `apps/bff/.env` | Variables server-side |
| **MOD** | `apps/*/.env` | Añadir `NEXT_PUBLIC_BFF_URL` |
| **ADD** | Root `package.json` | Dependencia `jose ^6.0.0` |

---

## Relación entre los 3 Planes

```mermaid
flowchart TB
    subgraph "Plan 1 — Issue #82"
        A1["libs/auth<br/>AuthProvider, useAuth, types<br/>keycloak-js"]
        A2["libs/rbac<br/>permissions.ts, RoleGate"]
    end

    subgraph "Plan 2 — Can"
        C1["libs/rbac<br/>Can.tsx, useCan, permission-map"]
        C2["libs/rbac/server<br/>hasPermission, ROLE_PERMISSIONS<br/>(sin React)"]
    end

    subgraph "Plan 3 — BFF (este)"
        B1["libs/connectors/auth<br/>jwt-verifier (jose)<br/>auth-service-client"]
        B2["libs/auth/bff-client<br/>bffFetch() helper"]
        B3["apps/bff API routes<br/>auth-guard → import rbac/server"]
    end

    A1 -->|"tipos compartidos"| B1
    A1 -->|"token management"| B2
    A2 -->|"base de permisos"| C1
    C2 -->|"import @dss-monorepo/rbac/server"| B3
    B2 -->|"Bearer JWT"| B3
    B3 -->|"usa"| B1
```

**Orden de implementación:**
1. ✅ Plan Issue #82 (libs/auth + libs/rbac básico + dashboards)
2. ✅ Plan Can (permisos granulares + `<Can>` + sub-export `/server`)
3. 🔜 Plan BFF (connectors/auth + BFF routes + rbac/server)

---

## Verification Plan

### Automated Tests
```bash
# Unit test del JWT verifier (mock JWKS)
bun nx test @dss-monorepo/connectors

# Unit test del auth-guard
bun nx test @dss-monorepo/bff

# Type check completo
bun nx run-many -t typecheck

# Lint boundaries
bun nx run-many -t lint
```

### Manual Verification
1. Levantar `docker compose up keycloak auth-service-db auth-service`
2. Obtener un token de Keycloak vía curl o postman
3. `bun nx dev bff`
4. `curl -H "Authorization: Bearer <token>" http://localhost:3006/api/auth/me` → debe devolver perfil
5. `curl http://localhost:3006/api/auth/me` → debe devolver 401
6. Desde admin-portal: `bffFetch('/api/auth/me')` → debe funcionar con token auto-gestionado
