# Cómo contribuir

## Estrategia de ramas

Usamos **GitHub Flow**: `main` siempre está en estado publicable y todo el trabajo se hace en ramas cortas que salen de `main` y vuelven a ella mediante una pull request. Lo elegimos porque es simple y evita mantener ramas de larga duración (`develop`, `release/*`) que acumulan conflictos.

## Nombres de rama

Formato:

```
<tipo>/<descripcion-corta>
```

Los prefijos de rama son **exactamente los mismos que los tipos de commit** (ver la tabla de la sección siguiente): `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore` y `revert`. Usamos una sola lista para que el prefijo de la rama coincida siempre con el tipo del título de la PR.

Caracteres permitidos en la descripción: letras minúsculas `a-z`, dígitos `0-9` y guiones `-`. Sin espacios, mayúsculas, guiones bajos, tildes ni barras adicionales.

Expresión regular de referencia:

```
^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)\/[a-z0-9]+(-[a-z0-9]+)*$
```

Ejemplos válidos:

- `feat/login-form`
- `fix/null-pointer-on-save`
- `perf/cache-user-lookup`
- `ci/add-lint-workflow`

Ejemplos inválidos:

- `feature/login` → prefijo no permitido
- `feat/Login-Form` → contiene mayúsculas
- `fix/null_pointer` → guion bajo no permitido
- `feat/login/form` → barra extra
- `mi-rama` → falta el prefijo
- `feat/` → falta la descripción

## Mensajes de commit y títulos de PR

Formato (Conventional Commits):

```
<tipo>(<ámbito opcional>)<! opcional>: <descripción>
```

Tipos permitidos:

| Tipo       | Significado                                                   |
|------------|---------------------------------------------------------------|
| `feat`     | Nueva funcionalidad para el usuario                           |
| `fix`      | Corrección de un bug                                          |
| `docs`     | Cambios solo en documentación                                 |
| `style`    | Formato, espacios, punto y coma… sin cambio de lógica         |
| `refactor` | Reestructuración de código sin añadir funcionalidad ni fixes  |
| `perf`     | Mejora de rendimiento                                         |
| `test`     | Añadir o corregir tests                                       |
| `build`    | Sistema de build o dependencias externas                      |
| `ci`       | Configuración de CI/CD                                        |
| `chore`    | Otras tareas que no tocan código de producción ni tests       |
| `revert`   | Revierte un cambio anterior                                   |

Reglas:

- El **ámbito es opcional** y va entre paréntesis: `feat(auth): ...`.
- La descripción **empieza en minúscula**; el resto puede llevar mayúsculas donde corresponda (siglas, nombres propios).
- El título de la PR tiene como máximo **72 caracteres**, sin contar el ` (#número)` que GitHub añade al hacer squash.
- Un cambio incompatible se marca **solo** con `!` antes de los dos puntos: `feat(api)!: remove v1 endpoints`. No uses `BREAKING CHANGE:` en el pie: el cuerpo del mensaje se pierde al hacer squash.

Ejemplos válidos:

- `feat(auth): add password reset flow`
- `fix: handle empty response from API`
- `feat(api)!: remove v1 endpoints`

Ejemplos inválidos:

- `Fix: handle empty response` → el tipo va en minúscula
- `fix: Handle empty response` → la descripción empieza en mayúscula
- `update stuff` → falta el tipo

**Lo que de verdad importa es el título de la PR.** Las PR se mergean con *squash merge*: todos los commits de la rama se combinan en un único commit en `main` cuyo mensaje es solo el título de la PR, seguido de ` (#número)`. El cuerpo de la PR y los mensajes de los commits intermedios no llegan a `main`, así que esos commits pueden ser más informales.

## Pull requests

- Método de merge: **solo squash merge**. El mensaje del commit es el título de la PR.
- Las ramas se **borran automáticamente** al mergear.
- Un ruleset protege `main`:
  - Requiere pull request para mergear (0 aprobaciones).
  - Requiere historial lineal.
  - No se permite force push.
  - No se permite borrar la rama.
- Todavía **no hay CI ni checks automáticos**: las reglas de nombres de rama y títulos de PR de este documento no se validan automáticamente por ahora.
