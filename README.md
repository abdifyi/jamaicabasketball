# Jamaica Basketball OS

A small operations hub for a Jamaica Basketball program concept. The landing page links to three self-contained tools (modules); each module has a "← Jamaica Basketball OS" bar to return to the hub.

> Concept / demo. All players, clubs, parishes, partners, and scores are **fictional** and for illustration only.

## Modules

- **Fundraising** (`fundraising.html`) — partner & sponsor console: donor pipeline, grants, pledge tiers, and outreach.
- **Scouting** (`scouting.html`) — diaspora eligibility finder: triages prospects by likelihood of Jamaican citizenship and flags the FIBA age‑16 window.
- **Player Development** (`player-development.html`) — combine measurables, game tracking, and projected pathways for the high‑performance pipeline.

## Preview locally

Because the pages link to each other, open them through a local server rather than double‑clicking the file:

```bash
# from the repo folder
python3 -m http.server 8000
# then visit http://localhost:8000
```

(Plain `index.html` double‑click works too in most browsers, but a server is the reliable way.)

## Deploy to GitHub Pages

1. Push these files to a repository (they sit at the repo root).
2. In the repo: **Settings → Pages**.
3. Under **Build and deployment**, set **Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save. Your site publishes at `https://<your-username>.github.io/<your-repo>/`.

The included empty `.nojekyll` file tells Pages to serve the files as‑is.

## Note on the Scouting AI feature

The Scouting tool's "Run assessment" uses a hosted AI endpoint that is only available inside the Claude artifact runtime. On a plain static host (including GitHub Pages) that one button won't return a live score — the prospect board, the FIBA / citizenship‑by‑descent logic, and the methodology are all fully static and work everywhere. To run the live scoring off‑platform you'd point it at your own model endpoint (e.g. a small serverless proxy that holds the API key).

## Files

```
index.html               # hub / launcher
fundraising.html         # Fundraising module
scouting.html            # Scouting module
player-development.html  # Player Development module
README.md
.nojekyll
```

## Built with

Vanilla HTML, CSS, and JavaScript. The Fundraising console is a prebuilt React bundle (no build step or dependencies required to host — it's already compiled into the file). No external runtime dependencies; everything is self‑contained per page.
