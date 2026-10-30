# POSV — Sistema POS web y móvil con analítica predictiva

Sistema POS para la Droguería & Colmena Valery (La Rivera 2, Cali). Proyecto de aula de Ingeniería de Software III, grupo 941A, adaptado del trabajo de grado del equipo.

## Equipo
- Anghelic Suray Peñaranda Orejuela
- Stefany Murillo Garcia
- Valeria Quiaquez Pasuy

## Stack
| Capa | Tecnología |
| --- | --- |
| Backend | Java 21 + Spring Boot |
| Frontend | React + TypeScript (PWA, offline-first) |
| Base de datos | PostgreSQL 16 |
| Caché | Redis |
| Analítica | Python + Prophet |
| Gestión | Jira (proyecto POSV, Scrum) |
| CI | GitHub Actions |

## Estructura
- `backend/`: API y servicios en Spring Boot
- `frontend/`: aplicación React
- `analytics/`: microservicio de proyección de demanda
- `docs/`: arquitectura y decisiones

## Flujo de trabajo
Ver [CONTRIBUTING.md](CONTRIBUTING.md). Cada rama y cada commit llevan la clave de la historia de Jira, por ejemplo `POSV-10`.
