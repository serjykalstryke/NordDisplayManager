# Nord Display Manager

**Authentication and graphical session management for NordOS.**

Nord Display Manager is the system component responsible for
connecting authenticated users to their graphical computing
environment.

## Responsibilities

- Graphical login.
- Local account authentication.
- Session selection and startup.
- Live-system and appliance session integration.
- Coordination with Nord Compositor.
- Reliable session lifecycle management.

The existing implementation uses PAM and starts Wayland sessions.

## Design direction

Nord Display Manager will adopt the shared Nord SoftGlass
design language and participate in continuous graphical
transitions between startup, authentication and the desktop.

The NordOS login, lock-screen and screensaver experiences
should feel like parts of one coherent environment.

Authentication policy and privileged account operations
must remain separate from graphical presentation.

## Development status

The current implementation originates from Cutefish Display
Manager and retains its executable names, systemd service,
greeter account and configuration paths.

Native Nord session integration and independent service
identities remain migration objectives.

## Roadmap

- Establish native Nord service and session identities.
- Integrate Nord authentication and account interfaces.
- Coordinate login presentation with Nord Compositor.
- Implement the approved SoftGlass authentication experience.
- Validate startup, shutdown, restart and recovery.
- Support general-purpose and dedicated appliance sessions.

## Existing implementation reference

The following documentation describes the inherited
implementation. Commands, executable names, screenshots,
dependencies and installation paths have not yet been
fully migrated to Nord identities.

Use an isolated development environment when testing
system integration or installation instructions.


The Cutefish display manager. It runs the login screen and starts the Wayland
session the user picks.

## Dependencies

The base library of [cutefish-toolkit](https://github.com/cutefishos/cutefish-toolkit)
and PAM; `cutefish-compositor` at runtime. GoogleTest for the tests.

## Build

```shell
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build
sudo cmake --install build
```

A source install needs the login screen's user once:

```shell
sudo adduser --system --group --home /var/lib/cutefish-greeter cutefish-greeter
```

## Enable

```shell
sudo systemctl disable sddm
sudo systemctl enable cutefish-dm
```

To log a user in without a password once per boot, as a live system does,
add to `/etc/cutefish-dm.conf`:

```ini
[Autologin]
User=cutefish
# Optional; the default session otherwise.
Session=cutefish-wayland
# Optional: log the user in again whenever the session ends, unless it ended
# within five seconds of being shown.
Relogin=true
```

## Tests

```shell
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

## Related Nord projects

- [NordOS](https://github.com/serjykalstryke/NordOS)
- [Nord Toolkit](https://github.com/serjykalstryke/NordToolkit)
- [Nord Framework](https://github.com/serjykalstryke/NordFramework)

Original upstream history, copyright notices and
applicable licensing requirements are retained.
