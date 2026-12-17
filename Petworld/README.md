# PetWorld

Aplicación multiplataforma para centralizar la gestión sanitaria y el cuidado diario de mascotas, con un tablón comunitario de paseadores.

Proyecto Intermodular de **Christian Sánchez Madueño**.

## Estado del proyecto

Hito 2: documentación y diseño. De momento el repositorio contiene la memoria, los diagramas y las capturas del prototipo. El código del backend y de la base de datos empezará en el Sprint 1.

## Descripción

PetWorld resuelve dos problemas de los dueños de mascotas: la información sanitaria dispersa en cartillas de papel y la dificultad para encontrar paseadores de confianza en el barrio.

El núcleo de la aplicación es el módulo sanitario, con fichas de mascota, cartilla de vacunas y una agenda de citas veterinarias que funciona como recordatorio personal. De forma secundaria incluye un tablón de anuncios para ofrecer o solicitar paseos.

## Funcionalidades del MVP

1. Registro e inicio de sesión con dos roles, propietario y paseador.
2. Gestión de mascotas.
3. Cartilla de vacunas.
4. Citas veterinarias como agenda de recordatorios.
5. Tablón de anuncios de paseos, con filtros por zona y disponibilidad.

## Tecnologías

| Parte | Tecnología |
|---|---|
| Aplicación | FlutterFlow |
| API | Java con Spring Boot |
| Seguridad | JWT y BCrypt |
| Acceso a datos | JPA e Hibernate |
| Base de datos | PostgreSQL |
| Pruebas de la API | Postman |
| Herramientas | IntelliJ IDEA, Git y GitHub, Trello y Figma |

## Estructura del repositorio

```
PetWorld/
├── backend/    Proyecto Spring Boot
├── database/   Script SQL con las cinco tablas
├── design/     Exportaciones del prototipo de Figma
├── docs/       Memoria y diagramas
├── .gitignore
└── README.md
```

## Organización del trabajo

- **Metodología:** Scrum adaptado a una sola persona, con sprints de tres semanas.
- **Tablero:** Trello, con Product Backlog, Sprint Backlog y estados Pendiente, En curso y Hecho.
- **Ramas:** `main` para la versión estable, `develop` para integrar y una rama `feature/nombre` por cada funcionalidad.
- **Commits:** mensajes cortos con prefijo, como `docs:`, `design:`, `chore:`, `database:` y `backend:`.

## Enlaces

- Prototipo en Figma: https://www.figma.com/design/PU4gRLXjLvBBzISfkHd3MB/PetWorld---Prototipo-Hito-1--Copia-?node-id=14-426&t=YxWyu07PPHCuOUXn-1
- Tablero en Trello: https://trello.com/b/SpmicWOT/petworld-christian-sanchez
