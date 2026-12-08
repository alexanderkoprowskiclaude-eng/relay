<p align="center">
  <img src="apps/workflow/thumb.png" width="420" alt="Relay-Logo">
</p>

<h1 align="center">Relay</h1>
<p align="center"><b>Kleine, ruhige Apps, gebaut für Claude Artifacts.</b><br>
<i>Small, calm apps built for Claude Artifacts.</i></p>

---

Relay ist ein Ökosystem aus Einzel-Apps fürs Handy und den PC. Jede App ist **eine einzige HTML-Datei** und läuft als [Claude Artifact](https://claude.ai): Speichern, Teilen und Team-Bereiche kommen von der Artifact-Plattform, deine Daten bleiben in deinem eigenen Claude-Konto.

> **English:** Relay is a set of single-file apps that run as Claude Artifacts. Install any app by pasting its install prompt into Claude. The apps' UI is German for now.

## Apps

| | App | Was sie kann |
|---|---|---|
| <img src="apps/workflow/thumb.png" width="120"> | **[Relay Workflow](apps/workflow)** | Notizen nach Kategorie, To-dos mit Fälligkeit, Pre-Prompts zum Kopieren, privat und im Team |
| <img src="apps/sketch/thumb.png" width="120"> | **[Relay Sketch](apps/sketch)** | Grob zeichnen mit Stift, Formen, Pfeilen, Text und Füllen, Fotos bemalen, Skizzen für Claude speichern |

## Installieren

**Am einfachsten:** über den [Relay Launcher](https://alexanderkoprowskiclaude-eng.github.io/relay/) bei einer App auf „Installieren“ tippen, den kopierten Prompt in einen neuen Claude-Chat einfügen, fertig.

**Von Hand:** diesen Prompt in Claude senden und `sketch` durch den Ordnernamen der App ersetzen:

```text
Installiere die Relay-App aus https://github.com/alexanderkoprowskiclaude-eng/relay/tree/main/apps/sketch als neues Artifact:
Veröffentliche index.html und thumb.png aus diesem Ordner, Titel und Icon stehen in relay.json.
Deklariere danach genau die Fähigkeiten aus dem Feld „capabilities“ in relay.json. Ändere den Code nicht.
```

Claude braucht dafür Zugriff auf das Web. Ohne den: `index.html` herunterladen, im Chat anhängen und sagen „Veröffentliche das als Artifact“.

> Die Apps laufen nur als Claude Artifact. Öffnest du `index.html` direkt im Browser, fehlen Speicher und Team-Funktionen.

## Aufbau

```
index.html                Launcher (GitHub Pages)
apps.json                 Liste der Apps für den Launcher
apps/<app>/index.html     die App selbst
apps/<app>/thumb.png      Vorschaubild
apps/<app>/relay.json     Name, Beschreibung und Fähigkeiten (Datenbank-Regeln usw.)
skills/relay-style/       Claude-Skill mit dem Relay-Look
```

## Eigene Relay-App bauen

1. Den Skill [`skills/relay-style`](skills/relay-style/SKILL.md) in Claude laden (Claude Code: nach `~/.claude/skills/` kopieren).
2. Claude bitten: „Bau mir eine App im Relay-Stil, die …“.
3. Einen Ordner `apps/<name>/` mit `index.html`, `thumb.png` (1200×630) und `relay.json` anlegen und den Namen in `apps.json` eintragen. Der Launcher zeigt die App dann automatisch.

Pull Requests mit neuen Apps sind willkommen.

## Hinweis

Relay ist ein Community-Projekt und steht in keiner Verbindung zu Anthropic. „Claude“ ist eine Marke von Anthropic.

## Lizenz

[MIT](LICENSE)
