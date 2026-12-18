# End-to-End CI/CD Pipeline with Jenkins and AWS ECS

A hands-on DevOps project that automates the build, testing, code quality analysis, artifact publishing, containerization and deployment of the **VProfile Java web application** on AWS. The pipeline evolved from traditional Maven artifact publishing to a container-based CI workflow and finally automated deployment to Amazon ECS on AWS Fargate.

**Project status:** Completed · **Region:** US East (N. Virginia), `us-east-1` · **Deployment:** Amazon ECS / AWS Fargate

[Overview](#project-overview) · [Technology stack](#technology-stack) · [Phase 1](#phase-1--traditional-ci) · [Phase 2](#phase-2--containerized-ci) · [Phase 3](#phase-3--continuous-deployment) · [Results](#results-and-validation)

## Project overview

The goal was to build a repeatable software delivery workflow that converts source code into a deployed application, with automated tests, code quality checks, versioned artifacts and pipeline notifications.

| Phase | Implementation | Output |
| --- | --- | --- |
| 1 — Traditional CI | Jenkins, Maven, Checkstyle, SonarQube, Nexus | Versioned Maven artifacts |
| 2 — Containerized CI | Jenkins CI extended with Docker and Amazon ECR | Tagged container images |
| 3 — Continuous Deployment | Jenkins CI extended with Amazon ECS on Fargate | Running, load-balanced application |

All three phases retain the build, unit testing, Checkstyle, SonarQube quality gate and Slack notification stages. Nexus was used in the first phase; Amazon ECR became the container artifact registry in the later phases.

## Technology stack

| Technology | Role |
| --- | --- |
| Git & GitHub | Source code management |
| Jenkins | Multi-stage pipeline orchestration |
| Java 17 & Apache Maven 3.9 | Build tooling and automated unit tests |
| Checkstyle | Java code style analysis |
| SonarQube | Static code analysis and quality gate evaluation |
| Sonatype Nexus Repository | Maven artifact storage (Phase 1) |
| Docker | Container image build and local cleanup (Phases 2–3) |
| Amazon EC2 | Hosts Jenkins, SonarQube and Nexus |
| Amazon ECR | Stores versioned Docker images (Phases 2–3) |
| Amazon ECS / AWS Fargate | Runs the containerized application (Phase 3) |
| AWS load balancing & security groups | Application traffic routing, target health and network access controls |
| Slack | Jenkins job status notifications |

## Infrastructure setup

Three EC2 instances were provisioned for the supporting services in the same AWS region:

| Instance | Type | Purpose |
| --- | --- | --- |
| `jenkins-server` | `t3.medium` | Pipeline orchestration and tooling |
| `nexus-server` | `t2.medium` | Traditional artifact repository |
| `sonar-server` | `t2.medium` | Code quality analysis |

Dedicated security groups were created for Jenkins, SonarQube, Nexus and the ECS application. The ECS task uses `awsvpc` networking, with an ECS task execution role for runtime operations.

<details>
<summary>Infrastructure evidence</summary>

**EC2 instances —** all three instances running, with status checks passed.

![EC2 instances](docs/screenshots/ec2-instances.png)

**Security groups —** individual groups for CI services and the ECS application.

![Security groups](docs/screenshots/security-groups.png)

</details>

## Phase 1 — Traditional CI

The first phase establishes a conventional Java CI pipeline, publishing Maven artifacts to a dedicated Nexus Repository once the quality checks are complete.

![Phase 1 architecture — Jenkins, SonarQube and Nexus](docs/architecture/phase-1-traditional-ci.svg)

*Architecture: source checkout, build and test, code quality analysis, Nexus artifact publishing, and Slack notifications.*

### Implementation

1. Configure Jenkins with JDK 17 and Maven 3.9; retrieve the application source from GitHub.
2. Build the Java application and execute unit tests with Maven.
3. Run Checkstyle and SonarQube static analysis; evaluate the SonarQube quality gate.
4. Publish the resulting artifact to the Nexus QA repository.
5. Send the pipeline result to Slack.

### Evidence

![Phase 1 successful Jenkins pipeline](docs/screenshots/phase-1-jenkins.png)

*Successful Jenkins execution: all nine displayed stages completed.*

<details>
<summary>SonarQube and Nexus evidence</summary>

![SonarQube passed quality gate](docs/screenshots/sonarqube-quality-gate.png)

*SonarQube quality gate passed. The captured analysis shows zero new issues; it also reports analysis warnings and does not provide a computed coverage value.*

![Versioned Maven artifacts in Nexus](docs/screenshots/nexus-artifacts.png)

*Versioned artifacts visible in Nexus under the QA / vproapp repository path.*

</details>

## Phase 2 — Containerized CI

The second phase changes the pipeline output from a Maven artifact published to Nexus to a deployable Docker image published to Amazon ECR. The existing build, unit testing and code quality stages remain in place.

![Phase 2 architecture — Jenkins, Docker and Amazon ECR](docs/architecture/phase-2-containerized-ci.svg)

*Architecture: the quality-checked application is packaged as a container image and pushed to ECR.*

### Implementation

1. Retain the Maven build, unit tests, Checkstyle, SonarQube and quality gate stages.
2. Build the application image using Docker.
3. Authenticate to Amazon ECR and push the tagged image to the `vprofile-image` repository.
4. Remove the local build image from the Jenkins environment.
5. Send a build notification to Slack.

### Evidence

![Phase 2 successful Jenkins pipeline](docs/screenshots/phase-2-jenkins.png)

*Successful containerized CI execution: all eleven displayed stages completed.*

<details>
<summary>Amazon ECR image repository</summary>

![Amazon ECR images and tags](docs/screenshots/ecr-images.png)

*Published image versions are visible in ECR, including numbered tags and the `latest` tag.*

</details>

## Phase 3 — Continuous Deployment

The final phase extends containerized CI by deploying the published image to an Amazon ECS service running on AWS Fargate. Jenkins now automates the delivery process from source to container deployment.

![Phase 3 architecture — Jenkins, Amazon ECR, ECS Fargate and load balancing](docs/architecture/phase-3-ecs-cd.svg)

*Architecture: Jenkins pushes the image to ECR, initiates an ECS service deployment, then cleans up the local image and sends a Slack notification. ECS pulls the image from ECR; the load balancer routes application traffic to the running container.*

### Implementation

1. Configure the ECS cluster, task definition, service and application networking.
2. Build, test and analyze the Java application through the existing CI workflow.
3. Build and publish the Docker image to ECR.
4. Execute the Jenkins **Deploy to ECS** stage targeting the ECS application service.
5. Remove the local image and send the pipeline result to Slack.
6. Confirm deployment success, running task status and load balancer target health in the AWS console; verify the application's login page in a browser.

### ECS configuration

| Resource | Observed configuration |
| --- | --- |
| Cluster | `vprofile` |
| Service | `vprofile-service` |
| Task definition | `vprofile-task:1` (captured revision) |
| Compute | AWS Fargate |
| Platform | Linux / x86_64 |
| Networking | `awsvpc` |
| Task execution role | `ecsTaskExecutionRole` |
| Container port | `8080` |
| Load balancer target group | `vprofile-ecs-tg` |
| Captured service state | 1 desired, 1 running, 0 pending |
| Captured target health | 1 healthy, 0 unhealthy |

### Evidence

![Phase 3 successful Jenkins CI/CD pipeline](docs/screenshots/phase-3-jenkins.png)

*Successful end-to-end pipeline execution: all twelve displayed stages completed, including Deploy to ECS.*

<details>
<summary>ECS cluster, task definition and service health</summary>

![ECS cluster and active service](docs/screenshots/ecs-cluster.png)

*Active ECS cluster with one running task and one active service; Container Insights is enabled.*

![ECS task definition](docs/screenshots/ecs-task-definition.png)

*Active Fargate task definition using awsvpc networking and a task execution role.*

![ECS successful deployment and healthy target](docs/screenshots/ecs-service-health.png)

*Service deployment status is Success, with one running task and one healthy load balancer target.*

</details>

### Deployed application

![VProfile deployed application login page](docs/screenshots/deployed-application.png)

*The application's login page was reached in a browser after deployment.*

## Slack notifications

Slack integration provides visibility into completed pipeline executions across the three phases.

![Slack notifications for successful CI and CI/CD jobs](docs/screenshots/slack-notifications.png)

*Successful Jenkins notifications for the traditional CI, containerized CI and ECS CI/CD jobs.*

## Results and validation

| Validation | Captured result |
| --- | --- |
| Traditional CI pipeline | 9 / 9 stages completed |
| Containerized CI pipeline | 11 / 11 stages completed |
| End-to-end CI/CD pipeline | 12 / 12 stages completed |
| SonarQube quality gate | Passed |
| Maven artifact publishing | Versioned artifacts visible in Nexus |
| Docker image publishing | Tagged images visible in ECR |
| ECS deployment | Success; 1 running task |
| Load balancer target health | 1 healthy target |
| Application reachability | Login page displayed in browser |
| Slack integration | Success messages received for all three jobs |

These results describe the captured successful executions; they are not long-term reliability or performance measurements. The screenshots verify application reachability but do not establish full authentication or backend functional testing.

## Running the pipeline

The application source and pipeline configuration are maintained in this repository. To reproduce the workflow:

1. Provision the Jenkins and SonarQube EC2 hosts, and Nexus if reproducing Phase 1.
2. Configure Java 17, Maven 3.9 and the necessary Jenkins integrations.
3. Connect the GitHub repository and configure the SonarQube server and quality gate integration. Configure Nexus for Phase 1 or Docker and ECR for Phases 2–3.
4. For Phase 3, provision the ECS Fargate task and service, task execution role, networking and load balancer target group.
5. Configure the required credentials and Slack integration in Jenkins, then run the pipeline configuration corresponding to the intended phase.
6. Verify the build stages, published artifacts or images, ECS service health and Slack result.

Use environment-specific resource names, credential references and permissions from your own AWS and Jenkins setup. Do not commit tokens, passwords, AWS access keys or private keys. The diagrams depict logical workflows rather than exact subnet or security-group rules.

## Key learnings

- Designing multi-stage CI pipelines and integrating build and quality analysis tools.
- Understanding the difference between Maven artifacts and container images, and selecting suitable artifact registries.
- Building and publishing versioned Docker images to Amazon ECR.
- Extending a CI workflow into automated ECS Fargate deployment.
- Validating deployment state, task health, load-balanced application reachability and pipeline notifications.

## Scope and future improvements

This project demonstrates a working CI/CD learning environment. Future improvements could include automated smoke tests, explicit deployment-stability checks, rollback automation, image vulnerability scanning and Infrastructure as Code.

## Acknowledgements

VProfile is the sample application used for this DevOps implementation. Credit belongs to the original application authors and any learning resources used. The focus of this repository is the CI/CD implementation, infrastructure configuration and deployment workflow.

**Documentation note:** Screenshots reflect the captured lab environment; infrastructure identifiers and Jenkins URLs have been masked for public sharing. Architecture graphics are available in SVG and PNG formats under `docs/architecture/`.
