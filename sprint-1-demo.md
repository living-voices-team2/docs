# Living Voices — Sprint 1 Demo

## Project Information

- Course: CSCI-P466 Software Engineering II
- Project: Living Voices
- Team: Group 2
- Members: Pratik, Ethan, and Nikhil
- GitHub: https://github.com/living-voices-team2

## Sprint Goal

Deliver a working microservice walking skeleton with
authenticated recording registration, consent management,
role-based access control, and reliable event consumption.

## 1. Fresh Clone and Platform Startup

### Prerequisites

- Git
- Docker Desktop and Docker Compose
- Java 21
- HTTPie
- Python 3
- Web browser
- Bash or Zsh-compatible terminal

Create a new workspace and clone the repositories:

    mkdir -p ~/Developer/LivingVoices-fresh
    cd ~/Developer/LivingVoices-fresh

    for repo in living-voices-deployment recording-service transcription-service dictionary-service edge-service docs; do
        git clone https://github.com/living-voices-team2/$repo.git
    done

Use an unused workspace and ensure that no previous
development services are occupying the required ports.

Configure the Keycloak hostname on macOS or Linux:

    grep -q '127.0.0.1 keycloak' /etc/hosts || echo '127.0.0.1 keycloak' | sudo tee -a /etc/hosts

On Windows, add the same entry to the system hosts file
using an administrator account.

Start Docker Desktop.

    cd ~/Developer/LivingVoices-fresh/living-voices-deployment
    docker compose -f docker/docker-compose.yml up -d
    docker compose -f docker/docker-compose.yml ps

Expected: PostgreSQL, Redis, RabbitMQ, and Keycloak
containers are running.

Verify infrastructure:

    docker exec postgres pg_isready -U user
    docker exec redis redis-cli ping
    docker exec rabbitmq rabbitmq-diagnostics -q ping

Expected: PostgreSQL accepts connections, Redis returns
PONG, and RabbitMQ responds successfully.

Check Keycloak:

    curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://keycloak:8080/realms/LivingVoices/.well-known/openid-configuration

Expected: HTTP 200.

If Keycloak is still starting, retry after startup completes.

### Start the four Spring Boot applications

Open four separate terminal tabs. Keep all applications
running throughout the demonstration.

On macOS, configure Java 21 in each terminal:

    export JAVA_HOME=$(/usr/libexec/java_home -v 21)
    export PATH="$JAVA_HOME/bin:$PATH"

On other operating systems, configure JAVA_HOME and PATH
for the installed Java 21 distribution.

Terminal 1 — Recording Service:

    cd ~/Developer/LivingVoices-fresh/recording-service
    ./gradlew bootRun

Terminal 2 — Transcription Service:

    cd ~/Developer/LivingVoices-fresh/transcription-service
    ./gradlew bootRun

Terminal 3 — Dictionary Service:

    cd ~/Developer/LivingVoices-fresh/dictionary-service
    ./gradlew bootRun

Terminal 4 — Edge Service:

    cd ~/Developer/LivingVoices-fresh/edge-service
    export KEYCLOAK_CLIENT_SECRET="living-voices-dev-edge-secret"
    ./gradlew bootRun

If a Gradle wrapper is not executable, run chmod +x gradlew
in that repository before starting it.

Open a fifth terminal for testing:

    for port in 9000 9001 9002 9003; do
        echo "===== Port $port ====="
        curl -sS -w "\nHTTP %{http_code}\n" "http://localhost:$port/actuator/health/readiness"
    done

Expected: All four endpoints return HTTP 200 and
{"status":"UP"}.

## 2. Authentication and Routing Through Edge

Before authentication:

    curl -i http://localhost:9000/user

Expected: HTTP 401 Unauthorized.

Open a private browser window and visit:

    http://localhost:9000/oauth2/authorization/keycloak

Log in as learner1 with password password.

Visit:

- http://localhost:9000/user
- http://localhost:9000/recording/whoami
- http://localhost:9000/transcription/whoami
- http://localhost:9000/dictionary/whoami

Expected: Every endpoint identifies learner1 with the
learner role. Each whoami endpoint identifies its own
microservice.

Close all private windows and open a new private window.

Repeat the login using committee1 with password password.

Visit the same four endpoints.

Expected: Every endpoint identifies committee1 with the
committee role.

This demonstrates Keycloak authentication, Redis-backed
sessions, gateway routing, token relay, and JWT validation
in the downstream services.

## 3. Main Business Task Through Edge

### Generate development test tokens

In the testing terminal:

    COMMITTEE_TOKEN=$(curl -fsS -X POST http://keycloak:8080/realms/LivingVoices/protocol/openid-connect/token -d "grant_type=password" -d "client_id=living-voices-test" -d "username=committee1" -d "password=password" | python3 -c 'import sys,json; print(json.load(sys.stdin)["access_token"])')

    LEARNER_TOKEN=$(curl -fsS -X POST http://keycloak:8080/realms/LivingVoices/protocol/openid-connect/token -d "grant_type=password" -d "client_id=living-voices-test" -d "username=learner1" -d "password=password" | python3 -c 'import sys,json; print(json.load(sys.stdin)["access_token"])')

Tokens expire after five minutes. Repeat these commands
if an authenticated request returns 401 due to expiration.

Do not print or share the access tokens.

### Create a public recording

    http POST http://localhost:9001/recordings "Authorization:Bearer $COMMITTEE_TOKEN" title="Sprint 1 Demo Recording" language="Gujarati" consentGranted:=true isPublic:=true

Expected: HTTP 201 Created, owner committee1, consentGranted
true, isPublic true, and version 1.

Save the returned recording ID:

    printf 'Enter the new public recording ID: '
    read PUBLIC_ID

In the authenticated committee browser window, visit:

    http://localhost:9000/recording/recordings/PUBLIC_ID

Replace PUBLIC_ID in the URL with the actual numeric ID.

Expected: HTTP 200 and the registered recording JSON.

Repeat using a separate learner browser session.

Expected: HTTP 200 because the recording is public and
consent has been granted.

Keep this public recording unchanged for the demonstration.

## 4. Recording API Business Rules

State-changing requests are sent directly to Recording
Service using development test tokens. Browser writes
through Edge would require a CSRF token.

### Public recording access

    http GET http://localhost:9001/recordings/$PUBLIC_ID "Authorization:Bearer $COMMITTEE_TOKEN"

    http GET http://localhost:9001/recordings/$PUBLIC_ID "Authorization:Bearer $LEARNER_TOKEN"

Expected: Both return HTTP 200.

### Unauthenticated access

    http GET http://localhost:9001/recordings/$PUBLIC_ID

Expected: HTTP 401 Unauthorized with a Bearer authentication
challenge and an empty response body.

### Committee registers a private recording

    http POST http://localhost:9001/recordings "Authorization:Bearer $COMMITTEE_TOKEN" title="Private Recording Test" language="Gujarati" consentGranted:=true isPublic:=false

Expected: HTTP 201 Created, version 1.

Save the returned ID:

    printf 'Enter the new private recording ID: '
    read PRIVATE_ID

### Unauthorized registration

    http POST http://localhost:9001/recordings "Authorization:Bearer $LEARNER_TOKEN" title="Unauthorized Recording" language="Gujarati" consentGranted:=true isPublic:=true

Expected: HTTP 403 Forbidden. The security filter returns
an empty body and an insufficient_scope Bearer challenge.

### Invalid registration

    http POST http://localhost:9001/recordings "Authorization:Bearer $COMMITTEE_TOKEN" title="" language="Gujarati" consentGranted:=true isPublic:=true

Expected: HTTP 400 with application/problem+json and
detail "Invalid request content."

### Nonexistent recording

    http GET http://localhost:9001/recordings/999999 "Authorization:Bearer $COMMITTEE_TOKEN"

Expected: HTTP 404 with application/problem+json and
detail "Recording with ID 999999 was not found."

### Private recording access

    http GET http://localhost:9001/recordings/$PRIVATE_ID "Authorization:Bearer $COMMITTEE_TOKEN"

Expected: HTTP 200.

    http GET http://localhost:9001/recordings/$PRIVATE_ID "Authorization:Bearer $LEARNER_TOKEN"

Expected: HTTP 403 with application/problem+json and
detail "Recording access denied".

### Unauthorized consent update

    http PUT http://localhost:9001/recordings/$PRIVATE_ID/consent "Authorization:Bearer $LEARNER_TOKEN" consentGranted:=true isPublic:=true

Expected: HTTP 403 Forbidden from the security filter.

### Owner updates recording privacy

    http PUT http://localhost:9001/recordings/$PRIVATE_ID/consent "Authorization:Bearer $COMMITTEE_TOKEN" consentGranted:=true isPublic:=true

Expected: HTTP 200, isPublic true, version 2.

    http GET http://localhost:9001/recordings/$PRIVATE_ID "Authorization:Bearer $LEARNER_TOKEN"

Expected: HTTP 200.

### Owner revokes consent

    http PUT http://localhost:9001/recordings/$PRIVATE_ID/consent "Authorization:Bearer $COMMITTEE_TOKEN" consentGranted:=false isPublic:=true

Expected: HTTP 200, consentGranted false, version 3.

    http GET http://localhost:9001/recordings/$PRIVATE_ID "Authorization:Bearer $COMMITTEE_TOKEN"

    http GET http://localhost:9001/recordings/$PRIVATE_ID "Authorization:Bearer $LEARNER_TOKEN"

Expected: Both return HTTP 403 with application/problem+json
and detail "Recording access denied".

### Automated ownership and concurrency verification

    cd ~/Developer/LivingVoices-fresh/recording-service

    JAVA_TOOL_OPTIONS="-Dapi.version=1.44" ./gradlew test --no-daemon --rerun-tasks

Expected: BUILD SUCCESSFUL.

Relevant tests:

- RecordingAccessTests.accessDecision
- RecordingRepositoryTests.onlyOwnerCanUpdateConsent
- RecordingRepositoryTests.conflictingUpdate
- RecordingControllerMvcTests.whenConflictingUpdateThen409

The repository test verifies actual database optimistic
locking. The controller test verifies that an optimistic
locking exception maps to HTTP 409 and a Problem Details
response.

Expected conflict detail:
"Recording was modified by another request."

The non-owner update and HTTP 409 cases were verified by
automated tests rather than separate manual HTTP requests.

## 5. RabbitMQ Event and Idempotent Consumer

Recording registration publishes a RecordingRegistered
event after the database transaction commits.

Return to the Transcription Service terminal.

Find the log corresponding to the public recording
created in Section 3:

    Recording <recordingId> registered. Event ID: <eventId>

Copy the actual event UUID from this log.

In the testing terminal:

    printf 'Enter the event UUID from the consumer log: '
    read EVENT_ID

Verify the event is stored in PostgreSQL:

    docker exec postgres psql -U user -d transcription -c "SELECT event_id, processed_at FROM processed_event WHERE event_id = '$EVENT_ID';"

Expected: Exactly one row containing the event UUID
and its original processing timestamp.

### Republish the event

Open:

    http://localhost:15672

Log in with username user and password password.

1. Open Queues and Streams.
2. Select recording-registered.transcription-service.
3. Expand Publish message.
4. Set the content_type property to application/json.
5. Enter the original event payload using the actual
   event UUID and public recording ID.

Generate the exact JSON to paste into the payload field:

    printf '{"eventId":"%s","recordingId":%s}\n' "$EVENT_ID" "$PUBLIC_ID"

6. Click Publish message.

Expected Transcription Service log:

    Duplicate event <eventId>: ignored

Query the database again:

    docker exec postgres psql -U user -d transcription -c "SELECT event_id, processed_at FROM processed_event WHERE event_id = '$EVENT_ID';"

Expected: Exactly one row with the original processing
timestamp unchanged.

This verifies that duplicate events do not cause repeated
processing.

Known limitation: A crash between transaction commit and
event publication may lose an event. A transactional
outbox is planned for a future sprint.

## 6. Redis Sessions and Rate Limiting

Log in through Edge as committee1 and visit:

    http://localhost:9000/recording/whoami

In the testing terminal:

    docker exec redis redis-cli KEYS '*'

Expected: Keys beginning with living-voices:edge:sessions:

The rate limiter uses:

- Replenish rate: 10 tokens per second.
- Burst capacity: 20 tokens.
- Requested tokens: 1 per request.

Start monitoring rate-limiting keys in the testing terminal:

    while true; do
        docker exec redis redis-cli --scan --pattern '*request_rate_limiter*'
        sleep 0.2
    done

In the authenticated Chrome window, open the Developer
Console using Command + Option + J on macOS or
Control + Shift + J on Windows/Linux.

Run the following JavaScript in the browser console:

    Promise.all(
        Array.from({length: 40}, () =>
            fetch("/recording/whoami").then(r => r.status)
        )
    ).then(results => console.log(
        results.reduce((counts, status) => {
            counts[status] = (counts[status] || 0) + 1;
            return counts;
        }, {})
    ));

Expected: A mixture of HTTP 200 and HTTP 429 responses.

Observed during integration testing on December 2, 2026:

    {200: 20, 429: 20}

The same result was observed twice. Exact counts may vary
with request timing.

The Redis monitoring terminal should display keys ending
in .tokens and .timestamp.

Press Control + C in the monitoring terminal to stop
the loop.

The rate-limiting keys expire quickly, so monitoring
during the request burst is necessary to observe them.

## 7. Jira Sprint Review

Open the team's Living Voices Jira project.

1. Open the Sprint 1 board.
2. Show completed stories and subtasks.
3. Show story point estimates and actual logged hours.
4. Open the Sprint 1 burndown chart.
5. Capture the burndown screenshot for sprint-1.md.
6. Discuss completed work and remaining backlog items.

Do not mark unfinished issues as completed.

## Integration Verification Summary

Initial verification performed by Pratik on December 2, 2026.

| Test | Result |
|---|---|
| Platform infrastructure | Passed |
| Four readiness endpoints | Passed |
| Unauthenticated access rejection | Passed |
| Learner authentication | Passed |
| Committee authentication | Passed |
| All three gateway routes | Passed |
| Recording retrieval through Edge | Passed |
| Recording registration | Passed |
| Input validation | Passed |
| Privacy and consent management | Passed |
| Role-based authorization | Passed |
| Nonexistent recording handling | Passed |
| Owner-only updates | Automated test passed |
| Optimistic locking | Automated test passed |
| HTTP 409 handling | Automated controller test passed |
| Recording automated test suite | BUILD SUCCESSFUL |
| RabbitMQ event delivery | Passed |
| Duplicate event handling | Passed |
| Redis session storage | Passed |
| Redis rate-limiting keys | Passed |
| Rate-limiting request burst | 20 HTTP 200, 20 HTTP 429 |

## Independent Fresh Clone Verification

- Verifier: Nikhil Patel
- Date: December 2, 2026
- Environment: Windows 11 with Ubuntu WSL
- Result: Passed
- Outstanding issues: None

Nikhil independently cloned the six project repositories
and completed the integration testing on his own machine.
The required functionality was successfully verified.

The Sprint 1 demonstration was recorded and uploaded to
the documentation repository.

Video: [Sprint 1 Demonstration](demo.mp4)

Duration: 4 minutes and 9 seconds, within the required
five-minute limit.

## Development Security Notice

All test credentials and client secrets used in this
demonstration are exclusively for local development.

Do not expose the services publicly or use these
credentials in production.
