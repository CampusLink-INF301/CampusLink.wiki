# Entrega 1

**Fecha de entrega:** 1 de mayo de 2026
**Tag GitHub:** [`v1.0-entrega1`](https://github.com/CampusLink-INF301/CampusLink/releases/tag/v1.0-entrega1)
**Release:** [GitHub Release v1.0-entrega1](https://github.com/CampusLink-INF301/CampusLink/releases/tag/v1.0-entrega1)
**Video:** [CampusLinks: inicio_de_sesion](https://youtu.be/D4eBd_2WBCk); [CampusLinks: ingreso_de_usuario_no_existente_1](https://youtu.be/fOztfnzAbvU); [CampusLinks: creacion_de_usuario_1](https://youtu.be/MA8TjJYaySc); [CampusLinks: creacion_de_oportunidad](https://youtu.be/zXurm_6rjFg) 

---

## Objetivo de la entrega

Construir el MVP de CampusLink con las funcionalidades prioritarias de la plataforma, implementando un CRUD completo para la entidad principal (Oportunidades) con autenticación JWT, y pruebas unitarias con **Jest** que validen la lógica de negocio del sistema.
- [Presentación Entrega 1](https://usmcl-my.sharepoint.com/:p:/r/personal/jose_mezap_usm_cl/Documents/[CampusLink_Presentacion.pptx](https://usmcl-my.sharepoint.com/:p:/r/personal/jose_mezap_usm_cl/Documents/CampusLink_Presentacion.pptx?d=w2dfaaa43ff25459a9ded88555a557ac6&csf=1&web=1&e=gk5GIG)?d=w2dfaaa43ff25459a9ded88555a557ac6&csf=1&web=1&e=gk5GIG)
---

## Alcance implementado

### CRUD de Oportunidades

| Funcionalidad | Frontend | Backend | Cobertura de test |
|---|---|---|---|
| Listar oportunidades | `/opportunities` | `GET /api/opportunities` | `opportunities.service.spec.ts` |
| Buscar y filtrar | SearchBar (texto + tipo) | `?search=X&type=Y` | `opportunities.service.spec.ts` |
| Ver detalle | `/opportunities/:id` | `GET /api/opportunities/:id` | `opportunities.service.spec.ts` |
| Crear oportunidad | `/opportunities/new` | `POST /api/opportunities` | `opportunities.service.spec.ts` |
| Editar oportunidad | `/opportunities/:id/edit` | `PUT /api/opportunities/:id` | `opportunities.service.spec.ts` |
| Eliminar oportunidad | Botón en lista y detalle | `DELETE /api/opportunities/:id` | `opportunities.service.spec.ts` |

### Autenticación JWT

| Funcionalidad | Endpoint | Cobertura de test |
|---|---|---|
| Registro de usuario | `POST /api/auth/register` | `auth.service.spec.ts` |
| Login | `POST /api/auth/login` → JWT | `auth.service.spec.ts` |

Roles definidos: `estudiante`, `docente`, `institución`, `administrador`.
En Entrega 1, cualquier usuario autenticado puede ejecutar el CRUD (sin restricción por rol).

### Componentes frontend testeados

| Componente | Archivo de test | Qué cubre |
|---|---|---|
| `OpportunityCard` | `components/OpportunityCard.test.tsx` | Render, props, truncado descripción, botón eliminar, link editar |
| `SearchBar` | `components/SearchBar.test.tsx` | Submit texto, filtro tipo, botón limpiar |
| `opportunitiesApi` | `api/opportunities.test.ts` | getAll, getById, create, update, remove (axios mockeado) |

---

## Cómo ejecutar el sistema (local)

### Prerequisitos

- Node.js >= 18
- PostgreSQL local **o** credenciales de Railway (contactar al líder del equipo)

### 1. Clonar e instalar

```bash
git clone https://github.com/CampusLink-INF301/CampusLink.git
cd CampusLink
npm install
```

### 2. Configurar backend

```bash
cd apps/backend
cp .env.example .env
# Editar .env con DATABASE_URL y JWT_SECRET
npm run start:dev      # → http://localhost:3000
```

### 3. Iniciar frontend

```bash
cd apps/frontend
npm run dev            # → http://localhost:5173
```

> Instrucciones completas de configuración (incluyendo opciones de base de datos) en el [README](https://github.com/CampusLink-INF301/CampusLink#instalación-y-ejecución-local).

---

## Pruebas — Estrategia y resultados

### Herramienta

**Jest 29.x** — tests unitarios para backend (NestJS) y frontend (React).

### Suite de tests — Backend

| Archivo | Casos de prueba |
|---|---|
| `auth/auth.service.spec.ts` | register éxito, register email duplicado (ConflictException), login éxito, login usuario no encontrado, login contraseña incorrecta |
| `opportunities/opportunities.service.spec.ts` | findAll sin filtros, findAll con tipo, findAll con búsqueda, findOne encontrado, findOne NotFoundException, create, update éxito, update NotFoundException, remove éxito, remove NotFoundException |

### Suite de tests — Frontend

| Archivo | Casos de prueba |
|---|---|
| `components/OpportunityCard.test.tsx` | renderiza título, tipo, descripción; trunca descripciones largas; muestra/oculta botón eliminar; llama onDelete; renderiza deadline |
| `components/SearchBar.test.tsx` | renderiza inputs; envía búsqueda con texto; filtra por tipo; botón limpiar resetea y llama onSearch |
| `api/opportunities.test.ts` | getAll sin params, getAll con params, getById, create, update, remove (axios mockeado con jest.fn()) |

### Cómo ejecutar los tests

```bash
# Backend — 16 tests
cd apps/backend
npm test

# Frontend — 21 tests
cd apps/frontend
npm test

# Con reporte de cobertura
npm run test:coverage
```

### Resultado esperado

```
Backend:
  Test Suites: 3 passed, 3 total
  Tests:       16 passed, 16 total

Frontend:
  Test Suites: 3 passed, 3 total
  Tests:       21 passed, 21 total
```

**Total: 37/37 tests pasando ✓**

---

## Evidencia

### Tests ejecutados

Ver resultados detallados en [Proyecto - Evidencias](Proyecto---Evidencias).

### Release y tag

- **Tag:** `v1.0-entrega1`
- **Release:** [GitHub Release v1.0-entrega1](https://github.com/CampusLink-INF301/CampusLink/releases/tag/v1.0-entrega1)
- **Descarga código fuente:** [Source code (zip)](https://github.com/CampusLink-INF301/CampusLink/archive/refs/tags/v1.0-entrega1.zip)

### Tablero JIRA

- **Board:** [KAN — CampusLink](https://campuslink-inf301.atlassian.net/jira/software/projects/KAN/boards/1)
- Estado: todos los tickets de Entrega 1 en **Done** ✓

### Commits principales de Entrega 1

| Commit | Descripción |
|---|---|
| KAN-4 | RULES.md — guía para asistentes IA |
| KAN-5 | Tests Jest backend (AuthService + OpportunitiesService) |
| KAN-6 | Configuración Jest frontend (babel-jest, jsdom, mocks) |
| KAN-7 | Tests Jest frontend (componentes + API client) |
| KAN-8 | Rediseño UI con sistema CSS (reemplaza estilos inline) |
| KAN-9 | CI actualizado: Jest en lugar de Playwright |
| KAN-10 | Documentación: Jest para E1, Playwright reservado para E3 |
| KAN-11 | README: instrucciones de setup local completas |
| KAN-12 | README: links a Wiki y Release |

### Capturas de pantalla

> _Agregar capturas antes de la entrega final._

| Pantalla | Estado |
|---|---|
| Lista de oportunidades | <img width="600" alt="image" src="https://github.com/user-attachments/assets/07d057d4-2271-4b59-94d3-437c37a67aa4" /> |
| Formulario crear oportunidad | <img width="600" alt="image" src="https://github.com/user-attachments/assets/15791787-972d-4530-9b95-19846135b9e5" /> |
| Detalle de oportunidad | <img width="600" alt="image" src="https://github.com/user-attachments/assets/4dc4030c-cffe-486a-922d-f2f1e8cd2f30" /> |
| Login | <img width="600" alt="image" src="https://github.com/user-attachments/assets/c88d7f10-ce00-4093-a853-6d63d53b8d1b" /> |
| Register | <img width="600" alt="image" src="https://github.com/user-attachments/assets/7d23aec5-7946-43ae-a0bc-6bb7c5cfbc96" /> |
| Tablero JIRA (tickets Done) | <img width="600" alt="image" src="https://github.com/user-attachments/assets/1dcef831-9f62-4acf-bbab-aced07d26c97" /> |
| Output `npm test` backend | <img width="1305" height="764" alt="image" src="https://github.com/user-attachments/assets/2eb96038-293d-48a7-97aa-7174b72a3cda" /> |
| Output `npm test` backend | <img width="600" alt="image" src="https://github.com/user-attachments/assets/79f7ae46-368f-45f1-a3a8-f230fdb207e3" /> |
| Output `npm test` backend | <img width="692" height="561" alt="image" src="https://github.com/user-attachments/assets/18f688de-6a8c-4934-92e2-016793f03e5d" /> |
| Output `npm test` frontend | <img width="1308" height="482" alt="image" src="https://github.com/user-attachments/assets/8938476b-76ad-4f4d-8271-6f8a859192b8" /> |
| Output `npm test` frontend | <img width="636" height="552" alt="image" src="https://github.com/user-attachments/assets/260884d4-b34f-4ae7-82d2-79890c680dd8" /> |

