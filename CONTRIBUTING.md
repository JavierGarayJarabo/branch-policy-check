# Contributing

## Branching strategy

Usamos **GitHub Flow**: `main` está siempre desplegable y todo el trabajo se hace en ramas cortas que salen de `main` y vuelven a ella mediante una pull request. Lo elegimos porque es simple, encaja con despliegue continuo y evita mantener ramas de larga duración (`develop`, `release/*`) que acumulan conflictos.

## Branch naming

Formato:

```
<prefijo>/<descripcion-corta>
```

Prefijos permitidos:

| Prefijo     | Uso                                          |
|-------------|----------------------------------------------|
| `feat/`     | Nueva funcionalidad                          |
| `fix/`      | Corrección de un bug                         |
| `docs/`     | Solo documentación                           |
| `chore/`    | Mantenimiento, dependencias, configuración   |
| `refactor/` | Cambio de código sin cambiar comportamiento  |
| `test/`     | Añadir o corregir tests                      |
| `ci/`       | Cambios en pipelines y workflows             |

Caracteres permitidos en la descripción: letras minúsculas `a-z`, dígitos `0-9` y guiones `-`. Sin espacios, mayúsculas, guiones bajos, tildes ni barras adicionales.

Expresión regular de referencia:

```
^(feat|fix|docs|chore|refactor|test|ci)\/[a-z0-9]+(-[a-z0-9]+)*$
```

Ejemplos válidos:

- `feat/login-form`
- `fix/null-pointer-on-save`
- `ci/add-lint-workflow`
- `docs/update-readme`

Ejemplos inválidos:

- `feature/login` → prefijo no permitido
- `feat/Login-Form` → contiene mayúsculas
- `fix/null_pointer` → guion bajo no permitido
- `feat/login/form` → barra extra
- `mi-rama` → falta el prefijo
- `feat/` → falta la descripción

## Commit messages and PR titles

Seguimos [Conventional Commits](https://www.conventionalcommits.org/):

```
<tipo>(<ámbito opcional>): <descripción>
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
| `revert`   | Revierte un commit anterior                                   |

Reglas:

- El **ámbito es opcional** y va entre paréntesis: `feat(auth): ...`.
- La descripción va en minúscula, en imperativo y sin punto final.
- La cabecera completa tiene una **longitud máxima de 72 caracteres**.
- Un cambio incompatible se marca con `!` tras el tipo/ámbito (`feat(api)!: ...`) o con `BREAKING CHANGE:` en el pie.

Ejemplos:

- `feat(auth): add password reset flow`
- `fix: handle empty response from api`
- `ci: run tests on pull requests`

**Lo que de verdad importa es el título de la PR.** Las PR se mergean con *squash merge*, así que todos los commits de la rama se combinan en un único commit en `main` cuyo mensaje es el título de la PR. Por eso el título de la PR es lo que se valida y lo que queda en el historial (y lo que usan las herramientas de changelog/versionado). Los commits intermedios de tu rama pueden ser más informales.

## Pull requests

- Todo cambio entra en `main` mediante una pull request; no se hace push directo.
- Método de merge: **solo squash merge** (merge commit y rebase merge desactivados). La rama se borra automáticamente tras el merge.
- `main` está protegida con las siguientes reglas:
  - Requiere pull request antes de mergear.
  - Requiere que pasen los checks de CI (build, tests, lint y validación del nombre de rama y del título de la PR).
  - Requiere que la rama esté actualizada con `main` antes de mergear.
  - Requiere al menos una aprobación en la revisión (si el equipo tiene más de una persona).
  - No se permiten force pushes ni borrar la rama.
