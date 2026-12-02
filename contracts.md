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

still a work in progress

## Event Contract

- Proposed event: RecordingRegistered
- Destination: recording-registered
- Producer: recording-service
- Consumer: transcription-service
- Consumer group: transcription-service
- Each event must contain a unique eventId to prevent duplicate processing.

The exact JSON payload will be finalized by the team.

### Known Limitation

If the application crashes between the database commit and event publication, the event may be lost (the dual-write problem). A transactional outbox will address this in a later sprint.

## Status

API contract defined. Event contract pending finalization.
Future contract changes require a pull request approved by all three members.
