# Píldora 06 — Native Federation vs Webpack MF

**Semana 2 · Lectura estimada: 12 minutos**

---

## Dos implementaciones del mismo concepto

Module Federation es el concepto (Píldora 05). Hay dos implementaciones principales para Angular:

1. **Webpack Module Federation** — la original, integrada en Webpack 5
2. **Native Federation** — de `@angular-architects/native-federation`, compatible con esbuild y Vite

La diferencia importa porque Angular 18 usa esbuild por defecto. Webpack Module Federation requiere reemplazar el builder, lo que significa builds más lentos y configuración más compleja.

---

## Webpack Module Federation

Es la implementación original, la que estableció los patrones y la terminología que usa todo el ecosistema MFE. Ha sido el estándar de facto durante años y hay mucho material, ejemplos y Stack Overflow sobre ella.

La configuración básica:

```javascript
// webpack.config.js del remote
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'recruiting',
      filename: 'remoteEntry.js',
      exposes: {
        './Routes': './src/app/recruiting/recruiting.routes.ts'
      },
      shared: shareAll({ singleton: true })
    })
  ]
};
```

**El problema con Angular 18**: el nuevo builder de Angular (basado en esbuild) no es compatible con el plugin de Webpack. Para usar Webpack Module Federation con Angular 18 hay que reemplazar el builder con `@angular-builders/custom-webpack`. Eso elimina las ventajas de esbuild: los builds pueden ser 3-5x más lentos.

---

## Native Federation

`@angular-architects/native-federation` implementa los mismos conceptos de Module Federation pero usando ES modules nativos en lugar de Webpack. Es compatible con esbuild y Vite.

La API es intencionalmente similar a Webpack MF:

```javascript
// federation.config.js del remote
const { withNativeFederation, shareAll } = require('@angular-architects/native-federation/config');

module.exports = withNativeFederation({
  name: 'recruiting',
  exposes: {
    './Routes': './src/app/recruiting/recruiting.routes.ts'
  },
  shared: {
    ...shareAll({ singleton: true, strictVersion: true })
  }
});
```

Y en el shell:

```javascript
// federation.config.js del shell
module.exports = withNativeFederation({
  remotes: {},  // vacío: las URLs vienen del federation.manifest.json en runtime
  shared: {
    ...shareAll({ singleton: true, strictVersion: true })
  }
});
```

---

## Qué es igual en ambas

- El concepto de host/remote es idéntico
- La forma de consumir remotes en el router del shell es prácticamente igual
- `shareAll()` existe en ambas para compartir dependencias como singleton
- El concepto de `remoteEntry` existe en ambas (el formato interno difiere, pero el rol es el mismo)
- El `federation.manifest.json` para configuración dinámica existe en ambas

---

## Qué cambia

| | Webpack MF | Native Federation |
|---|---|---|
| Builder | Webpack (no esbuild) | esbuild nativo de Angular |
| Velocidad de build | Lenta | Rápida |
| Angular 18 compatibility | Requiere builder custom | Nativa |
| Formato del remoteEntry | JS bundle | JSON + ES modules |
| Configuración | `webpack.config.js` | `federation.config.js` |
| Madurez | Muy madura, mucha doc | Madura, activamente mantenida |

---

## La elección para Yiyit

La migración de Yiyit usa **Native Federation**. La razón es directa: Angular 18, esbuild nativo, y sin necesidad de configurar Webpack. El plan de migración ya asume esta elección.

Si encuentras ejemplos, tutoriales o proyectos de referencia que usen Webpack Module Federation, los conceptos son directamente aplicables — solo la configuración concreta difiere.

---

## Nota sobre interoperabilidad

Native Federation puede interoperar con Webpack Module Federation en algunos escenarios (un remote Webpack con un host Native o viceversa). Para Yiyit, como todo migra a la vez en el parón planificado, esto no aplica.
