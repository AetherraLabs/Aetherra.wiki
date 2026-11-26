# Installation

Use a new directory and environment. The following selects the released-main source reviewed by this wiki: `56623003675bc99f9e3dfadf15b6254beb183b59` (`v0.5.0-beta.22`). Read [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) first. These are installation instructions, not a claim that a fresh Python install was rerun during the wiki update.

## Source and Python environment

Run in PowerShell 7.5 or newer:

```powershell
$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $true
git clone https://github.com/AetherraLabs/Aetherra.git Aetherra-alpha
Set-Location Aetherra-alpha
git checkout --detach 56623003675bc99f9e3dfadf15b6254beb183b59
py -3.13 -m venv .venv
$alphaPython = (Resolve-Path .venv/Scripts/python.exe).Path
& $alphaPython -m pip install pip==26.3
& $alphaPython -m pip install -r requirements.lock
& $alphaPython -m pip check
& $alphaPython tools/enforce_lock_sync.py --lock requirements.lock
```

Stop if any command fails. Require no broken requirements and an exact lock match. Confirm `include-system-site-packages = false` in `.venv/pyvenv.cfg`. Do not repair a shared environment in place or install optional extras into this graph without a separate review.

## Retrieval model

Provision the pinned model while network access is available:

```powershell
$env:HF_HOME = Join-Path (Get-Location) '.aetherra/model-cache'
@'
from sentence_transformers import SentenceTransformer
from Aetherra.aetherra_core.memory.chat_retrieval import MODEL, REVISION
SentenceTransformer(MODEL, revision=REVISION, device="cpu", trust_remote_code=False)
'@ | & $alphaPython -
```

Keep that absolute cache path in runtime shells. This download does not configure a text-generation provider.

## Runtime Observatory

Use Node 22.18.0:

```powershell
Push-Location Aetherra/lyrixa/gui
npm.cmd ci --ignore-scripts --no-audit
npm.cmd audit --audit-level=low
npm.cmd test
npm.cmd run build
npm.cmd run lint
Pop-Location
```

This is Aetherra's runtime UI. The company website is maintained separately in Aetherra-Website.

For the Python vulnerability audit, follow the [installation guide's separate audit environment](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/DESKTOP_INSTALLATION.md#regenerate-and-verify-the-lock). An audit is dated evidence; do not reinterpret an old zero-finding result as a current result. Keep package locks and release signing intact when resolving failures.

Continue to [Configuration](https://github.com/AetherraLabs/Aetherra/wiki/Configuration) and [First Launch](https://github.com/AetherraLabs/Aetherra/wiki/First-Launch). The source installation guide retains older verified checkout examples; the revision above is the newer source selected for this wiki, with verification limits recorded separately.

## Source references

- [Installation procedure and dependency constraints](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/DESKTOP_INSTALLATION.md)
- [Python lock](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/requirements.lock)
- [GUI package commands](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/lyrixa/gui/package.json)
- [Release beta.22](https://github.com/AetherraLabs/Aetherra/releases/tag/v0.5.0-beta.22)
