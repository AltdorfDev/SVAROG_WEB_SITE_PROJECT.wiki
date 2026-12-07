# Módulos implementados (v0.2)

| Nodo | Página | Función |
|---|---|---|
| 1.0 | `login.php` | Inicio de sesión (solo usuarios activos) |
| 1.2 y 8.2 | `cambiar_contrasena.php` | Primer acceso y cambio de contraseña |
| 2.0, 2.1 y 2.2 | `index.php` | Tablero con columnas de estado y alertas de color |
| 3.1 | `historias.php` | Lista con filtros por estado y prioridad, 10 por página |
| 3.2 | `historia_nueva.php` | Alta de historia; siempre nace en Backlog |
| 3.3 | `historia_ver.php` | Detalle con pruebas y comentarios (solo lectura) |
| 3.4 | `historia_editar.php` | Edición; una historia desplegada no cambia de estado |
| 3.4 | `historia_eliminar.php` | Eliminación con confirmación |
| 8.3 | `logout.php` | Cierre de sesión con confirmación |

## Reglas de negocio
- Una historia nueva siempre inicia en **Backlog**.
- Los estados elegibles a mano son Backlog, En progreso y En revisión/pruebas; **Desplegado** exige la autorización del líder.
- Título de 5 a 150 caracteres y descripción de 10 a 2000.
- La fecha límite no puede ser anterior a hoy, salvo que sea la fecha original al editar.
- Si una historia ya forma parte de un despliegue, no se puede eliminar.
- Cada creación, edición, cambio de estado, eliminación, inicio y cierre de sesión y cambio de contraseña queda en la bitácora.

## Pantallas
<img width="984" height="859" alt="Captura de pantalla 2026-12-06 235624" src="https://github.com/user-attachments/assets/553708c3-656c-4eea-8982-23d13845ba6f" />
<img width="1088" height="796" alt="Captura de pantalla 2026-12-07 001318" src="https://github.com/user-attachments/assets/8d139528-fd52-4d23-b23d-81a67ce5816b" />
<img width="1091" height="611" alt="image" src="https://github.com/user-attachments/assets/d0a18188-8952-46b6-954a-f3b9e5641c3d" />