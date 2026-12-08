# Living Voices — Sprint 1 Contracts

## Project Information

- Project: Living Voices
- Team: Group 2
- Members: Pratik, Ethan, and Nikhil

## Services

| Service | Port | Database | Edge Prefix |
|---|---|---|---|
| edge-service | 9000 | N/A | N/A |
| recording-service | 9001 | recording | /recording |
| transcription-service | 9002 | transcription | /transcription |
| dictionary-service | 9003 | dictionary | /dictionary |

## Platform Configuration

| Component | Port |
|---|---|
| PostgreSQL | 5432 |
| Redis | 6379 |
| RabbitMQ | 5672 |
| RabbitMQ Management | 15672 |
| Keycloak | 8080 |

## Authentication

- Realm: LivingVoices
- Issuer: http://keycloak:8080/realms/LivingVoices
- Edge client: edge-service
- Development test client: living-voices-test

## Roles

- learner: Access public recordings with consent.
- committee: Register recordings, access recordings with consent, and update consent and privacy settings for recordings they own.

## Main Business Task

Recording registration, consent management, and access control based on user permissions.

## API Contract

| Method | Path at Edge | Required Role | Request Body | Responses |
|---|---|---|---|---|
| POST | /recording/recordings | committee | title, language, consentGranted, isPublic | 201 Created, 400, 401, 403 |
| GET | /recording/recordings/{id} | learner or committee | None | 200 OK, 401, 403, 404 |
| PUT | /recording/recordings/{id}/consent | committee (owner only) | consentGranted, isPublic | 200 OK, 400, 401, 403, 404, 409 |

### Business Rules

- Only committee members can register recordings.
- Learners can access public recordings with consent.
- Committee members can access public and private recordings with consent.
- Neither role can access recordings without consent.
- Only committee members who own a recording can update its consent and privacy settings.
- Concurrent modifications are protected by optimistic locking.

### Validation

- title: required, nonblank, maximum 255 characters.
- language: required, nonblank, maximum 50 characters.
- consentGranted: required boolean.
- isPublic: required boolean.
- Recording ownership is determined from the authenticated username.

Application-level errors use RFC 9457 Problem Details (application/problem+json).

## Event Contract

- Event: RecordingRegistered
- Destination: recording-registered
- Producer: recording-service
- Consumer: transcription-service
- Consumer group: transcription-service
- Each event must contain a unique eventId to prevent duplicate processing.

### Event Payload

    {
      "eventId": "c8f04996-449e-4aad-8687-0813b04e1631",
      "recordingId": 1
    }

- eventId: UUID identifying the unique event.
- recordingId: Long identifying the registered recording.
- Message format: application/json.
- Producer binding: recordingRegistered-out-0.
- Consumer binding: recordingRegistered-in-0.
- Durable queue: recording-registered.transcription-service.

### Event Processing

The Recording Service publishes the event after the database transaction successfully commits.

The Transcription Service inserts the eventId into its processed_event table using INSERT ... ON CONFLICT DO NOTHING.

New events are registered and logged. Duplicate events are ignored and logged.

Future business side effects should occur in the same transaction as the processed event insertion.

### Integration Verification

On December 2, 2026:

- Recording registration returned HTTP 201.
- The recording was saved in PostgreSQL.
- RabbitMQ automatically delivered the event.
- The Transcription Service successfully consumed the event.
- Republishing the same event UUID was ignored.
- The database row count and processing timestamp remained unchanged.

### Known Limitation

If the application crashes between the database commit and event publication, the event may be lost (the dual-write problem). A transactional outbox will address this in a later sprint.

## Status

API and event contracts defined and event integration verified. Pending team approval.
Future contract changes require a pull request approved by all three members.

---

# Living Voices — Sprint 2 Contracts

## Project Information

- Project: Living Voices
- Team: Group 2
- Members: Pratik Patel, Ethan Pautsch, Nikhil Patel, Alexis
- Sprint: Sprint 2 — Final Sprint
- Deadline: December 11, 2026, 11:59 PM
- Status: Proposed contracts pending team approval.

The Sprint 1 contracts above remain the verified baseline.
Changes to existing interfaces must be agreed upon by the team.

## Service Ownership

| Service | Owner |
|---|---|
| recording-service | Nikhil |
| transcription-service | Pratik |
| dictionary-service | Alexis |
| notification-service | Ethan |
| edge-service | Ethan |
| Platform infrastructure | Pratik |
| Kustomize and Tilt | Alexis |
| CI/CD coordination | Ethan |

Each service owner is responsible for implementation,
database migrations, authorization, automated tests,
application manifests, and CI/CD configuration.

## Updated Service Configuration

| Service | Local Port | Database | Edge Prefix |
|---|---|---|---|
| edge-service | 9000 | N/A | N/A |
| recording-service | 9001 | recording | /recording |
| transcription-service | 9002 | transcription | /transcription |
| dictionary-service | 9003 | dictionary | /dictionary |
| notification-service | 9004 (proposed) | notification (proposed) | /notification (if needed) |

Notification Service was introduced during the
architecture meeting. Its exact notification behavior
and API requirements must be confirmed by the team.

A separate notification database is proposed to
support persistent duplicate-event detection.
Ethan and Pratik will coordinate its initialization.

## Authentication and Security

- Realm: LivingVoices
- Issuer: http://keycloak:8080/realms/LivingVoices
- Edge client: edge-service
- Development test client: living-voices-test
- Existing roles: learner and committee.
- User identities must come from authenticated tokens.
- Every business service validates incoming JWTs.
- Edge Service relays the authenticated user's token.
- Application-level errors use RFC 9457 Problem Details.

Existing Sprint 1 role restrictions remain in effect
unless explicitly revised through an approved contract change.

## Recording Service — Nikhil

Jira: LV-57, LV-58

### Proposed Data Model Extensions

Based on the architecture meeting:

- Recording: id, title, language, owner, consent, visibility.
- Language: id, name.
- Community: id, name.
- RecordingCommunity: recordingId, communityId, status.

Preserve existing recording identifiers, consent behavior,
and optimistic locking when extending the schema.

All schema changes must use Flyway migrations.

### Existing API Contracts

| Method | Path at Edge | Required Role |
|---|---|---|
| POST | /recording/recordings | committee |
| GET | /recording/recordings/{id} | learner or committee |
| PUT | /recording/recordings/{id}/consent | committee, owner only |

### Proposed Additional APIs

| Method | Path at Edge | Purpose |
|---|---|---|
| GET | /recording/languages | List languages |
| POST | /recording/languages | Create a language |
| GET | /recording/communities | List communities |
| POST | /recording/communities | Create a community |
| PUT | /recording/recordings/{id}/communities/{communityId} | Update community permissions |

The exact community permission rules, request bodies,
membership representation, and role requirements must
be agreed upon before implementation.

Administrative changes must be restricted to authorized
committee members, subject to the agreed project rules.

## Transcription Service — Pratik

Jira: LV-14, LV-15, LV-58

### Proposed Data Model

- id
- recordingId
- transcriberId
- translatorId
- transcribedText
- translatedText
- dateTranscribed
- dateTranslated

Claim state and concurrency controls must also be
represented in the service's data model.

### Proposed API Contracts

| Method | Path at Edge | Purpose |
|---|---|---|
| GET | /transcription/work | View available work |
| POST | /transcription/work/{id}/claim | Claim work |
| PUT | /transcription/work/{id}/transcription | Submit transcription |
| PUT | /transcription/work/{id}/translation | Submit translation |
| GET | /transcription/work/{id} | Retrieve permitted content |

### Business Rules

- Only authorized users may claim or submit work.
- Concurrent claims must not incorrectly assign the same
  work to multiple users.
- Submission identity comes from the authenticated token.
- Submission must respect the agreed work ownership rules.
- Recording consent and access restrictions must be enforced.
- Restricted content must not be returned to unauthorized users.
- Existing RecordingRegistered event consumption is preserved.

Proposed successful responses are HTTP 200 or 201,
depending on the operation.

Invalid input returns 400, missing authentication 401,
denied access 403, missing resources 404, and conflicting
claims or updates 409.

Exact role permissions and request bodies require team approval.

## Dictionary Service — Alexis

Jira: LV-16, LV-17, LV-60

### Proposed Data Model

- id
- word
- translation
- recordingId
- transcriptionId
- dictionaryUserId

### Proposed API Contracts

| Method | Path at Edge | Purpose |
|---|---|---|
| POST | /dictionary/entries | Create dictionary entry |
| GET | /dictionary/entries | Browse dictionary entries |
| GET | /dictionary/entries?query={word} | Search dictionary entries |
| GET | /dictionary/entries/{id} | Retrieve dictionary entry |

### Business Rules

- Entries reference their source recording and transcription.
- Entries are persisted in the Dictionary Service database.
- Users must not access entries derived from recordings
  they are not authorized to access.
- User identity must come from the authenticated token.
- Invalid and unauthorized requests are rejected.
- Schema changes use Flyway migrations.

Entry creation is proposed to return HTTP 201.
Successful reads return HTTP 200.

Exact role permissions, search behavior, and request
validation require team approval.

## Notification Service — Ethan

Jira: LV-59

### Proposed Responsibilities

- Receive asynchronous events published by Recording Service.
- Use a separate durable RabbitMQ consumer group.
- Detect duplicate events using persistent event identifiers.
- Perform the notification behavior agreed upon by the team.
- Provide automated tests and health endpoints.

Real email or SMS delivery is not assumed to be required.

If Notification Service exposes an API, it must validate
JWTs and enforce agreed authorization rules.

Notification Service must not expose protected recording
content to unauthorized users.

## RabbitMQ Event Contracts

### RecordingRegistered

- Destination: recording-registered
- Producer: recording-service
- Existing consumer: transcription-service
- Proposed additional consumer: notification-service
- Content type: application/json

Payload:

{
  "eventId": "c8f04996-449e-4aad-8687-0813b04e1631",
  "recordingId": 1
}

Existing producer binding:

- recordingRegistered-out-0

Consumer binding in each subscribing service:

- recordingRegistered-in-0

Durable queues:

- recording-registered.transcription-service
- recording-registered.notification-service (proposed)

Each service has its own consumer group so both services
can receive the same event independently.

### ConsentRevoked — Proposed Event

- Destination: consent-revoked
- Producer: recording-service
- Proposed consumers: services that need to react to revocation.

Payload:

{
  "eventId": "6f1c2a52-3c1b-4b8e-9f43-0d1e9a7d5c11",
  "recordingId": 1
}

The team must confirm the required consumers and whether
additional consent-change events are necessary.

### Event Processing Rules

- Event names describe completed business actions.
- Every event contains a unique eventId.
- Events are published after the database transaction commits.
- Each consuming service uses its own durable consumer group.
- Every consumer implements persistent duplicate detection.
- Duplicate events must not repeat business side effects.
- Database side effects and processed-event insertion should
  occur in the same transaction.
- Additional required events must be documented before coding.

The transactional outbox remains an optional improvement
to the existing dual-write limitation.

## Synchronous Authorization and Resilience

Jira: LV-60
Assignment: B.1-B.3

Proposed caller: dictionary-service.
Called service: recording-service.

Transcription Service must also enforce recording access
where required.

The exact required caller must be confirmed against
the original Living Voices project description.

The caller can reuse the existing Recording Service
recording retrieval endpoint for access verification,
provided its authorization semantics meet the requirement.

### Required Behavior

- Relay the authenticated user's JWT.
- Connect timeout: 1 second (proposed).
- Read timeout: 2 seconds (proposed).
- Retry only transient failures.
- Maximum attempts: 3 (proposed).
- Use exponential backoff.
- Do not retry permanent 4xx responses.
- Configure a Resilience4j circuit breaker.
- Deny access if authorization cannot be established.

A RabbitMQ event or stale cached permission must not be
treated as proof of current authorization.

### Required Tests

- Normal successful authorization.
- Two HTTP 503 responses followed by success.
- Permanent failure resulting in a safe deny fallback.
- Unauthorized access.
- Circuit breaker opening and recovery.

## Signature Challenge

Jira: LV-58
Lead: Nikhil

Recording Service is the authoritative source for recording
consent and permission information.

Transcription and Dictionary Services must enforce source
recording restrictions according to the agreed design.

Required revocation behavior, hard cases, and measurements
must follow the original Living Voices project description.

Evidence and limitations will be recorded in:

docs/signature-challenge.md

## Edge Service and CSRF

Jira: LV-61
Owner: Ethan

- All user-facing business flows must work through Edge Service.
- Existing routes and token relay must remain functional.
- Notification routing is added if Notification exposes an API.
- CSRF protection remains enabled.
- Edge issues the XSRF-TOKEN cookie.
- State-changing requests provide the X-XSRF-TOKEN header.
- Requests missing the required CSRF token return HTTP 403.

## Kubernetes and Deployment

Jira: LV-63, LV-64, LV-65, LV-66

The shared platform and all implemented application services
will run inside a local minikube cluster.

Platform services:

- PostgreSQL
- Redis
- RabbitMQ
- Keycloak

Deployment requirements:

- Kubernetes Deployments and Services.
- Environment-specific configuration through environment
  variables, ConfigMaps, and Secrets.
- Kustomize bases and development overlays.
- Startup, readiness, and liveness probes.
- Graceful shutdown and preStop hooks.
- Resource requests and limits.
- HPA for the scaling service specified by the project.
- One root Tiltfile for the entire system.
- Internal application communication using Kubernetes DNS.
- Business services are not exposed directly outside the cluster.

Local development with Docker Compose remains supported.

## CI/CD

Jira: LV-62

- Automated tests run on pull requests.
- Successful main branch builds publish images to GHCR.
- Images are tagged with the commit SHA and latest.
- Deployment manifests are assembled and validated in CI.
- Each service owner applies the shared workflow.

## Team Working Agreement

- Update Jira statuses after each work session.
- Log actual hours spent on subtasks.
- Include Jira issue IDs in branch names and commits.
- Review pull requests before merging.
- Perform full-system integration on Wednesday, December 9.
- Target complete Kubernetes deployment by Thursday evening.
- Reserve Friday for final verification and submission.

## Pending Contract Decisions

Before implementing affected interfaces, the team must confirm:

1. Exact role permissions for transcription and dictionary work.
2. Claiming and submission request and response formats.
3. Community membership and recording access rules.
4. Notification triggers, recipients, and required behavior.
5. Required synchronous authorization caller and endpoint.
6. Required consent revocation guarantees and measurements.
7. Required additional RabbitMQ events and consumers.
8. The designated HPA scaling service.

## Approval

This Sprint 2 section is a proposed extension of the
Sprint 1 contracts, not a statement of completed implementation.

All four team members must agree to shared interfaces.
Contract changes require a reviewed pull request.
Each member's agreement must be recorded before the
affected interfaces are implemented.
