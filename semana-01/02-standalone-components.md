# Píldora 02 — Angular standalone components

**Semana 1 · Lectura estimada: 12 minutos**

---

## Por qué importa en el contexto de MFE

Si ya trabajas con Angular 18, habrás visto `standalone: true` en componentes y quizás lo hayas usado. En la arquitectura de Micro Frontends, los standalone components no son una preferencia de estilo — son el fundamento que hace posible que cada MFE arranque de forma independiente.

---

## El problema con NgModules en MFE

En la arquitectura clásica de Angular, los componentes viven dentro de NgModules. Cuando dos aplicaciones independientes (shell + remote) quieren compartir un componente, necesitan compartir el módulo que lo declara. Eso crea dependencias en tiempo de build que rompen el aislamiento que busca MFE.

Con standalone components, cada componente declara explícitamente sus propias dependencias. No necesita un módulo contenedor. Eso lo hace perfectamente portable entre aplicaciones.

---

## Qué cambia

**Antes (NgModule):**
```typescript
@NgModule({
  declarations: [EmployeeCardComponent],
  imports: [CommonModule, AvatarModule],
  exports: [EmployeeCardComponent]
})
export class EmployeeModule {}
```

**Ahora (standalone):**
```typescript
@Component({
  selector: 'app-employee-card',
  standalone: true,
  imports: [CommonModule, AvatarModule],
  templateUrl: './employee-card.component.html'
})
export class EmployeeCardComponent {}
```

El componente declara lo que necesita. Puede importarse directamente, sin pasar por ningún módulo.

---

## bootstrapApplication

En un MFE, cada aplicación remota tiene su propio punto de entrada. Con standalone, el bootstrap es más directo:

```typescript
// main.ts del remote de recruiting
bootstrapApplication(AppComponent, {
  providers: [
    provideRouter(routes),
    provideHttpClient()
  ]
});
```

No hay `AppModule`. No hay `platformBrowserDynamic().bootstrapModule()`. Cada remote arranca con exactamente los providers que necesita, sin heredar nada de otro módulo.

---

## Lazy loading sin módulos

El lazy loading de rutas en Angular siempre ha existido, pero antes requería un NgModule como destino. Con standalone hay dos opciones:

Cargar un componente directamente:
```typescript
{
  path: 'recruiting',
  loadComponent: () => import('./recruiting/recruiting.component')
    .then(m => m.RecruitingComponent)
}
```

O cargar un árbol de rutas completo:
```typescript
{
  path: 'recruiting',
  loadChildren: () => import('./recruiting/recruiting.routes')
    .then(m => m.RECRUITING_ROUTES)
}
```

En MFE, el shell usará el segundo patrón para cargar remotes completos — no un componente, sino todas las rutas de una feature.

---

## El patrón de un remote en Yiyit

Cada remote en la arquitectura MFE de Yiyit sigue esta estructura:

```
apps/recruiting/src/
├── main.ts                    ← bootstrapApplication(AppComponent, {...})
├── app/
│   ├── app.component.ts       ← standalone: true, layout mínimo del remote
│   └── recruiting.routes.ts   ← rutas del dominio (expuestas vía federation)
```

El `AppComponent` del remote es standalone. Las rutas son standalone. El bootstrap es standalone. Sin NgModules en ninguna capa.

---

## Migración del código actual de Yiyit

El código actual en `yiyit-front/src/app/features/` mezcla componentes con y sin NgModules. Antes de mover una feature a su propio remote, se convierte a standalone. El proceso es mecánico:

1. Añadir `standalone: true` al componente
2. Mover los imports del NgModule al array `imports` del componente
3. Eliminar el NgModule si ya no declara nada más

Angular 18 incluye el schematics `ng generate @angular/core:standalone` que automatiza parte de esta migración.
