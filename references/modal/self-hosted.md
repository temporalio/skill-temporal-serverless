# Modal — self-hosted Temporal Service

A self-hosted Temporal Service reaches Modal with **one Modal API token in the server's environment**, instead of Temporal Cloud's per-account workspace connection (`iam.md`). Complete this server enablement before following `setup.md`.

## Network reachability

Modal containers run on Modal's infrastructure, so the Temporal Service frontend must be reachable from the public internet, or through a tunnel or proxy that Modal can reach.

## Enable the Worker Controller Instance (WCI)

WCI is disabled by default. Add these keys to the dynamic config file:

```yaml
workercontroller.enabled:
  - value: true

workercontroller.compute_providers.enabled:
  - value:
      - modal-function

workercontroller.scaling_algorithms.enabled:
  - value:
      - no-sync
```

To enable it for specific Namespaces instead of globally, add a `constraints` section with the Namespace name under `workercontroller.enabled`. The Temporal Service watches the dynamic config file and applies changes without a restart. A server whose `compute_providers.enabled` rejects `modal-function` predates the Modal provider; upgrade it.

## Configure Modal credentials

Set a Modal API token in the environment of the server process that runs the WCI:

```
MODAL_TOKEN_ID=<token-id>
MODAL_TOKEN_SECRET=<token-secret>
```

The user creates the token in the Modal dashboard (**Settings → API Tokens**) and sets it in their own deployment tooling; never ask them to paste it into the conversation. The token's workspace is the only one Temporal can spawn into, and every Namespace on the server uses it. The token's user needs access to the environment the App is deployed in. Restart the server process after setting or rotating the token.

## How setup differs from Temporal Cloud

Follow `setup.md`, with these changes:

- **Skip the connection hand-off and Step 5.** There is no workspace connection.
- **Omit `--workspace-id`** when registering. The server's token selects the workspace.
- **There is no Validate Connection** in a self-hosted UI. The Task Queue binding check in Step 6 is the proof.
- **The Worker's secret matches the server's auth.** Set `TEMPORAL_ADDRESS` and `TEMPORAL_NAMESPACE`, and `TEMPORAL_API_KEY` only if the server accepts API keys. For a server without TLS, set `config.client_connect_config["tls"] = False` in `configure`; for mTLS, supply the client certificate and key through the secret and `client_connect_config`. → `sdk-python.md`.
- **The operator's CLI profile** points at the self-hosted frontend with whatever auth it uses.

The error `no Modal credentials are available for workspace` does not occur here; a missing token shows up as `failed to create the Modal client`, and a wrong or revoked one as `failed to look up Modal Function` or `failed to spawn Modal Function` with an authentication error. → `diagnostics.md`.
