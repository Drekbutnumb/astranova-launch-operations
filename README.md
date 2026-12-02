<div align="center">

# AstraNova — Launch Operations

### Scheduling satellite launches around resources and constraints.

**Project showcase · Drekbutnumb**

Java 17 · Spring Boot · JPA · MySQL · Angular 21 · TypeScript · Three.js

[Overview](#overview) · [Engineering](#engineering-work) · [Architecture](#architecture) · [Validation](#validation)

</div>

---

## Overview

A launch-management project pairing a Spring Boot backend with an Angular frontend. It models rockets, satellites, launch sites, pads, missions, and operational views, with scheduling suggestions based on resource constraints and scoring.

This package presents the project without including its application source, credentials, private records, or executable build artifacts. Source access can be discussed separately with the project owner.

## Engineering work

| Area | Project scope |
| :--- | :--- |
| **Resource management** | API workflows for rockets, satellites, pads, sites, missions, and payloads. |
| **Scheduling constraints** | Conflict checking, rocket readiness, pad availability, payload capacity, and launch windows. |
| **Schedule suggestions** | Heuristic candidate scoring, alternatives, and threshold-based automatic booking logic. |
| **Operations views** | Command center, analytics, alerts, activity, health, and demo-support endpoints. |
| **Angular interface** | Presentation, command-center, and demo routes, with an interactive globe and API service layer. |

## Design challenges

### Relational constraints

Keep missions and shared resources consistent across management and scheduling workflows.

### Explaining suggestions

Expose candidate metrics and reasons rather than a suggestion with no explanation.

### Separating layers

Keep domain and scheduling behavior in backend services while the frontend consumes API data.

## Architecture

```mermaid
flowchart TD
    UI[Angular presentation and command center] --> API[Spring REST controllers]
    API --> SERVICE[Domain and scheduling services]
    SERVICE --> REPO[JPA repositories]
    REPO --> DB[(MySQL)]
    SERVICE --> SCORE[Constraint checks and heuristic scoring]
```

## Validation

Backend code, API routes, build configuration, and Angular routes/services were inspected. The frontend was added locally on a separate branch during earlier work. This review did not run the build or tests and does not claim production readiness, measured API latency, or verified end-to-end deployment.

## Current boundaries

The scheduling component uses rules and scoring; it should not be presented as a trained aerospace decision system. The inspected frontend/backend snapshots use configurable API origins that need alignment for a deployment. No actual launch-operations suitability is claimed.

## Technologies

- Java 17, Spring Boot 3.2.0, Spring Web, Spring Data JPA/Hibernate, Jakarta validation, Lombok, and Maven.
- MySQL is configured; PostgreSQL JDBC support is also declared. H2 and Spring Boot Test support testing.
- springdoc OpenAPI/Swagger 2.3.0 and Spring Boot Actuator.
- Angular 21, TypeScript 5.9, RxJS, Angular Forms/Router/HTTP services, Three.js, D3, GSAP, and Lucide Angular.
- npm, Angular CLI/build tools, PostCSS/Autoprefixer, Vitest, JUnit, and Mockito. Tailwind 3.4 and a Tailwind 4 PostCSS dependency coexist in the inspected manifest; that configuration was not build-validated.

## Engineering skills

- Java service-layer and REST API development.
- Relational domain modeling for missions, satellites, rockets, sites, pads, and payloads.
- Conflict detection, capacity checks, candidate scoring, and explainable scheduling suggestions.
- Angular components, forms, reactive API integration, dashboards, and interactive 3D visualization.
- Validation/error handling, API documentation, and unit-testing structure.

## Technical discussion

Java backend development, relational modeling, constraint-driven workflows, service-layer design, REST integration, frontend dashboards, and interactive visualization.

For a technical interview, the project can be discussed through its domain model, architecture, trade-offs, failure handling, test strategy, and recorded limitations. Implementation access is a separate decision; this page does not promise public source availability.

[Project owner](https://github.com/Drekbutnumb) · [Existing project page](https://github.com/Drekbutnumb/launch-scheduler) · [Presentation rights](RIGHTS.md)
