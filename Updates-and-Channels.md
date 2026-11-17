# Updates and Channels

**System → Update** shows the version you're running and whether a newer one is available on your chosen channel.

## Channels

| Channel | What you get |
|---|---|
| Stable | Tagged releases. Recommended. |
| RC, Beta, Alpha | Pre-releases at increasing levels of risk |
| Nightly | The latest verified revision of `main` |

## How updates apply

- **Docker:** pull the new image tag and recreate the container. Your `/config` volume keeps your settings.
- **Source installs:** eligible installs can apply a fast-forward update, keeping a guarded rollback.
- **Windows and Android apps:** download the new build from [Releases](https://github.com/BlizzHacker/romarr/releases).

Source installs can also inspect an exact pull-request revision, explicitly approve it, and roll back. ROMarr refuses an update when the checkout has local changes or Git can't be verified.

## Check your version

`GET /api/v1/system/status` reports the running version. When reporting a bug, include it.

Full guide: [UPDATE-CHANNELS.md](https://github.com/BlizzHacker/romarr/blob/main/docs/UPDATE-CHANNELS.md).
