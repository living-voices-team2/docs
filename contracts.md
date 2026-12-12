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
- Status: Updated to reflect the implemented Sprint 2 system.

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
| notification-service | 9004 | notification | /notification |

Notification Service is integrated into Docker Compose
and Kubernetes. It uses a separate PostgreSQL database
for persistent notifications and duplicate-event detection.

## Authentication and Security

- Realm: LivingVoices
- Issuer: http://keycloak:8080/realms/LivingVoices
- Edge client: edge-service
- Development test client: living-voices-test
- Existing roles: learner, committee, transcriber and translator.
- User identities come from authenticated JWT claims.
- Every business service validates incoming JWTs.
- Edge Service relays the authenticated user's token.
- Application-level errors use RFC 9457 Problem Details.

### Development Users

| User | Realm Roles |
|---|---|
| learner1 | learner |
| committee1 | committee |
| transcriber1 | learner, transcriber |
| translator1 | learner, translator |

The learner role preserves compatibility with existing
Recording Service authorization for public, consented recordings.

Private recording and community permissions require team approval.

Development authentication was verified through Edge
for committee, learner, transcriber and translator accounts.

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

Implementation: transcription-service PR #4.

22 local automated tests and both GitHub Actions checks passed.
End-to-end integration passed in Docker Compose and Kubernetes.

### Data Model

Table: transcription_work

- id: generated primary key.
- recordingId: unique source recording identifier.
- transcriberId: nullable authenticated username.
- translatorId: nullable authenticated username.
- transcribedText: nullable text.
- translatedText: nullable text.
- dateTranscribed: nullable completion timestamp.
- dateTranslated: nullable completion timestamp.

A null username represents an unclaimed assignment.
Schema changes use Flyway migrations.

### API Contracts

| Method | Path at Edge | Required Role |
|---|---|---|
| GET | /transcription/work | transcriber or translator |
| POST | /transcription/work/{id}/claim | matching work role |
| PUT | /transcription/work/{id}/transcription | assigned transcriber |
| PUT | /transcription/work/{id}/translation | assigned translator |
| GET | /transcription/work/{id} | transcriber or translator |

All operations require current source recording access.

Claim request example:

    {"type": "TRANSCRIPTION"}

Supported types: TRANSCRIPTION and TRANSLATION.

Claim response example:

    {
      "id": 1,
      "recordingId": 1,
      "type": "TRANSCRIPTION",
      "claimedBy": "transcriber1"
    }

Submission request example:

    {"content": "Completed transcription or translation text"}

Available work responses contain id, recordingId, and
availableTypes. Retrieval and submission responses contain
the authorized work record.

### Business Rules

- One work record per recording.
- Atomic database updates prevent duplicate claims.
- Translation requires completed transcription.
- Only the assigned user may submit the corresponding work.
- Submission content must not be blank.
- Completed submissions cannot currently be overwritten.
- Identity comes from the JWT preferred_username claim.
- User-facing operations check current recording access.
- Successful transcription raises TranscriptionCompleted.
- Successful responses return HTTP 200.

### Error Responses

- 400: invalid request.
- 401: unauthenticated request.
- 403: unauthorized role, ownership, or recording access.
- 404: work item not found.
- 409: work already claimed, completed, or unavailable.
- 503: recording authorization service unavailable.

The current implementation consumes TranscriptionRequested
from Notification Service. The previous direct RecordingRegistered
consumer was replaced during Sprint 2 integration.

## Dictionary Service — Alexis

Jira: LV-16, LV-17, LV-60

### Proposed Data Model

- id
- word
- translation
- recordingId
- transcriptionId
- dictionaryUserId

### API Contracts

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

Entry creation returned HTTP 201 during integration testing.
Successful reads return HTTP 200.

Exact role permissions, search behavior, and request
validation require team approval.

## Notification Service — Ethan

Jira: LV-59

### Implemented Notification Responsibilities

Notification Service coordinates notifications between
Recording Service and Transcription Service.

1. Recording Service registers a recording.
2. Recording Service publishes RecordingRegistered.
3. Notification Service receives the event.
4. Notification Service persists a transcription notification
   and publishes TranscriptionRequested after commit.
5. Transcription Service creates available work.
6. A transcriber claims and completes transcription.
7. Transcription Service publishes TranscriptionCompleted.
8. Notification Service persists a translation notification.
9. A translator claims and completes translation.

Notifications should correspond to available work and
must respect current consent and access restrictions.

- Use durable RabbitMQ consumer groups.
- Persist processed event identifiers.
- Prevent duplicate notification side effects.
- Publish forwarded events after database commit.
- Provide automated tests and health endpoints.

Real email or SMS delivery is not assumed to be required.

If Notification Service exposes an API, it must validate
JWTs and enforce agreed authorization rules.

Notification Service must not expose protected recording
content to unauthorized users.

Notifications are persisted in PostgreSQL.
External delivery and individual recipient selection are not implemented.
The service exposes an authenticated whoami endpoint through Edge.

## RabbitMQ Event Contracts

### RecordingRegistered

- Destination: recording-registered
- Producer: recording-service
- Producer binding: recordingRegistered-out-0
- Consumer: notification-service
- Consumer binding: recordingRegistered-in-0
- Content type: application/json

Payload:

    {
      "eventId": "c8f04996-449e-4aad-8687-0813b04e1631",
      "recordingId": 1
    }

Active durable queue:

- recording-registered.notification-service

The direct Transcription Service consumer is no longer
part of the final event flow.

### TranscriptionRequested

- Destination: transcription-requested
- Producer: notification-service
- Consumer: transcription-service
- Producer binding: transcriptionRequested-out-0
- Consumer binding: transcriptionRequested-in-0
- Consumer group: transcription-service
- Durable queue: transcription-requested.transcription-service
- Content type: application/json

Payload:

    {
      "eventId": "6f1c2a52-3c1b-4b8e-9f43-0d1e9a7d5c11",
      "recordingId": 1
    }

The forwarded event initializes available transcription work.

The forwarded event requires its own unique eventId.
Work creation remains idempotent by recordingId.

Implemented and verified through end-to-end integration testing.

### TranscriptionCompleted

- Destination: transcription-completed
- Producer: transcription-service
- Producer binding: transcriptionCompleted-out-0
- Consumer: notification-service
- Consumer binding: transcriptionCompleted-in-0
- Consumer group: notification-service
- Durable queue: transcription-completed.notification-service
- Content type: application/json

Payload:

    {
      "eventId": "960fef58-3fd3-4cf1-a452-fffb37cb0351",
      "recordingId": 1
    }

Published after successful transcription submission commits.

Notification Service uses this event to persist a
translation notification indicating that work is available.

The publisher passed a real RabbitMQ integration test.
Notification Service consumption and persistence were verified.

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

Implemented resilient caller: dictionary-service.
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
- Connect timeout: 1 second.
- Read timeout: 2 seconds.
- Retry only transient failures.
- Maximum attempts: 3.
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

Recording Service is the authoritative source of consent
and recording access permissions.

Transcription and Dictionary Services must enforce source
recording restrictions according to the agreed design.

Transcription Service relays the user's JWT to
GET /recordings/{id} when checking source recording access.

- No cached authorization decisions.
- Connect timeout: 1 second.
- Read timeout: 2 seconds.
- Denied recording access prevents protected operations.
- Unavailable authorization returns HTTP 503.
- Previously authorized tokens must not bypass revocation.

Local tests verify JWT relay, simulated revocation,
authorization denial, service failure, and recovery.

### Remaining Verification and Limitations

- Cross-service consent revocation tests passed in both environments.
- Worst-case revocation time measurement.
- Private recording and community access rules.
- Concurrent revocation and submission race conditions.
- Required hard cases from the original project description.
- Notification behavior following consent revocation.

Per-request authorization does not guarantee cancellation
of operations already in flight at the time of revocation.

Transcription Service does not currently implement retry
or a circuit breaker. Required resilient authorization
is tracked separately under LV-60.

Evidence and limitations will be recorded in:

docs/signature-challenge.md

## Edge Service and CSRF

Jira: LV-61
Owner: Ethan

- All user-facing business flows must work through Edge Service.
- Existing routes and token relay must remain functional.
- Notification Service routing is available through /notification.
- CSRF protection remains enabled.
- Edge issues the XSRF-TOKEN cookie.
- State-changing requests provide the X-XSRF-TOKEN header.
- Requests missing the required CSRF token return HTTP 403.

## Kubernetes and Deployment

Jira: LV-63, LV-64, LV-65, LV-66

The shared platform and all five application services
run inside a local minikube cluster.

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

## Outstanding Requirements and Decisions

The following items require confirmation against the
original project description or additional team evidence:

1. Community membership and recording access rules.
2. Project-specific signature challenge guarantees and measurements.
3. Whether additional consent-related events are required.
4. The designated HPA scaling service.
5. Whether additional notification behavior is required.

The implemented transcription, translation, dictionary,
notification, and authorization flows have passed
end-to-end integration verification.

## Contract Approval

This Sprint 2 section documents implemented interfaces,
observed verification results, and outstanding requirements.

Contract changes require a reviewed pull request.

## Final Sprint 2 Implementation Verification

Verified on December 11, 2026.

### Application Integration

- Five application services integrated.
- Four platform services integrated.
- All 29 Docker Compose integration checks passed.
- All 29 Kubernetes integration checks passed.
- All nine Kubernetes workloads reached Ready status.
- Authentication and CSRF protection verified through Edge.
- Recording, transcription, translation and dictionary flows verified.
- Notification persistence verified.
- Cross-service consent revocation verified.

### Resilience

Dictionary Service implements synchronous recording
authorization with JWT relay, timeouts, retry,
exponential backoff and a circuit breaker.

Dependency outage testing verified safe denial,
circuit breaker opening and recovery without restarting
Dictionary Service.

### CI/CD

All five application pipelines passed on main.

All five public GHCR packages were verified using both
the latest tag and the full main-branch commit SHA.

Both tags resolved to the same image digest for each service.

### Kubernetes

The development environment uses Kustomize and Tilt.

Dictionary Service currently has an autoscaling/v2 HPA
with a minimum of one replica, maximum of three replicas,
and a CPU utilization target of 70 percent.

The designated scaling service still requires confirmation
against the original project description.

All three mandatory Kubernetes reliability demonstrations
were performed and documented.

### Remaining Verification and Limitations

- Independent fresh-clone execution confirmed by Nikhil Patel. See independent-verification.md.
- Project-specific signature challenge requirements and measurements.
- Confirmation of the designated autoscaling service.
- Confirmation of community-specific authorization requirements.
- Event publication after commit retains a possible dual-write gap.
- External notification delivery is not implemented.
- Per-request consent checks cannot guarantee cancellation of
  requests already in progress when consent is revoked.

This section records observed implementation results.
It does not imply that every originally proposed interface
was implemented or that all outstanding requirements were verified.

### Supporting Evidence

- transcription-integration.md
- demo.md
- https://github.com/living-voices-team2/living-voices-deployment/blob/main/docs/kubernetes.md
- https://github.com/orgs/living-voices-team2/packages
