# Píldora 04 — Monorepos y Nx

**Semana 2 · Lectura estimada: 15 minutos**

---

## Qué es un monorepo

Un monorepo es un repositorio Git que contiene múltiples proyectos. En el contexto de Yiyit, la arquitectura MFE tendrá:

- Un shell app
- N remote apps (una por dominio: recruiting, evaluaciones, formaciones...)
- M shared libs (auth, UI components, modelos compartidos...)

Todo convive en un único repositorio. Puede sonar al monolito que queremos evitar. La diferencia clave: los proyectos son **independientes en build y deploy**, aunque compartan repositorio y `node_modules`.

---

## Por qué un monorepo para MFE

**Alternativa: multirepo** — cada app en su propio repo. El problema es coordinar versiones de libs compartidas. ¿Qué versión del modelo `Employee` usa recruiting? ¿Y evaluaciones? Con repos separados, esa coordinación es manual y propensa a errores. Cuando cambias el modelo en una lib, tienes que publicarla, actualizar cada repo que la usa, y gestionar que todos estén en la misma versión.

**Monorepo con Nx**: todos los proyectos comparten el mismo `node_modules` y las mismas versiones de dependencias. Las libs compartidas son imports locales, no paquetes publicados. Si cambias el modelo `Employee`, el compilador te dice inmediatamente qué apps se rompen — antes de hacer commit.

---

## Nx: el gestor de monorepos para Angular

Nx es una herramienta de build y monorepo optimizada para Angular (entre otros frameworks). Añade tres cosas clave sobre un workspace Angular estándar:

1. **Generadores**: comandos para crear apps, libs y componentes siguiendo las convenciones del workspace
2. **Caché inteligente**: si nada cambió, no se vuelve a construir
3. **Affected**: solo construye y testa lo que cambió (ver Píldora 11)

---

## Estructura de un workspace Nx para Yiyit

```
yiyit-workspace/
├── apps/
│   ├── shell/              ← app principal: layout, routing global, auth
│   ├── recruiting/         ← remote MFE
│   ├── evaluaciones/       ← remote MFE
│   └── formaciones/        ← remote MFE
├── libs/
│   ├── shared/
│   │   ├── auth/           ← token, employee signal, interceptor, guard base
│   │   ├── ui/             ← componentes visuales compartidos (wrappers PrimeNG)
│   │   └── models/         ← interfaces compartidas: Employee, User, etc.
│   └── recruiting/
│       └── data-access/    ← CandidateService, modelos específicos de recruiting
├── nx.json
├── package.json
└── tsconfig.base.json
```

---

## Comandos básicos

```bash
# Crear una nueva app remota
nx generate @nx/angular:app recruiting

# Crear una lib compartida
nx generate @nx/angular:lib shared/auth

# Build de una app específica
nx build shell
nx build recruiting

# Servir el shell en desarrollo (con remotes activos)
nx serve shell --devRemotes=recruiting,evaluaciones

# Ver el grafo de dependencias entre proyectos
nx graph
```

---

## Path aliases

Una de las ventajas inmediatas de Nx es que los imports usan aliases en lugar de rutas relativas. Nx configura automáticamente `tsconfig.base.json` al generar cada lib.

Sin Nx:
```typescript
import { Employee } from '../../../../libs/shared/models/src/employee.model';
```

Con Nx:
```typescript
import { Employee } from '@yiyit/shared/models';
import { authToken } from '@yiyit/shared/auth';
import { CandidateService } from '@yiyit/recruiting/data-access';
```

Cualquier app o lib del workspace puede usar estos aliases. TypeScript los resuelve al archivo correcto.

---

## Nx en la práctica para Yiyit

La migración de Yiyit no empieza desde cero — el código existente en `yiyit-front/` se migra feature a feature hacia la estructura Nx. El plan contempla hacer esto en un parón controlado de 1-2 semanas, no de forma incremental durante sprints normales.

El primer paso de esa migración es crear el workspace Nx, mover `yiyit-front/` al app `shell`, y extraer los `core/` services e interceptors existentes a las libs compartidas correspondientes.
