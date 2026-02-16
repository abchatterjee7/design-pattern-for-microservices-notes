# CI/CD Pipeline Pattern

## Description
Automated build, test, and deployment pipeline.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                    CI/CD PIPELINE PATTERN                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  The Deployment Pipeline:                                       │
│                                                                 │
│  Developer                                                      │
│     │                                                           │
│     │ git push                                                  │
│     ▼                                                           │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              CONTINUOUS INTEGRATION (CI)                  │  │
│  │                    Build Pipeline                         │  │
│  │                                                           │  │
│  │  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌────────┐  │  │
│  │  │  Code   │───▶│  Build  │───▶│  Test   │───▶│ Package│  │  │
│  │  │ Commit  │    │ Compile │    │  (UT)   │    │  (JAR) │  │  │
│  │  └─────────┘    └─────────┘    └─────────┘    └────────┘  │  │
│  │       │                                            │      │  │
│  │       │                                            │      │  │
│  │       ▼                                            ▼      │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │  Tools: Jenkins, GitLab CI, GitHub Actions,         │  │  │
│  │  │         CircleCI, Travis CI, Azure DevOps           │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                  │
│                              │ Artifact: application.jar        │
│                              ▼                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │           CONTINUOUS DELIVERY (CD)                        │  │
│  │              Deployment Pipeline                          │  │
│  │                                                           │  │
│  │  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌────────┐  │  │
│  │  │ Artifact│───▶│  Build  │───▶│  Push   │───▶│ Deploy │  │  │
│  │  │  (JAR)  │    │  Docker │    │Registry │    │ to Env │  │  │
│  │  └─────────┘    │  Image  │    │(Docker) │    │ (K8s)  │  │  │
│  │                 └─────────┘    └─────────┘    └────────┘  │  │
│  │                                                           │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                  │
│                              │ Image: myapp:v1.2.3              │
│                              ▼                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │         CONTINUOUS DEPLOYMENT (Optional)                  │  │
│  │              Release Pipeline                             │  │
│  │                                                           │  │
│  │  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌────────┐  │  │
│  │  │ Canary  │───▶│Monitor  │───▶│ Promote │───▶│  Full  │  │  │
│  │  │ Deploy  │    │ Metrics │    │to Prod  │    │Deploy  │  │  │
│  │  │  (5%)   │    │(Error%) │    │ (100%)  │    │        │  │  │
│  │  └─────────┘    └─────────┘    └─────────┘    └────────┘  │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                  │
│                              ▼                                  │
│                          Production                             │
│                                                                 │
│  Complete Pipeline Example:                                     │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  Stage 1: BUILD                                           │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ mvn clean compile                                   │  │  │
│  │  │ mvn test (unit tests)                               │  │  │
│  │  │ mvn package -DskipTests                             │  │  │
│  │  │ SonarQube Analysis                                  │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                      │                                    │  │
│  │                      ▼                                    │  │
│  │  Stage 2: INTEGRATION TEST                                │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ mvn verify (integration tests)                      │  │  │
│  │  │ Contract Testing (Pact)                             │  │  │
│  │  │ Security Scan (Trivy)                               │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                      │                                    │  │
│  │                      ▼                                    │  │
│  │  Stage 3: BUILD IMAGE                                     │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ docker build -t myapp:$VERSION .                    │  │  │
│  │  │ docker push registry/myapp:$VERSION                 │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                      │                                    │  │
│  │                      ▼                                    │  │
│  │  Stage 4: DEPLOY TO STAGING                               │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ kubectl apply -f k8s/staging/                       │  │  │
│  │  │ Helm upgrade --install myapp ./chart                │  │  │
│  │  │ Run E2E Tests                                       │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                      │                                    │  │
│  │                      ▼                                    │  │
│  │  Stage 5: DEPLOY TO PROD (Manual Approval)                │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ [APPROVE] ──▶ ArgoCD Sync / kubectl apply           │  │  │
│  │  │ Blue-Green or Canary Deployment                     │  │  │
│  │  │ Smoke Tests in Production                           │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Key Concepts:                                                  │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  Continuous Integration (CI):                             │  │
│  │  • Automated builds on every commit                       │  │
│  │  • Automated unit tests                                   │  │
│  │  • Code quality checks                                    │  │
│  │  • Fast feedback (< 10 mins)                              │  │
│  │                                                           │  │
│  │  Continuous Delivery (CD):                                │  │
│  │  • Automated deployment to staging                        │  │
│  │  • Manual approval for production                         │  │
│  │  • Always in deployable state                             │  │
│  │                                                           │  │
│  │  Continuous Deployment:                                   │  │
│  │  • Fully automated to production                          │  │
│  │  • No manual intervention                                 │  │
│  │  • High test coverage required                            │  │
│  │                                                           │  │
│  │  GitOps:                                                  │  │
│  │  • Git as single source of truth                          │  │
│  │  • Declarative infrastructure                             │  │
│  │  • Automated sync (ArgoCD, Flux)                          │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Tools Ecosystem:                                               │
│                                                                 │
│  ┌──────────────┬──────────────┬──────────────┬──────────────┐  │
│  │    Source    │    Build     │    Deploy    │   Monitor    │  │
│  ├──────────────┼──────────────┼──────────────┼──────────────┤  │
│  │ GitHub       │ Jenkins      │ Kubernetes   │ Prometheus   │  │
│  │ GitLab       │ GitLab CI    │ ArgoCD       │ Grafana      │  │
│  │ Bitbucket    │ GitHub       │ Helm         │ Datadog      │  │
│  │ Azure Repos  │ Actions      │ Spinnaker    │ NewRelic     │  │
│  └──────────────┴──────────────┴──────────────┴──────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](24.png)
## Use in Interview
Explain difference between CI, CD, and GitOps. Discuss deployment strategies.