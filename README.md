<p align="center">
  <img src="apps/workflow/thumb.png" width="420" alt="Relay logo">
</p>

<h1 align="center">Relay</h1>
<p align="center"><b>Small, calm apps built for Claude Artifacts.</b></p>

---

Relay is an ecosystem of single-purpose apps for phone and desktop. Every app is **one HTML file** that runs as a [Claude Artifact](https://claude.ai): storage, sharing and team spaces come from the artifact platform, and your data stays in your own Claude account.

## Apps

| | App | What it does |
|---|---|---|
| <img src="apps/workflow/thumb.png" width="120"> | **[Relay Workflow](apps/workflow)** | Notes by category, to-dos with due dates, pre-prompts to copy, private and team spaces |
| <img src="apps/sketch/thumb.png" width="120"> | **[Relay Sketch](apps/sketch)** | Rough sketches with pen, shapes, arrows, text and fill, draw on photos, save sketches for Claude |

## Install

**Easiest:** open the [Relay Launcher](https://alexanderkoprowskiclaude-eng.github.io/relay/), tap **Install** on an app, paste the copied prompt into a new Claude chat. Done.

**By hand:** send this prompt to Claude and replace `sketch` with the app's folder name:

```text
Install the Relay app from https://github.com/alexanderkoprowskiclaude-eng/relay/tree/main/apps/sketch as a new artifact:
Publish index.html and thumb.png from that folder; the title and icon are in relay.json.
Then declare exactly the capabilities from the "capabilities" field in relay.json. Do not change the code.
```

Claude needs web access for this. Without it: download `index.html`, attach it in the chat and say "Publish this as an artifact".

> You need a Claude account. The apps only run as Claude Artifacts: if you open `index.html` directly in a browser, storage and team features are missing.

## Repository layout

```
index.html                Launcher (GitHub Pages)
apps.json                 App list for the launcher
apps/<app>/index.html     The app itself
apps/<app>/thumb.png      Preview image (1200×630)
apps/<app>/relay.json     Name, description and capabilities (database rules etc.)
skills/relay-style/       Claude skill with the Relay look
```

## Build your own Relay app

1. Load the [`skills/relay-style`](skills/relay-style/SKILL.md) skill in Claude (Claude Code: copy it to `~/.claude/skills/`).
2. Ask Claude: "Build me an app in the Relay style that …".
3. Add a folder `apps/<name>/` with `index.html`, `thumb.png` and `relay.json`, and add the name to `apps.json`. The launcher picks it up automatically.

Pull requests with new apps are welcome.

## Notice

Relay is a community project and is not affiliated with Anthropic. "Claude" is a trademark of Anthropic.

## License

[MIT](LICENSE)
