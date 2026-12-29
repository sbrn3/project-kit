---
name: dev
description: Run, preview, or screenshot the app, or stop its dev/test processes when the user explicitly asks.
version: 2.0.0
disable-model-invocation: true
---

# Run the app

Use synthetic data only. Never show or upload real user data or secrets.

- **On a device, emulator, or shared target:** follow `docs/agents/device.md` if present.
  Start your own server; don't reuse one you found running. Only the orchestrator and its
  checker use a shared test target.
- **Local preview:** run the dev command from `AGENTS.md`. Note which platform features are
  missing or faked in a local preview.
- **Speed:** a debug build is slower than a release build. Find a slowdown there, but
  confirm the fix on a release build when relevant.
- **Logic bugs:** use a failing test or a focused benchmark first. It is faster than running
  the full app.

Report the target, the address, and how to stop what you started. Stop it when you are done.

# Stop processes

Stopping processes you didn't start is destructive. Do it only when the user explicitly asks.

1. List matching processes from this repository (e.g. Windows PowerShell:
   `Get-CimInstance Win32_Process -Filter "Name='node.exe'"` with ProcessId and CommandLine;
   macOS/Linux: `ps aux | grep <name>` or `pgrep -af <name>` — adjust the process name for
   your stack). Don't print environment values.
2. Pick out the ones running from this repository. Another worktree's server may belong to
   another session, so check the Build queue's lock lines first if the repo uses one. If the
   user said "all", state the count and what they are before stopping them.
3. Stop by exact PID only (`Stop-Process -Id <pid> -Force` on Windows, `kill <pid>` on
   POSIX).
4. List again, and report what stopped and what remains.
