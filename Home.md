For now, there are just a few notes and ideas.

Very small and restricted subset of YAML.
Writing: extremely strict; reading: just normal YAML.

No "list of lines", use literal strings.

Strings for Markdown, Code Input/Output etc. use "literal" mode with `|+2`.

But ... there is additional processing.
When going from YAML to Jupyter:
The last `\n` is stripped, backslash-escaped things are replaced.
Double quotes remain untouched.

`x\"` cannot happen in literal YAML string, only `x"` or `x\\"`.

Empty source line always contain leading spaces (to keep diffs minimal).

`metadata` sections stay in their JSON representation

Order of keys more meaningful: type, source, output, ...

Default-valued entries are stripped.

YAML version 1.1 or 1.2? Ideally compatible with both.

Should avoid all problems with YAML, see e.g. https://noyaml.com/

Round trip YAML->JSON->YAML should be bit-exact.
Round trip JSON->YAML->JSON will not be exact.