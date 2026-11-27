# Manifest cases

Each subdirectory is one Manifest scenario. Copy that folder’s contents to the root of a Git repository (so `Manifest.yml` sits at the repository root), or point an application at a branch that uses that layout.

| Case | What it shows |
| --- | --- |
| [packages](packages/) | Present, absent, and pinned packages |
| [package-updates-inventory](package-updates-inventory/) | Inventory only (`mode: report`) |
| [package-updates-auto](package-updates-auto/) | Full upgrades (`mode: auto`) on a schedule |
| [package-updates-constraints](package-updates-constraints/) | `mode: auto` limited to named packages |
| [files](files/) | File from the repo with mode, owner, and a package requirement |
| [commands](commands/) | Command with asserts |
| [services](services/) | systemd service |
| [docker-engine](docker-engine/) | Apt repository, packages, and the docker service |
| [brew-tap](brew-tap/) | Homebrew tap and formula |
| [deploy-slot](deploy-slot/) | Delayed activation of a new checkout |
| [include](include/) | Root Manifest that includes another file |
| [configmap](configmap/) | `configMaps` content written as files |

The root [Manifest.yml](../Manifest.yml) is the small demo used with the local Plumb stack.
