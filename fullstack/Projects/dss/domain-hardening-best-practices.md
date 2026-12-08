# 🏛️ Plan de Arquitectura: Hardening y Mejores Prácticas del Dominio (Auth Service)

**Proyecto:** UATF Decision Support System (DSS)  
**Módulo:** `auth-service`  
**Referencia:** Issue #4 `[AUTH-2-1] Modelado del Dominio (Entidades y Reglas de Negocio)`  
**Rol:** Staff/Principal Software Architect  

---

## 1. 📋 Resumen Ejecutivo
Este documento formaliza las directrices arquitectónicas, mejores prácticas de **Domain-Driven Design (DDD)** y técnicas de **Hardening** identificadas para robustecer el núcleo de dominio de `auth-service`. El objetivo es garantizar la inmutabilidad de los datos, prevenir estados inválidos en memoria, estandarizar el manejo de errores y preparar el sistema para la capa de servicios de aplicación y controladores REST.

---

## 2. 🛡️ 1. Sanitización y Normalización de Datos (Data Hardening)

### A. Normalización de Correos (`Email` Value Object)
* **Problema:** Los correos electrónicos en internet son case-insensitive en la práctica (`usuario@uatf.edu.bo` es el mismo que `USUARIO@UATF.EDU.BO`). Sin normalización, pueden generarse duplicidades en la base de datos o fallas en comparaciones por valor.
* **Solución:** Aplicar `.trim().toLowerCase()` en el constructor compacto del record `Email`:
  ```java
  public record Email(String email) {
      public Email {
          if (email == null || email.isBlank()) {
              throw new InvalidEmailException("Email cannot be null or blank.");
          }
          email = email.trim().toLowerCase();
          if (!EmailValidator.isValid(email)) {
              throw new InvalidEmailException("Invalid email format.");
          }
      }
  }
  ```

### B. Sanitización de Strings en `User`
* **Problema:** Nombres o nombres de usuario con espacios residuales accidentales pueden causar discrepancias entre Keycloak y la base de datos local.
* **Solución:** Sanitizar `username`, `firstName` y `lastName` aplicando `.trim()` y validar límites de longitud para prevenir desbordamientos o payloads maliciosos.

---

## 3. 🔢 2. Validación de Rangos e Invariantes Numéricas (Boundary Hardening)

### Invariantes en `UserAcademicContext`
* **Problema:** Los campos `facultyId` y `careerId` son enteros que podrían recibir valores negativos o cero (`-1`, `0`), los cuales son lógicamente inválidos en la estructura académica de la universidad.
* **Solución:** Validar que los IDs sean enteros positivos en el constructor compacto de `UserAcademicContext`:
  ```java
  public record UserAcademicContext(
          UUID id,
          UUID userId,
          Integer facultyId,
          Integer careerId
  ) {
      public UserAcademicContext {
          if (facultyId != null && facultyId <= 0) {
              throw new InvalidAcademicContextException("Faculty ID must be a positive integer.");
          }
          if (careerId != null && careerId <= 0) {
              throw new InvalidAcademicContextException("Career ID must be a positive integer.");
          }
          if (careerId != null && facultyId == null) {
              throw new FacultyRequiredException("A faculty must be defined when assigning a career.");
          }
      }
  }
  ```

---

## 4. 🧱 3. Jerarquía Estructurada de Excepciones de Dominio (Domain Exception Hierarchy)

### Estructura Taxonómica DDD
Actualmente, todas las excepciones heredan de `RuntimeException` de forma plana. Proponemos una jerarquía tipada que facilite el mapeo automático a códigos de estado HTTP según el estándar **RFC 7807 (Problem Details)**:

[feat(auth-service): [AUTH-2-1] Modelado del Dominio, Invariantes y Tests Unitarios by KEVIN-117 · Pull Request #17 · KEVIN-117/dss-system-architecture](https://github.com/KEVIN-117/dss-system-architecture/pull/17/changes/db6981a5f570ec43da6d0128dc57152ef9f0a885)

```text
RuntimeException
 └── DomainException (abstracta)
      │
      ├── ValidationException (Mapea a HTTP 400 Bad Request)
      │    ├── InvalidEmailException
      │    ├── InvalidUsernameException
      │    ├── InvalidAcademicContextException
      │    ├── InvalidDeanAcademicContextException
      │    ├── InvalidDirectorAcademicContextException
      │    └── InvalidRectorAcademicContextException
      │
      ├── NotFoundException (Mapea a HTTP 404 Not Found)
      │    ├── UserNotFoundException
      │    ├── RoleNotFoundException
      │    ├── FacultyNotFoundException
      │    └── CareerNotFoundException
      │
      └── ConflictException (Mapea a HTTP 409 Conflict)
           ├── UserAlreadyExistsException
           ├── DuplicateEmailException
           ├── DuplicateKeycloakIdException
           └── RoleAlreadyAssignedException
```

### Beneficio en la Capa Web / API:
Un único manejador global (`@RestControllerAdvice`) podrá capturar `ValidationException`, `NotFoundException` y `ConflictException`, devolviendo respuestas uniformes y consistentes sin necesidad de código repetitivo:

```java
@ExceptionHandler(ValidationException.class)
public ProblemDetail handleValidation(ValidationException ex) {
    return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, ex.getMessage());
}

@ExceptionHandler(NotFoundException.class)
public ProblemDetail handleNotFound(NotFoundException ex) {
    return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
}

@ExceptionHandler(ConflictException.class)
public ProblemDetail handleConflict(ConflictException ex) {
    return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());
}
```

---

## 5. 👑 4. Evolución del Agregado Raíz `User` (Rich Aggregate)

Para avanzar hacia un modelo DDD puro, el `User` debe actuar como el verdadero **Aggregate Root** que custodia las invariantes de sus relaciones:

1. **Encapsulamiento del Contexto:** En lugar de validar el contexto académico de forma aislada en la capa de aplicación, el método de negocio reside en el usuario:
   ```java
   public User withAcademicContext(UserAcademicContext context, RoleType role) {
       AcademicContextValidator.validate(context, role);
       // Retorna nueva instancia inmutable con el contexto asociado
   }
   ```
2. **Garantía Inmutable:** Ningún usuario puede existir con un contexto académico que contradiga su rol asignado.

---

## 6. 🏛️ 5. Reglas Automatizadas de Arquitectura con ArchUnit

Extender [`ArchitectureTest.java`](file:///C:/Users/krodr/profile/private/dss-system-architecture/auth-service/src/test/java/uatf/dss/authservice/ArchitectureTest.java) para validar automáticamente el hardening del código en cada build:

1. **Regla de Inmutabilidad:** Todas las entidades de `domain.model` deben ser records o inmutables (campos `final`, sin setters).
```java
@Test  
void entitiesShouldRecordsOrImmutable(){  
    ArchRule rule = classes()  
            .that().resideInAPackage("..domain.model..")  
            .should().beRecords()  
                    .orShould().haveModifier(JavaModifier.FINAL)  
                    .andShould(new NoSetterCondition());  
    rule.check(importArchitectureClasses());  
}
```
1. **Regla de Nomenclatura de Excepciones:** Todas las clases dentro de `domain.exception` deben terminar con el sufijo `Exception` y extender de `DomainException`.
```java
@Test  
void allExceptionsEndingInException(){  
    ArchRule rule = classes()  
            .that().resideInAPackage("..domain.exception..")  
            .should().beAssignableTo(DomainException.class)  
            .andShould().haveSimpleNameEndingWith("Exception");  
  
    rule.check(importArchitectureClasses());  
}
```

---

## 📊 Matriz de Priorización y Roadmap

| Iniciativa | Impacto Arquitectónico | Esfuerzo | Fase de Implementación |
| :--- | :---: | :---: | :---: |
| **Normalización `.toLowerCase()` en `Email`** | Alto (Previene unicidad errónea) | Muy Bajo | Inmediato |
| **Validación de IDs positivos (`> 0`)** | Medio (Integridad de datos) | Muy Bajo | Inmediato |
| **Jerarquía `DomainException` (RFC 7807)** | Alto (Estandarización REST API) | Bajo | Épica de Casos de Uso / Web API |
| **Agregado Raíz `User` Enriquecido** | Alto (DDD Puro y Cohesión) | Medio | Épica de Servicios de Dominio |
| **Reglas de Inmutabilidad en ArchUnit** | Medio (Garantía CI/CD) | Bajo | Mejora Continua |
