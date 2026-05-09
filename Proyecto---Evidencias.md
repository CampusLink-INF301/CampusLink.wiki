# Proyecto - Evidencias

> Esta página se actualiza con cada entrega. Las evidencias incluyen capturas de pantalla, resultados de pruebas, links a PRs y releases.

---

## Entrega 1

### Resumen

**Fecha de entrega:** 1 de mayo de 2026  
**Estado:** ✅ COMPLETADO  
**Versión:** v1.0-entrega1

Entrega 1 incluye el MVP completo con CRUD de oportunidades, autenticación con JWT, y suite de pruebas unitarias con Jest.

---

### Resultados de tests Jest

**Total: 37/37 tests pasando ✓**

#### Backend (`apps/backend`)
```
 PASS  src/auth/auth.service.spec.ts
 PASS  src/opportunities/opportunities.service.spec.ts
 PASS  src/app.controller.spec.ts

Test Suites: 3 passed, 3 total
Tests:       16 passed, 16 total
Snapshots:   0 total
Time:        0.663 s
```

**Cobertura:** AuthService (register, login) + OpportunitiesService (CRUD con filtros)

#### Frontend (`apps/frontend`)
```
 PASS  src/components/OpportunityCard.test.tsx
 PASS  src/components/SearchBar.test.tsx
 PASS  src/api/opportunities.test.ts

Test Suites: 3 passed, 3 total
Tests:       21 passed, 21 total
Snapshots:   0 total
Time:        0.628 s
```

**Cobertura:** Componentes React (OpportunityCard, SearchBar) + Cliente HTTP (axios mockeado)

---

### Capturas de pantalla

> _Agregar capturas de la aplicación corriendo._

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
---

### Tablero JIRA

> _Agregar captura del board con historias completadas (KAN-4 a KAN-13)._

Estado actual: **Todos los tickets en DONE** ✓

---

### Commits realizados en Entrega 1

| Commit | Descripción |
|---|---|
| KAN-4 | RULES.md — Guía para asistentes IA |
| KAN-5 | Tests Jest — Backend (AuthService + OpportunitiesService) |
| KAN-6 | Configuración Jest — Frontend (babel, jsdom, setupTests) |
| KAN-7 | Tests Jest — Frontend (componentes + API client) |
| KAN-8 | Rediseño UI — Sistema CSS con tokens de diseño |
| KAN-9 | CI GitHub Actions — Reemplazo Playwright por Jest |
| KAN-10 | Documentación actualizada — Wiki + README |
| KAN-11 | Update README — Setup instructions completo |
| KAN-12 | Update README — GitHub Wiki y Release links |
| KAN-13 | Update docs — Entrega 1 spec y tema 2 |

---

### Release

- **Tag:** `v1.0-entrega1`
- **Commit:** `29eaca4` KAN-12: Update README with GitHub Wiki and Release links
- **Link:** [GitHub Release v1.0-entrega1](https://github.com/CampusLink-INF301/CampusLink/releases/tag/v1.0-entrega1)
- **Download:** [Source code (zip)](https://github.com/CampusLink-INF301/CampusLink/archive/refs/tags/v1.0-entrega1.zip)
