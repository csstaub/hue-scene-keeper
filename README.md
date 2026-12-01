# hue-scene-keeper

A small daemon that keeps your Philips Hue rooms in their **Natural Light** smart scene.

When a light comes on, the daemon activates that room's Natural Light smart
scene. The trigger can be the app, a wall switch, a motion sensor, or mains power
returning after a cut. The scene is left *active*. The bridge then carries the
room through the rest of the day's color-temperature transitions on its own. The
daemon does nothing more.

Single static Go binary. No runtime dependencies. Runs on macOS, Linux, and a
Raspberry Pi.

## Why

Hue's per-lamp power-on behavior can pin a fixed brightness and color. It cannot
follow a schedule. A lamp that comes back at 23:00 gets the same cold daylight
value as one that comes back at 09:00. This daemon closes that gap. It hands the
job to the smart scene the Hue app already builds for you.

## Install

On macOS, build an installer and run it. It puts the binary in `/usr/local/bin`,
installs a launchd agent, and starts it:

```sh
git clone <this repo> && cd hue-scene-keeper
go tool mage pkg:build    # dist/hue-scene-keeper-<version>.pkg
open dist/*.pkg           # or: go tool mage pkg:install
```

The `.pkg` is unsigned, so Gatekeeper refuses a double-click. Right-click it and
choose Open, or install from the command line with `go tool mage pkg:install`.
`go tool mage pkg:uninstall` removes everything it installed. Your config and
credentials stay.

Or just build the binary, on any platform:

```sh
go tool mage go:build     # or: go tool mage go:dist   for all platforms
go tool mage go:install   # sudo-copies it to /usr/local/bin/hue-scene-keeper
```

Run `go:install` as yourself, not under `sudo`. It compiles as you and asks for
`sudo` only for the copy into `/usr/local/bin`. Running the whole target as root
runs the compiler as root too. That leaves root-owned entries in your build and
module caches, and every later build you make as yourself then fails.

## Setup

```sh
# 1. Pair with the bridge. Press its round link button when prompted.
hue-scene-keeper auth

# 2. Check every room has a Natural Light smart scene.
hue-scene-keeper list

# 3. Watch what it would do, without touching a light.
#    Stop the installed service first, if you have one. A dry run only
#    promises that *this* process touches nothing.
hue-scene-keeper status
hue-scene-keeper stop
hue-scene-keeper run --dry-run

# 4. Run it for real.
hue-scene-keeper run
```

`auth` writes an application key and the bridge's pinned TLS key to
`~/.local/state/hue-scene-keeper/credentials.json`. Mode 0600, written via a
temporary file and a rename.

Replace or factory-reset the bridge and its certificate changes, so the pin
refuses to connect. Re-pair with `hue-scene-keeper auth --reset-pin`.

If `list` reports `scene: NONE` for a room, that room has no Natural Light smart
scene. Create one in the Hue app. The daemon will not invent a substitute.

## Configuration

Optional. Copy [`config.example.yaml`](config.example.yaml) to
`~/.config/hue-scene-keeper/config.yaml`. The defaults work without a file. Every
key in the example is commented out at its default, so uncomment only what you
want to change. A key you never write keeps following the daemon's default,
including after an upgrade that moves it.

One exception to "without a file". The systemd unit names its config path
explicitly, so a Linux service install does need the file to exist. `go tool mage
installConfig` creates it. See [Running as a service](#running-as-a-service).

```yaml
scene_name: "Natural Light"     # localized by the Hue app; `list` shows yours

exclude:
  rooms:  ["Bedroom"]           # never recalled at all
  lights: ["Night Stand Left"]  # never *trigger* a recall

enforce:
  groups: ["Downstairs"]        # re-applied every 15m, while every light is on
```

### What "excluded" means

The two lists do different things, and the difference matters:

| | Effect |
|---|---|
| `exclude.rooms` | The room or zone is **never recalled**, and an excluded room **cedes its lights** to any zone that holds them. |
| `exclude.lights` | The light **never triggers** a recall. It is still turned on by a recall another light in its room caused. |

Exclude a night stand lamp and switching it on at 2am will not light up the whole
bedroom. It does *not* keep the lamp off when you switch on the ceiling light.
That recall lights the whole room, night stand included. To leave a room entirely
alone, put it in `exclude.rooms`. Check that no zone overlaps it first. Ceded
lights fall to their zones, so exclude those zones too.

### Carving a light out of a room

The ceding rule is how you manage *part* of a room. Say the bedroom has a ceiling
light that should recall Natural Light, and a night light that should only ever
be touched by hand:

1. In the Hue app, make a zone holding just the ceiling light. Give it a Natural
   Light scene.
2. Exclude the room: `exclude.rooms: ["Bedroom"]`.

The room's exclusion hands the ceiling light to the zone. Switching it on recalls
the *zone's* scene, which does not include the night light. The night light now
belongs to no group at all. It never triggers anything, and no recall ever
touches it. `resolve <light>` shows exactly this reasoning per light.

### Keeping a room in its scene

Everything above reacts to a light coming on. `enforce` is for the rest of the
day: a room or zone that other automations, or people, keep nudging off the
scene is put back into it on a timer.

```yaml
enforce:
  interval: 15m
  groups: ["Downstairs", "Kitchen"]
```

One rule makes this safe to leave running: **enforcement only ever happens while
every light in the group is on.** A recall turns on every light in the group, and
enforcement must never switch on a light somebody turned off. A group with one
light off is left exactly as it is until the next tick, and that includes lights
in `exclude.lights`. So enforce the group whose lights go on and off together.
The scene is the one a switch-on would recall, so `smart_scene_overrides` applies
here too. A group that is also in `exclude.rooms` is never recalled; the daemon
warns about the contradiction and the exclusion wins.

The check runs when the recall is about to go out, not when the timer fires. The
first tick comes one full interval after start, so a restart never restyles a
room. `list` marks enforced groups, and `resolve <light>` says when a light's
group is on the timer.

## Commands

| Command | Purpose |
|---|---|
| `run` | The daemon. This is the default. |
| `start` / `stop` / `restart` | Start, stop, or restart the installed service through launchd or systemd. |
| `status` | Whether that service is running, and whether it comes back on its own. |
| `auth` | Pair with the bridge via its link button. |
| `discover` | List bridges found on the network. |
| `list` | Rooms, zones, lights, and the smart scene each maps to. `--json` for raw output. |
| `resolve <light>` | Explain exactly what would happen for one light, and why. |

Useful flags: `--dry-run`, `--address`, `--config`, `--log-format=json`,
`--log-level=debug`, `--log-file`. Debug logging is also a config setting
(`log.level: debug`), which is the easier half when the daemon is started by
launchd or systemd rather than by hand; an explicit `--log-level` wins over it.
Flags work either side of the subcommand, so `run --dry-run` and `--dry-run run`
are equivalent. An unrecognized flag or stray argument is an error, not silently
ignored.

## Running as a service

**Linux (systemd)**. Pair *before* starting the service. Do it as the service
user, with the same `--state` path the unit uses. The unit passes its paths
explicitly so the two cannot drift apart:

```sh
go tool mage installConfig    # writes /etc/hue-scene-keeper/config.yaml
sudo useradd --system --home-dir /var/lib/hue-scene-keeper --shell /usr/sbin/nologin hue
sudo install -d -o hue -g hue -m0700 /var/lib/hue-scene-keeper
sudo install -m0644 deploy/hue-scene-keeper.service /etc/systemd/system/

sudo -u hue /usr/local/bin/hue-scene-keeper \
    --state /var/lib/hue-scene-keeper/credentials.json auth

sudo systemctl daemon-reload
sudo systemctl enable --now hue-scene-keeper
journalctl -u hue-scene-keeper -f
```

`installConfig` is not optional here, and skipping it is easy to miss. The unit
passes `--config /etc/hue-scene-keeper/config.yaml`, and a `--config` you give
explicitly must exist. Pointing it at a missing file is an error, not a quiet
fall back to the defaults. That is what catches a typo in a path you typed
yourself. So the file has to be there even though its contents are optional.

What it writes is entirely comments. It selects nothing, so every default stays
the daemon's to change in a later version, and it carries the version and install
date at the top. It never overwrites a file that already exists, so re-running it
on an upgrade is safe. Delete that file later and the unit fails at startup the
same way it does with no credentials. Same cure: `systemctl reset-failed`, below.

**macOS (launchd)**. `go tool mage pkg:build` does all of this for you. Do it by
hand only if you would rather not install a package:

```sh
cp deploy/dev.staub.hue-scene-keeper.plist ~/Library/LaunchAgents/
launchctl enable gui/$(id -u)/dev.staub.hue-scene-keeper
launchctl bootstrap gui/$(id -u) \
  ~/Library/LaunchAgents/dev.staub.hue-scene-keeper.plist
tail -F ~/Library/Logs/hue-scene-keeper.log
```

The `enable` line matters, and it has to come first. `hue-scene-keeper stop`
writes the label into launchd's per-user disabled database to keep the agent
stopped across logins. That database outlives the plist, and deleting the file
does not clear it. Bootstrapping a label that is still on it fails with
`Bootstrap failed: 5: Input/output error`, which says nothing about why.
`launchctl print-disabled gui/$(id -u)` lists what is on it.

The plist needs no editing. launchd does not expand variables in
`StandardOutPath`, and an agent's working directory is `/` rather than your home
directory. So the daemon is started through a shell that expands `$HOME` in your
own session. That is what lets one file in `/Library/LaunchAgents` give every
user their own config, credentials, and log.

It runs as **you**, at login. Not as root at boot. That is deliberate. On macOS
15 and later, reaching the local network needs the user's consent, and a process
inside your GUI session can ask for it. A `LaunchDaemon` has no session to ask
in, so it is denied silently. Local network traffic is all this daemon does.

Pairing is the one thing the installer cannot do for you. Until you run
`hue-scene-keeper auth`, `run` exits immediately and launchd retries it every 30
seconds. Once the credentials exist it picks them up on its own, with nothing to
restart.

**That self-recovery is launchd's, not systemd's.** systemd rate-limits
restarts: ten in five minutes. A unit enabled before pairing gives up in under a
minute with `start-request-repeated-too-quickly` and stays failed. That limit
earns its keep. Without it, an unrecoverable error would restart-loop into the
journal forever. But if you enabled the unit first and paired afterward, you
have to clear the counter by hand:

```sh
sudo systemctl reset-failed hue-scene-keeper
sudo systemctl start hue-scene-keeper
```

Pairing before `systemctl enable --now`, as above, avoids this entirely.

### Logs

On Linux there is nothing to configure. The unit logs to the journal, and
`journalctl` already bounds what it keeps.

On macOS the agent writes to `~/Library/Logs/hue-scene-keeper.log`, and the
daemon caps that file itself: `--log-max-mb`, 8 MiB by default. At the cap it
renames the file to `.log.1` and starts a new one. So there is always between one
and two caps' worth of history, never more. That is a size limit, not rotation.
Exactly one old file is kept and nothing older survives. Pass `--log-max-mb=64`
if you would rather keep more.

Use `tail -F`, not `tail -f`. `-f` follows the file's inode. Once the log is
renamed aside it keeps showing you the archive and appears to go quiet.

The same works anywhere else you run the daemon by hand:

```sh
hue-scene-keeper run --log-file /var/log/hue-scene-keeper.log --log-max-mb 32
```

Without `--log-file` the daemon logs to stderr and nothing is capped. That is
what a terminal, systemd, and a shell redirect of your own all want.

### Starting and stopping it

```sh
hue-scene-keeper status   # is anything running in the background?
hue-scene-keeper stop     # stop it, and keep it stopped
hue-scene-keeper start    # start it, and have it come back on its own again
hue-scene-keeper restart  # bounce it, e.g. after editing the config
```

`status` answers the question worth asking before a dry run:

```
service:   launchd agent dev.staub.hue-scene-keeper
plist:     /Library/LaunchAgents/dev.staub.hue-scene-keeper.plist
state:     running (pid 94644)
at login:  starts on its own

A background daemon is recalling scenes right now.
Stop it with `hue-scene-keeper stop` before running with --dry-run.
```

Both drive the platform's own service manager: `launchctl` on macOS, `systemctl`
on Linux. Both echo every command they run. Nothing happens that you could not
have typed yourself. There is no `--dry-run` equivalent here and no pid file. The
manager is the one that knows whether the daemon should be running, and it is the
only thing that can make the answer stick.

`stop` is persistent by design. launchd would otherwise reload the agent at your
next login, and systemd at the next boot. A daemon that quietly returns while you
are testing with `--dry-run` looks exactly like a bug in `--dry-run`. So `stop`
disables the job as well as halting it, and `start` re-enables it.

On Linux the system unit needs root. `start` and `stop` go through `sudo` for you
when you are not already root.

## How it works

```
light turns on  ──▶  light → owner device → room
                     room → smart_scene named "Natural Light"
                     PUT /clip/v2/resource/smart_scene/<id>
                         {"recall": {"action": "activate"}}
```

The daemon holds one long-lived SSE connection to `/eventstream/clip/v2` and acts
on two signals:

- **A light goes off → on.** The everyday case.
- **A device's Zigbee connectivity returns.** This covers the case an off→on edge
  cannot see. When a lamp loses mains power while the bridge stays up, the cached
  state still says "on", and the lamp is on again when it returns. There is no
  edge to detect. Connectivity is the only reliable signal for a power cut.

Connectivity has a floor worth knowing about. A mains cut only triggers a recall
if it lasted long enough for the bridge to mark the lamp unreachable. That takes
about a minute. A shorter cut produces no event at all. Cut a lamp's power for
ten seconds and restore it: the bridge reports the lamp as on and connected the
whole way through. The daemon is told nothing and correctly does nothing. Polling
would not close the gap either. Under that floor the bridge's own picture of the
lamp never changes, so there is nothing to poll for. A cut of two or three
minutes recalls the scene as expected.

### Not chasing its own tail

Recalling a room turns on *every* light in it, and the bridge reports each one as
newly on. Left alone, each of those echoes is a fresh off→on trigger and the
daemon recalls forever.

Three things prevent that:

1. A recall waits for the room to go quiet for `coalesce_window` (300ms) and is
   **deduplicated by room**, so a burst is one recall.
2. After recalling a room, triggers from it are ignored for `recall_cooldown` (5s).
3. A hard floor of 10s between recalls of the same room, which **cannot be
   configured lower**. It is the last line of defense.

The test suite includes a fake bridge that answers a recall by emitting on-events
for every light in the room, then asserts that exactly one recall results. It is
the most important test in the repo. Disable the suppression and it fails
immediately.

### Sharing the house with another automation

`coalesce_window` is an idle gap, not a fixed window. Any further activity on a
room's lights restarts the wait, up to `coalesce_max` (3s). Flipping one switch
sees no further activity and is acted on one gap later, so that stays as
responsive as it sounds.

This matters when something else is writing to the same lights. Think of a
HomeKit or GPS automation turning the house on when you arrive. Those commands
land over several seconds. Without the gap the daemon would style a room on the
first light to come on, and the automation's remaining commands would land on top
of the scene it just applied. Those late commands arrive at lights the scene has
*already turned on*, so they carry no off→on edge and nothing would ever trigger
a correction. The room would sit half-styled until someone touched a switch.
Waiting for quiet means the daemon writes last.

It is not a guarantee. If the other automation leaves gaps longer than
`coalesce_window` between two lights in the same room, the daemon can still act
in the middle of it. Raise `coalesce_window` if you see that, at the cost of some
responsiveness on a manual switch.

If the bridge refuses a recall for a transient reason (429, 503, a timeout), the
recall is retried three times with a growing delay. A refusal it cannot recover
from, such as a deleted scene, is logged once and not repeated.

A periodic enforcement is an ordinary recall that arrived by timer instead of by
switch. It waits for the same quiet gap, respects the same cooldown and floor, and
is sent by the same code. Its echo is harmless by construction: the lights it
lands on are already on, so the bridge reports brightness and color changes, not
off→on edges, and those can only ever defer a recall, never cause one.

### Security

The bridge serves a self-signed certificate, so ordinary chain verification
cannot work. The daemon pins the SHA-256 of the bridge's SubjectPublicKeyInfo on
first contact and fails closed on any later mismatch.

## Development

Builds are driven by [mage](https://magefile.org), pinned in `go.mod` as a tool
dependency. There is nothing to install first.

```sh
go tool mage -l          # list every target
go tool mage go:test     # go test ./...
go tool mage go:race     # go test -race ./...
go tool mage go:vet
go tool mage go:lint     # golangci-lint
go tool mage pkg:build   # macOS installer, unsigned
```

Targets are grouped into two namespaces. `go:` for anything driven by the Go
toolchain, `pkg:` for the macOS installer. `all` and `clean` sit at the top level
because they span both. They live in [`magefiles/`](magefiles/magefile.go), and
`go tool mage` with no target runs `all`: vet, then test, then build.

golangci-lint is kept in a separate `lint.mod` rather than the module's own
`go.mod`. Its large dependency tree and higher Go floor do not become
requirements for building the daemon.

Tests need no hardware. `internal/hue/fake` implements enough of a bridge to run
the daemon end to end: resource endpoints, smart scene recall, and a scriptable
SSE stream.

## License

Copyright © 2026 Cedric Staub

Licensed under the EUPL, either version 1.2 or, as soon as they are approved by
the European Commission, later versions of the EUPL. The full text is in
[`LICENSE`](LICENSE), and official translations into the other EU languages are
at <https://joinup.ec.europa.eu/collection/eupl/eupl-text-eupl-12>.
