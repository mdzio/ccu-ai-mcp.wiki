# Einbindung in KI-Agenten

Im folgenden sind spezielle Instruktionen und Einbindungsbeispiele für Agenten zu finden.

## Instruktionen für Agenten (AGENTS.md)

Viele Agenten können für ihre wahrzunehmende Aufgabe speziell instruiert werden. Dies erfolgt durch die Datei `AGENTS.md`. Ein zugeschnittenes Beispiel ist im Ordner `agents` zu finden.

## Mistral Vibe

MCP-Server werden bei [Mistral Vibe](https://mistral.ai/products/vibe) in der Konfigurationsdatei `~/.vibe/config.toml` (Linux) bzw. `%USERPROFILE%\.vibe\config.toml` (Windows) angegeben.

Vorlage für eine lokale Anbindung über STDIO:
```toml
[[mcp_servers]]
name = "ccu_smart_home"
transport = "stdio"
command = "<INSTALLATIONSVERZ.>/ccu-ai-mcp"
cwd = "<INSTALLATIONSVERZ.>"
```

Vorlage für eine Netzwerkanbindung über HTTP:
```toml
[[mcp_servers]]
name = "ccu_smart_home"
transport = "streamable-http"
url = "http://<CCU-AI-MCP RECHNER>:2080/mcp"
```
`<CCU-AI-MCP RECHNER>` ist der Name oder die IP-Adresse des Rechners, auf dem der CCU-AI-MCP gestartet wurde.

Vorlage mit HTTPS und API-Schlüssel:
```toml
[[mcp_servers]]
name = "ccu_smart_home"
transport = "streamable-http"
url = "https://<CCU-AI-MCP RECHNER>:2080/mcp"
headers = { "Authorization" = "Bearer <API SCHLÜSSEL>" }
```
`<API SCHLÜSSEL>` muss identisch sein mit dem Wert der Konfigurationsoption `apiKey` in der `config.toml`.

### Tipps

* Eine eventuell bereits vorhandene Konfigurationsoption `mcp_servers = []` muss entfernt werden.
* Bei STDIO werden Log-Meldungen von _CCU-AI-MCP_ in die Log-Datei von _vibe_ übernommen, wenn die Umgebungsvariable `LOG_LEVEL=DEBUG` gesetzt wird. Beispielaufruf: `LOG_LEVEL=DEBUG vibe` (Linux). Der Pfad zur _vibe_ Log-Datei ist `~/.vibe/logs/vibe.log` (Linux).
* Für einen besseren Datenschutz sind folgende Konfigurationsoptionen zu setzen:
  * `enable_telemetry = false`
  * `include_commit_signature = false` (bei Cloud-Modellen)
  * `enable_auto_update = false` (optional)
* Damit _vibe_ im Betriebssystem (selbst) installierte CA-Zertifikate berücksichtigt, ist die Option`enable_system_trust_store = true` zu setzen.

## Strata

[Strata](https://github.com/Niko1221/Strata) ist eine Ausführungsumgebung für lokale LLMs, die zusätzlich einen KI-Agenten mitbringt. Strata bietet den Vorteil bestimmte Modelle, die Größer als das VRAM der Grafikkarte sind, auszuführen.

Über die Desktop-Applikation können zwar MCP-Server konfiguriert werden (_... Mehr_ → _Einstellungen_ → _Tools_ → _Ihre eigenen Werkzeuge_), allerdings kann hier nicht der API-Schlüssel mitgegeben werden. MCP-Server können auch in der pro Modell angelegten Konfigurationsdatei `strata-<modell>.json` konfiguriert werden. Diese liegt unter Windows in `C:\Users\<BENUTZER>\AppData\Local\Strata\install\` und unter Linux in `~/.local/share/strata/install/`. Die folgenden Vorlagen sind hinter der 1. Zeile in die Konfigurationsdatei einzufügen. Dadurch bleibt das JSON-Format der Datei erhalten.

Vorlage für eine Netzwerkanbindung über HTTP:
```json
"mcp_servers": {
  "ccu_smart_home": {
    "url": "http://<CCU-AI-MCP RECHNER>:2080/mcp"
  }
},
```

`<CCU-AI-MCP RECHNER>` ist der Name oder die IP-Adresse des Rechners, auf dem der CCU-AI-MCP gestartet wurde. Wenn der CCU-AI-MCP als Add-On auf der CCU installiert wurde, so ist die IP-Adresse der CCU zu verwenden.

Vorlage mit HTTPS und API-Schlüssel:
```json
"mcp_servers": {
  "ccu_smart_home": {
    "url": "https://<CCU-AI-MCP RECHNER>:2080/mcp",
    "headers": { "Authorization": "Bearer <API SCHLÜSSEL>" }
  }
},
```

Der `<API SCHLÜSSEL>` muss identisch sein mit dem Wert der Konfigurationsoption `apiKey` in der `config.toml` des CCU-AI-MCPs. Bei einer Installation als Add-On auf der CCU wird der API-Schlüssel auf der Konfigurationsseite angezeigt (_Einstellungen_ → _Systemsteuerung_ → _CCU-AI-MCP_) und kann dort auch angepasst werden.
