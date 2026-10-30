# Arquitectura del sistema POSV

## Nivel 1: contexto (C4)
```mermaid
flowchart LR
  A[Administradora] -->|gestiona inventario y reportes| POS[Sistema POS web y móvil]
  C[Cajera] -->|registra ventas| POS
  POS -->|persiste| DB[(PostgreSQL)]
  POS -->|consulta proyecciones| ML[Servicio analítico Prophet]
```

## Nivel 2: contenedores (C4)
```mermaid
flowchart LR
  U[Usuaria] --> FE[Frontend React PWA]
  FE -->|REST + JWT| BE[Backend Spring Boot]
  FE -.->|offline| IDB[(IndexedDB)]
  BE --> PG[(PostgreSQL 16)]
  BE --> RD[(Redis)]
  AN[Microservicio Prophet] --> RD
  BE --> RD
```

## Decisiones clave
| Decisión | Alternativas | Razón |
| --- | --- | --- |
| Microservicios con un núcleo POS y un servicio analítico | Monolito | Aislar la analítica, que tiene otro ciclo de cambio |
| API REST | GraphQL | Contratos simples documentados con OpenAPI |
| PostgreSQL | NoSQL | Transacciones ACID para ventas e inventario |
| Redis | Consultar siempre a Prophet | Evitar latencia en las proyecciones |
| PWA con IndexedDB | App nativa | Operación sin conexión con un solo código |
