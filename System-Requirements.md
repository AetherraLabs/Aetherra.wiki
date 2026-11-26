# System Requirements

The supported desktop alpha profile is a source checkout with the React Runtime Observatory.

| Component | Documented profile |
| --- | --- |
| Operating system | Windows x64 |
| Python | 3.13; recorded local verification used 3.13.7 |
| Node.js | 22.18.0 |
| Shell | PowerShell 7.5 or newer |
| Source control | Git |
| Python packages | `requirements.lock` in an isolated virtual environment |
| GUI packages | `Aetherra/lyrixa/gui/package-lock.json` installed with `npm ci` |
| Retrieval model | Pinned model and revision from `chat_retrieval.py`, provisioned before offline use |

The Windows lock includes the source runtime and quality tools. `requirements-ci.lock` is a separate Ubuntu/Python 3.11 graph; do not substitute it for the desktop lock.

Optional Qt interfaces, quantum packages, additional plugin graphs, wheel-only installation and other platforms require separate verification. A model cache is distinct from the configured text-generation provider. No minimum RAM, GPU or storage performance benchmark is established by the installation evidence.

See [Installation](https://github.com/AetherraLabs/Aetherra/wiki/Installation) and [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence). The latest local merge verification reused the supported Python environment; it did not claim another fresh Python installation.

## Source references

- [Windows installation and dependency scope](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/DESKTOP_INSTALLATION.md)
- [Pinned retrieval implementation](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/aetherra_core/memory/chat_retrieval.py)
- [Desktop installation workflow](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/.github/workflows/desktop-install.yml)
