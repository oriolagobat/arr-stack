# Set up

```bash
mkdir -p <path-to-your-arr-stack>/config/{jellyfin,radarr,sonarr,prowlarr,qbittorrent,bazarr}
mkdir -p <path-to-your-arr-stack>/data/{downloads/{incomplete,complete},media/{movies,tv}}
```

```env
TZ=Europe/Madrid
PUID=501 # MacOS
PGID=20 # MacOS
ROOT_DIR=/Users/<path-to-your-arr-stack>
```

## Series setup

Start the stack and open Sonarr at [http://localhost:8989](http://localhost:8989).

```bash
docker compose up -d
```

Configure the services using their Docker network names:

- Sonarr: set the root folder to `/data/media/tv`, then add qBittorrent at `http://qbittorrent:8080` with the category `tv-sonarr`.
- Prowlarr: add Sonarr as an application using `http://sonarr:8989` and the API key from Sonarr's settings.
- Bazarr: connect to Sonarr using host `sonarr`, port `8989`, and the same Sonarr API key.
- Jellyfin: add a Shows library using `/data/media/tv`.

Sonarr and qBittorrent both mount the same `/data` directory so downloads and media use consistent paths and support [hardlinks and atomic moves](https://wiki.servarr.com/docker-guide#consistent-and-well-planned-paths).

## TODO: Move here obsidian documentation on setup
