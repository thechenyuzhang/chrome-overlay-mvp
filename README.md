# Chrome Overlay • Pause and reclaim control

An experimental Chrome extension puts agent activity on top of a page. A user can pause a run, inspect its progress and decide whether to resume or stop it.

## How it works

[The content script](contents/frosted.tsx) draws the overlay. [The background worker](background.ts) coordinates extension events, and the [FastAPI service](backend/app/main.py) exposes run controls and an event stream. See the [backend guide](backend/README.md) for its local setup.

With pnpm installed, run `pnpm install --frozen-lockfile` and `pnpm dev`. Load the unpacked Chrome development build in a disposable browser profile. Use a local sample page and keep real browsing data out of model requests.

## Offline check

```sh
python3 -m py_compile backend/app/main.py
```

## Results and limits

The backend and six extension source files passed local syntax checks. To check behavior, follow one run ID through start, pause, resume and stop. A stopped run should stop emitting progress. Browser integration and model requests remain unverified.
