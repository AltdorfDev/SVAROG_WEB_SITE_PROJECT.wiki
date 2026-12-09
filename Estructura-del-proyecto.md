## Estructura del proyecto (v0.2)

Esta es la estructura de archivos de la versión 0.2; cambiará conforme se agreguen módulos.
```
SVAROG/
├── conexion.php               Conexión a la base de datos (PDO)
├── login.php                  Inicio de sesión (nodo 1.0)
├── logout.php                 Cierre de sesión con confirmación (nodo 8.3)
├── cambiar_contrasena.php     Primer acceso y cambio de contraseña (nodos 1.2 y 8.2)
├── index.php                  Tablero (nodo 2.0)
├── historias.php              Lista de historias (nodo 3.1)
├── historia_nueva.php         Nueva historia (nodo 3.2)
├── historia_ver.php           Detalle de una historia (nodo 3.3)
├── historia_editar.php        Edición (nodo 3.4)
├── historia_eliminar.php      Eliminación con confirmación (nodo 3.4)
├── includes/
│   ├── auth.php               Sesión, permisos, CSRF y bitácora
│   ├── historias.php          Catálogos y validación de historias
│   ├── historia_form.php      Formulario común (crear y editar)
│   ├── encabezado.php         Encabezado y navegación
│   └── pie.php                Pie de página
└── css/
    └── estilos.css            Estilos y paleta
```

## Cómo se relacionan
- Cada página de la raíz carga `includes/auth.php`, que abre la conexión y valida la sesión.
- `historia_nueva.php` y `historia_editar.php` comparten el formulario y la validación.
- Todas las páginas usan `encabezado.php` y `pie.php` para mantener la misma plantilla.