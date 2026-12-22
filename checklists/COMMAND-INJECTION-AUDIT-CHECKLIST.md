# Command Injection Audit Checklist

Run before you report. Every box is a claim your report makes.

- [ ] Executor mapped: command, argument construction, shell or
      array, running user, cwd, environment, sandbox (EXEC-MAP).
- [ ] Baseline request captured; benign spaces/quotes value sent
      and its handling observed.
- [ ] Marker is unique, harmless, and yours (echo token, callback
      host, measured timing). No real data read, nothing modified.
- [ ] Mitigations hunted: allowlists, shell=false, `--` guards,
      privilege drops, read-only fs, egress controls. Each one
      that genuinely stops you is named in the report.
- [ ] Argument-injection surface checked even where the shell
      is safe (dangerous tool options, leading-dash values).
- [ ] Stored/second-order consumers traced, with the job's
      privilege level and trigger.
- [ ] Blind claims carry numbers: baseline median/spread, probe
      samples, delta. One slow request is not in the report.
- [ ] Impact stated as the executing context's real reach,
      not "RCE" in the abstract.
- [ ] Fix is concrete: argument array, `--`, allowlist shape,
      absolute paths, least-privilege user.
- [ ] Scope respected: only authorised targets, no destructive
      commands, no persistence, no other users' data.
