# CampusSched DevOps (configuration repository)

DevOps semester project built around **CampusSched AI**, a university timetable application. This repository holds the **DevOps configuration only**: infrastructure as code, containers, orchestration, pipelines, tests and monitoring.

> The application source code is private and is **not** included here. The two Dockerfiles show how the app is built, but the repository cannot build the application by itself. Values specific to the author's AWS account are replaced by placeholders such as `__AWS_ACCOUNT_ID__`.
>
> GitHub Actions is switched off in this copy, because the workflow in `.github/workflows/ci.yml` needs the application source. It runs in the private repository.

## The application (three tiers)
| Tier | Component | Container / Kubernetes object |
|---|---|---|
| Presentation | Next.js pages behind an Nginx proxy | `web`, `proxy` |
| Application | Next.js API routes and a Python (FastAPI, OR-Tools) timetable solver | `api`, `solver` |
| Data | PostgreSQL 17 on a persistent volume | `db` |

Sign-in is checked by an external service (Supabase Auth); all application data is in the PostgreSQL container.

## Flow
```
Laptop --git push--> GitHub --> GitHub Actions (build, Trivy, UI tests)
  |                      |
  | terraform            | Jenkins polls main every 2 minutes
  v                      v
3 EC2 servers       CI server: SonarQube -> build -> Trivy -> UI tests -> push to Amazon ECR
                           |                                                     |
                           | ssh + deploy script                                  | pulled by
                           v                                                      v
                     App server: Docker Compose + Minikube                   ECS Fargate
                           ^
                           | metrics every 15 s
                     Monitoring server: Prometheus + Grafana
```

## Jenkins pipeline (`Jenkinsfile`)
1. **SonarQube scan** of the source code, waits for the quality gate
2. **Build images** with Docker Compose
3. **Trivy scan**: fails on fixable critical vulnerabilities
4. **UI tests** (Playwright, Selenium, Pylenium) against a temporary copy of the app
5. **Push to Amazon ECR**
6. **Deploy** to the app server (Docker Compose and Kubernetes on Minikube)

## Tools and where they are used
| Area | Tools | Files |
|---|---|---|
| Version control | Git, GitHub, pull requests | this repository |
| Containers | Docker, Docker Compose, Nginx | `docker-compose.yml`, `app/Dockerfile`, `app/ai-service/Dockerfile`, `proxy/nginx.conf` |
| Registry and cloud | AWS EC2, ECR, ECS Fargate | `terraform/` |
| Orchestration | Kubernetes, Minikube | `k8s/`, `deploy/pull-and-run.sh` |
| Infrastructure as code | Terraform | `terraform/` |
| Configuration management | Ansible | `ansible/setup.yml` |
| CI/CD | Jenkins, GitHub Actions | `Jenkinsfile`, `ci/`, `.github/workflows/ci.yml` |
| Testing | Playwright, Selenium, Pylenium | `tests/` |
| DevSecOps | SonarQube, Trivy | `sonar-project.properties`, `Jenkinsfile`, `ci.yml` |
| Monitoring | Prometheus, Grafana, cAdvisor, Nginx exporter | `monitoring/` |

## Folder map
| Path | Contents |
|---|---|
| `terraform/` | VPC, subnet, security groups, three EC2 servers with fixed IPs, ECR repositories, IAM roles, ECS cluster and task |
| `ansible/` | Playbook that installs Docker, Minikube, Jenkins and SonarQube |
| `k8s/` | Deployments, Services, ConfigMap, PersistentVolumeClaim, migration Job, deploy script |
| `ci/` | Jenkins and SonarQube set up from a script, release and helper scripts |
| `monitoring/` | Prometheus, alert rules, Grafana dashboard, exporters |
| `tests/` | UI tests and the script that runs them |

## Branches
`main` (released), `dev` (integration), `feature/*` (work). Changes reach `main` through pull requests.
