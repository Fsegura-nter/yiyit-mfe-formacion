# Píldora 10 — Deployment con federation.manifest.json

**Semana 4 · Lectura estimada: 12 minutos**

---

## El problema del deployment estático

En la configuración básica de Native Federation, el shell conoce la URL de cada remote en tiempo de build:

```javascript
// federation.config.js del shell
remotes: {
  'recruiting': 'https://recruiting.yiyit.nter.es/remoteEntry.json'
}
```

Esto funciona para un entorno, pero Yiyit tiene al menos dos: pre-producción y producción, con URLs diferentes. Si la URL está hardcodeada en el build, necesitas un build diferente para cada entorno. Eso rompe la ventaja de tener remotes independientes.

---

## La solución: federation.manifest.json

En lugar de URLs hardcodeadas en el build, el shell carga un JSON en tiempo de ejecución que mapea nombres de remotes a sus URLs:

```json
// apps/shell/src/assets/federation.manifest.json (producción)
{
  "recruiting":    "https://recruiting.yiyit.nter.es/remoteEntry.json",
  "evaluaciones":  "https://evaluaciones.yiyit.nter.es/remoteEntry.json",
  "formaciones":   "https://formaciones.yiyit.nter.es/remoteEntry.json"
}
```

El shell lo carga al arrancar, antes de que Angular inicialice:

```typescript
// apps/shell/src/main.ts
import { initFederation } from '@angular-architects/native-federation';

initFederation('assets/federation.manifest.json')
  .then(() => import('./bootstrap'))
  .then(m => m.default);
```

El build del shell es siempre el mismo artefacto. Lo que cambia entre entornos es el `federation.manifest.json` que se despliega junto a él.

---

## Manifests por entorno

```
apps/shell/src/assets/
├── federation.manifest.json          ← producción
├── federation.manifest.staging.json  ← pre-producción
└── federation.manifest.local.json    ← desarrollo local
```

El manifest local apunta a los remotes en localhost:

```json
{
  "recruiting":    "http://localhost:4201/remoteEntry.json",
  "evaluaciones":  "http://localhost:4202/remoteEntry.json",
  "formaciones":   "http://localhost:4203/remoteEntry.json"
}
```

El pipeline de CI/CD decide qué manifest copiar como `federation.manifest.json` antes de desplegar. El código del shell no cambia entre entornos.

---

## Deploy independiente de cada remote

Esta es la ventaja central: cada remote tiene su propio ciclo de despliegue.

Escenario habitual:

1. Se corrige un bug en recruiting
2. Se hace build solo de recruiting: `nx build recruiting`
3. Se sube el artefacto al servidor de recruiting
4. El shell y el resto de remotes no se tocan ni se vuelven a desplegar
5. El próximo usuario que navegue a `/recruiting` carga la versión nueva

El `federation.manifest.json` del shell sigue apuntando a la misma URL. El contenido en esa URL cambió.

---

## Qué pasa si un remote no está disponible

Si el remote de `recruiting` está caído o devuelve error al cargar, el shell puede manejar ese caso con error handling en el lazy load:

```typescript
// apps/shell/src/app/app.routes.ts
import { loadRemoteModule } from '@angular-architects/native-federation';

{
  path: 'recruiting',
  loadChildren: () =>
    loadRemoteModule('recruiting', './Routes')
      .then(m => m.RECRUITING_ROUTES)
      .catch(() =>
        import('./feature-unavailable/feature-unavailable.routes')
          .then(m => m.FEATURE_UNAVAILABLE_ROUTES)
      )
}
```

Si recruiting no carga, el usuario ve una pantalla de "módulo no disponible" en lugar de que toda la aplicación rompa. El resto de remotes siguen funcionando.

---

## Caché del remoteEntry

Un punto a tener en cuenta: si el navegador tiene cacheado el `remoteEntry.json` de un remote, el usuario puede ver la versión anterior hasta que el caché expire.

La configuración estándar: el servidor de cada remote devuelve el `remoteEntry.json` con `Cache-Control: no-cache`. Los chunks del build sí pueden cachearse agresivamente porque Nx genera nombres de archivo con hash (por ejemplo, `main.abc123.js`) — si el contenido cambia, el nombre del chunk cambia, y el caché nunca es stale.

```
recruiting.yiyit.nter.es/
├── remoteEntry.json          ← Cache-Control: no-cache
├── main.abc123.js            ← Cache-Control: max-age=31536000 (1 año)
├── chunk-xyz789.js           ← Cache-Control: max-age=31536000
└── ...
```
