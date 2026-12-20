# Sub-agents and commits; Git Bash on Windows gotchas

- A PreToolUse hook can deny sub-agents the commit skill's script. Sub-agents can then stage files, but the parent session has to commit and push.
- Heredoc `\n` inside a Python edit script run from Git Bash collapses into real newlines. Write the text to a file with a quoted heredoc (`<<'EOF'`) and read it from Python.
- A UNC path such as `r"\\192.168.x.x\share"` needs forward slashes (`//host/share`) in Python launched from Git Bash.
- `/tmp` in Git Bash is a different directory from `/tmp` as seen by Windows Python.
