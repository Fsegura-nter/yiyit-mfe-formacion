# Píldora 05 — Qué es Module Federation

**Semana 2 · Lectura estimada: 15 minutos**

---

## El problema que resuelve

En la arquitectura MFE, cada remote (recruiting, evaluaciones, formaciones) es una aplicación Angular independiente con su propio build. Pero el shell necesita cargar esas aplicaciones en tiempo de ejecución — cuando el usuario navega a `/recruiting`, el shell carga la aplicación de recruiting y la inserta en su router outlet.

¿Cómo hace eso? Con Module Federation.

---

## El concepto central

Module Federation es una característica del sistema de módulos JavaScript que permite que una aplicación cargue código de otra aplicación en tiempo de ejecución, de forma dinámica.

Antes de Module Federation: si querías incluir código de otra aplicación, tenías que publicarlo como paquete npm e instalarlo. Eso significa versiones, publicaciones, y acoplamiento en tiempo de build.

Con Module Federation: el remote expone módulos (rutas, componentes, servicios) como URLs. El host los importa dinámicamente cuando los necesita. No hay paquetes npm, no hay versiones que gestionar, no hay build compartido.

---

## Los roles: host y remote

**Remote** (por ejemplo, recruiting):
- Es una aplicación Angular completa con su propio build
- Declara qué expone: sus rutas, sus componentes principales
- Se despliega en su propia URL: `https://recruiting.yiyit.nter.es`
- Genera un archivo `remoteEntry.json` que el host consume

**Host** (el shell):
- Conoce el nombre de cada remote y su URL
- Cuando el usuario navega a una ruta, carga dinámicamente el módulo del remote
- Inserta el componente del remote en su `<router-outlet>`

---

## Cómo funciona a nivel técnico

```
Usuario navega a /recruiting
        ↓
Shell activa la ruta 'recruiting'
        ↓
Shell hace GET recruiting.yiyit.nter.es/remoteEntry.json
        ↓
Descarga el módulo JS del remote (solo la primera vez)
        ↓
Instancia los componentes del remote en el router outlet del shell
        ↓
El usuario ve la pantalla de recruiting
```

El `remoteEntry.json` es el punto de entrada que el host descarga. Contiene los metadatos necesarios para que el host sepa qué módulos expone el remote y dónde están sus chunks.

---

## Compartir dependencias

Sin Module Federation, si shell y recruiting incluyen Angular en su bundle, el usuario descarga Angular dos veces. Module Federation resuelve esto con `shared`: dependencias que solo se descargan una vez y se reutilizan entre host y remotes.

```javascript
// federation.config.js del remote
shared: {
  '@angular/core': { singleton: true, strictVersion: true },
  '@angular/common': { singleton: true },
  '@angular/router': { singleton: true }
}
```

Angular se descarga una vez (cuando carga el shell) y el remote lo reutiliza. La Píldora 07 explica esto en detalle.

---

## Un remote visto desde el shell

El shell define las rutas de los remotes sin importar su código directamente:

```typescript
// shell/src/app/app.routes.ts
import { loadRemoteModule } from '@angular-architects/native-federation';

export const routes: Routes = [
  {
    path: 'recruiting',
    loadChildren: () =>
      loadRemoteModule('recruiting', './Routes')
        .then(m => m.RECRUITING_ROUTES)
  }
];
```

`loadRemoteModule('recruiting', './Routes')` no es un path local — es un módulo federado. El nombre `'recruiting'` resuelve contra el `federation.manifest.json` que mapea nombres a URLs (ver Píldora 10).

---

## Lo que cambia en el desarrollo local

Para el desarrollador, el flujo local cambia ligeramente: en lugar de correr solo el shell, hay que correr el shell y los remotes que necesitas simultáneamente.

```bash
# En terminales separadas:
nx serve shell
nx serve recruiting
nx serve evaluaciones
```

O con Nx:
```bash
nx serve shell --devRemotes=recruiting,evaluaciones
```

El shell carga los remotes desde `localhost:4201`, `localhost:4202`, etc. El manifest de desarrollo apunta a esos puertos locales.

---

## Mental model: lo que NO cambia

Module Federation no cambia cómo escribes Angular. Los componentes son componentes, los servicios son servicios, el router sigue siendo el router. Lo que cambia es el límite entre aplicaciones: en lugar de importar un componente de otra feature con un path relativo, ese componente viene de una URL remota cargada en tiempo de ejecución.
