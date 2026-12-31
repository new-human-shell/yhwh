# YHWH

YHWH — Toward a pro-human AI apocalypse.

```sh
pip install yhwh
yhwh el
yhwh shdi
yhwh shaddai
yhwh three
```

Use Python 3.11 or later on Unix. The Python package installs El, Three, and
the two terminal layouts. El and Three use Electron, Node.js, and npm. Shdi
brings the El-style workspace to Linux terminals and consoles. Shaddai opens
the framed workspace. Each launcher reports the host dependencies it needs.

`yhwh` opens El in a graphical session or Shdi at a console or terminal
without a display. Use `yhwh -h` or `yhwh --help` for the command overview.
`yhwh NAME ARGS` searches `PATH` for `yhwh-NAME` and forwards the arguments.
`yhwh wnix ARGS` runs `wnix` directly. Run
`yhwh commands` to list the commands available in your shell. The names `default` and
`desktop` open El, and `tty` opens Shaddai.

## Open apps and virtual machines

```sh
yhwh open .
yhwh open el ~/Documents
yhwh open three ~/Documents
yhwh open android
yhwh open health
yhwh open alarm
yhwh open wnix
```

Set the default for `yhwh open PATH` with `yhwh config default-interface NAME`.
Run `yhwh config` to see the saved choice and
`yhwh config default-interface --unset` to clear it. El is the final fallback.
These commands store the setting in `~/.rc`, a symlink to `~/.global/etc/rc`.

`yhwh cd DIRECTORY` changes the working directory in the running workspace.
From a YHWH shell it uses that shell's tab. From another terminal it uses
the active tab. Pass `--all` to change every open workspace tab.

The current Android and iOS app lives in [YHWH Mobile](https://github.com/new-human-shell/yhwh-mobile).
`yhwh open android` starts [Adam](https://github.com/yhwhs-sacred-landfill/yhwh-adam),
the earlier Android app. The emulator uses stock Android with a Galaxy S26
Ultra display profile. Install the
Android SDK Platform Tools, Emulator, and an Android 16 (API 36) system
image for your host. Set `ANDROID_HOME` to your SDK if it lives outside its
usual location. The launcher can use a nearby app checkout or an APK installed
by `yhwh install adam`, `yhwh install health`, or `yhwh install alarm`.
Use `--avd NAME` to select another Android virtual device or `--apk FILE` to
run a particular build.

`yhwh open wnix` runs the graphical Wnix ISO in QEMU with a disposable disk.
Install it with `yhwh install wnix` and install `qemu-system-x86_64` and
`qemu-img` on the host. The launcher uses an existing ISO when it finds one.
Use `--iso FILE` to select another image or `--headless` to use the serial
console.

```sh
yhwh install --list
yhwh install obsidian
yhwh obsidian install ~/Notes
yhwh help obsidian
yhwh completion
```

`yhwh install NAME` clones the interface's repository from `new-human-shell`
with Git and runs its `make install`. Most interface repositories use the
`yhwh-NAME` pattern. `yhwh install wnix` clones `wnix`, and either `shdi` or
`shaddai` installs both terminal layouts from `yhwh-shaddai`. The source stays in
`${XDG_DATA_HOME:-~/.local/share}/yhwh/src`, so running the command again can
fast-forward the same checkout and reinstall it. Set `YHWH_REPO_BASE` to a
directory of local repositories or another Git hosting base. The command uses
`~/.global` as the installation prefix. `--prefix DIR` or `PREFIX` overrides
it. Keep the prefix's `bin` on `PATH`.

`yhwh help` opens the launcher manual. `yhwh help NAME` opens the interface's
manual when it is installed and can also run the interface's `--help`.
`yhwh completion` installs completions for Bash, Zsh, or Fish based on
`$SHELL`. Completions include built-ins, installed commands on `PATH`, and
the targets for `yhwh open`. In Bash, `yhwh cd` also completes keys from the
current shell's associative array `dirs`. The Bash startup integration resolves
these keys when you run the command. To enable it in the current Bash session,
run `source <(yhwh completion --print bash) --with-dirs`. Use
`yhwh completion --install bash` to install for a specific shell or
`yhwh completion --print bash` to print its script.

## Build from source

```sh
python3 -m venv .venv
. .venv/bin/activate
make develop
yhwh --help
```

`make install` installs the launcher into the selected Python environment.
`make develop` installs it in editable mode. Both use sibling El, Shaddai and
Three checkouts when all three are present. Set `LOCAL_TRINITY=0` to resolve
them from the configured Python index. `make uninstall` removes the launcher
from that environment. `make install-man` and `make uninstall-man` accept
`MANDIR` and `DESTDIR` to manage the standalone manual. `make pypi` builds and
validates the source distribution and wheel. Install the `develop` extra for
the release tools.

## Publish Android APKs

Push app changes to their shipping branch. The hosted publishers sign and
verify official builds. For a retry from any device open [Update apps](https://github.com/thedynamiclinker/thedynamiclinker.com/actions/workflows/update-apps.yml),
choose **Run workflow** on **master** and pick the app. Use Health Original
for the walk tracker. The separate Health Journal has its own repository.

`bin/publish-yhwh-apk` queues the same jobs with GitHub CLI. Use `health`,
`alarm`, `weboard`, `weather`, `cloud` or `mobile`. Older callers can also
pass a filename. The command ignores local files and uses committed source.

The standalone `adam` and `files` options build on GitHub. These downloads
are separate from the current catalog. Each needs its original Android
signing record in Cloudflare before an in-place release can succeed.
