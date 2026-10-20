# Plan de Gestión de Riesgos

**Proyecto:** Discord Clone (chat con canales, tiempo real y autenticación con Auth0)


---

## 1. Propósito y alcance

Este documento identifica, evalúa y da seguimiento a los riesgos que pueden afectar el desarrollo, el despliegue y la operación del proyecto. Para cada riesgo se define cómo reducir su probabilidad o su impacto (mitigación) y qué hacer si llega a ocurrir (contingencia).

Cubre los riesgos técnicos, de seguridad, de servicios externos, de gestión del proyecto y de cumplimiento de la entrega.

## 2. Metodología

### 2.1 Proceso

```
Identificar  →  Evaluar  →  Planificar respuesta  →  Monitorear  →  Revisar
```

1. **Identificar:** se registran los riesgos en la tabla de la sección 4.
2. **Evaluar:** se asigna probabilidad e impacto y se calcula el nivel.
3. **Planificar:** se define la mitigación, la contingencia y un responsable.
4. **Monitorear:** se vigila un indicador de alerta para cada riesgo relevante.
5. **Revisar:** al inicio de cada sprint se actualiza el registro y se agregan riesgos nuevos.

### 2.2 Escalas

| Valor | Probabilidad | Criterio |
|---|---|---|
| 1 | Baja | Poco probable que ocurra durante el proyecto |
| 2 | Media | Puede ocurrir en algún momento |
| 3 | Alta | Es probable o ya se ha presentado |

| Valor | Impacto | Criterio |
|---|---|---|
| 1 | Bajo | Molestia menor, se resuelve sin afectar el avance |
| 2 | Medio | Retrasa tareas o degrada una funcionalidad |
| 3 | Alto | Bloquea el proyecto, expone datos o compromete la entrega |

### 2.3 Nivel de riesgo

**Nivel = Probabilidad × Impacto**

| Nivel | Valor | Tratamiento |
|---|---|---|
| Bajo | 1 – 2 | Se acepta y se monitorea |
| Medio | 3 – 4 | Se mitiga si es viable y se monitorea |
| Alto | 6 – 9 | Se mitiga de forma prioritaria y requiere plan de contingencia |

### 2.4 Estrategias de respuesta

| Estrategia | Significado |
|---|---|
| Evitar | Cambiar el plan para eliminar el riesgo |
| Mitigar | Reducir la probabilidad o el impacto |
| Transferir | Pasar el riesgo a un tercero (por ejemplo, un servicio gestionado) |
| Aceptar | Asumir el riesgo y preparar una contingencia |

## 3. Roles y responsabilidades

| Rol | Responsabilidad | Responsable |
|---|---|---|
| Gestor de riesgos | Mantiene el registro y lidera la revisión en cada sprint | [nombre] |
| Dueño del riesgo | Ejecuta la mitigación y la contingencia de los riesgos que le asignan | Ver tabla 4 |
| Todo el equipo | Reporta riesgos nuevos y señales de alerta | Todos |

## 4. Registro de riesgos

| ID | Riesgo | Categoría | Prob. | Imp. | Nivel | Respuesta | Estado | Responsable |
|---|---|---|---|---|---|---|---|---|
| R01 | Los planes gratuitos se duermen o tienen límites (Render, Neon, Auth0) | Servicios externos | 3 | 2 | **6 Alto** | Aceptar y mitigar | Aceptado | [nombre] |
| R02 | Filtración de credenciales al repositorio | Seguridad | 2 | 3 | **6 Alto** | Evitar | Mitigado | [nombre] |
| R03 | Pérdida del historial de chats | Datos | 2 | 3 | **6 Alto** | Mitigar | Parcial | [nombre] |
| R04 | Registro abierto y sin moderación (cuentas falsas, abuso) | Seguridad | 2 | 2 | 4 Medio | Mitigar | Parcial | [nombre] |
| R05 | La integración con Google Drive depende de la configuración y aprobación de Google | Técnico | 3 | 2 | **6 Alto** | Mitigar | Abierto | [nombre] |
| R06 | Los archivos subidos llenan el almacenamiento gratuito o contienen contenido indebido | Datos | 2 | 2 | 4 Medio | Mitigar | Abierto | [nombre] |
| R07 | Un cambio rompe la rama `main` y el despliegue | Configuración | 2 | 3 | **6 Alto** | Evitar | Mitigado | [nombre] |
| R08 | Caída de un servicio de terceros (Auth0, Neon, Render) | Servicios externos | 1 | 3 | 3 Medio | Transferir y aceptar | Aceptado | [nombre] |
| R09 | La URL de la aplicación cambia y Auth0 rechaza el inicio de sesión | Configuración | 3 | 1 | 3 Medio | Evitar | Mitigado | [nombre] |
| R10 | Las funcionalidades pendientes no se terminan antes de la entrega | Gestión | 2 | 3 | **6 Alto** | Mitigar | Abierto | [nombre] |
| R11 | Un usuario envía mensajes en masa y degrada el servicio | Seguridad | 2 | 2 | 4 Medio | Mitigar | Parcial | [nombre] |
| R12 | Indisponibilidad de un integrante o conocimiento concentrado en una sola persona | Gestión | 2 | 2 | 4 Medio | Mitigar | Abierto | [nombre] |
| R13 | Modificar el repositorio después de la fecha y hora de entrega | Cumplimiento | 1 | 3 | 3 Medio | Evitar | Abierto | [nombre] |

> Los estados son una referencia inicial: ajústalos a la situación real del proyecto antes de entregar.

## 5. Matriz de riesgos

| Probabilidad \ Impacto | Bajo (1) | Medio (2) | Alto (3) |
|---|---|---|---|
| **Alta (3)** | R09 | R01, R05 | — |
| **Media (2)** | — | R04, R06, R11, R12 | R02, R03, R07, R10 |
| **Baja (1)** | — | — | R08, R13 |

## 6. Plan de respuesta de los riesgos de nivel alto

### R01 — Planes gratuitos con límites

- **Descripción:** en el plan gratuito de Render, el servicio se suspende tras un periodo sin tráfico y la primera visita tarda en despertarlo. Neon también pausa la base de datos por inactividad. Auth0 y el almacenamiento tienen cuotas.
- **Mitigación:** avisar a los usuarios de que el primer acceso puede tardar; revisar los límites de cada plan al inicio de cada sprint; evitar depender de procesos en segundo plano.
- **Contingencia:** abrir la aplicación antes de una demostración para "despertarla"; evaluar un plan de pago si el uso lo exige.
- **Indicador de alerta:** tiempos de respuesta del primer acceso superiores a un minuto; avisos de cuota en los paneles de los servicios.

### R02 — Filtración de credenciales

- **Descripción:** subir por error un `.env`, una contraseña de base de datos o una clave al repositorio público.
- **Mitigación:** los archivos `.env` están en el `.gitignore`; el repositorio solo incluye `.env.example` sin valores reales; se ejecuta `git status` antes de cada commit y se revisa la pestaña *Files changed* antes de cada merge.
- **Contingencia:** rotar de inmediato la credencial filtrada (contraseña de Neon, claves de Auth0), porque borrar el archivo del repositorio no basta: queda en el historial de Git. Después, limpiar el historial si es necesario.
- **Indicador de alerta:** archivos `.env` o cadenas `postgresql://` en la lista de cambios de un pull request.

### R03 — Pérdida del historial de chats

- **Descripción:** en desarrollo, los datos viven en un contenedor de Docker; si se elimina el contenedor sin un volumen persistente, el historial se pierde.
- **Mitigación:** definir un volumen con nombre en `docker-compose.yml`; apagar la base con `docker compose stop` y no con `down`; hacer respaldos periódicos con `pg_dump`. En producción, los datos viven en Neon.
- **Contingencia:** restaurar el último respaldo con `psql -f respaldo.sql` o desde el panel de Neon.
- **Indicador de alerta:** tablas vacías tras reiniciar el contenedor; ausencia de respaldos recientes.

### R05 — Dependencia de la configuración de Google (Drive)

- **Descripción:** guardar copias en Google Drive exige credenciales propias de Google, que todos los usuarios entren con Google y que la aplicación sea aprobada o esté en modo de prueba con usuarios autorizados a mano.
- **Mitigación:** empezar con una copia manual mediante un botón; pedir el permiso mínimo (`drive.file`); mantener el Drive como copia personal y no como almacén principal, de modo que el chat funcione aunque Google falle.
- **Contingencia:** si la integración no queda lista, ofrecer la descarga manual del historial y de los archivos.
- **Indicador de alerta:** rechazo del consentimiento de Google; expiración frecuente de las sesiones de Drive.

### R07 — Un cambio rompe `main`

- **Descripción:** un merge defectuoso deja la aplicación sin poder compilar o desplegarse.
- **Mitigación:** ningún commit directo a `main`; todo cambio entra por pull request con la lista de verificación del plan de SCM; compilar el backend y el frontend antes del merge.
- **Contingencia:** revertir con `git revert` mediante un nuevo pull request, o redesplegar la versión anterior desde Render o desde el último tag.
- **Indicador de alerta:** fallo de compilación en el despliegue.

### R10 — Funcionalidades sin terminar a tiempo

- **Descripción:** el alcance planeado (archivos, copia a Drive) puede no completarse antes de la entrega.
- **Mitigación:** priorizar lo exigido por la rúbrica; dividir el trabajo en tareas pequeñas en GitHub Projects; tratar las funcionalidades más complejas como opcionales hasta que lo esencial esté entregado.
- **Contingencia:** recortar el alcance y presentar lo terminado como prototipo funcional, documentando lo pendiente como trabajo futuro.
- **Indicador de alerta:** tareas del sprint sin avance a la mitad del periodo.

## 7. Seguimiento y control

| Actividad | Frecuencia | Responsable |
|---|---|---|
| Revisar el registro de riesgos y actualizar estados | Al inicio de cada sprint | Gestor de riesgos |
| Verificar los indicadores de alerta | Semanal | Dueños de cada riesgo |
| Registrar riesgos nuevos | En cualquier momento | Todo el equipo |
| Revisión final antes de la entrega | Una vez | Todo el equipo |

Los riesgos materializados se registran como *issues* en GitHub Projects, con la etiqueta `riesgo`, para dar seguimiento a su resolución.

## 8. Lista de verificación previa a la entrega

- [ ] No hay archivos `.env`, respaldos ni credenciales en el repositorio
- [ ] La rama `main` compila y está desplegada
- [ ] La versión desplegada coincide con el último tag
- [ ] El registro de riesgos refleja la situación real
- [ ] **No se harán más commits ni pushes después de la fecha y hora de entrega** (R13)

## 9. Historial de revisiones

| Versión | Fecha | Cambios | Autor |
|---|---|---|---|
| 1.0 | [fecha] | Versión inicial del registro de riesgos | [nombre] |
