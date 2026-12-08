# Issue #82 — Librería compartida de Autenticación con Keycloak

Implementación de la **Fase 3** del roadmap del monorepo y la **Issue #82**: crear `@dss-monorepo/auth` como librería centralizada de autenticación OIDC contra Keycloak, junto con `@dss-monorepo/rbac` para control de acceso por roles.

---

## Mapeo Issue #82 → Implementación

> [!IMPORTANT]
> **Decisión arquitectónica: `keycloak-js` en lugar de `NextAuth`.**
> La issue solicita NextAuth (Auth.js), pero tras analizar la infraestructura existente, usaremos **`keycloak-js` v26.7** directo. Motivo:
> - El client `uatf-dss-spa` ya está configurado como **public client** (`publicClient: true`) con Authorization Code + PKCE — NextAuth requeriría un client **confidencial** con `client_secret`, lo que obligaría a reconfigurar Keycloak o crear un nuevo client
> - NextAuth impone una capa server-side de sesiones (cookies, callbacks, adapter) que duplicaría la responsabilidad del `auth-service` Spring Boot existente
> - `keycloak-js` da control nativo del token lifecycle (auto-refresh, silent SSO, logout con back-channel) sin capas intermedias
> - Todos los requerimientos funcionales de la issue (roles, Bearer token, Provider, Hook tipado) se cumplen igualmente con `keycloak-js`

| Req. Issue #82 | Solución con `keycloak-js` | Estado |
|---|---|---|
| **R1** — Crear lib `@dss/auth` con tags `type:data-access, scope:shared` | La lib `@dss-monorepo/auth` ya existe como scaffold vacío con tags correctos | ✅ Reutilizamos |
| **R2** — Configurar provider OIDC con variables de entorno | Singleton `keycloak-js` con `NEXT_PUBLIC_KEYCLOAK_URL/REALM/CLIENT_ID` | ✅ Equivalente |
| **R3** — Extraer roles de `realm_access.roles` e inyectar en sesión + guardar `access_token` | `extractRoles()` lee `realmAccess.roles` + `resourceAccess`, `AuthProvider` expone `token` y `user.roles` | ✅ Equivalente |
| **R4** — Exportar `DssAuthProvider` + `useDssSession()` tipado | Exportamos `AuthProvider` + `useAuth()` con tipado fuerte (`AuthUser`, `DSSRole`) | ✅ Equivalente |
| **Criterio** — Ninguna app importa `next-auth` | Ninguna app importa `keycloak-js` directamente — todo pasa por `@dss-monorepo/auth` | ✅ Cumplido |

---

## Decisiones Resueltas

| Pregunta | Decisión |
|----------|----------|
| ¿Librería de auth? | `keycloak-js` directo (no NextAuth) |
| ¿Redirect URIs? | Traefik reverse proxy (un solo origen) |
| ¿CORS del auth-service? | Actualizar para todos los puertos de desarrollo |
| ¿Modo de auth en apps? | `login-required` en todas las apps |
| ¿docs-portal? | También `login-required` (sistema interno UATF) |

---

## Comparación: Realm JSON vs. Traefik Gateway

| Aspecto | Actualizar Realm JSON | Configurar Traefik Gateway |
|---------|----------------------|---------------------------|
| **Qué implica** | Añadir `localhost:3001-3006` a `redirectUris` y `webOrigins` del client `uatf-dss-spa` | Configurar Traefik como reverse proxy, ruteando `dss.localhost/admin` → `:3001`, `dss.localhost/rector` → `:3004`, etc. |
| **Complejidad de setup** | 🟢 Trivial — editar 2 arrays en un JSON | 🟡 Media — crear `traefik.yml`, labels Docker, configurar path-stripping |
| **Desarrollo local** | 🟢 Funciona inmediato — cada app en su puerto | 🟡 Requiere levantar Traefik (`docker compose up gateway`) |
| **Seguridad** | 🟡 Múltiples orígenes permitidos en CORS | 🟢 Un solo origen (`dss.localhost`), CORS simplificado |
| **Producción** | 🔴 No escalable — URIs hardcodeados por entorno | 🟢 Patrón correcto — un dominio, rutas por path |
| **Cookies/sesión** | 🟡 Cada puerto tiene su propio origin → cookies no compartidas entre apps | 🟢 Mismo origin → cookies compartibles si se necesita SSO entre apps |
| **Hot reload / DX** | 🟢 `bun nx dev app` funciona directamente | 🟡 Necesita proxy corriendo + posible conflicto con HMR WebSocket |
| **Mantenimiento** | 🔴 Crece linealmente con cada nueva app/puerto | 🟢 Solo añadir una ruta en la config de Traefik |

> [!TIP]
> **Recomendación: enfoque dual.**
> 1. **Desarrollo**: Actualizar Realm JSON con todos los puertos (setup inmediato, sin dependencia de Docker)
> 2. **Staging/Producción**: Traefik gateway como punto único de entrada
>
> Ambos son compatibles — el client Keycloak acepta múltiples redirect URIs simultáneamente.

---

## Contexto del Sistema

```mermaid
flowchart TB
    subgraph IDP["Identity Provider"]
        KC["Keycloak 26.7<br/>Realm: uatf-dss-realm<br/>:8080"]
    end

    subgraph AuthSvc["Auth Service - Spring Boot 3.3"]
        AS["REST API :8000<br/>POST /api/v1/auth/sync<br/>GET /api/v1/auth/me<br/>GET /api/v1/users"]
    end

    subgraph Webhook["Keycloak Webhook SPI"]
        WH["uatf-keycloak-webhook.jar<br/>USER_CREATED / USER_UPDATED"]
    end

    subgraph GW["Traefik Gateway"]
        TF["Reverse Proxy :80/:443<br/>dss.localhost/*"]
    end

    subgraph Monorepo["Nx 23 Monorepo"]
        AP["admin-portal :3001<br/>scope:admin"]
        RD["rector-dashboard :3004<br/>scope:rector"]
        DD["decano-dashboard :3002<br/>scope:decano"]
        DirD["director-dashboard :3003<br/>scope:director"]
        BFF["bff :3006<br/>scope:shared"]
        AUTH["libs/auth ← IMPLEMENTAR"]
        RBAC["libs/rbac ← IMPLEMENTAR"]
    end

    KC -->|"Admin Events"| WH
    WH -->|"POST /sync"| AS
    KC -.->|"OIDC / JWT RS256"| AUTH
    AUTH -->|"GET /me"| AS
    AP & RD & DD & DirD -->|"consume"| AUTH
    AP & RD & DD & DirD -->|"consume"| RBAC
    TF -->|"route"| AP & RD & DD & DirD & BFF
    BFF -->|"Bearer JWT"| AS
```

---

## Proposed Changes

### Componente 1 — `libs/auth` (Core de Autenticación)

Reemplazar el scaffold vacío con la librería compartida que centraliza toda la interacción con Keycloak y el auth-service. **Ninguna app importará `keycloak-js` directamente.**

---

#### [DELETE] [auth.tsx](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/auth/src/lib/auth.tsx)
Eliminar placeholder scaffold.

#### [DELETE] [auth.spec.tsx](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/auth/src/lib/auth.spec.tsx)
Eliminar test del placeholder.

---

#### [NEW] `libs/auth/src/lib/types.ts`
Tipos TypeScript centrales, alineados con el modelo del auth-service y los roles del realm Keycloak:

```typescript
// ─── Roles del DSS ──────────────────────────────────────────────
/**
 * Roles definidos en el realm uatf-dss-realm de Keycloak.
 * Jerarquía: SUPERADMIN > RECTOR > DECANO > DIRECTOR
 */
export type DSSRole = 'SUPERADMIN' | 'RECTOR' | 'DECANO' | 'DIRECTOR';

// ─── Usuario autenticado ────────────────────────────────────────
/**
 * Perfil enriquecido del usuario.
 * Combina datos del JWT de Keycloak + GET /api/v1/auth/me del auth-service.
 *
 * Cumple Issue #82 R3: roles extraídos de realm_access.roles
 * y access_token disponible vía getToken().
 */
export interface AuthUser {
  id: number;
  keycloakId: string;
  username: string;
  email: string;
  firstName: string;
  lastName: string;
  roles: DSSRole[];
  careerId: number | null;   // DIRECTOR — filtra datos por carrera
  facultyId: number | null;  // DECANO — filtra datos por facultad
  isActive: boolean;
}

// ─── Estado global de autenticación ─────────────────────────────
export interface AuthState {
  isAuthenticated: boolean;
  isLoading: boolean;
  user: AuthUser | null;
  token: string | null;
  error: string | null;
}

// ─── Acciones del provider ──────────────────────────────────────
export interface AuthActions {
  /** Inicia el flujo de login con Keycloak */
  login: () => void;
  /** Cierra sesión en Keycloak y limpia estado local */
  logout: () => void;
  /**
   * Obtiene un access_token válido (renovado si es necesario).
   * Úsalo para headers Authorization: Bearer <token>.
   * Cumple Issue #82 R3: "guardar el access_token crudo para el BFF"
   */
  getToken: () => Promise<string | undefined>;
}

// ─── Configuración Keycloak ─────────────────────────────────────
export interface KeycloakConfig {
  url: string;
  realm: string;
  clientId: string;
}
```

---

#### [NEW] `libs/auth/src/lib/keycloak.ts`
Singleton del client Keycloak OIDC. Encapsula `keycloak-js` para que ninguna app lo importe directamente (Issue #82 criterio de aceptación):

```typescript
import Keycloak from 'keycloak-js';
import type { KeycloakConfig } from './types';

let instance: Keycloak | null = null;

/**
 * Retorna la instancia singleton de Keycloak.
 * Se crea lazy en el browser, nunca en el servidor.
 */
export function getKeycloak(config?: KeycloakConfig): Keycloak {
  if (typeof window === 'undefined') {
    throw new Error('Keycloak can only be initialized in the browser');
  }

  if (!instance) {
    if (!config) {
      throw new Error('KeycloakConfig is required for first initialization');
    }
    instance = new Keycloak({
      url: config.url,
      realm: config.realm,
      clientId: config.clientId,
    });
  }

  return instance;
}

/**
 * Extrae los roles DSS del token decodificado de Keycloak.
 *
 * Issue #82 R3: "El JWT de Keycloak incluye roles anidados bajo
 * realm_access.roles. Se debe extraer los roles del token."
 *
 * También extrae de resource_access.uatf-auth-service.roles
 * (roles composite del client, configurados en el realm).
 */
export function extractRoles(keycloak: Keycloak): string[] {
  const realmRoles = keycloak.realmAccess?.roles ?? [];
  const clientRoles =
    keycloak.resourceAccess?.['uatf-auth-service']?.roles ?? [];
  return [...new Set([...realmRoles, ...clientRoles])];
}

/** Roles DSS válidos para filtrar roles de sistema de Keycloak */
const DSS_ROLES = new Set(['SUPERADMIN', 'RECTOR', 'DECANO', 'DIRECTOR']);

/** Filtra solo los roles DSS válidos (ignora default-roles, offline_access, etc.) */
export function filterDSSRoles(roles: string[]): string[] {
  return roles.filter((r) => DSS_ROLES.has(r));
}
```

---

#### [NEW] `libs/auth/src/lib/auth-api.ts`
Client HTTP para el auth-service REST API:

```typescript
import type { AuthUser } from './types';

/**
 * Obtiene el perfil enriquecido del usuario autenticado desde el auth-service.
 * Endpoint: GET /api/v1/auth/me
 *
 * El auth-service valida el JWT contra el JWK Set de Keycloak y retorna:
 * - Datos de usuario (id, username, email, firstName, lastName)
 * - careerId / facultyId (para segregación de datos por rol)
 * - isActive
 *
 * Response wrapper: { status, message, data: UserResponse, errors }
 */
export async function fetchCurrentUser(
  authServiceUrl: string,
  token: string
): Promise<AuthUser> {
  const response = await fetch(`${authServiceUrl}/api/v1/auth/me`, {
    headers: {
      Authorization: `Bearer ${token}`,
      'Content-Type': 'application/json',
    },
  });

  if (!response.ok) {
    throw new Error(
      `Failed to fetch user profile: ${response.status} ${response.statusText}`
    );
  }

  const body = await response.json();
  return body.data as AuthUser;
}
```

---

#### [NEW] `libs/auth/src/lib/AuthProvider.tsx`
Context Provider central. Equivale al `DssAuthProvider` / `SessionProvider` solicitado en la Issue #82 R4:

```tsx
'use client';

import {
  createContext,
  useCallback,
  useContext,
  useEffect,
  useMemo,
  useRef,
  useState,
} from 'react';
import type { AuthState, AuthActions, AuthUser, DSSRole } from './types';
import { getKeycloak, extractRoles, filterDSSRoles } from './keycloak';
import { fetchCurrentUser } from './auth-api';

// ─── Contexto ───────────────────────────────────────────────────
type AuthContextValue = AuthState & AuthActions;

const AuthContext = createContext<AuthContextValue | null>(null);

// ─── Props ──────────────────────────────────────────────────────
interface AuthProviderProps {
  children: React.ReactNode;
  keycloakUrl: string;
  realm: string;
  clientId: string;
  authServiceUrl: string;
}

/** Renueva el token 60 segundos antes de expiración */
const TOKEN_REFRESH_MARGIN_SECONDS = 60;
/** Intervalo de verificación de refresh (30s) */
const REFRESH_CHECK_INTERVAL_MS = 30_000;

/**
 * Provider central de autenticación.
 *
 * Issue #82 R4: "Exportar DssAuthProvider que envuelve la sesión"
 * Todas las apps envuelven su layout con este Provider.
 * Modo forzado: login-required (redirige a Keycloak inmediatamente).
 */
export function AuthProvider({
  children,
  keycloakUrl,
  realm,
  clientId,
  authServiceUrl,
}: AuthProviderProps) {
  const [state, setState] = useState<AuthState>({
    isAuthenticated: false,
    isLoading: true,
    user: null,
    token: null,
    error: null,
  });

  const refreshIntervalRef = useRef<ReturnType<typeof setInterval> | null>(null);
  const initRef = useRef(false);

  // ─── Inicialización ─────────────────────────────────────────
  useEffect(() => {
    if (initRef.current) return;
    initRef.current = true;

    const keycloak = getKeycloak({ url: keycloakUrl, realm, clientId });

    keycloak
      .init({
        onLoad: 'login-required',
        pkceMethod: 'S256',
        checkLoginIframe: false,
        silentCheckSsoRedirectUri:
          typeof window !== 'undefined'
            ? `${window.location.origin}/silent-check-sso.html`
            : undefined,
      })
      .then(async (authenticated) => {
        if (!authenticated) {
          setState((s) => ({ ...s, isLoading: false }));
          return;
        }

        const token = keycloak.token!;

        // Issue #82 R3: extraer roles de realm_access.roles
        const allRoles = extractRoles(keycloak);
        const dssRoles = filterDSSRoles(allRoles) as DSSRole[];

        // Obtener perfil enriquecido del auth-service (careerId, facultyId)
        let user: AuthUser | null = null;
        try {
          user = await fetchCurrentUser(authServiceUrl, token);
          user = { ...user, roles: dssRoles };
        } catch (err) {
          console.error('[AuthProvider] Failed to fetch user profile:', err);
          // Fallback: construir usuario mínimo desde el token
          const parsed = keycloak.tokenParsed!;
          user = {
            id: 0,
            keycloakId: parsed.sub ?? '',
            username: parsed.preferred_username ?? '',
            email: parsed.email ?? '',
            firstName: parsed.given_name ?? '',
            lastName: parsed.family_name ?? '',
            roles: dssRoles,
            careerId: null,
            facultyId: null,
            isActive: true,
          };
        }

        // Establecer cookie para el middleware server-side
        document.cookie = 'dss_authenticated=true; path=/; SameSite=Lax';

        setState({
          isAuthenticated: true,
          isLoading: false,
          user,
          token,
          error: null,
        });

        // Auto-refresh del token
        setupTokenRefresh(keycloak);
      })
      .catch((err) => {
        console.error('[AuthProvider] Keycloak init failed:', err);
        setState({
          isAuthenticated: false,
          isLoading: false,
          user: null,
          token: null,
          error: 'Failed to initialize authentication',
        });
      });

    return () => {
      if (refreshIntervalRef.current) clearInterval(refreshIntervalRef.current);
    };
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  // ─── Token Refresh ────────────────────────────────────────────
  const setupTokenRefresh = useCallback(
    (keycloak: ReturnType<typeof getKeycloak>) => {
      if (refreshIntervalRef.current) clearInterval(refreshIntervalRef.current);

      refreshIntervalRef.current = setInterval(async () => {
        try {
          const refreshed = await keycloak.updateToken(TOKEN_REFRESH_MARGIN_SECONDS);
          if (refreshed) {
            setState((s) => ({ ...s, token: keycloak.token! }));
          }
        } catch {
          console.warn('[AuthProvider] Token refresh failed, logging out');
          keycloak.logout();
        }
      }, REFRESH_CHECK_INTERVAL_MS);
    },
    []
  );

  // ─── Acciones ─────────────────────────────────────────────────
  const login = useCallback(() => getKeycloak().login(), []);

  const logout = useCallback(() => {
    if (refreshIntervalRef.current) clearInterval(refreshIntervalRef.current);
    // Limpiar cookie del middleware
    document.cookie = 'dss_authenticated=; path=/; expires=Thu, 01 Jan 1970 00:00:00 GMT';
    setState({
      isAuthenticated: false,
      isLoading: false,
      user: null,
      token: null,
      error: null,
    });
    getKeycloak().logout({ redirectUri: window.location.origin });
  }, []);

  /**
   * Issue #82 R3: "guardar el access_token crudo en la sesión para
   * poder pasarlo al BFF en los Headers de Authorization (Bearer)"
   */
  const getToken = useCallback(async (): Promise<string | undefined> => {
    const kc = getKeycloak();
    try {
      await kc.updateToken(TOKEN_REFRESH_MARGIN_SECONDS);
      return kc.token;
    } catch {
      kc.login();
      return undefined;
    }
  }, []);

  const value = useMemo<AuthContextValue>(
    () => ({ ...state, login, logout, getToken }),
    [state, login, logout, getToken]
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

// ─── Hook ───────────────────────────────────────────────────────
/**
 * Issue #82 R4: "Hook useDssSession() fuertemente tipado.
 * Ninguna app debe importar useSession de next-auth."
 *
 * Equivalente: useAuth() retorna roles, token, y acciones.
 */
export function useAuth(): AuthContextValue {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
}
```

---

#### [NEW] `libs/auth/src/lib/ProtectedRoute.tsx`
Wrapper de protección con soporte de roles:

```tsx
'use client';

import type { DSSRole } from './types';
import { useAuth } from './AuthProvider';

interface ProtectedRouteProps {
  children: React.ReactNode;
  requiredRoles?: DSSRole[];
  loadingFallback?: React.ReactNode;
  unauthorizedFallback?: React.ReactNode;
}

export function ProtectedRoute({
  children,
  requiredRoles,
  loadingFallback = <DefaultLoading />,
  unauthorizedFallback = <DefaultUnauthorized />,
}: ProtectedRouteProps) {
  const { isAuthenticated, isLoading, user } = useAuth();

  if (isLoading) return <>{loadingFallback}</>;
  if (!isAuthenticated || !user) return <>{loadingFallback}</>;

  if (requiredRoles?.length) {
    const hasRole = user.roles.some((r) => requiredRoles.includes(r));
    if (!hasRole) return <>{unauthorizedFallback}</>;
  }

  return <>{children}</>;
}

function DefaultLoading() {
  return (
    <div className="flex min-h-screen items-center justify-center">
      <div className="animate-pulse text-lg">Verificando sesión...</div>
    </div>
  );
}

function DefaultUnauthorized() {
  return (
    <div className="flex min-h-screen flex-col items-center justify-center gap-4">
      <h1 className="text-2xl font-bold">Acceso Denegado</h1>
      <p className="text-muted-foreground">
        No tienes los permisos necesarios para acceder a esta sección.
      </p>
    </div>
  );
}
```

---

#### [MODIFY] [index.ts](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/auth/src/index.ts)

```typescript
// Issue #82 R4: exportar Provider y Hook tipado
export { AuthProvider, useAuth } from './lib/AuthProvider';
export { ProtectedRoute } from './lib/ProtectedRoute';
export { getKeycloak, extractRoles, filterDSSRoles } from './lib/keycloak';
export { fetchCurrentUser } from './lib/auth-api';
export type {
  DSSRole,
  AuthUser,
  AuthState,
  AuthActions,
  KeycloakConfig,
} from './lib/types';
```

#### [MODIFY] [vite.config.mts](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/auth/vite.config.mts)
Añadir `keycloak-js` a externals (línea 41):

```typescript
// Antes:
external: ['react', 'react-dom', 'react/jsx-runtime'],
// Después:
external: ['react', 'react-dom', 'react/jsx-runtime', 'keycloak-js'],
```

---

### Componente 2 — `libs/rbac` (Control de Acceso por Roles)

---

#### [DELETE] [rbac.tsx](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/rbac/src/lib/rbac.tsx)
#### [DELETE] [rbac.spec.tsx](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/rbac/src/lib/rbac.spec.tsx)

---

#### [NEW] `libs/rbac/src/lib/permissions.ts`

```typescript
import type { DSSRole } from '@dss-monorepo/auth';

/**
 * Jerarquía de roles del DSS.
 * Alineado con la configuración composite de Keycloak:
 * - RECTOR incluye: DECANO, DIRECTOR
 * - DECANO incluye: DIRECTOR
 */
export const ROLE_HIERARCHY: Record<DSSRole, readonly DSSRole[]> = {
  SUPERADMIN: ['SUPERADMIN', 'RECTOR', 'DECANO', 'DIRECTOR'],
  RECTOR: ['RECTOR', 'DECANO', 'DIRECTOR'],
  DECANO: ['DECANO', 'DIRECTOR'],
  DIRECTOR: ['DIRECTOR'],
} as const;

export const ROLE_WEIGHT: Record<DSSRole, number> = {
  SUPERADMIN: 4, RECTOR: 3, DECANO: 2, DIRECTOR: 1,
} as const;

export function hasRole(userRoles: DSSRole[], required: DSSRole): boolean {
  return userRoles.some((role) => ROLE_HIERARCHY[role]?.includes(required));
}

export function hasAnyRole(userRoles: DSSRole[], required: DSSRole[]): boolean {
  return required.some((r) => hasRole(userRoles, r));
}

export function hasAllRoles(userRoles: DSSRole[], required: DSSRole[]): boolean {
  return required.every((r) => hasRole(userRoles, r));
}

export function getHighestRole(roles: DSSRole[]): DSSRole | null {
  if (roles.length === 0) return null;
  return roles.reduce((highest, role) =>
    ROLE_WEIGHT[role] > ROLE_WEIGHT[highest] ? role : highest
  );
}
```

---

#### [NEW] `libs/rbac/src/lib/RoleGate.tsx`

> [!NOTE]
> Este componente es la versión inicial. Será **reemplazado por `<Can>`** del [plan Can](file:///C:/Users/krodr/.gemini/antigravity/brain/8d777ffb-3550-42bd-8601-635a92da5aa0/can_component_plan.md), que añade soporte para permisos granulares, inversión con `not`, render props, y sub-export `/server`.

```tsx
'use client';

import type { DSSRole } from '@dss-monorepo/auth';
import { useAuth } from '@dss-monorepo/auth';
import { hasAnyRole } from './permissions';

interface RoleGateProps {
  roles: DSSRole[];
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

export function RoleGate({ roles, children, fallback = null }: RoleGateProps) {
  const { user, isAuthenticated } = useAuth();
  if (!isAuthenticated || !user) return <>{fallback}</>;
  if (!hasAnyRole(user.roles, roles)) return <>{fallback}</>;
  return <>{children}</>;
}
```

---

#### [NEW] `libs/rbac/src/lib/usePermission.ts`

```typescript
'use client';

import type { DSSRole } from '@dss-monorepo/auth';
import { useAuth } from '@dss-monorepo/auth';
import { hasAnyRole, hasRole, getHighestRole } from './permissions';

export function usePermission(requiredRoles?: DSSRole[]) {
  const { user } = useAuth();
  const userRoles = user?.roles ?? [];

  return {
    hasAccess: requiredRoles ? hasAnyRole(userRoles, requiredRoles) : userRoles.length > 0,
    userRoles,
    highestRole: getHighestRole(userRoles),
    checkRole: (role: DSSRole) => hasRole(userRoles, role),
    checkAnyRole: (roles: DSSRole[]) => hasAnyRole(userRoles, roles),
  };
}
```

---

#### [MODIFY] [index.ts](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/rbac/src/index.ts)

```typescript
export { ROLE_HIERARCHY, ROLE_WEIGHT, hasRole, hasAnyRole, hasAllRoles, getHighestRole } from './lib/permissions';
export { RoleGate } from './lib/RoleGate';
export { usePermission } from './lib/usePermission';
```

#### [MODIFY] [vite.config.mts](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/rbac/vite.config.mts)
```typescript
external: ['react', 'react-dom', 'react/jsx-runtime', '@dss-monorepo/auth'],
```

#### [MODIFY] [project.json](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/libs/rbac/project.json)
Añadir tag `type:data-access`:
```json
{ "tags": ["type:util", "scope:shared", "type:data-access"] }
```

---

### Componente 3 — Middleware Next.js + Silent SSO

Todas las apps con `login-required`. El middleware verifica presencia de sesión server-side.

---

#### [NEW] `apps/{admin-portal,rector-dashboard,decano-dashboard,director-dashboard}/src/middleware.ts`

Mismo contenido para las 4 apps:
```typescript
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const hasSession = request.cookies.has('dss_authenticated');

  const isAuthRoute = request.nextUrl.pathname.startsWith('/auth');
  const isPublicAsset =
    request.nextUrl.pathname.startsWith('/_next') ||
    request.nextUrl.pathname.startsWith('/favicon') ||
    request.nextUrl.pathname === '/silent-check-sso.html';

  if (isAuthRoute || isPublicAsset) return NextResponse.next();
  if (!hasSession) return NextResponse.redirect(new URL('/auth/callback', request.url));

  return NextResponse.next();
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico|silent-check-sso.html).*)'],
};
```

#### [NEW] `apps/{admin-portal,rector-dashboard,decano-dashboard,director-dashboard}/public/silent-check-sso.html`

```html
<!doctype html>
<html><body><script>parent.postMessage(location.href, location.origin);</script></body></html>
```

---

### Componente 4 — Variables de Entorno

#### [MODIFY] `.env` de cada app — Añadir variables de auth

Ejemplo completo para **admin-portal**:
```bash
ADMIN_PORTAL_PORT=3001

# ── Keycloak OIDC ──────────────────────────────────────
NEXT_PUBLIC_KEYCLOAK_URL=http://localhost:8080
NEXT_PUBLIC_KEYCLOAK_REALM=uatf-dss-realm
NEXT_PUBLIC_KEYCLOAK_CLIENT_ID=uatf-dss-spa

# ── Auth Service API ──────────────────────────────────
NEXT_PUBLIC_AUTH_SERVICE_URL=http://localhost:8000
```

Repetir en: `rector-dashboard/.env`, `decano-dashboard/.env`, `director-dashboard/.env`, `bff/.env` (ajustando el nombre de PORT).

---

### Componente 5 — Integración en Apps

#### [MODIFY] `apps/*/src/app/layout.tsx` — Envolver con AuthWrapper

Cada layout mantiene su `data-theme` y añade el wrapper. Ejemplo para **admin-portal**:

```tsx
// DESPUÉS:
import './global.css';
import { AuthWrapper } from './auth-wrapper';

export const metadata = {
  title: 'Welcome to Admin Portal',
  description: 'Generated by create-nx-workspace',
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" data-theme="admin" className="dark">
      <body>
        <AuthWrapper>{children}</AuthWrapper>
      </body>
    </html>
  );
}
```

Layouts a modificar:
- `admin-portal`: `data-theme="admin" className="dark"` → añadir `<AuthWrapper>`
- `rector-dashboard`: `data-theme="rector"` → añadir `<AuthWrapper>`
- `decano-dashboard`: `data-theme="decano" className="dark"` → añadir `<AuthWrapper>`
- `director-dashboard`: `data-theme="director"` → añadir `<AuthWrapper>`

---

#### [NEW] `apps/*/src/app/auth-wrapper.tsx` (×4 apps)

Client component (requerido porque `layout.tsx` es Server Component):

```tsx
'use client';

import { AuthProvider } from '@dss-monorepo/auth';

export function AuthWrapper({ children }: { children: React.ReactNode }) {
  return (
    <AuthProvider
      keycloakUrl={process.env.NEXT_PUBLIC_KEYCLOAK_URL!}
      realm={process.env.NEXT_PUBLIC_KEYCLOAK_REALM!}
      clientId={process.env.NEXT_PUBLIC_KEYCLOAK_CLIENT_ID!}
      authServiceUrl={process.env.NEXT_PUBLIC_AUTH_SERVICE_URL!}
    >
      {children}
    </AuthProvider>
  );
}
```

---

#### [NEW] `apps/*/src/app/auth/callback/page.tsx` (×4 apps)

Página de callback — el AuthProvider ya maneja el flujo con `login-required`, esta página solo espera y redirige:

```tsx
'use client';

import { useAuth } from '@dss-monorepo/auth';
import { useRouter } from 'next/navigation';
import { useEffect } from 'react';

export default function AuthCallbackPage() {
  const { isAuthenticated, isLoading } = useAuth();
  const router = useRouter();

  useEffect(() => {
    if (isAuthenticated && !isLoading) {
      router.replace('/');
    }
  }, [isAuthenticated, isLoading, router]);

  return (
    <div className="flex min-h-screen items-center justify-center">
      <div className="text-center">
        <div className="mb-4 h-8 w-8 animate-spin rounded-full border-4 border-primary border-t-transparent mx-auto" />
        <p className="text-muted-foreground">Autenticando...</p>
      </div>
    </div>
  );
}
```

---

### Componente 6 — Keycloak Realm (Enfoque Dual)

#### [MODIFY] [uatf-dss-realm-realm.json](file:///c:/Users/krodr/profile/private/dss-system-architecture/infra/keycloak/realm/uatf-dss-realm-realm.json)

Actualizar client `uatf-dss-spa` (líneas ~1027-1032) para **desarrollo local**:

```json
"redirectUris": [
  "http://localhost:3000/*",
  "http://localhost:3001/*",
  "http://localhost:3002/*",
  "http://localhost:3003/*",
  "http://localhost:3004/*",
  "http://localhost:3005/*",
  "http://localhost:3006/*"
],
"webOrigins": [
  "http://localhost:3000",
  "http://localhost:3001",
  "http://localhost:3002",
  "http://localhost:3003",
  "http://localhost:3004",
  "http://localhost:3005",
  "http://localhost:3006"
]
```

> En producción, Traefik normalizará todo a un solo dominio, y solo se necesitará `https://dss.uatf.edu.bo/*`.

---

### Componente 7 — CORS del Auth Service

#### [MODIFY] [SecurityConfig.java](file:///c:/Users/krodr/profile/private/dss-system-architecture/auth-service/src/main/java/uatf/dss/auth_service/config/SecurityConfig.java)

Actualizar `corsConfigurationSource()` para incluir todos los puertos de desarrollo:

```java
// Antes:
config.setAllowedOrigins(List.of("http://localhost:3000", "http://localhost:8080"));

// Después:
config.setAllowedOrigins(List.of(
    "http://localhost:3000",
    "http://localhost:3001",  // admin-portal
    "http://localhost:3002",  // decano-dashboard
    "http://localhost:3003",  // director-dashboard
    "http://localhost:3004",  // rector-dashboard
    "http://localhost:3005",  // docs-portal
    "http://localhost:3006",  // bff
    "http://localhost:8080"   // keycloak
));
```

---

### Componente 8 — Dependencias del Monorepo

#### [MODIFY] [package.json](file:///c:/Users/krodr/profile/private/dss-system-architecture/dss-monorepo/package.json)

```json
{
  "dependencies": {
    "keycloak-js": "^26.7.0",
    "next": "~16.1.6",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  }
}
```

Ejecutar `bun install` después.

---

## Flujo de Autenticación Completo

```mermaid
sequenceDiagram
    participant B as Browser
    participant MW as middleware.ts
    participant AP as AuthProvider
    participant KC as Keycloak :8080
    participant AS as auth-service :8000

    B->>MW: GET /dashboard
    MW->>MW: Cookie dss_authenticated?

    alt Sin cookie
        MW-->>B: 302 → /auth/callback
        B->>AP: Page loads, AuthProvider.init()
        AP->>KC: Authorization Code + PKCE
        KC-->>B: Login form
        B->>KC: Credentials
        KC-->>AP: Access token (RS256, 300s TTL)
        AP->>AP: extractRoles() → [RECTOR, DECANO, DIRECTOR]
        AP->>AP: filterDSSRoles() → [RECTOR]
        AP->>AS: GET /api/v1/auth/me (Bearer token)
        AS->>KC: Validate JWT via JWK Set
        AS-->>AP: {id, careerId, facultyId, ...}
        AP->>AP: Set cookie + AuthContext
        AP-->>B: Redirect → /dashboard
    end

    alt Con cookie
        MW-->>B: NextResponse.next()
        B->>AP: useAuth() → { user, token, roles }
        loop Cada 30 segundos
            AP->>KC: updateToken(60s margin)
            KC-->>AP: Refreshed token
        end
    end

    Note over B,AS: Para llamadas al BFF:
    B->>AP: const token = await getToken()
    B->>B: fetch(bffUrl, { headers: { Authorization: Bearer token } })
```

---

## Resumen de Archivos (~45 total)

| Acción | Archivo | Comp. |
|--------|---------|-------|
| **DEL** | `libs/auth/src/lib/auth.tsx` | 1 |
| **DEL** | `libs/auth/src/lib/auth.spec.tsx` | 1 |
| **NEW** | `libs/auth/src/lib/types.ts` | 1 |
| **NEW** | `libs/auth/src/lib/keycloak.ts` | 1 |
| **NEW** | `libs/auth/src/lib/auth-api.ts` | 1 |
| **NEW** | `libs/auth/src/lib/AuthProvider.tsx` | 1 |
| **NEW** | `libs/auth/src/lib/ProtectedRoute.tsx` | 1 |
| **MOD** | `libs/auth/src/index.ts` | 1 |
| **MOD** | `libs/auth/vite.config.mts` | 1 |
| **DEL** | `libs/rbac/src/lib/rbac.tsx` | 2 |
| **DEL** | `libs/rbac/src/lib/rbac.spec.tsx` | 2 |
| **NEW** | `libs/rbac/src/lib/permissions.ts` | 2 |
| **NEW** | `libs/rbac/src/lib/RoleGate.tsx` | 2 |
| **NEW** | `libs/rbac/src/lib/usePermission.ts` | 2 |
| **MOD** | `libs/rbac/src/index.ts` | 2 |
| **MOD** | `libs/rbac/vite.config.mts` | 2 |
| **MOD** | `libs/rbac/project.json` | 2 |
| **NEW** | `apps/*/src/middleware.ts` (×4) | 3 |
| **NEW** | `apps/*/public/silent-check-sso.html` (×4) | 3 |
| **MOD** | `apps/*/.env` (×5) | 4 |
| **MOD** | `apps/admin-portal/.env.example` | 4 |
| **MOD** | `apps/*/src/app/layout.tsx` (×4) | 5 |
| **NEW** | `apps/*/src/app/auth-wrapper.tsx` (×4) | 5 |
| **NEW** | `apps/*/src/app/auth/callback/page.tsx` (×4) | 5 |
| **MOD** | `infra/keycloak/realm/...json` | 6 |
| **MOD** | `auth-service/.../SecurityConfig.java` | 7 |
| **MOD** | Root `package.json` | 8 |

---

## Criterios de Aceptación (Issue #82)

| Criterio | Cómo se cumple | Archivo clave |
|----------|---------------|---------------|
| La librería `@dss/auth` existe con tags `type:data-access, scope:shared` | `@dss-monorepo/auth` ya tiene `["type:util", "scope:shared", "type:data-access"]` | `libs/auth/project.json` |
| Configuración central OIDC para Keycloak compila | Singleton `keycloak-js` con config via env vars | `libs/auth/src/lib/keycloak.ts` |
| JWT crudo interceptado, roles inyectados en sesión | `extractRoles()` + `filterDSSRoles()` + `AuthProvider` state | `AuthProvider.tsx` |
| Exporta `useDssSession()` con roles y Bearer Token | `useAuth()` retorna `{ user.roles, token, getToken() }` | `AuthProvider.tsx` |
| Ninguna app importa `next-auth` / `keycloak-js` | Todo via `import { useAuth } from '@dss-monorepo/auth'` | `index.ts` |

---

## Verification Plan

### Automated Tests
```bash
bun nx test @dss-monorepo/auth      # Unit tests: extractRoles, filterDSSRoles
bun nx test @dss-monorepo/rbac      # Unit tests: hasRole, hasAnyRole, ROLE_HIERARCHY
bun nx run-many -t typecheck        # Compilación TypeScript completa
bun nx run-many -t lint             # Module boundaries check
bun nx build @dss-monorepo/auth     # Build de la lib
bun nx build @dss-monorepo/rbac     # Build de la lib
bun nx run-many -t build            # Build de todas las apps
```

### Manual Verification
1. `docker compose up keycloak auth-service-db auth-service`
2. Crear usuario test en Keycloak con rol DIRECTOR
3. `bun nx dev admin-portal` → debe redirigir a Keycloak
4. Login → redirect back → `useAuth().user.roles` contiene `['DIRECTOR']`
5. `RoleGate roles={['RECTOR']}` → contenido oculto para DIRECTOR
6. `RoleGate roles={['DIRECTOR']}` → contenido visible
7. Esperar >5 min → token se renueva automáticamente
8. Logout → sesión cerrada en Keycloak + cookie eliminada
