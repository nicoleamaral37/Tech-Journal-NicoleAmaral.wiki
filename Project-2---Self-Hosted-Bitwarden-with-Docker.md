# Self-Hosting Vaultwarden on Ubuntu 24.04 with Docker and Tailscale

## Table of Contents

1. [Install Docker and Docker Compose](#step-1-install-docker-and-docker-compose)
2. [Install Vaultwarden](#step-2-install-vaultwarden)
3. [Install and Configure Tailscale](#step-3-install-and-configure-tailscale)
4. [Add PostgreSQL Database](#step-4-add-postgresql-database)
5. [Connect Your Devices](#step-5-connect-your-devices)
6. [Test and Verify](#step-6-test-and-verify)

---

## Step 1: Install Docker and Docker Compose

First, update your system and install Docker:

```bash
# Update package list
sudo apt update && sudo apt upgrade -y

# Install prerequisites
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

# Add Docker's official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Add Docker repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Add your user to docker group (logout/login required after this)
sudo usermod -aG docker $USER

# Verify Docker installation
docker --version
docker compose version
```

---

## Step 2: Install Vaultwarden with PostgreSQL

### Create directory structure

```bash
# Create directory for Vaultwarden
mkdir -p ~/vaultwarden
cd ~/vaultwarden
```

### Create docker-compose.yml

```bash
nano docker-compose.yml
```

Add the following, replace <YOUR_PASSWORD>:

```yaml
version: '3.8'

services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped
    environment:
      - DOMAIN=https://HOSTNAME.TAILNET.ts.net  # Will update after Tailscale setup
      - DATABASE_URL=postgresql://vaultwarden:<YOUR_PASSWORD>@db:5432/vaultwarden
      - SIGNUPS_ALLOWED=true  # Set to false after creating your account
      - WEBSOCKET_ENABLED=true
      - LOG_FILE=/data/vaultwarden.log
      - LOG_LEVEL=info
    volumes:
      - ./vw-data:/data
    ports:
      - "8080:80" 
      - "3012:3012"
    depends_on:
      db:
        condition: service_healthy
    networks:
      - vaultwarden-net

  caddy:
    image: caddy:alpine
    container_name: caddy
    restart: unless-stopped
    ports:
      - "443:443"
      - "80:80"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - vaultwarden-net

  db:
    image: postgres:15-alpine
    container_name: vaultwarden-db
    restart: unless-stopped
    environment:
      - POSTGRES_USER=vaultwarden
      - POSTGRES_PASSWORD=<YOUR_PASSWORD>
      - POSTGRES_DB=vaultwarden
    volumes:
      - ./db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U vaultwarden"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - vaultwarden-net

networks:
  vaultwarden-net:
    driver: bridge

volumes:
  caddy_data:
  caddy_config:
```

### Create initial Caddyfile

```bash
nano Caddyfile
```

Add this:
```
nbws.tail6ac763.ts.net {
    reverse_proxy vaultwarden:80

    tls internal
}
```

### Sources

Docker Compose: https://docs.docker.com/compose/

Vaultwarden: https://github.com/dani-garcia/vaultwarden/wiki

Caddy: https://caddyserver.com/docs/

PostgreSQL image: https://hub.docker.com/_/postgres

Caddy image: https://hub.docker.com/_/caddy

Vaultwarden image: https://hub.docker.com/r/vaultwarden/server

### Create database directories

```bash
mkdir -p vw-data db-data
```

### Start the services

```bash
# Start containers
docker compose up -d

# Check if they're running
docker compose ps

# logs
docker compose logs -f
```

<img width="441" height="861" alt="image" src="https://github.com/user-attachments/assets/62ea8adc-117e-4adb-912c-e0a463bc682b" />

You should see all three containers running: `vaultwarden`, `vaultwarden-db`, and `caddy`.

### Verify database connection

```bash
# Check Vaultwarden logs for database connection
docker compose logs vaultwarden | grep -i database

# Should see: "Using PostgreSQL database"
```

## Step 3: Install and Configure Tailscale

### Install Tailscale on Server

```bash
# Download and run the Tailscale installation script
curl -fsSL https://tailscale.com/install.sh | sh

# Start Tailscale and authenticate
sudo tailscale up
```

Open the link and finish the account creation and authorization process


### Get your server's Tailscale IP

```bash
tailscale ip -4
```

This will show your Tailscale IP address: `100.x.x.x`

### Enable MagicDNS

 MagicDNS is just so we don't have to use our servers hostname

#### Enable MagicDNS
1. Go to https://login.tailscale.com/admin/dns
2. Turn "MagicDNS" on

<img width="746" height="302" alt="image" src="https://github.com/user-attachments/assets/5e19a1ac-5c08-4e6a-ac07-559c3852bcd2" />


#### Get your full Tailscale hostname

```bash
tailscale status
```

You'll see your full hostname like: `hostname.tail<UID>.ts.net`


#### Set a hostname

```bash
sudo tailscale set --hostname <CHOSEN_HOSTNAME>
```

After this, your full hostname will be: `<CHOSEN_HOSTNAME>.tail<UID>.ts.net`

### Test HTTPS access

From your server:
```bash
curl https://<CHOSEN_HOSTNAME>.tail<UID>.ts.net
```
---

## Step 4: Verify Database Connection

### Check Vaultwarden is using PostgreSQL

Vaultwarden uses SQLite by default, we're using PostgreSQL to spice it up.

```bash
# Check logs for database connection
docker compose logs vaultwarden | grep -i database
```

You should see: `Using PostgreSQL database`

---

## Step 5: Connect Your Devices

When logged into your Tailscale account, under the "Machines" tab, there will be an "Add Devices" dropdown, you will see links to downloads for most OS's.

<img width="581" height="281" alt="image" src="https://github.com/user-attachments/assets/80db5583-9dad-44a3-ae19-cf56bc332317" />

---

## Step 6: Test and Verify

### Access Vaultwarden from your devices

From any device connected to Tailscale, open your browser and go to:

 Using Tailscale given IP:
```
http://100.x.x.x:8080
```

 Using server hostname / chosen hostname (MagicDNS and HTTPS Certificates enabled):
```
https://<HOSTNAME>.tail<UID>.ts.net/
```

You will be greeted with the login screen
<img width="1904" height="988" alt="image" src="https://github.com/user-attachments/assets/1751dc34-c95f-4891-bae3-ad661e32546a" />

You will have to make an account with 'Create Account'. Once it is created, you can add passwords and access them on any device connected to your Tailscale

<img width="1893" height="986" alt="image" src="https://github.com/user-attachments/assets/9c6770ae-6ef4-42f5-8617-a58eb484f483" />


### Check if data is in PostgreSQL

```bash
docker compose exec db psql -U vaultwarden -d vaultwarden -c "SELECT email FROM users;"
```
<img width="1322" height="401" alt="image" src="https://github.com/user-attachments/assets/96e5b7f3-fdd9-46f8-9444-064658772a93" />







