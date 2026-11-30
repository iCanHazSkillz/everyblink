# Everyblink backup server

Everyblink backs up to any **WebDAV** server. You don't need this recipe if you already have one:

| You have | Server address in Everyblink | Username / password |
|---|---|---|
| **Nextcloud** | `https://your.cloud/remote.php/dav/files/USERNAME/` | your username, and an **app password** (Settings › Security › Devices & sessions) |
| **ownCloud** | `https://your.cloud/remote.php/dav/files/USERNAME/` | your username and password (or an app token) |
| **Synology NAS** | enable *WebDAV Server* in Package Center, then `https://nas.local:5006/` | a NAS user |
| **This recipe** | `https://backup.example.com/` (or `http://192.168.1.20:8080/` on your home network) | the user you create below |

Everyblink creates a folder (default **Everyblink**) inside that address and keeps everything there:
`blobs/` holds each moment file once, named by its content hash, and `snapshots/` holds one small JSON file per backup.
Backups are not encrypted; they're as private as the server and its HTTPS connection.

## Run it with Docker

You need a machine that's always on (a home server, a NAS that runs Docker, or a small cloud VM) with Docker and Docker Compose.

### 1. Create a user

```sh
cd server
docker run --rm httpd:2.4-alpine htpasswd -nbB alice 'a-long-password' > config/htpasswd
```

Repeat with `>>` instead of `>` to add more people (each can use their own backup folder name in the app).

### 2a. On the internet, with HTTPS (recommended)

1. Point a domain at the machine (a DNS `A` record such as `backup.example.com`), and let ports **80** and **443** reach it.
2. `cp .env.example .env` and set `DOMAIN=backup.example.com`.
3. `docker compose up -d`

Caddy gets and renews the HTTPS certificate on its own. In Everyblink, use `https://backup.example.com/`.

### 2b. Home network only (no domain)

```sh
docker compose -f docker-compose.lan.yml up -d
```

In Everyblink, use `http://<the machine's local IP>:8080/` (for example `http://192.168.1.20:8080/`). Everyblink only allows plain `http://` for local-network addresses, so this won't work from outside your home; don't forward port 8080 to the internet.

### 3. In the app

Settings › Backup & Restore › **Your server (WebDAV)**: enter the address, a folder name, the username and password, then **Connect**. Everyblink checks it can write there before saving. Then **Back up now**, and leave *Back up automatically* on for a daily backup (and one a little after you add moments).

## Good to know

- **Space:** each moment is stored once, however many backups refer to it. Everyblink keeps the 10 newest backups and deletes files only older backups used.
- **Your files:** everything lives in `server/data/`. Back that folder up like any other (or snapshot the volume).
- **Restoring:** on a new phone, install Everyblink, tap **Restore from a backup** on the welcome screen, connect to the same server and folder, and pick a backup.
- **Updating:** `docker compose pull && docker compose up -d`.
- **Logs:** `docker compose logs -f`.
