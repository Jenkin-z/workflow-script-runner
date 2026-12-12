# Workflow Script Runner

Check inputs, run an existing script against its contract, and report the result.

## Workflow

```text
Read run instructions → Check inputs and impact → Execute safely → Report
```

1. Locate the script by path, workspace index, or its `--help` output. Ask if there is no unique match.
2. Check arguments, inputs, credentials, output locations, and external services. Run `--check` / `--preflight` first when available.
3. Use argument arrays or safe quoting; pass only parameters declared by the contract.
4. Execute once in the specified directory. Report non-zero exit codes as failures; do not retry automatically or modify the script.
5. Return the sanitized command, exit code, status, artifact/backup/log paths, and next steps.

## Risk handling

| Action | Handling |
|---|---|
| Read, compute, create new files | Execute by default |
| Modify ordinary files | Confirm the script backs up first |
| Overwrite important files, delete, bulk change, external write | Confirm target, scope, and recovery plan |
| Unclear authorization, contract mismatch, backup failure | Stop and ask |

Credentials are never collected in chat, echoed, or logged. A negative `confirm` pauses the run before later writes. `--yes` is only for explicitly authorized unattended runs.

## Install

```bash
git clone https://github.com/Jenkin-z/workflow-script-runner.git ~/.config/opencode/skills/workflow-script-runner
```

## Companion builder

[Workflow Script Builder](https://github.com/Jenkin-z/workflow-script-builder) clarifies requirements and builds scripts. This repository runs scripts that already exist.

## License

MIT
