# Jira Software Deployment (Docker Compose)

This repository contains the configuration to deploy **Atlassian Jira Software** using Docker.
It includes:
- **Jira Software** (via `haxqer/jira` image)
- **PostgreSQL 14** (Database)
- **Nginx** (Reverse Proxy)
- **Let's Encrypt** (Automatic SSL/HTTPS via Certbot)

## Prerequisites

Before proceeding, ensure the following requirements are met:

1.  **Docker & Docker Compose (v2)** are installed on the server.
    * Verify with: `docker compose version`
2.  **DNS Configuration (Critical):**
    * You must own a domain (e.g., `jira.example.com`).
    * An **A Record** must be configured pointing your domain to this server's Public IP.
    * **Warning:** If DNS is not propagated, the SSL generation step will fail.
3.  **Ports:** Ensure ports `80` and `443` are open on the firewall.

---

## Setup Instructions

### 1. Clone & Configure
Clone this repository and update the configuration files with your actual domain name.

1.  Open `nginx.conf`:
    * Replace `jira.example.com` with your actual domain (occurs **3 times**).
2.  Open `docker-compose.yml`:
    * Replace `jira.example.com` with your actual domain in the `ATL_PROXY_NAME` environment variable.

### 2. Generate Initial SSL Certificate
**IMPORTANT:** Nginx will fail to start if the SSL certificates are missing. You must generate them *before* bringing up the stack.

Run the following command to generate the certificate using a standalone Certbot container (replace the placeholders):

```bash
docker run -it --rm --name certbot_init \
  -p 80:80 \
  -v "$PWD/certbot/conf:/etc/letsencrypt" \
  -v "$PWD/certbot/www:/var/www/certbot" \
  certbot/certbot certonly --standalone \
  -d YOUR_DOMAIN.COM \
  --agree-tos \
  --email admin@example.com
```


## 5. License Activation (Post-Install)

Since this setup uses a custom image, you need to generate a license key manually during the setup wizard.

1.  Open Jira in your browser and follow the setup steps.
2.  When you reach the **License** step, copy the **Server ID** displayed on the screen.
3.  Run the command below on your server (replace `YOUR_SERVER_ID` with the ID you copied):

```bash
# Generate the license key using the agent inside the container
docker exec jira java -jar /var/agent/atlassian-agent.jar \
    -d \
    -p jira \
    -m admin@example.com \
    -n admin@example.com \
    -o "My Organization" \
    -s YOUR_SERVER_ID

