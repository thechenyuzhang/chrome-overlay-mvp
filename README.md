# Chrome Overlay · When has an agent really paused?

A user catches an ambiguous instruction in the middle of a task and clicks **Pause**. The interface acknowledges the click. Could the next step still happen?

I built a Chrome overlay so a user can intervene while looking at the page the assistant is working on. Keeping the control beside the task solves one problem and exposes another. The extension and the worker can disagree, briefly, about whether work has stopped.

![The click can precede the worker checkpoint. An operation in progress may finish first.](docs/project-overview.png)

## A timing edge case worth trying

The [FastAPI demonstration worker](backend/app/main.py) emits five scripted progress messages. Each step checks the pause flag, logs progress and sleeps for 0.8 seconds. A paused worker polls every 0.2 seconds. These are configured delays. Measuring browser latency requires a timestamped run.

| When the user pauses | What the code does next |
|---|---|
| During an early step | Acknowledges the request and waits before the next step |
| During the final sleep | Can still announce completion because the final check only excludes a stopped run |
| After a page action has taken effect | Cannot roll back that action by stopping the worker |

I would show a pending pause until the worker confirms it is waiting. The key measurement is the interval between clicking pause and the last new action, with a separate record of anything that happens after acknowledgement.

## Follow a single run

Imagine a local form containing fictional details. The user wants to inspect the next step before the assistant continues. The API below provides a way to trace the same run across those decisions.

| User action | Backend route | Observable outcome |
|---|---|---|
| Start a task | `POST /api/agent/start` | A nonempty task yields a new `runId` |
| Watch progress | `GET /api/agent/stream` | The event stream carries updates for that ID |
| Pause | `POST /api/agent/pause` | The worker waits at its next pause check |
| Resume | `POST /api/agent/resume` | The worker can advance again |
| Stop | `POST /api/agent/stop` | The service cancels the active worker |

## What the prototype implements

- [Overlay](contents/frosted.tsx) renders the in-page interface, where a user can see activity in context.
- [Background worker](background.ts) handles extension events separately from the page.
- [Backend](backend/app/main.py) stores runs in memory and uses queues for progress. Restarting the process loses those runs.
- The demonstration worker emits a fixed sequence of progress messages. The page-analysis and summarization routes are separate and may send page content to an external model.

A completed demonstration run tells you that the progress loop ended. Verifying that a browser task actually succeeded requires observing the target page.

<details>
<summary>Load the extension and test two independent runs</summary>

Follow the [backend setup](backend/README.md) in an isolated Python environment. The service listens on `127.0.0.1:7788` in the documented development command. Check that the [side panel](sidepanel.tsx) points to that same address. For the extension, use pnpm in the repository root.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Load the unpacked development build into a disposable Chrome profile. Use a synthetic local page. Avoid inviting the extension to analyze personal tabs, screenshots or authenticated content.

Start two runs with distinguishable tasks. Pause one while the other continues. Check whether each event stays attached to its own ID. Stop the paused run, then verify that it never announces successful completion. Repeat with an unknown ID and inspect the error state.

Use `python3 -m py_compile backend/app/main.py` for a syntax check. The two-run scenario is a proposed integration test. Browser behavior and model output remain unverified.

</details>

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
