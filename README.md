# DucKI Home Assistant Add-ons

Add-on-Repository für [Home Assistant](https://www.home-assistant.io/).

[![Repository hinzufügen](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fdavidduckwitz%2Fducki-node-homeassistant)

Oder manuell: **Einstellungen → Add-ons → Add-on Store → ⋮ → Repositories** und
`https://github.com/davidduckwitz/ducki-node-homeassistant` eintragen.

## Add-ons

- [**DucKI Agent**](ducki/DOCS.md) – KI-Agent mit Chat, Sprachmodus, Plugins und
  Home-Assistant-Steuerung in der Seitenleiste.

## Wie das gebaut wird

Home Assistant baut das Add-on beim Installieren selbst: Der Quellcode wird aus
[ducKI-Agent](https://github.com/davidduckwitz/ducKI-Agent) (Tag aus `DUCKI_REF` in `ducki/Dockerfile`)
geladen und auf dem Gerät gebaut. Es gibt kein vorgebautes Image, keine Registry und keine
GitHub Actions.

Für eine neue Version:

1. Im Hauptrepository einen Tag `v<version>` anlegen (z. B. über ein Release).
2. Hier `version` in `ducki/config.yaml` und `DUCKI_REF` in `ducki/Dockerfile` anheben,
   `CHANGELOG.md` ergänzen, committen und pushen.
