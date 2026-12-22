# Second-order (stored) command execution

## Root cause

The value is stored safely at write time and executed later: a display name, filename, webhook URL, or template variable that a cron job, export script, admin tool, or notification command interpolates into a shell string. The write endpoint looks clean; the bug lives in the consumer, often running with higher privileges than the web tier.

## Detection

- Trace stored fields to every consumer: jobs, exports, admin actions, emails, backups. Note the consumer's user and trigger.
- Plant a unique marker value through the normal write path, then trigger the consumer the way a real user would.
- Check whether validation happens at write, at execution, or nowhere; a fix at write time only helps if every writer is covered.

## Proof bar

Your stored marker executed by the downstream job, shown in its output, callback, or timing, with the write request and trigger both documented. Stored-but-never-executed is not impact.

## Fix

Encode/parameterise at the execution site (argument arrays, `--` guards), not only at input. Audit consumers whenever a new stored field is added; treat the job's privilege level as part of severity.
