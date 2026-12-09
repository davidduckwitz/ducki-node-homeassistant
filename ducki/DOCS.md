# DucKI Agent

Der DucKI-Agent als Home-Assistant-Add-on: Chat, Sprachmodus, Plugins, Skills und Workflows,
geöffnet über **DucKI** in der Seitenleiste.

## Installation

Home Assistant baut das Add-on beim Installieren direkt auf dem Gerät aus dem Quellcode.
Das dauert je nach Hardware **10 bis 40 Minuten** und braucht beim Bauen etwa **3-4 GB RAM**
(Raspberry Pi 4/5 mit 4 GB oder mehr, N100, x86). Währenddessen zeigt der Add-on-Store nur
„Installiere…“ – das ist normal. Updates werden genauso neu gebaut.

## Einrichtung

1. Add-on starten und **DucKI** in der Seitenleiste öffnen.
2. Unter **Einstellungen → Provider** ein Sprachmodell einrichten (z. B. OpenRouter, Anthropic,
   OpenAI oder ein Ollama-Server im Netz). Lokale Modelle laufen nicht im Add-on selbst –
   dafür reicht die Hardware einer typischen HA-Installation nicht.
3. Optional das Plugin **homeassistant** aus dem Katalog installieren. Es ist im Add-on schon
   vorkonfiguriert (Supervisor-API) und braucht keinen Long-Lived-Token. Wer lieber einen eigenen
   Token oder eine andere HA-Instanz nutzt, trägt das in den Plugin-Einstellungen ein; das hat
   Vorrang.

## Optionen

| Option | Bedeutung |
|---|---|
| `shared_workspace` | Arbeitsordner des Agents. Standard `/share/ducki`, damit Dateien auch per Samba erreichbar sind. |
| `log_level` | `debug`, `info`, `warn` oder `error`. |
| `env_vars` | Zusätzliche Umgebungsvariablen (Name/Wert), z. B. API-Schlüssel. |

## Daten

Datenbank, Plugins, Skills und Prompts liegen im Add-on-Datenordner und sind in
Home-Assistant-Backups enthalten. Geänderte Core-Skills werden bei einem Update ersetzt; die
vorherige Version liegt dann unter `backups/seed-<version>/` im Datenordner.

Der Agent sieht `/share`, `/media` (lesen und schreiben) und die HA-Konfiguration unter
`/homeassistant` (nur lesen).

## Sicherheit

Der Agent hat kein eigenes Login und kann Shell-Befehle ausführen. Über die Seitenleiste
(Ingress) ist er durch das Home-Assistant-Login geschützt. Der Port 3001 ist deshalb
standardmäßig **nicht** freigegeben; wer ihn unter **Netzwerk** aktiviert, öffnet den Agent ohne
Login für das ganze Netz.

## Nicht verfügbar im Add-on

Desktop-Steuerung, Bildschirmfreigabe, Fernzugriff über Tailscale (Home Assistant hat dafür ein
eigenes Add-on) sowie lokale TTS/STT-Server (Chatterbox, faster-whisper) – diese brauchen eine
GPU bzw. den Windows-Desktop.
