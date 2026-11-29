[English](../README.md) | **Deutsch**

<div align="center">

# 📡 codeatorium-status

**Eine kleine öffentliche Datei, die meinen Apps sagt, welche Versionen der gemeinsamen Pakete aktuell sind.**

![Status](https://img.shields.io/badge/Status-aktiv-A3E635)
![Plan](https://img.shields.io/badge/Plan-kostenlos-2563eb)
![Laufzeit](https://img.shields.io/badge/GitHub-Pages-6B7280)

</div>

---

> Dieses Projekt ist rein privat und vorrangig für mich selbst gemacht. Ich teile es gern und freue mich über Feedback. Es ist ein Hobby ohne aktive App-Pflege, bitte habt deshalb Geduld bei Issues und Anfragen.

## Was es ist

Die Datei [`public/status.json`](../public/status.json) wird hier veröffentlicht:

```
https://gerrys-codeatorium.github.io/codeatorium-status/status.json
```

Apps mit meinem Design-Template lesen sie, wenn die Entwickler-Infos geöffnet werden, und zeigen neben jeder Version an, ob sie aktuell ist, ob ein Update verfügbar ist oder ob eine neuere Version im Test ist.
Sie enthält keine App-Namen und keine persönlichen Daten.

## Aufbau

| Schlüssel | Bedeutung |
|---|---|
| `schema` | Art der Datei, immer `codeatorium-status` |
| `schemaVersion` | Aufbau der Datei, derzeit `1` |
| `packages.<name>.latest` | neueste veröffentlichte Version |
| `packages.<name>.testing` | Version im Test (Pre-release) oder `null` |

## Aktualisieren

Nach einem Release eines Pakets dessen Eintrag in `public/status.json` ändern und pushen.
Der Workflow veröffentlicht die Datei; Änderungen an `*.md` und `docs/` lösen ihn nicht aus.

## Datenschutz

Liest eine App die Datei, erhält GitHub wie bei jedem Webaufruf die IP-Adresse der Nutzer.
Öffentliche Apps weisen in ihrer Datenschutzerklärung darauf hin.
