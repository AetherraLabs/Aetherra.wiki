# First Launch

Complete [Installation](https://github.com/AetherraLabs/Aetherra/wiki/Installation), then open a disposable PowerShell 7.5+ terminal at the checkout. Activate its environment and retain the provisioned model cache path:

```powershell
. .venv/Scripts/Activate.ps1
$env:HF_HOME = Join-Path (Get-Location) '.aetherra/model-cache'
python tools/alpha_boot_validation.py
python -m Aetherra.integration_validation
```

Require the four boot-contract checks and five integration-contract checks to pass. These commands validate contracts; they do not start a full runtime or prove long-running health.

## Prepare the profile and start Aetherra

Follow the pinned [disposable-profile setup](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_OPERATOR_RUNBOOK.md#start-the-full-runtime-in-a-disposable-profile) in that same terminal. It establishes `$alphaRepo`, `$alphaPython`, `$alphaProfile`, scoped state paths, strict settings and `launcher.json`. Do not skip the policy/profile setup or reuse a personal profile for this exercise.

After confirming the requested ports are free, use its normal entry point:

```powershell
Push-Location $alphaProfile
& $alphaPython (Join-Path $alphaRepo 'aetherra_os_launcher.py') --mode full --no-gui --config (Join-Path $alphaProfile 'launcher.json')
Pop-Location
```

Running from the profile directory keeps relative databases and logs out of the source checkout. `--mode full` starts the real full launcher; the `test` policy profile used by the runbook is not the launcher's mock mode. `--no-gui` lets the React Observatory run separately.

The baseline procedure exercises no-provider behavior. A fallback reply is not a live-model pass. Consciousness observation and checkpoint persistence are separate opt-ins; see [Configuration](https://github.com/AetherraLabs/Aetherra/wiki/Configuration) and [State Continuity](https://github.com/AetherraLabs/Aetherra/wiki/State-Continuity).

## Open the Observatory

In another terminal, from the checkout:

```powershell
Set-Location Aetherra/lyrixa/gui
npm.cmd run dev -- --host 127.0.0.1 --port 3000 --strictPort
```

Open `http://127.0.0.1:3000/`. The default Vite proxy sends `/api` requests to the Hub on port 3001. If you change ports, update the Hub and proxy together using the runbook's alternate-port procedure.

Inspect actual JSON readiness and the displayed subsystem state. Press Ctrl+C once in the launcher terminal for orderly shutdown, confirm process exit and listener closure, and leave the UI running to observe unavailable state. The known Homeostasis teardown diagnostic is described in [Known Issues](https://github.com/AetherraLabs/Aetherra/wiki/Known-Issues); a zero exit alone is not an error-free shutdown claim.

## Source references

- [Operator runbook](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_OPERATOR_RUNBOOK.md)
- [Boot validation](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/tools/alpha_boot_validation.py)
- [Integration validation](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/integration_validation.py)
- [Vite proxy configuration](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/lyrixa/gui/vite.config.ts)
