Ran sample query: Students per career · Exited with code 1
Ran describe alm_programas and facultades
Ran query students, graduates, and average grades · Exited with code 1
Ran describe graduados and notas_planilla
Ran test complete summary query
Ran query grade states and percentages

Puedes hacer una exploración rápida de datos de **3 maneras**:

---

### 1. Conexión visual desde tu Laptop (DBeaver, DataGrip, pgAdmin o VS Code)

Como el puerto `5435` ya está abierto en Google Cloud para tu IP, puedes conectar cualquier cliente gráfico directamente:

* **Host / Servidor:** `136.80.32.128`
* **Puerto:** `5435`
* **Base de Datos:** `jachasun`
* **Usuario:** `admin`
* **Contraseña:** `admin`
* **URI de conexión directa:**
  ```text
  postgresql://admin:admin@136.80.32.128:5435/jachasun
  ```

---

### 2. Vista Previa Instantánea (Datos Reales que acabamos de consultar)

#### A. Población Estudiantil y Rendimiento por Carrera

| Facultad | Carrera | Estudiantes | Graduados | Promedio Notas |
|---|---|---|---|---|
| **Facultad de Ingeniería** | Ing. Civil | 618 | 186 | 58.4 |
| **Ciencias Económicas y Financieras** | Auditoría - Contaduría | 603 | 201 | 58.5 |
| **Ciencias Económicas y Financieras** | Administración de Empresas | 499 | 154 | 58.7 |
| **Facultad de Medicina** | Medicina | 431 | 117 | 56.9 |
| **Facultad de Derecho** | Derecho | 418 | 160 | 58.0 |
| **Ciencias de la Salud** | Enfermería | 310 | 112 | 57.3 |
| **Vicerrectorado** | Ing. de Sistemas | 306 | 97 | 58.3 |
| **Ingeniería Minera** | Ing. de Minas | 213 | 69 | 58.9 |

#### B. Resultados Académicos y Regla DSA (97.060 actas)

| Estado | Descripción | Total Actas | Porcentaje |
|---|---|---|---|
| **A** | Aprobado | 66.866 | **68.89 %** |
| **R** | Reprobado | 26.792 | **27.60 %** |
| **X** | Abandono / Sin Derecho (Regla DSA) | 3.402 | **3.51 %** |

---

### 3. Consultas SQL útiles para explorar

Si abres una consola de SQL en tu cliente visual o terminal, prueba estas consultas:

#### Ver los últimos 10 estudiantes matriculados y sus datos personales:
```sql
SELECT 
    a.id_alumno, 
    d.nombre, 
    d.paterno, 
    d.materno, 
    p.programa AS carrera, 
    m.id_gestion, 
    m.id_periodo
FROM academico.alumnos a
JOIN public.uatf_datos d ON a.id_datos = d.id_datos
JOIN academico.alm_programas p ON a.id_programa = p.id_programa
JOIN public.matriculas m ON a.id_alumno = m.id_alumno
ORDER BY m.id_gestion DESC, m.id_periodo DESC
LIMIT 10;
```

#### Evolución histórica de postulantes vs admitidos por gestión (2000 - 2026):
```sql
SELECT 
    id_gestion,
    count(DISTINCT id_postulante) AS postulantes,
    count(DISTINCT CASE WHEN estado = 'A' THEN id_postulante END) AS admitidos
FROM public.postulantes
GROUP BY id_gestion
ORDER BY id_gestion ASC;
```

## DW - migrator


## RabbitMQ
```yml
version: "3.8"

services:
  rabbitmq:
    image: rabbitmq:4.3-management
    restart: always
    environment:
      RABBITMQ_DEFAULT_USER: admin
      RABBITMQ_DEFAULT_PASS: 2Y4Kvlfa79l2ilSnD3uE+l7A6mLnzwtaw6jrXc3FVJM=
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    ports:
      - "5672:5672"
      - "15672:15672"

volumes:
  rabbitmq_data:

networks:
  default:
    name: dokploy-network
    external: true
```

## DW Migrator
envs:

```
DW_MIGRATOR_VERSION=1.10.0
PGHOST=chronos-dss-dsa-uatf-postgresdw-inzrzk
PGPORT=5432
PGDATABASE=dss_dw
PGUSER=admin
PGPASSWORD=MrJDnqobzlw9U3fApF8T
```

```yml
version: "3.8"

services:
  dw-migrator:
    image: kevin117rodriguez/dss-dw-migrator:${DW_MIGRATOR_VERSION}
    restart: "no"
    environment:
      PGHOST: ${PGHOST}
      PGPORT: "${PGPORT:-5432}"
      PGDATABASE: "${PGDATABASE:-dss_dw}"
      PGUSER: ${PGUSER}
      PGPASSWORD: ${PGPASSWORD}
    networks:
      - chronos-net

networks:
  chronos-net:
    external: true
    name: dokploy-network
```

## dw-control-db-provision
```yml

version: "3.8"

services:
    dw-control-db-provision:
    image: kevin117rodriguez/dss-dw-control-db-provision:1.0.0
    container_name: dw-control-db-provision
    depends_on:
      postgres-dw:
        condition: service_healthy
      dw-migrator:
        condition: service_completed_successfully
    environment:
      PGHOST: postgres-dw
      PGPORT: "5432"
      PGDATABASE: ${POSTGRES_DW_NAME:-dss_dw}
      PGUSER: ${POSTGRES_DW_USER:-admin}
      PGPASSWORD: ${POSTGRES_DW_PASSWORD:-secret-dw-password}
      DW_CONTROL_DB_PASSWORD: ${DW_CONTROL_DB_PASSWORD}
    restart: "no"
    networks:
      - dokploy-network


networks:
  chronos-net:
    external: true
    name: dokploy-network
```

```
POSTGRES_DW_NAME=dss_dw
POSTGRES_DW_USER=admin
POSTGRES_DW_PASSWORD=MrJDnqobzlw9U3fApF8T
DW_CONTROL_DB_PASSWORD=09ba710851009cf8a947e5eae71e009614feb33bd6a902fe1f7cbb30b02a33d9
```
## HOP WEB
```yml
version: "3.8"

services:
  hop-web:
    image: kevin117rodriguez/dss-apache-hop:1.3.1
    restart: always
    environment:
      HOP_PROJECT_NAME: dss-uatf-etl
      HOP_PROJECT_FOLDER: /files/project
      HOP_ENVIRONMENT_NAME: dev
      HOP_ENVIRONMENT_CONFIG_FILE_NAME_PATHS: /files/project/environments/dev-env.json
      HOP_ADDITIONAL_ENVIRONMENT_NAMES: dev,test
      HOP_SHARED_JDBC_FOLDERS: /usr/local/tomcat/jdbc-drivers
    volumes:
      - /opt/chronos/hop/dev-env.json:/files/project/environments/dev-env.json:rw
    ports:
      - "8081:8080"

networks:
  default:
    name: dokploy-network
    external: true
```

## Keycloak
```yml
version: "3.8"

services:
  auth-service:
    image: kevin117rodriguez/dss-auth-service:1.7.0
    restart: always
    environment:
      SPRING_PROFILE_ACTIVE: dev
      SERVER_PORT: 8000
      DB_URI: jdbc:postgresql://chronos-dss-dsa-uatf-authservicedb-4egz2w:5432/dss_identity
      DB_USERNAME: admin
      DB_PASSWORD: zgB5MIjj9U82MklzAZZ0
      KEYCLOAK_ISSUER_URI: http://136.80.32.128:8080/realms/uatf-dss-realm
      KEYCLOAK_JWK_SET_URI: http://keycloak:8080/realms/uatf-dss-realm/protocol/openid-connect/certs
      KEYCLOAK_ADMIN_BASE_URL: http://keycloak:8080
      KEYCLOAK_ADMIN_REALM: uatf-dss-realm
      KEYCLOAK_AUTH_SERVICE_CLIENT_ID: uatf-auth-service
      KEYCLOAK_AUTH_SERVICE_CLIENT_SECRET: 5UepDcOwHlJDq88V3xe8aVpqnwOCHlrcjNHXTbmgsR8tuCyVvK8S2rxFhOh4d53baAZAujbqb9nFB857+Cb/QA==
      RABBITMQ_HOST: rabbitmq
      RABBITMQ_PORT: 5672
      RABBITMQ_USERNAME: admin
      RABBITMQ_PASSWORD: 2Y4Kvlfa79l2ilSnD3uE+l7A6mLnzwtaw6jrXc3FVJM=
      RABBITMQ_VHOST: /
      KEYCLOAK_RESOURCE_ID: uatf-auth-service
      KEYCLOAK_AUDIENCE: uatf-auth-service
      KEYCLOAK_PRINCIPAL_ATTRIBUTE: preferred_username
      AUTH_CORS_ALLOWED_ORIGINS: "*"
    ports:
      - "8000:8000"

networks:
  default:
    name: dokploy-network
    external: true
```



## dw-control-service
```yml
version: "3.8"

services:
  dw-control-service:
    image: kevin117rodriguez/dss-dw-control-service:1.3.0
    restart: always
    environment:
      DW_CONTROL_PROFILE: dev
      DW_CONTROL_PORT: 8090
      DW_CONTROL_OPENAPI_ENABLED: "true"
      DW_CONTROL_DB_URL: jdbc:postgresql://chronos-dss-dsa-uatf-postgresdw-3o33dw:5432/dss_dw
      DW_CONTROL_DB_USERNAME: dw_control_runtime
      DW_CONTROL_DB_PASSWORD: 0cb250383a651e12b1e7075de463e18e
      DW_CONTROL_DB_POOL_SIZE: 8
      DW_CONTROL_DB_CONNECTION_TIMEOUT_MS: 5000
      KEYCLOAK_ISSUER_URI: http://136.80.32.128:8080/realms/uatf-dss-realm
      KEYCLOAK_JWK_SET_URI: http://keycloak:8080/realms/uatf-dss-realm/protocol/openid-connect/certs
      KEYCLOAK_DW_CONTROL_AUDIENCE: dw-control-service
      KEYCLOAK_DW_CONTROL_CLIENT_ID: dw-control-service
      KEYCLOAK_PERMISSIONS_CLIENT_ID: dss-permissions
      DW_CONTROL_LEGACY_ROLES_ENABLED: "true"
    ports:
      - "8090:8090"

networks:
  default:
    name: dokploy-network
    external: true
```

## OLAP
```yml
version: "3.8"

services:
  olap-service:
    image: kevin117rodriguez/dss-olap-service:1.1.0
    restart: always
    environment:
      SAIKU_HOME: /app/saiku-home
      SAIKU_DEMO: "false"
      SAIKU_AI_POLICY: aggregated
      SAIKU_AI_KANONYMITY: "5"
      SAIKU_ADMIN_PASSWORD: "AdminSecret2026!"
      KEYCLOAK_ISSUER_URI: http://136.80.32.128:8080/realms/uatf-dss-realm
      KEYCLOAK_JWK_SET_URI: http://keycloak:8080/realms/uatf-dss-realm/protocol/openid-connect/certs
      KEYCLOAK_OLAP_AUDIENCE: olap-service
      KEYCLOAK_OLAP_CLIENT_ID: olap-service
      KEYCLOAK_PERMISSIONS_CLIENT_ID: dss-permissions
      OLAP_LEGACY_ROLES_ENABLED: "true"
    ports:
      - "8082:8080"
    volumes:
      - olap_home:/app/saiku-home
    networks:
      - default

volumes:
  olap_home:
    external: true

networks:
  default:
    name: dokploy-network
    external: true
```
## BFF
```yml
version: "3.8"

services:
  bff:
    image: kevin117rodriguez/dss-bff:1.6.0
    restart: always
    environment:
      PORT: 3006
      KEYCLOAK_URL: http://136.80.32.128:8080
      KEYCLOAK_REALM: uatf-dss-realm
      KEYCLOAK_AUDIENCE: uatf-auth-service
      KEYCLOAK_ROLE_CLIENT_ID: uatf-auth-service
      KEYCLOAK_BFF_CLIENT_ID: dss-bff
      KEYCLOAK_BFF_CLIENT_SECRET: xauaIv2JykbbL9Jm5JGct5PT2ZFLOQJOXp0rrmwP02lLL7T7Yzq1bpWQmjzWkWS3sdnhIUXTWaFtX970ZuSyZz
      KEYCLOAK_BFF_REDIRECT_URI: http://136.80.32.128:3006/api/auth/callback
      KEYCLOAK_BFF_POST_LOGOUT_REDIRECT_URI: http://136.80.32.128:3000/login
      AUTH_SERVICE_URL: http://auth-service:8000
      DW_CONTROL_SERVICE_URL: http://dw-control-service:8090
      OLAP_SERVICE_URL: http://olap-service:8080
      KEYCLOAK_OLAP_CLIENT_ID: olap-service
      KEYCLOAK_PERMISSIONS_CLIENT_ID: dss-permissions
      OLAP_LEGACY_ROLES_ENABLED: "true"
      OLAP_ACADEMIC_SCOPE_FILTERS: '{"faculty":{"dimension":"Ámbito de facultad","hierarchy":"Facultad","level":"Facultad","memberTemplate":"[Ámbito de facultad].[Facultad].[Facultad].&[{id}]"},"career":{"dimension":"Ámbito de carrera","hierarchy":"Carrera","level":"Carrera","memberTemplate":"[Ámbito de carrera].[Carrera].[Carrera].&[{id}]"}}'
      PREDICTION_SERVICE_URL: http://prediction-service:8000
      BFF_ALLOWED_ORIGINS: http://136.80.32.128:3000,http://136.80.32.128:3001,http://136.80.32.128:3002,http://136.80.32.128:3003,http://136.80.32.128:3004,http://136.80.32.128:3005,http://136.80.32.128:3006,http://localhost:3000,http://localhost:3001,http://localhost:3002,http://localhost:3003,http://localhost:3004,http://localhost:3006
      BFF_DEFAULT_POST_LOGIN_REDIRECT_URI: http://136.80.32.128:3000/auth/callback
      BFF_SESSION_SECRET: a987f6e5d4c3b2a19876543210fedcba876543210abcdef0123456789abcdef
    ports:
      - "3006:3006"
    networks:
      - default

networks:
  default:
    name: dokploy-network
    external: true
```

## Despliegue de Frontends y Dashboards

Puedes desplegarlos pegando su definición Docker Compose en cada una de las tarjetas que ya tienes creadas en Dokploy:

#### 1. `landing` (Puerto Host `3010`)
```yaml
version: "3.8"

services:
  landing:
    image: kevin117rodriguez/dss-landing:1.0.1
    restart: always
    environment:
      PORT: 3000
      NEXT_PUBLIC_BFF_URL: http://136.80.32.128:3006
      NEXT_PUBLIC_LANDING_URL: http://136.80.32.128:3010
      NEXT_PUBLIC_ADMIN_PORTAL_URL: http://136.80.32.128:3001
      NEXT_PUBLIC_DECANO_DASHBOARD_URL: http://136.80.32.128:3002
      NEXT_PUBLIC_DIRECTOR_DASHBOARD_URL: http://136.80.32.128:3003
      NEXT_PUBLIC_RECTOR_DASHBOARD_URL: http://136.80.32.128:3004
      NEXT_PUBLIC_DOCS_PORTAL_URL: http://136.80.32.128:3005
      NEXT_PUBLIC_OLAP_WORKSPACE_URL: http://136.80.32.128:3007
    ports:
      - "3010:3000"
    networks:
      - default

networks:
  default:
    name: dokploy-network
    external: true
```

---

#### 2. `admin-portal` (Puerto Host `3001`)
```yaml
version: "3.8"

services:
  admin-portal:
    image: kevin117rodriguez/dss-admin-portal:1.4.1
    restart: always
    environment:
      PORT: 3000
      NEXT_PUBLIC_BFF_URL: http://136.80.32.128:3006
      NEXT_PUBLIC_LANDING_URL: http://136.80.32.128:3010
      NEXT_PUBLIC_ADMIN_PORTAL_URL: http://136.80.32.128:3001
      NEXT_PUBLIC_DECANO_DASHBOARD_URL: http://136.80.32.128:3002
      NEXT_PUBLIC_DIRECTOR_DASHBOARD_URL: http://136.80.32.128:3003
      NEXT_PUBLIC_RECTOR_DASHBOARD_URL: http://136.80.32.128:3004
    ports:
      - "3001:3000"
    networks:
      - default

networks:
  default:
    name: dokploy-network
    external: true
```

---

#### 3. `rector-dashboard` (Puerto Host `3004`)
```yaml
version: "3.8"

services:
  rector-dashboard:
    image: kevin117rodriguez/dss-rector-dashboard:1.3.1
    restart: always
    environment:
      PORT: 3000
      NEXT_PUBLIC_BFF_URL: http://136.80.32.128:3006
      NEXT_PUBLIC_LANDING_URL: http://136.80.32.128:3010
      NEXT_PUBLIC_ADMIN_PORTAL_URL: http://136.80.32.128:3001
      NEXT_PUBLIC_DECANO_DASHBOARD_URL: http://136.80.32.128:3002
      NEXT_PUBLIC_DIRECTOR_DASHBOARD_URL: http://136.80.32.128:3003
      NEXT_PUBLIC_RECTOR_DASHBOARD_URL: http://136.80.32.128:3004
    ports:
      - "3004:3000"
    networks:
      - default

networks:
  default:
    name: dokploy-network
    external: true
```

---

#### 4. `decano-dashboard` (Puerto Host `3002`)
```yaml
version: "3.8"

services:
  decano-dashboard:
    image: kevin117rodriguez/dss-decano-dashboard:1.1.1
    restart: always
    environment:
      PORT: 3000
      NEXT_PUBLIC_BFF_URL: http://136.80.32.128:3006
      NEXT_PUBLIC_LANDING_URL: http://136.80.32.128:3010
      NEXT_PUBLIC_ADMIN_PORTAL_URL: http://136.80.32.128:3001
      NEXT_PUBLIC_DECANO_DASHBOARD_URL: http://136.80.32.128:3002
      NEXT_PUBLIC_DIRECTOR_DASHBOARD_URL: http://136.80.32.128:3003
      NEXT_PUBLIC_RECTOR_DASHBOARD_URL: http://136.80.32.128:3004
    ports:
      - "3002:3000"
    networks:
      - default

networks:
  default:
    name: dokploy-network
    external: true
```

---

#### 5. `director-dashboard` (Puerto Host `3003`)
```yaml
version: "3.8"

services:
  director-dashboard:
    image: kevin117rodriguez/dss-director-dashboard:1.1.1
    restart: always
    environment:
      PORT: 3000
      NEXT_PUBLIC_BFF_URL: http://136.80.32.128:3006
      NEXT_PUBLIC_LANDING_URL: http://136.80.32.128:3010
      NEXT_PUBLIC_ADMIN_PORTAL_URL: http://136.80.32.128:3001
      NEXT_PUBLIC_DECANO_DASHBOARD_URL: http://136.80.32.128:3002
      NEXT_PUBLIC_DIRECTOR_DASHBOARD_URL: http://136.80.32.128:3003
      NEXT_PUBLIC_RECTOR_DASHBOARD_URL: http://136.80.32.128:3004
    ports:
      - "3003:3000"
    networks:
      - default

networks:
  default:
    name: dokploy-network
    external: true
```

---

#### 6. `docs-portal` (Puerto Host `3005`)
```yaml
version: "3.8"

services:
  docs-portal:
    image: kevin117rodriguez/dss-docs-portal:1.0.1
    restart: always
    environment:
      PORT: 3000
    ports:
      - "3005:3000"
    networks:
      - default

networks:
  default:
    name: dokploy-network
    external: true
```

---

#### 7. `olap-workspace` (Puerto Host `3007`)
```yaml
version: "3.8"

services:
  olap-workspace:
    image: kevin117rodriguez/dss-olap-workspace:1.1.1
    restart: always
    environment:
      PORT: 3000
      NEXT_PUBLIC_BFF_URL: http://136.80.32.128:3006
    ports:
      - "3007:3000"
    networks:
      - default

networks:
  default:
    name: dokploy-network
    external: true
```

Puedes ir desplegando comenzando por **`landing`** y confirmarme para verificar que se sirva la interfaz web.


Analyzed docker-compose.yml:L1-120
Analyzed docker-compose.yml:L121-300
Analyzed docker-compose.yml:L301-500
Analyzed docker-compose.yml:L501-635

A continuación tienes el desglose completo y detallado de **todos los servicios del `docker-compose.yml` principal**, agrupados por capa arquitectónica, con su nombre, imagen, puertos y la descripción de su rol dentro del ecosistema **CHRONOS DSS (UATF)**:

---

### 1. Capa de Infraestructura (Bases de Datos y Mensajería)

#### 1. `auth-service-db`
* **Imagen:** `postgres:15-alpine`
* **Puerto interno:** `5432` (mapeado localmente a `5433`)
* **Descripción:** Base de datos PostgreSQL relacional dedicada a la capa de **Identidad y Seguridad**. Aloja dos esquemas principales:
  1. `keycloak`: almacena realms, clientes OIDC, usuarios, credenciales, sesiones y roles de Keycloak.
  2. `auth-service`: almacena metadatos extendidos de usuarios, auditoría de autenticación y asignación contextual universitaria.

#### 2. `postgres-dw`
* **Imagen:** `postgres:15-alpine`
* **Puerto interno:** `5432` (mapeado localmente a `5434`)
* **Descripción:** El **Data Warehouse Relacional (DW)** central del proyecto. Implementa el modelo dimensional (Star Schema) bajo la metodología HEFESTO v2:
  * Tablas de hechos: `fact_rendimiento_academico`, retención, titulación y deserciones.
  * Dimensiones: `dim_estudiante`, `dim_docente`, `dim_materia`, `dim_carrera`, `dim_facultad`, `dim_tiempo`.

#### 3. `rabbitmq`
* **Imagen:** `rabbitmq:4.3-management`
* **Puertos:** `5672` (AMQP mensajería), `15672` (UI de administración Web)
* **Descripción:** Broker de mensajería asíncrona orientado a eventos. Facilita la comunicación desacoplada:
  * Publicación de eventos de login/auditoría emitidos por Keycloak y `auth-service`.
  * Encolamiento de tareas pesadas de entrenamiento e inferencia de Machine Learning hacia los workers de predicción.

---

### 2. Capa de Migración e Inicialización (Tareas One-Shot)

#### 4. `dw-migrator`
* **Imagen:** `postgres:15-alpine` / `kevin117rodriguez/dss-dw-migrator:1.7.1`
* **Tipo:** Contenedor de inicialización (se ejecuta una sola vez al inicio).
* **Descripción:** Ejecutor automatizado de migraciones SQL para el Data Warehouse. Aplica secuencialmente las **61 migraciones** de esquema DDL, creación de esquemas (`dw`, `staging`), índices B-Tree, constraints e inicialización de tablas de control.

#### 5. `dw-control-db-provision`
* **Imagen:** `postgres:15-alpine`
* **Tipo:** Contenedor de inicialización (se ejecuta tras `dw-migrator`).
* **Descripción:** Script de provisión de privilegios de mínimo privilegio. Crea y ajusta los roles de base de datos `dw_control_runtime` y `dw_olap_runtime`, asegurando que los servicios de consulta tengan permisos estrictamente acotados (SELECT para OLAP, control de carga para ETL).

#### 6. `olap-home-init`
* **Imagen:** `kevin117rodriguez/dss-olap-service:1.1.0`
* **Tipo:** Contenedor de inicialización de volumen.
* **Descripción:** Inicializa el directorio de trabajo persistente del motor Saiku (`/app/saiku-home`). Inyecta el catálogo Mondrian XML (`uatf-rendimiento-academico.xml`) y configura el datasource dinámico `.sds` para enlazar Saiku con `postgres-dw`.

---

### 3. Capa de Seguridad, Control y ETL (Backends Core)

#### 7. `keycloak`
* **Imagen:** `kevin117rodriguez/dss-keycloak:1.4.0`
* **Puertos:** `8080` (HTTP/OIDC), `9000` (Métricas/Salud)
* **Descripción:** Servidor de **Gestión de Identidad y Acceso (IAM / SSO)** centralizado. Emite tokens JWT (OAuth2 / OpenID Connect) con el realm `uatf-dss-realm`. Controla el inicio de sesión unificado, roles institucionales (Rector, Decano, Director, Admin) y autenticación multifactor.
- ENVs
```
KC_HOSTNAME=http://3.141.248.125/
IAM_DB_HOST=chronos-dss-dsa-uatf-authservicedb-z2y0fr
KC_DB_USERNAME=keycloak_user
KC_DB_PASSWORD=FxL1Z8aVtwdNQgD6L9ycwZQkBepEFdGQMNbC2TnaS0zy7WtOskWLVkUlt39+slwwn0ln9r6ysjlnTL20vAKKeQ==

KC_BOOTSTRAP_ADMIN_USERNAME=dss_keycloak_admin
KC_BOOTSTRAP_ADMIN_PASSWORD=f69d79ce441538df6fe9db40fb55c0da
KEYCLOAK_BFF_CLIENT_SECRET=xauaIv2JykbbL9Jm5JGct5PT2ZFLOQJOXp0rrmwP02lLL7T7Yzq1bpWQmjzWkWS3sdnhIUXTWaFtX970ZuSyZz
KEYCLOAK_OLAP_CLIENT_SECRET=BSfdq/oARrBq0J9TJpTdymKvU2JvVaRoSN04Vi4D8gD4nx6FinTT7nWYdKxDEg7IOAZOSMCngb6eG3kTAOkkwA==
KEYCLOAK_AUTH_SERVICE_CLIENT_SECRET=qaLR5qLVmLcJJf172upK-R30fRltx60B9NYqXcRHc1w
RABBITMQ_HOST=3.141.248.125
RABBITMQ_PORT=5672
RABBITMQ_USERNAME=admin
RABBITMQ_PASSWORD=2Y4Kvlfa79l2ilSnD3uE+l7A6mLnzwtaw6jrXc3FVJM=

RABBITMQ_VHOST=/
```
---
```yml
version: "3.8"

services:
  keycloak:
    image: kevin117rodriguez/dss-keycloak:1.8.0
    restart: unless-stopped
    command: >
      start-dev
      --import-realm
      --db=postgres
      --db-url=jdbc:postgresql://auth-service-db:5432/dss_identity
      --db-schema=keycloak
      --db-username=${KC_DB_USERNAME}
      --db-password=${KC_DB_PASSWORD}
      --hostname-strict=false
      --proxy-headers=xforwarded
      --http-enabled=true
      --health-enabled=true
      --metrics-enabled=true
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: ${KC_BOOTSTRAP_ADMIN_USERNAME}
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KC_BOOTSTRAP_ADMIN_PASSWORD}
      KEYCLOAK_BFF_CLIENT_SECRET: ${KEYCLOAK_BFF_CLIENT_SECRET:?KEYCLOAK_BFF_CLIENT_SECRET must be set}
      KEYCLOAK_OLAP_CLIENT_SECRET: ${KEYCLOAK_OLAP_CLIENT_SECRET:?KEYCLOAK_OLAP_CLIENT_SECRET must be set}
      KEYCLOAK_AUTH_SERVICE_CLIENT_SECRET: ${KEYCLOAK_AUTH_SERVICE_CLIENT_SECRET:?KEYCLOAK_AUTH_SERVICE_CLIENT_SECRET must be set}
      RABBITMQ_HOST: ${RABBITMQ_HOST}
      RABBITMQ_PORT: ${RABBITMQ_PORT}
      RABBITMQ_USERNAME: ${RABBITMQ_USERNAME}
      RABBITMQ_PASSWORD: ${RABBITMQ_PASSWORD}
      RABBITMQ_VHOST: ${RABBITMQ_VHOST}
    ports:
      - "127.0.0.1:8080:8080"   # Solo loopback, nunca 0.0.0.0
      - "127.0.0.1:9000:9000"   # Health/metrics (interno)
      - "127.0.0.1:3006:3006"   # BFF: comparte la red de este contenedor (ver servicio bff)
    depends_on:
      auth-service-db:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    networks:
      - dss-net
    healthcheck:
      test: ["CMD-SHELL", "curl --fail --silent --show-error http://localhost:9000/health/ready | grep -q '\"status\"[[:space:]]*:[[:space:]]*\"UP\"'"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 60s
    networks:
      - chronos-net

networks:
  chronos-net:
    external: true
    name: dokploy-network
```

#### 8. `auth-service`
* **Imagen:** `kevin117rodriguez/dss-auth-service:1.7.0`
* **Puerto:** `8000`
* **Descripción:** Microservicio Spring Boot que extiende la lógica de negocio de autenticación y autorización. Gestiona la sincronización de identidades entre los sistemas legados y Keycloak, gestiona perfiles de usuario, bitácoras de auditoría y políticas de contexto universitario.

#### 9. `dw-control-service`
* **Imagen:** `kevin117rodriguez/dss-dw-control-service:1.3.0`
* **Puerto:** `8090`
* **Descripción:** Servicio Spring Boot que actúa como el **Load Manager (LM)** del Data Warehouse. Orquesta y monitorea las ejecuciones de los flujos ETL, registra estados de ingesta, reconcilia locks de carga y expone métricas operativas del estado del DW.

#### 10. `hop-server`
* **Imagen:** `kevin117rodriguez/dss-apache-hop-server:1.3.1`
* **Puerto interno:** `8080` (no expuesto al host, solo para `dw-control-service`)
* **Descripción:** Servidor de ejecución headless de **Apache Hop**. Es el motor que ejecuta físicamente los pipelines y workflows de extracción, transformación y carga (ETL) desde las fuentes transaccionales hacia el Data Warehouse.

#### 11. `hop-web`
* **Imagen:** `kevin117rodriguez/dss-apache-hop:1.3.1`
* **Puerto:** `8081`
* **Descripción:** Entorno gráfico web de desarrollo y diseño de pipelines ETL de Apache Hop. Permite a los ingenieros de datos inspeccionar, diseñar y depurar transformaciones `.hpl` y workflows `.hwf` directamente desde el navegador.

---

### 4. Capa de Analítica Multidimensional y Machine Learning

#### 12. `olap-service`
* **Imagen:** `kevin117rodriguez/dss-olap-service:1.1.0`
* **Puerto:** `8088` (o `8082`)
* **Descripción:** Motor analítico **ROLAP (Saiku / Mondrian)**. Procesa consultas en lenguaje MDX (Multi-Dimensional eXpressions) contra el Star Schema en PostgreSQL. Permite operaciones de Drill-down, Roll-up, Slice & Dice sobre el rendimiento académico universitario con políticas de k-anonimato ($k=5$).
ENVs:
```
OLAP_DB_USER=dw_olap_runtime
OLAP_DB_PASSWORD=EE82AECAA8001766BDBD107F86AB656C1BF3397915157E8D6F4DC0BA4A25C2B7
POSTGRES_DW_NAME=dss_dw
SAIKU_ADMIN_PASSWORD=admin
```

```yml
version: "3.8"

services:
  olap-home-init:
    image: kevin117rodriguez/dss-olap-home-init:1.0.0
    container_name: olap-home-init
    restart: "no"
    environment:
      OLAP_DB_USER: ${OLAP_DB_USER}
      OLAP_DB_PASSWORD: ${OLAP_DB_PASSWORD}
      OLAP_DB_NAME: ${POSTGRES_DW_NAME}
      OLAP_DB_HOST: chronos-dss-dsa-uatf-postgresdw-inzrzk
      OLAP_DB_PORT: "5432"
    volumes:
      - saiku-home-data:/app/saiku-home
    networks:
      - dokploy-network

  olap-service:
    image: kevin117rodriguez/dss-olap-service:1.4.0
    container_name: olap-service
    depends_on:
      olap-home-init:
        condition: service_completed_successfully
    environment:
      SAIKU_HOME: /app/saiku-home
      SAIKU_DEMO: "false"
      SAIKU_ADMIN_PASSWORD: ${SAIKU_ADMIN_PASSWORD}
      KEYCLOAK_ISSUER_URI: http://keycloak:8080/realms/uatf-dss-realm
      KEYCLOAK_JWK_SET_URI: http://keycloak:8080/realms/uatf-dss-realm/protocol/openid-connect/certs
      KEYCLOAK_OLAP_AUDIENCE: olap-service
      KEYCLOAK_PERMISSIONS_CLIENT_ID: dss-permissions
    volumes:
      - saiku-home-data:/app/saiku-home
    restart: unless-stopped
    networks:
      - dokploy-network

volumes:
  saiku-home-data:

networks:
  dokploy-network:
    external: true
```

#### 13. `prediction-service`
* **Imagen:** `ghcr.io/kevin-117/prediction-service-api:latest`
* **Puertos:** `8000` (interno) / `18007` (host)
* **Descripción:** API REST de inferencia basada en **FastAPI**. Expone endpoints para solicitar predicciones de riesgo de deserción y rendimiento estudiantil, valida esquemas con Pydantic y encola solicitudes asíncronas en RabbitMQ.

#### 14. `prediction-worker`
* **Imagen:** `ghcr.io/kevin-117/prediction-service-worker:latest`
* **Descripción:** Worker de **Celery** dedicado al entrenamiento intensivo de modelos predictivos (scikit-learn / XGBoost). Procesa lotes históricos pesados, ejecuta validación cruzada y genera artefactos de modelos versionados.

#### 15. `prediction-publisher`
* **Imagen:** `ghcr.io/kevin-117/prediction-service-worker:latest`
* **Descripción:** Worker especializado de Celery para **scoring masivo en lote**. Calcula puntuaciones predictivas sobre cohortes estudiantiles completas y persiste las probabilidades en tablas analíticas del DW sin bloquear la cola de entrenamiento.

---

### 5. Capa de Agregación y Gateway (BFF)

#### 16. `bff` (Backend for Frontend)
* **Imagen:** `kevin117rodriguez/dss-bff:1.6.0`
* **Puerto:** `3006`
* **Descripción:** Puerta de enlace (API Gateway / Agregador) construida en **Next.js / Node.js**.
  * Valida tokens JWT contra Keycloak y administra cookies de sesión HTTP-only seguras.
  * Agrega datos combinados de `auth-service`, `dw-control-service`, `olap-service` y `prediction-service`.
  * Filtra el ámbito académico de cada usuario (por ejemplo, restringe los datos de un Decano únicamente a su Facultad).

---

### 6. Capa de Presentación (Portales y Dashboards Web)

Todos desarrollados en **Next.js** y optimizados para cada rol de toma de decisiones institucional:

#### 17. `landing`
* **Imagen:** `kevin117rodriguez/dss-landing:1.0.1`
* **Puerto:** `3000` (o `3010`)
* **Descripción:** Portal público institucional y punto de acceso al sistema. Presenta la identidad del proyecto CHRONOS DSS y el botón de inicio de sesión SSO centralizado.

#### 18. `admin-portal`
* **Imagen:** `kevin117rodriguez/dss-admin-portal:1.4.1`
* **Puerto:** `3001`
* **Descripción:** Consola administrativa para la gestión de usuarios, roles, auditoría de accesos y supervisión operativa de la plataforma.

#### 19. `decano-dashboard`
* **Imagen:** `kevin117rodriguez/dss-decano-dashboard:1.1.1`
* **Puerto:** `3002`
* **Descripción:** Tablero de control analítico con métricas agregadas por Facultad: tasas de aprobación por carrera, retención estudiantil e indicadores de desempeño docente a nivel de su unidad académica.

#### 20. `director-dashboard`
* **Imagen:** `kevin117rodriguez/dss-director-dashboard:1.1.1`
* **Puerto:** `3003`
* **Descripción:** Tablero táctico para Directores de Carrera: análisis detallado de asignaturas críticas, índice de reprobación por materia, carga horaria y seguimiento individual de alertas de riesgo de deserción.

#### 21. `rector-dashboard`
* **Imagen:** `kevin117rodriguez/dss-rector-dashboard:1.3.1`
* **Puerto:** `3004`
* **Descripción:** Tablero estratégico para el Rectorado y Vicerrectorado: visión macro de toda la universidad, comparativa inter-facultades, evolución histórica plurianual y proyección de graduados.

---

### Servicios Complementarios del Ecosistema

* **`docs-portal`** (`3005`): Portal de documentación técnica interactiva y diccionarios de datos del Data Warehouse.
* **`olap-workspace`** (`3007`): Interfaz interactiva de exploración dimensional libre (cubos OLAP) integrada con Saiku.
* **`oltp-jachasun`** (`5435`): Base de datos transaccional origen (PostgreSQL) con 3,398 estudiantes y 97,060 notas para alimentar el ETL.
* **`3dokploy`** (`3009`): Visualizador 3D isométrico en tiempo real del estado de los contenedores y recursos en Dokploy.

Listed 0 tasks
Ran check Dokploy health after restart
Checked task Check Dokploy health after restart

He verificado el estado del entorno tras el reinicio del servicio:

* **Instancia EC2 & Elastic IP (`3.141.248.125`):** Operativa y respondiendo sin problemas.
* **Dokploy:** Activo y saludable (**HTTP 200 OK** en [http://3.141.248.125:3000](http://3.141.248.125:3000)).
* **Seguridad AWS:** La regla para tu IP en el puerto `18443` (Grafana) y el resto de accesos siguen intactos.

Quedo atento a tus indicaciones sobre qué servicio deseas revisar o cómo proceder.