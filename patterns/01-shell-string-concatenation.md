# Shell string concatenation

## Root cause

User input is interpolated into a string handed to a shell (`sh -c`, `exec` with a string, `os.system`, backticks), so separators (`;`, `&&`, `|`), substitution (`$(...)`, backticks), redirection, or a newline in the value start a second command. Variants: only some characters filtered, quoting that breaks on an embedded quote, a filename field that becomes part of a convert/ffmpeg command, a hostname field in a ping tool.

## Detection

- Inventory every spawn site and whether it takes a string or an argument array (see EXEC-MAP).
- Send a benign value with spaces/quotes first; watch echo, logs, and error text for how it was tokenised.
- Then one separator probe carrying a unique echo marker. Try the separator families the shell in use actually supports.

## Proof bar

Your unique marker in the response, export, or log you can read, tied to the exact request. A 500 error or a WAF block page is not impact.

## Fix

Use argument arrays with shell disabled; never build command strings from input. If a shell is unavoidable, allowlist the value's shape and pass it as a single quoted argument, with a regression test per separator family.
