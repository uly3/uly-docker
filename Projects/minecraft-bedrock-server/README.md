# Minecraft Bedrock Server in Docker

A Minecraft **Bedrock Dedicated Server** (BDS) in one container. You choose the BDS version, the world lives in a named volume, and players join over **NetherNet**, the connection Bedrock has used since version 26.60.

```mermaid
flowchart LR
    df["Dockerfile<br/>BDS_VERSION"] -->|"docker compose up"| img["image<br/>Debian 13 + BDS"]
    img -->|"copied in once,<br/>while the volume is empty"| vol[("volume server-data<br/>server · worlds · settings")]
    vol --- ctr["container<br/>bedrock_server as minecraft"]
    ctr <-->|"TCP 19132 join<br/>UDP 19132 play"| players["players"]
```

**The one thing to know:** the image fills the volume only the first time. After that, the server, world and settings in the volume are what run, and rebuilding the image doesn't touch them. To update Bedrock, see [Updating Bedrock](#updating-bedrock).

## Features

- Debian 13 slim, with the BDS version set in one line (`BDS_VERSION`)
- Runs as a non-root `minecraft` user
- NetherNet out of the box: `transport=nethernet`, `server-udp-ports=19132`
- The world and settings live in a named volume and survive rebuilds
- Comes back after a crash or a reboot. A health check watches the join port, and logs are capped at 30 MB

## Requirements

- A Linux x86-64 host with Docker Engine and the Compose plugin. The container uses host networking ([why](#why-host-networking))
- TCP **and** UDP 19132 reachable by your players, through a firewall, a VPN or a tunnel

Commands below are plain `docker`. Add `sudo` if your user isn't in the `docker` group. Mojang lists only Ubuntu 22.04+ as supported for BDS. This image runs it on Debian 13 (tested with 1.26.66.1).

## Quick start

1. In `Dockerfile`, set `BDS_VERSION` to the current version from [minecraft.net](https://www.minecraft.net/en-us/download/server/bedrock). Players must run the same version.
2. In `docker-compose.yml`, set `TZ` to your timezone.
3. Build and start it:
   ```bash
   docker compose up -d      # first run: builds the image (downloads BDS) and creates the volume
   docker compose logs -f    # wait for "Server started." — Ctrl+C stops watching, not the server
   ```
4. In Minecraft, go to **Play → Servers → Add Server** and enter your host's IP and port `19132`.
5. The first join asks whether to trust the server. Choose **Trust and Join**. Then run `serveridentity save` in the [console](#everyday-commands) once, so players aren't asked again after every restart.

> **EULA:** Building the image downloads BDS from minecraft.net, which means you accept the [Minecraft EULA](https://www.minecraft.net/en-us/eula) and Privacy Policy. The EULA doesn't allow you to share Mojang's software. Keep built images private (your own registry is fine) and share this Dockerfile instead.

## Everyday commands

Run these from this folder. Compose uses the service name `bedrock`; plain `docker` uses the container name `docker-minecraft-server`.

| Task | Command |
|---|---|
| Status | `docker compose ps` — shows `healthy` once the join port answers |
| Live log | `docker compose logs -f` |
| Server console | `docker attach docker-minecraft-server`, then type commands (`list`, `say hi`). Leave with **Ctrl+P, Ctrl+Q**, never Ctrl+C |
| **Safe restart** | Type `stop` in the console. It saves and quits, and Docker starts it again |
| **Safe shutdown** | Type `stop` in the console. When `Server started.` shows again, run `docker compose stop` |
| Start again | `docker compose start` |
| Shell inside | `docker compose exec bedrock bash` |

### ⚠ Stopping safely

BDS saves only when you type `stop` in its console. `docker compose stop`, `restart` and `down`, an `up` that recreates the container, and a host reboot all end it on the spot without saving. Stop it from the console first.

**Never run `docker compose down -v`.** The `-v` deletes the volume, and the world with it.

## Changing settings

```bash
docker compose cp bedrock:/opt/bedrock/server.properties .
nano server.properties
docker compose cp server.properties bedrock:/opt/bedrock/server.properties
```

Then do a safe restart. The copy left in this folder is git-ignored.

## Bring your own world

```bash
docker compose up --no-start                        # builds and creates everything, but doesn't start
docker compose cp ./worlds bedrock:/opt/bedrock/    # your worlds/<world name>/ folder
```

Set `level-name` in `server.properties` to the world's folder name ([Changing settings](#changing-settings)), then run `docker compose start`. A world saved by a newer Bedrock version needs a server at least that new.

## Updating Bedrock

Players' games update on their own, and the server has to match them. Rebuilding the image won't do it, because the server lives in the volume. Update the files in the volume instead:

1. [Back up](#backups), then do a safe shutdown.
2. Download the new version over the old one, keeping your settings, and start it:
   ```bash
   NEW=1.26.xx.x    # the new version number from minecraft.net
   docker compose run --rm bedrock sh -c "curl -fL -A 'Mozilla/5.0' -o /tmp/server.zip https://www.minecraft.net/bedrockdedicatedserver/bin-linux/bedrock-server-$NEW.zip && unzip -oq /tmp/server.zip -d /opt/bedrock -x server.properties allowlist.json permissions.json && chmod +x /opt/bedrock/bedrock_server"
   docker compose start
   ```
3. Set `BDS_VERSION` in the `Dockerfile` to the same number, so a fresh install matches.

`run --rm` starts a throwaway container with the same image and volume, but no server. The `-x` list keeps your `server.properties`, allow-list and permissions. A wrong version number fails the download and changes nothing. Never put an older server on a newer world.

## Backups

Do a safe shutdown first, then:

```bash
docker compose run --rm -v "$PWD":/backup bedrock tar czf /backup/worlds-$(date +%F).tar.gz -C /opt/bedrock worlds
docker compose start
```

This writes `worlds-YYYY-MM-DD.tar.gz` to this folder (git-ignored). Copy it somewhere off the host.

**Restore:** do a safe shutdown, then run the commands below. The current `worlds` folder is moved aside, not deleted, and a wrong file name stops it before anything moves.

```bash
FILE=worlds-2026-12-01.tar.gz    # the backup to restore
docker compose run --rm -v "$PWD":/backup bedrock sh -c "tar tzf /backup/$FILE > /dev/null && mv /opt/bedrock/worlds /opt/bedrock/worlds.old-$(date +%s) && tar xzf /backup/$FILE -C /opt/bedrock"
docker compose start
```

## Playing over the internet

Pick one way in:

| Way | Notes |
|---|---|
| **VPN** (WireGuard, Tailscale) | Players join your network and use the host's LAN IP. Nothing is exposed |
| **[playit.gg](https://playit.gg) tunnel** | No port forwarding, and your home IP stays hidden. Install the playit agent on the host and create a free **Minecraft Bedrock → Bedrock Dedicated Server (NetherNet with signaling)** tunnel to `127.0.0.1:19132`. Players add the tunnel's **hostname** with port `19132`, not its IP or the UDP port it lists |
| **Port forwarding** | Forward **TCP and UDP** 19132 to the host. Players can see your home IP |

Before you share the address, turn on the allow-list: set `allow-list=true` in `server.properties`, do a safe restart, then run `allowlist add "<gamertag>"` in the console for each player.

**Consoles** (Xbox, PlayStation, Switch) have no Add Server button. The usual workaround is [BedrockConnect](https://github.com/Pugmatt/BedrockConnect), which works through the console's DNS settings (NetherNet support since 1.72.0).

## Troubleshooting

A NetherNet join goes through two doors: a knock on **TCP** 19132, then gameplay over **UDP** 19132.

| You see | It means | Check |
|---|---|---|
| "An error occurred… *Terracotta*" | Mojang's catch-all message | Tap **Show details** for the `InitialConnection-##` code |
| `InitialConnection-13` | The knock (TCP 19132) didn't get through | From the player's network, `curl http://<host>:19132/v1/join` should print JSON |
| `InitialConnection-83` (*Door*) | The knock worked, but UDP didn't connect | UDP 19132 open all the way; `server-udp-ports=19132` |
| `InitialConnection-45` | The allow-list turned the player away | `allowlist add "<gamertag>"` |
| "Outdated server" or "Outdated client" | The versions differ | [Update](#updating-bedrock) the server, or the player updates |
| `TRANSPORT TYPE ERROR` in the log | The server is on the old RakNet transport | `transport=nethernet` in `server.properties` |
| `unhealthy` in `docker compose ps` | The join port isn't answering | `docker compose logs` |

To see the network settings: `docker compose exec bedrock grep -E '^(server-port|server-udp-ports|transport)=' server.properties`

The `InitialConnection` codes come from player reports. Mojang doesn't document them.

## Why host networking

NetherNet tells each player which address to use for gameplay. On Docker's default bridge network, the server only knows its container address (172.x), which players can't reach. Host networking gives the container the host's own address, and there are no port mappings to keep in sync.

## Files

| File | What it does |
|---|---|
| `Dockerfile` | The image: Debian 13 slim, BDS `BDS_VERSION`, the NetherNet settings, the health check |
| `docker-compose.yml` | How it runs: host network, the `server-data` volume, restart policy, console, log limits |
| `.dockerignore` | Sends only the `Dockerfile` to the builder, so `.env` files, worlds and backups never reach it |