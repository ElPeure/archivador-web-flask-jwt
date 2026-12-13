# Archivador web con Flask, JWT y control de acceso por roles

Versión web del archivador del curso de Arquitectura de Software (UDP). Agrega la parte de seguridad al flujo basado en eventos.

## Qué incluye `run.py`

- Rutas en Flask para registro, login y un panel de administración.
- Las contraseñas se hashean antes de publicar el evento de creación de usuario en el bus de mensajes.
- Al registrarse o iniciar sesión se genera un token JWT.
- Control de acceso por roles (RBAC): las rutas protegidas usan decoradores como `@token_required` y `@requires_permission`.
- Las claves de la aplicación se leen desde variables de entorno (`FLASK_SECRET`, `JWT_SECRET`).

## Tecnologías

Python, Flask, JWT, RBAC, arquitectura orientada a eventos.

## Nota

Por ahora el repositorio solo tiene el punto de entrada (`run.py`). Los módulos `app/bus`, `app/security` y las plantillas no están subidos, así que el proyecto no corre tal como está.
