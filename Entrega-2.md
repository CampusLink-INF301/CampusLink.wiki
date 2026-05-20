# Entrega 2

**Fecha de entrega:** Mayo 2026
**Tag GitHub:** [`v2.0-entrega2`](https://github.com/CampusLink-INF301/CampusLink/releases/tag/v2.0-entrega2)
**Video:** _[pendiente — agregar link YouTube]_

---

## Objetivo de la entrega

Incorporar un sistema de **Integración Continua / Despliegue Continuo (CI/CD)** al proyecto CampusLink, automatizando la ejecución de builds y tests en cada cambio al repositorio, con notificación al equipo vía Discord. Adicionalmente, se implementaron dos nuevos requerimientos funcionales con sus respectivas pruebas.

---

## Qué se implementó

- Pipeline CI/CD con **GitHub Actions** (build + type-check + tests + notificación Discord)
- Integración GitHub ↔ Discord mediante webhook
- Badge de estado del pipeline en el README
- **Requerimiento 1:** Clonar oportunidades
- **Requerimiento 2:** Notificación al publicador al recibir una postulación
- 22 tests nuevos (TIER 1 + TIER 2), cobertura backend 54% → 73.5%

---

## Arquitectura e Infraestructura

### Dónde corre la aplicación

| Componente | Plataforma | URL |
|---|---|---|
| Frontend | Vercel | [campus-link-frontend-nine.vercel.app](https://campus-link-frontend-nine.vercel.app) |
| Backend (API) | Railway | [campuslink-production-3a72.up.railway.app](https://campuslink-production-3a72.up.railway.app) |
| Base de datos | Railway (PostgreSQL 15) | Misma instancia que el backend |
| CI/CD | GitHub Actions (nube) | [github.com/CampusLink-INF301/CampusLink/actions](https://github.com/CampusLink-INF301/CampusLink/actions) |

### Dónde corre el CI/CD

GitHub Actions corre en la infraestructura cloud de GitHub — no requiere servidor propio ni Ngrok. Cada runner levanta un contenedor Ubuntu efímero por ejecución.

### Cómo se conectan los componentes

```
Desarrollador hace push/PR
        ↓
    GitHub detecta el evento
        ↓
GitHub Actions lanza el pipeline
        ↓
    backend-build ──┐
                    ├── ambos pasan → jest-tests (con PostgreSQL en Docker)
    frontend-build ─┘
        ↓
    notify → Discord #pruebas (éxito ✅ o falla ❌)
```

El estado del pipeline queda asociado al commit/PR directamente en GitHub (check verde/rojo).

---

## Pipeline CI/CD

### Qué gatilla el pipeline

| Evento | Ramas |
|---|---|
| `push` | `develop`, `main` |
| `pull_request` | `main` |

### Etapas del pipeline

```
backend-build          Frontend — Build & Type Check
frontend-build         Backend — Build & Type Check
jest-tests             Tests unitarios Jest (backend + frontend)
                         └── PostgreSQL 15 en contenedor Docker
notify                 Notificación resultado a Discord #pruebas
```

Los jobs `jest-tests` y `notify` tienen dependencias (`needs`) para garantizar el orden correcto. El job `notify` usa `if: always()` para ejecutarse tanto si el pipeline pasó como si falló.

### Archivo de configuración

`.github/workflows/ci.yml` — ver código en el repositorio.

### Badge de estado

El README incluye un badge en tiempo real del último run:

[![CI](https://github.com/CampusLink-INF301/CampusLink/actions/workflows/ci.yml/badge.svg)](https://github.com/CampusLink-INF301/CampusLink/actions/workflows/ci.yml)

---

## Integraciones

### GitHub ↔ GitHub Actions

Integración nativa — no requiere configuración adicional. GitHub detecta el archivo `.github/workflows/ci.yml` y ejecuta el pipeline automáticamente en cada push o PR a las ramas configuradas. El estado queda visible directamente en cada commit y en el panel de PRs.

### GitHub Actions ↔ Discord

Se usa la action `sarisia/actions-status-discord@v1`. El webhook URL de Discord se almacena como **secret de repositorio** (`DISCORD_WEBHOOK`) en GitHub → Settings → Secrets and variables → Actions. El job `notify` usa ese secret para enviar el mensaje al canal **#pruebas** del servidor Discord del equipo.

El mensaje incluye:
- Estado del pipeline (éxito / falla / cancelado)
- Rama donde corrió
- Usuario que hizo el push
- Link directo al run en GitHub Actions

---

## Cómo ejecutar el pipeline

### Automático

Hacer `push` o abrir un PR a `main` — el pipeline inicia solo.

### Manual (desde GitHub)

1. Ir a [Actions](https://github.com/CampusLink-INF301/CampusLink/actions)
2. Seleccionar el workflow **CI**
3. Clic en **Run workflow** → seleccionar rama → **Run workflow**

### Verificar que el webhook funciona

1. Hacer cualquier push a `develop` o `main`
2. Esperar ~2-3 minutos
3. Revisar el canal **#pruebas** en Discord — debe llegar un mensaje de "GitHub Actions"
4. El badge en el README cambia a verde o rojo según el resultado

---

## Mejoras en la aplicación

### Requerimiento 1 — Clonar oportunidades

Permite a docentes e instituciones duplicar una oportunidad existente para reutilizar su contenido sin tener que llenar el formulario desde cero.

**Backend:**
- Endpoint: `POST /api/opportunities/:id/clone`
- Protegido con `JwtAuthGuard` + `RolesGuard`
- Copia todos los campos de la oportunidad original y asigna el usuario que clona como nuevo publisher
- El clon parte con estado `DISPONIBLE`

**Frontend:**
- Botón "Clonar" visible en `OpportunityCard` solo para el dueño de la oportunidad
- Integrado en `PublisherHistoryPage` (historial del publicador)
- Archivo: `apps/frontend/src/api/opportunities.ts` → método `clone(id)`

### Requerimiento 2 — Notificación al publicador al recibir postulación

Cuando un estudiante se postula a una oportunidad, el publicador recibe una notificación en su panel de notificaciones informando que hay una nueva postulación.

**Backend:**
- `NotificationType.APPLICATION_SUBMITTED` agregado al enum de tipos de notificación
- En `applications.service.apply()`: se carga el publicador de la oportunidad y se crea la notificación automáticamente
- Archivo: `apps/backend/src/applications/applications.service.ts`
- Entidad: `apps/backend/src/notifications/entities/notification.entity.ts`

**Frontend:**
- Las notificaciones se consultan desde `apps/frontend/src/api/notifications.ts`
- Visibles en `/notifications` → `NotificationsPage`

---

## Pruebas y relación con CI

### Herramienta

**Jest 29.x** — tests unitarios backend (NestJS + ts-jest) y frontend (React + babel-jest).

### Tests nuevos en Entrega 2 (22 tests)

#### TIER 1 — Autenticación y Autorización (8 tests)

| Archivo | Tests |
|---|---|
| `auth/jwt.strategy.spec.ts` | 5 — happy path, user suspendido, user inexistente, error BD, valor límite UUID |
| `auth/auth.controller.spec.ts` | 3 — POST /register, POST /login, GET /me |

#### TIER 2 — Lógica de Negocio (14 tests)

| Archivo | Tests |
|---|---|
| `applications/applications.controller.spec.ts` | 6 — postulación, duplicado, cancelación, mis postulaciones, página vacía, docente ve postulaciones |
| `opportunities/opportunities.controller.spec.ts` | 8 — listado público, filtrado por tipo, detalle, crear, validación título vacío, actualizar, eliminar, **clonar** |

### Cobertura resultante

| Métrica | Antes (E1) | Después (E2) | Δ |
|---|---|---|---|
| Statements | 54.09% | 73.5% | +19.41 pp |
| Branches | — | 74.03% | — |
| Functions | — | 59.37% | — |
| Tests backend | 67 | 89 | +22 |

### Cómo los tests se ejecutan en CI

El job `jest-tests` del pipeline levanta un contenedor **PostgreSQL 15** y corre:

```bash
# Backend
cd apps/backend && npm test -- --passWithNoTests

# Frontend
cd apps/frontend && npm test -- --passWithNoTests
```

Si algún test falla, el job queda en rojo, el pipeline falla y Discord recibe una notificación de error. Esto impide mergear código roto a `main`.

---

## Problemas encontrados y soluciones

| Problema | Impacto | Solución |
|---|---|---|
| La acción `sarisia/actions-status-discord` requiere que el webhook URL sea un secret — no puede ser hardcodeado | El pipeline fallaba si el secret no existía | Se agregó `DISCORD_WEBHOOK` como repository secret en GitHub Settings |
| El job `notify` debe correr incluso cuando el pipeline falla | Con `needs` sin `if: always()`, el notify no se ejecutaba en caso de falla | Se agregó `if: always()` al job notify |
| Node.js 20 causaba warnings de deprecación en el CI | Output sucio en los logs | Se actualizó el runner a Node.js 22 |
| `FormFields` retornaba `null` en el DTO del frontend | TypeScript lanzaba error de tipo al crear oportunidades | Se actualizó la interfaz `Opportunity` en `src/types/opportunity.ts` |

---

## Evidencia

### Pipeline en GitHub Actions

- [Ver todos los runs del pipeline](https://github.com/CampusLink-INF301/CampusLink/actions/workflows/ci.yml)

### Commits principales de Entrega 2

| Commit | Descripción |
|---|---|
| `c91c882` | feat: modelo de datos, enums y tipos compartidos |
| `dfc0408` | feat: RBAC con decorador de roles, guard y validación de registro |
| `6132c95` | feat: validaciones de postulación y transiciones lazy de estado |
| `18c4de6` | feat: historial del publicador con filtros, ordenamiento y paginación |
| `03e0111` | feat: listado de postulantes, selección, finalización y feedback |
| `07238f1` | feat: módulo de administración backend |
| `ecbf40b` | feat: panel de administración frontend |
| `59ed5ce` | feat: notification system backend and frontend |
| `26a0811` | feat: enforce RBAC, deadline rules, edit guards, clone |
| `883fd92` | feat(frontend): integrar endpoint clone de oportunidades |
| `981004e` | feat(backend): notificar al publicador al recibir postulación |
| `f83a890` | test: 22 tests nuevos TIER 1 + TIER 2 (54% → 73.5%) |
| `98f88f2` | ci: notificación Discord y badge de estado |

### Capturas de pantalla

> _Agregar capturas antes de la entrega final._

| Evidencia | Estado |
|---|---|
| Run del pipeline pasando (verde) | pendiente |
| Notificación Discord en #pruebas | pendiente |
| Badge verde en README | pendiente |
| Output `npm test` backend (89 tests) | pendiente |
| Botón clonar en UI | pendiente |
| Notificación en panel del publicador | pendiente |

---

## Supuestos y decisiones técnicas

- Se eligió **GitHub Actions** sobre Jenkins porque ya existía el pipeline en el repositorio, la integración con GitHub es nativa (no requiere Ngrok ni servidor propio) y Discord reemplaza a Slack como canal de notificaciones (el equipo ya usaba Discord).
- El webhook de Discord se almacena como **secret de repositorio** (nunca en el código fuente) para evitar que terceros puedan enviar mensajes al canal.
- Los tests E2E con Playwright siguen reservados para Entrega 3.
