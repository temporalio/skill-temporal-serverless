# Modal — Diagnostics & troubleshooting

Diagnose in this order: did the Worker bind its Task Queue, is the version current, did Temporal spawn a Function call, did the call start a Worker that polled. For the shared WCI lifecycle and inspection commands, see [Worker Controller Instance (WCI)](../wci.md).

## Start here: did the expected Worker bind?

Run the [Task Queue binding check](setup.md#checkpoint-verify-registration). `taskQueuesInfos` listing the expected Task Queue with `workflow` and `activity` types proves the workspace connection, the App, the secret, and the Worker code all worked at least once.

| Result | Interpretation | Next check |
|---|---|---|
| `describe-version` reports the version not found | The create was rejected by `ValidateSpec`. | Read its error in the WCI history (`../wci.md`) and match it in [Error messages](#error-messages). |
| No binding, and no Function call appears in Modal | Temporal did not spawn a call. | Read the WCI history for the failing Activity, then [Error messages](#error-messages). |
| No binding; a call appears and failed | The Worker did not start or connect. | Read that call's logs: [Read the call logs](#read-the-call-logs). |
| No binding; a call ran and logged a Worker for another version | Deployment name or build ID mismatch. | [Deployment name and build ID](#deployment-name-and-build-id). |
| Binding exists but Workflows do not progress | Startup and registration worked; the failure is downstream. | Confirm the version is current, then read Workflow history and call logs. |

## Validate Connection

In the Cloud UI, **Workers → Deployments →** the deployment **→ Actions → Validate Connection**. For Modal it reads the account's current grant for the configured workspace and looks the Function up in the App and environment. A pass proves the connection, the workspace ID, and the names; it does not spawn a call or prove the Worker starts. A connection the UI shows as **Connected, not verified** has not yet passed this check.

## Error messages

These come from the WCI's Activities, from `ValidateSpec`, or from the CLI:

| Message contains | Cause | Fix |
|---|---|---|
| `worker controller is disabled in namespace` | Modal is not enabled for this Namespace. | Pre-release access is enabled per account and Namespace by Temporal; ask the account team or open a support ticket. → `setup.md` Prerequisites. |
| `no Modal credentials are available for workspace` | The account has no connection to that workspace, or `workspace_id` names another workspace. | Check **Settings → Connections**; connect it, or correct `--workspace-id`. → `iam.md`. |
| `requires "workspace_id"` | The version was registered without a workspace. | Re-register, or update the compute configuration, with `--workspace-id`. |
| `could not load the Modal credentials for this workspace` | Temporal could not read the stored grant. This is Temporal's side, not the user's configuration. | Retry later; if it persists, contact Temporal support with the Namespace, deployment name, and build ID. |
| `failed to look up Modal Function` | The App is not deployed in that environment, was stopped, or the App, Function, or environment name is wrong. | Compare against `modal app list --env <MODAL_ENVIRONMENT>`, and redeploy or correct the names. |
| `failed to spawn Modal Function` | Modal refused the call. | Read the wrapped error. An authentication error means the grant was revoked in Modal or expired: reconnect the workspace. Otherwise check the App's state in Modal. |

After reconnecting, run Validate Connection. The WCI rereads a grant when Modal rejects it, but repeated rejections pause rereads for a cooldown; Validate Connection reads the current grant and lifts that pause, so the next Worker start uses the new grant.

## Read the call logs

```bash
uv --directory <APP_DIR> run modal app logs <APP_NAME> --env <MODAL_ENVIRONMENT>
```

Or open the App's Function in the Modal dashboard and select the call. Match a call to Temporal through the Worker identity `<Modal Function Call ID>@<Modal container ID>` in the Workflow history. A call that fails before the Worker logs its start usually means:

- the secret is missing from the Function's environment, or a key name is wrong;
- the image lacks `temporalio-modal-function-worker`, or it is installed outside `temporalio`'s environment;
- the endpoint is wrong, or the Namespace does not accept API keys.

→ `sdk-python.md` (Logging and diagnostic signatures).

## Deployment name and build ID

The `WorkerDeploymentVersion` in the Worker code must match the registered version exactly. A mismatched Worker polls under another version: the Task stays unprocessed and Temporal keeps starting Workers. The signature is repeated Function calls with no Workflow progress. Fix the code and redeploy the App, or register the version the code announces.

## Calls start but stop early

- **The Function times out.** `modal_function_timeout` must equal `@app.function(timeout=...)`, and an Activity attempt must fit inside it. → `constraints.md`.
- **Activities are cut off at the end of each call.** Polling stops `shutdown_deadline_buffer` before the budget ends, and in-flight Activities get `graceful_shutdown_timeout`. Tune them with the Function timeout, and Heartbeat long Activities. → `constraints.md`.
- **Calls queue in Modal.** `max_containers` caps concurrent Workers; calls beyond it wait.

## Rule out a Modal-side cause

Check Modal's status page and the workspace's usage limits before changing configuration. A failure that reproduces no matter what you change on the Modal side, such as the Temporal-side credential error above, is not fixed by editing the App.
