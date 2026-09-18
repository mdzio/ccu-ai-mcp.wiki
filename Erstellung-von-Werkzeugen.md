# Erstellung von Werkzeugen

Die Definition eines Tools erfolgt durch eine neue `[[tool]]` Sektion in der Werkzeugkonfigurationsdatei `tools.toml`.

Folgende Optionen zur Konfiguration eines Tools existieren in der `[[tool]]` Sektion:

Name        | Datentyp | Bedeutung
------------|---|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
name        | string | Der Name des Werkzeug sollte von der Funktionalität abgeleitet sein: z.B. `list_programs`. Die Schreibweise sollte [snake_case](https://en.wikipedia.org/wiki/Snake_case) sein.
description | string | Die Beschreibung sollte kurz die Funktionalität erläutern und die für das LLM in der Rückgabe erwartbaren Informationen auflisten.
kind        | string | Die Art des Tools. Unterstützt werden `hm-script` (HM-Skript, wird über die Netzwerkschnittstelle der CCU ausgeführt) und `shell-script` (Shell-Skript, wird direkt auf dem Betriebssystem der CCU ausgeführt; siehe Abschnitt [Shell-Skripte](#shell-skripte)).
enabled     | boolean | Hiermit können einzelne Tools aktiviert (`true`) oder deaktiviert (`false`) werden.
script      | string | Vorlage für das auszuführende HM-Skript (Art `hm-script`) bzw. Shell-Skript (Art `shell-script`). Das Skript kann Platzhalter für Parameter enthalten, die vor der Ausführung von dem LLM gesetzt werden müssen. Am besten wird ein mehrzeiliges Skript mit drei Hochkomma eingeleitet und abgeschlossen.

In der Skriptvorlage können Platzhalter für Parameter verwendet werden. Diese müssen durch doppelte geschweifte Klammern eingeschlossen werden, z.B. `{{ .iseid }}`. Jeder verwendete Parameter muss durch eine `[[tool.parameter]]` Sektion definiert werden. Die Vorlagen verwenden die Syntax der Go-Bibliothek [text/template](https://pkg.go.dev/text/template), sodass z. B. auch Bedingungen wie `{{ if .lines }}…{{ else }}…{{ end }}` möglich sind.

Folgende Optionen zur Konfiguration eines Parameters existieren in der `[[tool.parameter]]` Sektion:

Name | Datentyp | Bedeutung
---|---|---
name | string | Ein kurzer Bezeichner (ohne Leerzeichen) für den Parameter.
description | string | Aus der Beschreibung des Parameters muss genau hervorgehen, wie das LLM diesen zu füllen hat.
type | string | Der Datentyp des Parameters. Folgende Datentypen werden derzeit unterstützt: `string`, `integer`, `number`, `boolean`, `any`, `string[]`, `integer[]`, `number[]` und `boolean[]`.
optional | boolean | Gibt an, ob der Parameter optional ist (`true`) oder Pflicht ist (`false`). Standardmäßig ist ein Parameter Pflicht (Default: `false`).

## Shell-Skripte

Mit der Art `shell-script` können Werkzeuge erstellt werden, die auf das unterlagerte Betriebssystem (BusyBox) der CCU zugreifen, z. B. um Log-Dateien für eine Fehleranalyse auszulesen. Als Vorlage kann das Werkzeug `read_ccu_log` genommen werden.

Für Shell-Skripte gelten folgende Regeln:

* Shell-Skripte können nur ausgeführt werden, wenn der _CCU-AI-MCP_ als Add-on **auf der CCU** installiert ist (Konfigurationsoption `address` ist `localhost`). Andernfalls werden Werkzeuge der Art `shell-script` beim Start mit einer Warnung im Protokoll übersprungen.
* Das Skript wird mit `sh -c` im Arbeitsverzeichnis `/tmp` ausgeführt.
* Die Standard- und Fehlerausgabe (stdout, stderr) werden in der Reihenfolge ihrer Entstehung an das LLM zurückgegeben. Endet das Skript mit einem Exit-Code ungleich 0, wird der Ausgabe eine Fehlerbeschreibung mit dem Präfix `ERROR:` vorangestellt und das Ergebnis als Fehler gekennzeichnet.
* Die Ausführungszeit ist auf 60 Sekunden begrenzt, danach wird das Skript abgebrochen. Die Ausgabe ist auf 1 MiB begrenzt, darüber hinausgehende Ausgaben werden verworfen und im Ergebnis vermerkt.
* Parameter müssen mit der Vorlagenfunktion `shq` eingesetzt werden, z. B. `tail -n {{ .lines | shq }} /var/log/messages`. Die Funktion setzt den Wert in einfache Anführungszeichen und maskiert enthaltene Anführungszeichen, sodass das LLM keine zusätzlichen Shell-Befehle einschleusen kann. Ein nicht gesetzter optionaler Parameter ergibt ein leeres Wort (`''`), Listen ergeben mehrere Wörter. **Parameter dürfen niemals ohne `shq` in ein Shell-Skript eingesetzt werden.**

Beispiel:
```toml
[[tool]]
name = 'read_addon_log'
description = 'Reads the last lines of the log file of the CCU-AI-MCP add-on.'
kind = 'shell-script'
enabled = true
script = '''
LINES={{ if .lines }}{{ .lines | shq }}{{ else }}50{{ end }}
if [ ! -r /var/log/ccu-ai-mcp.log ]; then
  echo "ERROR: Log file not found."
  exit 1
fi
tail -n "$LINES" /var/log/ccu-ai-mcp.log
'''

[[tool.parameter]]
name = "lines"
description = "Maximum number of lines to return (default: 50)"
type = "integer"
optional = true
```

## Tipps

* Alle Skriptpfade sollten eine (Fehler-)Meldung an das LLM zurückgeben.
* Bei HM-Skripten wird eine leere Skriptrückgabe (z. B. durch ungültige HM-Skripte) oder eine Skriptrückgabe, die mit `ERROR:` beginnt, als Fehler an das LLM gemeldet. Bei Shell-Skripten signalisiert ein Exit-Code ungleich 0 einen Fehler.
* In der Werkzeugbeschreibung `description` sollte erwähnt werden, welche Informationen das LLM als Rückgabe erwarten kann.
* Tabellen sollten mit Markdown formatiert sein und in der ersten Zeile Spaltenüberschriften besitzen. Falls die Tabelle keine Zeilen besitzt, sollte eine Meldung ausgegeben werden, dass keine Einträge vorhanden sind. Als Vorlage kann das Werkzeug `list_programs` genommen werden.
