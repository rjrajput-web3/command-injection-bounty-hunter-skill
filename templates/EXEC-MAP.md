# Executor Map

One row per input that can reach a process spawn.

| Input (endpoint/field) | Command + tool | Construction (shell string / array) | User value position | Running user | cwd / env | Sandbox / egress | Notes |
|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |

## Per-executor notes

- Dangerous options of the tool (write/config/exec/proxy):
- `--` end-of-options present? Leading-dash values rejected?
- Binary resolution: absolute path or PATH lookup? Writable dirs?
- Stored fields consumed here, and who triggers the job:
- Baseline timing (median / spread, sample count):
