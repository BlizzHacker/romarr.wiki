# Installation

ROMarr listens on port **6868**. Before you start, decide where its settings, downloads and ROMs will live. ROMs and downloads are usually far larger than the app.

## Pick a method

| Method | Best for | How |
|---|---|---|
| Docker Compose | Most servers, NAS hosts, Docker Desktop | See below |
| Unraid | Unraid servers | [Official Community Applications listing](https://ca.unraid.net/apps/romarr-04jslct0riva81?q=romarr) (`ghcr.io/blizzhacker/romarr`) |
| Windows app | Windows 10/11 x64 | Download the Windows ZIP from [Releases](https://github.com/BlizzHacker/romarr/releases), extract it, run **ROMarr.exe** |
| macOS, Linux, SteamOS | Desktops, laptops, Steam Deck | `./scripts/start-desktop.sh` from a checkout |
| Android | Android 7+ phones, tablets, handhelds | APK from [Releases](https://github.com/BlizzHacker/romarr/releases), or the Google Play beta |
| Proxmox LXC | Proxmox hosts | [LXC installer](https://github.com/BlizzHacker/romarr/blob/main/docs/INSTALL.md#proxmox-lxc) |
| Home Assistant | Home Assistant OS | [Add-on](https://github.com/BlizzHacker/romarr/blob/main/docs/INSTALL.md#home-assistant) |
| From source | Development, existing Python hosts | [Source install](https://github.com/BlizzHacker/romarr/blob/main/docs/INSTALL.md#from-source) |

## Docker Compose quick start

```bash
mkdir -p romarr/config romarr/roms romarr/downloads
cd romarr
```

Save as `compose.yaml`:

```yaml
services:
  romarr:
    image: ghcr.io/blizzhacker/romarr:latest
    container_name: romarr
    restart: unless-stopped
    ports:
      - "6868:6868"
    environment:
      PUID: 1000
      PGID: 1000
      UMASK: "002"
      TZ: Etc/UTC
      LIBRARY_KIND: folder
      LIBRARY_PATH: /roms
    volumes:
      - ./config:/config
      - ./roms:/roms
      - ./downloads:/downloads
```

Set `PUID`/`PGID` to the owner of your ROM and download folders (`id -u`, `id -g`), then:

```bash
docker compose up -d
```

Open `http://YOUR-SERVER:6868`, set a password, and follow **Settings → Setup Guide**.

If you already use RomM, mount its real ROM folder instead of `./roms`.

## The rule that catches everyone

Your download client and ROMarr must see completed downloads **at the same path**. If the client says `/downloads/game.zip`, ROMarr must be able to open `/downloads/game.zip` too. Inside a container, `localhost` means the container itself, not your server. See [paths that need to agree](https://github.com/BlizzHacker/romarr/blob/main/docs/GETTING-STARTED.md#paths-that-need-to-agree).

## After installing

- Settings you save in the web UI win over environment variables after the first run.
- Your API key is under **Settings → General**. Use it for apps, scripts and [[AI Agents]].
- Back up the config folder. It holds your settings and history.

Full guide: [INSTALL.md](https://github.com/BlizzHacker/romarr/blob/main/docs/INSTALL.md).
