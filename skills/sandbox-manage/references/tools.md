# Sandbox MCP tool reference

Source of truth: `pkg/registry/sandbox/` in
[digitalocean-labs/mcp-digitalocean](https://github.com/digitalocean-labs/mcp-digitalocean).
If this table and the live `retrieve_schema` output differ, trust the live
schema.

Tools are in the `sandbox` service. Through the hosted DigitalOcean MCP server
invoke them as `sandbox/<tool>`. Argument names are UpperCamelCase. List tools
are keyset-paginated: pass `next_page_token` back as `PageToken`.

Risk column is the tier from the skill's safety rules: **Read**, **Confirm**,
**Creates**, **Run**, **User decides**, **Destructive**.

## Sandboxes

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `sandbox-list` | `State`, `PageSize`, `PageToken` | Read | `State`: `SANDBOX_STATE_RUNNING`, `SANDBOX_STATE_PAUSED`, or `SANDBOX_STATE_CREATING`. |
| `sandbox-get` | `SandboxID` (req) | Read | State, size, ingress ports, and `expires_at` when a timer is set. |
| `sandbox-create` | `Template` (req), `SizeSlug` (req), and the options below | Creates | Poll `sandbox-get` while `SANDBOX_STATE_CREATING`. Has no idempotency key: after a timeout, call `sandbox-list` before retrying. |
| `sandbox-update` | `SandboxID` (req), `MaxTimeoutSeconds` (req, 60 to 86400) | Confirm | Deletes the sandbox that many seconds from now. Works on agent sandboxes. |
| `sandbox-pause` | `SandboxID` (req) | Confirm | Keeps memory and disk. Still billed. |
| `sandbox-resume` | `SandboxID` (req) | Confirm | |
| `sandbox-delete` | `SandboxID` (req) | Destructive | Permanent. |
| `sandbox-fork` | `SandboxID` (req), `Count` (1 to 4, default 1), `IdempotencyKey` | Creates | Returns one sandbox or error per fork, and the new `snapshot_id`, which the user owns. Not for a sandbox with a workspace. |
| `sandbox-rollback` | `SandboxID` (req), `SnapshotID` (req), `IdempotencyKey` | Destructive | The snapshot must be this sandbox's own and complete. Running commands end. Not for a sandbox with a workspace. |
| `sandbox-ingress-get` | `SandboxID` (req), `Port` (req) | Confirm | Publishes the port's URL on the first call. Call again until `INGRESS_URL_STATE_READY`. Requests need a DigitalOcean token. |

`sandbox-create` options:

- `Template`: `coding-base`, `coding-<harness>`, or one of the team's own templates.
- `SizeSlug`: for example `mars-2vcpu-4gb`. With `RestoreFromSnapshotID`, it must match the snapshot's source sandbox.
- `AllowInternetAccess`: unset or true with no network settings means unrestricted outbound access. False with no network settings blocks the internet.
- `AllowHosts`: domains allowed through a default-deny proxy, such as `api.github.com` or `*.example.com`. No IPs, URLs, or ports. `AllowIPs`: exact IPv4 or IPv6 addresses, no ranges.
- `VPCUUID` routes outbound traffic through a VPC in the team and region. `SubnetUUID` needs `VPCUUID`.
- Network settings are fixed at create and are not returned by `sandbox-get`.
- `EnvVars`: string-to-string. Values are treated as secrets.
- `IngressPorts`: at most 5, each 1024 to 65535. Omitted means the defaults 8642, 8080, 9090, 8000, and 9000. Fixed for the life of the sandbox.
- `Mounts`: at most 8 Spaces or S3 buckets, each `{path, bucket, endpoint, access_key, secret_key, prefix, read_only}`. `path` must be under `/workspace`. The keys are never returned.
- `WorkspaceID`: a workspace in `WORKSPACE_STATE_AVAILABLE`.
- `RestoreFromSnapshotID`: a complete snapshot of the team.
- `MaxTimeoutSeconds`: 60 to 86400. Omitted means no auto-delete.
- `Agent`: see [agent-runs.md](agent-runs.md).

Options that cannot be combined (the tool rejects them before calling the API):

- `RestoreFromSnapshotID` with `Agent`, `WorkspaceID`, `Mounts`, or `EnvVars`.
- `Agent` with `Mounts`, `IngressPorts`, or `MaxTimeoutSeconds`. Set the timer with `sandbox-update` once the sandbox is running.
- `AllowInternetAccess` false with `AllowHosts`, `AllowIPs`, or `VPCUUID`.

## Snapshots

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `sandbox-snapshot-create` | `SandboxID` (req), `Name`, `TTL` | Confirm | Boot disk and memory, not a workspace's data. `Name`: 1 to 63 lowercase letters, digits, and hyphens. `TTL`: how long to keep it, such as `168h`. Poll `sandbox-snapshot-get`. |
| `sandbox-snapshot-list` | `SandboxID`, `PageSize`, `PageToken` | Read | |
| `sandbox-snapshot-get` | `SnapshotID` (req) | Read | Done at `SNAPSHOT_STATE_COMPLETE` or `SNAPSHOT_STATE_FAILED`. |
| `sandbox-snapshot-delete` | `SnapshotID` (req) | Destructive | Permanent. |

## Commands

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `sandbox-exec-start` | `SandboxID` (req), `Argv` (req), `Workdir`, `EnvVars`, `TimeoutSeconds`, `Stdin` (base64) | Run | Waits for exit. Returns `exit_code`, `stdout`, `stderr`, each capped at 1 MiB (`stdout_truncated`, `stderr_truncated`). No shell. |
| `sandbox-command-start` | `SandboxID` (req), `Cmd` (req), `Args`, `Cwd`, `EnvVars`, `Stdin` (bool), `TimeoutSeconds` | Run | Returns a `pid` and no output. No shell. |
| `sandbox-command-list` | `SandboxID` (req) | Read | Running commands and their PIDs. |
| `sandbox-command-signal` | `SandboxID` (req), `PID` (req), `Signal` (req) | Confirm | `SIGTERM` or `SIGKILL`. |
| `sandbox-command-stdin` | `SandboxID` (req), `PID` (req), `Data` (base64), `EOF` | Run | Only for a command started with `Stdin` true. |

## Files

All paths are under `/workspace`.

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `sandbox-file-list` | `SandboxID` (req), `Path` (req), `Depth` | Read | `Depth` 1 (default) lists the directory, 2 adds its subdirectories. |
| `sandbox-file-info` | `SandboxID` (req), `Path` (req) | Read | Name, type, size, mode, owner, modification time. |
| `sandbox-file-exists` | `SandboxID` (req), `Path` (req) | Read | |
| `sandbox-file-upload` | `SandboxID` (req), `Path` (req), `Content` or `ContentBase64`, `IsArchive` | Run | Up to 1 MiB. Replaces an existing file. SHA-256 is verified. |
| `sandbox-file-download` | `SandboxID` (req), `Path` (req), `AsArchive` | Run | Up to 1 MiB inline, as UTF-8 or base64 (`encoding`). Larger: `download_url` valid until `expires_at`, no token needed. Resumes a paused sandbox. |
| `sandbox-file-make-directory` | `SandboxID` (req), `Path` (req) | Run | |
| `sandbox-file-move` | `SandboxID` (req), `Source` (req), `Destination` (req) | Run | |
| `sandbox-file-remove` | `SandboxID` (req), `Path` (req) | Destructive | Permanent. |

Upload and download each wait up to 2 minutes and cancel a transfer they give up on.

## Workspaces

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `sandbox-workspace-create` | `SizeLimitGiB` (req, 1 to 100), `Name`, `IdempotencyKey` | Creates | Poll `sandbox-workspace-get` until `WORKSPACE_STATE_AVAILABLE`. |
| `sandbox-workspace-list` | `State`, `PageSize`, `PageToken` | Read | `State`: for example `WORKSPACE_STATE_AVAILABLE` or `WORKSPACE_STATE_ATTACHED`. |
| `sandbox-workspace-get` | `WorkspaceID` (req) | Read | State and the sandbox it is attached to. |
| `sandbox-workspace-delete` | `WorkspaceID` (req) | Destructive | Only when not attached. Deletes its data. |

## Templates

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `sandbox-template-list` | `PageSize`, `PageToken` | Read | The team's own templates only. |
| `sandbox-template-get` | `TemplateID` (req) | Read | Spec and build status. |
| `sandbox-template-create` | `Name` (req), `BaseTemplate` (req), `SourceOCIRef` (req) | Creates | `Name` must not match a built-in template. `BaseTemplate`: for example `coding-base`. Builds async: poll until `TEMPLATE_STATUS_READY` or `TEMPLATE_STATUS_FAILED`. Show the image and call out a mutable tag such as `:latest`. |
| `sandbox-template-update` | `TemplateID` (req), `BaseTemplate`, `SourceOCIRef` | Creates | At least one of the two. Starts a new build. |
| `sandbox-template-delete` | `TemplateID` (req) | Destructive | Permanent. |
| `sandbox-template-build-list` | `TemplateID` (req), `PageSize`, `PageToken` | Read | |
| `sandbox-template-build-get` | `TemplateID` (req), `BuildID` (req) | Read | Status, and the error message of a failed build. |

## Agent

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `sandbox-agent-run` | `SandboxID` (req), `Text` (req), `TimeoutSeconds` (1 to 600, default 120) | Run | See [agent-runs.md](agent-runs.md). |
| `sandbox-agent-wait` | `SandboxID` (req), `RunID` (req), `After`, `TimeoutSeconds` | Read | Same result as `sandbox-agent-run`. |
| `sandbox-agent-approve` | `SandboxID` (req), `RequestID` (req), `Decision` (req), `Reason` | User decides | `Decision`: `approve`, `reject`, or `defer`. |
| `sandbox-agent-cancel` | `SandboxID` (req), `RunID` | Confirm | `outcome`: `acked`, `no_turn`, or `unsupported`. The sandbox keeps running. |
| `sandbox-agent-history` | `SandboxID` (req), `After`, `Limit` (1 to 500, default 100) | Read | Oldest first. When `has_more` is true, pass `last_event_id` as `After`. |

## Not covered by MCP tools

Interactive shells, live output streams (command attach), metrics, scheduled
or webhook triggers, and file transfers over 1 MiB have no `sandbox-*` tool.
They are in the Sandboxes API:
`https://docs.digitalocean.com/reference/api/reference/sandboxes/`.
