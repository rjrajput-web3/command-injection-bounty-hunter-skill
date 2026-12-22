# Argument injection (option injection)

## Root cause

The spawn is safely array-based, but a user value lands where the tool parses options, so a leading dash turns data into flags: `--output` to write a file, `-oProxyCommand=` style tool options, `--config` to load attacker config, `-e`/`--exec` switches. The shell is not involved; the tool's own CLI is the injection surface.

## Detection

- For each executor, list the tool's dangerous options (write, config, exec, upload, proxy) and which argument position your input occupies.
- Check whether `--` end-of-options is inserted before user values, and whether values starting with `-` are rejected.
- Probe with a harmless option first (a version/help flag effect you can observe) before anything state-changing.

## Proof bar

A controlled, observable option effect: your marker written to a test location you can read back, or a callback from a proxy/exec option you set. "The flag was accepted" without an effect is a lead.

## Fix

Insert `--` before user-supplied values where the tool supports it, reject or encode leading-dash values, and allowlist the value's format. Pin tool versions; new flags widen this surface.
