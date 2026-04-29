# Píldora 12 — Guards y autenticación centralizada en el shell

**Semana 4 · Lectura estimada: 15 minutos**

---

## El principio: auth es responsabilidad del shell

En la arquitectura MFE de Yiyit, la autenticación es responsabilidad exclusiva del shell. Los remotes no gestionan login, no manejan el flujo OAuth de Google, y no almacenan tokens. Cuando un remote monta, asume que el usuario ya está autenticado — porque el shell se encargó de eso antes de cargar el remote.

Esto simplifica cada remote: no hay que implementar guards de autenticación, no hay que gestionar redirecciones a login, no hay que renovar tokens.

---

## El flujo completo de autenticación

```
Usuario abre Yiyit (shell)
        ↓
Shell verifica si hay token válido en localStorage
        ↓
No hay token válido → Shell redirige a Google OAuth
        ↓
Google callback → Shell recibe token + perfil del empleado
        ↓
Shell escribe en signals compartidos:
  authToken.set(token)
  currentEmployee.set(employee)
        ↓
Shell activa la ruta solicitada (por ejemplo, /recruiting)
        ↓
Remote de recruiting carga → lee authToken() de @yiyit/shared/auth
        ↓
Interceptor HTTP añade el token a todas las peticiones del remote
```

El remote nunca ve el flujo OAuth. Cuando monta, el estado ya está disponible.

---

## Guards en el shell

El guard de autenticación principal vive en el shell y protege todas las rutas que requieren usuario logado:

```typescript
// libs/shared/auth/src/lib/auth.guard.ts
import { inject } from '@angular/core';
import { Router } from '@angular/router';
import { authToken } from './auth.signal';

export const authGuard = () => {
  const token = authToken();
  if (token) return true;

  inject(Router).navigate(['/login']);
  return false;
};
```

En el router del shell:

```typescript
// apps/shell/src/app/app.routes.ts
export const routes: Routes = [
  { path: 'login', loadComponent: () => import('./auth/login.component').then(m => m.LoginComponent) },
  {
    path: '',
    canActivate: [authGuard],
    children: [
      {
        path: 'recruiting',
        loadChildren: () =>
          loadRemoteModule('recruiting', './Routes')
            .then(m => m.RECRUITING_ROUTES)
      },
      {
        path: 'evaluaciones',
        loadChildren: () =>
          loadRemoteModule('evaluaciones', './Routes')
            .then(m => m.EVALUACIONES_ROUTES)
      }
    ]
  }
];
```

Si el usuario no está autenticado, el guard redirige al login antes de que el remote empiece a cargarse. El remote nunca llega a instanciarse.

---

## El interceptor compartido

El interceptor HTTP que añade el token a las peticiones vive en `@yiyit/shared/auth`:

```typescript
// libs/shared/auth/src/lib/auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { authToken } from './auth.signal';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = authToken();
  if (!token) return next(req);

  return next(req.clone({
    setHeaders: { Authorization: `Bearer ${token}` }
  }));
};
```

Cada remote lo registra en su `bootstrapApplication`:

```typescript
// apps/recruiting/src/main.ts
bootstrapApplication(AppComponent, {
  providers: [
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor]))
  ]
});
```

Un interceptor, todos los remotes lo usan, el token viene siempre del mismo signal. Si el token rota, todos los remotes usan el nuevo automáticamente.

---

## Guards por rol en los remotes

Para restricciones más específicas — solo ciertos roles pueden acceder a una sección dentro de un remote — el guard vive en el remote:

```typescript
// apps/recruiting/src/app/guards/manager.guard.ts
import { inject } from '@angular/core';
import { Router } from '@angular/router';
import { currentEmployee } from '@yiyit/shared/auth';

export const managerGuard = () => {
  const employee = currentEmployee();
  if (employee?.rol === 'MANAGER') return true;

  inject(Router).navigate(['/recruiting']); // redirige a la vista base del remote
  return false;
};
```

El guard lee `currentEmployee()` de la lib compartida. No necesita hacer ninguna petición HTTP — el perfil ya está cargado por el shell.

---

## Token refresh

El token OAuth de Google expira. La renovación es responsabilidad del shell. Cuando el shell detecta que el token está próximo a expirar:

1. El shell solicita un nuevo token (silently, sin redirigir al usuario)
2. Actualiza `authToken.set(nuevoToken)`
3. Los remotes no hacen nada — el signal se actualizó, el próximo request usa el nuevo token automáticamente

---

## Resumen: responsabilidades

| Responsabilidad | Quién |
|----------------|-------|
| Flujo OAuth de Google | Shell |
| Almacenar y renovar el token | Shell |
| Escribir `authToken` y `currentEmployee` | Shell |
| Guard de autenticación base | Lib `@yiyit/shared/auth` (usado por shell) |
| Interceptor HTTP con el token | Lib `@yiyit/shared/auth` (registrado en cada remote) |
| Guard de rol específico | Remote (lee `currentEmployee` de shared/auth) |

---

## Lo que significa para el desarrollador de un remote

Si estás desarrollando el remote de evaluaciones:

- El token ya está en `authToken()` — no lo gestionas
- El interceptor de la lib shared lo añade a todos los requests automáticamente
- Si necesitas el perfil del usuario, lees `currentEmployee()`
- Si necesitas restringir por rol, creas un guard local en el remote que lee `currentEmployee()`
- Si el usuario no tiene acceso, el guard redirige dentro del remote (no al login global — eso es responsabilidad del shell)

La autenticación como problema ya está resuelto. El remote solo consume el resultado.
