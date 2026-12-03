# Modal — execution-model constraints

Consequences of Modal's execution model: **Temporal spawns a Modal Function call when a Task needs a Worker, and the Worker runs for the life of that one call.** It is invocation-based like AWS Lambda, not pool-based like Cloud Run. For concepts shared across compute providers, see [Serverless Workers — Concepts](../concepts.md).

## Worker lifetime is one Function call

The Worker runs inside a deployed [Modal Function](https://modal.com/docs/guide/functions). The Temporal Python integration `temporalio-modal-function-worker` creates a fresh Temporal client and Worker for each call, polls until its execution budget runs out, shuts the Worker down, and returns. → `sdk-python.md`.

The WCI starts Workers; it never stops one. For the shared WCI lifecycle, inputs, and inspection commands, see [Worker Controller Instance (WCI)](../wci.md). For Modal-specific failure interpretation, see `diagnostics.md`.

- **One Function call is one Worker.** Do not enable concurrent inputs on the Worker Function: each input owns its own client and Worker lifecycle.
- **Containers may be reused.** Modal can run later calls in a warm container. The integration builds new SDK objects for every call, so nothing carries over between calls.
- **Python only.** `temporalio-modal-function-worker` is the only Temporal integration for Modal. Do not adapt another SDK's Lambda or Cloud Run guide to Modal.

## How a Worker is started

1. A Task arrives and no Worker is free to take it (a sync match failure), or the backlog grows at the WCI's periodic metrics check.
2. The WCI looks up the configured App, Function, and environment in the connected Modal workspace and spawns a call. It does not wait for the call to finish.
3. The Worker connects to Temporal, polls the Task Queue, and processes Tasks until its budget runs out.

Modal uses the `no-sync` scaler. Its settings — backlog threshold, cooloff between Worker starts, how often a new Worker starts while a backlog persists, and how often metrics are checked — are optional flags on the compute configuration; each one left unset keeps the server default. Read `temporal worker deployment version compute-config modal-function create --help` for the installed CLI's flags and defaults before setting any.

## Timing and Activity limits

**Every Activity attempt must finish inside the Function's timeout.** The timeout set on `@app.function(timeout=...)` is the hard deadline for the whole Worker lifecycle. [Modal Functions default to five minutes](https://modal.com/docs/guide/timeouts); check Modal's documented maximum before raising it.

The integration splits that timeout like this:

- **Safety headroom.** It reserves 15 seconds at the end that the Worker never uses.
- **Execution budget.** The rest, by default, covers configuration, connection, polling, shutdown, and shutdown hooks. The `configure` callback can shorten it but cannot extend it into the headroom.
- **Shutdown reserve.** Polling stops `shutdown_deadline_buffer` before the budget ends. It defaults to `graceful_shutdown_timeout` (5 seconds) plus 2 seconds for shutdown hooks, so raising `graceful_shutdown_timeout` moves the stop-polling point earlier on its own.

**Pass the same timeout to `run_worker(..., modal_function_timeout=...)` as to `@app.function(timeout=...)`.** Modal does not tell running code how much time remains, so the integration computes its deadlines from the value you pass. A mismatch makes the Worker stop too early, or keep polling after Modal is about to kill it.

### Tuning for long-running Activities

Set these together, as on Lambda:

- **`graceful_shutdown_timeout` > the longest Activity attempt** that should finish after polling stops.
- **`shutdown_deadline_buffer` > `graceful_shutdown_timeout` + shutdown hook time.** The default derivation already does this; set it explicitly only for longer hooks.
- **Function timeout > longest Activity attempt + `shutdown_deadline_buffer` + 15 seconds of headroom.**

Raising only `graceful_shutdown_timeout` with a fixed Function timeout shortens polling without giving Activities more total time. When an Activity can approach the Function timeout, use Activity Heartbeats with a Workflow-side Heartbeat Timeout so an interrupted attempt is detected and retried promptly, and resume from the last Heartbeat detail.

Workflow duration is not bounded: a Workflow spans as many Function calls as it needs.

## Eager Activities are always disabled

The integration disables eager Activity execution: a Worker that exits at the end of its call cannot hold a connection for eager dispatch. Do not suggest it as an optimization.

## Container settings

Modal's [scaling settings](https://modal.com/docs/guide/scale) on `@app.function` still apply to the Worker Function and interact with the WCI's starts:

- **`max_containers`** caps concurrent Workers; calls beyond it wait in Modal's queue.
- **`min_containers`** and **`buffer_containers`** keep warm containers, which shortens Worker start time and costs money while idle.
- **`scaledown_window`** controls how long an idle container stays warm between calls.
- **`gpu`** requests the accelerator the Activities need.

## One App per Worker Deployment Version

**The compute configuration names an App, Function, environment, and workspace.** Unless it pins `--app-version`, Temporal spawns whichever deployment of the App is current. Redeploying the App under the same name changes the code under every version that points at it. Deploy each build as its own App, or pin the App version. → `versioning.md`.

## Do not share a Task Queue with dynamically scaled long-lived Workers

Modal Workers start only on sync match failures and backlog, so on a shared Task Queue they act as spillover for long-lived Workers. Do not enable dynamic scaling on the long-lived side: the two groups cannot coordinate, and both scale for the same Tasks.
