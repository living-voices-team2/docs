# Living Voices — Sprint 2 Review and Retrospective

## Project Information

- Course: CSCI-P466 Software Engineering II
- Project: Living Voices
- Team: Group 2
- Members: Pratik Patel, Ethan Pautsch, Nikhil Patel, Alexis Sliwak
- Sprint: Sprint 2
- Review date: December 11, 2026
- GitHub: https://github.com/living-voices-team2

## Sprint Goal

Complete and integrate the remaining Living Voices microservice functionality, including transcription and translation workflows, dictionary management, 
notification processing, resilient service communication, and Kubernetes deployment.

Ensure that all services work together securely, automated tests and CI/CD pipelines pass, and the complete application can be demonstrated and
reproduced from the project repositories.

## Sprint Review

### Technical Accomplishments

- Extended the Recording Service with community authorization and recording access controls.
- Implemented transcription and translation functionality.
- Implemented Dictionary Service entry creation and retrieval functionality.
- Implemented Notification Service with RabbitMQ event consumers.
- Added PostgreSQL persistence and durable event idempotency to Notification Service.
- Updated Edge Service routing, authentication, and CSRF protection.
- Verified authenticated requests through Edge Service.
- Implemented synchronous authorization between services.
- Added resilience and failure-handling functionality for service communication.
- Integrated all five application services with PostgreSQL, Redis, RabbitMQ, and Keycloak.
- Created Kubernetes Deployments and Services for the application.
- Configured Kubernetes environment settings, health probes, resource limits, and graceful shutdown.
- Implemented Kubernetes manifests with Kustomize.
- Configured a shared Tilt development environment.
- Configured a Horizontal Pod Autoscaler for Dictionary Service.
- Completed Kubernetes reliability demonstrations.
- Configured CI/CD pipelines for all five services.
- Published all five service images to GitHub Container Registry.
- Verified commit SHA and latest image tags.
- Merged the final API contracts, architecture documentation, Kubernetes documentation, and demonstration script.

### Integration Testing Results

| Test | Result |
|---|---|
| All five application services running on Kubernetes | Passed |
| Full-system integration checks | 29 of 29 passed |
| All five CI/CD pipelines | Passed |
| All five GHCR packages publicly accessible | Verified |
| Commit SHA image tags | Verified |
| Latest image tags | Verified |
| Notification Service automated tests | 7 passed |
| Edge Service automated tests | 9 passed |
| Notification RabbitMQ event consumption | Passed |
| Notification duplicate-event handling | Passed |
| Edge Service authenticated POST request | Passed |
| Edge Service CSRF protection | Passed |
| Kubernetes reliability demonstrations | 3 completed |
| Kubernetes rolling-update demonstration | Completed and documented |
| Dictionary Service HPA configuration | Configured |

The final Kubernetes and integration results were reported by Pratik Patel after the team's integration and deployment work.

### Independent Fresh Clone Verification

- Responsible member: Nikhil Patel
- Date: 12/11/2026
- Environment: Ubuntu 24.04 WSL (ARM64)
- Result: Passed
- Repositories: All seven repositories freshly cloned
- Kubernetes manifest validation: Passed
- Kubernetes workloads: All nine reached Ready status
- Integration checks: 29 of 29 passed
- Degradation and recovery demonstration: Passed
- Kubernetes self-healing demonstration: Passed
- Outstanding issues: No blocking issues 

### Sprint Review Video

- Responsible member: Nikhil Patel
- Video: [Sprint 2 Demonstration](https://github.com/living-voices-team2/docs/blob/main/demo2.mp4)
- Actual duration: 11 minutes, 23 seconds
- Maximum duration: Fifteen minutes
- Duration requirement: Met

## Sprint Metrics

- Total Sprint 2 stories: 15
- Total recorded story points: 35
- Completed story points: 35
- Remaining story points: 0
- Completed subtasks: 43 of 44 
- Total estimated effort: 27 hours
- Total logged effort: 31 hours and 45 minutes
- Total available capacity: 40h

### Estimated versus Actual Hours

| Team Member | Estimated Hours | Actual Hours | Difference |
|---|---:|---:|---:|
| Pratik Patel | 10h 15m | 9h 37m | -38m |
| Ethan Pautsch | 6h | 6h 3m | +3m |
| Nikhil Patel | 5h 30m | 11h | +5h30m |
| Alexis Sliwak | 5h 15m | 5h 5m | -10m |
| Total | 27h | 31h 45m | +4h 45m |

### Estimate versus Actual Reflection

The team estimated 27 hours of work and logged 31 hours and 45 minutes, exceeding the original estimate by 4 hours and 45 minutes (17.6%). 
Despite exceeding the estimate, the team remained within its planned 40-hour capacity.

## Burndown Chart

<img width="2404" height="852" alt="image" src="https://github.com/user-attachments/assets/2d3de504-d7e8-4662-90e9-b340aea6172c" />


The Sprint 2 burndown chart records the team's progress toward completing the final sprint backlog.

Some Jira statuses and work logs were updated near the end of the sprint rather than immediately after the corresponding work was completed. 
Consequently, the chart may not fully reflect the timing of actual development progress.

The team improved its understanding of task dependencies during Sprint 2, although more consistent Jira tracking would have provided a clearer picture 
of progress throughout development.

## Team Retrospective

### Pratik Patel

Did the changes we agreed on after Sprint 1 help during Sprint 2? Why or why not?

Yes, I think the changes helped us during Sprint 2. We did a better job updating Jira, tracking our hours, and testing our services earlier. 
Earlier integration testing helped us catch issues with service communication, RabbitMQ, and deployment configurations before the deadline. 
We still had some challenges when integrating everything into Kubernetes, but having the individual services working beforehand made 
troubleshooting much easier.

What are three lessons you would take from this project into your next project?
1. Test and integrate services throughout development instead of waiting until everyone finishes their individual work. This makes it easier to identify and fix issues early.
2. Keep project management tools like Jira updated consistently. Tracking progress and actual hours helps with workload distribution and makes it easier to identify delays.
3. Establish consistent configurations, API contracts, and deployment processes early. This reduces integration issues and makes it easier for teammates to work independently without creating compatibility problems.

### Ethan Pautsch

Did the changes we agreed on after Sprint 1 help during Sprint 2? Why or why not?

Yes, I think testing earlier and communicating more helped during Sprint 2. While working on the Notification Service and Edge Service, I was 
able to catch issues with authentication, event handling, and service integration before the final deployment. Communicating with teammates also 
helped when changes to one service affected another. However, I think we still could have improved on keeping Jira updated and making sure everything 
was integrated earlier instead of dealing with some issues near the deadline.

What are three lessons you would take from this project into your next project?

1. Test services individually and together throughout development. Just because a service works on its own does not mean it will work correctly 
when connected to other services.

2. Communicate with teammates regularly about changes, dependencies, and issues. When everyone is working on different parts of the project, small 
changes can affect other people's work.

3. Keep Jira tasks, GitHub branches, and documentation organized and updated throughout the sprint. Waiting until the end makes it harder to track 
progress and creates unnecessary work before the deadline.

### Nikhil Patel

Did the changes we agreed on after Sprint 1 help during Sprint 2? Why or why not?

Yes, testing earlier during development helped me identify and resolve issues sooner, especially when updating the database, implementing 
community authorization, and containerizing the Recording Service. However, I did not improve my Jira habits as planned and ended up updating 
my tasks and logging my time toward the end of the sprint again. This is something I still need to improve on.

What are three lessons you would take from this project into your next project?

1. Test functionality early and frequently to identify and resolve issues before integration.

2. Establish clear database designs, API contracts, and authorization requirements early to avoid confusion and unnecessary changes between services.

3. Update Jira tasks and log time consistently throughout the project to better track progress and workload rather than waiting until the end.

### Alexis Sliwak

Did the changes we agreed on after Sprint 1 help during Sprint 2? Why or why not?

Yes, I think testing earlier helped during Sprint 2. Testing the Dictionary Service independently made it easier to identify issues when integrating it with the other services. For example, creating dictionary entries worked independently but failed when going through the Edge Service due to a security configuration issue. Keeping Jira updated also helped clarify which tasks depended on other team members’ work and what was preventing them from being completed.

What are three lessons you would take from this project into your next project?

1. Test services both independently and together throughout development. A service can work perfectly on its own and still encounter problems when 
integrated with others.

2. Identify dependencies between team members’ tasks early and communicate them clearly to avoid delays later in the sprint.

3. Start working on deployment and environment configuration earlier. Getting everything running together in Kubernetes can take more time than 
expected, even when the individual services are already working.

## Sprint 1 Improvement Evaluation

| Improvement Action | Sprint 2 Result |
|---|---|
| Update Jira statuses and work logs consistently | Partially achieved; tracking improved, but some updates were still completed late |
| Perform earlier integration testing | Improved; individual services were tested earlier, helping identify integration issues |
| Improve GitHub branch organization | Improved collaboration through reviewed pull requests and merged documentation |
| Coordinate shared configurations | Helped integration, although security, RabbitMQ, and Kubernetes issues still required troubleshooting |

The team made progress on the improvements identified after Sprint 1, especially earlier testing and better communication.

However, some of the same challenges remained, particularly delayed Jira updates and the complexity of integrating independently developed services.

## Lessons for Future Projects

All four team members identified several common lessons:

1. **Test early and continuously.** Services should be tested independently and together throughout development.
2. **Communicate dependencies clearly.** Changes to APIs, authentication, databases, and configurations can affect multiple teammates.
3. **Maintain accurate project tracking.** Jira statuses, work logs, GitHub branches, and documentation should be updated as work is completed.
4. **Begin deployment preparation earlier.** Kubernetes and environment configuration require time for troubleshooting and integration.
5. **Agree on service contracts before implementation.** Shared interfaces and configuration decisions reduce compatibility problems.

## Known Technical Limitations

- Notification Service uses persistent duplicate-event detection, but event publication and database transactions are not fully atomic. A transactional outbox would provide stronger delivery guarantees.
- Kubernetes HPA is configured for Dictionary Service with a minimum of one replica, maximum of three replicas, and a CPU utilization target of 70 percent.
- HPA CPU utilization depends on metrics being available from the Kubernetes environment.
- The project required additional troubleshooting for cross-service authentication and integration.
- Some Jira tracking information was updated near the end of the sprint, reducing the accuracy of the day-to-day burndown history.

## Remaining Product Backlog

All 15 Sprint 2 stories were completed, representing 35 of 35 story points.

Of the 44 Sprint 2 subtasks, 43 were completed. One subtask remained marked To Do:

LV-111: Support degradation and recovery demonstration with calling service owner (parent story: LV-66).

All planned Sprint 2 stories are marked Done in Jira. The remaining subtask is documented for final verification and closure.

## Sprint Conclusion

The team completed all 15 Sprint 2 stories, representing 35 of 35 story points (100%). Of the 44 subtasks, 43 were completed, with LV-111 remaining To Do.

The team logged 31 hours and 45 minutes against an estimated 27 hours, remaining within the planned 40-hour capacity.

All five application services were successfully integrated in Kubernetes, all 29 integration checks passed, and all five CI/CD pipelines succeeded. 
The team also completed the Kubernetes reliability demonstrations and identified improvements in testing, communication, and project tracking for 
future projects.
