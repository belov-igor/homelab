# Homelab

Self-hosted home automation stack on vintage hardware — Home Assistant, Docker, and whatever comes next.

## Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| OS | Lubuntu LTS / Debian | Lightweight, good support for older Apple hardware |
| Containers | Docker + Portainer CE | Isolation and web-based management |
| Automation | Home Assistant | Central hub for all devices |

## Hardware

MacBook Pro 2011 (Intel x86_64), running headless as a home server.

## Getting started

### 1. Clone and configure secrets

```bash
git clone https://github.com/belov-igor/homelab.git
cd homelab

cp .env.example .env
cp ha-config/secrets.yaml.example ha-config/secrets.yaml
```

Edit `.env` and `ha-config/secrets.yaml` with your actual values.

### 2. Start the stack

```bash
docker compose up -d
```

- Home Assistant: `http://<server-ip>:8123`
- Portainer: `https://<server-ip>:9443`

### 3. Install HACS

Follow the [official HACS installation guide](https://hacs.xyz/docs/use/download/download/).

Required for: Yandex Station integration.

## Integrations

| Device | Integration | Status |
|--------|------------|--------|
| Xiaomi devices | Built-in Xiaomi Miot | planned |
| Yandex Station | HACS: YandexStation | planned |

## Repository structure

```
docker-compose.yml      # Full stack definition
.env.example            # Environment variable template
ha-config/
  configuration.yaml    # Main HA config
  automations.yaml      # Automations (managed via HA UI)
  scripts.yaml          # Scripts
  scenes.yaml           # Scenes
  secrets.yaml.example  # Secrets template (secrets.yaml is gitignored)
```

## Security

Sensitive values (coordinates, tokens, passwords) live in `secrets.yaml` and `.env` — both are gitignored. Only the `.example` versions are committed.
