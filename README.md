# Chrome Overlay · Giving a browser agent a pause button

A browser assistant starts working on a page. Halfway through, the user notices that the instructions were ambiguous. How can they interrupt the run, inspect what happened and decide whether to continue without losing the page?

This experimental Chrome extension explores that moment. A content script puts controls over the current tab. A small FastAPI service models the lifecycle of a task and streams progress back to the interface.

I built the overlay to investigate whether a consistent control surface could work across sites with very different layouts. Asking a user to switch tabs to intervene defeats part of the purpose. Keeping the controls on the page raises a harder question about timing. A button can change visually before an ongoing operation has stopped.

## Follow a single run

Imagine a local form containing fictional details. The user wants to inspect the next step before the assistant continues. The API below provides a way to trace the same run across those decisions.

| User action | Backend route | Observable outcome |
|---|---|---|
| Start a task | `POST /api/agent/start` | A nonempty task yields a new `runId` |
| Watch progress | `GET /api/agent/stream` | The event stream carries updates for that ID |
| Pause | `POST /api/agent/pause` | The worker waits at its next pause check |
| Resume | `POST /api/agent/resume` | The worker can advance again |
| Stop | `POST /api/agent/stop` | The service cancels the active worker |

The distinction between **pause** and **stop** matters. A pause is cooperative. A step already under way can finish before the worker observes it. Stopping a worker cannot undo an action already completed on an external page.

## What the prototype implements

- [Overlay](contents/frosted.tsx) renders the in-page interface, where a user can see activity in context.
- [Background worker](background.ts) handles extension events separately from the page.
- [Backend](backend/app/main.py) stores runs in memory and uses queues for progress. Restarting the process loses those runs.
- The demonstration worker emits a fixed sequence of progress messages. The page-analysis and summarization routes are separate and may send page content to an external model.

A completed demonstration run tells you that the progress loop ended. Verifying that a browser task actually succeeded requires observing the target page.

## Local walkthrough

Follow the [backend setup](backend/README.md) in an isolated Python environment. The service listens on `127.0.0.1:7788` in the documented development command. Check that the [side panel](sidepanel.tsx) points to that same address. For the extension, use pnpm in the repository root.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Load the unpacked development build into a disposable Chrome profile. Use a synthetic local page. Avoid inviting the extension to analyze personal tabs, screenshots or authenticated content.

## How to evaluate control

Start two runs with distinguishable tasks. Pause one while the other continues. Check whether each event stays attached to its own ID. Stop the paused run, then verify that it never announces successful completion. Repeat with an unknown ID and inspect the error state.

The local review checked syntax for the backend and six extension source files. A quick Python check is `python3 -m py_compile backend/app/main.py`. End-to-end browser behavior, long-running cancellations and model output still need separate testing. The most informative next measurement would be the delay from clicking pause to the last new progress event.

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
