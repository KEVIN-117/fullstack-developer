# 🏛️ Guía Arquitectónica y Plan de Hardening: Capa de Persistencia (AUTH-2-2)

**Autor:** Principal Software Architect  
**Módulo:** `auth-service` / Capa de Adaptadores Secundarios (`adapter/out/persistence`)  
**Contexto:** Issue #5 — *Implementación de Persistencia (Adaptadores JPA y Mappers)*  
**Fecha:** 2026-08-14  

---

## 1. 📋 Resumen Ejecutivo

En el contexto de la **Issue #5 (AUTH-2-2)**, se logró desacoplar con éxito el Núcleo de Dominio (`domain.model`) de la Infraestructura Relacional (`adapter.out.persistence`), implementando los puertos de salida mediante Spring Data JPA y MapStruct.

El objetivo de este documento es establecer las **mejores prácticas, lineamientos de hardening y optimizaciones de bajo riesgo** para consolidar la persistencia antes de avanzar a los Casos de Uso de Aplicación y la integración con Keycloak.

```text
       Dominio Puro (Records Inmutables)
                       ▲
                       │ (UserPersistenceMapper / AcademicContextMapper)
                       ▼
       Entidades JPA (Hibernate / PostgreSQL)
                       │
       ┌───────────────┴───────────────┐
       ▼                               ▼
Políticas de Transacción        Estrategia de Fetching
(readOnly = true / Atomic)     (EntityGraph vs Lazy Loading)
```

---

## 2. 🛡️ Dimensiones de Hardening en Persistencia

---

### Dimensión 1: Control Transaccional Explícito (`@Transactional`)

#### 📌 Situación Actual
Los adaptadores secundarios (`UserRepositoryAdapter`, `RoleRepositoryAdapter`, `UserAcademicContextAdapter`) ejecutan operaciones directamente sobre los repositorios Spring Data sin declarar límites transaccionales explícitos en sus métodos de lectura y escritura.

#### 🎯 Recomendación Arquitectónica
1. **Lecturas de Solo Lectura (`readOnly = true`):**
   - Desactiva el mecanismo de *dirty checking* (seguimiento de cambios en memoria) y la creación de snapshots en la sesión de Hibernate.
   - Reduce drásticamente el consumo de memoria heap y mejora el throughput en endpoints de alta frecuencia.
2. **Escrituras Atómicas:**
   - Garantiza que operaciones como el *Soft Delete* (lectura + cambio de estado + guardado) se ejecuten bajo una única transacción de base de datos.

#### 💻 Implementación de Referencia:
```java
@Repository
@Transactional(readOnly = true) // Default para todas las lecturas
public class UserRepositoryAdapter implements UserRepository {

    private final SpringDataUserRepository springDataRepository;
    private final UserPersistenceMapper mapper;

    @Override
    @Transactional // Override atómico para mutaciones
    public User save(User user) {
        UserEntity entity = mapper.toEntity(user);
        UserEntity savedEntity = springDataRepository.save(entity);
        return mapper.toDomain(savedEntity);
    }

    @Override
    @Transactional
    public void delete(UUID id) {
        UserEntity entity = springDataRepository.findById(id)
                .orElseThrow(UserNotFoundException::new);
        entity.setActive(false);
        springDataRepository.save(entity);
    }

    @Override
    public Optional<User> findById(UUID id) {
        return springDataRepository.findById(id).map(mapper::toDomain);
    }
}
```

---

### Dimensión 2: Estrategia de Fetching y Prevención del Problema N+1

#### 📌 Situación Actual
En `UserEntity.java`, las relaciones con `RoleEntity` (`@ManyToMany`) y `UserAcademicContextEntity` (`@OneToMany`) utilizan la estrategia predeterminada `FetchType.LAZY`.

#### 🎯 Riesgo Arquitectónico
- Si en futuras consultas de autenticación se requiere cargar el usuario junto con sus roles en un solo viaje de red (Round-Trip SQL), acceder a `user.getRoles()` fuera de la transacción puede provocar un `LazyInitializationException` o disparar $N+1$ consultas adicionales a la base de datos.

#### 🎯 Solución Recomendada: `@EntityGraph`
Declarar grafos de entidad para consultas especializadas en `SpringDataUserRepository`:
```java
public interface SpringDataUserRepository extends JpaRepository<UserEntity, UUID> {

    @EntityGraph(attributePaths = {"roles"})
    Optional<UserEntity> findWithRolesByKeycloakId(UUID keycloakId);

    @EntityGraph(attributePaths = {"roles", "academicContexts"})
    Optional<UserEntity> findFullProfileById(UUID id);
}
```

---

### Dimensión 3: Contratos de Identidad (`equals` & `hashCode`) en Entidades JPA

#### 📌 Situación Actual
Las entidades JPA utilizan `@Getter` y `@Setter` de Lombok sin definir `equals()` ni `hashCode()`, heredando la igualdad de identidad de memoria (`Object.equals`).

#### 🎯 Riesgo Arquitectónico
- Si se agregan entidades a colecciones `Set<RoleEntity>` o `Set<UserEntity>` a través de diferentes sesiones de Hibernate (o tras una reconexión), Hibernate puede tratarlas como instancias distintas aunque representen la misma fila en PostgreSQL.
- **Antipatròn a Evitar:** Nunca usar `@EqualsAndHashCode` de Lombok sobre todas las propiedades, ya que genera recursión infinita (`StackOverflowError`) en relaciones bidireccionales (`UserEntity <-> RoleEntity`).

#### 🎯 Regla de Diseño para Entidades:
- Implementar `equals()` y `hashCode()` basados en la **Identidad de Negocio (Natural ID)** o la clave primaria inmutable:
```java
// En UserEntity:
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof UserEntity that)) return false;
    return keycloakId != null && keycloakId.equals(that.keycloakId);
}

@Override
public int hashCode() {
    return getClass().hashCode();
}
```

---

### Dimensión 4: Supresión y Política Explícita de Mappers MapStruct

#### 📌 Situación Actual
MapStruct emite advertencias durante la compilación indicando propiedades de destino no mapeadas (`roles`, `academicContexts` en `UserEntity`).

#### 🎯 Recomendación Arquitectónica
Para mantener compilaciones con **Cero Advertencias (`0 Warnings`)** y máxima claridad documental:
1. Configurar la política de reporte en los mappers:
```java
@Mapper(
    componentModel = "spring",
    unmappedTargetPolicy = ReportingPolicy.IGNORE
)
public interface UserPersistenceMapper { ... }
```
2. O explicitar el ignorado de propiedades de colección no requeridas en el mapeo inicial del usuario:
```java
@Mapping(target = "roles", ignore = true)
@Mapping(target = "academicContexts", ignore = true)
UserEntity toEntity(User domain);
```

---

### Dimensión 5: Auditoría y Metadatos Temporales (`@CreatedDate`, `@LastModifiedDate`)

#### 📌 Situación Actual
La base de datos maneja `created_at` y `updated_at` a través de defaults SQL y un Trigger `trg_users_updated_at`. En `UserEntity`, estas columnas no están expuestas.

#### 🎯 Recomendación Arquitectónica
Mapear las columnas con protección de escritura para que la aplicación tenga visibilidad de las marcas de tiempo sin interferir con los triggers de PostgreSQL:
```java
@Column(name = "created_at", nullable = false, updatable = false, insertable = false)
private Instant createdAt;

@Column(name = "updated_at", nullable = false, insertable = false, updatable = false)
private Instant updatedAt;
```

---

### Dimensión 6: Control de Concurrencia Optimista (`@Version`)

#### 📌 Justificación Arquitectónica
- El servicio recibe eventos asíncronos de Keycloak (ej. creación y actualización inmediata).
- Añadir `@Version` previene que una actualización desactualizada sobreescriba cambios más recientes (*Lost Update Problem*), lanzando `OptimisticLockException` de manera controlada.
```java
@Version
@Column(name = "version")
private Long version;
```
*(Nota: Requiere agregar la columna `version INT NOT NULL DEFAULT 0` en una futura migración Flyway `V2`).*

---

### Dimensión 7: Hardening de Tests de Integración (Restricciones CHECK)

#### 📌 Objetivo de Calidad
Comprobar que la base de datos PostgreSQL real valida las restricciones del modelo relacional definidas en `V1__init_schema.sql`:
1. **Restricción `chk_career_requires_faculty`:**
   - Validar que intentar guardar un `UserAcademicContextEntity` con `faculty_id = NULL` y `career_id = 10` lance una excepción de violación de integridad (`DataIntegrityViolationException`).
2. **Restricción `uc_users_email` y `uc_users_keycloak_id`:**
   - Validar el rechazo a nivel de base de datos de duplicados concurrentes.

---

## 📊 Matriz de Priorización de Mejoras

| # | Tarea de Hardening | Esfuerzo | Impacto | Prioridad Recomendada |
| :---: | :--- | :---: | :---: | :---: |
| **1** | Añadir `@Transactional(readOnly = true)` en Adaptadores | Muy Bajo | Alto | 🟢 Inmediata |
| **2** | Configurar `unmappedTargetPolicy = ReportingPolicy.IGNORE` en Mappers | Muy Bajo | Medio | 🟢 Inmediata |
| **3** | Implementar `equals()` y `hashCode()` basados en Natural ID | Bajo | Alto | 🟡 Corto Plazo |
| **4** | Mapear columnas de auditoría `createdAt`/`updatedAt` en JPA | Bajo | Medio | 🟡 Corto Plazo |
| **5** | Definir `@EntityGraph` para consultas de autenticación completa | Medio | Alto | 🔵 Épica 3 (Seguridad) |
| **6** | Implementar `@Version` (Concurrencia Optimista) con Flyway V2 | Medio | Medio | 🔵 Épica 3 / Webhooks |

---

## 🎯 Conclusión Arquitectónica
La capa de persistencia actual es **robusta, limpia y cumple al 100% los criterios de aceptación de la Issue #5**. Las mejoras descritas en este documento servirán como guía de endurecimiento progresivo conforme se avance a los Casos de Uso de Aplicación y la capa de Autenticación/Tokens JWT.
