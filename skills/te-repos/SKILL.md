---
name: te-repos
description: >-
  List every repository TokenEconomizer tracks state for, or migrate and merge
  repository state directories. Use when the user asks which repositories are
  tracked, asks to merge/migrate repo state, or runs /te-repos.
---

# TokenEconomizer: Repositories

Run the command for your shell from the repository root.

- Default action: `repos list` (pass `--json` if requested).
- Only run `repos migrate` or `repos merge <KEY> [INTO]` if the user explicitly asks to migrate or merge state.

## Windows PowerShell

```powershell
$root = if ($env:TOKENECONOMIZER_HOME) { $env:TOKENECONOMIZER_HOME } else { Join-Path $HOME '.tokeneconomizer' }
$meta = Join-Path $root 'bin\te.json'
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
if (Test-Path -LiteralPath $meta -PathType Leaf) {
    $launcher = Get-Content -LiteralPath $meta -Encoding UTF8 -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
    & $launcher.python -X utf8 $launcher.bootstrap cli --host antigravity --cwd (Get-Location).Path repos list
} else {
    $cmd = @(
        (Join-Path (Get-Location).Path '.agents\plugins\tokeneconomizer\scripts\te.cmd'),
        (Join-Path $HOME '.gemini\config\plugins\tokeneconomizer\scripts\te.cmd')
    ) | Where-Object { Test-Path -LiteralPath $_ -PathType Leaf } | Select-Object -First 1
    if (-not $cmd) {
        throw "Missing $meta and plugin te.cmd. Start a new Antigravity session in this repository or run /te-doctor."
    }
    & $cmd --host antigravity --cwd (Get-Location).Path repos list
}
```

## Bash or sh

```sh
TE_BIN="${TOKENECONOMIZER_HOME:-$HOME/.tokeneconomizer}/bin/te"
if [ -x "$TE_BIN" ]; then
  "$TE_BIN" --host antigravity --cwd "$(pwd)" repos list
elif [ -x ".agents/plugins/tokeneconomizer/scripts/te" ]; then
  ".agents/plugins/tokeneconomizer/scripts/te" --host antigravity --cwd "$(pwd)" repos list
elif [ -x "$HOME/.gemini/config/plugins/tokeneconomizer/scripts/te" ]; then
  "$HOME/.gemini/config/plugins/tokeneconomizer/scripts/te" --host antigravity --cwd "$(pwd)" repos list
else
  echo "TokenEconomizer is not initialized yet. Start a new session or run /te-doctor." >&2
  exit 1
fi
```

Show the output verbatim in a code block. `repos list` is read-only; `repos merge` keeps the old directory under `~/.tokeneconomizer/merged/`.
