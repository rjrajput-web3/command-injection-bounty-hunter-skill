# Blind command injection oracles

## Root cause

The command runs but its output never returns: queued jobs, fire-and-forget webhooks, export pipelines. Proof needs an oracle: a timing delta from a sleep you control, an out-of-band callback to a host you own, or a side effect in a place you can read (a generated file name, a status field).

## Detection

- Measure a clean baseline first: several benign requests, median and spread, same endpoint and payload size.
- One timing probe with a modest, fixed delay; compare against baseline, repeat a small number of times.
- Prefer an out-of-band marker (unique token to your callback host) over timing where egress is allowed and in scope.

## Proof bar

A repeatable timing delta well outside baseline spread, or your unique callback token received. One slow request is not proof; report sample counts and numbers honestly.

## Fix

Same root fix as pattern 01/02: argument arrays, no shell strings, `--` guards. Blindness is not a mitigation; remove the injection, then add job-level logging so execution is observable to defenders.
