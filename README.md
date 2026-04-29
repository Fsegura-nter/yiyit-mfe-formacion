# Formación MFE — Yiyit Frontend

Plan de píldoras formativas para la migración de Yiyit a arquitectura de Micro Frontends.

**Duración:** 4 semanas, 3 píldoras por semana  
**Formato:** Markdown, 10-20 minutos de lectura por píldora  
**Sin ejercicios.** Solo conceptos conectados al contexto real de Yiyit.

---

## Índice

### Semana 1 — Fundamentos

| # | Título | Lectura |
|---|--------|---------|
| 01 | [Por qué los monolitos frontend se rompen](semana-01/01-monolitos-frontend.md) | 10 min |
| 02 | [Angular standalone components](semana-01/02-standalone-components.md) | 12 min |
| 03 | [Angular signals](semana-01/03-angular-signals.md) | 15 min |

### Semana 2 — Infraestructura

| # | Título | Lectura |
|---|--------|---------|
| 04 | [Monorepos y Nx](semana-02/04-monorepos-nx.md) | 15 min |
| 05 | [Qué es Module Federation](semana-02/05-module-federation.md) | 15 min |
| 06 | [Native Federation vs Webpack MF](semana-02/06-native-federation-vs-webpack.md) | 12 min |

### Semana 3 — Patrones

| # | Título | Lectura |
|---|--------|---------|
| 07 | [shareAll() y singletons](semana-03/07-shareall-singletons.md) | 12 min |
| 08 | [Libs y path aliases](semana-03/08-libs-path-aliases.md) | 15 min |
| 09 | [Comunicación entre MFEs](semana-03/09-comunicacion-mfes.md) | 15 min |

### Semana 4 — Producción

| # | Título | Lectura |
|---|--------|---------|
| 10 | [Deployment con federation.manifest.json](semana-04/10-deployment-federation-manifest.md) | 12 min |
| 11 | [Nx affected builds inteligentes en CI](semana-04/11-nx-affected-builds-ci.md) | 12 min |
| 12 | [Guards y autenticación centralizada en el shell](semana-04/12-guards-autenticacion-shell.md) | 15 min |

---

## Stack objetivo de Yiyit

- **Monorepo:** Nx workspace
- **Shell + Remotes:** Angular 18 standalone
- **Federation:** `@angular-architects/native-federation`
- **Estado compartido:** Angular signals en libs shared
- **CI:** GitLab CI con `nx affected`
