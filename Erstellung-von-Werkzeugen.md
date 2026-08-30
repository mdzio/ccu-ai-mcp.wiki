# Erstellung von Werkzeugen

Die Definition eines Tools erfolgt durch eine neue `[[tool]]` Sektion in der Werkzeugkonfigurationsdatei `tools.toml`.

Folgende Optionen zur Konfiguration eines Tools existieren in der `[[tool]]` Sektion:

Name        | Datentyp | Bedeutung
------------|---|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
name        | string | Der Name des Werkzeug sollte von der Funktionalität abgeleitet sein: z.B. `list_programs`. Die Schreibweise sollte [snake_case](https://en.wikipedia.org/wiki/Snake_case) sein.
description | string | Die Beschreibung sollte kurz die Funktionalität erläutern und die für das LLM in der Rückgabe erwartbaren Informationen auflisten.
kind        | string | Als Art des Tools wird bisher nur `hm-script` unterstützt.
enabled     | boolean | Hiermit können einzelne Tools aktiviert (`true`) oder deaktiviert (`false`) werden.
script      | string | Falls die Art des Tools `hm-script` ist, muss hier eine Vorlage für das auszuführende HM-Skript angegeben werden. Das HM-Skript kann Platzhalter für Parameter enthalten, die vor der Ausführung von dem LLM gesetzt werden müssen. Am besten wird ein mehrzeiliges Skript mit drei Hochkomma eingeleitet und abgeschlossen.

In der Skriptvorlage können Platzhalter für Parameter verwendet werden. Diese müssen durch doppelte geschweifte Klammern eingeschlossen werden, z.B. `{{ .iseid }}`. Jeder verwendete Parameter muss durch eine `[[tool.parameter]]` Sektion definiert werden. 

Folgende Optionen zur Konfiguration eines Parameters existieren in der `[[tool.parameter]]` Sektion:

Name | Datentyp | Bedeutung
---|---|---
name | string | Ein kurzer Bezeichner (ohne Leerzeichen) für den Parameter.
description | string | Aus der Beschreibung des Parameters muss genau hervorgehen, wie das LLM diesen zu füllen hat.
type | string | Der Datentyp des Parameters. Folgende Datentypen werden derzeit unterstützt: `string`, `integer`, `number`, `boolean`, `any`, `string[]`, `integer[]`, `number[]` und `boolean[]`.
optional | boolean | Gibt an, ob der Parameter optional ist (`true`) oder Pflicht ist (`false`). Standardmäßig ist ein Parameter Pflicht (Default: `false`).

## Tipps

* Alle Skriptpfade sollten eine (Fehler-)Meldung an das LLM zurückgeben.
* Eine leere Skriptrückgabe (z. B. durch ungültige HM-Skripte) oder eine Skriptrückgabe, die mit `ERROR:` beginnt, wird als Fehler an das LLM gemeldet.
* In der Werkzeugbeschreibung `description` sollte erwähnt werden, welche Informationen das LLM als Rückgabe erwarten kann.
* Tabellen sollten mit Markdown formatiert sein und in der ersten Zeile Spaltenüberschriften besitzen. Falls die Tabelle keine Zeilen besitzt, sollte eine Meldung ausgegeben werden, dass keine Einträge vorhanden sind. Als Vorlage kann das Werkzeug `list_programs` genommen werden.
