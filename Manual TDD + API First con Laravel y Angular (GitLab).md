# Manual: TDD + API First con Laravel y Angular (versión GitLab)

Dec 5, 2026 · @Rubén

## Introducción

> **Versión GitLab.** Este manual es idéntico al original salvo en lo que depende de la plataforma donde se aloja el repositorio: crear el repositorio (1.6), los *merge requests* (1.5 y Paso 10), la integración continua con **GitLab CI/CD** (9.3), oasdiff (9.4) y la protección de `main` (9.5). Si usas GitHub, sigue el *Manual TDD + API First con Laravel y Angular*.

Este manual enseña a construir una aplicación web con **Laravel** (backend) y **Angular** (frontend) escribiendo primero el **contrato de la API** y después el código guiado por **tests**. Está pensado para personas sin experiencia previa en estas técnicas: cada paso explica qué se hace, por qué se hace y cómo hacerlo, con comandos que puedes copiar.

A lo largo del manual construiremos una pequeña aplicación de **tareas con etiquetas**. Cada tarea puede tener varias etiquetas y cada etiqueta puede estar en varias tareas: es una relación **muchos a muchos (m:n)**, la más habitual en aplicaciones reales y la que más dudas genera al diseñar una API. La aplicación permite listar tareas (y filtrarlas por etiqueta), crear tareas con etiquetas, crear etiquetas y cambiar las etiquetas de una tarea. La lógica de negocio es deliberadamente sencilla para que el foco esté en el método.

### Qué es API First

API First significa que **la API se diseña y se acuerda antes de programarla**. El diseño se escribe en un fichero con el estándar [OpenAPI](https://www.openapis.org/), llamado **contrato**. Ese fichero describe cada endpoint (URL y método), qué datos recibe, qué devuelve y qué errores puede dar.

Por qué merece la pena:

- **Frontend y backend trabajan en paralelo** desde el primer día: el frontend usa un servidor falso (mock) generado a partir del contrato mientras el backend se programa.
- **Un único sitio de verdad**: si hay una duda sobre cómo es la respuesta, se mira el contrato, no el código ni un mensaje de chat.
- **Herramientas automáticas**: del contrato se generan tipos TypeScript, el cliente HTTP de Angular, los mocks y la documentación.
- **Los cambios peligrosos se detectan solos**: una herramienta compara versiones del contrato y avisa si un cambio rompería a quien usa la API.

### Qué es TDD

TDD (*Test-Driven Development*, desarrollo guiado por tests) consiste en **escribir el test antes que el código**. Se trabaja en ciclos muy cortos de tres fases:

1. **Rojo**: escribes un test que describe lo que quieres conseguir. Lo ejecutas y falla, porque el código aún no existe.
2. **Verde**: escribes el código mínimo para que el test pase. Nada más.
3. **Refactor**: mejoras el código (nombres, duplicados, estructura) sabiendo que los tests te avisarán si rompes algo.

Por qué merece la pena: obliga a pensar en el comportamiento antes que en la implementación, deja una red de seguridad para cambiar el código sin miedo y produce código más fácil de probar, que suele ser código mejor organizado.

### Por qué combinarlos

El contrato dice **qué** debe hacer la API; los tests comprueban **que lo hace**. En este manual, cada test del backend verifica además que la respuesta cumple exactamente el contrato, y el frontend se prueba con mocks generados del mismo contrato. Así, backend y frontend no pueden divergir sin que un test falle.

### Las herramientas, de un vistazo

| Paso | Herramienta | Para qué sirve |
| --- | --- | --- |
| 0 | [Git](https://git-scm.com/), [PHP](https://www.php.net/), [Composer](https://getcomposer.org/), [Node.js](https://nodejs.org/) | Base para todo lo demás |
| 1 | [Laravel](https://laravel.com/docs), [Angular](https://angular.dev/) | Frameworks de backend y frontend |
| 2 | [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0) | Escribir el contrato |
| 3 | [Spectral](https://docs.stoplight.io/docs/spectral/674b27b261c3c-overview) | Revisar que el contrato está bien escrito |
| 4 | [Prism](https://docs.stoplight.io/docs/prism/674b27b261c3c-prism-overview) | Servidor falso a partir del contrato |
| 5 | [orval](https://orval.dev/) | Generar tipos, cliente Angular y mocks |
| 6 | [Pest](https://pestphp.com/) + [openapi-httpfoundation-testing](https://github.com/osteel/openapi-httpfoundation-testing) | Tests del backend y validación contra el contrato |
| 7 | [Vitest](https://vitest.dev/), [Angular Testing Library](https://testing-library.com/docs/angular-testing-library/intro/), [MSW](https://mswjs.io/) | Tests del frontend con API simulada |
| 8 | [Playwright](https://playwright.dev/) | Tests de extremo a extremo en un navegador real |
| 9 | [Husky](https://typicode.github.io/husky/), [lint-staged](https://github.com/lint-staged/lint-staged), [commitlint](https://commitlint.js.org/), [GitLab CI/CD](https://docs.gitlab.com/ci/), [oasdiff](https://www.oasdiff.com/) | Automatizar todo lo anterior y validar los mensajes de commit |

El diagrama del flujo completo está al final de esta introducción.

> Convención del manual: los comandos se ejecutan desde la carpeta raíz del proyecto (`tareas-app/`) salvo que se indique otra. Las líneas que empiezan por `#` dentro de los bloques de comandos son comentarios.

&#91;embedded content: Flujo API First + TDD · 7 pasos, 3 en paralelo\]

El contrato aprobado alimenta tres trabajos a la vez: el backend se programa con TDD, el frontend usa el código generado y Prism permite desarrollar sin backend. Los tests E2E y el CI cierran el ciclo.

## Paso 0 · Preparar el entorno

**Qué se hace:** instalar los programas básicos que necesitan Laravel, Angular y las herramientas de testing.

**Por qué:** cada herramienta del manual depende de una de estas cuatro piezas. Tenerlas en versiones recientes evita la mayoría de errores raros.

| Programa | Para qué | Versión recomendada | Web oficial |
| --- | --- | --- | --- |
| Git | Control de versiones | La más reciente | [git-scm.com](https://git-scm.com/downloads) |
| PHP | Ejecutar Laravel | 8.3 o superior (mejor 8.4) | [php.net](https://www.php.net/downloads) |
| Composer | Gestor de paquetes de PHP | 2.x | [getcomposer.org](https://getcomposer.org/download/) |
| Node.js + npm | Ejecutar Angular y las herramientas JavaScript | La versión LTS actual | [nodejs.org](https://nodejs.org/) |
| Editor | Escribir código | — | [VS Code](https://code.visualstudio.com/) o [PhpStorm](https://www.jetbrains.com/phpstorm/) |
| Base de datos: MariaDB | Guardar las tareas y las etiquetas. En Windows, la que trae [Laragon](https://laragon.org/) | 11.x (Laragon incluye la 11.8) | [mariadb.org](https://mariadb.org/download/) |

### Tutorial (Linux)

1. **Instala Git.** En Fedora y derivadas:

```bash
sudo dnf install git
git config --global user.name "Tu Nombre"
git config --global user.email "tu@correo.com"
```

2. **Instala PHP, Composer y el instalador de Laravel** con el script oficial de Laravel, [php.new](https://php.new/). Instala las tres cosas de una vez:

```bash
/bin/bash -c "$(curl -fsSL https://php.new/install/linux)"
```

Cierra y vuelve a abrir la terminal para que se carguen las rutas nuevas. En macOS y Windows, la alternativa oficial es [Laravel Herd](https://herd.laravel.com/).

3. **Instala Node.js con nvm** ([nvm-sh/nvm](https://github.com/nvm-sh/nvm)). nvm permite tener varias versiones de Node y cambiar entre ellas:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
# cierra y abre la terminal
nvm install --lts
nvm use --lts
```

4. **Instala la CLI de Angular** de forma global:

```bash
npm install -g @angular/cli
```

5. **Extensiones recomendadas para VS Code:** *PHP Intelephense*, *Angular Language Service*, *OpenAPI (Swagger) Editor* (42Crunch), *Spectral* (Stoplight), *Vitest*, *Playwright Test for VSCode* y *Pest*.

### Base de datos: MariaDB de Laragon

El manual usa **MariaDB**, el servidor que trae [Laragon](https://laragon.org/docs/), con el usuario `root` **sin contraseña** (la configuración por defecto de Laragon). Usaremos tres bases de datos, para que ningún test borre tus datos de trabajo:

| Base de datos | La usa | Por qué separada |
| --- | --- | --- |
| `tareas` | La aplicación cuando la usas en local (`php artisan serve`) | Tus datos de desarrollo |
| `tareas_test` | Los tests de Pest (Paso 6) | `RefreshDatabase` la vacía en cada ejecución |
| `tareas_e2e` | Los tests de Playwright (Paso 8) | `migrate:fresh` la borra y la recrea al arrancar |

1. **Elige MariaDB en Laragon.** Laragon puede traer MySQL y MariaDB a la vez. En su ventana: **Menú → MySQL → Version → mariadb-11.8.2-winx64** (o la versión de MariaDB que tengas).
2. **Arranca el servidor** con el botón **Start All**. MariaDB escucha en el puerto `3306`.
3. **Crea las tres bases de datos.** En PowerShell (ajusta la ruta si tu versión es otra):

```powershell
$mariadb = "C:\laragon\bin\mysql\mariadb-11.8.2-winx64\bin\mariadb.exe"
& $mariadb -u root -e "CREATE DATABASE IF NOT EXISTS tareas CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci; CREATE DATABASE IF NOT EXISTS tareas_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci; CREATE DATABASE IF NOT EXISTS tareas_e2e CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
& $mariadb -u root -e "SHOW DATABASES LIKE 'tareas%';"
```

El último comando debe listar `tareas`, `tareas_e2e` y `tareas_test`. También puedes crearlas con **HeidiSQL**, que viene con Laragon (botón **Database**): clic derecho sobre la conexión → *Crear nuevo → Base de datos*, con el cotejamiento `utf8mb4_unicode_ci`.

> `utf8mb4` guarda cualquier carácter, incluidos acentos, la ñ y emojis. Es la codificación que espera Laravel.

### Comprueba que funciona

```bash
git --version
php -v          # debe mostrar 8.3 o superior
composer -V
laravel --version
node -v
npm -v
ng version
```

Y en PowerShell, con Laragon arrancado:

```powershell
& "C:\laragon\bin\mysql\mariadb-11.8.2-winx64\bin\mariadb.exe" -u root -e "SELECT VERSION();"   # debe mostrar 11.x-MariaDB
```

Si algún comando dice «command not found», cierra la terminal y abre otra nueva. Si sigue fallando, repite la instalación de esa pieza.

## Paso 1 · Crear el monorepo, Laravel y Angular

> **¿Partes de la plantilla?** Si has descargado el repositorio plantilla de este manual, el Paso 1 ya está hecho. Lee el apartado 1.4 (arquitectura) y el 1.5 (convenciones de Git), sigue el `README.md` de la plantilla para instalar las dependencias y crear las bases de datos, y continúa en el Paso 2.

**Qué se hace:** crear una carpeta raíz con un repositorio Git que contendrá cuatro partes: el contrato, el backend, el frontend y los tests E2E.

**Por qué un monorepo:** el contrato lo usan tanto el backend como el frontend. Si todo vive en el mismo repositorio, un cambio en el contrato y los cambios de código que provoca van en el mismo *commit* y en la misma revisión. Así nunca quedan desincronizados.

La estructura final será esta:

```text
tareas-app/
├── contract/            # el contrato OpenAPI (fuente de verdad)
│   ├── openapi.yaml
│   └── .spectral.yaml
├── backend/             # Laravel
├── frontend/            # Angular
├── e2e/                 # Playwright
├── package.json         # herramientas comunes (Spectral, Prism, Husky)
└── .gitlab-ci.yml       # integración continua (GitLab CI/CD)
```

### 1.1 Crear la carpeta raíz y Git

```bash
mkdir tareas-app && cd tareas-app
git init
mkdir contract e2e
npm init -y
```

`npm init -y` crea un `package.json` en la raíz. Ahí instalaremos las herramientas que no pertenecen ni al backend ni al frontend.

### 1.2 Crear el backend Laravel

Documentación oficial: [Laravel – Installation](https://laravel.com/docs/installation).

```bash
laravel new backend
```

El instalador hace varias preguntas. Responde así:

| Pregunta | Respuesta | Motivo |
| --- | --- | --- |
| *Do you want to use a starter kit?* | **No** | Los starter kits crean una interfaz con usuarios y login; solo queremos una API |
| *Which frontend stack do you want to build on?* | **Blade** | Su descripción es *«No additional frontend scaffolding»*: no añade ninguna interfaz. Angular no aparece porque va aparte, en `frontend/` |
| *Which testing framework do you prefer?* | **Pest** | Es el framework de tests que usaremos |
| *Do you want to install Laravel Boost…?* | **No** | Es opcional; el manual no lo usa |
| *Which database will your application use?* | **MariaDB** | Es el servidor de Laragon que preparamos en el Paso 0 |
| *…run the default database migrations?* | **No** | Antes hay que decirle a Laravel qué base de datos usar |
| *Would you like to run `npm install` and `npm run build`?* | **No** | Solo prepara la parte visual de Laravel, que no usaremos |

> Versiones anteriores del instalador preguntan directamente *«Which starter kit would you like to install?»*. En ese caso, elige **None**.

**Configura la conexión a MariaDB.** Abre `backend/.env` y deja el bloque de la base de datos así (sin `#` delante de ninguna línea):

```ini
DB_CONNECTION=mariadb
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=tareas
DB_USERNAME=root
DB_PASSWORD=
```

`DB_PASSWORD=` se deja vacío a propósito: el usuario `root` de Laragon no tiene contraseña. Si en algún momento le pones una, escríbela ahí.

Crea las tablas iniciales de Laravel (usuarios, caché, colas) en la base de datos `tareas`:

```bash
cd backend
php artisan migrate
cd ..
```

Después, activa las rutas de API. Este comando crea `routes/api.php` e instala [Sanctum](https://laravel.com/docs/sanctum) (autenticación, que usarás más adelante):

```bash
cd backend
php artisan install:api
cd ..
```

Si prefieres no usar el instalador, la alternativa es `composer create-project laravel/laravel backend` y después instalar Pest siguiendo [su guía para Laravel](https://pestphp.com/docs/installation).

**Comprueba que funciona:**

```bash
cd backend
php artisan test     # debe mostrar los tests de ejemplo en verde
php artisan serve    # abre http://localhost:8000 en el navegador
```

Para el servidor con `Ctrl+C` y vuelve a la raíz con `cd ..`.

### 1.3 Crear el frontend Angular

Documentación oficial: [Angular – Installation](https://angular.dev/installation).

```bash
ng new frontend --style=css --ssr=false --skip-git
```

`--skip-git` evita que Angular cree un segundo repositorio Git dentro del nuestro. En Angular 21 y posteriores, el proyecto ya viene configurado con **Vitest** como ejecutor de tests. Compruébalo:

```bash
cd frontend
npx ng test --watch=false   # debe pasar el test de ejemplo
cd ..
```

Si tu versión de Angular es anterior y usa Karma/Jasmine, sigue la guía oficial [Testing with Vitest](https://angular.dev/guide/testing) para migrar.

### 1.4 Arquitectura de código que vamos a seguir

**Backend: monolito modular.** Cada área de negocio (aquí, *Tasks*) es un módulo con todas sus piezas juntas, en lugar de repartir los ficheros por tipo en carpetas globales.

```text
backend/app/Modules/Tasks/
├── Http/
│   ├── Controllers/   # TaskController, LabelController, TaskLabelController. Muy finos
│   ├── Requests/      # validan la entrada (reflejo de los requestBody del contrato)
│   └── Resources/     # dan forma al JSON (un Resource por cada schema de respuesta)
├── Actions/           # un caso de uso por clase: CreateTask, SyncTaskLabels
├── Domain/            # reglas de negocio puras, sin Laravel: TaskTitle
├── Models/            # modelos Eloquent: Task y Label, unidos por una relación m:n
└── routes.php
```

Las etiquetas viven en el mismo módulo que las tareas porque solo existen para clasificarlas. Si crecieran (colores, permisos, jerarquías), pasarían a un módulo propio.

Por qué así: las reglas de negocio (*Domain*) no dependen de HTTP ni de la base de datos, así que se prueban con tests muy rápidos. Los controladores, al ser finos, se prueban con tests de endpoint que además validan el contrato.

**Frontend: organización por *features*.** Cada funcionalidad tiene su carpeta, dividida en tres capas:

```text
frontend/src/app/
├── api/                # GENERADO desde el contrato (no se edita a mano)
├── core/               # piezas globales: interceptores, layout
├── shared/             # componentes reutilizables
└── features/tasks/
    ├── data-access/    # TasksStore: estado con signals + llamadas a la API
    ├── feature/        # componentes "inteligentes" (páginas)
    └── ui/             # componentes de presentación (solo inputs/outputs)
```

Por qué así: los componentes de presentación no saben nada de la API y son triviales de probar. Toda la comunicación con el backend pasa por el *store*; si el cliente generado cambia, solo hay que tocar esa capa.

### 1.5 Convenciones de Git

**Qué se hace:** fijar dos normas que se siguen en todo el proyecto: los mensajes de commit siguen la especificación **Conventional Commits** y **cada cambio se hace en su propia rama**, que se une a `main` con un **merge sin fast-forward** (`--no-ff`).

**Por qué:** el historial se lee de un vistazo. Cada mensaje dice qué tipo de cambio es y a qué parte afecta, y cada funcionalidad aparece en `main` como un bloque con su propio commit de merge. Además, los mensajes con formato fijo permiten generar el *changelog* y calcular la versión siguiente de forma automática.

#### Conventional Commits

Especificación oficial: [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/#specification) ([versión en español](https://www.conventionalcommits.org/es/v1.0.0/)).

Cada mensaje de commit tiene esta forma:

```text
<tipo>[(ámbito)][!]: <descripción>

[cuerpo opcional]

[notas al pie opcionales]
```

Lo que exige la especificación:

- **El tipo es obligatorio** y va seguido de `:` y un espacio. `feat` se usa para una funcionalidad nueva y `fix` para la corrección de un error. Se admiten otros tipos.
- **El ámbito es opcional**: un sustantivo entre paréntesis que dice qué parte del código cambia, por ejemplo `feat(backend): …`.
- **La descripción** es un resumen corto del cambio, justo después de `: `.
- **El cuerpo** es opcional y empieza tras una línea en blanco. Explica el qué y el porqué, no el cómo.
- **Las notas al pie** son opcionales y van tras otra línea en blanco, con el formato `Token: valor` (por ejemplo `Refs: #12`). Los tokens usan `-` en lugar de espacios, salvo `BREAKING CHANGE`.
- **Un cambio incompatible** se marca con `!` justo antes de los `:` o con una nota al pie `BREAKING CHANGE: <descripción>`. `BREAKING CHANGE` debe ir siempre en mayúsculas.
- **Relación con las versiones** ([SemVer](https://semver.org/lang/es/)): `fix` sube el *patch* (1.0.**1**), `feat` sube el *minor* (1.**1**.0) y un cambio incompatible sube el *major* (**2**.0.0).

Tipos que usamos en este proyecto:

| Tipo | Cuándo se usa | Ejemplo |
| --- | --- | --- |
| `feat` | Funcionalidad nueva (también un endpoint nuevo en el contrato) | `feat(backend): filtra las tareas por etiqueta` |
| `fix` | Corrección de un error | `fix(frontend): desmarca las etiquetas tras crear una tarea` |
| `test` | Solo tests, sin cambiar el código de la aplicación | `test(e2e): comprueba el filtro por etiqueta tras recargar` |
| `refactor` | Cambio de código que no altera el comportamiento | `refactor(frontend): extrae save() en el store de tareas` |
| `docs` | Documentación | `docs: explica las convenciones de Git` |
| `build` | Dependencias y herramientas de construcción | `build(frontend): añade orval para generar el cliente` |
| `ci` | Integración continua y hooks | `ci: añade el job de tests E2E` |
| `chore` | Tareas de mantenimiento que no encajan en lo anterior | `chore: actualiza el .gitignore` |
| `style` | Formato del código (espacios, comas), sin cambiar la lógica | `style(backend): aplica Pint` |
| `perf` | Mejora de rendimiento | `perf(backend): carga las etiquetas con with() para evitar N+1` |

Ámbitos del proyecto: `contract`, `backend`, `frontend`, `e2e`, `ci` y `deps`. Si un cambio afecta a todo el repositorio, se omite el ámbito.

Convenciones propias del equipo: la descripción va **en español, en presente y en minúscula, sin punto final** («añade…», «corrige…»). En TDD, se hace **un commit por cada ciclo en verde**, con el test y el código juntos. El refactor, si es relevante, va en un commit `refactor` aparte.

Ejemplos completos:

```text
feat(contract): define tareas, etiquetas y su relación m:n
```

```text
fix(backend): devuelve las etiquetas ordenadas por nombre

El orden dependía de la inserción en la tabla pivote.

Refs: #14
```

```text
feat(contract)!: exige label_ids al sustituir las etiquetas de una tarea

BREAKING CHANGE: PUT /api/tasks/{taskId}/labels responde 422 si falta label_ids.
```

#### Una rama por cambio y merge sin fast-forward

Cada modificación, sea una funcionalidad, una corrección o un paso del manual, se hace en **su propia rama**, creada desde `main`. El nombre sigue el formato `<tipo>/<descripción-corta>`, en minúsculas y con guiones: `feat/contract-tasks-labels`, `fix/labels-order`, `ci/playwright-job`.

Al terminar, la rama se une a `main` con `git merge --no-ff`. **Sin fast-forward**, Git crea siempre un commit de merge, aunque pudiera limitarse a «mover» `main` hasta el último commit de la rama. Así el historial conserva cada rama como un bloque:

```text
main      ●────────────────●──────────────────●
           \              /  \               /
feat/...    ●────●────●──┘    \             /
                               ●────●──────┘   fix/...
```

Ventajas: se ve qué commits forman cada funcionalidad, y una funcionalidad entera se puede deshacer con un solo `git revert -m 1 <commit-de-merge>`.

**Las ramas se conservan.** Al terminar, la rama no se borra: se mantiene en local y se sube a GitLab. Así `git branch -a` muestra el registro de todos los cambios hechos, y cualquier rama se puede consultar o comparar más adelante (`git log main..feat/contract-tasks-labels`, `git diff main feat/…`). Una rama terminada **no se reutiliza**: cada cambio nuevo, aunque corrija algo de una rama anterior, empieza en una rama nueva creada desde `main`.

**Configura el repositorio una vez**, para que Git aplique la norma aunque se te olvide el `--no-ff`:

```bash
git config merge.ff false    # todo git merge en este repositorio crea commit de merge
git config pull.ff only      # git pull nunca crea merges: solo avanza si no hay conflicto
```

**El ciclo de trabajo de cada cambio:**

```bash
# 1. Partir de main actualizado
git switch main
git pull                                  # cuando ya tengas el repositorio en GitLab

# 2. Crear la rama del cambio
git switch -c feat/contract-tasks-labels

# 3. Trabajar y hacer commits convencionales
git add contract/openapi.yaml
git commit -m "feat(contract): define tareas, etiquetas y su relación m:n"

# 4. Al terminar: volver a main y unir la rama sin fast-forward
git switch main
git merge --no-ff feat/contract-tasks-labels

# 5. Subir main y la rama a GitLab. La rama se conserva: no se borra
git push
git push -u origin feat/contract-tasks-labels
```

El mensaje que Git propone para el merge (`Merge branch 'feat/contract-tasks-labels'`) se deja tal cual: las herramientas de Conventional Commits reconocen los commits de merge y no los validan. Cuando el CI y las revisiones estén montados (Pasos 9 y 10), el paso 4 se hará desde un *merge request* (MR) en GitLab, con el botón **Merge**. Con el método de merge **Merge commit** (apartado 9.5), GitLab crea siempre un commit de merge, igual que `--no-ff`. Antes de pulsar **Merge**, deja **desmarcadas** las casillas **Delete source branch** (la rama se conserva) y **Squash commits** (se perderían los commits de la rama).

> **Atajo:** al hacer `git push` de una rama, GitLab muestra en la terminal un enlace para crear el merge request. También puedes crearlo directamente al subir: `git push -u origin feat/… -o merge_request.create -o merge_request.target=main`.

**Ramas sugeridas para seguir este manual:**

| Paso | Rama | Commit principal |
| --- | --- | --- |
| 2 · Contrato | `feat/contract-tasks-labels` | `feat(contract): define tareas, etiquetas y su relación m:n` |
| 3 · Spectral | `build/contract-lint` | `build(contract): valida el contrato con Spectral` |
| 4 · Prism | `build/contract-mock` | `build(contract): añade el servidor mock con Prism` |
| 5 · orval | `build/frontend-api-client` | `build(frontend): genera tipos, cliente y mocks con orval` |
| 6 · Backend | `feat/backend-tasks-labels` | Un `feat(backend): …` por cada ciclo en verde |
| 7 · Frontend | `feat/frontend-tasks-labels` | Un `feat(frontend): …` por cada ciclo en verde |
| 8 · E2E | `test/e2e-tasks-labels` | `test(e2e): añade los flujos de tareas y etiquetas` |
| 9 · Automatización | `ci/automation` | `ci: añade hooks de Git y GitLab CI/CD` |

### 1.6 Primer commit

El primer commit es la **única excepción** a la norma de ramas: va directamente a `main`, porque todavía no existe ninguna rama de la que partir.

Crea un `.gitignore` en la raíz:

```text
node_modules/
.env
```

Crea también un `.gitattributes` en la raíz con esta línea:

```text
* text=auto eol=lf
```

**Por qué:** Windows termina las líneas con dos caracteres (CRLF) y Linux y macOS con uno (LF). Esta línea hace que todos los ficheros de texto usen LF, en cualquier sistema. Sin ella, `git add` muestra avisos como *«LF will be replaced by CRLF»*, los hooks de Husky (Paso 9) pueden fallar porque `sh` no entiende CRLF, y el CI, que corre en Linux, puede ver diferencias que no existen.

Configura el repositorio (apartado 1.5) y guarda el punto de partida:

```bash
git config merge.ff false
git config pull.ff only
git add --renormalize .     # aplica la regla de .gitattributes a los ficheros ya existentes
git add .
git commit -m "chore: crea la estructura inicial con Laravel y Angular"
```

Crea el proyecto en GitLab con **New project → Create blank project** ([guía oficial](https://docs.gitlab.com/user/project/)). Desmarca **Initialize repository with a README**: el repositorio debe estar vacío, porque ya tienes un primer commit en local. Después súbelo con los comandos que te muestra GitLab en la sección *Push an existing Git repository*:

```bash
git remote add origin https://gitlab.com/<tu-usuario>/tareas-app.git
git push -u origin main
```

> **¿Ya tenías el repositorio en GitHub?** No hace falta empezar de cero: crea el proyecto vacío en GitLab, apunta `origin` a él con `git remote set-url origin https://gitlab.com/<tu-usuario>/tareas-app.git` y sube todo con `git push -u origin --all`. Las ramas conservadas y su historial se suben tal cual. También puedes usar **New project → Import project → GitHub**, que además importa las *issues* y los *pull requests*.

## Paso 2 · Diseñar el contrato OpenAPI

> **Rama de este paso: `feat/contract-tasks-labels`.** Antes de empezar, créala desde `main`: `git switch main` y después `git switch -c feat/contract-tasks-labels`. Trabaja en ella con un commit `feat(contract): define tareas, etiquetas y su relación m:n`. Al terminar, vuelve a `main`, únela con `git merge --no-ff feat/contract-tasks-labels` y sube `main` y la rama (apartado 1.5).

**Qué se hace:** escribir en `contract/openapi.yaml` la descripción completa de la API: endpoints, datos de entrada, datos de salida, errores y ejemplos.

**Por qué:** es el corazón de API First. Todo lo que viene después (validación, mocks, cliente generado, tests) sale de este fichero. Un contrato claro y con buenos ejemplos ahorra horas de discusiones y de errores de integración.

Recursos oficiales:

- [Especificación OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0): la referencia completa.
- [Learn OpenAPI](https://learn.openapis.org/): tutorial oficial para principiantes; muy recomendable leerlo antes de seguir.
- [Swagger Editor](https://editor.swagger.io/): editor online que muestra la documentación mientras escribes.

### 2.1 Conceptos mínimos

| Concepto | Qué es | En nuestro ejemplo |
| --- | --- | --- |
| `info` | Título, versión y descripción de la API | "Tareas API", versión 1.0.0 |
| `servers` | Dónde se sirve la API | `http://localhost:8000` |
| `tags` | Grupos de operaciones; orval genera un servicio Angular por grupo | `Tasks`, `Labels` |
| `paths` | Las URLs disponibles | `/api/tasks`, `/api/tasks/{taskId}/labels`, `/api/labels` |
| Operación | Un método HTTP sobre una URL | `GET /api/tasks`, `PUT /api/tasks/{taskId}/labels` |
| `operationId` | Nombre único de la operación; se usa para generar código | `listTasks`, `createTask`, `syncTaskLabels`, `listLabels`, `createLabel` |
| `parameters` | Datos que van en la URL: en la ruta (`{taskId}`) o en la query (`?label=2`) | `TaskId`, `LabelFilter` |
| `requestBody` | Datos que envía el cliente | `{ "title": "Comprar pan", "label_ids": [1, 2] }` |
| `responses` | Respuestas posibles, por código HTTP | `200`, `201`, `404`, `422` |
| `components/schemas` | Modelos de datos reutilizables | `Task`, `Label`, `LabelSummary`, `ValidationError`… |
| `components/parameters` | Parámetros reutilizables | `TaskId`, `LabelFilter` |
| `components/responses` | Respuestas completas reutilizables (descripción, cuerpo y ejemplo) | `NotFound`, `ValidationError` |
| `example` | Datos de ejemplo realistas | Los usan los mocks y la documentación |
| `$ref` | Referencia a algo definido en otro sitio (apartado 2.5) | `$ref: '#/components/schemas/Task'` |

### 2.2 Modelo de datos: una relación muchos a muchos

La aplicación tiene dos entidades: **tareas** (`Task`) y **etiquetas** (`Label`). Una tarea puede tener varias etiquetas («Comprar pan» → *casa*, *urgente*) y una etiqueta puede estar en muchas tareas (*urgente* → «Comprar pan», «Pagar el alquiler»).

Una relación m:n no se puede guardar en ninguna de las dos tablas: necesita una tercera, la **tabla pivote**, con una fila por cada pareja tarea–etiqueta.

```text
tasks                     label_task (pivote)               labels
────────────────          ────────────────────────          ────────────────
id          PK  ◄──────── task_id   FK → tasks.id
title                     label_id  FK → labels.id ───────► id          PK
completed                 PK (task_id, label_id)            name        UNIQUE
created_at                                                  created_at
updated_at                                                  updated_at
```

| Decisión | Por qué |
| --- | --- |
| La pivote se llama `label_task` | Es la convención de Laravel: los dos modelos en singular, en orden alfabético y unidos por `_`. Así `belongsToMany` la encuentra sin configuración |
| Clave primaria compuesta `(task_id, label_id)` | Impide asignar dos veces la misma etiqueta a la misma tarea |
| `ON DELETE CASCADE` en las dos claves foráneas | Al borrar una tarea se borran sus filas de la pivote, pero no las etiquetas (y al revés) |
| `labels.name` único | No puede haber dos etiquetas «urgente» |

> **Por qué *Label* y no *Tag*:** OpenAPI ya usa la palabra `tags` para agrupar operaciones. Si la entidad se llamara *Tag*, el contrato y el código generado mezclarían dos conceptos distintos con el mismo nombre.

### 2.3 Decisiones de diseño antes de escribir

Antes de escribir YAML, decide y apunta estas convenciones (y respétalas en todos los endpoints):

- **Nombres de rutas en plural y en inglés**: `/api/tasks`, `/api/labels`.
- **Envoltorio `data`** en todas las respuestas correctas: `{ "data": … }`. Es lo que hace Laravel por defecto con los *API Resources*.
- **Errores de validación con el formato de Laravel**: código `422` y cuerpo `{ "message": "…", "errors": { "campo": ["mensaje"] } }`.
- **Fechas en formato ISO 8601** (`2026-12-01T10:00:00Z`).
- **Nombres de campos en `snake_case`** (`created_at`, `label_ids`), como los genera Laravel.

Y para la relación m:n:

- **Las etiquetas viajan dentro de la tarea.** Cada `Task` incluye `labels`: un array con el `id` y el `name` de cada etiqueta (schema `LabelSummary`). El frontend pinta la lista entera con una sola petición.
- **Para asignar etiquetas se envían ids**, nunca objetos completos: `"label_ids": [1, 2]`. Así nadie puede crear ni renombrar etiquetas «de rebote» al guardar una tarea.
- **La tabla pivote no se expone.** No existe `/api/label_task`. La relación se gestiona como un **subrecurso** de la tarea: `PUT /api/tasks/{taskId}/labels` sustituye todas sus etiquetas de una vez. Es `PUT` porque es idempotente: repetir la misma petición deja el mismo resultado.
- **Se filtra por el otro lado de la relación con un parámetro de query**: `GET /api/tasks?label=2`.
- **Todo lo que se repite va a `components` y se usa con `$ref`**: schemas, parámetros y respuestas de error. Se escribe una vez y se cambia en un solo sitio.

### 2.4 Tutorial: escribir el contrato

Crea el fichero `contract/openapi.yaml` con este contenido. Lee los comentarios: señalan cada tipo de `$ref`.

```yaml
openapi: 3.1.0

info:
  title: Tareas API
  version: 1.0.0
  description: API para gestionar tareas y sus etiquetas (relación muchos a muchos).
  contact:
    name: Equipo de desarrollo

servers:
  - url: http://localhost:8000
    description: Desarrollo local

tags:                                    # grupos de operaciones: un servicio Angular por grupo
  - name: Tasks
    description: Gestión de tareas
  - name: Labels
    description: Gestión de etiquetas

paths:
  /api/tasks:
    get:
      operationId: listTasks             # nombre del método que se generará en Angular
      summary: Lista las tareas con sus etiquetas
      description: Devuelve las tareas de la más antigua a la más reciente. Con `label`, solo las que tienen esa etiqueta.
      tags: [Tasks]
      parameters:
        - $ref: '#/components/parameters/LabelFilter'      # $ref a un PARÁMETRO
      responses:
        '200':
          description: Lista de tareas
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskList'      # $ref a un SCHEMA
              example:
                data:
                  - id: 1
                    title: Comprar pan
                    completed: false
                    created_at: '2026-12-01T10:00:00Z'
                    labels:
                      - { id: 1, name: casa }
                      - { id: 2, name: urgente }
                  - id: 2
                    title: Preparar informe
                    completed: true
                    created_at: '2026-12-02T09:30:00Z'
                    labels:
                      - { id: 3, name: trabajo }

    post:
      operationId: createTask
      summary: Crea una tarea
      description: Crea una tarea sin completar y le asigna las etiquetas indicadas.
      tags: [Tasks]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTaskRequest'
            example:
              title: Comprar pan
              label_ids: [1, 2]
      responses:
        '201':
          description: Tarea creada
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskResponse'
              example:
                data:
                  id: 3
                  title: Comprar pan
                  completed: false
                  created_at: '2026-12-03T12:00:00Z'
                  labels:
                    - { id: 1, name: casa }
                    - { id: 2, name: urgente }
        '422':
          $ref: '#/components/responses/ValidationError'   # $ref a una RESPUESTA completa

  /api/tasks/{taskId}/labels:            # subrecurso: las etiquetas DE una tarea
    put:
      operationId: syncTaskLabels
      summary: Sustituye las etiquetas de una tarea
      description: Deja la tarea exactamente con las etiquetas indicadas. Una lista vacía le quita todas.
      tags: [Tasks]
      parameters:
        - $ref: '#/components/parameters/TaskId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SyncTaskLabelsRequest'
            example:
              label_ids: [2, 3]
      responses:
        '200':
          description: Tarea con sus nuevas etiquetas
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskResponse'  # el mismo schema que en createTask
              example:
                data:
                  id: 1
                  title: Comprar pan
                  completed: false
                  created_at: '2026-12-01T10:00:00Z'
                  labels:
                    - { id: 3, name: trabajo }
                    - { id: 2, name: urgente }
        '404':
          $ref: '#/components/responses/NotFound'
        '422':
          $ref: '#/components/responses/ValidationError'

  /api/labels:
    get:
      operationId: listLabels
      summary: Lista las etiquetas
      description: Devuelve las etiquetas ordenadas por nombre, con el número de tareas de cada una.
      tags: [Labels]
      responses:
        '200':
          description: Lista de etiquetas
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LabelList'
              example:
                data:
                  - { id: 1, name: casa, tasks_count: 1 }
                  - { id: 3, name: trabajo, tasks_count: 1 }
                  - { id: 2, name: urgente, tasks_count: 1 }

    post:
      operationId: createLabel
      summary: Crea una etiqueta
      description: Crea una etiqueta. El nombre no puede repetirse.
      tags: [Labels]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateLabelRequest'
            example:
              name: personal
      responses:
        '201':
          description: Etiqueta creada
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LabelResponse'
              example:
                data: { id: 4, name: personal, tasks_count: 0 }
        '422':
          $ref: '#/components/responses/ValidationError'

components:
  parameters:
    TaskId:
      name: taskId
      in: path
      required: true                     # los parámetros de ruta siempre son obligatorios
      description: Identificador de la tarea
      schema:
        type: integer
        minimum: 1
    LabelFilter:
      name: label
      in: query
      required: false
      description: Devuelve solo las tareas que tienen esta etiqueta
      schema:
        type: integer
        minimum: 1

  responses:
    ValidationError:
      description: Datos no válidos
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ValidationError'   # un $ref dentro de otro componente
          example:
            message: The selected label_ids.0 is invalid.
            errors:
              label_ids.0: ['The selected label_ids.0 is invalid.']
    NotFound:
      description: El recurso no existe
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorMessage'
          example:
            message: 'No query results for model [App\Modules\Tasks\Models\Task] 999'

  schemas:
    Task:
      type: object
      required: [id, title, completed, created_at, labels]  # campos obligatorios en la respuesta
      additionalProperties: false                           # no se permiten campos no documentados
      properties:
        id:
          type: integer
        title:
          type: string
          maxLength: 255
        completed:
          type: boolean
        created_at:
          type: string
          format: date-time
        labels:
          type: array
          description: Etiquetas de la tarea, ordenadas por nombre
          items:
            $ref: '#/components/schemas/LabelSummary'       # la relación m:n vista desde la tarea

    LabelSummary:
      type: object
      description: Etiqueta resumida, tal como aparece dentro de una tarea
      required: [id, name]
      additionalProperties: false
      properties:
        id:
          type: integer
        name:
          type: string
          maxLength: 50

    Label:
      type: object
      required: [id, name, tasks_count]
      additionalProperties: false
      properties:
        id:
          type: integer
        name:
          type: string
          maxLength: 50
        tasks_count:
          type: integer
          minimum: 0
          description: Número de tareas que tienen esta etiqueta (la relación vista desde la etiqueta)

    TaskList:
      type: object
      required: [data]
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/Task'

    TaskResponse:
      type: object
      required: [data]
      properties:
        data:
          $ref: '#/components/schemas/Task'

    LabelList:
      type: object
      required: [data]
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/Label'

    LabelResponse:
      type: object
      required: [data]
      properties:
        data:
          $ref: '#/components/schemas/Label'

    LabelIds:
      type: array
      description: Ids de etiquetas existentes, sin repetir
      uniqueItems: true
      items:
        type: integer
        minimum: 1

    CreateTaskRequest:
      type: object
      required: [title]
      properties:
        title:
          type: string
          minLength: 1
          maxLength: 255
        label_ids:
          $ref: '#/components/schemas/LabelIds'             # opcional al crear

    SyncTaskLabelsRequest:
      type: object
      required: [label_ids]
      properties:
        label_ids:
          $ref: '#/components/schemas/LabelIds'             # obligatorio al sustituir

    CreateLabelRequest:
      type: object
      required: [name]
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 50

    ValidationError:
      type: object
      required: [message, errors]
      properties:
        message:
          type: string
        errors:
          type: object
          additionalProperties:
            type: array
            items:
              type: string

    ErrorMessage:
      type: object
      required: [message]
      # Sin additionalProperties: false a propósito: en modo debug, Laravel
      # añade a los errores los campos exception, file, line y trace.
      properties:
        message:
          type: string
```

### 2.5 Cómo funcionan los `$ref`

`$ref` sustituye un trozo del contrato por otro que está definido en otro sitio. Su valor es una dirección: lo que va antes de `#` es el fichero (vacío significa «este mismo fichero») y lo que va después es la ruta dentro del YAML, con cada nivel separado por `/`. Así, `'#/components/schemas/Task'` significa «en este fichero, dentro de `components`, dentro de `schemas`, la clave `Task`».

| Qué se referencia | Dónde se define | Dónde se usa | En nuestro contrato |
| --- | --- | --- | --- |
| Un schema | `components/schemas/…` | Bajo `schema:`, en `items:` o en una propiedad | `Task`, `LabelSummary` dentro de `Task`, `LabelIds` en dos peticiones |
| Un parámetro | `components/parameters/…` | Como elemento de la lista `parameters:` | `TaskId`, `LabelFilter` |
| Una respuesta completa | `components/responses/…` | Como valor de un código en `responses:` | `404` (`NotFound`) y los tres `422` (`ValidationError`) |
| Otro fichero | Un `.yaml` aparte | `$ref: './schemas/Task.yaml'` | Opcional, apartado 2.7 |

Reglas que conviene saber:

- **Las referencias se encadenan.** `TaskList` → `Task` → `LabelSummary`. Las herramientas siguen toda la cadena.
- **Un `$ref` roto rompe todo lo que depende de él.** Las mayúsculas cuentan: `#/components/schemas/task` no existe. Spectral lo detecta en el Paso 3 con la regla `invalid-ref`.
- **Qué se puede poner junto a un `$ref` depende de lo que se referencia.** En parámetros y respuestas, solo `summary` y `description`; cualquier otra clave se ignora. En schemas, OpenAPI 3.1 sí admite otras claves al lado (por ejemplo, `description` o `maxItems`) y las combina con el schema referenciado, pero no todas las herramientas lo interpretan igual. Si necesitas un schema parecido con un campo más, es más seguro crear otro schema.
- **Cada schema referenciado se convierte en un tipo con nombre** en el código generado (`Task`, `LabelSummary`, `LabelIds`). Un schema escrito en línea genera un tipo anónimo con un nombre poco claro. Por eso el Paso 3 añade una regla que obliga a usar `$ref` en todas las peticiones y respuestas.
- **El ejemplo de una respuesta referenciada se comparte.** Los tres `422` muestran el mismo ejemplo. Si una operación necesita un ejemplo propio, escribe su respuesta en línea y referencia solo el schema.

### 2.6 Por qué cada detalle importa

- **`required` y `additionalProperties: false`** hacen que el contrato sea estricto. Si el backend olvida un campo (por ejemplo, `labels`) o añade uno no documentado, el test del backend fallará (Paso 6).
- **`ErrorMessage` es la excepción**: no lleva `additionalProperties: false` porque en desarrollo Laravel añade información de depuración a los errores. Solo exigimos `message`.
- **`uniqueItems: true` en `LabelIds`** equivale a la regla `distinct` de Laravel: no se puede enviar la misma etiqueta dos veces.
- **Los `example`** no son decoración: Prism (Paso 4) los devuelve como respuesta y orval (Paso 5) los usa en los mocks. Con buenos ejemplos, el frontend se puede desarrollar con datos que parecen reales.
- **Documentar el `404` y el `422`** obliga a pensar en los errores desde el principio, y permite al frontend probar cómo los muestra.

### Comprueba que funciona

Copia el contenido en [editor.swagger.io](https://editor.swagger.io/). A la derecha deben aparecer cinco operaciones en dos grupos (*Tasks* y *Labels*), sin errores en rojo. Abre la sección *Schemas* del final: `Task` muestra `labels` ya desplegado con los campos de `LabelSummary`.

Ahora rompe un `$ref` a propósito: cambia `LabelSummary` por `LabelSumary` en el schema `Task`. El editor mostrará un error de tipo *Could not resolve reference*. Deshaz el cambio. En el Paso 3 automatizaremos esta comprobación.

### 2.7 (Opcional) Dividir el contrato en varios ficheros

Cuando el contrato crece, un único fichero se vuelve difícil de leer. Los `$ref` también pueden apuntar a **otros ficheros**:

```text
contract/
├── openapi.yaml                  # raíz: info, servers, tags y paths que apuntan a ficheros
├── paths/
│   ├── tasks.yaml
│   ├── task-labels.yaml
│   └── labels.yaml
└── components/
    └── schemas/
        ├── Task.yaml
        ├── LabelSummary.yaml
        └── …
```

```yaml
# contract/openapi.yaml
paths:
  /api/tasks:
    $ref: './paths/tasks.yaml'
  /api/tasks/{taskId}/labels:
    $ref: './paths/task-labels.yaml'
  /api/labels:
    $ref: './paths/labels.yaml'
```

```yaml
# contract/components/schemas/Task.yaml
type: object
required: [id, title, completed, created_at, labels]
additionalProperties: false
properties:
  # … id, title, completed, created_at …
  labels:
    type: array
    items:
      $ref: './LabelSummary.yaml'     # la ruta es relativa a ESTE fichero
```

Algunas herramientas funcionan mejor con un único fichero. Para eso se **empaqueta** el contrato con [Redocly CLI](https://redocly.com/docs/cli/commands/bundle), y se apuntan Prism, orval y los tests al fichero resultante:

```bash
npx @redocly/cli bundle contract/openapi.yaml -o contract/dist/openapi.yaml
```

Para aprender, un único fichero con `$ref` internos es más sencillo. Es lo que usa el resto del manual.

Guarda el contrato en Git siguiendo el ciclo del apartado 1.5. Si no creaste la rama al empezar el paso, créala ahora: los cambios sin commit se llevan a la rama nueva.

```bash
git switch -c feat/contract-tasks-labels
git add contract/openapi.yaml
git commit -m "feat(contract): define tareas, etiquetas y su relación m:n"
git switch main
git merge --no-ff feat/contract-tasks-labels
git push
git push -u origin feat/contract-tasks-labels   # la rama se conserva, también en GitLab
```

## Paso 3 · Validar el contrato con Spectral

> **Rama de este paso: `build/contract-lint`.** Antes de empezar, créala desde `main`: `git switch main` y después `git switch -c build/contract-lint`. Trabaja en ella con un commit `build(contract): valida el contrato con Spectral`. Al terminar, vuelve a `main`, únela con `git merge --no-ff build/contract-lint` y sube `main` y la rama (apartado 1.5).

**Qué se hace:** pasar un *linter* por el contrato, es decir, un programa que lo revisa automáticamente buscando errores y malas prácticas.

**Por qué:** un contrato con errores genera mocks, tipos y validaciones incorrectos. Spectral detecta cosas como un `$ref` que apunta a un esquema que no existe, una operación sin `operationId` o una respuesta sin descripción. También permite añadir **reglas propias del equipo** (por ejemplo, «las rutas siempre en plural»), de modo que todos los endpoints sigan el mismo estilo.

Web oficial: [Spectral (Stoplight)](https://docs.stoplight.io/docs/spectral/674b27b261c3c-overview) · Código: [github.com/stoplightio/spectral](https://github.com/stoplightio/spectral).

### Tutorial

1. **Instala Spectral** en el `package.json` de la raíz (no de forma global: así todo el equipo usa la misma versión):

```bash
npm install --save-dev @stoplight/spectral-cli
```

2. **Crea la configuración** `contract/.spectral.yaml`. La línea `extends` activa el conjunto de reglas oficial para OpenAPI; debajo puedes añadir reglas propias:

```yaml
extends: ["spectral:oas"]

rules:
  # Regla propia: toda operación debe tener operationId (lo necesita orval)
  operation-operationId: error

  # Regla propia: toda respuesta JSON debe incluir un ejemplo
  respuesta-con-ejemplo:
    description: Las respuestas JSON deben incluir un example.
    severity: warn
    given: "$.paths[*][*].responses[*].content.application/json"
    then:
      field: example
      function: truthy

  # Regla propia: peticiones y respuestas usan $ref a components/schemas,
  # nunca un schema escrito en línea (así cada tipo generado tiene nombre)
  schema-con-ref:
    description: Los schemas de peticiones y respuestas deben ser un $ref.
    severity: error
    resolved: false        # revisa el YAML tal como está escrito, antes de resolver los $ref
    given:
      - "$.paths[*][*].requestBody.content[*].schema"
      - "$.paths[*][*].responses[*].content[*].schema"
    then:
      field: $ref
      function: truthy
```

3. **Añade un script** en el `package.json` de la raíz, dentro de `"scripts"`:

```json
"contract:lint": "spectral lint contract/openapi.yaml --ruleset contract/.spectral.yaml"
```

4. **Ejecútalo:**

```bash
npm run contract:lint
```

### Cómo leer el resultado

Si todo está bien verás `No results with a severity of 'error' found!`. Si hay problemas, Spectral muestra una línea por cada uno:

```text
 23:11  error    oas3-valid-media-example  "id" property type must be integer   paths./api/tasks.get...
```

Se lee así: **línea 23, columna 11** del fichero; gravedad **error**; nombre de la regla; explicación; y ruta dentro del YAML. Los `error` hay que corregirlos siempre. Los `warn` son recomendaciones.

### Comprueba que funciona

Provoca un error a propósito: cambia en el ejemplo de `GET /api/tasks` el valor `id: 1` por `id: "uno"` y vuelve a ejecutar `npm run contract:lint`. Spectral debe quejarse de que el ejemplo no cumple el esquema. Deshaz el cambio y comprueba que vuelve a pasar.

Prueba también las dos comprobaciones de `$ref`:

1. Cambia `'#/components/schemas/LabelSummary'` por `'#/components/schemas/LabelSumary'`. Spectral muestra un error `invalid-ref`: la referencia no apunta a nada.
2. En `createLabel`, sustituye el `$ref` de la petición por el schema escrito en línea (`type: object`, `properties: …`). Spectral muestra un error `schema-con-ref`: la regla propia exige que sea un `$ref`.

Deshaz los dos cambios.

> Para ver los errores mientras escribes, instala en VS Code la extensión **Spectral** de Stoplight: subraya en rojo los problemas directamente en el YAML.

## Paso 4 · Servidor mock con Prism

> **Rama de este paso: `build/contract-mock`.** Antes de empezar, créala desde `main`: `git switch main` y después `git switch -c build/contract-mock`. Trabaja en ella con un commit `build(contract): añade el servidor mock con Prism`. Al terminar, vuelve a `main`, únela con `git merge --no-ff build/contract-mock` y sube `main` y la rama (apartado 1.5).

**Qué se hace:** arrancar un servidor HTTP falso que responde exactamente como dice el contrato, sin haber escrito ni una línea de backend.

**Por qué:** es lo que permite que el frontend empiece a trabajar el mismo día en que se aprueba el contrato. Además, Prism **valida las peticiones**: si el frontend envía un cuerpo incorrecto (por ejemplo, sin `title`), Prism responde con un error. Así detectas fallos de integración antes de que exista el backend real.

Web oficial: [Prism (Stoplight)](https://docs.stoplight.io/docs/prism/674b27b261c3c-prism-overview) · Código: [github.com/stoplightio/prism](https://github.com/stoplightio/prism).

### Tutorial

1. **Instala Prism** en la raíz:

```bash
npm install --save-dev @stoplight/prism-cli
```

2. **Añade un script** en el `package.json` de la raíz:

```json
"contract:mock": "prism mock contract/openapi.yaml --port 4010"
```

3. **Arráncalo:**

```bash
npm run contract:mock
```

Verás la lista de rutas que sirve, por ejemplo `GET http://127.0.0.1:4010/api/tasks`.

4. **Pruébalo** desde otra terminal:

```bash
# Devuelve el example del contrato: dos tareas con sus etiquetas
curl http://localhost:4010/api/tasks

# Parámetro de query LabelFilter: Prism lo valida, pero NO filtra (ver abajo)
curl "http://localhost:4010/api/tasks?label=2"

# Parámetro no válido (no es un entero): Prism lo rechaza con 422
curl "http://localhost:4010/api/tasks?label=abc"

# Etiquetas con su número de tareas
curl http://localhost:4010/api/labels

# Crear una tarea con etiquetas: devuelve 201 con el example de creación
curl -X POST http://localhost:4010/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Comprar pan","label_ids":[1,2]}'

# Petición inválida (sin title): Prism la rechaza con un error 422
curl -X POST http://localhost:4010/api/tasks \
  -H "Content-Type: application/json" \
  -d '{}'

# label_ids con textos en lugar de números: también la rechaza
curl -X POST http://localhost:4010/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Comprar pan","label_ids":["casa"]}'

# Sustituir las etiquetas de la tarea 1
curl -X PUT http://localhost:4010/api/tasks/1/labels \
  -H "Content-Type: application/json" \
  -d '{"label_ids":[2,3]}'

# Forzar la respuesta 404 (la definida con $ref en components/responses/NotFound)
curl -X PUT http://localhost:4010/api/tasks/999/labels \
  -H "Content-Type: application/json" \
  -H "Prefer: code=404" \
  -d '{"label_ids":[]}'
```

### Qué hace Prism y qué no

Prism no tiene datos ni lógica de negocio. Con cada petición hace dos cosas:

1. **La valida contra el contrato**: URL, método, parámetros y cuerpo. Si algo no cumple el contrato, responde con un error (por ejemplo, `?label=abc` da `422` porque `LabelFilter` exige un entero).
2. **Si es válida, devuelve el `example` del contrato**: siempre el mismo, sean cuales sean los parámetros.

Por eso `GET /api/tasks?label=2` devuelve **todas** las tareas del ejemplo, igual que `GET /api/tasks`, y un `POST` no guarda nada: la siguiente consulta devuelve la misma lista. No es un fallo. Filtrar y guardar es trabajo del backend real, que se implementa y se prueba en el Paso 6 (el filtro, en el ciclo 3, con `whereHas`). En el Paso 7, los tests del frontend simulan el filtrado con MSW.

### Opciones útiles

| Opción | Qué hace | Cuándo usarla |
| --- | --- | --- |
| (por defecto) | Devuelve los `example` del contrato | Datos estables y predecibles |
| `--dynamic` (o `-d`) | Inventa datos aleatorios que cumplen el esquema | Ver cómo se comporta la interfaz con datos variados |
| Cabecera `Prefer: code=422` | Devuelve la respuesta de ese código | Probar a mano cómo se muestran los errores |
| `--errors` | Convierte en error cualquier desajuste con el contrato | Ser estricto durante el desarrollo |

### Conectar Angular con Prism

Para que Angular llame a Prism durante el desarrollo usaremos un **proxy**: Angular reenvía todas las peticiones que empiezan por `/api` a otro servidor. Así el código del frontend siempre usa rutas relativas (`/api/tasks`) y no hay problemas de CORS. Documentación: [Angular – Proxying to a backend server](https://angular.dev/tools/cli/serve#proxying-to-a-backend-server).

1. Crea `frontend/proxy.mock.json` (apunta a Prism):

```json
{
  "/api": { "target": "http://localhost:4010", "secure": false }
}
```

2. Crea `frontend/proxy.conf.json` (apunta al backend Laravel real):

```json
{
  "/api": { "target": "http://localhost:8000", "secure": false }
}
```

3. En `frontend/angular.json`, dentro de `projects > frontend > architect > serve > options` (crea `options` si no existe), añade el proxy por defecto:

```json
"proxyConfig": "proxy.conf.json"
```

4. En `frontend/package.json`, añade un script para trabajar contra el mock:

```json
"start:mock": "ng serve --proxy-config proxy.mock.json"
```

A partir de ahora:

- `npm run contract:mock` (en la raíz) + `npm run start:mock` (en `frontend/`) → Angular contra el **mock**.
- `php artisan serve` (en `backend/`) + `npm start` (en `frontend/`) → Angular contra el **backend real**.

### Comprueba que funciona

Con Prism arrancado, el `curl` a `/api/tasks` devuelve las dos tareas del ejemplo con sus etiquetas, y el `POST` sin `title` devuelve un error. En la terminal de Prism verás cada petición marcada como válida o inválida.

## Paso 5 · Generar tipos, cliente Angular y mocks con orval

> **Rama de este paso: `build/frontend-api-client`.** Antes de empezar, créala desde `main`: `git switch main` y después `git switch -c build/frontend-api-client`. Trabaja en ella con un commit `build(frontend): genera tipos, cliente y mocks con orval`. Al terminar, vuelve a `main`, únela con `git merge --no-ff build/frontend-api-client` y sube `main` y la rama (apartado 1.5).

**Qué se hace:** a partir del contrato, generar automáticamente tres cosas para Angular:

1. **Tipos TypeScript** (`Task`, `Label`, `LabelSummary`, `CreateTaskRequest`…): uno por cada schema de `components/schemas`.
2. **Servicios Angular** listos para usar, uno por cada `tag` del contrato: `TasksService` (`listTasks()`, `createTask()`, `syncTaskLabels()`) y `LabelsService` (`listLabels()`, `createLabel()`), basados en `HttpClient`.
3. **Handlers de MSW** con respuestas falsas válidas, para los tests del frontend (Paso 7).

**Por qué:** escribir a mano las interfaces y las llamadas HTTP es repetitivo y propenso a errores. Si se generan del contrato, **cuando el contrato cambia, el código que ya no encaja deja de compilar**. El error aparece en tu editor, no en producción.

Web oficial: [orval.dev](https://orval.dev/) · Guía para Angular: [orval – Angular](https://orval.dev/guides/angular) · Mocks: [orval – MSW](https://orval.dev/guides/msw).

### Tutorial

1. **Instala las dependencias** en `frontend/`:

```bash
cd frontend
npm install --save-dev orval msw @faker-js/faker
```

`msw` y `@faker-js/faker` los necesitan los mocks generados: MSW intercepta las peticiones y Faker inventa datos cuando el contrato no tiene ejemplo.

2. **Crea la configuración** `frontend/orval.config.ts`:

```ts
import { defineConfig } from 'orval';

export default defineConfig({
  tareas: {
    input: {
      target: '../contract/openapi.yaml', // el contrato es la fuente de verdad
    },
    output: {
      mode: 'tags-split',                 // una carpeta por tag del contrato (Tasks, Labels)
      target: 'src/app/api/endpoints',    // servicios Angular y mocks
      schemas: 'src/app/api/model',       // tipos TypeScript
      client: 'angular',                  // genera servicios con HttpClient
      mock: {
        generators: [                     // una entrada por tipo de mock
          {
            type: 'msw',                  // genera handlers de MSW
            useExamples: true,            // usa los example del contrato
          },
        ],
      },
      clean: true,                        // borra lo generado antes de regenerar
    },
  },
});
```

> **orval 8 o superior.** Los mocks se configuran como una lista en `mock.generators`. En versiones anteriores se escribía `mock: { type: 'msw', useExamples: true }`; con orval 8 ese formato falla con el error *«mock.generators must be an array of generator entries»*. Comprueba tu versión con `npx orval --version`.

3. **Añade un script** en `frontend/package.json`:

```json
"api:generate": "orval --config ./orval.config.ts"
```

4. **Genera el código:**

```bash
npm run api:generate
```

5. **Revisa lo que se ha creado.** Con orval 8 obtendrás esta estructura (en otras versiones los nombres pueden variar ligeramente; ábrelos y compruébalos):

```text
src/app/api/
├── model/                           # un fichero por cada componente del contrato
│   │   # components/schemas
│   ├── task.ts                      # export interface Task { …; labels: LabelSummary[] }
│   ├── labelSummary.ts              # el $ref anidado dentro de Task
│   ├── label.ts
│   ├── labelIds.ts                  # export type LabelIds = number[]
│   ├── taskList.ts
│   ├── taskResponse.ts              # { data: Task }
│   ├── labelList.ts
│   ├── labelResponse.ts             # { data: Label }
│   ├── createTaskRequest.ts         # { title: string; label_ids?: LabelIds }
│   ├── syncTaskLabelsRequest.ts
│   ├── createLabelRequest.ts
│   ├── validationError.ts
│   ├── validationErrorErrors.ts     # el objeto errors de ValidationError: { [campo]: string[] }
│   ├── errorMessage.ts              # { message: string }
│   │   # components/parameters
│   ├── labelFilterParameter.ts      # export type LabelFilterParameter = number
│   ├── listTasksParams.ts           # { label?: LabelFilterParameter }: los parámetros de query de listTasks
│   │   # components/responses
│   ├── validationErrorResponse.ts   # alias de ValidationError
│   ├── notFoundResponse.ts          # alias de ErrorMessage
│   └── index.ts                     # reexporta todos los tipos
└── endpoints/
    ├── index.ts                     # reexporta los servicios
    ├── tasks/
    │   ├── tasks.service.ts     # TasksService: listTasks(), createTask(), syncTaskLabels()
    │   └── tasks.msw.ts         # getTasksMock(): handlers MSW para los tests
    └── labels/
        ├── labels.service.ts    # LabelsService: listLabels(), createLabel()
        └── labels.msw.ts        # getLabelsMock()
```

Fíjate en que `task.ts` importa `LabelSummary`: cada `$ref` del contrato se convierte en un `import` de TypeScript.

6. **Activa `HttpClient`** en la aplicación, porque los servicios generados lo usan. En `frontend/src/app/app.config.ts`, añade `provideHttpClient()` a la lista de `providers`:

```ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(),
  ],
};
```

(Si tu `app.config.ts` ya tiene otros *providers*, consérvalos y añade solo `provideHttpClient()`.)

### Reglas de uso

- **Nunca edites a mano** lo que hay en `src/app/api/`: se sobrescribe en cada generación. Si algo no te gusta, cambia el contrato o la configuración de orval.
- **Regenera siempre que cambie el contrato** (`npm run api:generate`) y sube el resultado a Git junto con el cambio del contrato. En el Paso 9, la integración continua comprobará que no se te ha olvidado.
- **Los componentes no usan el servicio generado directamente**: lo usa el *store* de `data-access` (Paso 7). Así, si el código generado cambia de forma, el impacto se limita a un sitio.

### Comprueba que funciona

Abre `src/app/api/model/task.ts`: debe contener los cinco campos de `Task`, y `labels` debe ser de tipo `LabelSummary[]`. Después, cambia en el contrato el nombre del campo `title` por `name`, regenera y ejecuta `npx ng build`. Cuando ya tengas el código del Paso 7, el compilador mostrará errores en cada sitio que usaba `title`. Esa es la protección que buscamos. Deshaz el cambio y regenera.

## Paso 6 · TDD en el backend con Pest

> **Rama de este paso: `feat/backend-tasks-labels`.** Antes de empezar, créala desde `main`: `git switch main` y después `git switch -c feat/backend-tasks-labels`. Trabaja en ella con un commit `feat(backend): …` por cada ciclo en verde. Al terminar, vuelve a `main`, únela con `git merge --no-ff feat/backend-tasks-labels` y sube `main` y la rama (apartado 1.5).

**Qué se hace:** implementar en Laravel las cinco operaciones del contrato siguiendo el ciclo **rojo → verde → refactor**. Se empieza por la relación m:n en la base de datos y después se construyen los endpoints. Cada test de endpoint comprueba el comportamiento y, además, que la respuesta cumple el contrato.

**Por qué:** los tests escritos primero definen qué debe hacer el código antes de escribirlo. La validación contra el contrato garantiza que el backend devuelve exactamente lo que el frontend espera: si alguien renombra un campo o se olvida de incluir las etiquetas, el test falla aunque la lógica sea correcta.

Webs oficiales: [Pest](https://pestphp.com/docs/installation) · [Laravel Testing](https://laravel.com/docs/testing) · [Laravel HTTP Tests](https://laravel.com/docs/http-tests) · [Eloquent – Many To Many](https://laravel.com/docs/eloquent-relationships#many-to-many) · [openapi-httpfoundation-testing](https://github.com/osteel/openapi-httpfoundation-testing).

Todos los comandos de este paso se ejecutan dentro de `backend/`.

### 6.1 Preparar Pest y el validador del contrato

1. **Instala el validador** y el lector de YAML:

```bash
cd backend
composer require --dev osteel/openapi-httpfoundation-testing symfony/yaml
```

2. **Apunta los tests a su propia base de datos.** Abre `backend/phpunit.xml`, busca las líneas `DB_CONNECTION` y `DB_DATABASE` (vienen con `sqlite` y `:memory:`) y déjalas así, sin comentar:

```xml
<env name="DB_CONNECTION" value="mariadb"/>
<env name="DB_DATABASE" value="tareas_test"/>
```

Los tests usarán `tareas_test` en MariaDB, el mismo motor que la aplicación. Así las claves foráneas, el `ON DELETE CASCADE` y los índices únicos se comportan en los tests igual que en la realidad. El resto de datos de conexión (`127.0.0.1`, `root`, sin contraseña) los toma de `.env`.

**Importante:** `RefreshDatabase` vacía esta base de datos en cada ejecución. Nunca pongas aquí `tareas`, o los tests borrarán tus datos de desarrollo.

3. **Configura Pest.** Abre `backend/tests/Pest.php`. Activa `RefreshDatabase` (deja la base de datos limpia antes de cada test) y añade al final un *helper* y una *expectation* propia para validar contra el contrato:

```php
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;
use Osteel\OpenApi\Testing\ValidatorBuilder;

pest()->extend(Tests\TestCase::class)
    ->use(RefreshDatabase::class)
    ->in('Feature');

// Carga el contrato una sola vez y lo reutiliza en todos los tests
function contrato()
{
    static $validator = null;

    return $validator ??= ValidatorBuilder::fromYamlFile(
        base_path('../contract/openapi.yaml')
    )->getValidator();
}

// Uso: expect($response)->toMatchContract('/api/tasks', 'get');
// Con parámetros de ruta se usa la ruta del contrato: '/api/tasks/{taskId}/labels'
expect()->extend('toMatchContract', function (string $path, string $method) {
    // validate() lanza una excepción con el detalle si la respuesta no cumple el contrato
    /** @var \Illuminate\Testing\TestResponse $response */
    $response = $this->value; // la respuesta del test: indica su tipo al editor

    expect(contrato()->validate($response->baseResponse, $path, $method))->toBeTrue();

    return $this;
});
```

El validador sigue todos los `$ref` del contrato: cuando comprueba una tarea, comprueba también cada etiqueta contra `LabelSummary`.

4. **Prohíbe la carga perezosa de relaciones** (*lazy loading*). En `app/Providers/AppServiceProvider.php`:

```php
use Illuminate\Database\Eloquent\Model;

public function boot(): void
{
    // Fuera de producción, leer una relación que no se ha cargado lanza una excepción.
    // Así los tests detectan el problema N+1.
    Model::preventLazyLoading(! $this->app->environment('production'));
}
```

El `use` va arriba, junto al que ya trae el fichero (`use Illuminate\Support\ServiceProvider;`), y la línea `Model::…` sustituye al comentario `//` que hay dentro de `boot()`. Se usa `environment('production')` y no `isProduction()`: hacen lo mismo, pero `$this->app` está declarado como la interfaz `Application`, que no incluye `isProduction()`, y el editor lo marcaría como un método que no existe.

Por qué: al listar 50 tareas con sus etiquetas, si no se cargan las etiquetas de antemano, Laravel hace 1 consulta para las tareas y otras 50, una por tarea, para las etiquetas. Es el **problema N+1**, el error de rendimiento más común con relaciones. Con esta línea, un test que lo provoque falla.

5. **Borra los tests de ejemplo** (`tests/Feature/ExampleTest.php` y `tests/Unit/ExampleTest.php`) para empezar limpio.

### 6.2 Ciclo 1 · La relación m:n en la base de datos

Antes de ningún endpoint, probamos que el modelo de datos del Paso 2.2 funciona: tareas, etiquetas y la tabla pivote que las une.

**🔴 Rojo.** Crea `tests/Feature/Tasks/TaskLabelRelationTest.php`:

```php
<?php

use App\Modules\Tasks\Models\Label;
use App\Modules\Tasks\Models\Task;
use Illuminate\Database\QueryException;

it('una tarea puede tener varias etiquetas', function () {
    $task = Task::factory()->create();

    $task->labels()->attach(Label::factory()->count(2)->create());

    expect($task->labels)->toHaveCount(2);
});

it('una etiqueta puede estar en varias tareas', function () {
    $label = Label::factory()->create();

    $label->tasks()->attach(Task::factory()->count(3)->create());

    expect($label->tasks)->toHaveCount(3);
});

it('no permite asignar dos veces la misma etiqueta a una tarea', function () {
    $task = Task::factory()->create();
    $label = Label::factory()->create();
    $task->labels()->attach($label);

    expect(fn () => $task->labels()->attach($label))->toThrow(QueryException::class);
});

it('al borrar una tarea se borran sus filas de la pivote, pero no las etiquetas', function () {
    $task = Task::factory()->create();
    $label = Label::factory()->create();
    $task->labels()->attach($label);

    $task->delete();

    $this->assertDatabaseCount('label_task', 0);
    $this->assertDatabaseHas('labels', ['id' => $label->id]);
});
```

Ejecuta `php artisan test`. Falla porque las clases `Task` y `Label` no existen. **Eso es lo esperado**: el test describe algo que todavía no hemos construido.

**🟢 Verde.** Escribe el código mínimo para que pase.

1. **Migraciones.** Crea las tres, en este orden:

```bash
php artisan make:migration create_tasks_table
php artisan make:migration create_labels_table
php artisan make:migration create_label_task_table
```

Las migraciones se ejecutan por el orden de la fecha del nombre del fichero. La de `label_task` debe ir la última, porque sus claves foráneas apuntan a las otras dos tablas. MariaDB no permite crear una clave foránea hacia una tabla que aún no existe: si el orden está mal, la migración falla con `errno: 150 "Foreign key constraint is incorrectly formed"`. Si dos ficheros tienen la misma fecha, cambia a mano la del pivote para que sea posterior.

Deja el método `up()` de cada una así:

```php
// create_tasks_table
Schema::create('tasks', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->boolean('completed')->default(false);
    $table->timestamps();
});
```

```php
// create_labels_table
Schema::create('labels', function (Blueprint $table) {
    $table->id();
    $table->string('name', 50)->unique();
    $table->timestamps();
});
```

```php
// create_label_task_table: la tabla pivote
Schema::create('label_task', function (Blueprint $table) {
    $table->foreignId('task_id')->constrained()->cascadeOnDelete();
    $table->foreignId('label_id')->constrained()->cascadeOnDelete();
    $table->primary(['task_id', 'label_id']); // una pareja tarea–etiqueta solo una vez
});
```

`foreignId('task_id')->constrained()` deduce que la columna apunta a `tasks.id`; `cascadeOnDelete()` crea el `ON DELETE CASCADE`.

2. **Modelo** `app/Modules/Tasks/Models/Task.php` (crea las carpetas a mano):

```php
<?php

namespace App\Modules\Tasks\Models;

use Database\Factories\TaskFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Task extends Model
{
    use HasFactory;

    protected $fillable = ['title', 'completed'];

    // Valor por defecto también en memoria, no solo en la base de datos
    protected $attributes = ['completed' => false];

    protected function casts(): array
    {
        return ['completed' => 'boolean'];
    }

    // Relación m:n. Laravel deduce la pivote (label_task) y sus columnas (task_id, label_id)
    public function labels(): BelongsToMany
    {
        return $this->belongsToMany(Label::class)->orderBy('name');
    }

    // Necesario porque el modelo no está en app/Models
    protected static function newFactory(): TaskFactory
    {
        return TaskFactory::new();
    }
}
```

3. **Modelo** `app/Modules/Tasks/Models/Label.php`. Es el otro lado de la misma relación:

```php
<?php

namespace App\Modules\Tasks\Models;

use Database\Factories\LabelFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Label extends Model
{
    use HasFactory;

    protected $fillable = ['name'];

    public function tasks(): BelongsToMany
    {
        return $this->belongsToMany(Task::class);
    }

    protected static function newFactory(): LabelFactory
    {
        return LabelFactory::new();
    }
}
```

Si tu pivote tuviera otro nombre, se indica como segundo argumento: `belongsToMany(Label::class, 'task_labels')`. Siguiendo la convención no hace falta.

4. **Factories** (crean datos de prueba). Ejecuta `php artisan make:factory TaskFactory` y `php artisan make:factory LabelFactory`, y déjalas así:

```php
<?php
// database/factories/TaskFactory.php

namespace Database\Factories;

use App\Modules\Tasks\Models\Task;
use Illuminate\Database\Eloquent\Factories\Factory;

class TaskFactory extends Factory
{
    protected $model = Task::class;

    public function definition(): array
    {
        return [
            'title' => fake()->sentence(3),
            'completed' => fake()->boolean(),
        ];
    }
}
```

```php
<?php
// database/factories/LabelFactory.php

namespace Database\Factories;

use App\Modules\Tasks\Models\Label;
use Illuminate\Database\Eloquent\Factories\Factory;

class LabelFactory extends Factory
{
    protected $model = Label::class;

    public function definition(): array
    {
        return [
            'name' => fake()->unique()->word(), // unique(): el nombre no puede repetirse
        ];
    }
}
```

Vuelve a ejecutar `php artisan test`. Los cuatro tests deben pasar en **verde**.

**🔵 Refactor.** Nada que mejorar todavía. Haz *commit* en la rama del paso (`feat/backend-tasks-labels`, apartado 1.5):

```bash
git add .
git commit -m "feat(backend): añade tareas, etiquetas y la tabla pivote label_task"
```

Sigue así al final de cada ciclo: un commit `feat(backend): …` por cada ciclo en verde, por ejemplo `feat(backend): lista y crea etiquetas`. Cuando termines el Paso 6, une la rama a `main` con `git merge --no-ff`.

### 6.3 Ciclo 2 · Etiquetas: listar y crear

**🔴 Rojo.** Crea `tests/Feature/Tasks/LabelsTest.php`:

```php
<?php

use App\Modules\Tasks\Models\Label;
use App\Modules\Tasks\Models\Task;

it('lista las etiquetas por nombre con su número de tareas', function () {
    $urgente = Label::factory()->create(['name' => 'urgente']);
    Label::factory()->create(['name' => 'casa']);
    $urgente->tasks()->attach(Task::factory()->count(2)->create());

    $response = $this->getJson('/api/labels');

    $response->assertOk()
        ->assertJsonPath('data.*.name', ['casa', 'urgente'])
        ->assertJsonPath('data.0.tasks_count', 0)
        ->assertJsonPath('data.1.tasks_count', 2);
    expect($response)->toMatchContract('/api/labels', 'get');
});

it('crea una etiqueta y devuelve 201 cumpliendo el contrato', function () {
    $response = $this->postJson('/api/labels', ['name' => 'urgente']);

    $response->assertCreated()
        ->assertJsonPath('data.name', 'urgente')
        ->assertJsonPath('data.tasks_count', 0);
    expect($response)->toMatchContract('/api/labels', 'post');
});

it('no permite dos etiquetas con el mismo nombre', function () {
    Label::factory()->create(['name' => 'urgente']);

    $response = $this->postJson('/api/labels', ['name' => 'urgente']);

    $response->assertUnprocessable()->assertJsonValidationErrors('name');
    expect($response)->toMatchContract('/api/labels', 'post');
    expect(Label::count())->toBe(1);
});
```

`data.*.name` recoge el `name` de todos los elementos de `data`: así se comprueban a la vez el contenido y el orden.

Ejecuta los tests: fallan con `404 Not Found`, porque las rutas no existen.

**🟢 Verde.**

1. **API Resource** `app/Modules/Tasks/Http/Resources/LabelResource.php`. Refleja el schema `Label` del contrato:

```php
<?php

namespace App\Modules\Tasks\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class LabelResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'tasks_count' => (int) $this->tasks_count, // lo calcula withCount('tasks')
        ];
    }
}
```

2. **Form Request** `app/Modules/Tasks/Http/Requests/StoreLabelRequest.php`. Refleja el `CreateLabelRequest` del contrato, más la regla de nombre único:

```php
<?php

namespace App\Modules\Tasks\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreLabelRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true; // aquí irán los permisos cuando haya autenticación
    }

    public function rules(): array
    {
        return ['name' => ['required', 'string', 'max:50', 'unique:labels,name']];
    }
}
```

3. **Controlador** `app/Modules/Tasks/Http/Controllers/LabelController.php`:

```php
<?php

namespace App\Modules\Tasks\Http\Controllers;

use App\Http\Controllers\Controller;
use App\Modules\Tasks\Http\Requests\StoreLabelRequest;
use App\Modules\Tasks\Http\Resources\LabelResource;
use App\Modules\Tasks\Models\Label;

class LabelController extends Controller
{
    public function index()
    {
        // withCount cuenta las filas de la pivote con una sola consulta: añade tasks_count
        return LabelResource::collection(
            Label::query()->withCount('tasks')->orderBy('name')->get()
        );
    }

    public function store(StoreLabelRequest $request)
    {
        $label = Label::create($request->validated())->loadCount('tasks');

        return LabelResource::make($label)->response()->setStatusCode(201);
    }
}
```

4. **Rutas del módulo** `app/Modules/Tasks/routes.php`:

```php
<?php

use App\Modules\Tasks\Http\Controllers\LabelController;
use Illuminate\Support\Facades\Route;

Route::get('/labels', [LabelController::class, 'index']);
Route::post('/labels', [LabelController::class, 'store']);
```

Y cárgalas desde `routes/api.php`, añadiendo al final (todo lo que hay en ese fichero recibe el prefijo `/api`):

```php
require app_path('Modules/Tasks/routes.php');
```

Ejecuta `php artisan test`: **verde**.

**🔵 Refactor.** Crear una etiqueta no tiene lógica de negocio, así que no hace falta una *Action*: el controlador basta. Si mañana tuviera reglas (normalizar el nombre, límites por usuario), se extraería una.

### 6.4 Ciclo 3 · Listar tareas con sus etiquetas

**🔴 Rojo.** Crea `tests/Feature/Tasks/ListTasksTest.php`:

```php
<?php

use App\Modules\Tasks\Models\Label;
use App\Modules\Tasks\Models\Task;

it('lista las tareas con sus etiquetas cumpliendo el contrato', function () {
    $urgente = Label::factory()->create(['name' => 'urgente']);
    $casa = Label::factory()->create(['name' => 'casa']);
    Task::factory()->create(['title' => 'Comprar pan'])->labels()->attach([$urgente->id, $casa->id]);
    Task::factory()->create(['title' => 'Preparar informe']);

    $response = $this->getJson('/api/tasks');

    $response->assertOk()
        ->assertJsonCount(2, 'data')
        ->assertJsonPath('data.0.labels.*.name', ['casa', 'urgente']) // ordenadas por nombre
        ->assertJsonPath('data.1.labels', []);
    expect($response)->toMatchContract('/api/tasks', 'get');
});

it('devuelve una lista vacía si no hay tareas', function () {
    $this->getJson('/api/tasks')
        ->assertOk()
        ->assertExactJson(['data' => []]);
});

it('filtra las tareas por etiqueta', function () {
    $casa = Label::factory()->create(['name' => 'casa']);
    Task::factory()->create(['title' => 'Comprar pan'])->labels()->attach($casa);
    Task::factory()->create(['title' => 'Preparar informe']);

    $response = $this->getJson("/api/tasks?label={$casa->id}");

    $response->assertOk()
        ->assertJsonCount(1, 'data')
        ->assertJsonPath('data.0.title', 'Comprar pan');
    expect($response)->toMatchContract('/api/tasks', 'get');
});
```

Ejecuta los tests: fallan con `404`.

**🟢 Verde.**

1. **API Resource** `app/Modules/Tasks/Http/Resources/LabelSummaryResource.php`. Refleja el schema `LabelSummary`: la etiqueta tal como aparece dentro de una tarea, sin `tasks_count`:

```php
<?php

namespace App\Modules\Tasks\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class LabelSummaryResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
        ];
    }
}
```

2. **API Resource** `app/Modules/Tasks/Http/Resources/TaskResource.php`. Refleja el schema `Task`. Igual que en el contrato `Task` referencia a `LabelSummary`, aquí `TaskResource` usa `LabelSummaryResource`:

```php
<?php

namespace App\Modules\Tasks\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class TaskResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'completed' => $this->completed,
            'created_at' => $this->created_at?->toIso8601ZuluString(),
            'labels' => LabelSummaryResource::collection($this->labels),
        ];
    }
}
```

3. **Controlador** `app/Modules/Tasks/Http/Controllers/TaskController.php`:

```php
<?php

namespace App\Modules\Tasks\Http\Controllers;

use App\Http\Controllers\Controller;
use App\Modules\Tasks\Http\Resources\TaskResource;
use App\Modules\Tasks\Models\Task;
use Illuminate\Http\Request;

class TaskController extends Controller
{
    public function index(Request $request)
    {
        $tasks = Task::query()
            ->with('labels') // eager loading: todas las etiquetas en UNA consulta
            ->when($request->integer('label'), fn ($query, $labelId) => $query
                ->whereHas('labels', fn ($labels) => $labels->whereKey($labelId)))
            ->orderBy('id')
            ->get();

        return TaskResource::collection($tasks);
    }
}
```

`whereHas('labels', …)` se queda con las tareas que tienen al menos una fila en la pivote que cumpla la condición: es el filtro por el otro lado de la relación.

4. **Ruta** en `app/Modules/Tasks/routes.php` (añade también el `use` del controlador):

```php
use App\Modules\Tasks\Http\Controllers\TaskController;

Route::get('/tasks', [TaskController::class, 'index']);
```

Ejecuta `php artisan test`: **verde**.

**🔵 Refactor y dos comprobaciones.**

- **El N+1 se detecta solo.** Quita `->with('labels')` del controlador y ejecuta los tests. El primero falla con `LazyLoadingViolationException`: el Resource intenta leer `labels` tarea por tarea. Vuelve a ponerlo.
- **El contrato se valida también en los `$ref` anidados.** En `LabelSummaryResource`, cambia `'name'` por `'label'` y ejecuta los tests. Falla la validación del contrato: el validador ha seguido el `$ref` de `Task` a `LabelSummary` y ha visto que falta `name`. Deshaz el cambio.

### 6.5 Ciclo 4 · Regla de negocio pura (test unitario)

Queremos que los títulos se guarden limpios: sin espacios repetidos y con la primera letra en mayúscula. Es una **regla de negocio pura**: no necesita base de datos ni HTTP. Por eso va en `Domain/` y se prueba con un test unitario, que es muy rápido.

**🔴 Rojo.** Crea `tests/Unit/Tasks/TaskTitleTest.php`:

```php
<?php

use App\Modules\Tasks\Domain\TaskTitle;

it('elimina los espacios sobrantes', function () {
    expect(TaskTitle::from('  comprar    pan  ')->value)->toBe('Comprar pan');
});

it('pone en mayúscula la primera letra, también con acentos', function () {
    expect(TaskTitle::from('ñandú')->value)->toBe('Ñandú');
});
```

Ejecuta `php artisan test --filter=TaskTitle`: falla porque la clase no existe.

**🟢 Verde.** Crea `app/Modules/Tasks/Domain/TaskTitle.php`:

```php
<?php

namespace App\Modules\Tasks\Domain;

final class TaskTitle
{
    private function __construct(public readonly string $value) {}

    public static function from(string $raw): self
    {
        $clean = preg_replace('/\s+/u', ' ', trim($raw));

        return new self(mb_strtoupper(mb_substr($clean, 0, 1)).mb_substr($clean, 1));
    }
}
```

Vuelve a ejecutar: **verde**.

### 6.6 Ciclo 5 · Crear una tarea con etiquetas

**🔴 Rojo.** Crea `tests/Feature/Tasks/CreateTaskTest.php` con el caso correcto y los casos de error:

```php
<?php

use App\Modules\Tasks\Models\Label;
use App\Modules\Tasks\Models\Task;

it('crea una tarea sin etiquetas y devuelve 201 cumpliendo el contrato', function () {
    $response = $this->postJson('/api/tasks', ['title' => 'Comprar pan']);

    $response->assertCreated()
        ->assertJsonPath('data.title', 'Comprar pan')
        ->assertJsonPath('data.completed', false)
        ->assertJsonPath('data.labels', []);
    expect($response)->toMatchContract('/api/tasks', 'post');
    expect(Task::count())->toBe(1);
});

it('crea una tarea con etiquetas', function () {
    $casa = Label::factory()->create(['name' => 'casa']);
    $urgente = Label::factory()->create(['name' => 'urgente']);

    $response = $this->postJson('/api/tasks', [
        'title' => 'Comprar pan',
        'label_ids' => [$urgente->id, $casa->id],
    ]);

    $response->assertCreated()->assertJsonPath('data.labels.*.name', ['casa', 'urgente']);
    expect($response)->toMatchContract('/api/tasks', 'post');
    $this->assertDatabaseCount('label_task', 2);
});

it('normaliza el título usando la regla de dominio', function () {
    $this->postJson('/api/tasks', ['title' => 'comprar    pan'])
        ->assertJsonPath('data.title', 'Comprar pan');
});

it('rechaza una tarea sin título con el formato de error del contrato', function () {
    $response = $this->postJson('/api/tasks', []);

    $response->assertUnprocessable()->assertJsonValidationErrors('title');
    expect($response)->toMatchContract('/api/tasks', 'post');
    expect(Task::count())->toBe(0);
});

it('rechaza un título de más de 255 caracteres', function () {
    $this->postJson('/api/tasks', ['title' => str_repeat('a', 256)])
        ->assertUnprocessable()
        ->assertJsonValidationErrors('title');
});

it('rechaza etiquetas que no existen y no crea la tarea', function () {
    $response = $this->postJson('/api/tasks', ['title' => 'Comprar pan', 'label_ids' => [999]]);

    $response->assertUnprocessable()->assertJsonValidationErrors('label_ids.0');
    expect($response)->toMatchContract('/api/tasks', 'post');
    expect(Task::count())->toBe(0);
});

it('rechaza la misma etiqueta repetida', function () {
    $casa = Label::factory()->create();

    $this->postJson('/api/tasks', ['title' => 'Comprar pan', 'label_ids' => [$casa->id, $casa->id]])
        ->assertUnprocessable()
        ->assertJsonValidationErrors('label_ids.0');
});
```

Ejecuta los tests: fallan con `405 Method Not Allowed`, porque la ruta `POST` no existe.

**🟢 Verde.**

1. **Form Request** (refleja el `CreateTaskRequest` del contrato, incluido el `LabelIds` referenciado). Crea `app/Modules/Tasks/Http/Requests/StoreTaskRequest.php`:

```php
<?php

namespace App\Modules\Tasks\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreTaskRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'title' => ['required', 'string', 'max:255'],
            'label_ids' => ['sometimes', 'array'],                              // opcional
            'label_ids.*' => ['integer', 'distinct', 'exists:labels,id'],       // = LabelIds
        ];
    }
}
```

2. **Action** (el caso de uso). Crea `app/Modules/Tasks/Actions/CreateTask.php`:

```php
<?php

namespace App\Modules\Tasks\Actions;

use App\Modules\Tasks\Domain\TaskTitle;
use App\Modules\Tasks\Models\Task;
use Illuminate\Support\Facades\DB;

final class CreateTask
{
    /** @param  int[]  $labelIds */
    public function handle(string $title, array $labelIds = []): Task
    {
        // Tarea y filas de la pivote se guardan juntas o no se guarda nada
        return DB::transaction(function () use ($title, $labelIds) {
            $task = Task::create(['title' => TaskTitle::from($title)->value]);
            $task->labels()->attach($labelIds);

            return $task->load('labels');
        });
    }
}
```

3. **Método `store` en el controlador** (añade también los `use` que faltan arriba del fichero):

```php
use App\Modules\Tasks\Actions\CreateTask;
use App\Modules\Tasks\Http\Requests\StoreTaskRequest;

// dentro de la clase TaskController:
public function store(StoreTaskRequest $request, CreateTask $createTask)
{
    $task = $createTask->handle(
        $request->validated('title'),
        $request->validated('label_ids', []),
    );

    return TaskResource::make($task)->response()->setStatusCode(201);
}
```

4. **Ruta** en `app/Modules/Tasks/routes.php`:

```php
Route::post('/tasks', [TaskController::class, 'store']);
```

Ejecuta `php artisan test`: todo en **verde**.

**🔵 Refactor.** Fíjate en el reparto de responsabilidades: el controlador solo coordina, la validación está en el *Form Request*, el caso de uso en la *Action* y la regla de negocio en el *Domain*. La transacción de la *Action* garantiza que nunca quede una tarea creada a medias, sin sus etiquetas.

### 6.7 Ciclo 6 · Cambiar las etiquetas de una tarea

**🔴 Rojo.** Crea `tests/Feature/Tasks/SyncTaskLabelsTest.php`:

```php
<?php

use App\Modules\Tasks\Models\Label;
use App\Modules\Tasks\Models\Task;

it('sustituye las etiquetas de una tarea cumpliendo el contrato', function () {
    $casa = Label::factory()->create(['name' => 'casa']);
    $urgente = Label::factory()->create(['name' => 'urgente']);
    $task = Task::factory()->create();
    $task->labels()->attach($casa);

    $response = $this->putJson("/api/tasks/{$task->id}/labels", ['label_ids' => [$urgente->id]]);

    $response->assertOk()->assertJsonPath('data.labels.*.name', ['urgente']);
    expect($response)->toMatchContract('/api/tasks/{taskId}/labels', 'put');
    expect($task->fresh()->labels->pluck('name')->all())->toBe(['urgente']);
});

it('quita todas las etiquetas con una lista vacía', function () {
    $task = Task::factory()->create();
    $task->labels()->attach(Label::factory()->count(2)->create());

    $this->putJson("/api/tasks/{$task->id}/labels", ['label_ids' => []])
        ->assertOk()
        ->assertJsonPath('data.labels', []);
    $this->assertDatabaseCount('label_task', 0);
});

it('devuelve 404 si la tarea no existe', function () {
    $response = $this->putJson('/api/tasks/999/labels', ['label_ids' => []]);

    $response->assertNotFound();
    expect($response)->toMatchContract('/api/tasks/{taskId}/labels', 'put');
});

it('exige label_ids y que las etiquetas existan', function () {
    $task = Task::factory()->create();

    $this->putJson("/api/tasks/{$task->id}/labels", [])
        ->assertUnprocessable()
        ->assertJsonValidationErrors('label_ids');

    $response = $this->putJson("/api/tasks/{$task->id}/labels", ['label_ids' => [999]]);
    $response->assertUnprocessable()->assertJsonValidationErrors('label_ids.0');
    expect($response)->toMatchContract('/api/tasks/{taskId}/labels', 'put');
});
```

Ejecuta los tests: fallan con `404`, porque la ruta no existe. El test del 404 ya pasa, porque Laravel responde 404 a cualquier ruta desconocida. No es un problema: seguirá pasando cuando la ruta exista y la tarea no.

**🟢 Verde.**

1. **Form Request** `app/Modules/Tasks/Http/Requests/SyncTaskLabelsRequest.php`. `present` exige que el campo exista, pero admite una lista vacía (`required` la rechazaría):

```php
<?php

namespace App\Modules\Tasks\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class SyncTaskLabelsRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'label_ids' => ['present', 'array'],
            'label_ids.*' => ['integer', 'distinct', 'exists:labels,id'],
        ];
    }
}
```

2. **Action** `app/Modules/Tasks/Actions/SyncTaskLabels.php`:

```php
<?php

namespace App\Modules\Tasks\Actions;

use App\Modules\Tasks\Models\Task;

final class SyncTaskLabels
{
    /** @param  int[]  $labelIds */
    public function handle(Task $task, array $labelIds): Task
    {
        $task->labels()->sync($labelIds); // deja en la pivote exactamente estas parejas

        return $task->load('labels');
    }
}
```

3. **Controlador** `app/Modules/Tasks/Http/Controllers/TaskLabelController.php`:

```php
<?php

namespace App\Modules\Tasks\Http\Controllers;

use App\Http\Controllers\Controller;
use App\Modules\Tasks\Actions\SyncTaskLabels;
use App\Modules\Tasks\Http\Requests\SyncTaskLabelsRequest;
use App\Modules\Tasks\Http\Resources\TaskResource;
use App\Modules\Tasks\Models\Task;

class TaskLabelController extends Controller
{
    // Laravel busca la tarea por {task}; si no existe, responde 404 automáticamente
    public function update(SyncTaskLabelsRequest $request, Task $task, SyncTaskLabels $sync)
    {
        return TaskResource::make($sync->handle($task, $request->validated('label_ids')));
    }
}
```

4. **Ruta** en `app/Modules/Tasks/routes.php` (y su `use`):

```php
use App\Modules\Tasks\Http\Controllers\TaskLabelController;

Route::put('/tasks/{task}/labels', [TaskLabelController::class, 'update']);
```

Ejecuta `php artisan test`: **verde**.

El `404` cumple el contrato gracias a la decisión del Paso 2.6: el schema `ErrorMessage` solo exige `message` y admite los campos de depuración que Laravel añade en desarrollo.

**🔵 Refactor.** Repasa los cuatro métodos de Eloquent para la pivote y por qué aquí usamos `sync()`:

| Método | Qué hace en la pivote | Cuándo usarlo |
| --- | --- | --- |
| `attach($ids)` | Añade filas; falla si la pareja ya existe | Crear una tarea con sus etiquetas |
| `detach($ids)` | Borra esas filas (sin argumentos, todas) | Quitar etiquetas concretas |
| `sync($ids)` | Deja exactamente esas: añade las que faltan y borra las que sobran | Un `PUT` que sustituye la lista entera |
| `syncWithoutDetaching($ids)` | Añade las que faltan sin borrar ninguna | Añadir etiquetas sin tocar las que ya tiene |

### 6.8 Test de cobertura del contrato

Este test recorre el contrato y comprueba que **cada operación tiene una ruta en Laravel**. Así detectas endpoints que se han documentado pero nadie ha implementado. Crea `tests/Feature/ContractCoverageTest.php`:

```php
<?php

use Illuminate\Support\Facades\Route;
use Symfony\Component\Yaml\Yaml;

it('implementa todas las operaciones del contrato', function () {
    $spec = Yaml::parseFile(base_path('../contract/openapi.yaml'));

    // Normaliza parámetros: {taskId} en OpenAPI y {task} en Laravel pasan a ser {}
    $normaliza = fn (string $path) => preg_replace('/\{[^}]+\}/', '{}', $path);

    $rutasLaravel = collect(Route::getRoutes()->getRoutes())
        ->flatMap(fn ($route) => collect($route->methods())
            ->map(fn ($method) => $method.' '.$normaliza('/'.$route->uri())));

    foreach ($spec['paths'] as $path => $operaciones) {
        foreach (array_keys($operaciones) as $method) {
            if (! in_array($method, ['get', 'post', 'put', 'patch', 'delete'])) {
                continue;
            }
            expect($rutasLaravel)->toContain(strtoupper($method).' '.$normaliza($path));
        }
    }
});
```

### Comprueba que funciona

```bash
php artisan test            # todos los tests
php artisan test --parallel # más rápido cuando haya muchos tests
php artisan migrate         # crea tasks, labels y label_task en la base de datos tareas
php artisan serve
```

Y desde otra terminal:

```bash
curl -X POST http://localhost:8000/api/labels \
  -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"name":"casa"}'

curl -X POST http://localhost:8000/api/tasks \
  -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"title":"comprar pan","label_ids":[1]}'

curl -H "Accept: application/json" "http://localhost:8000/api/tasks?label=1"
curl -H "Accept: application/json" http://localhost:8000/api/labels
```

La última petición debe devolver la etiqueta *casa* con `"tasks_count":1`. La cabecera `Accept: application/json` hace que Laravel responda los errores en JSON en lugar de redirigir.

## Paso 7 · TDD en el frontend con Vitest, Testing Library y MSW

> **Rama de este paso: `feat/frontend-tasks-labels`.** Antes de empezar, créala desde `main`: `git switch main` y después `git switch -c feat/frontend-tasks-labels`. Trabaja en ella con un commit `feat(frontend): …` por cada ciclo en verde. Al terminar, vuelve a `main`, únela con `git merge --no-ff feat/frontend-tasks-labels` y sube `main` y la rama (apartado 1.5).

**Qué se hace:** construir en Angular la pantalla de tareas y etiquetas con tests escritos antes que el código, simulando la API con los mocks generados en el Paso 5. La pantalla muestra cada tarea con sus etiquetas, permite crear tareas marcando etiquetas, crear etiquetas nuevas y filtrar la lista por etiqueta.

**Por qué:**

- **Vitest** ejecuta los tests muy rápido y es el ejecutor por defecto en Angular moderno.
- **Angular Testing Library** obliga a probar lo que ve y hace el usuario (textos, botones, formularios) en lugar de detalles internos. Así los tests no se rompen cuando reorganizas el código.
- **MSW** (*Mock Service Worker*) intercepta las peticiones HTTP y devuelve respuestas simuladas. El código de la aplicación no sabe que está hablando con un mock, así que se prueba tal cual funcionará en producción.

Webs oficiales: [Angular – Testing](https://angular.dev/guide/testing) · [Vitest](https://vitest.dev/guide/) · [Angular Testing Library](https://testing-library.com/docs/angular-testing-library/intro/) · [user-event](https://testing-library.com/docs/user-event/intro) · [jest-dom](https://github.com/testing-library/jest-dom) · [MSW](https://mswjs.io/docs/).

Todos los comandos de este paso se ejecutan dentro de `frontend/`.

### 7.1 Preparar el entorno de tests

1. **Instala Testing Library:**

```bash
npm install --save-dev @testing-library/angular @testing-library/user-event @testing-library/jest-dom
```

2. **Crea el servidor de MSW para los tests** en `src/testing/msw-server.ts`. Arranca con los *handlers* que generó orval a partir del contrato, uno por cada grupo (`tags`) del contrato:

```ts
import { setupServer } from 'msw/node';
import { getLabelsMock } from '../app/api/endpoints/labels/labels.msw';
import { getTasksMock } from '../app/api/endpoints/tasks/tasks.msw';

export const server = setupServer(...getTasksMock(), ...getLabelsMock());
```

(Si los nombres de las funciones generadas no son exactamente `getTasksMock` y `getLabelsMock`, ábrelos en los ficheros `.msw.ts` y usa los que aparezcan.)

3. **Crea el fichero de preparación** `src/test-setup.ts`. Se ejecuta antes de los tests: activa los *matchers* de jest-dom (`toBeInTheDocument`, `toHaveValue`…) y enciende MSW:

```ts
import '@testing-library/jest-dom/vitest';
import { afterAll, afterEach, beforeAll } from 'vitest';
import { server } from './testing/msw-server';

// 'error': si un test hace una petición que no está simulada, falla. Así no se cuela ninguna.
// (En MSW 3 la opción se llama onUnhandledFrame; en MSW 2 era onUnhandledRequest.)
beforeAll(() => server.listen({ onUnhandledFrame: 'error' }));
// Cada test empieza con los handlers originales
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

4. **Registra el fichero** en `angular.json`, dentro de `projects > frontend > architect > test > options`:

```json
"setupFiles": ["src/test-setup.ts"]
```

Si TypeScript dice que el fichero no pertenece al proyecto, añade `"src/test-setup.ts"` a la lista `files` (o `include`) de `tsconfig.spec.json`.

5. **Datos de prueba compartidos** en `src/testing/fixtures.ts`. Son los mismos datos que los `example` del contrato y usan los tipos generados, así que si el contrato cambia, también fallan al compilar:

```ts
import { Label, Task } from '../app/api/model';

// Como las devuelve GET /api/labels: ordenadas por nombre
export const etiquetas: Label[] = [
  { id: 1, name: 'casa', tasks_count: 1 },
  { id: 3, name: 'trabajo', tasks_count: 1 },
  { id: 2, name: 'urgente', tasks_count: 1 },
];

export const tareas: Task[] = [
  {
    id: 1,
    title: 'Comprar pan',
    completed: false,
    created_at: '2026-12-01T10:00:00Z',
    labels: [
      { id: 1, name: 'casa' },
      { id: 2, name: 'urgente' },
    ],
  },
  {
    id: 2,
    title: 'Preparar informe',
    completed: true,
    created_at: '2026-12-02T09:30:00Z',
    labels: [{ id: 3, name: 'trabajo' }],
  },
];
```

6. **Arranca Vitest en modo *watch*** en una terminal aparte y déjalo abierto. Volverá a ejecutar los tests cada vez que guardes un fichero:

```bash
npx ng test
```

**Atención:** el modo *watch* solo vigila los ficheros `.spec.ts` que existían al arrancarlo. Los cambios en esos ficheros se detectan al guardar, pero un *spec* **nuevo** no se ejecuta hasta que reinicias: pulsa `q` (o Ctrl+C) y vuelve a lanzar `npx ng test`. Te pasará al empezar cada ciclo de este paso, porque todos empiezan creando un *spec*.

### 7.2 Ciclo 1 · Componente de presentación (`ui`)

Empezamos por la pieza más simple: una lista que recibe tareas y las pinta con sus etiquetas. No sabe nada de la API.

**🔴 Rojo.** Crea `src/app/features/tasks/ui/task-list.component.spec.ts`:

```ts
import { render, screen, within } from '@testing-library/angular';
import { describe, expect, it } from 'vitest';
import { tareas } from '../../../../testing/fixtures';
import { TaskListComponent } from './task-list.component';

describe('TaskListComponent', () => {
  it('muestra el título de cada tarea', async () => {
    await render(TaskListComponent, { inputs: { tasks: tareas } });

    expect(screen.getByText('Comprar pan')).toBeInTheDocument();
    expect(screen.getByText('Preparar informe')).toBeInTheDocument();
  });

  it('muestra junto a cada tarea solo sus etiquetas', async () => {
    await render(TaskListComponent, { inputs: { tasks: tareas } });

    // within(): busca solo dentro del elemento de esa tarea
    const compra = screen.getByText('Comprar pan').closest('li')!;
    expect(within(compra).getByText('casa')).toBeInTheDocument();
    expect(within(compra).getByText('urgente')).toBeInTheDocument();
    expect(within(compra).queryByText('trabajo')).not.toBeInTheDocument();
  });

  it('marca visualmente las tareas completadas', async () => {
    await render(TaskListComponent, { inputs: { tasks: tareas } });

    expect(screen.getByText('Preparar informe')).toHaveClass('done');
    expect(screen.getByText('Comprar pan')).not.toHaveClass('done');
  });

  it('muestra un mensaje si no hay tareas', async () => {
    await render(TaskListComponent, { inputs: { tasks: [] } });

    expect(screen.getByText('No hay tareas')).toBeInTheDocument();
  });
});
```

Vitest marca el fichero en rojo: el componente no existe.

**🟢 Verde.** Crea `src/app/features/tasks/ui/task-list.component.ts`:

```ts
import { Component, input } from '@angular/core';
import { Task } from '../../../api/model';

@Component({
  selector: 'app-task-list',
  template: `
    <ul>
      @for (task of tasks(); track task.id) {
        <li>
          <span [class.done]="task.completed">{{ task.title }}</span>
          @for (label of task.labels; track label.id) {
            <span class="label">{{ label.name }}</span>
          }
        </li>
      } @empty {
        <li>No hay tareas</li>
      }
    </ul>
  `,
  styles: `
    .done { text-decoration: line-through; opacity: .6; }
    .label { margin-left: .5rem; padding: 0 .4rem; border-radius: .5rem; background: #eef; font-size: .85em; }
  `,
})
export class TaskListComponent {
  readonly tasks = input.required<Task[]>();
}
```

Al guardar, Vitest vuelve a ejecutar los tests: **verde**. `task.labels` está tipado como `LabelSummary[]` porque así lo dice el `$ref` del contrato.

### 7.3 Ciclo 2 · El *store* (`data-access`)

El *store* guarda el estado con **signals** y es el único que habla con la API. Usa los dos servicios generados: `TasksService` y `LabelsService`. Lo probamos con MSW: el *store* hace peticiones HTTP reales y MSW las responde.

**🔴 Rojo.** Crea `src/app/features/tasks/data-access/tasks.store.spec.ts`:

```ts
import { provideHttpClient } from '@angular/common/http';
import { TestBed } from '@angular/core/testing';
import { http, HttpResponse } from 'msw';
import { beforeEach, describe, expect, it } from 'vitest';
import { etiquetas, tareas } from '../../../../testing/fixtures';
import { server } from '../../../../testing/msw-server';
import { TasksStore } from './tasks.store';

describe('TasksStore', () => {
  let store: TasksStore;

  beforeEach(() => {
    TestBed.configureTestingModule({ providers: [provideHttpClient()] });
    store = TestBed.inject(TasksStore);
    // Respuestas por defecto; cada test puede sustituirlas con otro server.use(...)
    server.use(
      http.get('*/api/tasks', () => HttpResponse.json({ data: tareas })),
      http.get('*/api/labels', () => HttpResponse.json({ data: etiquetas })),
    );
  });

  it('carga las tareas y las etiquetas y cuenta las pendientes', async () => {
    await store.load();

    expect(store.tasks()).toEqual(tareas);
    expect(store.labels()).toEqual(etiquetas);
    expect(store.pendingCount()).toBe(1);
  });

  it('pide a la API solo las tareas de la etiqueta elegida', async () => {
    let etiquetaPedida: string | null = null;
    server.use(
      http.get('*/api/tasks', ({ request }) => {
        etiquetaPedida = new URL(request.url).searchParams.get('label');
        return HttpResponse.json({ data: [tareas[1]] });
      }),
    );

    await store.filterBy(3);

    expect(etiquetaPedida).toBe('3');
    expect(store.tasks()).toEqual([tareas[1]]);
  });

  it('envía los ids de las etiquetas al crear una tarea y la añade a la lista', async () => {
    let cuerpo: unknown;
    server.use(
      http.post('*/api/tasks', async ({ request }) => {
        cuerpo = await request.json();
        return HttpResponse.json(
          {
            data: {
              id: 3,
              title: 'Regar las plantas',
              completed: false,
              created_at: '2026-12-03T12:00:00Z',
              labels: [{ id: 1, name: 'casa' }],
            },
          },
          { status: 201 },
        );
      }),
    );

    const ok = await store.create('Regar las plantas', [1]);

    expect(ok).toBe(true);
    expect(cuerpo).toEqual({ title: 'Regar las plantas', label_ids: [1] });
    expect(store.tasks().map((t) => t.title)).toEqual(['Regar las plantas']);
  });

  it('guarda los errores de validación cuando la API responde 422', async () => {
    server.use(
      http.post('*/api/tasks', () =>
        HttpResponse.json(
          { message: 'The title field is required.', errors: { title: ['The title field is required.'] } },
          { status: 422 },
        ),
      ),
    );

    const ok = await store.create('');

    expect(ok).toBe(false);
    expect(store.errors()['title']).toEqual(['The title field is required.']);
  });

  it('añade la etiqueta creada manteniendo el orden alfabético', async () => {
    server.use(
      http.post('*/api/labels', () =>
        HttpResponse.json({ data: { id: 4, name: 'personal', tasks_count: 0 } }, { status: 201 }),
      ),
    );
    await store.load();

    const ok = await store.createLabel('personal');

    expect(ok).toBe(true);
    expect(store.labels().map((l) => l.name)).toEqual(['casa', 'personal', 'trabajo', 'urgente']);
  });
});
```

`server.use(...)` sustituye un *handler* solo durante ese test. Así cada test controla exactamente qué responde la API: datos concretos, lista filtrada o error.

**🟢 Verde.** Crea `src/app/features/tasks/data-access/tasks.store.ts`:

```ts
import { HttpErrorResponse } from '@angular/common/http';
import { computed, inject, Injectable, signal } from '@angular/core';
import { firstValueFrom } from 'rxjs';
import { LabelsService } from '../../../api/endpoints/labels/labels.service';
import { TasksService } from '../../../api/endpoints/tasks/tasks.service';
import { Label, Task } from '../../../api/model';

@Injectable({ providedIn: 'root' })
export class TasksStore {
  private readonly tasksApi = inject(TasksService);
  private readonly labelsApi = inject(LabelsService);

  private readonly _tasks = signal<Task[]>([]);
  private readonly _labels = signal<Label[]>([]);
  readonly tasks = this._tasks.asReadonly();
  readonly labels = this._labels.asReadonly();
  readonly selectedLabel = signal<number | null>(null);
  readonly errors = signal<Record<string, string[]>>({});
  readonly pendingCount = computed(() => this._tasks().filter((t) => !t.completed).length);

  async load(): Promise<void> {
    const label = this.selectedLabel();
    // Las dos peticiones salen a la vez
    const [tasks, labels] = await Promise.all([
      firstValueFrom(this.tasksApi.listTasks(label ? { label } : undefined)),
      firstValueFrom(this.labelsApi.listLabels()),
    ]);
    this._tasks.set(tasks.data);
    this._labels.set(labels.data);
  }

  async filterBy(labelId: number | null): Promise<void> {
    this.selectedLabel.set(labelId);
    await this.load();
  }

  create(title: string, labelIds: number[] = []): Promise<boolean> {
    return this.save(async () => {
      const response = await firstValueFrom(this.tasksApi.createTask({ title, label_ids: labelIds }));
      this._tasks.update((tasks) => [...tasks, response.data]);
    });
  }

  createLabel(name: string): Promise<boolean> {
    return this.save(async () => {
      const response = await firstValueFrom(this.labelsApi.createLabel({ name }));
      this._labels.update((labels) =>
        [...labels, response.data].sort((a, b) => a.name.localeCompare(b.name)),
      );
    });
  }

  // Ejecuta una escritura y convierte un 422 en errores de formulario
  private async save(write: () => Promise<void>): Promise<boolean> {
    this.errors.set({});
    try {
      await write();
      return true;
    } catch (error) {
      if (error instanceof HttpErrorResponse && error.status === 422) {
        this.errors.set(error.error.errors);
        return false;
      }
      throw error; // cualquier otro error no lo sabemos tratar aquí
    }
  }
}
```

**Verde.** Fíjate en que el *store* usa los servicios y los tipos **generados**: `listTasks({ label })` acepta el parámetro `LabelFilter` del contrato y `createTask()` exige el `CreateTaskRequest`. No hemos escrito a mano ni una URL ni una interfaz.

**🔵 Refactor.** `create` y `createLabel` trataban el `422` igual, así que ese código se ha extraído a `save()`. Los tests siguen en verde.

### 7.4 Ciclo 3 · La página (`feature`)

Ahora la pantalla completa: carga tareas y etiquetas, tiene un formulario para crear tareas con casillas de etiquetas, otro para crear etiquetas y un selector para filtrar.

**🔴 Rojo.** Crea `src/app/features/tasks/feature/tasks-page.component.spec.ts`:

```ts
import { provideHttpClient } from '@angular/common/http';
import { render, screen, waitFor, within } from '@testing-library/angular';
import userEvent from '@testing-library/user-event';
import { http, HttpResponse } from 'msw';
import { beforeEach, describe, expect, it } from 'vitest';
import { etiquetas, tareas } from '../../../../testing/fixtures';
import { server } from '../../../../testing/msw-server';
import { TasksPageComponent } from './tasks-page.component';

const renderPage = () => render(TasksPageComponent, { providers: [provideHttpClient()] });

describe('TasksPageComponent', () => {
  beforeEach(() => {
    server.use(
      http.get('*/api/tasks', () => HttpResponse.json({ data: tareas })),
      http.get('*/api/labels', () => HttpResponse.json({ data: etiquetas })),
    );
  });

  it('muestra las tareas con sus etiquetas al abrir la página', async () => {
    await renderPage();

    // findBy... espera a que aparezca (la petición es asíncrona)
    const compra = (await screen.findByText('Comprar pan')).closest('li')!;
    expect(within(compra).getByText('urgente')).toBeInTheDocument();
    expect(screen.getByText('Pendientes: 1')).toBeInTheDocument();
  });

  it('crea una tarea con las etiquetas marcadas', async () => {
    let cuerpo: unknown;
    server.use(
      http.get('*/api/tasks', () => HttpResponse.json({ data: [] })),
      http.post('*/api/tasks', async ({ request }) => {
        cuerpo = await request.json();
        return HttpResponse.json(
          {
            data: {
              id: 3,
              title: 'Regar las plantas',
              completed: false,
              created_at: '2026-12-03T12:00:00Z',
              labels: [{ id: 1, name: 'casa' }],
            },
          },
          { status: 201 },
        );
      }),
    );
    const user = userEvent.setup();
    await renderPage();

    await user.type(screen.getByLabelText('Nueva tarea'), 'Regar las plantas');
    await user.click(await screen.findByRole('checkbox', { name: 'casa' }));
    await user.click(screen.getByRole('button', { name: 'Añadir' }));

    const nueva = (await screen.findByText('Regar las plantas')).closest('li')!;
    expect(within(nueva).getByText('casa')).toBeInTheDocument();
    expect(cuerpo).toEqual({ title: 'Regar las plantas', label_ids: [1] });
    expect(screen.getByLabelText('Nueva tarea')).toHaveValue('');
    expect(screen.getByRole('checkbox', { name: 'casa' })).not.toBeChecked();
  });

  it('filtra la lista por la etiqueta elegida', async () => {
    server.use(
      http.get('*/api/tasks', ({ request }) => {
        const label = new URL(request.url).searchParams.get('label');
        return HttpResponse.json({ data: label === '3' ? [tareas[1]] : tareas });
      }),
    );
    const user = userEvent.setup();
    await renderPage();
    await screen.findByText('Comprar pan');

    await user.selectOptions(screen.getByLabelText('Filtrar por etiqueta'), 'trabajo');

    await waitFor(() => expect(screen.queryByText('Comprar pan')).not.toBeInTheDocument());
    expect(screen.getByText('Preparar informe')).toBeInTheDocument();
  });

  it('crea una etiqueta y la ofrece en el formulario de tareas', async () => {
    server.use(
      http.post('*/api/labels', () =>
        HttpResponse.json({ data: { id: 4, name: 'personal', tasks_count: 0 } }, { status: 201 }),
      ),
    );
    const user = userEvent.setup();
    await renderPage();
    await screen.findByText('Comprar pan');

    await user.type(screen.getByLabelText('Nueva etiqueta'), 'personal');
    await user.click(screen.getByRole('button', { name: 'Crear etiqueta' }));

    expect(await screen.findByRole('checkbox', { name: 'personal' })).toBeInTheDocument();
    expect(screen.getByLabelText('Nueva etiqueta')).toHaveValue('');
  });

  it('muestra el error de validación que devuelve la API', async () => {
    server.use(
      http.post('*/api/tasks', () =>
        HttpResponse.json(
          { message: 'The title field is required.', errors: { title: ['The title field is required.'] } },
          { status: 422 },
        ),
      ),
    );
    const user = userEvent.setup();
    await renderPage();

    await user.click(screen.getByRole('button', { name: 'Añadir' }));

    expect(await screen.findByRole('alert')).toHaveTextContent('The title field is required.');
  });
});
```

**🟢 Verde.** Crea `src/app/features/tasks/feature/tasks-page.component.ts`:

```ts
import { Component, inject, OnInit, signal } from '@angular/core';
import { TasksStore } from '../data-access/tasks.store';
import { TaskListComponent } from '../ui/task-list.component';

@Component({
  selector: 'app-tasks-page',
  imports: [TaskListComponent],
  template: `
    <h1>Tareas</h1>

    <form (submit)="add($event)">
      <label for="title">Nueva tarea</label>
      <input id="title" name="title" [value]="title()" (input)="title.set($any($event.target).value)" />

      <fieldset>
        <legend>Etiquetas</legend>
        @for (label of store.labels(); track label.id) {
          <label>
            <input type="checkbox" [checked]="selected().includes(label.id)" (change)="toggle(label.id)" />
            {{ label.name }}
          </label>
        }
      </fieldset>

      <button type="submit">Añadir</button>

      @if (store.errors()['title']; as titleErrors) {
        <p role="alert">{{ titleErrors[0] }}</p>
      }
    </form>

    <form (submit)="addLabel($event)">
      <label for="label-name">Nueva etiqueta</label>
      <input id="label-name" name="name" [value]="labelName()" (input)="labelName.set($any($event.target).value)" />
      <button type="submit">Crear etiqueta</button>

      @if (store.errors()['name']; as nameErrors) {
        <p role="alert">{{ nameErrors[0] }}</p>
      }
    </form>

    <label for="filter">Filtrar por etiqueta</label>
    <select id="filter" (change)="filter($any($event.target).value)">
      <option value="">Todas</option>
      @for (label of store.labels(); track label.id) {
        <option [value]="label.id">{{ label.name }}</option>
      }
    </select>

    <app-task-list [tasks]="store.tasks()" />
    <p>Pendientes: {{ store.pendingCount() }}</p>
  `,
})
export class TasksPageComponent implements OnInit {
  protected readonly store = inject(TasksStore);
  protected readonly title = signal('');
  protected readonly selected = signal<number[]>([]);
  protected readonly labelName = signal('');

  ngOnInit(): void {
    this.store.load();
  }

  protected toggle(labelId: number): void {
    this.selected.update((ids) =>
      ids.includes(labelId) ? ids.filter((id) => id !== labelId) : [...ids, labelId],
    );
  }

  protected async add(event: Event): Promise<void> {
    event.preventDefault();
    if (await this.store.create(this.title(), this.selected())) {
      this.title.set('');
      this.selected.set([]);
    }
  }

  protected async addLabel(event: Event): Promise<void> {
    event.preventDefault();
    if (await this.store.createLabel(this.labelName())) {
      this.labelName.set('');
    }
  }

  protected filter(value: string): void {
    this.store.filterBy(value ? Number(value) : null);
  }
}
```

**🔵 Refactor.** La página solo conecta piezas: el estado y la API están en el *store*, y la presentación de la lista en el componente `ui`. Si la página crece, el formulario de etiquetas es el primer candidato a convertirse en su propio componente `ui`, con su propio test.

### 7.5 Conectar la página a la aplicación

1. **Ruta.** En `src/app/app.routes.ts`:

```ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./features/tasks/feature/tasks-page.component').then((m) => m.TasksPageComponent),
  },
];
```

`loadComponent` hace *lazy loading*: el código de la página solo se descarga cuando se visita.

2. **Plantilla raíz.** Sustituye todo el contenido de `src/app/app.html` por:

```html
<router-outlet />
```

3. **Test por defecto.** El test que trae Angular (`src/app/app.spec.ts`) comprueba el título de la página de bienvenida, que ya no existe. En lugar de borrarlo, adáptalo para que compruebe la ruta que acabas de crear: al navegar a `/` se carga la página de tareas.

```ts
import { provideHttpClient } from '@angular/common/http';
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { RouterTestingHarness } from '@angular/router/testing';
import { screen } from '@testing-library/angular';
import { beforeEach, describe, expect, it } from 'vitest';
import { App } from './app';
import { routes } from './app.routes';

describe('App', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [App],
      providers: [provideRouter(routes), provideHttpClient()],
    });
  });

  it('should create the app', () => {
    const fixture = TestBed.createComponent(App);
    expect(fixture.componentInstance).toBeTruthy();
  });

  it('muestra la página de tareas en la ruta raíz', async () => {
    const harness = await RouterTestingHarness.create();
    await harness.navigateByUrl('/');

    // La página carga los datos con los handlers de MSW generados desde el contrato
    expect(await screen.findByRole('heading', { name: 'Tareas' })).toBeInTheDocument();
    expect(await screen.findByText('Comprar pan')).toBeInTheDocument();
  });
});
```

`provideRouter(routes)` usa las rutas reales de `app.routes.ts`, así que el test falla si alguien rompe la ruta o el `loadComponent`. `RouterTestingHarness` navega a `/` y espera a que se cargue el componente, aunque sea *lazy*. `provideHttpClient()` hace falta porque la página pide los datos al abrirse; los responde MSW con los `example` del contrato.

### Comprueba que funciona

```bash
npx ng test --watch=false   # todos los tests en verde
```

Y prueba la aplicación de las dos formas:

| Modo | Terminal 1 | Terminal 2 | Resultado en http://localhost:4200 |
| --- | --- | --- | --- |
| Contra el mock | `npm run contract:mock` (raíz) | `npm run start:mock` (frontend) | Se ven las dos tareas de ejemplo del contrato con sus etiquetas |
| Contra Laravel | `php artisan serve` (backend) | `npm start` (frontend) | Se ven las tareas reales; las nuevas tareas y etiquetas se guardan en la base de datos |

## Paso 8 · Tests de extremo a extremo con Playwright

> **Rama de este paso: `test/e2e-tasks-labels`.** Antes de empezar, créala desde `main`: `git switch main` y después `git switch -c test/e2e-tasks-labels`. Trabaja en ella con un commit `test(e2e): añade los flujos de tareas y etiquetas`. Al terminar, vuelve a `main`, únela con `git merge --no-ff test/e2e-tasks-labels` y sube `main` y la rama (apartado 1.5).

**Qué se hace:** escribir tests que abren un navegador real, cargan la aplicación Angular conectada al backend Laravel real y actúan como lo haría una persona: escribir, pulsar botones y comprobar lo que aparece.

**Por qué:** los tests de los Pasos 6 y 7 prueban cada lado por separado. Los tests E2E (*end-to-end*) comprueban que **todo junto funciona**: proxy, rutas, base de datos y navegador. Son más lentos y frágiles, así que se reservan para los **flujos críticos** (crear una tarea, iniciar sesión, pagar…), no para cada detalle.

Web oficial: [Playwright](https://playwright.dev/docs/intro) · [webServer](https://playwright.dev/docs/test-webserver) · [Localizadores](https://playwright.dev/docs/locators).

### Tutorial

1. **Instala Playwright** en la carpeta `e2e/`:

```bash
cd e2e
npm init playwright@latest
```

Responde: **TypeScript**; carpeta de tests **tests**; añadir workflow de GitHub Actions **No** (es solo para GitHub; en el Paso 9 crearemos el pipeline de GitLab); instalar navegadores **Sí**.

2. **Configura Playwright** para que arranque solo el backend y el frontend. Sustituye `e2e/playwright.config.ts` por:

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  retries: process.env.CI ? 2 : 0,          // en CI, reintenta los tests inestables
  // En CI: salida por consola y además el informe HTML, que GitLab guarda si fallan los tests
  reporter: process.env.CI ? [['list'], ['html', { open: 'never' }]] : 'html',
  use: {
    baseURL: 'http://localhost:4200',
    trace: 'on-first-retry',               // guarda una traza para depurar fallos
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
  webServer: [
    {
      // Backend: base de datos tareas_e2e limpia y servidor en el puerto 8000.
      // --no-reload hace que el servidor respete DB_DATABASE de env, en lugar de releer .env
      command: 'php artisan migrate:fresh --force && php artisan serve --port=8000 --no-reload',
      cwd: '../backend',
      env: { DB_DATABASE: 'tareas_e2e' }, // tiene prioridad sobre el DB_DATABASE de .env
      url: 'http://localhost:8000/up',
      reuseExistingServer: !process.env.CI,
    },
    {
      // Frontend: ng serve con el proxy hacia Laravel (proxy.conf.json)
      command: 'npm start',
      cwd: '../frontend',
      url: 'http://localhost:4200',
      reuseExistingServer: !process.env.CI,
      timeout: 120_000,
    },
  ],
});
```

**Atención:** `migrate:fresh` **borra todas las tablas** y las vuelve a crear vacías. Por eso los E2E usan su propia base de datos, `tareas_e2e` (Paso 0), y tus datos de `tareas` no se tocan. Laragon (MariaDB) tiene que estar arrancado.

Si ya tienes `php artisan serve` arrancado en el puerto 8000, Playwright **reutiliza ese servidor** y no ejecuta el comando: los tests escribirán entonces en `tareas`, la base de datos de desarrollo. Para los E2E, para antes tu servidor con `Ctrl+C`.

Crea también `e2e/tsconfig.json`. Desde TypeScript 6, si una carpeta no tiene `tsconfig.json`, los tipos de `node_modules/@types` ya no se cargan solos, y el editor marca `process` en rojo aunque `@types/node` esté instalado (lo instala `npm init playwright`):

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["playwright.config.ts", "tests/**/*.ts"]
}
```

3. **Borra el ejemplo** `e2e/tests/example.spec.ts` y crea `e2e/tests/tareas.spec.ts`:

```ts
import { expect, test } from '@playwright/test';

// La base de datos se comparte entre tests y el nombre de etiqueta es único:
// cada test usa nombres distintos
const unico = (texto: string) => `${texto} ${Date.now()}`;

test('crear una etiqueta y una tarea con esa etiqueta', async ({ page }) => {
  const etiqueta = unico('e2e');
  const tarea = unico('Tarea con etiqueta');
  await page.goto('/');

  await page.getByLabel('Nueva etiqueta').fill(etiqueta);
  await page.getByRole('button', { name: 'Crear etiqueta' }).click();
  await page.getByLabel('Nueva tarea').fill(tarea);
  await page.getByRole('checkbox', { name: etiqueta }).check();
  await page.getByRole('button', { name: 'Añadir' }).click();

  const fila = page.getByRole('listitem').filter({ hasText: tarea });
  await expect(fila).toContainText(etiqueta);
  await expect(page.getByLabel('Nueva tarea')).toHaveValue('');
});

test('filtrar por etiqueta muestra solo sus tareas, también tras recargar', async ({ page }) => {
  const etiqueta = unico('filtro');
  const conEtiqueta = unico('Con etiqueta');
  const sinEtiqueta = unico('Sin etiqueta');
  await page.goto('/');

  await page.getByLabel('Nueva etiqueta').fill(etiqueta);
  await page.getByRole('button', { name: 'Crear etiqueta' }).click();
  await page.getByLabel('Nueva tarea').fill(conEtiqueta);
  await page.getByRole('checkbox', { name: etiqueta }).check();
  await page.getByRole('button', { name: 'Añadir' }).click();
  await expect(page.getByText(conEtiqueta)).toBeVisible();
  await page.getByLabel('Nueva tarea').fill(sinEtiqueta);
  await page.getByRole('button', { name: 'Añadir' }).click();
  await expect(page.getByText(sinEtiqueta)).toBeVisible();

  await page.reload(); // lo que se ve a partir de aquí viene de la base de datos
  await page.getByLabel('Filtrar por etiqueta').selectOption({ label: etiqueta });

  await expect(page.getByText(conEtiqueta)).toBeVisible();
  await expect(page.getByText(sinEtiqueta)).not.toBeVisible();
});

test('muestra un error si se envía sin título', async ({ page }) => {
  await page.goto('/');

  await page.getByRole('button', { name: 'Añadir' }).click();

  await expect(page.getByRole('alert')).toBeVisible();
});
```

Fíjate en que se usan los **mismos localizadores** que en los tests de Testing Library (`getByLabel`, `getByRole`). Buscar elementos por su texto y su función, igual que una persona, hace que los tests sobrevivan a cambios de diseño.

4. **Añade scripts** en `e2e/package.json`:

```json
"test": "playwright test",
"test:ui": "playwright test --ui"
```

### Comprueba que funciona

```bash
npm test          # ejecuta los tests sin ventana
npm run test:ui   # abre una interfaz para ver cada paso del navegador
npx playwright show-report   # informe HTML con los resultados
```

Si un test falla, el informe incluye capturas de pantalla y una traza navegable para ver exactamente qué ocurrió. También puedes generar tests grabando lo que haces en el navegador con `npx playwright codegen http://localhost:4200` ([Codegen](https://playwright.dev/docs/codegen)).

## Paso 9 · Automatizar los tests

> **Rama de este paso: `ci/automation`.** Antes de empezar, créala desde `main`: `git switch main` y después `git switch -c ci/automation`. Trabaja en ella con un commit por herramienta, por ejemplo `ci: añade hooks de Git con Husky y lint-staged`. Al terminar, vuelve a `main`, únela con `git merge --no-ff ci/automation` y sube `main` y la rama (apartado 1.5).

**Qué se hace:** conseguir que los tests se ejecuten solos en tres momentos: mientras programas, antes de cada *commit* y en cada *push* o *merge request* a GitLab.

**Por qué:** un test que hay que acordarse de ejecutar acaba sin ejecutarse. La automatización convierte los tests en una barrera: el código que rompe algo no llega a la rama principal.

| Momento | Herramienta | Qué se ejecuta | Velocidad |
| --- | --- | --- | --- |
| Mientras programas | Vitest en modo *watch* (`npx ng test`) | Tests del frontend afectados por el fichero guardado | Segundos |
| Antes de cada commit | [Husky](https://typicode.github.io/husky/) + [lint-staged](https://github.com/lint-staged/lint-staged) | Lint del contrato y tests de la parte que has tocado | Segundos o pocos minutos |
| En cada push a `main` o merge request | [GitLab CI/CD](https://docs.gitlab.com/ci/) | Todo: contrato, cambios incompatibles, backend, frontend y E2E | Minutos |

### 9.1 Scripts comunes en la raíz

Deja la sección `"scripts"` del `package.json` de la raíz así. Sirven para lanzar cualquier parte desde un único sitio:

```json
"scripts": {
  "contract:lint": "spectral lint contract/openapi.yaml --ruleset contract/.spectral.yaml",
  "contract:mock": "prism mock contract/openapi.yaml --port 4010",
  "test:backend": "cd backend && php artisan test --parallel",
  "test:frontend": "cd frontend && npx ng test --watch=false",
  "test:e2e": "cd e2e && npx playwright test",
  "test": "npm run contract:lint && npm run test:backend && npm run test:frontend"
}
```

Con esto, `npm test` en la raíz ejecuta el lint del contrato y los tests de backend y frontend.

### 9.2 Hooks de Git antes de cada commit (Husky + lint-staged)

Un *hook* es un script que Git ejecuta automáticamente en ciertos momentos. **Husky** facilita instalarlos y compartirlos con el equipo. **lint-staged** ejecuta comandos solo según los ficheros que vas a incluir en el commit, así que si solo tocas el frontend no se lanzan los tests del backend.

1. **Instala e inicializa Husky** en la raíz:

```bash
npm install --save-dev husky lint-staged
npx husky init
```

`husky init` crea la carpeta `.husky/` y añade el script `"prepare": "husky"` al `package.json`. Ese script instala los hooks automáticamente cuando otra persona clona el repositorio y ejecuta `npm install`.

2. **Edita `.husky/pre-commit`** para que solo contenga:

```bash
npx lint-staged
```

3. **Crea `lint-staged.config.mjs`** en la raíz:

```js
export default {
  // Si cambia el contrato: revisarlo con Spectral
  'contract/**/*.{yaml,yml}': () => 'npm run contract:lint',
  // Si cambia PHP del backend: tests del backend
  'backend/**/*.php': () => 'npm run test:backend',
  // Si cambia TypeScript o HTML del frontend: tests del frontend
  'frontend/src/**/*.{ts,html}': () => 'npm run test:frontend',
};
```

La forma `() => 'comando'` hace que el comando se ejecute una vez, sin pasarle la lista de ficheros.

**Comprueba que funciona:** rompe un test a propósito, intenta hacer commit y verás que Git lo rechaza. En una emergencia puedes saltarte el hook con `git commit --no-verify`, pero el pipeline de GitLab volverá a comprobarlo todo.

### 9.2.1 Validar los mensajes de commit (commitlint)

**Qué se hace:** añadir un segundo hook, `commit-msg`, que rechaza cualquier mensaje que no siga Conventional Commits (apartado 1.5).

**Por qué:** una convención que depende de la memoria de cada persona acaba incumpliéndose. Con [commitlint](https://commitlint.js.org/) el formato se comprueba solo, en el momento del commit.

1. **Instala commitlint** en la raíz, con las reglas oficiales de Conventional Commits:

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

2. **Crea `commitlint.config.mjs`** en la raíz. Además de las reglas oficiales, limita los ámbitos a los del proyecto:

```js
export default {
  extends: ['@commitlint/config-conventional'],
  rules: {
    // Ámbitos permitidos (el ámbito sigue siendo opcional)
    'scope-enum': [2, 'always', ['contract', 'backend', 'frontend', 'e2e', 'ci', 'deps']],
  },
};
```

3. **Crea `.husky/commit-msg`** con esta única línea. Créalo desde VS Code, no desde PowerShell: el hook se ejecuta con `sh` y PowerShell puede añadir caracteres invisibles al principio del fichero.

```bash
npx --no -- commitlint --edit $1
```

**Comprueba que funciona:**

```bash
git commit --allow-empty -m "cambios varios"
# ✖ subject may not be empty  ✖ type may not be empty  → commit rechazado

git commit --allow-empty -m "feat(api): prueba"
# ✖ scope must be one of [contract, backend, frontend, e2e, ci, deps]  → rechazado

git commit --allow-empty -m "chore: prueba commitlint"
# ✔ aceptado (bórralo después con: git reset --soft HEAD~1, que deshace el commit sin tocar tus ficheros)
```

Los commits de merge (`Merge branch '…'`) no se validan: commitlint los ignora por defecto.

### 9.3 Integración continua con GitLab CI/CD

**GitLab CI/CD** ejecuta *pipelines* (flujos de trabajo) en servidores de GitLab, los *runners*, cada vez que haces push o abres un merge request. Un pipeline se compone de *stages* (etapas) y cada etapa de *jobs* (trabajos). Cada job se ejecuta dentro de un contenedor Docker creado a partir de la imagen que elijas, y su `script` es la lista de comandos que se ejecutan en él. Todo se define en un único fichero, `.gitlab-ci.yml`, en la raíz del repositorio. Documentación: [Quickstart](https://docs.gitlab.com/ci/quick_start/) · [Referencia de `.gitlab-ci.yml`](https://docs.gitlab.com/ci/yaml/) · [Services](https://docs.gitlab.com/ci/services/) · [Variables predefinidas](https://docs.gitlab.com/ci/variables/predefined_variables/).

Nuestro pipeline tiene cuatro jobs encadenados: primero se valida el **contrato**; si es correcto, se prueban **backend** y **frontend** en paralelo; si ambos pasan, se ejecutan los **E2E**. El diagrama del final de este paso muestra el orden.

> **Antes de empezar (GitLab.com):** los runners compartidos de GitLab.com son gratuitos con un límite mensual de minutos, pero GitLab puede pedirte que **verifiques tu cuenta** (teléfono o tarjeta) antes del primer pipeline. Si un job se queda en *pending* o falla con un aviso de verificación, revisa tu cuenta o **Settings → CI/CD → Runners**. Si usas un GitLab propio, necesitas un runner con el *executor* Docker.

Crea `.gitlab-ci.yml` en la raíz:

```yaml
# Cuándo se crea un pipeline: en cada merge request y en cada push a main
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

stages:
  - contrato
  - tests
  - e2e

# --- Plantillas reutilizables (empiezan por punto: no son jobs) ---------------

# PHP 8.4 con las extensiones que necesita Laravel, más Composer
.php:
  image: php:8.4-cli-bookworm
  before_script:
    - curl -sSLf -o /usr/local/bin/install-php-extensions https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions
    - chmod +x /usr/local/bin/install-php-extensions
    - install-php-extensions pdo_mysql pcov zip @composer

# Un MariaDB temporal solo para el job que lo use
.mariadb:
  services:
    - name: mariadb:11.8
      alias: mariadb                     # nombre con el que el job llega a la base de datos
  variables:                             # el job y el servicio las reciben; tienen prioridad sobre .env
    MARIADB_ALLOW_EMPTY_ROOT_PASSWORD: 'yes'   # root sin contraseña, como en Laragon
    DB_CONNECTION: mariadb
    DB_HOST: mariadb                     # el alias del servicio, no 127.0.0.1
    DB_PORT: '3306'
    DB_USERNAME: root
    DB_PASSWORD: ''

# --- Jobs ------------------------------------------------------------------------

contract:
  stage: contrato
  image: node:lts
  variables:
    GIT_DEPTH: 0                         # historial completo: necesario para comparar con main
  cache:
    key:
      files: [package-lock.json]
    paths: [.npm/]
  script:
    - npm ci --cache .npm --prefer-offline
    - npm run contract:lint
    - |
      if [ "$CI_PIPELINE_SOURCE" = "merge_request_event" ]; then
        echo "Validar los mensajes de commit del merge request (Conventional Commits)"
        npx commitlint --verbose --from "$CI_MERGE_REQUEST_DIFF_BASE_SHA" --to "$CI_COMMIT_SHA"

        echo "Detectar cambios incompatibles respecto a la rama destino"
        git fetch origin "$CI_MERGE_REQUEST_TARGET_BRANCH_NAME"
        if git show FETCH_HEAD:contract/openapi.yaml > /tmp/openapi-base.yaml; then
          curl -fsSL https://raw.githubusercontent.com/oasdiff/oasdiff/main/install.sh | sh
          oasdiff breaking /tmp/openapi-base.yaml contract/openapi.yaml --fail-on ERR
        else
          echo "La rama destino aún no tiene contrato; no hay nada que comparar."
        fi
      fi

backend:
  stage: tests
  needs: [contract]
  extends: [.php, .mariadb]
  variables:
    MARIADB_DATABASE: tareas_test        # el servicio crea esta base de datos al arrancar
    DB_DATABASE: tareas_test
  script:
    - cd backend
    - composer install --no-interaction --prefer-dist
    - cp .env.example .env && php artisan key:generate
    - php artisan test --parallel --coverage --min=80

frontend:
  stage: tests
  needs: [contract]
  image: node:lts
  cache:
    key:
      files: [frontend/package-lock.json]
    paths: [frontend/.npm/]
  script:
    - cd frontend
    - npm ci --cache .npm --prefer-offline
    - echo "Comprobar que el código generado está al día con el contrato"
    - npm run api:generate
    - |
      test -z "$(git status --porcelain src/app/api)" || \
        (echo "Ejecuta 'npm run api:generate' y sube los cambios" && git status src/app/api && exit 1)
    - npx ng test --watch=false
    - npx ng build

e2e:
  stage: e2e
  needs: [backend, frontend]
  extends: [.php, .mariadb]
  variables:
    MARIADB_DATABASE: tareas_e2e
    DB_DATABASE: tareas_e2e
  script:
    - echo "Instalar Node.js LTS en la imagen de PHP"
    - curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
    - apt-get install -y nodejs
    - echo "Preparar backend"
    - cd backend
    - composer install --no-interaction --prefer-dist
    - cp .env.example .env && php artisan key:generate
    - echo "Instalar frontend"
    - cd ../frontend && npm ci
    - echo "Instalar Playwright y ejecutar los E2E"
    - cd ../e2e && npm ci
    - npx playwright install --with-deps chromium
    - npx playwright test
  artifacts:
    when: on_failure                     # solo si los E2E fallan
    paths: [e2e/playwright-report/]
    expire_in: 1 week
```

Qué hace cada parte, en resumen:

- **`workflow: rules`**: cuándo se crea el pipeline. Aquí, en cada merge request y en cada push a `main` (`$CI_DEFAULT_BRANCH`). Los push a otras ramas sin merge request no lanzan pipeline, así no se ejecuta dos veces lo mismo.
- **`stages` y `needs`**: el orden de los jobs. `backend` y `frontend` esperan a `contract`; `e2e` espera a los dos.
- **`image`**: el contenedor en el que corre cada job. `node:lts` trae Node y Git; `php:8.4-cli-bookworm` trae PHP, y la plantilla `.php` le añade `pdo_mysql`, `pcov` (cobertura) y Composer con [install-php-extensions](https://github.com/mlocati/docker-php-extension-installer).
- **`services`**: un MariaDB temporal junto al job. A diferencia de GitHub Actions, el job no lo alcanza en `127.0.0.1` sino por su **alias**, por eso `DB_HOST` vale `mariadb`. GitLab espera a que el puerto 3306 esté abierto antes de ejecutar el `script`.
- **`extends`**: reutiliza las plantillas `.php` y `.mariadb` sin repetirlas. Las `variables` de la plantilla y las del job se combinan.
- **`GIT_DEPTH: 0`**: GitLab clona por defecto solo los últimos commits. commitlint y oasdiff necesitan el historial completo para comparar con la rama destino.
- **`$CI_MERGE_REQUEST_DIFF_BASE_SHA`** y **`$CI_MERGE_REQUEST_TARGET_BRANCH_NAME`**: variables predefinidas de GitLab con el commit donde nace la rama y el nombre de la rama destino (normalmente `main`). Solo existen en los pipelines de merge request; por eso esos pasos van dentro del `if`.
- **`--coverage --min=80`**: falla si los tests cubren menos del 80 % del código del backend. Ajusta el número a tu proyecto.
- **El paso del código generado**: regenera el cliente y falla si hay diferencias. Así nadie puede cambiar el contrato y olvidarse de regenerar.
- **`cache`**: guarda la caché de npm entre pipelines para que `npm ci` sea más rápido.
- **`artifacts`**: si los E2E fallan, guarda el informe HTML de Playwright una semana. Se descarga desde la página del job (**Job artifacts → Download** o **Browse**).

Sube el fichero con commit y push. En **Build → Pipelines** verás la ejecución en directo; dentro de cada merge request, la pestaña **Pipelines** muestra los de esa rama. Si tienes dudas sobre la sintaxis, **Build → Pipeline editor** valida el fichero antes de subirlo.

### 9.4 Detectar cambios incompatibles con oasdiff

**Qué es:** [oasdiff](https://www.oasdiff.com/) compara dos versiones del contrato y lista las diferencias. Con el comando `breaking`, solo muestra los cambios que **romperían a quien ya usa la API**. Código: [github.com/oasdiff/oasdiff](https://github.com/oasdiff/oasdiff).

**Por qué:** algunos cambios parecen inofensivos pero rompen el frontend (o una app móvil ya publicada). oasdiff los detecta en el merge request, antes del merge.

| Cambio en el contrato | ¿Incompatible? | Motivo |
| --- | --- | --- |
| Añadir un endpoint nuevo | No | Nadie lo usaba antes |
| Añadir un campo opcional a una respuesta | No | Los clientes ignoran lo que no conocen |
| Eliminar un campo de una respuesta | **Sí** | El cliente que lo leía deja de funcionar |
| Hacer obligatorio un campo de la petición que era opcional | **Sí** | Las peticiones antiguas empiezan a fallar |
| Cambiar el tipo de un campo (`integer` → `string`) | **Sí** | El cliente lo interpreta mal |
| Eliminar un endpoint | **Sí** | Las llamadas devuelven 404 |

En el pipeline, oasdiff se instala con su script oficial y se ejecuta directamente, sin Docker: en los runners compartidos de GitLab, ejecutar `docker run` dentro de un job requiere configurar *Docker-in-Docker*, y no merece la pena para una sola herramienta.

Para probarlo en local (necesitas Docker), compara tu contrato con el de `main`:

```bash
git show main:contract/openapi.yaml > /tmp/base.yaml
docker run --rm -v /tmp:/base -v "$PWD/contract":/rev tufin/oasdiff \
  breaking /base/base.yaml /rev/openapi.yaml
```

Si un cambio incompatible es necesario, se hace a propósito: se versiona la API (por ejemplo, `/api/v2/...`) o se coordina el despliegue de backend y frontend.

### 9.5 Proteger la rama principal

El último paso convierte el CI en obligatorio. En GitLab se hace en dos pantallas del proyecto (necesitas el rol *Maintainer* u *Owner*).

**1. Proteger `main`: Settings → Repository → Protected branches.** Si `main` ya aparece protegida (GitLab protege la rama por defecto), edítala; si no, pulsa **Add protected branch** y elige `main`:

- **Allowed to merge**: *Maintainers* (o *Developers + Maintainers*, si quieres que todo el equipo pueda hacer merge).
- **Allowed to push and merge**: **No one**. Nadie sube directamente a `main`: todo entra por merge request.
- **Allowed to force push**: desactivado.

**2. Configurar los merge requests: Settings → Merge requests.**

- **Merge method**: **Merge commit**. Crea siempre un commit de merge, igual que `git merge --no-ff`. No elijas *Merge commit with semi-linear history* ni *Fast-forward merge*: exigen un historial lineal y son incompatibles con nuestra norma de `--no-ff`.
- **Merge options**: **desmarca** *Enable "Delete source branch" option by default*. Así la casilla **Delete source branch** aparece sin marcar en cada merge request y las ramas se conservan después del merge (apartado 1.5).
- **Squash commits when merging**: **Do not allow**. Un *squash* juntaría todos los commits de la rama en uno solo y se perderían los ciclos de TDD.
- **Merge checks**: marca **Pipelines must succeed**. Si además quieres que no quede ninguna conversación abierta, marca **All threads must be resolved**.

Pulsa **Save changes**.

Documentación: [Protected branches](https://docs.gitlab.com/user/project/repository/branches/protected/) · [Merge methods](https://docs.gitlab.com/user/project/merge_requests/methods/) · [Require a successful pipeline for merge](https://docs.gitlab.com/user/project/merge_requests/auto_merge/#require-a-successful-pipeline-for-merge).

A partir de aquí, GitLab no deja hacer merge de un merge request mientras algún job del pipeline falle. A diferencia de GitHub, no hay que elegir los jobs uno por uno: la regla se aplica al pipeline entero.

&#91;embedded content: Pipeline de CI · 4 jobs encadenados\]

Si cualquier job falla, los siguientes no se ejecutan y la regla *Pipelines must succeed* impide el merge.

## Paso 10 · Ciclo completo de una funcionalidad nueva

Con todo montado, cada funcionalidad nueva sigue siempre el mismo recorrido. Como ejemplo, imagina que hay que añadir **«marcar una tarea como completada»** (`PATCH /api/tasks/{taskId}`). Gracias a los `$ref`, el contrato de la operación nueva reutiliza casi todo lo que ya existe.

La operación va dentro de `paths`, entre `/api/tasks` y `/api/tasks/{taskId}/labels`:

```yaml
  /api/tasks/{taskId}:
    patch:
      operationId: updateTask
      summary: Actualiza una tarea
      description: Marca la tarea como completada o pendiente y la devuelve con sus etiquetas.
      tags: [Tasks]
      parameters:
        - $ref: '#/components/parameters/TaskId'          # reutilizado
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateTaskRequest'   # el único schema nuevo
            example:
              completed: true
      responses:
        '200':
          description: Tarea actualizada
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskResponse'  # reutilizado: incluye las etiquetas
              example:
                data:
                  id: 1
                  title: Comprar pan
                  completed: true
                  created_at: '2026-12-01T10:00:00Z'
                  labels:
                    - { id: 1, name: casa }
        '404':
          $ref: '#/components/responses/NotFound'          # reutilizado
        '422':
          $ref: '#/components/responses/ValidationError'   # reutilizado
```

El schema nuevo va en `components.schemas`, junto a los otros de petición (por ejemplo, después de `SyncTaskLabelsRequest`). `completed` es obligatorio porque es lo único que cambia esta operación:

```yaml
    UpdateTaskRequest:
      type: object
      required: [completed]
      properties:
        completed:
          type: boolean
```

No pegues los dos bloques seguidos al final del fichero: cada uno va en su sección y con su sangría (2 espacios la ruta, 4 el schema). Si falta el schema, `npm run contract:lint` da el error `invalid-ref`; si falta `description`, el aviso `operation-description`.

Cada parte del trabajo va en **su propia rama**. La rama del contrato es la de la funcionalidad: se sube la primera y su merge request se abre enseguida, **aunque el pipeline salga en rojo**. Las demás ramas salen de ella y se unen a ella con `--no-ff`; con cada push, el merge request se actualiza solo y el pipeline se vuelve a ejecutar. Cuando todo está en verde, el merge request se une a `main` (apartado 1.5). Copia esta lista en una *issue* y ve marcando los pasos.

**1. Contrato (rama `feat/contract-update-task`)**

- [ ] Crear la rama desde `main` actualizado: `git switch main && git pull && git switch -c feat/contract-update-task`.
- [ ] Añadir la operación `PATCH /api/tasks/{taskId}` al contrato y el schema `UpdateTaskRequest` en `components/schemas`.
- [ ] `npm run contract:lint` sin errores (la regla `schema-con-ref` comprueba que no hay schemas en línea).
- [ ] Commit: `feat(contract): añade la actualización de tareas`.
- [ ] Subir la rama: `git push -u origin feat/contract-update-task`.
- [ ] Abrir el merge request hacia `main` (con el enlace que muestra `git push` en la terminal, o con **Create merge request** en GitLab), para que backend y frontend revisen el contrato. **No se une todavía.**
- [ ] Revisar el pipeline del merge request. Este es el resultado esperado:

| Job | Resultado | Motivo |
| --- | --- | --- |
| `contract` | ✔ | El lint y los mensajes de commit son correctos, y oasdiff no ve cambios incompatibles: añadir una operación no rompe a nadie |
| `backend` (Pest) | ✖ | `ContractCoverageTest`: `Failed asserting that a traversable contains 'PATCH /api/tasks/{}'`. El contrato tiene una operación sin ruta en Laravel |
| `frontend` (Vitest) | ✖ | `Ejecuta 'npm run api:generate' y sube los cambios`: el cliente generado no está al día con el contrato |
| `e2e` (Playwright) | No se ejecuta | Espera a que backend y frontend pasen |

Es justo lo que tiene que pasar: el pipeline no deja llegar a `main` un contrato que el código todavía no cumple. Los fallos son la lista de lo que falta, y los bloques siguientes los resuelven uno a uno **en este mismo merge request**, sin abrir otro.

**2. Generación (rama `build/frontend-update-task-client`, desde la del contrato)**

- [ ] Crear la rama: `git switch feat/contract-update-task && git switch -c build/frontend-update-task-client`.
- [ ] `npm run api:generate` en `frontend/`: aparece `updateTask()` en `TasksService` y su handler en los mocks.
- [ ] Commit: `build(frontend): regenera el cliente con updateTask`.
- [ ] Unirla a la rama del contrato y subir: `git switch feat/contract-update-task && git merge --no-ff build/frontend-update-task-client && git push`.
- [ ] En el merge request, el job **`frontend`** pasa a verde. **`backend`** sigue en rojo: falta el endpoint.
- [ ] Ya se puede trabajar contra Prism: `npm run contract:mock`.

**3. Backend con TDD (rama `feat/backend-update-task`, desde la del contrato, en paralelo con el frontend)**

- [ ] Crear la rama: `git switch feat/contract-update-task && git switch -c feat/backend-update-task`.
- [ ] 🔴 Test de endpoint: completa una tarea, devuelve 200 con sus etiquetas y cumple el contrato (`toMatchContract('/api/tasks/{taskId}', 'patch')`).
- [ ] 🔴 Tests de error: 404 con un id inexistente y 422 con datos no válidos.
- [ ] 🟢 Form Request, Action `UpdateTask` (que devuelve la tarea con `load('labels')`), método en el controlador y ruta. Commit: `feat(backend): permite marcar una tarea como completada`.
- [ ] 🔵 Refactor; el test de cobertura del contrato también pasa. Si hay cambios, commit `refactor(backend): …`.
- [ ] Unirla a la rama del contrato y subir: `git switch feat/contract-update-task && git merge --no-ff feat/backend-update-task && git push`. El job **`backend`** pasa a verde y, con él, se ejecuta **`e2e`**.

**4. Frontend con TDD (rama `feat/frontend-update-task`, desde la del contrato, en paralelo con el backend)**

- [ ] Crear la rama después del bloque 2, para que tenga el cliente generado: `git switch feat/contract-update-task && git switch -c feat/frontend-update-task`.
- [ ] 🔴 Test del *store*: `toggle(id)` llama a la API y actualiza la tarea en la lista.
- [ ] 🔴 Test del componente: al pulsar la casilla de una tarea, aparece tachada.
- [ ] 🟢 Implementación en el *store*, en `TaskListComponent` (un `output`) y en la página. Commit: `feat(frontend): permite completar una tarea desde la lista`.
- [ ] 🔵 Refactor.
- [ ] Unirla a la rama del contrato y subir: `git switch feat/contract-update-task && git merge --no-ff feat/frontend-update-task && git push`.

**5. E2E y entrega (rama `test/e2e-update-task`, desde la del contrato con backend y frontend ya unidos)**

- [ ] Crear la rama: `git switch feat/contract-update-task && git switch -c test/e2e-update-task`.
- [ ] Un test de Playwright para el flujo: crear una tarea, completarla y comprobar que sigue completada al recargar. Commit: `test(e2e): comprueba que una tarea completada sigue así al recargar`.
- [ ] `npm test` en la raíz, en verde.
- [ ] Unirla a la rama del contrato y subir: `git switch feat/contract-update-task && git merge --no-ff test/e2e-update-task && git push`.
- [ ] En el merge request, los cuatro jobs del pipeline en verde (incluida la validación de los mensajes de commit); oasdiff no detecta cambios incompatibles.
- [ ] Revisión del merge request y merge con **Merge** (método *Merge commit*), con **Delete source branch** desmarcada. Después, actualiza tu copia: `git switch main && git pull`.

**Ejercicio para practicar la relación m:n:** el contrato y el backend ya tienen `PUT /api/tasks/{taskId}/labels`, pero la interfaz no lo usa. Añade con TDD la edición de las etiquetas de una tarea existente: un test del *store* para `syncLabels(taskId, labelIds)` que llame a `syncTaskLabels()`, un test de la página y un test E2E.

### Reglas de oro

1. **El contrato va primero, siempre.** Si al programar descubres que hace falta un cambio en la API, se cambia primero el contrato y después el código.
2. **Ningún código sin un test en rojo antes.** Si no puedes escribir el test, todavía no sabes qué tiene que hacer el código.
3. **Pasos pequeños.** Un test, el código mínimo, verde y commit. Ciclos de minutos, no de horas.
4. **El código generado no se toca.** Se regenera.
5. **Si el CI está en rojo, arreglarlo es lo primero.** Un CI que todo el mundo ignora no protege nada.
6. **Una rama por cambio, commits convencionales y merge `--no-ff`.** Nada se hace directamente en `main`, cada mensaje dice qué tipo de cambio es y dónde, y las ramas terminadas se conservan como registro.

## Glosario

| Término | Significado |
| --- | --- |
| API | Conjunto de URLs que el frontend llama para leer o guardar datos en el backend |
| Contrato | Fichero OpenAPI que describe la API con exactitud; la fuente de verdad |
| Endpoint / operación | Una URL con un método HTTP concreto, por ejemplo `POST /api/tasks` |
| Mock | Imitación de algo real (aquí, de la API) que se usa para probar o desarrollar sin depender de ello |
| Handler (MSW) | Función que decide qué respuesta simulada devolver a una petición |
| Linter | Programa que revisa un fichero en busca de errores y malas prácticas sin ejecutarlo |
| Test unitario | Prueba una pieza aislada, sin base de datos ni red. Muy rápido |
| Test de feature / integración | Prueba varias piezas juntas, como un endpoint completo con base de datos |
| Test E2E | Prueba la aplicación entera en un navegador real, como un usuario |
| Fixture | Datos de prueba preparados y reutilizables |
| Factory (Laravel) | Clase que crea registros de prueba en la base de datos con datos inventados |
| Signal (Angular) | Valor reactivo: cuando cambia, la vista que lo usa se actualiza sola |
| Store | Clase que guarda el estado de una funcionalidad y habla con la API |
| CI (integración continua) | Ejecución automática de los tests en un servidor con cada cambio |
| Hook de Git | Script que Git ejecuta automáticamente, por ejemplo antes de un commit |
| Conventional Commits | Especificación para escribir los mensajes de commit con un formato fijo: `tipo(ámbito): descripción` |
| Rama (branch) | Línea de trabajo separada de `main`, donde se hace un cambio sin afectar al resto hasta unirlo |
| Merge sin fast-forward (`--no-ff`) | Unión de una rama que crea siempre un commit de merge, de modo que la rama queda visible en el historial |
| Breaking change | Cambio incompatible: rompe a quien ya usaba la API |
| Merge request (MR) | Propuesta de cambios para revisar antes de unirlos a la rama principal. Es el nombre que usa GitLab para lo que GitHub llama *pull request* |
| Pipeline | Conjunto de jobs que GitLab CI/CD ejecuta con cada cambio, definido en `.gitlab-ci.yml` |
| Runner | Servidor que ejecuta los jobs de un pipeline |
| Relación muchos a muchos (m:n) | Relación en la que cada elemento de un lado puede estar unido a varios del otro: una tarea tiene varias etiquetas y una etiqueta está en varias tareas |
| Tabla pivote | Tabla intermedia que guarda una relación m:n, con una fila por cada pareja relacionada (aquí, `label_task`) |
| `$ref` | Referencia dentro del contrato a algo definido en otro sitio, normalmente en `components` |
| Subrecurso | Recurso que cuelga de otro en la URL, como las etiquetas de una tarea: `/api/tasks/{taskId}/labels` |
| Problema N+1 | Hacer una consulta a la base de datos por cada fila de una lista, en lugar de una sola para todas |
| Eager loading | Cargar las relaciones de todos los registros de golpe con `with()`, para evitar el problema N+1 |

## Problemas frecuentes

| Síntoma | Causa probable | Solución |
| --- | --- | --- |
| `toMatchContract` falla con *"required property…"* | El Resource no devuelve un campo que el contrato marca como obligatorio | Añade el campo al Resource o, si el contrato estaba mal, corrige el contrato primero |
| `toMatchContract` falla con *"additional properties…"* | El Resource devuelve un campo que no está en el contrato | Quítalo del Resource o documéntalo en el contrato |
| Fallo de validación en `created_at` | La fecha no está en formato ISO 8601 | Usa `->toIso8601ZuluString()` en el Resource |
| `completed` llega como `0`/`1` en vez de `true`/`false` | Falta el *cast* en el modelo | Añade `'completed' => 'boolean'` en `casts()` |
| Pest: *"Call to undefined method … factory()"* o factory no encontrada | El modelo no está en `app/Models` | Añade el método `newFactory()` al modelo (Paso 6.2) |
| Vitest: *"\[MSW\] Error: intercepted a request without a matching request handler"* | El test hace una petición que ningún handler simula | Añade un `server.use(...)` para esa URL, o regenera los mocks con orval |
| Vitest: `toBeInTheDocument is not a function` | No se carga `test-setup.ts` | Revisa `setupFiles` en `angular.json` (Paso 7.1) |
| Vitest no encuentra un texto que debería aparecer tras una petición | Se usa `getBy…`, que no espera | Usa `await screen.findBy…`, que espera a que aparezca |
| Error de URL relativa en los tests (*"Invalid URL"*) | Se activó `withFetch()` en `provideHttpClient` dentro de los tests | En los tests usa `provideHttpClient()` sin `withFetch()` |
| Angular: error 404 o CORS al llamar a `/api` | El proxy no está configurado o no apunta al servidor correcto | Revisa `proxy.conf.json` / `proxy.mock.json` y reinicia `ng serve` |
| Prism responde 422 a peticiones que parecen correctas | La petición no cumple el contrato | Lee el detalle que muestra la terminal de Prism; suele indicar el campo |
| CI: falla *"Ejecuta 'npm run api:generate'…"* | Has cambiado el contrato sin regenerar | Ejecuta `npm run api:generate` en `frontend/`, haz commit y push |
| CI: oasdiff falla | El cambio del contrato es incompatible | Haz el cambio compatible (campo opcional, endpoint nuevo) o versiona la API |
| GitLab: el pipeline se queda en *pending* o pide verificar la cuenta | No hay runners disponibles o la cuenta de GitLab.com no está verificada | Verifica la cuenta o revisa **Settings → CI/CD → Runners** (apartado 9.3) |
| GitLab: el job `backend` o `e2e` falla con *"SQLSTATE[HY000] [2002] Connection refused"* | El job busca MariaDB en `127.0.0.1` | En GitLab el servicio se alcanza por su alias: `DB_HOST: mariadb` (apartado 9.3) |
| GitLab: commitlint falla con *"Unknown revision"* o *"bad object"* | El job no tiene el historial completo | Comprueba que el job `contract` tiene `GIT_DEPTH: 0` |
| GitLab: no aparece el botón **Merge** | El pipeline aún no ha terminado o ha fallado (*Pipelines must succeed*), o tu rol no está en *Allowed to merge* | Espera al pipeline o arréglalo; revisa **Settings → Repository → Protected branches** (apartado 9.5) |
| GitLab: el merge deja el historial lineal, sin commit de merge | El método de merge es *Fast-forward* o *semi-linear* | En **Settings → Merge requests**, elige **Merge commit** (apartado 9.5) |
| Playwright: *"Timed out waiting for webServer"* | Backend o frontend no arrancan | Ejecuta a mano el comando de `webServer` para ver el error real |
| commitlint: *"subject may not be empty"* o *"type may not be empty"* | El mensaje no sigue el formato `tipo(ámbito): descripción` | Reescríbelo, por ejemplo `fix(backend): corrige el orden de las etiquetas` (apartado 1.5) |
| commitlint: *"scope must be one of […]"* | El ámbito no es uno de los del proyecto | Usa `contract`, `backend`, `frontend`, `e2e`, `ci` o `deps`, u omite el ámbito |
| commitlint: *"subject must not be sentence-case…"* | La descripción empieza por mayúscula | Escríbela en minúscula: `feat(backend): añade…` |
| `git pull` falla con *"Not possible to fast-forward"* | Hay commits en tu `main` local que no están en GitLab (se hizo algo directamente en `main`) | Lleva esos commits a una rama (`git switch -c fix/…`), devuelve `main` a su estado remoto (`git switch main` y `git reset --hard origin/main`) y une la rama con un merge request |
| Se ha borrado una rama por error | Se ejecutó `git branch -d` o se hizo el merge con **Delete source branch** marcada | Si sigue en tu equipo o en el de otra persona: súbela de nuevo con `git push -u origin feat/…`. Si no, busca su último commit en `git reflog` (o en el merge request, pestaña **Commits**) y recréala con `git branch feat/… <commit>` |
| El historial no muestra el commit de merge de una rama | Se hizo `git merge` sin `--no-ff` y sin la configuración `merge.ff false` | Ejecuta `git config merge.ff false` en el repositorio (apartado 1.6) |
| El commit tarda mucho | Los hooks ejecutan muchos tests | Normal al principio; si molesta, deja en el hook solo los tests unitarios y el resto en CI |
| *"SQLSTATE[HY000] [2002] No se puede establecer una conexión…"* | MariaDB no está arrancado | En Laragon, pulsa **Start All** |
| *"SQLSTATE[HY000] [1049] Unknown database 'tareas'"* | La base de datos no existe | Créala con el comando del Paso 0 |
| *"SQLSTATE[HY000] [1045] Access denied for user 'root'"* | La contraseña de `.env` no coincide con la de MariaDB | En Laragon, `root` no tiene contraseña: deja `DB_PASSWORD=` vacío |
| *"could not find driver"* | Falta la extensión `pdo_mysql` de PHP | Actívala en `php.ini` (en Laragon: **Menú → PHP → Extensions → pdo_mysql**) |
| *"errno: 150 Foreign key constraint is incorrectly formed"* | La migración de `label_task` se ejecuta antes que la de `tasks` o `labels` | Cambia la fecha del fichero de la pivote para que sea la última (Paso 6.2) |
| Tus datos de desarrollo desaparecen al pasar los tests | `phpunit.xml` o Playwright apuntan a `tareas` | Pest debe usar `tareas_test` (Paso 6.1) y Playwright `tareas_e2e` (Paso 8); para tu `php artisan serve` antes de los E2E |
| Spectral: `invalid-ref` | Un `$ref` apunta a algo que no existe (errata o mayúsculas) | Corrige la ruta: debe coincidir exactamente con el nombre definido en `components` |
| Spectral: `schema-con-ref` | Un schema de petición o respuesta está escrito en línea | Muévelo a `components/schemas` y sustitúyelo por un `$ref` |
| Pest: `LazyLoadingViolationException` | Se leen las etiquetas de varias tareas sin haberlas cargado antes (N+1) | Añade `with('labels')` a la consulta o `load('labels')` al modelo |
| Error de clave foránea o *"no such table"* al migrar | La migración de `label_task` se ejecuta antes que las de `tasks` o `labels` | Cambia la fecha del nombre del fichero de la pivote para que sea la última |
| *"UNIQUE constraint failed: label_task…"* | Se ha llamado a `attach()` con una etiqueta que la tarea ya tenía | Usa `sync()` o `syncWithoutDetaching()` (Paso 6.7) |
| `toMatchContract` falla en un 404 con *"additional properties"* | El schema del error tiene `additionalProperties: false` y Laravel, en modo debug, añade `exception`, `trace`… | Deja `ErrorMessage` sin esa restricción (Paso 2.6) |
| `labels` llega vacío aunque la tarea tiene etiquetas | La pivote tiene otro nombre o columnas distintas de las que espera Laravel | Llama a la tabla `label_task` o indícala en `belongsToMany(Label::class, 'nombre')` |

## Recursos oficiales

**Fundamentos**

- [OpenAPI Initiative](https://www.openapis.org/) · [Especificación 3.1](https://spec.openapis.org/oas/v3.1.0) · [Learn OpenAPI](https://learn.openapis.org/)
- [Laravel](https://laravel.com/docs) · [Testing](https://laravel.com/docs/testing) · [HTTP Tests](https://laravel.com/docs/http-tests) · [Eloquent API Resources](https://laravel.com/docs/eloquent-resources) · [Validation](https://laravel.com/docs/validation)
- [Angular](https://angular.dev/) · [Signals](https://angular.dev/guide/signals) · [Testing](https://angular.dev/guide/testing) · [Style guide](https://angular.dev/style-guide)

**Contrato**

- [Spectral](https://docs.stoplight.io/docs/spectral/674b27b261c3c-overview) · [Prism](https://docs.stoplight.io/docs/prism/674b27b261c3c-prism-overview) · [orval](https://orval.dev/) · [oasdiff](https://www.oasdiff.com/) · [Redocly CLI](https://redocly.com/docs/cli) · [Swagger Editor](https://editor.swagger.io/)

**Testing**

- [Pest](https://pestphp.com/) · [openapi-httpfoundation-testing](https://github.com/osteel/openapi-httpfoundation-testing)
- [Vitest](https://vitest.dev/) · [Testing Library](https://testing-library.com/) · [MSW](https://mswjs.io/) · [Playwright](https://playwright.dev/)

**Automatización**

- [Husky](https://typicode.github.io/husky/) · [lint-staged](https://github.com/lint-staged/lint-staged) · [GitLab CI/CD](https://docs.gitlab.com/ci/) · [Referencia de `.gitlab-ci.yml`](https://docs.gitlab.com/ci/yaml/) · [Protected branches](https://docs.gitlab.com/user/project/repository/branches/protected/)

**Para profundizar**

- *Test-Driven Development: By Example*, Kent Beck: el libro original de TDD.
- [Martin Fowler – Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html): cómo repartir tests unitarios, de integración y E2E.
- [Testing Library – Guiding Principles](https://testing-library.com/docs/guiding-principles): por qué probar lo que ve el usuario.
