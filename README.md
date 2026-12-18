# home-server

Infrastructure as code for a two-node homelab. Each node runs a Docker Compose
stack, and both share this repository: `compose/hp/` for the homelab node and
`compose/nvidia/` for the homeserver node.

## Nodes

| Node | Hostname | Role | Compose root |
|------|----------|------|--------------|
| Homelab | webninja.me | Smart home, cameras, automations, backups | `compose/hp/` |
| Homeserver | techsanctuary.me | Media, photos, GPU compute | `compose/nvidia/` |

Both nodes are peers on the same LAN and join a Tailscale mesh. The homeserver
pushes media backups to the homelab over rsync.

## Repository layout

```
home-server/
├── compose/
│   ├── hp/            # homelab stacks
│   └── nvidia/        # homeserver stacks
├── tools/             # helper scripts (disk, docker, shell, oh-my-posh)
├── archive/           # retired configurations
├── matter/            # Matter server assets
├── .gitmodules        # submodule definitions
└── README.md
```

## Stacks

### Homelab (`compose/hp/`)

Smart home and infrastructure services:

- `smart-home/` — Home Assistant, Mosquitto MQTT, Matter, ESPHome, Music Assistant
- `traefik/` — reverse proxy and routing rules
- `monitoring/` — Netdata, Glances, Dozzle, Speedtest, Watchtower
- `crowdsec/` — intrusion prevention with bouncers
- `scrypted/` — camera integration and NVR
- `frigate/` — video NVR
- `vault/` — Vaultwarden password server
- `syncthing/`, `cloudflare/`, `bezzle/`, `searxng/`, `overleaf/`, `obsidian-sync/`

Custom projects, managed as git submodules:

- `Smart-Garage/` — garage door controller with camera vision
- `front-door-camera/` — front door camera and lock
- `tapo-door-bell/` — TP-Link doorbell to MQTT bridge
- `SMS-Relay/` — SMS gateway with Cloudflare tunnel

### Homeserver (`compose/nvidia/`)

Media and compute services:

- `smart-media/` — Plex, Jellyfin, Navidrome, Audiobookshelf, downloaders, requesters
- `immich/` — photo server with machine learning
- `traefik/` — reverse proxy and routing rules
- `monitoring/` — Glances, Dozzle, Speedtest
- `n8n/`, `nextcloud/`, `openUI/`, `photo/`, `share/`, `scrobble/`, `searxng/`
- `tailscale-vpn/`, `windows/`, `dashboard/`, `db/`, `esphome/`, `file-browser/`, `proxy/`

## Submodules

Four projects live in their own repositories and are pulled in as submodules
under `compose/hp/`. Clone with submodules:

```bash
git clone --recurse-submodules git@github.com:pratikngupta/home-server.git
```

Or initialize submodules in an existing clone:

```bash
git submodule update --init --recursive
```

To update a submodule after changing its own repository:

```bash
cd compose/hp/<project>
git pull
cd ../../..
git add compose/hp/<project>
git commit -m "Bump <project> submodule"
```

## Branches

- `main` — integration branch; both nodes merge into it
- `hp` — homelab working branch
- `nvidia` — homeserver working branch

## Conventions

- Secrets live in `.env` files, which are gitignored. Never commit them.
- Runtime data (snapshots, archives, databases) is gitignored.
- Each stack is self-contained in its own directory with a `docker-compose.yml`.
- Back up a compose file before editing and validate with `docker compose config -q`.