# Command injection in <feature>

## Summary
One or two sentences: which input, which executor, what executed.

## Affected input and executor
Endpoint/field, command and argument construction, running
user, and why the value reaches the shell or option parser.

## Steps
1. Baseline request (benign value) and response.
2. Injection request carrying a unique harmless marker.
3. Marker observed: echoed token / callback received /
   timing delta vs measured baseline (samples and numbers).

## Impact
The executing context's real reach: user, readable/writable
areas, network egress. State limits honestly (sandbox,
read-only fs, dropped privileges).

## Mitigations checked
Allowlists, shell=false, `--` guards, WAF, egress controls:
what was tested and what each layer did or did not stop.

## Fix
Argument arrays with shell disabled, `--` before user values,
allowlisted value shape, absolute tool paths, least-privilege
job user. Add a regression test with the marker payload.
