# Píldora 01 — Por qué los monolitos frontend se rompen

**Semana 1 · Lectura estimada: 10 minutos**

---

## El punto de partida

Yiyit es, ahora mismo, una aplicación Angular que vive en un único repositorio, se construye con un único build, y se despliega como un único artefacto. Eso es un monolito frontend.

Durante años, este modelo funciona bien. El problema aparece cuando la aplicación crece, y con ella el equipo que la mantiene.

---

## Los síntomas

**El bundle crece sin control**

Cada nueva feature que se añade a Yiyit — recruiting, evaluaciones, formaciones, tableros internos — va al mismo bundle. Angular hace code splitting con lazy loading, pero todo sigue compilando junto. A medida que el código crece, los tiempos de build se alargan: lo que tardaba 30 segundos tarda 90.

**Los deploys son todos o nada**

Si hoy corriges un bug en el módulo de ausencias, tienes que desplegar toda la aplicación. No existe la posibilidad de desplegar solo "ausencias" sin tocar el resto. Si el build falla por un problema en otra parte, tu fix espera.

**La coordinación se complica**

En un equipo pequeño, trabajar en el mismo repositorio es manejable. Cuando el equipo crece, las ramas entran en conflicto, los merges son costosos, y dos personas no pueden trabajar en el mismo área del código sin pisarse.

**Las dependencias se enredan**

Sin fronteras claras, es tentador importar desde cualquier parte. Un componente de recruiting importa un helper de evaluaciones, que importa algo de empleados. El grafo de dependencias se convierte en un plato de espagueti que nadie quiere tocar.

---

## Por qué Yiyit llegará a este punto

Ahora mismo, Yiyit tiene 20+ features. Recruiting, evaluaciones, plan de carrera, certificaciones, CVs, tableros, permisos, proyectos... Cada una tiene sus componentes, servicios, modelos y rutas. Todo convive en `yiyit-front/src/app/features/`.

El código existe y funciona. El problema no es hoy — es cuando escale, cuando haya más desarrolladores trabajando en paralelo, o cuando una feature necesite desplegarse a producción de forma independiente sin esperar a las demás.

---

## Qué propone la arquitectura de Micro Frontends

La idea central es tratar cada dominio funcional (o grupo de features relacionadas) como una aplicación independiente que se integra en tiempo de ejecución, no en tiempo de build.

En la arquitectura objetivo de Yiyit:

- Existe un **shell** — la aplicación principal que gestiona el layout, la navegación y la autenticación.
- Cada dominio (recruiting, evaluaciones, formaciones...) es un **remote** — una aplicación Angular independiente con su propio build y su propio deploy.
- El shell carga los remotes dinámicamente cuando el usuario navega.

Esto significa que si mañana se corrige un bug en recruiting, solo se despliega recruiting. El shell y el resto de features no se tocan.

---

## Lo que no cambia

Angular sigue siendo Angular. Componentes, servicios, guards, interceptors — todo funciona igual. Lo que cambia es cómo se organizan y cómo se comunican entre sí.

Las siguientes píldoras construyen sobre este modelo. Primero los fundamentos que hacen posible la arquitectura (standalone components, signals), luego la infraestructura (Nx, Module Federation, Native Federation), y finalmente los patrones concretos (comunicación, auth, deployment).
