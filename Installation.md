# Installation

## Voraussetzungen

Der _CCU-AI-MCP_ ist ein MCP-Server. Er enthält weder ein LLM (Large Language Model), eine Convertional-UI oder einen KI-Agenten. Diese müssen zusätzlich zum _CCU-AI-MCP_ bereit gestellt werden. Im Folgenden ist eine unvollständige Liste zu finden.

Generische KI-Agenten:
* OpenClaw
* Hermes Agent

Coding-Agenten:
* [Mistral Vibe for Code](https://mistral.ai/products/vibe/code/) (Anbindung siehe weiter unten)
* Claude Code

Conversational-UIs:
* [Open WebUI](https://github.com/open-webui/open-webui)

In der Regel können KI-Agenten oder Conversational-UIs lokale LLMs oder auch LLMs in der Cloud verwendet werden. Eine Möglichkeit, LLMs lokal auszuführen, ist [Ollama](https://ollama.com/), vorausgesetzt, die entsprechende Hardware ist vorhanden.

## Manuelle Installation

Zur Installation vom CCU-AI-MCP muss die zur Rechnerplattform passende Datei in einem Verzeichnis entpackt werden. Pakete zur automatischen Installation existieren bisher nicht.

## Installation als Add-On auf der CCU

_Hinweis: Generell sollte vor der Installation von Add-Ons auf der CCU ein System-Backup erstellt werden._

Der _CCU-AI-MCP_ kann als Add-On direkt auf der CCU installiert werden. Dies ist die empfohlene Installationsvariante für den Betrieb auf einer [OpenCCU](https://openccu.de) oder CCU3, da der _CCU-AI-MCP_ dort automatisch gestartet wird und die CCU unter der Adresse `localhost` direkt erreich ist. Die Installation erfolgt über die Web-UI der CCU unter _Einstellungen_ → _Systemsteuerung_ → _Zusatzsoftware_. In diesem Dialog kann auch ein Neustart des _CCU-AI-MCP_ durchgeführt werden.

Als Download für die Add-On-Installation ist die jeweilige `ccu-addon`-Distribution zu verwenden (siehe [Download](Download)).

### Konfiguration

Das Add-On wird mit einer vorkonfigurierten Konfigurationsdatei ausgeliefert. Im Gegensatz zur manuellen Installation sind folgende Einstellungen bereits gesetzt:
* Die CCU-Adresse steht auf `localhost`.
* Als Transport wird `https` auf Port `2080` verwendet.
* Als TLS-Zertifikat wird das Zertifikat der CCU (`/etc/config/server.pem`) verwendet.
* Bei der Installation wird automatisch ein zufälliger API-Key generiert.

Die Konfigurationsdatei befindet sich unter `/usr/local/addons/ccu-ai-mcp/config.toml` und kann mit dem vorinstallierten [Editor VI](CCU-Dateitransfer-und-Konsolenzugriff#texteditor-vi) editiert werden. Die Konfigurationsdatei darf nur editiert werden, wenn der _CCU-AI-MCP_ gestoppt ist.

### Firewall der CCU

In der Firewall der CCU muss der Port `2080` (HTTPS) freigegeben werden, damit KI-Agenten von anderen Rechnern auf den _CCU-AI-MCP_ zugreifen können. Die Firewall-Einstellungen befinden sich in der Web-UI der CCU unter _Einstellungen_ → _Systemsteuerung_ → _Sicherheit_.

### Dateiorte

Dateiorte des _CCU-AI-MCP_ auf der CCU3/OpenCCU nach der Installation des Add-Ons:
* Hauptverzeichnis: `/usr/local/addons/ccu-ai-mcp`
* Konfigurationsdatei: `/usr/local/addons/ccu-ai-mcp/config.toml`
* Werkzeugkonfiguration: `/usr/local/addons/ccu-ai-mcp/tools.toml`
* Log-Datei: `/var/log/ccu-ai-mcp.log`
* Start-/Stop-Skript: `/usr/local/etc/config/rc.d/ccu-ai-mcp`

### Start-/Stop-Skript

Auf der Kommandozeile/Konsole der CCU/OpenCCU können folgende Befehle verwendet werden:

Stoppen des _CCU-AI-MCP_:
```
/usr/local/etc/config/rc.d/ccu-ai-mcp stop
```

Starten des _CCU-AI-MCP_:
```
/usr/local/etc/config/rc.d/ccu-ai-mcp start
```

Neustart des _CCU-AI-MCP_:
```
/usr/local/etc/config/rc.d/ccu-ai-mcp restart
```

### Log-Meldungen

Das Ende der Log-Datei verfolgen (Beenden mit Strg-C):
```
tail -f /var/log/ccu-ai-mcp.log
```
