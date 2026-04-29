# Píldora 07 — shareAll() y singletons

**Semana 3 · Lectura estimada: 12 minutos**

---

## El problema: duplicación de dependencias

Imagina que el shell y el remote de recruiting incluyen Angular en su bundle de forma independiente. El usuario descarga Angular dos veces. Más grave: hay dos instancias de `@angular/core` en memoria. Eso rompe los inyectores, el router, Zone.js, y cualquier servicio que sea singleton por diseño.

Esto no es teórico — es el error más común al empezar con MFE y los síntomas son difíciles de debuggear: componentes que no se renderizan, inyecciones que devuelven `null`, o el router que no detecta cambios de ruta.

Module Federation resuelve esto con `shared`.

---

## Cómo funciona el sharing

Cuando shell y recruiting declaran `@angular/core` como `shared`, Native Federation negocia en tiempo de ejecución:

1. El shell carga `@angular/core v18.x`
2. El remote detecta que ya hay una versión disponible compatible con la suya
3. El remote usa la del shell — no descarga ni instancia la suya

Para que esto funcione, ambos deben estar de acuerdo en que la versión es compatible.

---

## `singleton: true`

`singleton: true` significa que solo puede haber una instancia de esa dependencia en toda la aplicación, sin importar cuántos remotes la declaren como shared.

```javascript
shared: {
  '@angular/core': { singleton: true, strictVersion: true }
}
```

`strictVersion: true` hace que falle explícitamente si hay un conflicto de versiones, en lugar de cargar dos instancias silenciosamente. Cuando hay un conflicto de versiones sin `strictVersion`, el comportamiento es impredecible.

Para Angular, `singleton: true` es **obligatorio** en:

- `@angular/core`
- `@angular/common`
- `@angular/router`
- `@angular/forms`
- `zone.js`

Sin singleton en estos paquetes, la aplicación se rompe.

---

## `shareAll()`

Configurar manualmente cada dependencia compartida para un proyecto con 30+ dependencias es inviable. `shareAll()` genera automáticamente la configuración shared para todas las dependencias declaradas en `package.json`:

```javascript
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

Una línea: todas las dependencias son singleton y strict. Es el punto de partida correcto para Yiyit.

---

## Cuándo shareAll() puede ser un problema

`shareAll()` comparte todo, incluyendo librerías que quizás no deberían compartirse — porque las versiones difieren entre remotes, o porque una lib necesita instancias independientes.

En Yiyit esto no es un problema inmediato porque:
- Todos los remotes usan las mismas versiones de Angular y PrimeNG (mismo `package.json`)
- No hay librerías que requieran instancias independientes por remote

Si en el futuro un remote necesita una versión diferente de alguna dependencia, se excluye explícitamente de `shareAll()`:

```javascript
shared: {
  ...shareAll({ singleton: true }),
  'alguna-lib-especial': { singleton: false, requiredVersion: 'auto' }
}
```

---

## PrimeNG en el contexto de Yiyit

PrimeNG tiene estilos globales y un servicio de configuración (temas, idioma, etc.) que debe ser singleton. En la arquitectura de Yiyit, el shell configura PrimeNG y los remotes lo consumen como shared. Esto garantiza coherencia visual sin que cada remote configure el tema por separado, y evita que los estilos globales de PrimeNG se carguen múltiples veces.

---

## Resumen práctico

Cuando configures un nuevo remote de Yiyit, la configuración de shared siempre empieza con:

```javascript
shared: {
  ...shareAll({ singleton: true, strictVersion: true })
}
```

Solo se ajusta si hay un caso específico que lo justifique. Por defecto, `shareAll()` con singleton es la respuesta correcta.
