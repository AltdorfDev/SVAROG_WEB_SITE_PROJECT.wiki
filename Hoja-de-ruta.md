# Hoja de ruta

## Implementado
Inicio de sesión, cambio de contraseña, tablero, CRUD de historias, permisos por rol y bitácora.

## Pendiente
| Nodo | Funcionalidad |
|---|---|
| 1.1 | Recuperación de contraseña |
| 2.3 | Filtros y banner de avisos en el tablero |
| 3.3 | Comentarios y archivos adjuntos desde el sitio |
| 4.1 a 4.3 | Registro e historial de pruebas |
| 5.1 a 5.3 | Autorización, registro e historial de despliegues |
| 6.1 a 6.4 | Reportes |
| 7.1 a 7.4 | Administración (usuarios, roles, bitácora y alertas) |
| 8.1 | Perfil de usuario |
| — | Menú lateral, buscador, notificaciones y framework de JavaScript |
| 2.0, 2.2, 3.1, 3.3 y 3.4 | Gestión de historias vencidas: motivo y antigüedad de la alerta, panel "Requieren atención" y reprogramación con historial |
| Transversal | Notificaciones dentro del sitio y correo automático de historias vencidas |

El seguimiento detallado está en la pestaña **Issues**.

## Seguimiento de historias vencidas (planeado)
Hoy una historia vencida solo se marca en rojo. Se implementará en este orden:

| Orden | Función | Seguimiento |
|---|---|---|
| 1 a 4 | Motivo visible del rojo, antigüedad del retraso, panel "Requieren atención" y reprogramación de la fecha límite con motivo e historial | Issue de la pestaña **Issues** |
| 5 | Notificaciones dentro del sitio | Planeado |
| 6 | Resumen de vencidas para el líder de proyecto y gerencia (reporte 6.4) | Planeado |
| 7 | Correo automático de vencidas (requiere servidor de correo y tarea programada) | Planeado |

## Historial de versiones
| Versión | Descripción |
|---|---|
| v0.1 | Interfaz mínima para comprobar el funcionamiento de la base de datos |
| v0.2 | CRUD de historias, autenticación, permisos por rol e interfaz en HTML y CSS |