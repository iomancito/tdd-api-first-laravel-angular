# Plantilla: TDD + API First con Laravel y Angular

Punto de partida del tutorial [Manual: TDD + API First con Laravel y Angular](<Manual TDD + API First con Laravel y Angular.md>) (o de su [versión para GitLab](<Manual TDD + API First con Laravel y Angular (GitLab).md>)). Con esta plantilla tienes hecho el **Paso 1** del manual y puedes empezar directamente por el **Paso 2: Diseñar el contrato OpenAPI**.

## Qué contiene

| Carpeta | Contenido |
| --- | --- |
| `backend/` | Laravel 13 con Pest y rutas de API (`php artisan install:api`), configurado para MariaDB |
| `frontend/` | Angular 22 con Vitest como ejecutor de tests |
| `contract/` | Vacía: aquí irá el contrato OpenAPI (Paso 2) |
| `e2e/` | Vacía: aquí irán los tests de Playwright (Paso 8) |
| `Manual TDD + API First con Laravel y Angular.md` | El tutorial completo, con el repositorio en GitHub (GitHub Actions) |
| `Manual TDD + API First con Laravel y Angular (GitLab).md` | El mismo tutorial, con el repositorio en GitLab (GitLab CI/CD) |

## Requisitos

Los del **Paso 0** del manual: Git, PHP 8.3 o superior, Composer 2, Node.js LTS, la CLI de Angular (`npm install -g @angular/cli`) y MariaDB 11 con el usuario `root` sin contraseña (por ejemplo, el de [Laragon](https://laragon.org/) en Windows).

## Cómo empezar

1. **Crea tu copia.** En GitHub, pulsa **Use this template → Create a new repository** y clona tu repositorio nuevo. También puedes clonar esta plantilla directamente:

   ```bash
   git clone <url-de-tu-repositorio> tareas-app
   cd tareas-app
   ```

2. **Aplica las normas de Git del proyecto** (apartado 1.5 del manual). Esta configuración es local y no viaja con el repositorio, así que cada persona debe ejecutarla:

   ```bash
   git config merge.ff false
   git config pull.ff only
   ```

3. **Crea las tres bases de datos** en MariaDB (Paso 0 del manual):

   ```sql
   CREATE DATABASE IF NOT EXISTS tareas      CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE DATABASE IF NOT EXISTS tareas_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE DATABASE IF NOT EXISTS tareas_e2e  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

4. **Prepara el backend.** `.env.example` ya apunta a MariaDB (`tareas`, usuario `root`, sin contraseña). Si tu MariaDB usa otros datos, cámbialos en `.env`.

   ```bash
   cd backend
   composer install
   cp .env.example .env          # en PowerShell: Copy-Item .env.example .env
   php artisan key:generate
   php artisan migrate
   php artisan test              # debe salir en verde
   cd ..
   ```

5. **Prepara el frontend:**

   ```bash
   cd frontend
   npm install
   npx ng test --watch=false     # debe salir en verde
   cd ..
   ```

6. **Sigue el manual desde el Paso 2**, cada cambio en su propia rama:

   ```bash
   git switch -c feat/contract-tasks-labels
   ```

## Convenciones

- Mensajes de commit según [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/#specification): `feat(contract): …`, `fix(backend): …`, `test(e2e): …`.
- Cada cambio en su propia rama (`<tipo>/<descripción>`), unida a `main` con `git merge --no-ff`. Las ramas no se borran: se conservan en local y en GitHub como registro de los cambios.
- Todos los ficheros de texto usan finales de línea LF (`.gitattributes`).

Los detalles están en el apartado 1.5 del manual.

## Licencia

[MIT](LICENSE): puedes usar, copiar, modificar y distribuir esta plantilla libremente, manteniendo el aviso de copyright.
