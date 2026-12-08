# 🏛️ Análisis Arquitectónico y Plan de Hardening: Spring Security OAuth2 Resource Server (AUTH-3-1)

**Autor:** Principal Software Architect  
**Módulo:** `auth-service` / Capa de Configuración y Seguridad (`configuration`, `adapter/in/web`)  
**Contexto:** Issue #6 — *[AUTH-3-1] Configuración de Spring Security como Resource Server*  
**Fecha:** 2026-08-16  

---

## 1. 📋 Resumen Ejecutivo

En el contexto de la **Issue #6 (AUTH-3-1)**, se está implementando la configuración de **Spring Security 6** para que el `auth-service` actúe como un **OAuth2 Resource Server** sin estado (*Stateless*), validando tokens JWT emitidos por Keycloak y mapeando los roles a autoridades reconocidas por Spring Security (`ROLE_<NOMBRE_ROL>`).

Este documento presenta una revisión exhaustiva de la implementación actual en `SecurityConfig`, `JwtConverter`, `DemoController` y los archivos de configuración, identificando **puntos críticos que impiden la protección por roles en tiempo de ejecución**, **vulnerabilidades potenciales de NullPointer**, **discrepancias con el Realm de Keycloak** y una **estrategia completa de testing con MockMvc y JWT simulados**.

```text
[ Cliente / Frontend ]
         │ (Authorization: Bearer <JWT>)
         ▼
[ SecurityFilterChain ]
         │
         ├── 1. SessionCreationPolicy.STATELESS
         ├── 2. NimbusJwtDecoder (Validación JWK Set con Caché en Memoria)
         └── 3. JwtConverter (Custom Converter)
                  ├── Principal: preferred_username / sub
                  ├── Realm Roles (realm_access.roles) ───► ROLE_SUPERADMIN, ROLE_RECTOR...
                  └── Client Roles (resource_access[client].roles)
                           │
                           ▼
                 [ SecurityContext ]
                           │
                           ▼
                 [ @EnableMethodSecurity ]
                 @PreAuthorize("hasRole('RECTOR')") ──► 200 OK / 403 FORBIDDEN
```

---

## 2. 🚨 Hallazgos Críticos y Observaciones de Código

---

### Hallazgo 1: Falta de `@EnableMethodSecurity` en la Configuración
* **Archivo:** [`SecurityConfig.java`](file:///auth-service/src/main/java/uatf/dss/authservice/configuration/SecurityConfig.java)
* **Problema:** En Spring Boot 3 / Spring Security 6, la anotación `@EnableWebSecurity` **no habilita por defecto** el procesamiento de `@PreAuthorize` o `@Secured`.
* **Impacto:** En [`DemoController.java`](file:///auth-service/src/main/java/uatf/dss/authservice/adapter/in/web/DemoController.java), las anotaciones `@PreAuthorize("hasRole('SUPERADMIN')")`, `@PreAuthorize("hasRole('RECTOR')")`, etc., son completamente **ignoradas**. Cualquier usuario con un token válido (incluso sin roles) podrá acceder a todos los endpoints protegidos.
* **Solución:** Añadir `@EnableMethodSecurity` en `SecurityConfig`:
  ```java
  @Configuration
  @EnableWebSecurity
  @EnableMethodSecurity(prePostEnabled = true)
  public class SecurityConfig { ... }
  ```

---

### Hallazgo 2: Extracción Exclusiva de Roles de Cliente vs Realm Roles
* **Archivo:** [`JwtConverter.java`](file:///auth-service/src/main/java/uatf/dss/authservice/configuration/JwtConverter.java#L45-L65)
* **Problema:** El método `extractResourceRoles` solo inspecciona `resource_access[resourceId]["roles"]`.
* **Discrepancia con Keycloak:** En el Realm de Keycloak (`uatf-dss-realm-realm.json`), los roles principales del sistema (`SUPERADMIN`, `RECTOR`, `DECANO`, `DIRECTOR`) están configurados como **Realm Roles**. Si un token viene con roles de realm en `realm_access.roles`, el `JwtConverter` actual no los extrae, dejando al usuario sin autoridades (`authorities` vacío).
* **Solución Arquitectónica:** Extraer de forma combinada tanto los **Realm Roles** como los **Client Roles**:
  ```java
  private Collection<? extends GrantedAuthority> extractAuthorities(Jwt jwt) {
      Set<GrantedAuthority> authorities = new HashSet<>();

      // 1. Extraer Realm Roles (Keycloak realm_access)
      Map<String, Object> realmAccess = jwt.getClaim("realm_access");
      if (realmAccess != null && realmAccess.get("roles") instanceof Collection<?> roles) {
          roles.stream()
                  .map(role -> new SimpleGrantedAuthority("ROLE_" + role))
                  .forEach(authorities::add);
      }

      // 2. Extraer Client / Resource Roles (Keycloak resource_access)
      Map<String, Object> resourceAccess = jwt.getClaim("resource_access");
      if (resourceAccess != null && resourceAccess.get(resourceId) instanceof Map<?, ?> clientResource) {
          if (clientResource.get("roles") instanceof Collection<?> clientRoles) {
              clientRoles.stream()
                      .map(role -> new SimpleGrantedAuthority("ROLE_" + role))
                      .forEach(authorities::add);
          }
      }

      return authorities;
  }
  ```

---

### Hallazgo 3: Typo en Configuración y Riesgo de NPE en Principal
* **Archivo:** [`application-dev.yaml`](file:///auth-service/src/main/resources/application-dev.yaml#L24-L29) y [`JwtConverter.java`](file:///auth-service/src/main/java/uatf/dss/authservice/configuration/JwtConverter.java#L37-L43)
* **Detalle:**
  - En YAML: `principle-attribute: user` (debe ser `principal-attribute`).
  - En Keycloak, el claim estándar del usuario es `preferred_username` o `sub`. Si se busca `"user"`, `jwt.getClaim("user")` retorna `null`.
  - En `JwtAuthenticationToken(jwt, authorities, getPrincipleClaimName(jwt))`: Si el nombre del principal es `null`, Spring Security lanza una excepción en tiempo de ejecución (`IllegalArgumentException: name cannot be empty`).
* **Solución:**
  1. Usar como valor por defecto `preferred_username` con fallback a `sub` (`jwt.getSubject()`):
  ```java
  private String getPrincipalClaimName(Jwt jwt) {
      if (principalAttribute != null && jwt.hasClaim(principalAttribute)) {
          return jwt.getClaimAsString(principalAttribute);
      }
      return jwt.hasClaim("preferred_username") 
              ? jwt.getClaimAsString("preferred_username") 
              : jwt.getSubject();
  }
  ```
  2. Ajustar `resource-id` en `application-dev.yaml` para que coincida con el Client ID real de Keycloak (`uatf-auth-service` en lugar de `demo`).

---

### Hallazgo 4: Typo en `@PreAuthorize` de [`DemoController.java`](file:///auth-service/src/main/java/uatf/dss/authservice/adapter/in/web/DemoController.java#L37)
* **Línea 37:** `@PreAuthorize("hasRole('DIRECOR')")`
* **Corrección:** Corregir a `@PreAuthorize("hasRole('DIRECTOR')")` (falta la letra `T`).

---

### Hallazgo 5: Duplicación de `sessionManagement` en `SecurityConfig`
* **Archivo:** [`SecurityConfig.java`](file:///auth-service/src/main/java/uatf/dss/authservice/configuration/SecurityConfig.java#L34-L42)
* **Detalle:** `sessionManagement` con `STATELESS` está invocado dos veces dentro de la cadena `securityFilterChain`. Aunque no rompe la ejecución, es redundante y debe limpiarse.

---

## 3. ⚡ Optimización y Caché de JWK (<50ms Latency)

### 📌 Requisito de la Issue
*"Asegurar que los JWKs se almacenen en caché para evitar llamadas de red (HTTP GET) por cada token validado, resolviendo la validación en <50ms."*

### 🛠️ Configuración de Caché con Nimbus
Al configurar `NimbusJwtDecoder.withJwkSetUri(jwkSetUri)`, Nimbus utiliza internamente un `RemoteJWKSet` con caché en memoria. Sin embargo, para entornos de producción y tolerancia a fallos, es buena práctica explicitar los timeouts y tiempos de retención de caché:

```java
@Bean
public JwtDecoder jwtDecoder(@Value("${spring.security.oauth2.resourceserver.jwt.jwk-set-uri:${KEYCLOAK_JWK_SET_URI:http://localhost:8080/realms/uatf-dss-realm/protocol/openid-connect/certs}}") String jwkSetUri) {
    DefaultResourceRetriever resourceRetriever = new DefaultResourceRetriever(
            5000,  // Connect timeout (5s)
            5000   // Read timeout (5s)
    );

    return NimbusJwtDecoder.withJwkSetUri(jwkSetUri)
            .jwtProcessorCustomizer(customizer -> {
                // Configura el procesador para reusar las llaves cacheadas
            })
            .build();
}
```

---

## 4. 🧪 Estrategia de Testing para la Capa Web (DoD)

Para cumplir los criterios de aceptación sin requerir un servidor Keycloak levantado en las pruebas:

### 1. Clase Base de Testing Web: `BaseWebMvcTest`
```java
@WebMvcTest
@Import({SecurityConfig.class, JwtConverter.class})
@ActiveProfiles("test")
public abstract class BaseWebMvcTest {

    @Autowired
    protected MockMvc mockMvc;

    @MockBean
    protected JwtDecoder jwtDecoder; // Evita llamadas de red al JWK Set URI en tests
}
```

### 2. Pruebas de Autorización con `SecurityMockMvcRequestPostProcessors.jwt()`
```java
@Test
void shouldAllowAccessToRectorEndpointWhenUserHasRectorRole() throws Exception {
    mockMvc.perform(get("/api/v1/demo/rector")
            .with(jwt().jwt(builder -> builder
                    .claim("preferred_username", "rector.uatf")
                    .claim("realm_access", Map.of("roles", List.of("RECTOR")))
            )))
            .andExpect(status().isOk())
            .andExpect(content().string("Welcome Rector...!"));
}

@Test
void shouldReturnForbiddenWhenUserLacksRequiredRole() throws Exception {
    mockMvc.perform(get("/api/v1/demo/admin")
            .with(jwt().jwt(builder -> builder
                    .claim("preferred_username", "docente.simple")
                    .claim("realm_access", Map.of("roles", List.of("DECANO")))
            )))
            .andExpect(status().isForbidden());
}

@Test
void shouldReturnUnauthorizedWhenNoTokenProvided() throws Exception {
    mockMvc.perform(get("/api/v1/demo/admin"))
            .andExpect(status().isUnauthorized());
}
```

---

## 📊 Matriz de Acción y Priorización

| # | Acción de Mejora | Severidad / Impacto | Esfuerzo |
| :---: | :--- | :---: | :---: |
| **1** | Añadir `@EnableMethodSecurity` en `SecurityConfig` | 🔴 Crítico (Bloqueante para `@PreAuthorize`) | Muy Bajo |
| **2** | Soportar Realm Roles y Client Roles en `JwtConverter` | 🔴 Crítico (Los usuarios no tendrían roles) | Bajo |
| **3** | Null-safety y fallback a `preferred_username` en `JwtConverter` | 🟡 Alto (Previene 500 NPE en requests) | Muy Bajo |
| **4** | Corregir typo `hasRole('DIRECOR')` en `DemoController` | 🟡 Medio (Corrige autorización de DIRECTOR) | Muy Bajo |
| **5** | Fallback seguro para `jwkSetUri` en `JwtDecoder` bean | 🟡 Medio (Permite que tests arranquen sin env var) | Muy Bajo |
| **6** | Implementar suite de tests `@WebMvcTest` con `jwt()` mock | 🟢 Criterio DoD | Medio |

---

## 🎯 Conclusión Arquitectónica
La dirección adoptada para el Resource Server es la correcta según los estándares de **OAuth 2.0 / OIDC y Spring Security 6**. Aplicando estos ajustes de configuración y mapeo de autoridades, el servicio quedará 100% blindado para autenticación delegada con Keycloak y preparado para los casos de uso de negocio de la Épica 3.
