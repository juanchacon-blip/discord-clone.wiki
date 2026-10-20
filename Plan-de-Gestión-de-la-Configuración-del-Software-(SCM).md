# Plan de Gestión de la Configuración del Software (SCM)

**Proyecto:** Discord Clone (chat con canales, tiempo real y autenticación con Auth0)


---

## 1. Propósito y alcance

Este documento define cómo se identifican, controlan, registran y auditan los elementos de configuración del proyecto, desde el código fuente hasta el despliegue. Su objetivo es que cualquier integrante pueda reproducir el mismo software en otra máquina, saber qué cambió, quién lo cambió y por qué, y recuperar una versión estable en cualquier momento.

Aplica a todo el contenido del repositorio y a la configuración de los servicios externos que usa el sistema (Auth0, Neon y Render).

## 2. Herramientas

| Función | Herramienta |
|---|---|
| Control de versiones | Git |
| Repositorio remoto y revisión de código | GitHub (pull requests) |
| Gestión de tareas y sprints | GitHub Projects (issues) |
| Gestión de dependencias | npm, con `package-lock.json` |
| Entorno reproducible | Docker (`Dockerfile`, `docker-compose.yml`) |
| Migraciones de base de datos | Prisma Migrate |
| Autenticación | Auth0 |
| Base de datos en producción | Neon (PostgreSQL) |
| Despliegue | Render |

## 3. Roles y responsabilidades

| Rol | Responsabilidad | Responsable |
|---|---|---|
| Gestor de configuración | Mantiene la rama `main`, crea las versiones (tags) y audita el repositorio | [nombre] |
| Desarrolladores | Crean ramas, hacen commits y abren pull requests | [nombres] |
| Revisor | Revisa los pull requests antes del merge | [nombre] |
| Responsable de despliegue | Mantiene las variables de entorno y el servicio en Render | [nombre] |

## 4. Identificación de los elementos de configuración (CI)

### 4.1 Estructura del repositorio

```
discord-clone/
├── backend/                  # API y WebSocket (NestJS)
│   ├── src/
│   │   ├── auth/             # Validación de tokens de Auth0
│   │   ├── channels/         # Canales, mensajes y gateway de Socket.IO
│   │   ├── prisma/           # Servicio de acceso a la base de datos
│   │   ├── cors.ts
│   │   └── main.ts
│   ├── prisma/
│   │   ├── schema.prisma     # Esquema de la base de datos
│   │   └── migrations/       # Historial de migraciones
│   ├── package.json
│   └── package-lock.json
├── frontend/                 # Interfaz (React + Vite)
│   ├── src/
│   │   ├── components/
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── package.json
│   └── package-lock.json
├── Dockerfile                # Imagen de producción (backend + frontend compilado)
├── docker-compose.yml        # Base de datos local
├── LEEME.txt                 # Guía de ejecución y despliegue
└── .gitignore
```

### 4.2 Lista de elementos controlados

| ID | Elemento | Ubicación | Tipo |
|---|---|---|---|
| CI-01 | Código fuente del backend | `backend/src/` | Código |
| CI-02 | Código fuente del frontend | `frontend/src/` | Código |
| CI-03 | Esquema y migraciones de la base de datos | `backend/prisma/` | Base de datos |
| CI-04 | Dependencias y versiones exactas | `package.json`, `package-lock.json` | Configuración |
| CI-05 | Imagen de despliegue | `Dockerfile` | Infraestructura |
| CI-06 | Base de datos local | `docker-compose.yml` | Infraestructura |
| CI-07 | Plantillas de variables de entorno | `.env.example` (backend y frontend) | Configuración |
| CI-08 | Guía de uso y despliegue | `LEEME.txt` | Documentación |
| CI-09 | Documentación del proyecto | Wiki del repositorio | Documentación |

### 4.3 Elementos que no se versionan

Estos elementos están en el `.gitignore` y nunca deben subirse al repositorio:

| Elemento | Motivo |
|---|---|
| `.env` (backend y frontend) | Contienen credenciales y datos de conexión |
| `node_modules/` | Se regenera con `npm ci`; pesa cientos de MB y contiene binarios específicos del sistema operativo |
| `dist/` | Se genera al compilar |
| Respaldos de la base de datos (`*.sql`) | Contienen los mensajes de los usuarios |

## 5. Control de versiones

### 5.1 Estrategia de ramas

| Rama | Propósito | Reglas |
|---|---|---|
| `main` | Versión estable y desplegable | Solo recibe cambios mediante pull request. No se hacen commits directos |
| `feature/<nombre>` | Desarrollo de una funcionalidad | Se crea desde `main` y se elimina después del merge |
| `fix/<nombre>` | Corrección de errores | Mismo flujo que `feature` |

Ejemplo real: la rama `feature/chat-canales-auth0` agregó los canales, el tiempo real y el inicio de sesión con Auth0.

### 5.2 Convención de commits

Formato: `tipo(alcance): descripción breve en infinitivo`

| Tipo | Uso |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de un error |
| `chore` | Tareas de mantenimiento, configuración o despliegue |
| `docs` | Cambios en la documentación |
| `refactor` | Reorganización de código sin cambiar su comportamiento |

Ejemplos:
```
feat(backend): canales, websockets y autenticacion con Auth0
feat(frontend): chat con canales y login con Auth0
chore: Dockerfile y documentacion de despliegue
```

Cada commit debe ser pequeño, tener un propósito único y dejar el proyecto en un estado funcional.

## 6. Control de cambios

### 6.1 Flujo de un cambio

```
Issue  →  Rama  →  Commits  →  Pull request  →  Revisión  →  Merge a main  →  Despliegue
```

1. **Issue:** se registra la necesidad en GitHub Projects y se asigna a un sprint.
2. **Rama:** se crea `feature/...` o `fix/...` desde `main` actualizado.
3. **Commits:** se desarrolla siguiendo la convención de la sección 5.2.
4. **Pull request:** se abre hacia `main`, con descripción y enlace a la issue (`Closes #N`).
5. **Revisión:** otro integrante revisa los cambios y aprueba o solicita ajustes.
6. **Merge:** solo con la revisión aprobada y sin conflictos.
7. **Despliegue:** Render publica la nueva versión desde `main`.

### 6.2 Lista de verificación para un pull request

- [ ] La rama parte de un `main` actualizado y no tiene conflictos
- [ ] En *Files changed* no hay credenciales, archivos `.env`, respaldos ni `node_modules`
- [ ] Si cambió el esquema de la base de datos, incluye su migración
- [ ] Si agregó variables de entorno, se actualizó el `.env.example`
- [ ] Si agregó dependencias, se actualizó el `package-lock.json`
- [ ] El proyecto compila (`npm run build` en backend y frontend)
- [ ] La documentación afectada está actualizada
- [ ] La issue relacionada está enlazada

### 6.3 Gestión de conflictos

Antes de abrir el pull request, la rama se actualiza con `main`. Si hay conflictos, los resuelve el autor del cambio, que es quien conoce su intención. Nunca se usa `git push --force` sobre `main`.

## 7. Gestión de versiones y líneas base

Se usa versionado semántico: `vMAYOR.MENOR.PARCHE`.

| Parte | Cuándo aumenta |
|---|---|
| MAYOR | Cambios incompatibles con versiones anteriores |
| MENOR | Nueva funcionalidad compatible |
| PARCHE | Correcciones de errores |

| Versión | Descripción | Fecha |
|---|---|---|
| `v0.6.0` | Línea base del Avance 2: canales, chat en tiempo real, inicio de sesión con Auth0 y despliegue | [fecha] |

Para crear una versión:
```bash
git switch main
git pull
git tag -a v0.6.0 -m "Avance 2: canales, tiempo real y Auth0"
git push origin v0.6.0
```

Cada tag funciona como una línea base: se puede volver a ella en cualquier momento con `git checkout v0.6.0`.

## 8. Gestión de entornos y secretos

### 8.1 Entornos

| Entorno | Base de datos | Dónde corre |
|---|---|---|
| Desarrollo | PostgreSQL en Docker (`docker-compose.yml`) | Máquina del desarrollador |
| Producción | Neon (PostgreSQL) | Render |

### 8.2 Variables de entorno

Las credenciales nunca están en el código. Se leen de variables de entorno, y el repositorio solo incluye plantillas (`.env.example`) sin valores reales.

| Variable | Dónde se usa | Descripción |
|---|---|---|
| `DATABASE_URL` | Backend | Cadena de conexión a PostgreSQL |
| `FRONTEND_URL` | Backend | Orígenes permitidos por CORS (opcional) |
| `AUTH0_DOMAIN` | Backend | Dominio del tenant de Auth0 |
| `AUTH0_AUDIENCE` | Backend | Identificador de la API en Auth0 |
| `VITE_AUTH0_DOMAIN` | Frontend (compilación) | Dominio del tenant de Auth0 |
| `VITE_AUTH0_CLIENT_ID` | Frontend (compilación) | Identificador público de la aplicación |
| `VITE_AUTH0_AUDIENCE` | Frontend (compilación) | Identificador de la API en Auth0 |
| `PORT` | Backend | Puerto del servidor (lo asigna Render) |

En producción, estas variables se configuran en el panel de Render, no en archivos.

### 8.3 Reglas

- Ningún `.env` se sube al repositorio.
- Si una credencial se filtra, se considera comprometida y se **rota** de inmediato en el servicio correspondiente.
- El `Client Secret` de Auth0 no se usa en esta aplicación y no debe guardarse en ningún archivo.

## 9. Construcción y despliegue

### 9.1 Construcción reproducible

- `npm ci` instala exactamente las versiones del `package-lock.json`.
- El `Dockerfile` compila el frontend, compila el backend y genera una sola imagen que sirve ambos.
- Las migraciones se aplican con `npx prisma migrate deploy` al iniciar el servicio.

### 9.2 Despliegue

1. El cambio se integra en `main` mediante pull request.
2. Render detecta el cambio, construye la imagen desde el `Dockerfile` y publica el servicio.
3. Al arrancar, se aplican las migraciones pendientes en Neon.
4. URL de producción: [URL de Render].

### 9.3 Reversión

Si una versión falla, se redespliega la anterior desde el panel de Render, o se revierte el cambio en `main` con `git revert` mediante un nuevo pull request. No se reescribe el historial.

## 10. Respaldos y recuperación

| Qué | Cómo se respalda | Recuperación |
|---|---|---|
| Código | Repositorio remoto en GitHub, con historial completo y tags | `git clone` y `git checkout <tag>` |
| Base de datos de producción | Servicio gestionado en Neon | Restauración desde el panel de Neon |
| Base de datos local | `pg_dump` manual | `psql -f respaldo.sql` |
| Configuración de Auth0 | Documentada en la wiki | Recreación manual siguiendo la guía |

## 11. Auditoría y registro de estado

- El historial de commits y de pull requests es el registro oficial de quién cambió qué y cuándo.
- Antes de cada entrega se verifica que `main` compile, que no haya secretos en el repositorio y que la versión desplegada coincida con el último tag.
- El tablero de GitHub Projects refleja el estado real de las tareas de cada sprint.

## 12. Anexo: comandos de uso frecuente

```bash
# Empezar una funcionalidad
git switch main
git pull
git switch -c feature/nombre-corto

# Guardar el trabajo
git status
git add <carpeta-o-archivo>
git commit -m "feat(alcance): descripcion"

# Subir y abrir el pull request
git push -u origin feature/nombre-corto

# Después del merge
git switch main
git pull
git branch -d feature/nombre-corto

# Instalar las dependencias en una máquina nueva
cd backend  && npm ci
cd ../frontend && npm ci
```
