# llm-gui-react

> **FROZEN — reference only.** Active development has moved to **llobotomy**
> (`github.com/skothr/llobotomy`), the native C++/Dear ImGui rework. This
> repository is preserved for reference and history; it is not maintained.

A browser-based GUI for live inspection and intervention on local LLMs: a
FastAPI backend wrapping the [`llm-surgeon`](../llm-surgeon) toolkit, and a
Vite + React + TypeScript frontend (Zustand state, IndexedDB persistence,
WebSocket streaming). Panels include a sessions list, layer / logit-lens
views, an intervention editor, probe and activation-patching views, and a
capture browser — the feature inventory the llobotomy C++ rework redraws with
custom DrawList components.

## Layout

```
backend/                 FastAPI app — routes, sessions, WebSocket streaming; imports llm_surgeon
frontend/                Vite + React + TS; Zustand + IndexedDB; Playwright e2e in tests/e2e
docs/design-history/     the GUI's phased design specs + plans
run.sh                   boots backend (:8000) + vite (:5173) together, with a readiness probe
```

## Running (for reference)

The backend depends on the `llm-surgeon` library; install it editable from a
sibling checkout first, then the backend's own deps:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ../llm-surgeon       # provides llm_surgeon (+ torch, transformers, ...)
pip install -r requirements.txt     # fastapi, uvicorn, pydantic, numpy
```

Then boot both halves together:

```bash
./run.sh                # backend on :8000 + vite dev server on :5173
```

Or run them separately:

```bash
uvicorn backend.app:app --host 127.0.0.1 --port 8000 --reload   # backend
cd frontend && npm install && npm run dev                       # frontend (:5173)
```

Frontend checks (from `frontend/`): `npm run build` (`tsc -b && vite build`),
`npm run e2e` (Playwright smoke suite), `npm run test` (vitest).

## License

GPL-3.0-only. (c) Michael Lannum. See `LICENSE`.
