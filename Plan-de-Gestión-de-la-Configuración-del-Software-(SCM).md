<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plan de Gestión de la Configuración del Software (SCM)</h1>
<p><strong>Proyecto:</strong> Discord Clone (chat con canales, tiempo real y autenticación con Auth0)
<strong>Repositorio:</strong> https://github.com/juanchacon-blip/discord-clone
<strong>Equipo:</strong> [nombres de los integrantes]
<strong>Versión del documento:</strong> 1.0
<strong>Fecha:</strong> [fecha]</p>
<hr>
<h2>1. Propósito y alcance</h2>
<p>Este documento define cómo se identifican, controlan, registran y auditan los elementos de configuración del proyecto, desde el código fuente hasta el despliegue. Su objetivo es que cualquier integrante pueda reproducir el mismo software en otra máquina, saber qué cambió, quién lo cambió y por qué, y recuperar una versión estable en cualquier momento.</p>
<p>Aplica a todo el contenido del repositorio y a la configuración de los servicios externos que usa el sistema (Auth0, Neon y Render).</p>
<h2>2. Herramientas</h2>

Función | Herramienta
-- | --
Control de versiones | Git
Repositorio remoto y revisión de código | GitHub (pull requests)
Gestión de tareas y sprints | GitHub Projects (issues)
Gestión de dependencias | npm, con package-lock.json
Entorno reproducible | Docker (Dockerfile, docker-compose.yml)
Migraciones de base de datos | Prisma Migrate
Autenticación | Auth0
Base de datos en producción | Neon (PostgreSQL)
Despliegue | Render


<h2>11. Auditoría y registro de estado</h2>
<ul>
<li>El historial de commits y de pull requests es el registro oficial de quién cambió qué y cuándo.</li>
<li>Antes de cada entrega se verifica que <code>main</code> compile, que no haya secretos en el repositorio y que la versión desplegada coincida con el último tag.</li>
<li>El tablero de GitHub Projects refleja el estado real de las tareas de cada sprint.</li>
</ul>
<h2>12. Anexo: comandos de uso frecuente</h2>
<pre><code class="language-bash"># Empezar una funcionalidad
git switch main
git pull
git switch -c feature/nombre-corto

# Guardar el trabajo
git status
git add &lt;carpeta-o-archivo&gt;
git commit -m "feat(alcance): descripcion"

# Subir y abrir el pull request
git push -u origin feature/nombre-corto

# Después del merge
git switch main
git pull
git branch -d feature/nombre-corto

# Instalar las dependencias en una máquina nueva
cd backend  &amp;&amp; npm ci
cd ../frontend &amp;&amp; npm ci
</code></pre></body></html><!--EndFragment-->
</body>
</html>