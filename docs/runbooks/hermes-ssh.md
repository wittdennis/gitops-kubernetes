# Runbook: SSH and Zed access to the Hermes agents

Both Hermes agents (`hermes`, `hermes-work`) accept SSH connections through the Kubernetes API for remote editors such as Zed, and for sftp. There is no Service and no network listener. For each connection the client's `ProxyCommand` runs `kubectl exec`, which starts `sshd -i` in the agent container as `hermes`. The `ssh` values block in `homelab/applications/hermes*.cd.yaml` enables it.

| Agent | Namespace | Pod | Vault path |
| --- | --- | --- | --- |
| hermes | `hermes` | `hermes-agent-0` | `/hermes/ssh` |
| hermes-work | `hermes-work` | `hermes-work-0` | `/hermes-work/ssh` |

## Requirements

- `kubectl` with a `homelab` context that may `create` `pods/exec` in the agent's namespace
- OpenSSH client
- Zed v0.159 or later

## Authorized keys (Vault, `vault-backend-platform`)

| Path | Property | Content |
| --- | --- | --- |
| `/hermes/ssh` | `authorized-keys` | `authorized_keys` file for `hermes`, one public key per line |
| `/hermes-work/ssh` | `authorized-keys` | `authorized_keys` file for `hermes-work`, one public key per line |

The ExternalSecret `hermes-ssh-authorized-keys` in each namespace syncs the entry. The entry is optional: without it the agent runs and every login is refused. New or changed keys take effect without a restart, after the ExternalSecret refresh (1h) plus about a minute for kubelet to update the mounted file. To pick them up sooner, force a refresh:

```sh
kubectl --context homelab -n hermes annotate externalsecret hermes-ssh-authorized-keys force-sync="$(date +%s)" --overwrite
```

## SSH client

Add to `~/.ssh/config`:

```
Host hermes hermes-work
  User hermes
  IdentityFile ~/.ssh/<private key>
  IdentitiesOnly yes
  ForwardAgent no
  ForwardX11 no

Host hermes
  ProxyCommand kubectl --context homelab -n hermes exec -i hermes-agent-0 -c hermes -- /etc/hermes-ssh/sshd-inetd

Host hermes-work
  ProxyCommand kubectl --context homelab -n hermes-work exec -i hermes-work-0 -c hermes -- /etc/hermes-ssh/sshd-inetd
```

The agent controls the server end of these connections, so the client must not forward anything back to it. Place the entries above any `Host *` block: `ssh` keeps the first value it finds for each option. Do not add `RemoteForward` for these hosts.

Check the connection:

```sh
ssh hermes 'echo "$HOME"; command -v hermes'
```

The first connection asks to accept the host key. Expected output is `/opt/data/home` and `/opt/hermes/bin/hermes`.

## Zed

Add the agents to `~/.config/zed/settings.json`:

```json
{
  "ssh_connections": [
    {
      "host": "hermes",
      "nickname": "hermes",
      "upload_binary_over_ssh": true,
      "projects": [{ "paths": ["/opt/data/skills"] }]
    },
    {
      "host": "hermes-work",
      "nickname": "hermes-work",
      "upload_binary_over_ssh": true,
      "projects": [{ "paths": ["/opt/data/skills"] }]
    }
  ]
}
```

Open a project from the Remote Projects dialog (`ctrl-cmd-shift-o` on macOS, `alt-ctrl-shift-o` on Linux) or from the command line:

```sh
zed ssh://hermes/opt/data/skills
```

- Zed resolves `hermes` through `~/.ssh/config`, so the `ProxyCommand` applies.
- `upload_binary_over_ssh` downloads the Zed remote server locally and uploads it through the connection, so the agent's egress does not matter.
- Open subdirectories of `/opt/data` (`skills`, `projects/...`), not `/opt/data` itself. It holds the Homebrew prefix and caches, which are too many files for Zed's project scan.
- Zed terminals run in the agent container with its environment (`hermes`, `brew`, git configuration). Variables with multi-line values are not passed to sessions.
- The agents set `ZED_FILE_WATCHER_MODE=native`. Zed detects the volume as 9p and falls back to polling, which rescans the whole project every 2s. On large trees such as `/opt/data/projects` a scan takes longer than the interval, the remote server stays at full CPU and files never open. gVisor delivers inotify events for the volume, so the native watcher is reliable.

## What is on the volume

| Path | Content | In the backup |
| --- | --- | --- |
| `/opt/data/sshd/ssh_host_ed25519_key` | Host key, generated on the first connection | yes |
| `/opt/data/home/.zed_server` | Zed remote server binaries | no |
| `/opt/data/home/.local/share/zed` | Zed extensions, language servers, logs | no |
| `/opt/data/home/.vscode-server` | VS Code remote server | no |
| `/opt/data/home/.config/zed` | Zed remote settings | yes |

The excluded directories are recreated on the next connection.

## Limits

- No pty for `ssh` sessions: `sshd` runs unprivileged and cannot assign terminals (`PermitTTY no`), so an interactive `ssh hermes` prints `PTY allocation request failed`. Commands (`ssh hermes '<command>'`), sftp and Zed are unaffected. For an interactive shell use `kubectl --context homelab -n hermes exec -it hermes-agent-0 -c hermes -- bash`.
- Agent, Unix socket and remote forwarding are disabled. Local TCP forwarding (`-L`) works.
- Sessions end when the pod restarts, including the nightly backup scale-down (schedules in `homelab/hermes/workflows/hermes-backup.yaml` and `homelab/hermes-work/workflows/hermes-work-backup.yaml`).

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `Permission denied (publickey)` | The key is in the agent's Vault entry, and `kubectl --context homelab -n hermes get externalsecret hermes-ssh-authorized-keys` shows `SecretSynced` |
| `Error from server (Forbidden)` | The kube context lacks `pods/exec` in the namespace |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | The volume was recreated without `/opt/data/sshd`. Remove the old entry with `ssh-keygen -R hermes` |
| Zed hangs on connect | Run `ssh -v hermes true`; Zed uses the same client and configuration |
| Files in a project do not open | `Using poll watcher` in `~/.local/share/zed/logs/server-workspace-*.log` on the agent means `ZED_FILE_WATCHER_MODE` is missing from the session; reconnect after the pod picked up the variable |
