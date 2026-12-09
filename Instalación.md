# Instalación

## Requisitos
- XAMPP con Apache, PHP 8 o superior y MySQL o MariaDB.
- Navegador actualizado (Chrome o Edge).

## Pasos
1. Inicia **Apache** y **MySQL** desde el panel de control de XAMPP.

<img width="664" height="432" alt="Captura de pantalla 2026-12-09 152516" src="https://github.com/user-attachments/assets/8c3e7c7d-c7c1-4ff5-8643-bde7958b4309" />

2. Copia la carpeta del proyecto dentro de `htdocs` de XAMPP.
3. Abre **phpMyAdmin** y crea la base de datos `gestor_historias` con cotejamiento `utf8mb4_unicode_ci`.
4. Importa la estructura y, después, los datos de prueba. El repositorio no incluye la base de datos: debe importarse una con las características descritas en [[Base de datos]].

<img width="1014" height="416" alt="Captura de pantalla 2026-12-07 000445" src="https://github.com/user-attachments/assets/8724d627-b781-40ee-8d00-921822d1d945" />

5. Configura los datos de conexión (servidor, base, usuario y contraseña) en el archivo de conexión del proyecto. No subas credenciales reales al repositorio.
6. Abre `http://localhost/` seguido del nombre de la carpeta del proyecto e inicia sesión.

<img width="449" height="309" alt="image" src="https://github.com/user-attachments/assets/c5b810e0-48df-4132-8f94-39da0b0d793b" />

## Problemas frecuentes
| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| "No fue posible conectar con la base de datos" | MySQL apagado, base inexistente o credenciales incorrectas | Inicia MySQL, verifica que `gestor_historias` exista y revisa los datos de conexión |
| El tablero aparece vacío | No se importaron los datos de prueba | Importa el script de datos |
| Caracteres extraños en los acentos | Base creada sin `utf8mb4` | Vuelve a crear la base con `utf8mb4_unicode_ci` |