Consider reading `Overview: Nest` first.

# Key Concepts
Dargon is a multiprocess application with four client-side bundles: `core`, `client`, `trinket`, and `nest`. 

`core` contains the headless Dargon Daemon, `cored`. `cored` is spawned by `nestd` via `init.json` startup script. `cored` handles building modifications and spawning `trinket-proxy` when it detects running games.

`trinket` handles process injection. `trinket-proxy` is a C# application that injects `trinket-dim`, a C++ application, into the memory of target games. `trinket-dim` handles low-level operations (e.g. filesystem redirection) and loads `trinket-managed`, a C# application.

`client` contains `dargon-client`, which handles importing modifications into a format that `cored` can understand.

`nest` is described in `Overview: Nest`.

# Core Application Loop
1. `nestd` spawns `cored`.
2. `cored` watches for target game processes.
3. `cored` detects a new game process and spawns `trinket-proxy`.
4. `trinket-proxy` injects `trinket-dim` into target processes.
5. `trinket-dim` starts the CLR and loads `trinket-managed`.