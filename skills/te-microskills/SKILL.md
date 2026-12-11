---
name: te-microskills
description: >-
  Show the repository micro-skills (facts) TokenEconomizer learned and injects at
  session start, or forget/unforget specific facts by ID. Use when the user asks
  what TokenEconomizer learned, asks to forget a fact, or runs /te-microskills.
---

# TokenEconomizer: Micro-Skills

Run the command for your shell from the repository root.

- Default action: `microskills` (shows injected facts, candidate facts, and forgotten facts).
- If the user asks to forget or bring back specific fact IDs: `microskills forget <ID...>` or `microskills unforget <ID...>`. Never run `forget` or `unforget` unless the user asked.

## Windows PowerShell

```powershell
$root = if ($env:TOKENECONOMIZER_HOME) { $env:TOKENECONOMIZER_HOME } else { Join-Path $HOME '.tokeneconomizer' }
$meta = Join-Path $root 'bin\te.json'
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
if (Test-Path -LiteralPath $meta -PathType Leaf) {
    $launcher = Get-Content -LiteralPath $meta -Encoding UTF8 -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
    & $launcher.python -X utf8 $launcher.bootstrap cli --host antigravity --cwd (Get-Location).Path microskills
} else {
    $cmd = @(
        (Join-Path (Get-Location).Path '.agents\plugins\tokeneconomizer\scripts\te.cmd'),
        (Join-Path $HOME '.gemini\config\plugins\tokeneconomizer\scripts\te.cmd')
    ) | Where-Object { Test-Path -LiteralPath $_ -PathType Leaf } | Select-Object -First 1
    if (-not $cmd) {
        throw "Missing $meta and plugin te.cmd. Start a new Antigravity session in this repository or run /te-doctor."
    }
    & $cmd --host antigravity --cwd (Get-Location).Path microskills
}
```

## Bash or sh

```sh
TE_BIN="${TOKENECONOMIZER_HOME:-$HOME/.tokeneconomizer}/bin/te"
if [ -x "$TE_BIN" ]; then
  "$TE_BIN" --host antigravity --cwd "$(pwd)" microskills
elif [ -x ".agents/plugins/tokeneconomizer/scripts/te" ]; then
  ".agents/plugins/tokeneconomizer/scripts/te" --host antigravity --cwd "$(pwd)" microskills
elif [ -x "$HOME/.gemini/config/plugins/tokeneconomizer/scripts/te" ]; then
  "$HOME/.gemini/config/plugins/tokeneconomizer/scripts/te" --host antigravity --cwd "$(pwd)" microskills
else
  echo "TokenEconomizer is not initialized yet. Start a new session or run /te-doctor." >&2
  exit 1
fi
```

Show the output verbatim in a code block with minimal commentary. This command reads and updates only TokenEconomizer's local state under `~/.tokeneconomizer` and makes no model calls.
