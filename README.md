# Jira Deployment Instructions

## 1. Setup
Clone this repository and open the folder.

## 2. Configure Domain
Find and replace all instances of `jira.example.com` with your actual domain in:
- `nginx.conf` (3 places)
- `docker-compose.yml` (1 place)

Make sure your DNS (A Record) is already pointing to this server.

## 3. Generate SSL (Run Once)
Before starting Nginx, you must generate the initial SSL certificate. Run this command:

```bash
docker run -it --rm --name certbot \
  -v "$PWD/certbot/conf:/etc/letsencrypt" \
  -v "$PWD/certbot/www:/var/www/certbot" \
  certbot/certbot certonly --standalone \
  -d YOUR_DOMAIN_HERE \
  --agree-tos \
  --email YOUR_EMAIL_HERE
