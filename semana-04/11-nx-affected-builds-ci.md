# Píldora 11 — Nx affected builds inteligentes en CI

**Semana 4 · Lectura estimada: 12 minutos**

---

## El problema de escalar CI

En un monolito frontend, el CI es simple: cada commit hace build de todo y corre todos los tests. Con 20 features en Yiyit, eso es aceptable hoy.

En un workspace Nx con 1 shell + N remotes + M libs, hacer build de todo en cada commit es ineficiente. Si solo cambia recruiting, no hay razón para construir evaluaciones, formaciones, ni el shell — siempre que el shell no dependa de código que cambió.

---

## nx affected

`nx affected` es el comando que resuelve esto. Analiza el grafo de dependencias del workspace y determina qué proyectos han cambiado (directamente o porque una lib que usan cambió), ejecutando solo lo necesario.

```bash
# Build solo de lo que cambió respecto a main
nx affected:build --base=main

# Tests solo de lo que cambió
nx affected:test --base=main

# Lint solo de lo que cambió
nx affected:lint --base=main
```

Si cambio un componente en el remote de recruiting:
- **Affected:** recruiting (cambió directamente)
- **No affected:** evaluaciones, formaciones, shell (si no dependen de lo que cambió)

Si cambio algo en `@yiyit/shared/auth`:
- **Affected:** todos los remotes que importan `@yiyit/shared/auth`, más el shell
- Nx calcula esto automáticamente analizando los imports

---

## El grafo de dependencias de Nx

Nx mantiene un grafo implícito basado en los imports del código. Para visualizarlo:

```bash
nx graph
```

Abre una interfaz visual en el navegador con todas las dependencias entre proyectos del workspace. Útil para entender el impacto de cambiar una lib compartida antes de hacer el cambio.

Cuando una lib como `@yiyit/shared/models` cambia, `nx affected` marca como affected todos los proyectos que la importan, aunque sean transitividad (el remote A importa la lib B que importa la lib C que cambió — A es affected).

---

## Caché de Nx

Además de `affected`, Nx tiene caché local: si un task ya se ejecutó con los mismos inputs (código fuente + configuración), devuelve el resultado cacheado sin ejecutar nada.

```bash
# Primera vez: ejecuta el build (90 segundos)
nx build recruiting

# Segunda vez sin cambios (2 segundos)
nx build recruiting   ✓  [local cache]
```

El caché se almacena en `.nx/cache/`. En CI, puede configurarse caché remota (Nx Cloud) para que distintos pipelines o distintos desarrolladores compartan el caché. Si alguien ya construyó `recruiting` con ese estado del código, el siguiente que lo intente obtiene el resultado cacheado.

---

## Configuración en GitLab CI

Un pipeline básico de Yiyit con `nx affected`:

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test

build:
  stage: build
  image: node:20
  script:
    - npm ci
    - npx nx affected:build --base=origin/main --head=HEAD --parallel=3
  cache:
    key: nx-${CI_COMMIT_REF_SLUG}
    paths:
      - .nx/cache/
      - node_modules/

test:
  stage: test
  image: node:20
  script:
    - npm ci
    - npx nx affected:test --base=origin/main --head=HEAD --parallel=3
  cache:
    key: nx-${CI_COMMIT_REF_SLUG}
    paths:
      - .nx/cache/
      - node_modules/
```

`--parallel=3` construye hasta 3 proyectos en paralelo. Nx calcula el orden correcto respetando dependencias — si el shell depende de una lib, construye la lib primero.

---

## En números para Yiyit

Con un workspace de 5 apps (shell + 4 remotes) y 8 libs:

| Escenario | Sin affected | Con affected |
|-----------|-------------|--------------|
| Commit en recruiting | Construye 13 proyectos (~10 min) | Construye 1-2 proyectos (~2 min) |
| Commit en @yiyit/shared/auth | Construye 13 proyectos (~10 min) | Construye 5-6 proyectos (~4 min) |
| Commit en docs/README | Construye 13 proyectos (~10 min) | Construye 0 proyectos (caché) |

En sprints normales, la mayoría de commits tocan una sola feature. El ahorro acumulado en tiempo de CI y en minutos de runner (coste en GitLab) es significativo.

---

## Nota sobre el deploy

`nx affected:build` construye los artefactos, pero el deploy de cada remote sigue siendo independiente. El pipeline puede detectar qué apps se construyeron y desplegar solo esas, manteniendo el ciclo de deploy independiente por remote que habilita Module Federation.
