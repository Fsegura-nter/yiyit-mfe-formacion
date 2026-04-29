# Píldora 08 — Libs y path aliases

**Semana 3 · Lectura estimada: 15 minutos**

---

## Por qué libs compartidas

En MFE, el código que necesitan múltiples remotes no puede vivir en ninguno de ellos. Si recruiting y evaluaciones necesitan el modelo `Employee`, ¿dónde vive? En una lib compartida.

Las libs compartidas son proyectos locales dentro del workspace Nx. No se publican a npm — se referencian mediante path aliases como si fueran paquetes externos, pero el compilador los resuelve al código fuente local.

---

## Tipos de libs en Nx

Nx recomienda categorizar las libs por su propósito:

**data-access** — servicios HTTP, interfaces de datos, estado
```
libs/shared/data-access/         ← modelos compartidos, servicios base
libs/recruiting/data-access/     ← CandidateService, interfaces de recruiting
```

**ui** — componentes visuales reutilizables entre remotes
```
libs/shared/ui/                  ← wrappers de PrimeNG, componentes base
```

**util** — funciones puras, helpers, pipes
```
libs/shared/util/                ← formatters, validators, pipes comunes
```

**feature** — componentes de negocio completos (raramente compartidos entre remotes; cada remote suele tener los suyos)

---

## Estructura de una lib

Una lib en Nx tiene un `index.ts` (barrel file) que define su API pública. Solo lo que está exportado en `index.ts` es accesible desde fuera:

```
libs/shared/auth/
├── src/
│   ├── lib/
│   │   ├── auth.signal.ts        ← signals: currentEmployee, authToken
│   │   ├── auth.interceptor.ts   ← interceptor HTTP
│   │   └── auth.guard.ts         ← guard base de autenticación
│   └── index.ts                  ← API pública de la lib
├── project.json
└── tsconfig.lib.json
```

El `index.ts`:
```typescript
export { currentEmployee, authToken } from './lib/auth.signal';
export { authInterceptor } from './lib/auth.interceptor';
export { authGuard } from './lib/auth.guard';
```

Lo que no está en `index.ts` es un detalle de implementación — otros proyectos no pueden importarlo directamente. Nx puede configurar linting para que esto sea un error de compilación.

---

## Path aliases

Nx configura `tsconfig.base.json` con un path por cada lib al generarla:

```json
{
  "compilerOptions": {
    "paths": {
      "@yiyit/shared/auth":              ["libs/shared/auth/src/index.ts"],
      "@yiyit/shared/ui":                ["libs/shared/ui/src/index.ts"],
      "@yiyit/shared/models":            ["libs/shared/models/src/index.ts"],
      "@yiyit/recruiting/data-access":   ["libs/recruiting/data-access/src/index.ts"]
    }
  }
}
```

Desde cualquier app o lib del workspace:

```typescript
import { Employee } from '@yiyit/shared/models';
import { authToken, authInterceptor } from '@yiyit/shared/auth';
import { CandidateService } from '@yiyit/recruiting/data-access';
```

Sin rutas relativas, sin `../../../`. Si mueves un archivo dentro de la lib, los imports externos no cambian porque apuntan al alias, no al path.

---

## Qué va en shared vs en el remote

La regla práctica:

| Código | Dónde |
|--------|-------|
| Modelo `Employee` (usado en todos lados) | `@yiyit/shared/models` |
| `AuthInterceptor` (todos los remotes lo necesitan) | `@yiyit/shared/auth` |
| `CandidateService` (solo recruiting lo usa) | `@yiyit/recruiting/data-access` |
| Componente `AvatarComponent` reutilizable | `@yiyit/shared/ui` |
| Tabla de candidatos (solo en recruiting) | Remote de recruiting |

La pregunta a hacerse: ¿necesitan esto dos o más remotes distintos? Si sí, va a una lib. Si no, vive en el remote que lo usa.

---

## Qué migrar de yiyit-front/ a libs shared

El código actual en `yiyit-front/src/app/core/` es el candidato más directo:

| Archivo actual | Destino |
|----------------|---------|
| `interceptors/token.interceptor.ts` | `@yiyit/shared/auth` |
| `guards/*.guard.ts` | `@yiyit/shared/auth` |
| `models/employee.model.ts` | `@yiyit/shared/models` |
| `services/employee.service.ts` | `@yiyit/shared/data-access` (si múltiples remotes lo usan) |

Los servicios específicos de una feature (recruiting, evaluaciones) se quedan en su propio remote o en una lib de data-access de ese dominio.

---

## Libs en Native Federation

Las libs compartidas de Nx son imports en tiempo de build. Para que funcionen en MFE, las libs más críticas (`@yiyit/shared/auth`, `@yiyit/shared/models`) también se configuran como `shared` en el `federation.config.js` de cada remote. Así se garantiza que hay una sola instancia de cada lib en runtime, igual que con Angular.

```javascript
shared: {
  ...shareAll({ singleton: true }),
  '@yiyit/shared/auth': { singleton: true }
}
```
