# traefik-acme-server 🚀

This repository helps you build your own homelab with a self-hosted reverse proxy ([Traefik](https://traefik.io)) and certificate authority ([Smallstep step-ca](https://smallstep.com/docs/step-ca)) 🔐

This compose file runs 4 services:

- **Traefik** → reverse proxy 🌐  
- **step-ca** → certificate authority 🔒  
- **whoami** → tiny Go webserver 🐹  
- **Portainer** → GUI for container management 📦  

## Requirements 📋

- Docker 🐳  
- Docker Compose  
- A self-hosted DNS server 🖥️  

Before starting the installation, add these entries to your DNS server:

```txt
stepca.home.lan     > 192.168.0.x
portainer.home.lan  > 192.168.0.x
whoami.home.lan     > 192.168.0.x
```

---

## Installation ⚙️

### Set up your environment

First, clone the repository 📥

Create a `.env` file and fill it with your own values:

```env
STEPCA_PASSWORD=
STEPCA_NAME=
STEPCA_DNS=
ACME_EMAIL=
TZ=Europe/Paris
```

---

## First Run 🚀

### 1. Start the stack

```bash
docker compose up -d
```

### 2. Generate the root certificate 🔐

Connect to your `step-ca` container as root:

```bash
docker exec -u 0 -it step-ca sh
cd /etc/traefik/certs
step ca root root_ca.crt
```

The `/etc/traefik` folder is shared with the Traefik container.

### 3. Install the root certificate in Traefik 📜

Connect to your Traefik container:

```bash
docker exec -u 0 -it traefik sh
chmod 644 /etc/traefik/certs/root_ca.crt
export LEGO_CA_CERTIFICATES=/etc/traefik/certs/root_ca.crt
```

### 4. Restart Traefik 🔄

```bash
docker restart traefik
```

---

## Install the self-generated certificate in your browser 🌍

This step is optional but recommended ✅  
It prevents browser security warning messages.

You will find your root certificate in the `certs` folder:

```txt
~/traefik-acme-server/certs
```

[Import](https://support.globalsign.com/digital-certificates/installation/install-client-digital-certificate-firefox-windows) the certificate into your browser.

---

## Test ✅

Open your browser and go to:

```txt
https://whoami.home.lan/
```

If everything is working correctly, you should see the `whoami` service response 🎉
