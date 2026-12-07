# Roles y permisos

| Permiso | Desarrollador | Líder de proyecto | Personal de sistemas | Gerencia |
|---|:-:|:-:|:-:|:-:|
| Ver tablero | Sí | Sí | Sí | Sí |
| Crear y editar historias | Sí | Sí | — | — |
| Eliminar historias | — | Sí | — | — |
| Registrar pruebas | Sí | Sí | — | — |
| Registrar despliegues | Sí | Sí | — | — |
| Autorizar despliegues | — | Sí | — | — |
| Ver reportes | Sí | Sí | Sí | Sí |
| Administrar usuarios | — | — | Sí | — |
| Configurar alertas | — | — | Sí | — |
| Ver bitácora | — | — | Sí | — |

Solo el líder de proyecto autoriza que una historia pase a **Desplegado**. Gerencia solo consulta.

## Cómo se aplica
Al iniciar sesión, los permisos del rol se guardan en la sesión. Cada página los verifica antes de mostrar contenido; si el rol no corresponde, el sitio responde con acceso restringido (403).