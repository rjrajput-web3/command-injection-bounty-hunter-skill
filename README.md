# Command Injection Bounty Hunter Skill

An agent skill for auditing OS command injection the way triagers
judge it: a field that reaches a shell is a lead, not a finding.
This kit is the proof chain: which executor runs, how your input
is tokenised, what the process can reach, and the harmless marker
only you could have planted that proves execution.

Most command-injection reports die as "that input is validated",
"the job runs in a sandbox with nothing in it", or a screenshot of
a delay. The ones that pay show the exact request, a unique marker
echoed or called back, and the real reach of the executing user.

## Quickstart

```bash
git clone https://github.com/rjrajput-web3/command-injection-bounty-hunter-skill.git
cd command-injection-bounty-hunter-skill
python3 -m unittest discover -s tests -v   # 6 self-tests
```

Then load `SKILL.md` into your agent, fill in
`templates/EXEC-MAP.md` for the target, and run
`checklists/COMMAND-INJECTION-AUDIT-CHECKLIST.md` pattern by pattern.

## What's inside

| Path | What it is |
|---|---|
| `SKILL.md` | Agent workflow: map executors, test tokenisation, prove execution, report |
| `patterns/` | 5 command-injection patterns: root cause, detection, proof bar, fix |
| `checklists/COMMAND-INJECTION-AUDIT-CHECKLIST.md` | Run-before-you-report checklist |
| `templates/EXEC-MAP.md` | Per-input executor and argument map |
| `templates/REPORT-TEMPLATE.md` | Report shape with request-level proof |
| `tests/` | Self-tests for kit structure |

## The 5 patterns

1. Shell string concatenation (separators, substitution, pipes)
2. Argument injection: user input parsed as a tool option
3. Blind command injection: timing and out-of-band oracles
4. Unsafe execution context (PATH, environment, wildcards, cwd)
5. Second-order execution: stored values run by jobs and templates

## License

MIT. Test only systems you own or are authorised to test.
Prove execution with a marker you control (a unique echo token,
your own callback host, a harmless timing delta). Never run
destructive commands, never read real credentials or other
users' files, never install persistence, and never chain into
internal services the program scope does not include.
