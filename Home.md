For now, there are just a few notes and ideas.

goals:
get minimal diffs. get readable diffs. somewhat more readable raw representation.

File suffix `.jupyter`?

Very small and restricted subset of YAML.
Writing: extremely strict; reading: just normal YAML.

No "list of lines", use literal strings.

Strings for Markdown, Code Input/Output etc. use "literal" mode with `|+2`.

But ... there is additional processing.
When going from YAML to Jupyter:
The last `\n` is stripped, backslash-escaped things are replaced (or not?).
Double quotes remain untouched.

`x\"` cannot happen in literal YAML string, only `x"` or `x\\"`.
Every backslash must escape something (or be escaped).
Alternatively, there might be no escaping at all,
characters are stored directly, even if they are non-printable.
Questions: What happens with `\0`, what happens with `\r` and `\r\n` in outputs?

What happens with different line endings on Unix and Windows?

Empty source line always contain leading spaces (to keep diffs minimal).

`metadata` sections stay in their JSON representation.
Can be moved to YAML in the future if desired.

The general order stays the same,
but order of keys should become more meaningful: type, source, output, ...

Default-valued entries are stripped.

Outputs stay in the file. There may be a special flag to remove them.

YAML version 1.1 or 1.2? Ideally compatible with both.

Should avoid all problems with YAML, see e.g. https://noyaml.com/

Round trip YAML->JSON->YAML should be bit-exact (that's the whole point about getting minimal diffs).
Round trip JSON->YAML->JSON will not be exact.