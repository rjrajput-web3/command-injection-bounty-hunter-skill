# Unsafe execution context (PATH, env, wildcards, cwd)

## Root cause

The command and arguments look fixed, but the context is attacker-shaped: a relative binary name resolved through a writable PATH entry, environment variables the process inherits from request data, unquoted wildcards expanded in a directory users can write to, or a cwd inside an upload folder. The injection is in what the fixed command resolves to.

## Detection

- Record how the binary is resolved (absolute path or PATH lookup), who can write each PATH directory, and the job's cwd.
- Check which environment variables reach the process and whether any come from user-controlled config or headers.
- Look for wildcard/expansion in shell strings and who can create matching filenames.

## Proof bar

A marker proving your planted name or variable was the one executed or loaded, in a test location, without touching real data. A writable directory alone is a hardening note, not a finding.

## Fix

Invoke tools by absolute path, set a fixed minimal environment and cwd outside user-writable areas, quote expansions, and run jobs as a least-privilege user with a read-only filesystem where possible.
