# Base de datos

**Nombre:** `gestor_historias` · **Motor:** InnoDB · **Codificación:** utf8mb4 · **Contenido:** 15 tablas, 20 llaves foráneas y la vista `v_tablero`.

<img width="1376" height="768" alt="Diagrama-ER-Conceptual-Gestor-de-Historias-de-Usuario-image-2" src="https://github.com/user-attachments/assets/c1373bc6-c47e-4934-8cf1-fcf0a7440a5e" />

<img width="986" height="1049" alt="image" src="https://github.com/user-attachments/assets/b3365f6a-8dee-48a2-a905-1c792c5fb385" />

## Tablas
| Grupo | Tablas |
|---|---|
| Seguridad | `rol`, `permiso`, `rol_permiso`, `usuario` |
| Catálogos | `estado`, `prioridad` |
| Núcleo | `historia_usuario`, `comentario`, `prueba`, `archivo_adjunto`, `autorizacion` |
| Despliegues | `despliegue`, `despliegue_historia` |
| Auditoría y parámetros | `bitacora`, `configuracion_alerta` |

## Relaciones
- **N:M:** roles con permisos (`rol_permiso`) y despliegues con historias (`despliegue_historia`).
- **1:1:** cada historia tiene como máximo una autorización (`autorizacion`).
- **1:N:** el resto, por ejemplo una historia con sus comentarios, pruebas y archivos.

## Reglas de integridad
- `RESTRICT` hacia usuarios, catálogos y despliegues: no se borra lo que está en uso.
- `CASCADE` para los comentarios, pruebas, archivos y autorización de una historia.
- `SET NULL` para el responsable de una historia y para la prueba de un archivo adjunto.

## Vista `v_tablero`
Calcula el color de alerta de cada tarjeta:
- **Rojo:** la última prueba fue fallida, o la historia no está desplegada y su fecha límite ya pasó.
- **Naranja:** faltan 7 días o menos para la fecha límite.
- **Verde:** en los demás casos.

El umbral de días se toma de `configuracion_alerta` y el cálculo usa la fecha del servidor.

## Seguridad en los datos
Contraseñas cifradas con `password_hash()`, correo único y usuarios desactivados en lugar de borrados.