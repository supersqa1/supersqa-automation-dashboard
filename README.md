# 🚀 SuperSQA Automation Dashboard

A **QA automation dashboard** built with Flask, HTMX, and Tailwind CSS. It shows CI/CD test results and separates staging from production.

- Supports **GitLab CI/CD** and **GitHub Actions**
- Uses separate staging and production configurations
- Includes examples for practicing QA workflows

---

## 📸 Preview

[Open the full-size dashboard screenshot](automationdashboard/docs/assets/dashboard-main.png) to see the layout before setting up the app.

<p align="center">
  <img src="automationdashboard/docs/assets/dashboard-main.png" alt="Main Dashboard Preview" width="600"/>
</p>

---

## 🧠 Project Purpose

This project was created as part of the **SuperSQA Automation Training** to:
- Provide learners and teams a clean way to monitor test results
- Showcase real-world CI/CD pipelines across GitLab and GitHub
- Demonstrate infrastructure deployment, test reporting, and status aggregation
- Encourage best practices in dev/test ops for automation engineers

It’s also used in training exercises to simulate real QA job experience.

---

## ✨ Features

- 🔄 **Auto-refreshing dashboard** (every 30 seconds)
- 🎯 **Pass rate logic**:
  - ✅ Green = 100% pass
  - ⚠️ Yellow = 90–99%
  - ❌ Red = <90%
- 📈 **Interactive trend charts** (Chart.js)
- 🌗 **Dark mode support**
- 📱 **Mobile-friendly UI**
- 🔄 **GitLab + GitHub CI/CD support**
- 🔐 **Staging vs Production isolation**

---

## 🛠 Tech Stack

### 🔧 Backend
- Python 3.10+
- Flask + Gunicorn
- MySQL
- Nginx
- Healthcheck endpoints

### 🎨 Frontend
- HTMX
- Tailwind CSS
- Chart.js

### 🚀 DevOps & Hosting
- GitLab CI/CD
- GitHub Actions
- Digital Ocean VPS (shared for stage/prod)

---

## 🔄 CI/CD Pipelines

### 📦 GitLab

<img src="automationdashboard/docs/assets/gitlab-pipeline.png" alt="GitLab Pipeline" width="500"/>

Stages:
1. **Pre-Deploy** – Code quality check using `pylint`
2. **Deploy to Staging** – Auto-deploy to port 9099
3. **Deploy to Production** – Deploys to port 9098 with health verification

### 🧪 GitHub Actions

<img src="automationdashboard/docs/assets/github-pipeline.png" alt="GitHub Actions Pipeline" width="550"/>

Mirrors GitLab functionality using native GitHub workflows.

> 💡 *Compare how GitLab CI/CD and GitHub Actions produce the same output.*

---

## 🏗 Architecture Overview

```
             ┌─────────────────┐
             │  GitHub Actions │
             └───────┬─────────┘
                     │
             ┌───────▼────────┐
             │  Digital Ocean │
             │      VPS       │
             └───────┬────────┘
                     │
             ┌───────▼────────┐
             │     Nginx      │
             │ Reverse Proxy  │
             └───────┬────────┘
                     │
         ┌───────────▼────────────┐
         │ Staging (Port: 9099)   │
         └────────────────────────┘
         ┌───────────▼────────────┐
         │ Production (Port: 9098)│
         └────────────────────────┘
```

> ⚠️ *Running both environments on the same VPS is a cost-saving measure for this educational project only. It is not a recommended enterprise practice.*

---

## Run locally from a fresh clone

Use **GitHub `main`** for the dashboard shown above. The `prototype/` folder is an earlier experiment, not the application entry point. The hosted demos are not required. This is a teaching project: run it on loopback with synthetic data, not as a public service.

### 1. Install the application

Use Bash, Python 3.11, Docker and OpenSSL. Run these commands from the repository root after cloning. The app uses MySQL; an empty database is sufficient. No third-party API account, old MySQL volume or remote server is needed.

```bash
git clone https://github.com/supersqa1/supersqa-automation-dashboard.git
cd supersqa-automation-dashboard
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt cryptography pytest requests
```

`cryptography` supports MySQL 8 password authentication. `pytest` runs the supplied test and `requests` is needed only by the optional data generator. The frontend loads scripts from CDNs.

### 2. Create a local MySQL instance

Copy the [environment template](.env.example) once. In `.env`, fill `DB_PASSWORD` and `MYSQL_ROOT_PASSWORD` with **two different** outputs of `openssl rand -hex 24`. Do not reuse a real database password. Choose another `DB_PORT` if 3309 is occupied. Only source a file you have reviewed.

```bash
umask 077
cp -n .env.example .env
# Edit .env now, then continue in the same shell.
set -a
source .env
set +a
: "${DB_PASSWORD:?Set DB_PASSWORD in .env first}"
: "${MYSQL_ROOT_PASSWORD:?Set MYSQL_ROOT_PASSWORD in .env first}"
MYSQL_USER="$DB_USER" MYSQL_PASSWORD="$DB_PASSWORD" docker run -d \
  --name supersqa-dashboard-local -p "127.0.0.1:${DB_PORT}:3306" \
  -e MYSQL_DATABASE=automationdashboard -e MYSQL_USER -e MYSQL_PASSWORD \
  -e MYSQL_ROOT_PASSWORD -v supersqa-dashboard-data:/var/lib/mysql \
  -v "$PWD/management/sql/create_table.sql:/docker-entrypoint-initdb.d/01-results.sql:ro" \
  mysql:8.0.45
unset MYSQL_ROOT_PASSWORD
```

Wait for `docker logs supersqa-dashboard-local` to report that MySQL is ready on port 3306. The image creates the database, the app user and the [test_results table](management/sql/create_table.sql) **on first initialization only**. Changing `.env` does not change credentials in an existing volume. To pause or resume the same container use `docker stop supersqa-dashboard-local` or `docker start supersqa-dashboard-local`. In a new shell reactivate `.venv`, export the four `DB_*` values from `.env` and unset `MYSQL_ROOT_PASSWORD` before running Flask.

### 3. Run and verify

```bash
python -m flask --app automationdashboard.run:app run --host 127.0.0.1 --port 9098
```

From a second terminal, run the following against **your local instance only**. A healthy process alone does not verify the database. Post one synthetic result and look for `Dashboard Smoke` on the home page.

```bash
curl -fsS http://127.0.0.1:9098/healthcheck
curl -fsS http://127.0.0.1:9098/postResult -H 'Content-Type: application/json' \
  -d '{"testGroupName":"Dashboard Smoke","startDateTime":"2025-04-16 12:00:00","endDateTime":"2025-04-16 12:05:00","numberOfTestCasesPassed":10,"numberOfTestCasesFailed":0,"resultStatus":"PASS"}'
curl -fsS http://127.0.0.1:9098/ | grep -F 'Dashboard Smoke'
curl -fsS -o /dev/null http://127.0.0.1:9098/api/stats
```

Open `http://127.0.0.1:9098/`. For a populated demo, run `.venv/bin/python scripts/create_dummy_test_results.py` from the repo root. It writes 25 runs per group for seven groups; repeated runs append more rows. The bundled `pytest -m healthcheck uat_automation/tests` only logs a message; it does not exercise HTTP or MySQL.

## Where to resume

- [POST handler](automationdashboard/views/post_results.py) → [result processing](automationdashboard/src/test_results_processor.py) → [MySQL queries](automationdashboard/dao/test_results_dao.py). The [views](automationdashboard/views/views.py) assemble the cards and HTMX fragments. Database mode is set in `automationdashboard/__init__.py`; the JSON examples are not an automatic seed.
- The first useful improvement is an integration test that inserts a result, checks the dashboard and verifies the pass rate. Before exposing the app, use bound SQL parameters, validate inputs, add access controls and remove debug logging of results. The older local setup scripts are historical examples with fixed passwords and different schemas; use the steps above instead.
- **Deployment warning:** [GitHub Actions](.github/workflows/main.yml) includes staging and production deployment jobs on pushes and PRs. Review and gate those jobs before future changes. Do not assume the old servers or [GitLab pipeline](.gitlab-ci.yml) are active. Local runs need none of their secrets. For authorized redeployment, provision a dedicated SSH key (`DRP3_KEY`), server (`REMOTE_HOST_IP`) and separate `STAGING_DB_*` / `PROD_DB_*` host, port, user and password secrets in the corresponding GitHub environments. Do not reuse values from old examples.

---

## 🧑‍💻 Author

Built with ❤️ by **Admas Kinfu**  
📘 [SuperSQA.com](https://www.supersqa.com/)
🔧 [GitHub](https://github.com/supersqa1) · 🧪 [GitLab](https://gitlab.com/ssqagroup1)

---

> ✨ *This project brings together test reporting, infrastructure, deployment pipelines, and frontend development.*
