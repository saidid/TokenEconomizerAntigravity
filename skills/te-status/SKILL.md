---
name: te-status
description: >-
  Show what TokenEconomizer has learned for this repository, loop-guard status,
  and session token costs. Use when the user asks about TokenEconomizer status,
  savings, session usage, or runs /te-status.
---

# TokenEconomizer: Status

Run the command for your shell from the repository root. Pass `--explain` if the user wants an explanation of the current settings and saved learning state, or `--json` if they want JSON output.

## Windows PowerShell

```powershell
$root = if ($env:TOKENECONOMIZER_HOME) { $env:TOKENECONOMIZER_HOME } else { Join-Path $HOME '.tokeneconomizer' }
$meta = Join-Path $root 'bin\te.json'
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
if (Test-Path -LiteralPath $meta -PathType Leaf) {
    $launcher = Get-Content -LiteralPath $meta -Encoding UTF8 -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
    & $launcher.python -X utf8 $launcher.bootstrap cli --host antigravity --cwd (Get-Location).Path status
} else {
    $cmd = @(
        (Join-Path (Get-Location).Path '.agents\plugins\tokeneconomizer\scripts\te.cmd'),
        (Join-Path $HOME '.gemini\config\plugins\tokeneconomizer\scripts\te.cmd')
    ) | Where-Object { Test-Path -LiteralPath $_ -PathType Leaf } | Select-Object -First 1
    if (-not $cmd) {
        throw "Missing $meta and plugin te.cmd. Start a new Antigravity session in this repository or run /te-doctor."
    }
    & $cmd --host antigravity --cwd (Get-Location).Path status
}
```

## Bash or sh

```sh
TE_BIN="${TOKENECONOMIZER_HOME:-$HOME/.tokeneconomizer}/bin/te"
if [ -x "$TE_BIN" ]; then
  "$TE_BIN" --host antigravity --cwd "$(pwd)" status
elif [ -x ".agents/plugins/tokeneconomizer/scripts/te" ]; then
  ".agents/plugins/tokeneconomizer/scripts/te" --host antigravity --cwd "$(pwd)" status
elif [ -x "$HOME/.gemini/config/plugins/tokeneconomizer/scripts/te" ]; then
  "$HOME/.gemini/config/plugins/tokeneconomizer/scripts/te" --host antigravity --cwd "$(pwd)" status
else
  echo "TokenEconomizer is not initialized yet. Start a new session or run /te-doctor." >&2
  exit 1
fi
```

Show the output verbatim in a code block. Add nothing unless it contains a warning; if there is a warning, explain it in one sentence. This command reads only TokenEconomizer's local state and makes no model calls.
