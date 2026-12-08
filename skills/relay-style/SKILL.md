---
name: relay-style
description: Look und Bediengefühl der Relay-Apps (Relay Workflow, Relay Sketch) für neue Seiten, Artifacts und Tools. Nutzen, wenn eine App "im Relay-Stil", "wie Relay Workflow/Sketch" oder passend zu den anderen Relay-Apps gebaut oder umgestaltet werden soll.
---

# Relay-Stil

Ruhige Einspalter-Apps fürs Handy, die am PC breiter werden. Hell auf warmem Papier oder dunkel auf warmem Graubraun (siehe „Helle Variante“), die bestehenden Relay-Apps sind die dunkle Fassung mit Off-White auf fast Schwarz, ein Terrakotta-Akzent, Serifen-Überschriften, weiche Bewegung. Deutsch, Du-Form.

## Farben und Schrift

```css
:root{color-scheme:dark;
 --bg:#151515;--card:#202020;--fg:#ece8de;--mut:#a8a296;--line:#363532;
 --acc:#C5623F;--paper:#faf9f5;--ok:#7fc08f;--soon:#e8a94d;--warn:#f08a80;
 --head:"Source Serif 4",Georgia,serif;--body:"Source Sans 3",system-ui,sans-serif}
```
```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Source+Serif+4:opsz,wght@8..60,400;8..60,500&family=Source+Sans+3:wght@400;600&display=swap">
```
- Fließtext: `17px/1.45 var(--body)`. h1: `400 36px/1.15 var(--head)`. h2: `500 20px var(--head)`. Große Eingabefelder (Haupttext): Serifenschrift, 19–20px.
- Akzent nur für Primäraktion, aktiven Zustand, Fokus. Nebentexte in `--mut`. Zahlen mit `font-variant-numeric:tabular-nums`.
- Löschen-Knopf im Dialog: `#c0392b` mit weißer Schrift. Weicher Löschknopf in Listen: Hintergrund `#e5655518`, Rand `#e5655566`, Text `#ee7a6b`.
- Zeichenflächen/Vorschauen auf Papier `--paper`, nicht auf Dunkel.

### Helle Variante (Standard für neue Apps, dunkel nur auf Wunsch)

Warmes Papier statt Weiß, fast schwarze Tinte, Terrakotta bleibt der Akzent. Beide Varianten über `prefers-color-scheme` anbieten:

```css
:root{color-scheme:light dark;
 --bg:#f5f4ed;--card:#faf9f5;--fg:#141413;--mut:#6b6862;--line:#e3e0d5;
 --acc:#c5623f;--acc-hover:#b5542f;--paper:#faf9f5;--ok:#5f8f55;--soon:#b9802d;--warn:#c0392b}
@media(prefers-color-scheme:dark){:root{
 --bg:#262624;--card:#30302e;--fg:#ece8de;--mut:#a8a296;--line:#3e3d39;
 --acc:#d97757;--acc-hover:#e08a6d;--ok:#7fc08f;--soon:#e8a94d;--warn:#f08a80}}
```
- **Umschalt-Knopf:** runder 40px-Knopf rechts im h1 (`h1{display:flex}`, `#theme{margin-left:auto}`), Icon halb gefüllter Kreis. Setzt `data-theme="light|dark"` auf `<html>` und speichert in `localStorage('relay-theme')`; ohne Wahl gilt das System. CSS dafür: Dunkel-Variablen in `@media(prefers-color-scheme:dark){:root:not([data-theme=light]){…}}` **und** in `:root[data-theme=dark]{…}`, dazu `:root[data-theme=light]{color-scheme:light}`.
- Dunkel ist hier warmes Graubraun (`#262624`), nicht fast Schwarz. Der Akzent wird im Dunkeln etwas heller (`#d97757`).
- Hell: Karten heben sich kaum ab, nur über `--line` und einen sehr leichten Schatten `0 1px 2px #1414130d, 0 4px 16px #1414130a`. Keine harten Schatten wie `#0009`. Die gelten nur für die schwebende Leiste im Dunklen.
- Primärknopf hell: Akzent mit weißer Schrift. Sekundärknöpfe: transparent mit `--line`-Rand und `--fg`-Text, beim Hover `background:#1414130a`.

## Claude-nahe Details

- **Viel Luft:** großzügige Abstände (Abschnitte 28–40px, Karten-Padding 14–18px), lieber weniger Elemente pro Bildschirm.
- **Serifen für Inhalt:** Überschriften und große Eingabefelder in `--head`. Bedienelemente (Knöpfe, Labels, Tabs) immer in `--body`.
- **Eingabefeld als Mittelpunkt:** die Haupteingabe ist eine große, abgerundete Karte (18–24px Radius) mit Serifentext, Platzhalter in `--mut` und dem Primärknopf unten rechts in ihr.
- **Runde Ecken in drei Stufen:** 10px (Knöpfe, Felder), 14px (Listen, Menüs), 18–24px (Karten, Dialoge, Leisten).
- **Ruhig statt bunt:** außer Akzent und Statusfarben (ok/soon/warn) keine weiteren Farben. Keine Verläufe, keine Glas- oder Neon-Effekte.
- **Kleine Labels:** Abschnittsüberschriften über Listen auch als `13px var(--body)`, `--mut`, normale Schreibung (nicht GROSS).
- **Kein fremdes Branding:** keinen Namen, kein Logo und keinen Wortlaut von Claude oder Anthropic verwenden. Eigenes Logo und eigenen App-Namen benutzen (wie Relay), nur Farben und Stimmung übernehmen.

## Layout

- `main{max-width:620px;margin:auto;padding:24–32px 16px}` plus unten Platz (≈112px) für die schwebende Leiste.
- Titel oben (h1, darunter eine Zeile in `--mut`), dann Eingabekarte, dann Listen.
- Ab `min-width:900px`: breiter (bis 1280px), Grid mit Inhalt links und 320px Seitenspalte rechts; die Werkzeugleiste wird senkrecht und sitzt links mittig.

## Bausteine

- **Karte:** `background:var(--card);border:1px solid var(--line);border-radius:18px;padding:12px`. Listengruppen 14px Radius, Zeilen mit `border-top:1px solid var(--line)` getrennt.
- **Knopf:** `min-height:40px;border-radius:10px;border:1px solid var(--line);background:var(--card)`. Primär: Akzent-Hintergrund, weiß, 600. Gedrückt: `aria-pressed="true"` → Akzentrand + Akzentschrift.
- **Untere Leiste (Tabs/Werkzeuge):** `position:fixed;left:12px;right:12px;bottom:12px;max-width:596px;margin:auto;border-radius:18px;padding:4px;box-shadow:0 8px 28px #0009`. Icon (22px) über Label (11–13px). Der aktive Zustand ist **eine** Akzentfläche (`::before`), die per `transform:translateX(i*100%)` gleitet, `.28s cubic-bezier(.3,.7,.2,1)`.
- **Popover über der Leiste:** gleiche Kartenoptik, `box-shadow:0 8px 28px #0009`, Einblenden von unten (`translateY(14px)` → 0, .2s).
- **Dialog:** `<dialog>` mit `showModal()`, `width:min(92vw,440px)`, 18px Radius, `::backdrop{background:#000a}`, Knöpfe als gleich breite Reihe (Abbrechen links, Aktion rechts).
- **Toast mit Rückgängig:** unten über der Leiste, `#2c2c2a`, 14px Radius, 3,5 s sichtbar. Löschen geht sofort, Rückgängig stellt wieder her; lieber das als „Sicher?“-Abfragen.
- **Eigene Picker statt nativer:** Datum/Uhrzeit als Kalender mit Scroll-Rädern, Auswahllisten als Menü in Kartenoptik. Das native Feld bleibt versteckt als Wertspeicher.
- **Icons:** Inline-SVG, `viewBox="0 0 24 24"`, `fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"`, `aria-hidden="true"`. Ein Pfad pro Icon, keine Icon-Bibliothek.
- **App-Logo:** cremiges Quadrat `#F5F4ED` mit 56/256 (≈22 %) Radius, darauf Terrakotta-Striche `#C5623F` mit runden Enden. Für die Desktop-App per Canvas zeichnen und `desktop.app.dock.setIcon()` setzen.

## Bewegung

- Easing: `cubic-bezier(.3,.7,.2,1)` für Ein-/Umblenden, `cubic-bezier(.22,.61,.36,1)` für Umordnen. Dauer 200–460 ms, nie Überschwingen.
- Knöpfe: `button:active{transform:scale(.97)}`. Neue Elemente kommen mit `opacity 0 + 6–14px Versatz` rein.
- Listen umsortieren mit FLIP (alte Position messen, per `animate()` hingleiten). Zahlen, die sich ändern, rollen senkrecht.
- Handy-Gesten: nach links wischen zeigt Bearbeiten/Löschen, lange drücken (≈600 ms) fragt nach Löschen bzw. hebt Objekte an (Schatten, `scale(1.08–1.12)`, `navigator.vibrate(30)`).
- Immer `@media(prefers-reduced-motion:reduce){*,*::before,*::after{transition:none!important;animation:none!important}}` und in JS `matchMedia('(prefers-reduced-motion:reduce)')` prüfen.
- Unveränderte Daten nicht neu zeichnen, sonst bricht laufende Bewegung ab.

## Feinschliff

- `*{-webkit-tap-highlight-color:transparent}`, Knöpfe/Leisten `user-select:none`, `:focus-visible{outline:2px solid var(--acc);outline-offset:2px}`, `[hidden]{display:none!important}`.
- Jeder Icon-Knopf hat `aria-label`; Tabs `role="tab"` + `aria-selected`; Statuszeile `role="status"`.
- Texte: kurz, Deutsch, Du-Form, freundlich („Noch keine Notizen.“, „Gespeichert.“, „Speichern fehlgeschlagen. Bitte noch einmal versuchen.“). Leere Zustände und Fehler immer in `--mut` als eigene Zeile, nie als `alert()`.
- Daten über `claude.use('db')` mit `onSnapshot`; Fehler beim Speichern zeigen, nie still schlucken.
