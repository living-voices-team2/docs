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
