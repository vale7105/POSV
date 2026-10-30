# Guía de contribución

## Ramas
- `main`: versión estable.
- `develop`: integración del sprint en curso.
- `feature/POSV-<n>-descripcion-corta`: una rama por historia o tarea de Jira.

## Commits
Formato: `POSV-<n>: mensaje en presente`. Ejemplo: `POSV-10: agrega endpoint de registro de venta`.

## Pull requests
1. Crear la rama desde `develop`.
2. Abrir un PR hacia `develop` con la plantilla del repositorio.
3. Al menos un compañero revisa el código (code review).
4. El CI debe pasar antes de hacer merge.
5. Mover la historia en Jira a Done solo cuando se cumpla la Definition of Done.

## Definition of Done
- Código revisado por al menos un compañero.
- Pruebas unitarias asociadas en verde.
- Funcionalidad probada manualmente en desarrollo.
- Integrada a `develop` sin conflictos.
- Aceptada por el Product Owner.
