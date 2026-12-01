# INFORME FINAL — HITO 3: IMPLEMENTACIÓN, CALIDAD, SEGURIDAD Y DESPLIEGUE DE BARBERFLOW

---

## PORTADA

- **Institución:** Tecnológico de Antioquia (TdeA) — Institución Universitaria
- **Programa / Asignatura:** Ingeniería de Software II — Proyecto Pedagógico Integrador
- **Proyecto:** **BarberFlow** — Sistema Integral de Gestión Operativa y Administrativa para Barberías
- **Hito:** Hito 3 — Construcción, Pruebas Automatizadas, Auditoría de Seguridad (OWASP), Contenerización (Docker) y CI/CD
- **Stack Tecnológico:** Java 21, Spring Boot 3.3.5, Spring Security 6 (JWT + BCrypt), Spring Data JPA, Flyway, MySQL 8.0 / H2 (Testing), React 18 + Vite, Docker & Docker Compose, GitHub Actions.
- **Fecha:** Diciembre 2026

---

## 1. RESUMEN EJECUTIVO Y TRAZABILIDAD (HITO 1 ↔ HITO 2 ↔ HITO 3)

BarberFlow consolida la transición desde los requisitos funcionales y reglas de negocio (Hito 1) y el diseño arquitectónico C4/ADR/SOLID (Hito 2) hacia una implementación verificable en producción:

| Requisito / Regla de Negocio | Escenario Gherkin (Hito 1) | Componente / Decisión (Hito 2) | Prueba Automatizada / Evidencia (Hito 3) |
| :--- | :--- | :--- | :--- |
| **RN-01 / RF-06:** Anti-solapamiento de citas | `Rechazo de reserva por conflicto de horario` | `ADR-002`, `CitaService.crearCita`, `CitaRepository.findSolapadas` | `BarberflowApplicationTests.testSolapamientoCitas` y `CitaServiceUnitTest.testRechazoPorSolapamientoHorario` |
| **RN-02:** Duración total como suma de servicios | `Cálculo automático de la duración acumulada` | `CitaService.crearCita` (`servicios.stream().mapToInt(...)`) | `CitaServiceUnitTest.testCrearCitaValidaExitoso` |
| **RN-03 / RN-04 / RN-05:** Liquidación, comisiones y utilidad neta | `Cálculo de comisión con descuento de costo de insumos` | `PagoService.registrarPago` (transacción `@Transactional`) | `BarberflowApplicationTests.testCobroYCalculoComisiones` |
| **RN-06 / RF-10:** Control de inventario y bloqueo por insuficiencia | `Bloqueo transaccional de cobro por inventario insuficiente` | `PagoService` + `InsufficientStockException` | `BarberflowApplicationTests.testBloqueoCobroStockInsuficiente` |
| **RN-09:** Protección de citas liquidadas | Integridad financiera histórica | `CitaService.eliminarCita` | `CitaServiceUnitTest.testEliminarCitaConPagoLanzaExcepcion` |
| **RBAC / Seguridad JWT:** Autenticación y control de acceso por roles | `Trabajador consulta únicamente su propia agenda` | `ADR-003`, `SecurityConfig`, `JwtTokenProvider` | `BarberflowApplicationTests` (tests 1, 2, 6, 7) y `CitaControllerWebMvcTest` (tests 1, 2) |

---

## 2. RESULTADOS DE VERIFICACIÓN Y PRUEBAS AUTOMATIZADAS

Ejecución verificada mediante Maven (`mvn -f backend/pom.xml test`) sobre JDK 21/25 target y base de datos en memoria H2 en modo MySQL (`src/test/resources/application.properties`):

- **Total de pruebas ejecutadas:** **12 pruebas**
- **Fallos:** **0** | **Errores:** **0** | **Omitidas:** **0** (`BUILD SUCCESS`)
- **Desglose por suite:**
  1. `BarberflowApplicationTests` (7 pruebas de integración `@SpringBootTest` + `MockMvc`): autenticación JWT, rechazo de credenciales inválidas, anti-solapamiento, bloqueo por stock insuficiente, cálculo exacto de comisiones y aislamiento RBAC (`TRABAJADOR` vs `ADMINISTRADOR`).
  2. `CitaControllerWebMvcTest` (2 pruebas `@WebMvcTest` con `MockMvc`): validación de contrato JSON en `GET /api/citas` (200 OK) y validación de entrada `@Valid` en `POST /api/citas` (400 Bad Request).
  3. `CitaServiceUnitTest` (3 pruebas unitarias puras con Mockito y patrón AAA): creación de cita válida, rechazo por solapamiento (`BusinessException`) y bloqueo de eliminación de cita con pago liquidado.
- **Compilación Frontend:** `npm run build` (Vite + React 18) genera el bundle productivo en `dist/` sin errores.

---

## 3. ARQUITECTURA DE DESPLIEGUE, CI/CD Y DOCUMENTACIÓN DE API

- **Documentación Interactiva y Monitoreo:**
  - `springdoc-openapi-starter-webmvc-ui` (v2.6.0) habilitado para Swagger UI (`/swagger-ui/index.html`) y contrato OpenAPI (`/v3/api-docs`), complementado por [`docs/hito-1/openapi.yaml`](hito-1/openapi.yaml).
  - `spring-boot-starter-actuator` habilitado (`/actuator/health`) para `HEALTHCHECK` en contenedores.
- **Contenerización Multi-Etapa (Docker & Docker Compose):**
  - [`backend/Dockerfile`](../backend/Dockerfile): compilación en `maven:3.9-eclipse-temurin-21-alpine` y ejecución en `eclipse-temurin:21-jre-alpine` con usuario no-root `barberflow`.
  - [`Dockerfile.frontend`](../Dockerfile.frontend) y [`nginx.conf`](../nginx.conf): compilación en `node:20-alpine` y servicio SPA con proxy inverso `/api/` en `nginx:1.27-alpine`.
  - [`docker-compose.yml`](../docker-compose.yml) y [`.env.example`](../.env.example): orquestación de `mysql:8.0`, `backend` y `frontend` con red aislada, volumen persistente y `healthcheck`.
- **Integración Continua (GitHub Actions):**
  - [`.github/workflows/ci.yml`](../.github/workflows/ci.yml): ejecuta automáticamente en `push`/`pull_request` sobre `main` y `develop` los jobs `backend-build-and-test` (`mvn clean verify -B`), `frontend-build` (`npm ci && npm run build`) y `docker-compose-validate` (`docker compose config -q`).

---

## 4. AUDITORÍA DE SEGURIDAD (OWASP TOP 10)

La bitácora completa antes/después se encuentra en [`docs/hito-3/auditoria-owasp/bitacora-owasp.md`](hito-3/auditoria-owasp/bitacora-owasp.md). Se verificaron y mitigaron riesgos en las categorías **A01 (Broken Access Control)**, **A02 (Cryptographic Failures)**, **A03 (Injection)**, **A04 (Insecure Design)**, **A05 (Security Misconfiguration)** y **A07 (Identification and Authentication Failures)**.

---

## 5. ARGUMENTACIÓN ACADÉMICA PARA SUSTENTACIÓN DEL EXAMEN FINAL

### Pregunta 1: ¿Cómo garantiza la arquitectura de BarberFlow la integridad transaccional y consistencia de datos frente a reglas críticas como el cobro de citas, el descuento de inventario y la prevención de solapamientos?

La arquitectura de BarberFlow implementa un **Monolito Modular en Capas** (`Controller -> Service -> Repository -> Domain`) sobre Spring Boot y Spring Data JPA (documentado en `ADR-001` y `ADR-002`). Todas las operaciones críticas de negocio residen en la capa de servicio anotadas con `@Transactional` de Spring:

1. **Cobro y descuento atómico de inventario (`PagoService.registrarPago`):** El cobro de la cita, el cálculo de la base comisionable (`valorCobrado - costoInsumos`), el registro del movimiento de salida de inventario y el cambio de estado de la cita a `FINALIZADA` se ejecutan dentro de una misma transacción ACID. Si algún insumo de la receta tiene existencias menores a la cantidad requerida, el servicio lanza `InsufficientStockException`, provocando un **rollback automático** completo: no se registra el pago, no se descuenta ningún insumo y la cita permanece en `EN_ATENCION`.
2. **Prevención de solapamientos (`CitaService.crearCita`):** Antes de persistir una nueva cita, el servicio consulta `CitaRepository.findSolapadas(profesionalId, inicio, fin)`, verificando intersecciones horarias (`c.fechaHoraInicio < :fin AND c.fechaHoraFin > :inicio`) excluyendo citas canceladas. Si existe al menos una cita solapada, se aborta la operación lanzando `BusinessException`.

### Pregunta 2: ¿Por qué se eligió una arquitectura de autenticación stateless con JWT y control de acceso basado en roles (RBAC), y cómo se mitigan los principales riesgos del OWASP Top 10?

Se adoptó autenticación **stateless con JWT (HMAC-SHA256)** y **BCrypt** (`ADR-003`) porque desacopla el frontend SPA (React) del backend REST (Spring Boot), elimina el estado de sesión en servidor facilitando el escalamiento horizontal en contenedores y permite validar la identidad y el rol en cada petición mediante `JwtAuthenticationFilter`.

Frente al **OWASP Top 10**:
- **A01 (Broken Access Control):** `SecurityConfig` configura `SessionCreationPolicy.STATELESS`, `@EnableMethodSecurity(prePostEnabled = true)` y reglas explícitas en `SecurityFilterChain` que restringen módulos administrativos (`/api/inventario/**`, `/api/compras/**`, `/api/usuarios/**`, `/api/pagos/reporte`) exclusivamente a `ROLE_ADMINISTRADOR`, mientras `CitaController` filtra las citas del `TRABAJADOR` a su propio `profesionalId`.
- **A02 (Cryptographic Failures):** Las contraseñas se almacenan únicamente como hashes `BCrypt` y las credenciales de base de datos y firma JWT se parametrizan mediante variables de entorno (`.env.example`), evitando secretos en claro en el código fuente.
- **A03 (Injection) y A05 (Security Misconfiguration):** El uso de JPA con parámetros nombrados previene SQL Injection, `GlobalExceptionHandler` evita filtrar trazas internas al cliente y el contenedor backend se ejecuta bajo un usuario sin privilegios (`barberflow`).

### Pregunta 3: ¿Qué valor aportan las pruebas automatizadas (unitarias, WebMvc e integración), la contenerización con Docker y el pipeline de CI/CD en GitHub Actions al ciclo de vida del proyecto?

1. **Pirámide de pruebas automatizadas (12/12 exitosas):**
   - Las **pruebas unitarias con Mockito y patrón AAA** (`CitaServiceUnitTest`) aíslan la lógica de dominio y validan reglas de negocio en milisegundos sin depender de base de datos.
   - Las **pruebas de capa web con `@WebMvcTest` y `MockMvc`** (`CitaControllerWebMvcTest`) verifican serialización JSON, códigos HTTP y validaciones `@Valid` de los DTOs.
   - Las **pruebas de integración con `@SpringBootTest`** (`BarberflowApplicationTests`) validan el flujo completo de extremo a extremo (Spring Security + Servicios + JPA + H2 en modo MySQL).
2. **Contenerización multi-etapa (`Dockerfile` + `docker-compose.yml`):** Elimina el problema de *"en mi máquina funciona"*, reduce el tamaño de la imagen final usando `eclipse-temurin:21-jre-alpine` y `nginx:1.27-alpine`, y garantiza el orden de arranque mediante `healthcheck` sobre MySQL y Actuator.
3. **CI/CD en GitHub Actions (`.github/workflows/ci.yml`):** Cada `push` o `pull_request` ejecuta automáticamente compilación, pruebas (`mvn clean verify`), build del frontend (`npm run build`) y validación de `docker-compose.yml`, asegurando que ninguna regresión llegue a la rama `main`.
