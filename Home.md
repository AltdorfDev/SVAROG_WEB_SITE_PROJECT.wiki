# SVAROG

Sitio web interno para centralizar la gestión de historias de usuario, pruebas y despliegues de software en equipos de desarrollo del sector automotriz.

## El problema
El seguimiento de las historias de usuario, las pruebas y los despliegues está disperso en notas, archivos y herramientas que no se conectan entre sí. SVAROG los reúne en un tablero único con alertas por color y permisos por rol.

## Versión actual: v0.2
- **v0.1:** interfaz mínima, sin CRUD, para comprobar el funcionamiento de la base de datos.
- **v0.2:** conexión a la base de datos, inicio de sesión, CRUD de historias de usuario, tablero con alertas de color e interfaz sencilla en HTML y CSS.

<img width="1344" height="756" alt="Gemini_Generated_Image" src="https://github.com/user-attachments/assets/aa5f4b26-ae25-4a85-a6c8-5d9bc3d0b99a" />

## Tecnología
PHP con PDO, MySQL o MariaDB (XAMPP), HTML y CSS. Un framework ligero de JavaScript se incorporará más adelante.

## Calidad y seguimiento
- Cada cambio se revisa automáticamente con GitHub Actions (sintaxis de PHP, HTML, CSS y JavaScript, y scripts SQL cuando están en el repositorio).
- Los errores y las mejoras se registran en **Issues**, con plantillas para reporte de errores y para mejoras.

## Contenido de la Wiki
- [[Instalación]]
- [[Estructura del proyecto]]
- [[Base de datos]]
- [[Roles y permisos]]
- [[Módulos implementados]]
- [[Seguridad]]
- [[Hoja de ruta]]

Los errores y las mejoras pendientes se registran en la pestaña **Issues**.
