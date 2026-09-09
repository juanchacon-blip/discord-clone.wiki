# 3. Requerimientos No Funcionales

A continuación se listan los requerimientos no funcionales del proyecto, clasificados según el atributo de calidad al que corresponden y ordenados por prioridad (Alta, Media, Baja) dentro de cada categoría.

## Seguridad

| ID | Requerimiento | Prioridad |
|---|---|---|
| RNF-01 | El sistema debe autenticar usuarios mediante contraseñas cifradas (hash + salt) o mediante OAuth 2.0 (Google). | Alta |
| RNF-02 | La conexión con Google Drive debe usar OAuth 2.0 y nunca almacenar las credenciales del usuario en texto plano. | Alta |
| RNF-03 | Toda comunicación cliente-servidor debe realizarse mediante HTTPS/WSS (websockets seguros). | Alta |
| RNF-04 | El usuario debe poder revocar el acceso a su Google Drive en cualquier momento, eliminando los tokens almacenados. | Media |
| RNF-05 | El sistema debe validar permisos en cada operación (un miembro no puede realizar acciones de administrador). | Media |

## Rendimiento

| ID | Requerimiento | Prioridad |
|---|---|---|
| RNF-06 | Los mensajes enviados en un canal deben entregarse a los demás usuarios conectados en menos de 1 segundo. | Alta |
| RNF-07 | La carga del historial de mensajes de un canal (últimos 50 mensajes) no debe tardar más de 2 segundos. | Media |
| RNF-08 | La subida de un archivo a Google Drive debe iniciar en menos de 3 segundos tras adjuntarlo (sin contar el tiempo de transferencia según tamaño del archivo). | Media |

## Escalabilidad

| ID | Requerimiento | Prioridad |
|---|---|---|
| RNF-09 | El sistema debe soportar múltiples espacios de trabajo y canales simultáneos sin degradar el rendimiento. | Media |
| RNF-10 | La arquitectura debe permitir agregar más instancias del servidor de mensajería (escalado horizontal) ante aumento de usuarios concurrentes. | Baja |

## Disponibilidad y Confiabilidad

| ID | Requerimiento | Prioridad |
|---|---|---|
| RNF-11 | El sistema debe estar disponible al menos el 95% del tiempo (excluyendo mantenimientos programados). | Media |
| RNF-12 | Si falla la conexión con la API de Google Drive, el mensaje de texto debe enviarse igualmente y notificar al usuario que el archivo no pudo subirse, permitiendo reintentar. | Alta |
| RNF-13 | El sistema debe reconectar automáticamente al usuario en caso de pérdida temporal de conexión (websocket), sin perder mensajes. | Media |

## Usabilidad

| ID | Requerimiento | Prioridad |
|---|---|---|
| RNF-14 | La interfaz debe ser intuitiva, permitiendo a un nuevo usuario enviar su primer mensaje sin necesidad de tutorial. | Alta |
| RNF-15 | El proceso de conexión con Google Drive debe explicarse claramente mediante mensajes guía dentro de la interfaz. | Media |
| RNF-16 | El diseño debe ser responsive, adaptándose a pantallas de escritorio y dispositivos móviles. | Media |

## Interoperabilidad

| ID | Requerimiento | Prioridad |
|---|---|---|
| RNF-17 | El sistema debe integrarse con la API oficial de Google Drive (Google Drive API v3) respetando sus límites de cuota (rate limits). | Alta |
| RNF-18 | El sistema debe soportar los formatos de archivo más comunes (imágenes, PDF, documentos de office) sin necesidad de conversión previa. | Baja |

## Mantenibilidad

| ID | Requerimiento | Prioridad |
|---|---|---|
| RNF-19 | El código debe estar organizado en módulos independientes (autenticación, mensajería, integración con Drive) para facilitar su mantenimiento. | Media |
| RNF-20 | El sistema debe registrar logs de errores críticos (fallos de conexión con Drive, caídas del servidor de mensajería) para facilitar el diagnóstico. | Media |

## Portabilidad

| ID | Requerimiento | Prioridad |
|---|---|---|
| RNF-21 | La aplicación web debe funcionar correctamente en los navegadores modernos más usados (Chrome, Firefox, Edge). | Baja |
