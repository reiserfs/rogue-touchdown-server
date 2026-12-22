# Rogue Touchdown – Dedicated Server

How to host a [Rogue Touchdown](https://roguetouchdown.com) multiplayer room on Linux, on **x86_64** or **ARM64**.

A dedicated server runs the online skirmish (TEAM DEATHMATCH or DEFENSE OF THE AIRSPACE) with nobody playing on it:
players join from the game's server list (or by IP), bots fill the empty seats and a new match starts by itself
when one ends.

*Leia em português: [README.pt-BR.md](README.pt-BR.md)*

This repository holds only documentation and configuration (Docker, systemd). The server itself is a single
executable per architecture, published with each release.

## Contents

- [Requirements](#requirements)
- [Download](#download)
- [Run it](#run-it)
- [Options](#options)
- [Firewall](#firewall)
- [As a service (systemd)](#as-a-service-systemd)
- [Docker](#docker)
- [The server list](#the-server-list)
- [Remote admin](#remote-admin)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)

## Requirements

- Linux on x86_64 (PC, ordinary VPS) or ARM64 (Raspberry Pi 4/5 with a 64-bit OS, Oracle Cloud Ampere, AWS Graviton),
  with glibc 2.35 or newer on x86_64 (Debian 12, Ubuntu 22.04 or later) or 2.34 on ARM64 (Debian 12, Ubuntu 22.04,
  Raspberry Pi OS Bookworm, Oracle Linux 9 or later). The Docker image brings its own.
- About 600 MB of free RAM and one CPU core per room.
- UDP ports 27015 and 27016 reachable from the internet (see [Firewall](#firewall)).
- **The server and the players must run the same game version.**

## Download

| File | Machine |
|---|---|
| `RogueTouchdown-server-<version>-linux-x86_64.zip` | Linux x86_64 |
| `RogueTouchdown-server-<version>-linux-arm64.zip` | Linux ARM64 |

Get them from the [Releases](https://github.com/reiserfs/rogue-touchdown-server/releases) page. Each zip holds
one executable (the game data is inside it). Check the download against the release's `SHA256SUMS.txt`:

```bash
sha256sum -c --ignore-missing SHA256SUMS.txt
```

The server package has no graphics, campaign, music or voices, so it is much smaller than the game. There is no
server package for Windows or macOS: there, the full game runs as a server with the same command line (add
`--headless`).

## Run it

```bash
unzip RogueTouchdown-server-<version>-linux-x86_64.zip
./RogueTouchdown-server.x86_64 --headless -- --server --bots=3 --server-name="My Room"
```

On ARM64 the executable is `RogueTouchdown-server.arm64`. The game's options go after the `--`.

## Options

| Option | Use |
|---|---|
| `--port=N` | Game port (default 27015, UDP). The query port the server list uses is the next one (27016, UDP); several servers on one machine go in steps of 2 (27015, 27017, 27019…). |
| `--bots=N` | Bots per team, 0 to 5. Players who join take a bot's seat. |
| `--score=N` | Points that win the match (50 at least). |
| `--missiles` | AIM-9s, AGM-65s and bombs on the spawn screen. |
| `--time=0\|1\|2` | Day, night or dawn. |
| `--weather=0..5` | 0 clear, 1 light rain, 2 storm, 3 snow, 4 dynamic (starts clear and every 5 min moves between clear, light rain and storm), 5 random each match. |
| `--max-rank=2..6` | Highest aircraft rank on offer. |
| `--rank-unlock` | Ranks open with each pilot's points in the match. |
| `--pad-assist` | Lets players on a gamepad or touch screen use the gun lock (AIM ASSIST). Off by default. |
| `--mode=0\|1` | 0 TEAM DEATHMATCH, 1 DEFENSE OF THE AIRSPACE (DotAir). |
| `--map=ID` | A single map of the mode (default: the mode's first map). |
| `--maps=a,b,c` | Map rotation. DotAir: `cidade_dividida`, `corredores_da_morte`, `rei_dos_mares`. TEAM DEATHMATCH: `arena`, `selva_de_pedra`, `guerra_do_petroleo`. A rotation may mix modes; `mode:map` picks the mode where needed. |
| `--matches-per-map=N` | Matches finished on each map before the next one (default 1). |
| `--server-name="…"` | Name on the server list. |
| `--motd="…"` | Message every player gets on joining. |
| `--announce` | Puts the server on the game's server list. No account needed: see [The server list](#the-server-list). |
| `--server-token=rts_…` | Optional: announces the server in the name of a Rogue Touchdown account. |
| `--admin-password-file=PATH` | File holding the remote admin password (see [Remote admin](#remote-admin)). Without it there is no remote admin. |
| `--guests` | Accepts players without a launcher account, under the name they typed. For LAN games and tests only. |

Players join with their launcher account: the server checks the account's token and uses the account's name.
Without `--guests`, anyone without an account is turned away with "ENTRE PELO LAUNCHER PARA JOGAR ONLINE".

## Firewall

Open UDP 27015 and 27016 (the server list only shows servers that answer on the query port):

```bash
sudo ufw allow 27015:27016/udp                                                          # Ubuntu/Debian with ufw
sudo firewall-cmd --permanent --add-port=27015-27016/udp && sudo firewall-cmd --reload  # Fedora/RHEL
```

On a cloud machine (Oracle, AWS, GCP…) open the same UDP ports in the instance's network rules too. At home,
forward them on the router to the server's machine.

## As a service (systemd)

To start the server with the machine and bring it back if it stops, give it its own user and a systemd user
service:

```bash
sudo useradd -m -s /bin/bash rogue
sudo loginctl enable-linger rogue        # the service runs with nobody logged in and starts at boot
sudo -iu rogue
mkdir -p ~/rogue ~/.config/systemd/user
unzip RogueTouchdown-server-<version>-linux-x86_64.zip -d ~/rogue
mv ~/rogue/RogueTouchdown-server.* ~/rogue/rogue-server
```

Copy [`systemd/rogue-server.service`](systemd/rogue-server.service) to `~/.config/systemd/user/` and
[`systemd/server.env.example`](systemd/server.env.example) to `~/rogue/server.env`, and edit the options there.
For remote admin, write the password to `~/rogue/admin_password` and keep it private:

```bash
printf '%s' 'your-password' > ~/rogue/admin_password && chmod 600 ~/rogue/admin_password
```

Then:

```bash
systemctl --user daemon-reload
systemctl --user enable --now rogue-server
journalctl --user -u rogue-server -f     # the room's log
```

## Docker

The [`docker/`](docker) folder has a `Dockerfile` and a `docker-compose.yml` for x86_64 and ARM64. Put the server
zip(s) of a release in that folder, then:

```bash
docker build --build-arg VERSION=<version> -t rogue-touchdown-server:<version> .
docker run -d --name rogue-server --restart unless-stopped \
  -p 27015:27015/udp -p 27016:27016/udp -v rogue-data:/data \
  -e BOTS=3 -e MISSILES=true -e SERVER_NAME="My Room" -e ADMIN_PASSWORD=... \
  rogue-touchdown-server:<version>
```

or edit `docker-compose.yml` and run `VERSION=<version> docker compose up -d --build`.

- Variables (empty = the game's default): `PORT`, `BOTS`, `SCORE`, `MISSILES`, `TIME`, `WEATHER`, `MAX_RANK`,
  `RANK_UNLOCK`, `MODE`, `MAP`, `MAPS`, `MATCHES_PER_MAP`, `SERVER_NAME`, `MOTD`, `ANNOUNCE`, `SERVER_TOKEN`,
  `ADMIN_PASSWORD` (or `ADMIN_PASSWORD_FILE`, e.g. a secret in `/run/secrets/`). `MISSILES`, `RANK_UNLOCK` and
  `ANNOUNCE` turn on with `true` or `1`. Any other option goes after the image name.
- If you change `PORT`, publish `PORT` and `PORT+1` (UDP) with the same numbers inside and outside the container.
- The server runs as an unprivileged user (uid 10001). Bans, the admins' changes and the stats queue live in the
  `/data` volume.
- The `HEALTHCHECK` asks the query port, as the server list does: `docker ps` shows `healthy`.
- Multi-architecture image: `docker buildx build --platform linux/amd64,linux/arm64 ...` with both zips in the folder.

## The server list

Listing is optional: without `--announce` the room is still open to anyone who has its address (players join
by IP), it just isn't on the game's list.

With `--announce`, the server puts itself on the list with no account and no sign-up. On its first start it makes
its own random key and keeps it in its data folder (`server_key.txt`, under
`~/.local/share/godot/app_userdata/Rogue Touchdown/`, or in the `/data` volume under Docker); the log shows the key's
id, never the key. The list:

- takes the server's address from the connection itself, so a key can only list the machine it runs on;
- ties the address and port to the first key that announces them, so no one else can take over or remove your
  entry while your server keeps announcing (every minute; an entry that goes 3 minutes without one is dropped);
- allows up to 8 listed servers per address.

**Keep `server_key.txt` private and back it up** if you want the same identity after reinstalling. If it leaks,
delete it and restart: the server makes a new one.

## Remote admin

In the game, `~` opens the console. In a room with remote admin, type `/rcon login <password>` (the password never
travels: the server sends a challenge and the game answers with an HMAC of it), then `/rcon <command>`.
`/rcon help` lists them all. The main ones:

| Command | Does |
|---|---|
| `status`, `players`, `maps`, `rules`, `bans` | Show the room. |
| `map <map>` | Changes map now (everyone reloads). |
| `next`, `restart` | Next map of the rotation; restart the match. |
| `rotation a,b,c`, `matches <n>` | Set the rotation and matches per map. |
| `set <rule> <value>` | `bots`, `score`, `time`, `weather`, `missiles`, `gun_assist`, `pad_assist`, `max_rank`, `rank_unlock`; applies from the next match. |
| `weather <0..3>` | Changes the weather for everyone right away. |
| `kick`, `ban`, `unban` | Bans go by account and by IP. |
| `say`, `motd`, `name` | Message, welcome message, room name. |
| `reset` | Drops the admins' changes and goes back to the command line's options. |

Three wrong passwords kick the player. Every command shows in the server log as `[admin] name: command`.

The server keeps what the admins change (rules, rotation, name, welcome message) in
`~/.local/share/godot/app_userdata/Rogue Touchdown/server_admin.cfg`, which wins over the command line when the
service restarts (`/rcon reset` clears it), and the bans in `server_bans.cfg` beside it. Under Docker both are in
the `/data` volume.

## Updating

Stop the server, replace the executable with the new version's and start it again. Players need the same version,
so update when a new game version comes out.

```bash
systemctl --user stop rogue-server
unzip -o RogueTouchdown-server-<new-version>-linux-x86_64.zip -d ~/rogue
mv ~/rogue/RogueTouchdown-server.x86_64 ~/rogue/rogue-server
systemctl --user start rogue-server
```

With Docker, build the image again with the new `VERSION` and recreate the container.

## Troubleshooting

- **The room isn't on the server list:** check `--announce`, the log's `[net]` lines (they say whether the list
  accepted the server), and that UDP 27016 (the query port) is open from outside, in the firewall and in the cloud's
  network rules.
- **"Outro servidor já anuncia este endereço e porta" (another server already announces this address and port):** another key announced the same port on this
  machine less than 3 minutes ago, for example a copy of the server started with a different data folder. Stop it,
  or use another `--port`.
- **Players can't join:** they need the same game version as the server, and UDP 27015 open.
- **"ENTRE PELO LAUNCHER PARA JOGAR ONLINE":** the player started the game without the launcher, or has no account.
- **Logs:** `journalctl --user -u rogue-server -f`, or `docker logs -f rogue-server`. They show who joined, who was
  turned away and every admin command.
