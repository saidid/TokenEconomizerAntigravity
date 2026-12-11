---
name: te-config
description: >-
  Show or change TokenEconomizer settings (microskills, loopguard, repomap,
  thresholds) for this repository or globally. Use when the user asks to configure,
  enable, disable, or tune TokenEconomizer, or runs /te-config.
---

# TokenEconomizer: Config

Run the command for your shell from the repository root.

- Default action: `config show`
- To update settings when the user asks: `config set KEY=VALUE ...` or `config unset KEY ...`
- Add `--global` only if the user explicitly asks to apply the setting across all repositories.

## Windows PowerShell

```powershell
$root = if ($env:TOKENECONOMIZER_HOME) { $env:TOKENECONOMIZER_HOME } else { Join-Path $HOME '.tokeneconomizer' }
$meta = Join-Path $root 'bin\te.json'
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
if (Test-Path -LiteralPath $meta -PathType Leaf) {
    $launcher = Get-Content -LiteralPath $meta -Encoding UTF8 -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
    & $launcher.python -X utf8 $launcher.bootstrap cli --host antigravity --cwd (Get-Location).Path config show
} else {
    $cmd = @(
        (Join-Path (Get-Location).Path '.agents\plugins\tokeneconomizer\scripts\te.cmd'),
        (Join-Path $HOME '.gemini\config\plugins\tokeneconomizer\scripts\te.cmd')
    ) | Where-Object { Test-Path -LiteralPath $_ -PathType Leaf } | Select-Object -First 1
    if (-not $cmd) {
        throw "Missing $meta and plugin te.cmd. Start a new Antigravity session in this repository or run /te-doctor."
    }
    & $cmd --host antigravity --cwd (Get-Location).Path config show
}
```

## Bash or sh

```sh
TE_BIN="${TOKENECONOMIZER_HOME:-$HOME/.tokeneconomizer}/bin/te"
if [ -x "$TE_BIN" ]; then
  "$TE_BIN" --host antigravity --cwd "$(pwd)" config show
elif [ -x ".agents/plugins/tokeneconomizer/scripts/te" ]; then
  ".agents/plugins/tokeneconomizer/scripts/te" --host antigravity --cwd "$(pwd)" config show
elif [ -x "$HOME/.gemini/config/plugins/tokeneconomizer/scripts/te" ]; then
  "$HOME/.gemini/config/plugins/tokeneconomizer/scripts/te" --host antigravity --cwd "$(pwd)" config show
else
  echo "TokenEconomizer is not initialized yet. Start a new session or run /te-doctor." >&2
  exit 1
fi
```

Show the output verbatim in a code block; if a setting is rejected, explain why in one sentence. Never change settings unless the user asked to change them.
