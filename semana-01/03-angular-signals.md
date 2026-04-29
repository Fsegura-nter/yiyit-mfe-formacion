# Píldora 03 — Angular signals

**Semana 1 · Lectura estimada: 15 minutos**

---

## Por qué signals en el contexto de MFE

Signals no son exclusivos de MFE — Angular los introdujo como alternativa a Zone.js para el change detection. Pero en una arquitectura de Micro Frontends tienen un papel específico: son el mecanismo más limpio para compartir estado entre el shell y los remotes, sin eventos custom ni servicios inyectados entre aplicaciones.

---

## La API básica

```typescript
import { signal, computed, effect } from '@angular/core';

// Signal: valor reactivo con lectura síncrona
const count = signal(0);

// Leer: llamada como función
console.log(count()); // 0

// Actualizar
count.set(1);
count.update(v => v + 1);

// Computed: derivado de uno o más signals, se recalcula solo cuando cambian
const doubled = computed(() => count() * 2);

// Effect: se ejecuta cada vez que cambia algún signal que lee
effect(() => {
  console.log(`El valor es ${count()}`);
});
```

---

## Signal vs BehaviorSubject

Si conoces BehaviorSubject, la idea es similar: un valor que notifica a sus consumidores cuando cambia. Las diferencias prácticas:

| | BehaviorSubject | Signal |
|---|---|---|
| Lectura | `.getValue()` o `subscribe` | `signal()` |
| Escritura | `.next(value)` | `signal.set(value)` |
| Derivados | `pipe(map(...))` | `computed(() => ...)` |
| Side effects | `subscribe(...)` | `effect(() => ...)` |
| Async / HTTP | Natural | Necesita `toSignal()` |
| Gestión de suscripción | Manual (`unsubscribe`) | No necesaria |

Para estado síncrono — preferencias de usuario, empleado logado, filtros activos — signals son más directos. Para flujos async como HTTP, RxJS sigue siendo la herramienta correcta. Pueden convivir: `toSignal()` convierte un Observable en un Signal.

---

## toSignal() para HTTP

En Yiyit, la mayoría de los datos vienen de HTTP. `toSignal()` integra el resultado de un Observable en el mundo de signals:

```typescript
@Component({ standalone: true, ... })
export class EmployeeListComponent {
  private employeeService = inject(EmployeeService);

  employees = toSignal(
    this.employeeService.getAll(),
    { initialValue: [] }
  );
}
```

El template usa `employees()` directamente. No hay `subscribe`, no hay `async pipe`, no hay `ngOnDestroy`.

---

## El papel de signals en MFE

En la arquitectura de Yiyit, el shell es el propietario del estado global: quién está logado, qué token tiene, cuál es el empleado activo. Los remotes necesitan leer ese estado.

La forma más directa es exponer esos signals desde una lib compartida:

```typescript
// En @yiyit/shared/auth (lib compartida)
export const currentEmployee = signal<Employee | null>(null);
export const authToken = signal<string | null>(null);
```

El shell escribe en esos signals después del login:
```typescript
import { currentEmployee, authToken } from '@yiyit/shared/auth';

currentEmployee.set(employee);
authToken.set(token);
```

Cualquier remote los lee:
```typescript
import { currentEmployee } from '@yiyit/shared/auth';

@Component({ standalone: true, ... })
export class RecruitingComponent {
  employee = currentEmployee; // Es un signal, se usa como employee() en el template
}
```

Esto funciona porque `@yiyit/shared/auth` se configura como singleton en Native Federation. Hay una sola instancia del signal en memoria, compartida entre el shell y todos los remotes.

Este patrón se desarrolla en detalle en la Píldora 09 (Comunicación entre MFEs) y en la Píldora 12 (Guards y autenticación).

---

## Change detection con signals

Cuando un componente usa signals, Angular puede detectar cambios sin depender de Zone.js. En la práctica: el componente solo se re-renderiza cuando un signal que lee cambia. Eso es más eficiente que el change detection clásico, donde cualquier evento asíncrono puede disparar un ciclo de detección.

En un remote de MFE, cada app tiene su propio contexto de Zone.js. Reducir la dependencia de Zone usando signals simplifica la integración entre el shell y los remotes y evita problemas de doble detección de cambios.
