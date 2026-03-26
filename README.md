# 🚀 Self-Host n8n on Ubuntu server with Docker Compose


## 📑 Table of Contents


- [Introduction](#introduction)
- [Step 1 — Install Docker](#step-1--install-docker-and-docker-compose)
- [Step 2 — Project Setup](#step-2--creating-the-project-directory-and-environment-file)
- [Step 3 — Docker Compose](#step-3--creating-the-docker-compose-configuration)
- [Step 4 — Start n8n](#step-4--starting-n8n-and-verifying-the-containers)
- [Step 5 — Nginx Reverse Proxy](#step-5--configuring-nginx-as-a-reverse-proxy)
- [Step 6 — HTTPS (Let's Encrypt)](#step-6--securing-n8n-with-https)
- [Step 7 — Creating Your Admin Account](#step-7--creating-your-admin-account-and-first-workflow)
- [Step 8 — Update & Backup](#step-8--updating-and-backing-up-n8n)

---


## 📘 Introduction

n8n is an open-source workflow automation platform that connects APIs, services, and applications through a visual node-based editor. 


##  ⚙️Step 1 — Installing Docker and Docker Compose
Update your system and install prerequisites:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ca-certificates curl gnupg lsb-release
```
Add the official Docker GPG key and repository:
```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
Install Docker Engine and the Compose plugin:
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Add your user to the docker `group` so you can run commands without `sudo`:
```bash
sudo usermod -aG docker $USER
newgrp docker
```
Verify Docker and Compose are working:
```bash
docker --version
docker compose version
```
## 📁Step 2 — Creating the Project Directory and Environment File


Create a dedicated directory for your n8n deployment, a data directory for persistent storage, and a directory for sharing files with workflows:

```bash
mkdir -p ~/n8n && cd ~/n8n
mkdir -p n8n_data local-files
```
n8n runs as user ID 1000 inside the container. Set the correct ownership on the data directory to avoid permission errors:

```bash
sudo chown -R 1000:1000 n8n_data
```
Now create an `.env `file to store your configuration. This keeps sensitive values like passwords and keys out of the Docker Compose file:
```bash
vi ~/n8n/.env
```
Add the following content, replacing the placeholder values with your own:

```bash
# Domain and SSL
DOMAIN_NAME=n8n.example.com
SSL_EMAIL=you@example.com

# PostgreSQL
POSTGRES_USER=n8n
POSTGRES_PASSWORD=your-strong-database-password-here
POSTGRES_DB=n8n

# n8n configuration
N8N_ENCRYPTION_KEY=your-random-encryption-key-here
N8N_HOST=n8n.example.com
N8N_PORT=5678
N8N_PROTOCOL=https
N8N_SECURE_COOKIE=true
WEBHOOK_URL=https://n8n.example.com/
N8N_EDITOR_BASE_URL=https://n8n.example.com/
GENERIC_TIMEZONE=UTC

# Performance and storage
N8N_DEFAULT_BINARY_DATA_MODE=filesystem
EXECUTIONS_DATA_PRUNE=true
EXECUTIONS_DATA_MAX_AGE=168
```
Generate a strong random encryption key for the `N8N_ENCRYPTION_KEY` value:
```bash
openssl rand -hex 32
```
Copy the output and paste it as your encryption key value. This key encrypts all stored credentials (API keys, OAuth tokens, passwords) in the database. If you lose this key, all saved credentials become unrecoverable.

The `WEBHOOK_URL` must match your actual domain exactly. If it is wrong, every webhook trigger in n8n will generate broken callback URLs, which is a frustrating bug to track down.

Set restrictive permissions on the `.env` file since it contains passwords:
```bash
chmod 600 .env
```
## 🐳Step 3 — Creating the Docker Compose Configuration
Create the Docker Compose file that defines the n8n application and its PostgreSQL database:
```bash
vi ~/n8n/compose.yaml
```
Paste the following configuration:
```bash
services:
  postgres:
    image: postgres:16
    restart: unless-stopped
    shm_size: 512m
    command: >
      postgres
      -c shared_buffers=2GB
      -c effective_cache_size=6GB
      -c work_mem=64MB
      -c maintenance_work_mem=512MB
      -c max_connections=100
      -c checkpoint_completion_target=0.9
      -c wal_buffers=16MB
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5

  n8n:
    image: docker.n8n.io/n8nio/n8n
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    ports:
      - "127.0.0.1:5678:5678"
    environment:
      DB_TYPE: postgresdb
      DB_POSTGRESDB_HOST: postgres
      DB_POSTGRESDB_PORT: 5432
      DB_POSTGRESDB_DATABASE: ${POSTGRES_DB}
      DB_POSTGRESDB_USER: ${POSTGRES_USER}
      DB_POSTGRESDB_PASSWORD: ${POSTGRES_PASSWORD}
      N8N_ENCRYPTION_KEY: ${N8N_ENCRYPTION_KEY}
      N8N_HOST: ${N8N_HOST}
      N8N_PORT: ${N8N_PORT}
      N8N_PROTOCOL: ${N8N_PROTOCOL}
      N8N_SECURE_COOKIE: "true"
      N8N_PROXY_HOPS: 1
      WEBHOOK_URL: ${WEBHOOK_URL}
      N8N_EDITOR_BASE_URL: ${N8N_EDITOR_BASE_URL}
      GENERIC_TIMEZONE: ${GENERIC_TIMEZONE}
      N8N_DEFAULT_BINARY_DATA_MODE: filesystem
      N8N_BINARY_DATA_STORAGE_PATH: /files
      EXECUTIONS_DATA_PRUNE: "true"
      EXECUTIONS_DATA_MAX_AGE: 168
    volumes:
      - ./n8n_data:/home/node/.n8n
      - ./local-files:/files

volumes:
  postgres_data:
```
There are several important details in this configuration:
----
- **PostgreSQL over SQLite:** n8n defaults to SQLite, which is fine for quick testing. But for production, PostgreSQL handles concurrent workflows much better and does not corrupt if your server crashes mid-write.

- **PostgreSQL performance tuning:** The `command` block passes optimized settings directly to PostgreSQL, tuned for an `8GB` RAM server. `shared_buffers=2GB` (25% of RAM) is the primary memory cache for database pages. `effective_cache_size=6GB` (75% of RAM) tells the query planner how much memory is available for OS-level caching, which improves query plan selection. `work_mem=64MB` gives each sort and hash operation room to work in memory instead of spilling to disk. `maintenance_work_mem=512MB` speeds up vacuum and index operations. 
`checkpoint_completion_target=0.9` spreads write I/O more evenly, reducing latency spikes.

- **shm_size: 512m:** PostgreSQL uses POSIX shared memory for its buffer pool. Docker's default of 64 MB is far too low for a 2 GB `shared_buffers` setting and would cause PostgreSQL to crash. Setting this to 512 MB provides enough headroom.

- **Localhost binding:** The `127.0.0.1:5678:5678` line means n8n is NOT exposed to the internet directly. All external traffic must go through the Nginx reverse proxy. This is a critical security measure.

- **N8N_PROXY_HOPS:**  Since n8n sits behind Nginx, it needs to know there is one reverse proxy in front so it can correctly read the client's real IP address from forwarded headers. Set this to `1`.
- **N8N_SECURE_COOKIE:**  Marks session cookies as Secure so they are only transmitted over HTTPS. Without this, cookies could theoretically be intercepted during the brief HTTP-to-HTTPS redirect window.

- **N8N_DEFAULT_BINARY_DATA_MODE:** `filesystem:` By default, n8n keeps binary data (file uploads, attachments processed in workflows) in memory. Even on an 8 GB VM, concurrent workflows processing large files can cause memory pressure. Writing binaries to disk via the `/files` volume is the recommended approach for single-node deployments.

- **EXECUTIONS_DATA_PRUNE and EXECUTIONS_DATA_MAX_AGE:** n8n stores a record of every workflow execution. Without pruning, the database grows unbounded and will eventually fill your disk. Setting `EXECUTIONS_DATA_MAX_AGE` to `168` (hours) automatically deletes execution logs older than 7 days. Adjust this value based on how long you need to review past executions.

- **Volumes:** Two persistence layers — `postgres_data` for the database and `./n8n_data` for n8n's configuration, encryption keys, and execution data. The `./local-files` mount serves double duty: it lets n8n's Read/Write Files from Disk node access files on the host, and it stores binary data when filesystem mode is enabled.

## ▶️Step 4 — Starting n8n and Verifying the Containers
Start the containers in detached mode:

```bash
cd ~/n8n
docker compose up -d
```
Docker will pull the n8n and PostgreSQL images on the first run. This takes one to two minutes depending on your connection speed.

Check that both containers are running:

```bash
docker compose ps
```
You should see both `n8n` and `postgres` with status `Up`. If the n8n container shows Restarting, check the `logs`:
```bash
docker compose logs -f n8n
```
Look for the line `n8n ready on 0.0.0.0, port 5678`. This confirms n8n has connected to PostgreSQL and is accepting requests. Press `Ctrl+`C to exit the log view.

Common startup issues include incorrect database credentials in the `.env` file or incorrect permissions on the `n8n_data` directory. If you see permission errors, re-run `sudo chown -R 1000:1000 ~/n8n/n8n_data`.
Test that n8n is responding on localhost:
```bash
curl -s http://localhost:5678/healthz
```
You should see `{"status":"ok"}`. This confirms n8n is running and connected to the database.

## 🌐Step 5 — Configuring Nginx as a Reverse Proxy
Install Nginx if it is not already installed:
```bash
sudo apt install -y nginx
```
Create an Nginx server block configuration for your n8n domain:
```bash
sudo vi /etc/nginx/sites-available/n8n
```
Paste the following configuration, replacing `n8n.example.com` with your actual domain:

```bash
server {
    listen 80;
    listen [::]:80;
    server_name n8n.example.com;

    location / {
        proxy_pass http://127.0.0.1:5678;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        chunked_transfer_encoding off;
        proxy_buffering off;
        proxy_cache off;
        client_max_body_size 50M;
        proxy_read_timeout 300s;
    }
}
```
Enable the server block and test the configuration:
```bash
sudo ln -s /etc/nginx/sites-available/n8n /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```
If you have `UFW configured`, allow web traffic and explicitly block direct access to n8n's port:
```bash
sudo ufw allow OpenSSH
sudo ufw allow 80
sudo ufw allow 443
sudo ufw deny 5678
sudo ufw enable
```
The `deny 5678` rule is a defense-in-depth measure. Even though n8n binds to localhost only, explicitly blocking the port in the firewall adds an extra layer of protection.

## 🔒Step 6 — Securing n8n with HTTPS

n8n handles sensitive credentials — API keys, OAuth tokens, database passwords. Serving it over plain HTTP is not acceptable. Use `Certbot` to obtain a free TLS certificate from Let's Encrypt.

Install Certbot with the Nginx plugin:

```bash
sudo apt install -y certbot python3-certbot-nginx
```
Obtain and install the certificate:
```bash
sudo certbot --nginx -d n8n.example.com
```
Certbot will ask for your email address (for renewal reminders), ask you to accept the Terms of Service, verify your domain ownership, and automatically update your Nginx configuration to use HTTPS with a redirect from HTTP.

After Certbot finishes, verify HTTPS is working:

```bash
curl -I https://n8n.example.com
```
You should see a `200 OK` response. Certbot automatically sets up a renewal timer, so your certificate renews before it expires without any manual intervention.

## 🎯Step 7 — Creating Your Admin Account 
Open `https://n8n.example.com` in your browser. You should see the n8n setup wizard with a padlock icon in the address bar, confirming HTTPS is active.

Create your owner account by entering your name, email, and a strong password. This account has full administrative access to your n8n instance.

After creating your account, you land on the n8n canvas — the visual workflow editor. Create a quick test workflow to verify everything works end to end.

## 🔄Step 8 — Updating and Backing Up n8n
n8n releases new versions frequently. To update to the latest version:

```bash
cd ~/n8n
docker compose pull n8n
docker compose up -d --no-deps n8n
```
The `--no-deps` flag restarts only the n8n container without touching PostgreSQL. n8n automatically runs any required database migrations on startup.

Before updating, back up your data. Export all workflows:
```bash
docker compose exec n8n n8n export:workflow --all --output=/home/node/.n8n/backup-workflows.json
```
Back up the PostgreSQL database:

```bash
docker exec -t $(docker compose ps -q postgres) pg_dump -U n8n n8n > ~/n8n-db-backup-$(date +%Y%m%d).sql
```
To restore from a database backup:
```bash
cat ~/n8n-db-backup-20260320.sql | docker exec -i $(docker compose ps -q postgres) psql -U n8n n8n
```
For additional protection, enable automated backups on ur `VM`. This creates point-in-time snapshots of your entire server, including Docker volumes and configuration files.
