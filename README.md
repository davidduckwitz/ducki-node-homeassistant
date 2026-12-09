# DucKI Home Assistant Add-ons

Add-on-Repository für [Home Assistant](https://www.home-assistant.io/).

[![Repository hinzufügen](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fdavidduckwitz%2Fducki-node-homeassistant)

Oder manuell: **Einstellungen → Add-ons → Add-on Store → ⋮ → Repositories** und
`https://github.com/davidduckwitz/ducki-node-homeassistant` eintragen.

## Add-ons

- [**DucKI Agent**](ducki/DOCS.md) – KI-Agent mit Chat, Sprachmodus, Plugins und
  Home-Assistant-Steuerung in der Seitenleiste.

## Wie das gebaut wird

Das Add-on ist eine dünne Schicht über dem Docker-Image `ghcr.io/davidduckwitz/ducki-agent`,
das im Hauptrepository (`Dockerfile`, Workflow `docker-image.yml`) für amd64 und aarch64 gebaut
wird. Für eine neue Version:

1. Im Hauptrepository den Tag `v<version>` pushen (baut und veröffentlicht das Image).
2. Hier `version` in `ducki/config.yaml` und die Tags in `ducki/build.yaml` anheben,
   `CHANGELOG.md` ergänzen, committen und pushen.

Das Image muss auf ghcr.io **öffentlich** sein, sonst kann Home Assistant es nicht laden.
