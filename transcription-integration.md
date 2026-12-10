# Sprint 2 — Transcription Integration Evidence

## Test Information

- Date: December 9, 2026
- Developer: Pratik Patel
- Jira: LV-14, LV-15, LV-58
- Environment: Local development with Docker Compose
- Authentication: Keycloak JWTs
- Database: PostgreSQL 17
- Messaging: RabbitMQ 4

## Implementation References

- Transcription Service PR #4
- Deployment Keycloak configuration PR #4
- Updated contracts PR #5

## Automated Testing

- 22 automated tests passed.
- Zero failures, errors, or skipped tests.
- GitHub Actions push and pull request checks passed.

## Live Integration Results

| Test | Expected | Actual | Result |
|---|---|---|---|
| Recording Service health | UP | UP | PASS |
| Transcription Service health | UP | UP | PASS |
| Keycloak transcriber authentication | Success | Success | PASS |
| Keycloak translator authentication | Success | Success | PASS |
| Recording registration | Created | Recording 3 | PASS |
| RabbitMQ work initialization | Created | Work 1 | PASS |
| Claim transcription | 200 | 200 | PASS |
| Duplicate claim | 409 | 409 | PASS |
| Premature translation claim | 409 | 409 | PASS |
| Submit transcription | 200 | 200 | PASS |
| Duplicate transcription submission | 409 | 409 | PASS |
| Translation becomes available | Available | Available | PASS |
| Claim translation | 200 | 200 | PASS |
| Submit translation | 200 | 200 | PASS |
| Retrieve completed work | Both texts saved | Both texts saved | PASS |
| Available translation list | Empty | Empty | PASS |

## RabbitMQ Event Evidence

Recording registration event:

    Timestamp: 2026-12-09 20:56:20.580 EST
    Recording 3 registered. Work initialized.
    Event ID: 41cc8f3e-ad81-4f68-b460-80efbec46150

Transcription completion event:

    Timestamp: 2026-12-09 20:58:44.251 EST
    TranscriptionCompleted handed to binder for recording 3.
    Event ID: d6e2284a-fec5-43b8-90ef-b083d32bc522

The registration event successfully initialized work.

The completion event was handed to the RabbitMQ binder.
Notification Service receipt was not tested.

## LV-58 — Consent Revocation

Recording Service is the authoritative source of consent.

Transcription Service checks current recording permissions
by relaying the authenticated user's JWT to Recording Service.

Authorization decisions are not cached.

### Test Procedure

1. Authenticate committee, transcriber, and translator users.
2. Register a public recording with consent granted.
3. Complete transcription and translation.
4. Verify both work users can retrieve completed content.
5. Revoke consent while keeping public visibility unchanged.
6. Reuse the same JWTs to request protected content.
7. Verify access denial and measure elapsed time.

### Results

| Operation | Expected | Actual |
|---|---|---|
| Transcriber access before revocation | 200 | 200 |
| Translator access before revocation | 200 | 200 |
| Committee revokes consent | 200 | 200 |
| Transcriber access after revocation | 403 | 403 |
| Translator access after revocation | 403 | 403 |
| Direct transcriber recording access | 403 | 403 |
| Direct translator recording access | 403 | 403 |

Recording consent changed from true to false.
Recording visibility remained public.
Recording version increased from 1 to 2.

### Observed Revocation Timing

| User | Elapsed Time After Revocation Response |
|---|---:|
| Transcriber | 26.97 ms |
| Translator | 44.36 ms |

Both users were denied access on their first request
after the successful revocation response.

Previously issued JWTs did not bypass consent restrictions.

These are observed timings from sequential local requests,
not guaranteed worst-case revocation times.

### Remaining Limitations

- Concurrent in-flight requests during revocation require testing.
- Private recording and community permissions require verification.
- Dictionary Service revocation behavior requires integration testing.
- Final Notification Service routing remains pending.
- Notification Service receipt of completion events is unverified.
- Completion event publication does not use a transactional outbox.
- Edge Service and Kubernetes integration remain pending.
- Full signature challenge acceptance requires team verification.

## Conclusion

The core transcription and translation workflows passed
live integration testing using actual authentication,
databases, RabbitMQ, and Recording Service authorization.

Consent revocation prevented subsequent retrieval of
protected transcription and translation content using
previously issued JWTs.

This document contributes Transcription Service evidence
to the team's final signature challenge report.
