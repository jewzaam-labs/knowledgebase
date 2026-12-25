# Windows 11 Home and PowerShell 5.1 Facts

Tested on a Windows 11 Home laptop.

## Windows 11 Home

- No Windows Sandbox, no Hyper-V, and no RDP server.
- `conhost.exe --headless <cmd>` runs a console program with no window. A Task
  Scheduler action using `powershell -WindowStyle Hidden` still flashes a
  console.
- `whisper-cli.exe` exits with `0xC0000135` on a fresh Windows until the Visual
  C++ runtime is installed (winget `Microsoft.VCRedist.2015+.x64`).
- Sysinternals Autologon stores the password as an encrypted LSA secret.
  Windows Hello-only sign-in (`DevicePasswordLessBuildVersion=2`) must be set to
  0 for automatic sign-in (community sources, not an official page).

## whisper.cpp on Windows

- Prebuilt Windows binaries come with the numbered `b<NNNN>` releases;
  version-tagged releases can carry no assets.
- The `base.en` model is about 141 MB and transcribed 23 s of speech in 7 to 15
  s on a laptop CPU.

## PowerShell 5.1 behaviors

- `Process.ExitCode` is empty after `WaitForExit(ms)` unless the `Handle`
  property was touched first.
- git's stderr output (CRLF warnings) aborts a script under
  `$ErrorActionPreference = 'Stop'`.
- `-match` is case-insensitive.
- `Set-Content -Encoding utf8` writes a BOM.
- A function named `r` is shadowed by the `Invoke-History` alias.

## Process lookups under load

A PowerShell `Get-CimInstance Win32_Process` lookup (used to read a process
start time or owner) can take longer than 15 s on a 2-core machine under test
load. Treat a timeout as "unknown", not "process gone".

## Git Bash (MSYS2) argument conversion

- Git Bash rewrites command-line arguments that look like POSIX paths before a native Windows program sees them. `openssl req -subj "/CN=host"` arrives as `C:/Program Files/Git/CN=host`, and openssl fails with "subject name is expected to be in the format /type0=value0...". Set `MSYS_NO_PATHCONV=1` and `MSYS2_ARG_CONV_EXCL='*'` in the script (harmless on Linux) or write `//CN=host`.
- `curl.exe` shipped with Windows uses Schannel: `--cacert` with a private CA can still fail with exit 60. Verify such certificates with openssl (`openssl s_client -CAfile ...`) or Node `https.get({ ca })` instead.
- Python on Windows writing files in text mode produces CRLF line endings, which fail prettier's check in repos that expect LF; open with `newline='\n'` or re-run the formatter.

## Commit helpers that stage tracked files only

A commit tool that stages with `git add $(git status --short | grep -v '^??')` silently leaves new (untracked) files out of the commit; observed as a module imported by the PR missing from it. Stage new files by explicit path.
