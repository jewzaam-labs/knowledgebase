# Bash: Parameter Expansion Inside a Double-Quoted kubectl jsonpath

`${f//./\.}` inside a double-quoted jsonpath, as in
`kubectl get secret x -o jsonpath="{.data.${f//./\.}}"`, dropped the backslash on
bash 5.x. The jsonpath became `{.data.tls.key}` and returned empty, so a loop
writing each key to a file silently wrote 0-byte files.

A literal single-quoted path keeps the escape: `'{.data.tls\.key}'`.
