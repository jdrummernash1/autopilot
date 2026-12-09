# Autopilot: a control panel and control model for a long-running AI coding assistant

A small, single-file web page (the **panel**) plus a written **control model** that lets one person steer an AI
assistant working through a backlog on its own: turn auto mode on or off, pause until a time, set usage stop lines,
choose the work order, name the next item, leave notes, and fire one-tap requests. The assistant reports status
back to the same page: build, usage meters, credits, open items, agents active, what it is doing, what shipped today.

Site: https://jdrummernash1.github.io/autopilot/

## What is here

| File | What it is |
|---|---|
| `panel-template.html` | The panel page. One file, no build step, light and dark themes, 48 px tap targets. |
| `CONTROL-MODEL.md` | The settings and status documents, the rules the assistant follows, and the stop lines. |
| `examples/settings.json`, `examples/status.json` | Sample documents with every key at its default, for seeding a store or testing the panel. |
| `docs/` | The project's small GitHub Pages site. |

## How it works

1. The page reads and writes two small documents in a shared store: `control/settings` (what the person wants) and
   `control/status` (what the assistant reports).
2. The assistant re-reads `control/settings` between every work item and before every build, and obeys it.
3. The assistant writes `control/status` at each step. The page redraws live.
4. Saving a setting can also send a short note straight to the assistant so it reacts within minutes.

The template expects a host page that offers `window.claude.use('db')` (a document store with
`doc(path).set/onSnapshot`) and, optionally, `window.claude.use('comments')` for send-to-assistant. If you host it
elsewhere, replace those two calls with your own store and message channel; everything else is plain HTML, CSS and
JavaScript.

## Make it yours

- Change the title, the badge letter and the accent colour in the first lines of the file.
- Add a link to your own live status view in the "Right now" section.
- Edit the `RQ` list near the bottom of the script to offer your own one-tap requests.
- Keep settings keys stable; add new keys with a default in `DEF` so old saved documents still load.

## Keeping it maintained

This copy is refreshed one way from the parent project (the Nashboard dashboard) every few versions.
Issues and ideas are welcome.

## Support

If the panel helps you keep an assistant on track, you can [buy me a coffee](https://buymeacoffee.com/jdrummernash1).

## Licence

MIT licence. See [LICENSE](LICENSE).
