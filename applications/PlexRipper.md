# Reaparr

![Reaparr logo](https://raw.githubusercontent.com/Reaparr/Reaparr/refs/heads/dev/export/reaparr/logo/reaparr-full.svg)

## Description
Reaparr (formerly PlexRipper) is a cross-platform Plex media downloader. Browse servers you have access to and download selected media to your own storage. It supports multiple Plex accounts and servers, parallel and resumable downloads, and Sonarr/Radarr integration. Only copy media you are authorized to download.

## Notes
**Template created by Pi\-Hosted Series**  
**Check our Github page: [https://github.com/pi\-hosted/pi\-hosted](https://github.com/pi-hosted/pi-hosted)**  
  
**Official Webpage:** <https://www.reaparr.rocks/>  
**Official Docker Documentation:** <https://www.reaparr.rocks/docs/installation/docker>  
**Source Code:** <https://github.com/Reaparr/Reaparr>  
  
  


## Image
reaparr/reaparr:latest

## Categories
- Downloader

## Ports
- 7000:7000/tcp

## Volumes
| Container | Bind |
|-----------|------|
| /Config | /opt/appdata/plexripper |
| /Downloads | /appdata/downloads |
| /Movies | /appdata/downloads/movies |
| /TvShows | /appdata/downloads/tvshows |

The existing host paths are retained. The configuration mount inside the container is `/Config` (capital `C`).

## Environment Variables
| Name | Label | Default | Description |
|------|-------|---------|-------------|
| PUID | PUID | ```1000``` | `````` |
| PGID | PGID | ```1000``` | `````` |
| TZ | TZ | ```Etc/UTC``` | Container timezone |

## Labels
| Key | Value |
|-----|-------|
| traefik.enable | ```true``` |
| traefik.http.routers.reaparr.rule | ```Host(`reaparr.{$TRAEFIK_INGRESS_DOMAIN}`)``` |
| traefik.http.routers.reaparr.entrypoints | ```https``` |
| traefik.http.services.reaparr.loadbalancer.server.port | ```7000``` |
| traefik.http.routers.reaparr.tls | ```true``` |
| traefik.http.routers.reaparr.tls.certresolver | ```default``` |
| traefik.http.routers.reaparr.middlewares | ```traefik-forward-auth``` |
| mafl.enable | ```true``` |
| mafl.title | ```Reaparr``` |
| mafl.description | ```Download selected media from Plex servers you have access to, with parallel and resumable downloads and Sonarr/Radarr integration.``` |
| mafl.link | ```https://reaparr.{$TRAEFIK_INGRESS_DOMAIN}``` |
| mafl.icon.wrap | ```true``` |
| mafl.icon.color | ```#007acc``` |
| mafl.status.enabled | ```true``` |
| mafl.status.interval | ```60``` |
| mafl.group | ```Downloader``` |
| mafl.icon.url | ```https://raw.githubusercontent.com/Reaparr/Reaparr/refs/heads/dev/export/reaparr/logo/reaparr-full.svg``` |

