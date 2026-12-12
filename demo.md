# Living Voices — Sprint 2 Final Demo

## Project Information

- Course: CSCI-P466 Software Engineering II
- Project: Living Voices
- Team: Group 2
- GitHub: https://github.com/living-voices-team2
- Demo script: Pratik Patel
- Demo video: Nikhil Patel
- Live demonstration target: 15 minutes

## Demonstration Schedule

| Time | Activity |
|---|---|
| 0:00–2:00 | Architecture and Kubernetes |
| 2:00–8:00 | Business flows, failure and fallback |
| 8:00–11:00 | Consent revocation signature challenge |
| 11:00–13:00 | Live Kubernetes demonstration |
| 13:00–15:00 | Results, limitations and buffer |

## Preparation Before the Demonstration

The environment should be prepared from fresh GitHub clones
on a machine that did not author the demo script.

Prerequisites:

- Git
- Docker Desktop
- Java 21
- minikube
- kubectl
- Tilt
- Python 3 and requests
- Web browser

Clone all seven repositories into an unused directory:

```bash
mkdir -p ~/Developer/LivingVoices-Demo
cd ~/Developer/LivingVoices-Demo

for repo in \
    living-voices-deployment \
    recording-service \
    transcription-service \
    dictionary-service \
    notification-service \
    edge-service \
    docs
do
    git clone --branch main \
        "https://github.com/living-voices-team2/$repo.git"
done
```

On macOS, activate Java 21:

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
export PATH="$JAVA_HOME/bin:$PATH"
java -version
```

Configure the local hosts file so that keycloak resolves
to 127.0.0.1.

On Windows, use the system hosts file and ensure the
hostname resolves from the environment running the demo.

Install the verification dependency:

```bash
python3 -m pip install requests
```

Ensure no competing Docker Compose environment or port
forward is using ports 9000, 8080 or 15672.

Start Docker Desktop and run:

```bash
minikube start -p living-voices \
    --driver=docker --cpus=4 --memory=6000

minikube addons enable metrics-server -p living-voices

cd ~/Developer/LivingVoices-Demo/living-voices-deployment

kubectl kustomize kubernetes/environments/development | \
    kubectl --context living-voices apply \
    --dry-run=server -f - -o name

tilt up --context living-voices
```

Leave Tilt running in the first terminal.

Open the Tilt dashboard at http://localhost:10350.

Wait until all nine workloads are ready.

Open a second terminal in the deployment repository for
the demonstration commands.

Prepare the development fixtures and verify the environment:

```bash
bash scripts/verify-kubernetes.sh
```

Expected: all 29 integration checks pass.

The verification creates synthetic local test data.

## 1. System Architecture — 2 Minutes

Open architecture.md and explain the application architecture.

Living Voices supports recording registration, consent
management, transcription, translation and dictionary access.

The application consists of five services:

- Edge Service
- Recording Service
- Transcription Service
- Dictionary Service
- Notification Service

The shared platform consists of:

- PostgreSQL
- Redis
- RabbitMQ
- Keycloak

Edge is the entry point for authenticated business requests.
Keycloak authenticates users and supplies role information.
Redis supports sessions and rate limiting.
PostgreSQL stores persistent application data.
RabbitMQ connects asynchronous workflows.

Show Kubernetes:

```bash
kubectl --context living-voices get pods

kubectl --context living-voices get deployments

kubectl --context living-voices get hpa

curl --fail http://localhost:9000/actuator/health/readiness
```

Expected:

- Nine ready workloads.
- Edge readiness reports UP.
- HPA reports CPU utilization when metrics are available.

Explain that Kustomize assembles the development environment
and Tilt builds and deploys the application images.

## 2. Key Business Flows — 6 Minutes

All business API requests in the integration demonstration
are routed through Edge Service.

The verification scripts establish authenticated sessions
and supply CSRF headers for authorized writes.

### Authentication

Open a private browser window and navigate to:

http://localhost:9000/oauth2/authorization/keycloak

Sign in using an account from the development realm.

Show:

- http://localhost:9000/user
- http://localhost:9000/recording/whoami
- http://localhost:9000/notification/whoami

Use separate authenticated sessions when demonstrating
different roles.

Development accounts are defined in the deployment
repository's Keycloak realm configuration.

Do not display passwords or access tokens unnecessarily.

### Recording and Dictionary Flow

From the deployment repository:

```bash
bash scripts/verify-kubernetes.sh
```

Explain the Recording and Dictionary section as it runs:

1. Committee member and learner authenticate.
2. A write without a CSRF header returns HTTP 403.
3. A committee member registers a recording.
4. A dictionary entry is created through Edge.
5. The learner reads and searches permitted entries.
6. The committee member revokes recording consent.
7. The learner can no longer retrieve the restricted entry.
8. Search excludes the restricted entry.
9. Unauthorized writes are rejected.

Expected: all 11 Recording and Dictionary checks pass.

### Transcription, Translation and Notifications

Explain the second section of the same integration script:

1. A committee member registers a recording.
2. RecordingRegistered is published to RabbitMQ.
3. Notification Service persists a transcription notification.
4. Notification Service publishes TranscriptionRequested.
5. Transcription Service creates available work.
6. A transcriber claims and submits the transcription.
7. TranscriptionCompleted is published.
8. Notification Service persists a translation notification.
9. A translator claims and submits translation work.
10. Completed content is retrieved.
11. Consent is revoked.
12. Further access by transcriber and translator is denied.

Expected: all 18 checks pass.

Explain that premature translation returns HTTP 409,
demonstrating enforcement of workflow ordering.

Show the RabbitMQ consumers:

```bash
kubectl --context living-voices exec deployment/rabbitmq -- \
    rabbitmqctl list_queues \
    name messages_ready messages_unacknowledged consumers
```

Expected queues:

- transcription-requested.transcription-service
- recording-registered.notification-service
- transcription-completed.notification-service

After successful processing, messages should be acknowledged
and each queue should have an active consumer.

Notifications are persisted in the database. Individual
email or external message delivery is not implemented.

### Safe Fallback

Ensure Dictionary and Recording each have one ready replica.

Run:

```bash
python3 scripts/demonstrations/degradation.py
```

Explain:

- Dictionary Service checks access synchronously with Recording.
- The authenticated user's JWT is relayed.
- Calls use timeouts, retries and a circuit breaker.
- When Recording becomes unavailable, Dictionary denies access.
- The script restores Recording Service automatically.

Expected:

- Baseline access returns HTTP 200.
- Outage requests are safely denied.
- Recovery returns HTTP 200.
- Dictionary pod identity remains unchanged.

If the script reports a failure, describe the actual result
rather than claiming success.

## 3. Signature Challenge — 3 Minutes

The Living Voices signature challenge concerns consent
revocation across recording and derived content.

Recording Service is the authoritative source of consent.

Transcription and Dictionary enforce access restrictions
using the source recording's current authorization state.

Previously issued authentication tokens do not by themselves
grant continued access to revoked recording content.

Refer to:

- signature-challenge.md
- transcription-integration.md

Show the consent revocation results from the integration run:

- Dictionary retrieval after revocation: HTTP 404.
- Restricted dictionary entries excluded from search.
- Unauthorized dictionary write: HTTP 403.
- Transcriber after revocation: HTTP 403.
- Translator after revocation: HTTP 403.

The earlier transcription integration measurements observed
access denial responses of 26.97 ms and 44.36 ms.

These are individual observed response times, not a
guaranteed maximum revocation time.

Show the additional hard-case tests and measurements
documented in the final signature challenge report.

Discuss limitations, including requests that were already
authorized and in progress before consent was revoked.

## 4. Live Kubernetes Demonstration — 2 Minutes

Use the self-healing demonstration.

For this live demonstration, show Transcription Service
pod replacement while another replica remains available.

Before this section, scale Transcription Service:

```bash
kubectl --context living-voices scale \
    deployment/transcription-service --replicas=2

kubectl --context living-voices rollout status \
    deployment/transcription-service --timeout=180s
```

Confirm both replicas are ready:

```bash
kubectl --context living-voices get pods \
    -l app=transcription-service
```

Open the authenticated transcriber browser session at:

http://localhost:9000/transcription/work

Confirm the endpoint returns successfully.

Delete one of the two pods:

```bash
POD=$(kubectl --context living-voices get pods \
    -l app=transcription-service \
    -o jsonpath='{.items[0].metadata.name}')

kubectl --context living-voices delete pod \
    "$POD" --wait=false

kubectl --context living-voices get pods \
    -l app=transcription-service -w
```

Refresh the authenticated work endpoint while Kubernetes
replaces the deleted pod.

Explain that Kubernetes maintains the desired replica count,
while the remaining ready replica can continue serving requests.

Stop the watch with Ctrl+C once the replacement is ready.

Restore the deployment:

```bash
kubectl --context living-voices scale \
    deployment/transcription-service --replicas=1

kubectl --context living-voices rollout status \
    deployment/transcription-service --timeout=180s
```

The measured results of all three mandatory Kubernetes
demonstrations are documented in the deployment repository's
docs/kubernetes.md.

They include:

- Rolling update with preStop: 2185 requests, zero failures.
- Rolling update without preStop: 2168 requests, 16 failures.
- Transcription self-healing: 11.00 seconds.
- Dictionary self-healing: 10.99 seconds.
- Safe dependency outage and automatic recovery.
- All three circuit breaker state transitions.

These are previously measured results. The live demonstration
should report its actual outcome.

## 5. Final Results and Limitations — 2 Minutes

Summarize the system:

- All five application services run on Kubernetes.
- All four platform services run on Kubernetes.
- All 29 Docker Compose integration checks passed.
- All 29 Kubernetes integration checks passed.
- All 22 Transcription Service automated tests passed.
- All three required Kubernetes demonstrations were performed.
- Kubernetes manifests passed CI validation.

Show GitHub Actions and published GHCR packages.

Confirm both latest and commit-SHA tags are accessible before
claiming that image publication is complete.

Discuss known limitations:

- Event publication after commit has a possible dual-write gap.
- Notifications are persisted rather than sent externally.
- Development platform services are single-instance deployments.
- No production availability or revocation-time guarantee is made.

## Independent Fresh Clone Verification

Pratik rebuilt all five applications from newly cloned
main branches on December 11, 2026.

All 29 integration checks passed using the existing
development Kubernetes cluster.

A separate-machine verification is still required.

Record the independent verifier, machine, date, results
and any setup issues after that test is completed.

## Supporting Documentation

- architecture.md
- contracts.md
- signature-challenge.md
- transcription-integration.md
- sprint-2.md

Kubernetes setup, demonstrations and raw evidence:

https://github.com/living-voices-team2/living-voices-deployment/tree/main/docs

## Previous Sprint

The Sprint 1 demonstration script is preserved in
sprint-1-demo.md.

The original Sprint 1 video remains in demo.mp4.

## Security Notice

All demonstration data and credentials are intended for
local development only.
