# System Architecture

## Overview

The Auckland Public Transport Backend is a Spring Boot-based backend
designed to provide public transport route, stop, trip and real-time
vehicle information.

The system is designed around a layered architecture and will gradually
integrate Auckland Transport GTFS and GTFS-Realtime data.

## High-Level Architecture

```mermaid
flowchart TB

    AT[Auckland Transport API]

    CLIENT[React Frontend]

    API[Spring Boot Backend]

    CONTROLLER[Controller Layer]
    SERVICE[Service Layer]
    REPOSITORY[Repository Layer]

    DB[(PostgreSQL)]
    REDIS[(Redis)]

    CLIENT -->|REST API| API

    API --> CONTROLLER
    CONTROLLER --> SERVICE
    SERVICE --> REPOSITORY

    REPOSITORY --> DB
    SERVICE --> REDIS

    AT -->|GTFS / GTFS-Realtime| API