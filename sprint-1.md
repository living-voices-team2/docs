# Living Voices — Sprint 1 Review and Retrospective

## Project Information

- Course: CSCI-P466 Software Engineering II
- Project: Living Voices
- Team: Group 2
- Members: Pratik Patel, Ethan Pautsch, Nikhil Patel
- Sprint: Sprint 1
- Review date: December 2, 2026
- GitHub: https://github.com/living-voices-team2

## Sprint Goal

Deliver a working microservice architecture with authenticated
recording registration, consent management, role-based access
control, and event communication between services.

## Sprint Review

### Technical Accomplishments

- Established the GitHub organization and six repositories.
- Created the Jira product backlog and sprint backlog.
- Configured PostgreSQL, Redis, RabbitMQ, and Keycloak.
- Implemented four secured Spring Boot services.
- Configured GitHub Actions and branch protection.
- Implemented recording registration and validation.
- Implemented recording privacy and consent management.
- Implemented role-based and owner-based access control.
- Implemented database optimistic locking.
- Implemented RabbitMQ event publication after commit.
- Implemented idempotent event consumption.
- Implemented Edge Service authentication and routing.
- Verified Redis-backed sessions and rate limiting.
- Completed API contracts and integration documentation.

### Integration Testing Results

| Test | Result |
|---|---|
| All four service readiness endpoints | Passed |
| Unauthenticated access rejection | Passed |
| Learner authentication | Passed |
| Committee authentication | Passed |
| Gateway routing and token relay | Passed |
| Recording registration and retrieval | Passed |
| Recording validation | Passed |
| Privacy and consent management | Passed |
| Role-based access control | Passed |
| Owner-only updates | Automated test passed |
| Optimistic locking | Automated test passed |
| HTTP 409 conflict handling | Automated controller test passed |
| Recording automated test suite | BUILD SUCCESSFUL |
| RabbitMQ event delivery | Passed |
| Duplicate event detection | Passed |
| Redis session storage | Passed |
| Redis rate-limiting keys | Passed |
| Rate-limiting request burst | 20 HTTP 200, 20 HTTP 429 |

### Independent Fresh Clone Verification

- Verifier: Nikhil Patel
- Date: December 2, 2026
- Environment: Windows 11 with Ubuntu WSL
- Result: Fresh clone and integration testing completed successfully.
- Outstanding issues: None.

### Sprint Review Video

- Responsible member: Nikhil Patel
- Video: [Sprint 1 Demonstration](demo.mp4)
- Actual duration: 4 minutes and 9 seconds
- Maximum duration: Five minutes
- Duration requirement: Met

## Sprint Metrics

- Total Sprint 1 stories: 9
- Total recorded story points: 35
- Completed story points: 35 (as recorded in Jira)
- Remaining story points: 0
- Completed subtasks: 36 of 36
- Total estimated effort: 27 hours
- Total logged effort: 27 hours and 35 minutes
- Total available capacity: 30 hours

### Estimated versus Actual Hours

| Team Member | Estimated Hours | Actual Hours | Difference |
|---|---:|---:|---:|
| Pratik | 9h | 9h 35m | +35m |
| Ethan | 8h | 8h | 0m |
| Nikhil | 10h | 10h | 0m |
| Total | 27h | 27h 35m | +35m |

### Estimate versus Actual Reflection

The team originally estimated 27 hours of work, leaving
a three-hour buffer within the available 30-hour capacity.
According to Jira, the team logged 27 hours and 35 minutes,
approximately 2.16% above the original estimate.

Pratik exceeded his estimate by 35 minutes, while Ethan
and Nikhil's logged hours matched their original estimates.

Additional troubleshooting was required for Docker Compose,
Keycloak, CI/CD configuration, and integration testing.
Although the team stayed within its available capacity,
some work logs and story point estimates were entered late.

For Sprint 2, the team should record time and update task
statuses throughout development to improve estimation
accuracy and make progress easier to track.

## Burndown Chart

![Sprint 1 Burndown Chart](images/sprint-1-burndown.png)

Some story point estimates and issue statuses were entered
late in the sprint. As a result, the burndown chart does
not fully represent the team's day-to-day development
progress. We also need to improve how we establish and
track the sprint timeline.

## Team Retrospective

### Pratik Patel

#### What went well?

We divided the workload effectively, which allowed each
team member to work independently on their assigned tasks.
Setting up the shared infrastructure early helped ensure
that the services could work together. Our pull request
and CI/CD processes also worked well. We successfully
integrated all four services and verified authentication,
routing, recording functionality, event communication,
and duplicate event handling.

#### What did not go well?

We could have done a better job keeping Jira updated
throughout the sprint. Some story points and statuses
were entered late, affecting the accuracy of the burndown
chart. Configuration and dependency issues also required
additional troubleshooting. Earlier integration testing
could have helped identify these issues sooner.

#### What would you change for Sprint 2?

I would update Jira and log actual hours more consistently
throughout the sprint. I would also establish an earlier
integration checkpoint so compatibility issues can be
identified before the final stages of development.

### Ethan Pautsch

#### What went well?

Our team was able to complete our assigned work and bring everything together by the end of the sprint. Having separate responsibilities helped us make progress on different parts of the project at the same time. We also communicated when issues came up and helped each other get things working. By the end, we had all four services running together and were able to test the main functionality successfully.

#### What did not go well?

We ran into a few problems with our initial setup, especially with GitHub branches, database connections, and service configurations. Some of these issues took longer to fix than expected. We also left some of the project management work until later in the sprint, which made it harder to accurately track our progress in Jira.

#### What would you change for Sprint 2?

For the next sprint, I would try to get the different services connected and tested earlier instead of waiting until most of the individual work was finished. I would also make sure our GitHub branches are organized correctly from the beginning to avoid merging issues. Finally, I would keep better track of completed tasks in Jira so we have a clearer picture of our progress throughout the sprint.

### Nikhil Patel

#### What went well?

I was able to complete the recording registration, consent management, access control, and event publishing functionality. Reusing code and concepts from the practicums helped simplify the implementation, and all my tests passed successfully.

#### What did not go well?

I ran into some configuration issues with Keycloak and compatibility issues between Docker and Testcontainers. I also could have done a better job updating my task statuses and logging my time in Jira throughout the sprint.

#### What would you change for Sprint 2?

For Sprint 2, I would test functionality earlier during development to identify configuration and integration issues sooner. I would also update Jira and log my time as I complete each task rather than waiting until the end.

## Agreed Sprint 2 Improvement Actions

All three team members agreed to the following improvement actions.

| Action | Owner | Success Criteria |
|---|---|---|
| Improve Jira tracking | All members | Update statuses and log hours after each work session |
| Perform earlier integration testing | All members | Complete a full-system integration checkpoint halfway through Sprint 2 |

## Known Technical Limitations

- Event publication occurs after the database transaction
  commits. A crash between commit and publication can
  result in a lost event. A transactional outbox is a
  potential future improvement.
- Browser writes through Edge require CSRF protection.
  Sprint 1 tests state-changing requests directly against
  the Recording Service using development test tokens.
- Authentication and role-filter errors currently return
  standard Bearer challenges with empty response bodies.
  Application-level errors return Problem Details JSON.
- Owner-only updates and HTTP 409 conflict handling were
  verified through automated tests rather than separate
  manual HTTP requests.

## Remaining Product Backlog

Future sprint stories remain in the Jira product backlog
for implementation in later sprints.

## Sprint Conclusion

The team successfully implemented and verified the Sprint 1
technical functionality. All nine sprint stories and 36
subtasks are marked completed in Jira, representing 35
story points.

The team logged 27 hours and 35 minutes against an original
estimate of 27 hours, remaining within the available
30-hour capacity.

Independent fresh clone verification was completed by
Nikhil on Windows 11 using Ubuntu WSL. The demonstration
video was completed and meets the five-minute limit.

All three team members participated in the retrospective
and agreed to improve Jira tracking and perform integration
testing earlier in Sprint 2.
