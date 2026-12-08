# Arquitectura de Saiku: Frontend y Backend (Estado Actual y Futuro)

Este documento detalla el análisis de la arquitectura actual del proyecto Saiku (particularmente la relación entre `saiku-ui` y el backend en Java), las decisiones de diseño identificadas a través de Graphify, y la estrategia propuesta para desacoplar el frontend y exponer Saiku puramente como una API REST.

---

## 1. Contexto y Objetivos de Negocio
Saiku es una herramienta de análisis OLAP. En su arquitectura actual, sirve una interfaz de usuario rica junto a un backend robusto que se encarga de procesar las consultas (MDX/SQL). 

**Objetivos del análisis:**
- Comprender el flujo de comunicación entre el frontend (SvelteKit) y el backend (Java/Spring).
- Evaluar el acoplamiento actual de la arquitectura (Monolito con Frontend Integrado).
- Definir un camino arquitectónico para desacoplar el frontend como un servicio independiente.

---

## 2. Arquitectura Actual: Monolito Modular con Frontend Embebido

Actualmente, Saiku opera bajo un patrón de **"Backend for Frontend (BFF) integrado"** o Monolito con Frontend Servido Estáticamente.

### 2.1. El Frontend (`saiku-ui`)
El frontend es una aplicación Single Page Application (SPA) moderna desarrollada con **SvelteKit** (versión 5.x) y **Tailwind CSS**.
- **Construcción:** Se utiliza `@sveltejs/adapter-static` (`svelte.config.js`). Esto significa que SvelteKit compila el proyecto y genera puros archivos estáticos (HTML, JS, CSS) en el directorio `dist/`. No hay servidor Node.js ejecutándose en producción para el frontend.
- **Comunicación con la API:** En desarrollo, Vite funciona como proxy reverso (mapeando `/rest` hacia `http://localhost:8080`). En producción, asume que está servido en el mismo dominio bajo la ruta `/ui`.
- **Manejo de Peticiones y Seguridad:** Todas las peticiones HTTP pasan por un interceptor centralizado (`src/lib/api/http.ts`) que sobreescribe la función global `fetch()`. Este interceptor maneja automáticamente el paso del token CSRF (`X-XSRF-TOKEN` basado en cookies) y gestiona los fallos de autenticación (errores 401/403).
- **Consultas Analíticas:** Utiliza peticiones asíncronas para enviar y recibir resultados de consultas OLAP (vía `src/lib/api/query.ts`), soportando respuestas optimizadas con Apache Arrow para transferencias binarias masivas y caídas (fallbacks) a JSON tradicional.

### 2.2. El Backend (`saiku-webapp` / Java)
El servidor es una aplicación Java (probablemente basada en Spring Framework) que se empaqueta como un archivo `.war`.
- **Integración del UI:** Al observar el `pom.xml` de `saiku-webapp`, durante la fase `package`, Maven copia el contenido estático generado por el frontend (la carpeta `saiku-ui/dist`) y lo inyecta dentro de la estructura web (WEB-INF) bajo el *target path* `ui`.
- **Servidor Web:** El backend de Java (Jetty/Tomcat embebido o contenedor externo) recibe las peticiones a la ruta base y sirve los estáticos (el Svelte SPA).
- **APIs:** Provee servicios REST (ej: `/rest/saiku/api/query`) sobre los que el frontend emite todas sus operaciones de datos.

### 2.3. Trade-offs de la Arquitectura Actual
**Ventajas:**
- **Despliegue simple:** Se despliega un solo artefacto (`saiku.war`).
- **Seguridad CORS:** Al servirse bajo el mismo origen (dominio y puerto), no hay problemas de CORS ni requerimientos complejos de manejo de tokens JWT (usa la sesión basada en cookies/CSRF de forma nativa).

**Desventajas:**
- **Acoplamiento de despliegue:** Un cambio en un color del frontend Svelte requiere recompilar el `.war` de Java completo.
- **Escalabilidad asimétrica:** No se puede escalar el servicio de archivos estáticos (UI) de forma independiente del procesamiento intensivo OLAP.
- **Dificultad de Integración:** Exponer Saiku como una API "headless" para otras aplicaciones es confuso cuando el frontend va pegado inherentemente a la API Java.

---

## 3. Propuesta de Evolución: Desacoplamiento a Microservicios

Para extraer el frontend como otro servicio y exponer a Saiku como una API REST pura, debemos separar la entrega del contenido estático de las APIs lógicas de negocio.

### Paso 1: Eliminar el Frontend del Empaquetado Java
1. En `saiku-webapp/pom.xml`, remover la configuración del plugin `maven-war-plugin` que actualmente incluye el directorio `../saiku-ui/dist`.
2. Remover (como ya se ha hecho temporalmente en tu rama) el plugin `frontend-maven-plugin` que forzaba a Maven a construir el proyecto de Node/Svelte.
3. El resultado será que el servidor Java (`saiku.war`) ahora servirá puramente *endpoints* en `/rest/*` y ya no servirá la ruta estática `/ui`.

### Paso 2: Servir el Frontend de Forma Independiente
Al ser un SPA puro (`adapter-static`), `saiku-ui` no necesita un servidor Node.js (SSR). Solo necesita un servidor web rápido.
1. **Opción A (Nginx / Apache):** Empaquetar la carpeta `saiku-ui/dist` en un contenedor Docker basado en `nginx:alpine`.
2. **Opción B (CDN / S3):** Alojar los estáticos en un bucket de S3/CloudFront (AWS), Vercel, o Cloudflare Pages.

### Paso 3: Configuración de CORS y Proxy Reverso (Arquitectura de API)
Como el frontend y el backend estarán en orígenes distintos (o separados dentro de una red), la comunicación HTTP debe adaptarse:

*La mejor práctica arquitectónica (API Gateway / Ingress Controller):*
En lugar de lidiar con problemas de CORS configurando cabeceras en Java, despliega un Proxy (ej. Nginx o Traefik) que routee las peticiones hacia ambos servicios simulando un solo origen para el cliente.

```text
               [Cliente Web (Navegador)]
                          |
                          v
                [ Proxy Reverso / Nginx ]
                  (app.mi-saiku.com)
                 /                   \
        Rutas: /ui/*            Rutas: /rest/*
              /                       \
     [Contenedor Frontend]      [Contenedor Backend]
    (Svelte estáticos HTML)       (API REST Saiku Java)
```

**Si deben estar en distintos dominios (Frontend: `ui.saiku.com`, Backend: `api.saiku.com`):**
1. **Configurar CORS en el Backend Java:** Deberás habilitar CORS global en Spring para permitir orígenes cruzados (`@CrossOrigin` o en el `WebSecurityConfigurerAdapter`), permitiendo los métodos requeridos y *credenciales* (`allowCredentials=true`) ya que se sigue dependiendo de las Cookies para la sesión.
2. **Actualizar el Frontend (`saiku-ui/vite.config.ts` y `.env`):** Cambiar las rutas base relativas (`/rest/...`) de la aplicación para que apunten al dominio absoluto del backend en producción mediante variables de entorno (ej. `VITE_API_BASE_URL`).

### 4. Conclusión y Consecuencias (Riesgos)
- **Desventaja Operacional:** Aumenta la complejidad operativa de 1 artefacto desplegable a 2 componentes.
- **Ventaja Técnica:** Escalabilidad independiente, ciclos de despliegue desacoplados. Los equipos de frontend pueden lanzar actualizaciones diarias sin tocar el servidor de Java.
- **Riesgo Principal:** La gestión de sesión actual se basa fuertemente en Cookies `HttpOnly` y protección CSRF. Si separas a dominios distintos, deberás asegurar la correcta configuración de las políticas `SameSite` de las cookies o considerar migrar hacia una autenticación "Stateless" (Tokens JWT) en lugar de sesiones en memoria de Spring Security.
