# Omniroute Docker Compose Setup for Portainer

A simple, ready-to-use **Docker Compose configuration for installing Omniroute with Portainer**. This guide shows how to deploy the `diegosouzapw/omniroute` Docker image using Portainer Stacks without using a `.env` file.

## What Is This?

This repository provides a clean **Omniroute Portainer deployment example** using Docker Compose. It is useful if you want to run Omniroute on a VPS, home server, NAS, or self-hosted Docker environment.

## Features

- Omniroute Docker Compose setup
- Portainer Stack deployment
- No `.env` file required
- Simple password configuration
- Restart policy included
- Works on VPS, Linux server, NAS, and homelab Docker hosts

## Docker Compose

Create a new Portainer Stack and paste this configuration:

```yaml
services:
  omniroute:
    image: diegosouzapw/omniroute:latest
    container_name: omniroute
    restart: unless-stopped
    ports:
      - "20128:20128"
    environment:
      INITIAL_PASSWORD: "ChangeThisPassword"
```

## Portainer Installation Steps

1. Open **Portainer**
2. Go to **Stacks**
3. Click **Add stack**
4. Enter the stack name:

```text
omniroute
```

5. Paste the Docker Compose configuration above
6. Replace `ChangeThisPassword` with your own strong password
7. Click **Deploy the stack**

## Access Omniroute

After deployment, open Omniroute in your browser:

```text
http://YOUR_SERVER_IP:20128
```

Example:

```text
http://192.168.1.100:20128
```

## Security Notes

Do not use the example password in production. Replace `ChangeThisPassword` with a strong password before deploying.

If Omniroute is exposed to the public internet, consider adding extra protection such as:

- HTTPS reverse proxy
- Firewall rules
- VPN-only access
- Cloudflare Access or another authentication layer

## Useful Docker Commands

Check running containers:

```bash
docker ps
```

View Omniroute logs:

```bash
docker logs omniroute
```

Restart Omniroute:

```bash
docker restart omniroute
```

Stop Omniroute:

```bash
docker stop omniroute
```

Remove Omniroute container:

```bash
docker rm omniroute
```

## Keywords

Omniroute Docker Compose, Omniroute Portainer, install Omniroute with Docker, Omniroute self-hosted, Omniroute VPS setup, Omniroute homelab, Docker Compose Portainer stack, Omniroute container deployment.
