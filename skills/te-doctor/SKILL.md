---
name: te-doctor
description: >-
  Diagnose TokenEconomizer installation, Python 3.10+ availability, state root
  writability, repository identification, and errors.log. Use when troubleshooting
  TokenEconomizer or when the user runs /te-doctor.
---

# TokenEconomizer: Doctor

Run the command for your shell from the repository root to verify that Python >= 3.10, `~/.tokeneconomizer`, Antigravity hooks, and repository tracking are healthy.

## Windows PowerShell

```powershell
$root = if ($env:TOKENECONOMIZER_HOME) { $env:TOKENECONOMIZER_HOME } else { Join-Path $HOME '.tokeneconomizer' }
$meta = Join-Path $root 'bin\te.json'
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
if (Test-Path -LiteralPath $meta -PathType Leaf) {
    $launcher = Get-Content -LiteralPath $meta -Encoding UTF8 -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
    & $launcher.python -X utf8 $launcher.bootstrap cli --host antigravity --cwd (Get-Location).Path doctor
} else {
    $cmd = @(
        (Join-Path (Get-Location).Path '.agents\plugins\tokeneconomizer\scripts\te.cmd'),
        (Join-Path $HOME '.gemini\config\plugins\tokeneconomizer\scripts\te.cmd')
    ) | Where-Object { Test-Path -LiteralPath $_ -PathType Leaf } | Select-Object -First 1
    if (-not $cmd) {
        throw "Missing $meta and plugin te.cmd. Verify TokenEconomizer is installed and enabled in Antigravity Customizations."
    }
    & $cmd --host antigravity --cwd (Get-Location).Path doctor
}
```

## Bash or sh

```sh
TE_BIN="${TOKENECONOMIZER_HOME:-$HOME/.tokeneconomizer}/bin/te"
if [ -x "$TE_BIN" ]; then
  "$TE_BIN" --host antigravity --cwd "$(pwd)" doctor
elif [ -x ".agents/plugins/tokeneconomizer/scripts/te" ]; then
  ".agents/plugins/tokeneconomizer/scripts/te" --host antigravity --cwd "$(pwd)" doctor
elif [ -x "$HOME/.gemini/config/plugins/tokeneconomizer/scripts/te" ]; then
  "$HOME/.gemini/config/plugins/tokeneconomizer/scripts/te" --host antigravity --cwd "$(pwd)" doctor
else
  echo "TokenEconomizer is not initialized yet. Verify the plugin is installed and enabled." >&2
  exit 1
fi
```

Show the output verbatim in a code block and highlight any errors or non-writable paths found.
