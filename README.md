# CampusSched DevOps

DevOps semester project built around CampusSched AI, a university timetable application.

| Tier | Component |
|---|---|
| Presentation | Next.js pages behind Nginx |
| Application | Next.js API routes and a Python (FastAPI, OR-Tools) solver |
| Data | PostgreSQL 17 |

Sign-in uses Supabase Auth as an external service.

## Layout
| Path | What it holds |
|---|---|
| `app/` | Application source and Dockerfiles |
| `docker-compose.yml`, `proxy/` | All tiers on one machine |
| `k8s/` | Kubernetes manifests and `deploy.sh` (Minikube) |
| `terraform/` | AWS network, servers, ECR, ECS |
| `ansible/` | Server setup |
| `Jenkinsfile`, `.github/workflows/` | Pipelines |
| `ci/` | Jenkins/SonarQube setup and helper scripts |
| `tests/` | Playwright, Selenium and Pylenium tests |
| `monitoring/` | Prometheus, Grafana, exporters |

## Set up and run
Run locally (needs Docker). Create `.env` with `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`,
`POSTGRES_PASSWORD`, `AI_SERVICE_KEY` and `FIELD_ENCRYPTION_KEY` (32 bytes, base64), then:

    docker compose up -d --build

Run on AWS:
1. Create an SSH key `~/.ssh/campussched_devops` and `terraform/terraform.tfvars` with `admin_cidr = "<your ip>/32"`.
2. `cd terraform && terraform init && terraform apply`
3. Copy `ansible/` to the CI server and run `ansible-playbook -i inventory.ini setup.yml` there, using the servers' private addresses.
4. Copy the project and `.env` to the app server: `docker compose up -d --build`, then `bash k8s/deploy.sh`.
5. On the CI server put `app.env` and `demo.sql` in `~/secrets`, run `ci/configure.sh`, and add the printed deploy key to GitHub.
6. On the monitoring server: `cd monitoring && GRAFANA_PASSWORD=... docker compose up -d`; on the app server start `monitoring/exporters`.

Server addresses in `Jenkinsfile`, `ci/configure.sh` and `monitoring/prometheus.yml` belong to this deployment; change them for a new one.

## Branches
`main` (released), `dev` (integration), `feature/*` (work). Changes reach `main` through pull requests.
