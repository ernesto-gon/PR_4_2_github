# Práctica 4.2 – Flujo colaborativo con Git y GitHub

Repositorio creado para el módulo de **Despliegue de Aplicaciones Web (2º DAW)**. Este proyecto sirve para poner en práctica un flujo de trabajo colaborativo basado en ramas de funcionalidad (*feature branches*), sincronización con un repositorio remoto en GitHub e integración controlada de cambios mediante *Pull Requests*.

## Flujo de trabajo aplicado

En este repositorio se sigue una secuencia controlada para incorporar mejoras sin modificar directamente la rama principal:

1. Creación y activación de una rama específica (`feature/documentacion`) a partir de `main`.
2. Edición de la documentación y registro de los cambios mediante *commits* descriptivos.
3. Publicación de la rama en el repositorio remoto y apertura de una *Pull Request* con base `main`.
4. Revisión de las diferencias, fusión desde GitHub y actualización de la rama local con `git pull --ff-only`.