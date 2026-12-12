# Living Voices — System Architecture

## Overview

Living Voices is a microservice-based system supporting
recording registration, consent management, transcription,
translation, dictionary access, and asynchronous notifications.

The final development environment runs on Kubernetes
using minikube, Kustomize, and Tilt.

## Architecture Diagram

```mermaid
flowchart TD
    User[Browser or API Client] --> Edge[Edge Service]
    User --> KC[Keycloak]
    Edge --> KC
    Edge --> Redis[(Redis)]
    Edge --> R[Recording Service]
    Edge --> T[Transcription Service]
    Edge --> D[Dictionary Service]
    Edge --> N[Notification Service]

    R --> PG[(PostgreSQL)]
    T --> PG
    D --> PG
    N --> PG

    R -->|RecordingRegistered| MQ[RabbitMQ]
    MQ -->|RecordingRegistered| N
    N -->|TranscriptionRequested| MQ
    MQ -->|TranscriptionRequested| T
    T -->|TranscriptionCompleted| MQ
    MQ -->|TranscriptionCompleted| N

    D -->|Synchronous authorization| R
    T -->|Synchronous authorization| R
```

## Application Services

| Service | Responsibility | Database |
|---|---|---|
| Edge | Authentication, routing, sessions, CSRF and rate limiting | None |
| Recording | Recording registration, consent and access control | recording |
| Transcription | Work claiming, transcription and translation | transcription |
| Dictionary | Dictionary creation, retrieval and search | dictionary |
| Notification | Persistent notifications and event forwarding | notification |

## Shared Infrastructure

| Component | Responsibility |
|---|---|
| PostgreSQL | Persistent application data |
| Redis | Edge sessions and rate limiting |
| RabbitMQ | Asynchronous event delivery |
| Keycloak | Authentication and role management |

Each business service owns its logical database.
The development environment uses one shared PostgreSQL
instance containing four separate databases.

## Authentication and Authorization

Keycloak authenticates users and issues JWTs.

Edge Service manages authenticated sessions and relays
the user's token to downstream services.

Business services validate incoming JWTs and enforce
role-based and resource-specific authorization.

Development roles include:

- committee
- learner
- transcriber
- translator

State-changing requests through Edge require CSRF
protection using the XSRF-TOKEN cookie and
X-XSRF-TOKEN header.

Missing CSRF headers are rejected with HTTP 403.

## Asynchronous Event Flow

```mermaid
sequenceDiagram
    participant R as Recording
    participant Q as RabbitMQ
    participant N as Notification
    participant T as Transcription

    R->>R: Commit recording
    R->>Q: RecordingRegistered
    Q->>N: Deliver event
    N->>N: Persist transcription notification
    N->>Q: TranscriptionRequested
    Q->>T: Deliver event
    T->>T: Create available work
    T->>T: Commit completed transcription
    T->>Q: TranscriptionCompleted
    Q->>N: Deliver event
    N->>N: Persist translation notification
```

Events contain unique event identifiers.

Consumers use persistent duplicate detection and
durable RabbitMQ consumer groups.

Events are published after the corresponding database
transaction commits.

## Synchronous Authorization

Recording Service is the authoritative source of
recording consent and access permissions.

Dictionary Service calls Recording Service using
the authenticated user's JWT.

The resilient authorization client uses:

- One-second connection timeout.
- Two-second read timeout.
- Maximum of three attempts.
- Exponential retry backoff.
- Resilience4j circuit breaker.
- Safe denial when authorization cannot be established.

Transcription Service also checks current recording
access before protected operations. It uses timeouts
and fails closed when authorization is unavailable.

Transcription Service does not independently implement
the Dictionary Service retry and circuit breaker policy.

## Consent Revocation

Derived dictionary and transcription content remains
subject to source recording authorization.

Revoking consent prevents subsequent unauthorized
access to protected derived content.

The integration tests verified denied dictionary reads,
filtered search results, rejected writes, and denied
transcription and translation access following revocation.

Per-request authorization does not guarantee cancellation
of requests already in progress.

Additional signature challenge evidence is documented
separately.

## Kubernetes Deployment

The development cluster contains nine workloads:

- Five application deployments.
- PostgreSQL.
- Redis.
- RabbitMQ.
- Keycloak.

Application manifests use Kustomize bases and
development overlays.

Application containers have startup, readiness, and
liveness probes, resource requests and limits, and
preStop hooks.

Tilt builds application images from neighboring
repositories and deploys the assembled environment.

Dictionary Service currently has an HPA configured
with one to three replicas and a 70 percent CPU target.

The designated scaling service remains subject to
confirmation against the original project description.

Business services communicate using internal Kubernetes
Service names.

Edge and Keycloak are available through local port
forwards. RabbitMQ Management also has a local
administrative port forward for development.

## Continuous Integration and Delivery

Each application repository runs automated builds
and tests through GitHub Actions.

Successful main-branch builds publish container images
to GitHub Container Registry using both the full commit
SHA and latest tags.

The deployment repository validates Kubernetes manifests
through its own GitHub Actions workflow.

All five application pipelines and all ten image tags
were successfully verified on December 11, 2026.

## Architectural Decisions and Deviations

| Decision | Explanation |
|---|---|
| Separate Notification Service | Coordinates asynchronous work notifications and event forwarding. |
| Shared PostgreSQL instance | Simplifies local infrastructure while maintaining separate logical databases. |
| Local development port forwards | Support authentication, API testing, and RabbitMQ administration. |
| Custom Tilt image builds | Build directly from neighboring source repositories for local development. |
| JAR-based runtime images | Use Java 21 runtime containers instead of relying exclusively on Spring Boot buildpacks. |
| API-based demonstration | No Angular UI or cloud deployment bonus is claimed. |

## Known Limitations

- Publishing events after commit retains a possible dual-write gap.
- Notifications are persisted rather than delivered externally.
- Individual notification recipients are not selected.
- Shared platform services are single-instance development deployments.
- Development realm configuration contains local test credentials
  and is not suitable for production.
- Per-request consent checks do not cancel operations already in flight.
- The designated HPA target requires confirmation.
- Independent fresh-clone verification completed by Nikhil Patel. See independent-verification.md.

## Verification

- All 29 Docker Compose integration checks passed.
- All 29 Kubernetes integration checks passed.
- All five application images rebuilt from fresh source clones.
- All nine Kubernetes workloads reached Ready status.
- All three mandatory Kubernetes reliability demonstrations were performed.
- All five application CI/CD pipelines passed.
- All five GHCR packages and both tags per package were verified.

## Supporting Documentation

- [API and event contracts](contracts.md)
- [Sprint 2 demo script](demo.md)
- [Transcription integration evidence](transcription-integration.md)
- [Kubernetes setup and demonstrations](https://github.com/living-voices-team2/living-voices-deployment/tree/main/docs)
