---
name: command-injection-bounty-hunter
description: Audit OS command injection bugs (shell concatenation, argument injection, blind oracles, unsafe execution context, second-order jobs) with controlled marker-level proof.
---

# Command Injection Bounty Hunter

## When to use

Any target that shells out: image/video conversion, PDF export,
ping/traceroute/DNS tools, git/ssh wrappers, archive extraction,
backup jobs, notification scripts, admin diagnostics, and
"integrations" that build a CLI call from request fields. The
executor often hides in a background worker, not the web tier.

## Workflow

1. **Map every executor first.** Each input that can reach a
   process spawn, the exact command and argument construction,
   shell or exec-array, the running user, cwd, environment, and
   sandbox. Fill `templates/EXEC-MAP.md` before sending anything
   odd.
2. **Test tokenisation, not the error.** Start with a benign
   value containing spaces and quotes and see how it is echoed,
   logged, or split. Then one separator or option probe carrying
   a unique marker. An error page alone proves nothing.
3. **Check every layer that could stop you.** Allowlists,
   shell=false argument arrays, `--` end-of-options markers,
   dropped privileges, read-only filesystems, egress controls.
   If a layer genuinely stops exploitation, say so and lower
   or drop the claim.
4. **Prove with your own marker.** A unique token echoed in
   output, your callback host receiving a unique value, or a
   clean timing delta against a measured baseline. One
   controlled marker beats a dumped config file.
5. **Follow the stored path.** Values saved now and executed
   later by cron, queues, exports, or admin tools are the same
   bug with a longer fuse. Trace who triggers the job and with
   what privileges.
6. **Report with requests.** Baseline request, injection
   request, marker proof, and the executing context's real
   reach (user, files, network). Use
   `templates/REPORT-TEMPLATE.md`.

## Rules

- Own markers only; smallest proof that settles it.
- Never run destructive or state-changing commands, never
  read real credentials or other users' data, never leave
  persistence or modified files behind.
- Timing tests: few samples, measured baseline, honest
  numbers. No load or DoS to prove a point.
- "The WAF blocked my semicolon" is not a mitigation or a
  finding. The argument construction is.
