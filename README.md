# Auckland Public Transport Backend

A Spring Boot backend for an Auckland public transport application.

The system is designed to provide route, stop, trip and real-time vehicle
information using Auckland Transport data.

## Tech Stack

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- PostgreSQL
- Redis
- Docker
- Maven
- GitHub Actions

## Architecture

The application follows a layered backend architecture:

```text
Controller
    ↓
Service
    ↓
Repository
    ↓
PostgreSQL

