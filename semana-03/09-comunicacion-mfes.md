# Píldora 09 — Comunicación entre MFEs

**Semana 3 · Lectura estimada: 15 minutos**

---

## El reto de la comunicación

En una aplicación Angular monolítica, la comunicación entre features es directa: servicios inyectables, signals, NgRx store. En MFE, cada remote es una aplicación con su propio inyector. No puedes inyectar el servicio de recruiting en el componente de evaluaciones.

Las opciones son: libs compartidas con signals, CustomEvents del navegador, o el estado en la URL.

---

## Qué NO hacer

**Importar directamente de otro remote:**
```typescript
// En el remote de evaluaciones — INCORRECTO
import { CandidateService } from 'recruiting/services';
```
Esto crea acoplamiento en tiempo de build. Si recruiting cambia su API interna, evaluaciones falla. Destruye el aislamiento que buscamos en MFE.

**Variables globales sin tipado:**
```javascript
window.__yiyitState = { employee: { ... } }; // INCORRECTO
```
Sin tipado, sin reactividad, difícil de debuggear, fácil de corromper.

---

## Opción 1: Lib compartida con signals (recomendado para estado global)

La forma más limpia para el estado que todos los remotes necesitan (empleado logado, token, rol):

```typescript
// libs/shared/auth/src/lib/auth.signal.ts
import { signal } from '@angular/core';
import { Employee } from '@yiyit/shared/models';

export const currentEmployee = signal<Employee | null>(null);
export const authToken = signal<string | null>(null);
```

El shell escribe en esos signals después del login:
```typescript
// shell/src/app/auth/auth.service.ts
import { currentEmployee, authToken } from '@yiyit/shared/auth';

// Después de recibir el token OAuth y cargar el perfil
currentEmployee.set(employee);
authToken.set(token);
```

Cualquier remote los lee sin inyección, sin suscripción:
```typescript
// remote de recruiting
import { currentEmployee } from '@yiyit/shared/auth';

@Component({ standalone: true, ... })
export class RecruitingComponent {
  employee = currentEmployee; // signal, se usa como employee() en el template
}
```

Esto funciona porque `@yiyit/shared/auth` está configurada como `singleton: true` en Native Federation. Hay una sola instancia del signal en memoria, compartida entre shell y todos los remotes.

---

## Opción 2: CustomEvents (para notificaciones puntuales)

Para eventos que no son estado persistente — "el usuario acaba de crear un candidato", "se ha completado una evaluación" — los Custom Events del navegador son la opción más directa:

```typescript
// En el remote de recruiting, al crear un candidato
window.dispatchEvent(new CustomEvent('yiyit:candidato-creado', {
  detail: { candidatoId: 123, nombre: 'Ana García' }
}));

// En el shell o en otro remote que necesite saber
window.addEventListener('yiyit:candidato-creado', (event: CustomEvent) => {
  // Actualizar un contador, mostrar una notificación...
  console.log(event.detail.candidatoId);
});
```

**Cuándo usar CustomEvents:** comunicación de "disparo y olvida", notificaciones de acciones que otros remotes o el shell pueden querer escuchar.

**Cuándo NO usar CustomEvents:** estado que necesita persistir, que se lee sincrónicamente, o que multiple componentes necesitan observar al mismo tiempo — para eso los signals son mejores.

**Convención en Yiyit:** todos los CustomEvents tienen el prefijo `yiyit:` para evitar colisiones con eventos del navegador o de librerías de terceros.

---

## Opción 3: Estado en la URL

El router del shell es compartido. La URL es estado visible, persistible, y bookmarkeable. Si el remote de evaluaciones necesita saber qué empleado está seleccionado, el ID puede estar en la URL:

```
/evaluaciones/employee/456/annual-review
```

El remote lee el parámetro de ruta:
```typescript
@Component({ standalone: true, ... })
export class AnnualReviewComponent {
  private route = inject(ActivatedRoute);
  employeeId = toSignal(this.route.params.pipe(map(p => p['id'])));
}
```

**Cuándo usar URL state:** cuando el estado define la vista y debe ser persistible (compartir enlace, recargar página, navegar hacia atrás).

---

## Resumen: cuándo usar cada patrón

| Caso | Patrón |
|------|--------|
| Empleado logado, token OAuth | Lib compartida con signal |
| Rol del usuario | Lib compartida con signal |
| Notificación de acción puntual | CustomEvent |
| Qué entidad está seleccionada actualmente | URL params |
| Filtros activos en un listado | URL query params |
| Estado de UI transitorio (panel abierto, tab activo) | Estado local del componente |

---

## En Yiyit: el flujo concreto

1. Usuario se autentica → shell escribe `currentEmployee` y `authToken`
2. Usuario navega a `/recruiting` → shell carga el remote
3. Remote de recruiting monta → lee `authToken()` desde `@yiyit/shared/auth`
4. Interceptor HTTP añade el token a todas las peticiones del remote automáticamente
5. Remote lee `currentEmployee()` para mostrar el nombre en el header o verificar permisos

El remote nunca gestiona auth. Solo consume estado que el shell ya preparó.
