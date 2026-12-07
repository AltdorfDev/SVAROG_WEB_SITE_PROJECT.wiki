# Seguridad

| Amenaza | Medida aplicada |
|---|---|
| Inyección SQL | Consultas preparadas con PDO, sin emulación |
| XSS | Toda la salida se escapa con `htmlspecialchars()` |
| CSRF | Token en todos los formularios que envían datos |
| Robo o fijación de sesión | Cookie `httponly` y `SameSite=Lax`; id regenerado al iniciar sesión |
| Sesiones abandonadas | Cierre automático tras 30 minutos de inactividad |
| Contraseñas débiles | Mínimo 8 caracteres, una mayúscula y un número |
| Contraseñas expuestas | Almacenadas con `password_hash()` |
| Enumeración de cuentas | Mensaje genérico en el inicio de sesión |
| Acceso indebido | Permisos por rol verificados en cada página |
| Falta de trazabilidad | Bitácora de actividad |

Los errores técnicos se guardan en el registro del servidor y al usuario se le muestra un mensaje claro, sin detalles internos.