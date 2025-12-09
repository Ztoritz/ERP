# ERPNext Deployment on Coolify

This repository contains the configuration to deploy ERPNext (v15) using Docker Compose, specifically tailored for deployment on Coolify or any VPS with Docker support.

## Prerequisites

- A VPS with Docker and Docker Compose installed.
- (Optional but recommended) [Coolify](https://coolify.io/) installed on your VPS.

## Setup Instructions

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/Ztoritz/ERP.git
    cd ERP
    ```

2.  **Environment Configuration**:
    The `docker-compose.yml` comes with default values for a quick start. For production, you **MUST** change the passwords in `docker-compose.yml` or move them to a `.env` file (and add it to `.gitignore`).

    **Important Variables to Change:**
    - `MYSQL_ROOT_PASSWORD`
    - `MYSQL_PASSWORD`
    - `DB_PASSWORD` (if used in other vars)

3.  **Deploying with Coolify**:
    - Create a new **Docker Compose** resource in Coolify.
    - Select this repository as the source (GitHub App or Public Repo).
    - Coolify should detect the `docker-compose.yml`.
    - Set the **Domains** for the `frontend` service (port 8080).
    - Click **Deploy**.

## Services Overview

- **frontend**: The Nginx web server serving the ERPNext assets and proxying requests. Exposed on port 8080.
- **backend**: The Python application server (Gunicorn).
- **db**: MariaDB database.
- **redis**: Redis for caching and queuing.
- **queue-short/long**: Workers for background tasks.
- **scheduler**: Triggers scheduled jobs.

## Troubleshooting

- **502 Bad Gateway**: Ensure the `backend` service is running and healthy. Check logs for database connection errors.
- **Database Connection**: Verify `DB_HOST` in backend matches the service name `db`.
