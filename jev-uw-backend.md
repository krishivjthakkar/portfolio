# Jev UW - Backend Foundation and Task Lifecycle

*Alpha Kappa Psi · Pledge Class Software Engineering Project · Fall 2026*

**Backend Core Developer and Technical Lead**

Jev UW is an AI-enabled university scheduling assistant that combines a Chrome extension with a Python backend to help students navigate course searches, seat availability, and exam scheduling.

## The Problem

The assistant needed a shared backend foundation to coordinate requests, persist task state, and enforce application-level rules independently of AI model decisions.

Multiple team members were developing components that depended on a consistent API, data model, and task lifecycle.

## System Architecture
```mermaid
flowchart TD
    A[Chrome Extension] --> B[FastAPI Routes]
    C[Agent and Workflow Logic] --> D
    subgraph Foundation["Backend Foundation"]
        B --> D[Task Service]
        D --> E[Domain Transition Rules]
        D --> F[SQLAlchemy Persistence]
        F --> G[(SQLite / PostgreSQL)]
    end
    G --- H[Task Records]
    G --- I[Task Event History]
```
*High-level architecture highlighting the backend foundation and its relationship to other team components.*

```mermaid
stateDiagram-v2
    [*] --> ready
    ready --> searching
    searching --> done: Search
    searching --> candidates: Booking
    candidates --> awaiting_confirm
    awaiting_confirm --> candidates: Change selection
    awaiting_confirm --> executing: Guarded transition
    executing --> done
    ready --> watching
    watching --> done
    done --> [*]
```
*Simplified task lifecycle showing search, booking, and monitoring paths. Error, cancellation, and login states are omitted for clarity.*

## My Technical Contributions

- **Backend architecture:** Established a layered FastAPI application separating HTTP routes, service logic, domain rules, and database persistence.
- **Task lifecycle:** Designed and implemented a 12-state task state machine with task-specific transition rules and guarded execution states.
- **Database persistence:** Implemented asynchronous SQLAlchemy models, Alembic migrations, and transactional task-event history.
- **Concurrency control:** Implemented version-based conditional database updates to prevent stale operations from overwriting newer task states.
- **REST APIs:** Developed user-scoped task retrieval endpoints, response schemas, and application configuration.
- **Testing and CI:** Developed automated tests for state transitions, concurrency, database migrations, configuration, and API behavior. Configured GitHub Actions to test against SQLite and PostgreSQL.
- **Technical coordination:** Authored the backend design specification, documented architectural decisions, and established the foundation for integration with teammates' components.

## Engineering Decisions

**Enforce constraints outside the AI model.** Task transitions are governed by deterministic application logic. The ordinary transition function cannot move a booking into execution, establishing the foundation for explicit user confirmation.

**Prevent lost updates.** Each task has a version number. Database updates compare the expected version and existing status before modifying a task, rejecting stale operations rather than silently overwriting newer state.

**Maintain consistent event history.** Task updates and their corresponding status events are written within the same database transaction. Events contain structured reason codes rather than arbitrary user content.

**Keep business rules independently testable.** Task lifecycle rules are implemented in a domain layer without dependencies on FastAPI or SQLAlchemy, allowing validation independently of the surrounding infrastructure.

## Results

- Implemented and merged the initial backend foundation.
- Defined 12 task states supporting search, booking, and monitoring workflows.
- Passed 139 automated tests locally on both SQLite and PostgreSQL.
- Established database migration checks and cross-database continuous integration.
- Provided the shared infrastructure for subsequent team contributions.

The completed team prototype supports live read-only course search and simulated booking workflows. My contribution focused on the backend foundation rather than the model integration or browser extension.

## Technologies

Python, FastAPI, SQLAlchemy, PostgreSQL, SQLite, Alembic, Pydantic, pytest, GitHub Actions, Ruff, uv.

## Project Links

- [Project repository](https://github.com/Charlieotracy/AKPSIFallPCProject)
- [My merged backend contribution](https://github.com/Charlieotracy/AKPSIFallPCProject/pull/3)
- [Backend design specification](https://github.com/Charlieotracy/AKPSIFallPCProject/blob/main/docs/designs/pr1-backend-foundation.md)
- [Backend architecture and contributor documentation](https://github.com/Charlieotracy/AKPSIFallPCProject/blob/main/docs/backend.md)
