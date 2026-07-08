# MinIO Object Storage via Docker Compose

A production-ready stack for deploying MinIO (S3-compatible storage) in Docker containers with strict separation of secrets and persistent data. Suitable for isolated network environments.

## Architecture

The `docker-compose.yml` includes the following core service:
* **minio** — Main storage container serving the S3 API on port `9000` and the Web Console on port `9001`.

## Deployment Preparation

1. Clone the repository into a working directory on the server:
   ```bash
   git clone https://github.com/malikovai/minio_by_docker_compose.git .
   ```
2. Create the environment configuration file .env based on the provided template:
   ```bash
   cp .env.example .env
   ```
3. Edit .env to specify secure credentials:
   ```bash
   MINIO_ROOT_PASSWORD=your_secure_password
   ```

## Running the Stack

Deploy and start the container in the background:
   ```bash
   docker compose up -d
   ```
After a successful startup, the web console will be available at: http://<server_IP>:9001 (login: admin).

## Maintenance and Backups

All stack data is persistent and isolated from Docker configuration files via local host volume mounts (./minio/data). To perform a safe backup, stop the stack gracefully and backup the designated data directory:
   ```bash
   docker compose down
   # Perform backup of the local data folder
   docker compose up -d
   ```

## Security Posture

Persistent data directories and the local secrets file (.env) are explicitly declared in .gitignore to prevent accidental commits. All sensitive data is injected exclusively via environment variables.
