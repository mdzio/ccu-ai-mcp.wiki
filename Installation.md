# Installation

## Manuelle Installation

Zur Installation vom CCU-AI-MCP muss die zur Rechnerplattform passende Datei (siehe [Download](Download)) in einem Verzeichnis entpackt werden. Ein automatischer Start durch das Betriebssystem, Zertifikats- und Firewall-Einstellungen müssen manuell eingerichtet werden.

## Installation als Add-On auf der CCU

_Hinweis: Generell sollte vor der Installation von Add-Ons auf der CCU ein System-Backup erstellt werden._

Der _CCU-AI-MCP_ kann als Add-On direkt auf der CCU installiert werden. Dies ist die einfachste Installationsvariante. Die Installation erfolgt über die Web-UI der CCU unter _Einstellungen_ → _Systemsteuerung_ → _Zusatzsoftware_. In diesem Dialog kann auch ein Neustart des _CCU-AI-MCP_ durchgeführt werden.

Als Download für die Add-On-Installation ist die jeweilige `ccu-addon`-Distribution zu verwenden (siehe [Download](Download)).

### Konfiguration

Das Add-On wird mit einer vorgefertigten Konfigurationsdatei ausgeliefert. Folgende Einstellungen sind bereits gesetzt:
* Die CCU-Adresse steht auf `localhost`.
* Der CCU-Proxy wird umgangen und der interne Port direkt verwendet (`useInternalPort = true`).
* Als MCP-Transport wird `https` auf Port `2080` verwendet.
* Als TLS-Zertifikat wird das Zertifikat der CCU (`/etc/config/server.pem`) verwendet.
* Bei der ersten Installation wird automatisch ein zufälliger API-Key generiert.

Die Konfigurationsdatei befindet sich unter `/usr/local/addons/ccu-ai-mcp/config.toml` und kann über den [Konsolenzugriff](CCU-Dateitransfer-und-Konsolenzugriff) auf der OpenCCU editiert werden. Damit die Änderungen übernommen werden muss der _CCU-AI-MCP_ neu gestartet werden. Bei einem Update des Add-Ons wird eine bestehende Konfigurationsdatei erhalten und nicht überschrieben.

### Firewall der CCU

In der Firewall der CCU muss der Port `2080` (HTTPS) freigegeben werden, damit KI-Agenten von anderen Rechnern auf den _CCU-AI-MCP_ zugreifen können. Die Firewall-Einstellungen befinden sich in der Web-UI der CCU unter _Einstellungen_ → _Systemsteuerung_ → _Sicherheit_.

### Zertifikat

Bei der Installation als Add-On auf der CCU verwendet der _CCU-AI-MCP_ das Zertifikat der CCU. Dies wird in der Regel von der CCU automatisch erstellt und selbst signiert. Über _Einstellungen_ → _Systemsteuerung_ → _Netzwerkeinstellungen_ besteht die Möglichkeit ein anderes Zertifikat, z.B. von einer Zertifizierungsstelle, zu installieren. Bei Zertifikatsproblemen besteht die Möglichkeit zu Testzwecken das unverschlüsselte Protokoll _HTTP_ in den Einstellungen des _CCU-AI-MCP_ auszuwählen.

### API-Schlüssel

Der API-Schlüssel, der *beim Agenten* in der MCP-Konfiguration hinterlegt werden muss, ist in der Konfigurationsdatei `/usr/local/addons/ccu-ai-mcp/config.toml` in der Option `apiKey` zu finden. Bei der Erstinstallation wird dieser automatisch generiert.

### Log-Datei

Log-Meldungen zur Fehlersuche sind in der Datei `/var/log/ccu-ai-mcp.log` zu finden. Es können zusätzliche Log-Meldungen durch das Setzen der Option `logLevel = 'DEBUG'` in der Konfiguratiosdatei aktiviert werden.

### Dateiorte

Dateiorte des _CCU-AI-MCP_ auf der CCU/OpenCCU nach der Installation des Add-Ons:
* Hauptverzeichnis: `/usr/local/addons/ccu-ai-mcp`
* Konfigurationsdatei: `/usr/local/addons/ccu-ai-mcp/config.toml`
* Werkzeugkonfiguration: `/usr/local/addons/ccu-ai-mcp/tools.toml`
* Log-Datei: `/var/log/ccu-ai-mcp.log`
* Start-/Stop-Skript: `/etc/config/rc.d/ccu-ai-mcp`

_Für den Zugriff auf diese Dateien wird auf den Abschnitt [CCU-Dateitransfer und Konsolenzugriff](CCU-Dateitransfer-und-Konsolenzugriff) verwiesen._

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

_Für den Zugriff auf die Konsole der CCU wird auf den Abschnitt [CCU-Dateitransfer und Konsolenzugriff](CCU-Dateitransfer-und-Konsolenzugriff) verwiesen._

### Log-Meldungen

Das Ende der Log-Datei verfolgen (Beenden mit Strg-C):
```
tail -f /var/log/ccu-ai-mcp.log
```
