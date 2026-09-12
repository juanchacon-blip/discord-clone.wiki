1. Frontend
* React: Descripción: Librería de JavaScript para construir interfaces de usuario dinámicas. Justificación: Ecosistema maduro para interfaces con actualizaciones en tiempo real.
* TypeScript: Descripción: Superset de JavaScript con tipado estático. Justificación: Reduce errores en un dominio con muchas entidades relacionadas.
* Tailwind CSS: Descripción: Framework de CSS de utilidades. Justificación: Agiliza la construcción de la UI.
2. Backend
* Node.js con NestJS: Descripción: Entorno de ejecución de JavaScript en el servidor junto con un framework de arquitectura modular. Justificación: Buen manejo de I/O concurrente y arquitectura modular (auth, mensajería, integración con Drive), alineada con el requerimiento de mantenibilidad (RNF-19).
3. Comunicación en tiempo real
* Socket.io (WebSockets): Descripción: Librería para comunicación bidireccional en tiempo real. Justificación: Estándar de facto para mensajería instantánea en Node.js, con reconexión automática (RNF-13).
4. Base de datos
* PostgreSQL: Descripción: Sistema de gestión de bases de datos relacional. Justificación: El proyecto maneja datos altamente relacionales.
* Prisma ORM: Descripción: ORM para acceso y modelado de datos. Justificación: Mantiene el esquema sincronizado con el modelo E-R.
5. Autenticación
* OAuth 2.0 (Google): Descripción: Protocolo de autorización estándar. Justificación: Mismo protocolo para login e integración con Drive, simplificando la implementación.
* JWT: Descripción: Estándar para tokens de sesión. Justificación: Complementa OAuth 2.0 para el manejo seguro de sesiones.
6. Integración de archivos
* Google Drive API v3: Descripción: API para gestión de archivos en la nube de Google. Justificación: Tecnología central del proyecto para subir archivos y generar enlaces compartibles.
7. Contenedores
* Docker: Descripción: Plataforma de contenedorización. Justificación: Entorno reproducible entre los miembros del equipo y para el despliegue.