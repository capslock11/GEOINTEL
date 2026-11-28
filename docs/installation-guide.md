# Installation — Docker Desktop on Windows

This reproduces the setup approach discussed for the local n8n host. **2.35.3** is the image version selected for this project; check the [official n8n Docker documentation](https://docs.n8n.io/hosting/installation/docker/) before fresh deployments or upgrades.

## 1. Launch Docker Desktop

Open PowerShell and check Docker:

```powershell
docker version
```

## 2. Download the n8n image

```powershell
docker pull n8nio/n8n:2.35.3
```

## 3. Create a persistent data volume

```powershell
docker volume create n8n_data
```

## 4. Create the container (fresh installs only)

For Windows PowerShell, use **one line** to avoid backtick formatting problems:

```powershell
docker run -d --name n8n --restart unless-stopped -p 127.0.0.1:5678:5678 -e GENERIC_TIMEZONE=Asia/Manila -e TZ=Asia/Manila -v n8n_data:/home/node/.n8n n8nio/n8n:2.35.3
```

This example binds the n8n editor to localhost for safer local administration. If `n8n` already exists, **do not rerun the create command**.

## 5. Open the editor

Visit **http://localhost:5678** and complete initial account setup.

## 6. Confirm it's running

```powershell
docker ps
docker logs n8n
docker exec n8n n8n --version
```

## 7. Restart after turning off your PC

Start Docker Desktop, then:

```powershell
docker start n8n
```

To enable automatic container restarts when Docker is available:

```powershell
docker update --restart unless-stopped n8n
```

## 8. Protect data and credentials

- Back up your Docker volume and any configured external database before upgrades.
- Do not delete `n8n_data` while recreating the container.
- Never commit API keys, Discord webhook URLs, n8n credential exports or private environment files.
- A local instance cannot run scheduled news collection while your computer is powered off.
- The Linux command `curl ... | sh` is **not** the installation method for Docker on Windows.
