# Two-Tier Flask & MySQL Application (Dockerized)

A production-style two-tier web application featuring a Python Flask backend served via Gunicorn and a MySQL relational database running on a custom Docker bridge network.

## Architecture & Tech Stack
- **Backend:** Python 3.13, Flask, Gunicorn, PyMySQL
- **Database:** MySQL 8 (Containerized)
- **Containerization & Security:** Docker (`python:3.13-slim`), non-root container user (`appuser`), built-in `HEALTHCHECK`

## Run Locally with Docker
```bash
# 1. Create a shared Docker network
docker network create two-tier-net

# 2. Start the MySQL database container
docker run -d \
  --name mysql \
  --network two-tier-net \
  -e MYSQL_ROOT_PASSWORD=your_secure_password \
  -e MYSQL_DATABASE=appdb \
  mysql:8

# 3. Build and run the Flask backend container
docker build -t two-tier-backend .
docker run -d \
  --name two-tier-backend \
  --network two-tier-net \
  -p 5000:5000 \
  -e MYSQL_HOST=mysql \
  -e MYSQL_USER=root \
  -e MYSQL_PASSWORD=your_secure_password \
  -e MYSQL_DB=appdb \
  two-tier-backend
```
