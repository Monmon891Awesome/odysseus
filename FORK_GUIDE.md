# Odysseus Fork Guide — How This Codebase Works & What To Do With This Fork

**Date**: July 2026
**What this is**: Orientation notes for *this fork* (`Monmon891Awesome/odysseus`) of the upstream `pewdiepie-archdaemon/odysseus` project — how the codebase is organized, how your fork relates to upstream, and a realistic roadmap for a beginner working with a ~100k-line project.

---

## Part 1 — What Odysseus is, in one paragraph

A **self-hosted AI workspace**: one FastAPI (Python) server that serves a vanilla-JS web app (`static/`) and exposes chat, agents, deep research, documents, email, notes/tasks/calendar, an image gallery, and a "Cookbook" that recommends/downloads/serves local models for your hardware. You run it with Docker (`docker compose up -d --build`, then `http://localhost:7000`) or natively (`python -m uvicorn app:app --host 127.0.0.1 --port 7000`).

## Part 2 — Map of the codebase

This is a big project (~108,000 lines of Python plus a large JS frontend). **Nobody reads it top to bottom** — you navigate it by its layers:

```
app.py            ← "slim orchestrator": boots FastAPI, wires everything (1,276 lines)
core/             ← foundations: auth, database, sessions, middleware, models
routes/           ← ~60 files, one per feature area (chat_routes.py, email_routes.py,
                    cookbook_routes.py, research/, gallery/ …). HTTP in, JSON out.
src/              ← the brains behind the routes: agent_loop, rag_manager, embeddings,
                    mcp_manager, prompt_security, url_safety, config …
services/         ← long-running / heavier subsystems: search, stt, tts, shell,
                    research, memory, hwfit (hardware detection) …
mcp_servers/      ← built-in MCP servers (email, memory, RAG, image gen)
static/           ← the entire frontend: index.html + app.js + style.css (vanilla JS PWA)
tests/            ← massive pytest suite; has its own TESTING_STANDARD.md
docs/setup.md     ← install, GPU, HTTPS, security notes
```

**The navigation recipe** (works for any feature): pick the feature → find its `routes/<feature>_routes.py` → follow imports into `src/` or `services/` → read the matching `tests/test_<feature>_*.py`. The tests are the best documentation in the repo: each one shows exactly how a piece is *supposed* to behave.

Useful commands (from `CONTRIBUTING.md`):

```bash
python -m pytest                                   # run the test suite
python -m py_compile app.py routes/*.py src/*.py   # quick syntax sanity check
python -m uvicorn app:app --host 127.0.0.1 --port 7000
```

## Part 3 — State of this fork

- `main` here = a merge of upstream's `dev` branch + **your local commits**:
  - `168f593` — *Fix Cookbook download runner for Python 3.11* (`routes/cookbook_routes.py`, +11/−2)
  - `038bdd8` — *Stabilize local dev merge* (test fixes + small route/CSS touches)
- Upstream moves **fast** (PR numbers in the 5,000s). Every week you don't sync, the merge gets harder.

### Fork hygiene rules (the roadmap's foundation)

1. **Keep your local changes small and listed.** Right now that list is the two commits above. When you patch something locally, add one line to this file saying what and why — future-you (and future AI sessions) will thank you.
2. **Sync with upstream regularly** (e.g., monthly): fetch upstream `dev`, merge, run `python -m pytest`, fix fallout while it's small.
3. **Never edit files you don't have to.** The less your fork diverges, the cheaper every sync.

## Part 4 — Roadmap for this fork

### High value, beginner-sized

- **F1. Upstream your Python 3.11 Cookbook fix.** `168f593` is small, self-contained, and fixes a real compatibility problem — exactly the kind of first PR upstream's own `ROADMAP.md` asks for ("Cookbook reliability on other computers"). Contributing it also means one less patch to carry when syncing. This would be a genuinely great first open-source contribution.
- **F2. Establish the sync ritual.** Add upstream as a remote, do one practice sync, note the steps here. Doing it once while calm beats doing it first during a crisis.
- **F3. Do a fresh-install smoke test and write down what broke.** Upstream's roadmap literally begs for this ("Fresh install smoke tests… I don't know what I'm doing, help"). Your notes double as your own troubleshooting guide.

### Learning path (escaping tutorial hell on a big codebase)

- **F4. Adopt one feature slice.** Pick the feature you actually use most (Cookbook? Chat? Email?) and read only its slice: route file → `src/` module → tests. You'll understand 5% of the codebase deeply, which beats understanding 100% of it vaguely.
- **F5. Read `tests/TESTING_STANDARD.md` and run one test file.** e.g. `python -m pytest tests/test_cookbook_diagnosis.py -v`. Watching tests pass/fail on code you can edit is the fastest feedback loop this repo offers.
- **F6. Trace one request end-to-end.** Open DevTools, send a chat message, find the network call, find that path in `routes/chat_routes.py`, follow it to `src/agent_loop.py`. One trace teaches more architecture than any diagram.

### Operational (since you self-host this)

- **F7. Keep auth on, keep ports private.** This app has shell access, email credentials, and API keys. Read `THREAT_MODEL.md` and `docs/setup.md#security-notes` once, seriously. Don't expose port 7000 (or model-server ports) beyond localhost/Tailscale.
- **F8. Back up `data/`.** Upstream's roadmap flags backup/restore as under-documented; until then, a simple copy of the data directory before every sync is cheap insurance.

### Explicitly not recommended

- Big refactors or new features in the fork. Upstream churns too fast — anything large you build here will collide with their changes. Build features as upstream PRs (so they merge and you don't carry them), or as separate projects that talk to Odysseus via its API/MCP instead.

---

## Local patch log

| Commit | What | Why | Status |
|---|---|---|---|
| `168f593` | Cookbook download runner Python 3.11 fix | Compatibility on this machine | Candidate to upstream (F1) |
| `038bdd8` | Local dev merge stabilization | Test/merge fallout cleanup | Keep local |
