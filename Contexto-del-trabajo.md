# 1. Contexto del Trabajo

## Problemática

Hoy en día, equipos de trabajo, comunidades y grupos de estudio necesitan plataformas de comunicación en tiempo real que combinen mensajería organizada por canales, mensajería directa y un espacio para compartir archivos. Herramientas como Slack o Discord resuelven parte de esto, pero presentan limitaciones importantes:

- **Almacenamiento restringido o costoso**: los planes gratuitos limitan el historial de archivos o su tamaño, y escalar el almacenamiento implica pagar suscripciones adicionales.
- **Falta de control sobre dónde viven los archivos**: el usuario no decide en qué proveedor de nube se guarda su información, lo que genera dependencia del servicio y preocupaciones de privacidad/portabilidad.
- **Sobrecarga de funcionalidades**: plataformas como Discord incluyen chat de voz, video, bots complejos, etc., que muchos equipos pequeños o comunidades no necesitan y que aumentan la complejidad de uso y mantenimiento.

## Relevancia

Existe una necesidad concreta de una plataforma **liviana, enfocada en texto y archivos**, que le devuelva al usuario el control sobre su almacenamiento, permitiéndole conectar su propia cuenta de Google Drive en lugar de depender del almacenamiento propietario de la plataforma. Esto es especialmente relevante para:

- Equipos pequeños o comunidades sin presupuesto para planes premium.
- Usuarios que ya pagan por Google Drive y no quieren duplicar costos de almacenamiento en otra plataforma.
- Organizaciones que requieren trazabilidad y control sobre dónde se almacenan sus documentos (cumplimiento, backups, organización propia de carpetas).

## ¿Qué se realizará?

Se desarrollará una **aplicación de mensajería tipo Slack/Discord, sin funcionalidad de chat de voz**, que incluirá:

- **Servidores/espacios de trabajo**: agrupaciones de canales, similares a los "servers" de Discord o "workspaces" de Slack.
- **Canales de texto**: organizados por temática dentro de cada servidor/espacio.
- **Mensajería directa (DM)** entre usuarios.
- **Compartición de archivos configurable con Google Drive**: en vez de guardar los archivos en un servidor propio, el usuario conecta su cuenta de Google Drive (vía OAuth) y los archivos compartidos en los canales se almacenan en una carpeta designada dentro de su Drive.
- **Gestión de usuarios y roles** básicos (administrador, miembro).

## ¿A quién va dirigido?

- Equipos de trabajo pequeños y medianos (startups, freelancers, proyectos universitarios).
- Comunidades temáticas (grupos de estudio, clubes, comunidades open source).
- Cualquier usuario que priorice tener control sobre su almacenamiento en la nube y no necesite comunicación por voz.

## Funcionalidades relevantes (resumen)

| Funcionalidad | Descripción |
|---|---|
| Autenticación de usuarios | Registro/login, posiblemente con OAuth (Google) |
| Servidores/espacios y canales | Creación y administración de canales de texto |
| Mensajería en tiempo real | Envío/recepción instantánea de mensajes en canales y DMs |
| Integración con Google Drive | Conexión de cuenta, selección de carpeta, subida/descarga de archivos compartidos |
| Roles y permisos | Administrador vs miembro, gestión de canales y usuarios |
| Notificaciones | Alertas de nuevos mensajes o menciones |

