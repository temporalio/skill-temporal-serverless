# AGENTS.md: temporal-serverless skill

Rules for people and coding agents changing this skill. [`CONTRIBUTING.md`](CONTRIBUTING.md) covers the workflow: local setup, testing and pull requests.

"The agent" below means the agent running the skill for a user. It loads `SKILL.md`, then only the references `SKILL.md` routes it to. Every sentence it reads must be verified and stay true: an instruction, or a definition, constraint or reason it needs.

## Layout

| Path | Holds |
|---|---|
| `SKILL.md` | The deployment workflow, safety gates and routing. Provider-specific parts go under `### AWS Lambda` and `### GCP Cloud Run` subsections. |
| `references/concepts.md` | Concepts shared by every provider. |
| `references/wci.md` | WCI lifecycle and inspection commands, shared by every provider. |
| `references/<provider>/` | `constraints.md`, `setup.md`, `iam.md`, `versioning.md`, `diagnostics.md`, `observability.md`, `self-hosted.md`, and one `sdk-<language>.md` for each supported SDK. The agent reads `constraints.md` first. |
| `README.md` | The support table, per-provider prerequisites and installation. |

## Do not

1. Do not describe your change in the skill. "Now that there are two providers" belongs in the commit message or PR description.
2. Do not record test-run timings. "Binding took one to five minutes" reads as a supported threshold. Keep a duration only when it is documented or configured, such as the `90s` scale-down stabilization default. Put run evidence in the commit message or PR description.
3. Do not name an agent harness or a tool's limits. "(in Claude Code: `! tcld login`)" works in one harness only; write "ask the user to run `tcld login` in their own terminal".
4. Do not offer a subset of choices. Offer every eligible option. If they don't fit in a structured question, print the full numbered list and ask for a number or name.
5. Do not link to open PRs or work under review. Link merged samples and published docs, and say which part of a sample to take.
6. Do not have the agent read, print or pass a secret, including through a command that reads back a secret version or a profile's key. Key creation and hand-off happen in the user's own terminal.
7. Do not let teardown remove a shared resource. Remove an identity, role, binding or secret only if this run created it and nothing else uses it.
8. Do not copy a command block between files. Copies drift. Write shared mechanics once in a shared reference and link to it.
9. Do not put provider-specific mechanics in `concepts.md`, `wci.md` or the provider-neutral sections of `SKILL.md`, even with a caveat. Move them to the provider's directory or a `### <Provider>` subsection. Routing to provider files, scope statements such as `## Observability scope`, and the connection notes in rule 10 are fine.
10. Do not hard-code a connection flag in a shared command. A fixed `--profile` breaks a CLI configured through environment variables. Keep the command neutral and add one sentence on how each provider connects, as `references/wci.md` does.
11. Do not change another provider's text unless your change needs it.
12. Do not copy a topic another Temporal skill owns. List it in `SKILL.md`'s `## Out of Scope` section with the skill that owns it. If this skill's triggers could match it, also name that skill in the description's `Not for` clause. Moving a topic between skills needs a matching PR in the other skill's repository.

## Writing instructions

- Wait on state the agent can read back, and say when to stop waiting. A loose stopping point is fine: it says when to look, not how long the operation takes.
- Name the state that proves each checkpoint, the command that reads it, and what its output looks like. An exit code of `0` proves nothing on its own.
- Say what a check does not prove. A Cloud Run pool can be Ready at zero instances, so Ready does not show that the Worker started.
- Say exactly where a value comes from: the page or command, the field to take, what not to apply, and a format check such as `serverless-<account>@…`.
- Filter every log and audit query on the resource name and its region. A project can hold same-named resources in several regions.
- Test every `jq` path and field name against real CLI output. API versions can return different shapes.
- Check the installed CLI's `--help` and the SDK's API before documenting a flag or call. Public Preview APIs change.
- Keep a CLI or SDK version only when it pins a fact you checked, such as the field names that version reports.
- Reduce a debugging note to the behavior the agent needs. Move any CLI or platform detail that is still needed to the provider's `setup.md`.

Examples:

| Instead of | Write |
|---|---|
| "Initial binding took one to five minutes in test runs." | "If the count stays at `1` and no startup log appears for several minutes, stop waiting and inspect the pool's provisioning state." |
| "The inventory above is the unchanged AWS Lambda path." | A `### GCP Cloud Run` subsection that lists only what Cloud Run needs. |

## Credentials

- Document each credential's lifecycle: where it comes from, how it reaches the Worker, and how it is rotated and revoked.
- Secret-entry commands store the exact bytes, with no trailing newline.
- Where versions are immutable, a fix is a new secret version.
- Keep the Worker's runtime identity separate from the identity Temporal uses to manage the compute. They need different permissions and fail differently.

## Diagnostics

- Give diagnosis one entry point: the provider's `diagnostics.md`. `SKILL.md` and `references/wci.md` route to it and may summarize the order of checks, but the commands and the decision table live only in `diagnostics.md`.
- Make each decision-table row distinguishable from the evidence the agent has at that point. A nonzero requested count with no startup log is a provisioning problem, not an image mismatch.
- When you add a provider or change a diagnostic check, the decision table or a repair step, test at least one failure path by injecting a fault, such as an image whose build ID doesn't match the registered version.
- Don't say a repair re-runs registration or a bootstrap unless you tested it.

## Adding a compute provider

A provider is supported when a fresh agent, given only the skill files, can deploy, verify, diagnose, update and remove a Worker on it.

- Copy the existing layout: the full file set in `references/<provider>/`, a `### <Provider>` subsection wherever `SKILL.md` has one for the others, and per-provider prerequisites in the README.
- Write each provider subsection on its own terms. Don't describe one provider by contrast with another. When providers share a rule, put it in a provider-neutral section instead of pointing one provider at another's.
- Say how the agent selects the provider and which Namespaces are eligible. For Temporal Cloud, name the `tcld namespace get` field or region prefix that identifies the Namespace's cloud, and any filter, such as Cloud Run requiring a Namespace that accepts API keys. If another supported compute service runs on the same cloud, add the question that picks between them. For self-hosted Temporal, the user chooses the provider.
- Add frontmatter triggers that pair the provider with Temporal, such as "deploy Temporal worker on Cloud Run". A bare "Worker Pool" fires on unrelated work.
- Check that every command in `SKILL.md` and `references/wci.md` still works under the existing providers' CLI connections.
- Make each SDK guide complete. It pins the SDK version, registers the Workflow and Activity that verification starts, sets the deployment name and build ID, has a Dockerfile or equivalent with the target architecture and an ignore file, logs a startup line with the deployment name, build ID and Task Queue, and sets Activity heartbeat, timeout and retry where scale-in can interrupt an Activity.
- Turn support on last. Change the support table, routing and README in the final PR. Search the repo for every statement about which providers exist, and use one support-status term everywhere.
