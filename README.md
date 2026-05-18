# Homelab

Self-hosted home automation stack on vintage hardware — Home Assistant, Docker, and whatever comes next.

## Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| OS | Ubuntu 26.04 LTS | Good balance of modern support and stability |
| Containers | Docker 29.5 + Portainer CE | Isolation and web-based management |
| Automation | Home Assistant | Central hub for all devices |

## Hardware

MacBook Pro 13", Mid 2012 — Intel Core i7 2.9 GHz, 12 GB RAM, running as a home server with display.

## Fresh install guide

### 1. Install Ubuntu 26.04 LTS

Download and write to USB from macOS:

```bash
diskutil unmountDisk /dev/disk2
sudo dd if=~/Downloads/ubuntu-26.04-desktop-amd64.iso of=/dev/rdisk2 bs=1m
```

Boot MacBook holding **Option ⌥**, select EFI Boot. Choose "Erase disk and install Ubuntu".

### 2. Fix WiFi (MacBook 2012 — Broadcom BCM4331)

Connect via ethernet first, then:

```bash
# Set static IP if DHCP doesn't work
sudo nmcli connection modify <connection-name> \
  ipv4.method manual ipv4.addresses 192.168.0.21/24 \
  ipv4.gateway 192.168.0.122 ipv4.dns "8.8.8.8,8.8.4.4"
sudo nmcli connection up <connection-name>

# Install Broadcom driver
sudo add-apt-repository restricted
sudo apt update
sudo apt install broadcom-sta-dkms
sudo reboot
```

After reboot WiFi will be available. Set static IP on the WiFi connection the same way.

### 3. Enable SSH

```bash
sudo apt install openssh-server
sudo systemctl enable ssh
```

Allow passwordless sudo for remote management (optional):

```bash
echo "$USER ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/$USER
```

### 4. Install Docker

```bash
sudo apt install curl
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

### 5. Clone and start the stack

```bash
git clone https://github.com/belov-igor/homelab.git ~/homelab
cd ~/homelab

cp .env.example .env
cp ha-config/secrets.yaml.example ha-config/secrets.yaml

sudo docker compose up -d
```

- Home Assistant: `http://<server-ip>:8123`
- Portainer: `https://<server-ip>:9443`

### 6. Install HACS

```bash
sudo docker exec homeassistant bash -c 'cd /config && wget -O - https://get.hacs.xyz | bash -'
sudo docker restart homeassistant
```

Then in HA: Settings → Devices & Services → Add Integration → HACS.

### 7. Yandex Station

In HACS → three dots → Custom repositories → add:

```
https://github.com/AlexxIT/YandexStation
```

Type: Integration. Download, restart HA, then add via Settings → Devices & Services → Yandex Station.

## Integrations

| Device | Integration | Status |
|--------|------------|--------|
| Yandex Station | HACS: AlexxIT/YandexStation | ✅ connected |
| Xiaomi devices | HACS: al-one/hass-xiaomi-miot (server: de) | ✅ connected |

## Network

- Server static IP: `192.168.0.21`
- Add to `/etc/hosts` on client machines: `192.168.0.21 homelab`
- Access: `http://homelab:8123` (HA), `https://homelab:9443` (Portainer), `ssh bisgarik@homelab`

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
