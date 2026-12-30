# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

RPM packaging for OpenWebStart, made by repacking the binary `.deb` that Karakun publishes in its GitHub releases. Nothing is compiled. The spec unpacks the upstream `.deb` into `/opt/OpenWebStart` (it ships its own Temurin 11 JRE) and adds a little glue: a `javaws` wrapper, desktop entries and a MIME definition. The upstream `.deb` is never committed (`.gitignore`); `spectool` downloads it from the URL in `Source0`.

**Pushing to `master` publishes.** A webhook makes COPR (`twodcube/openwebstart`) rebuild on every push to `master`, and users get that build through `dnf`. Changes go through a PR. The repository is public.

## Commands

A change is checked by linting it, building the RPM and inspecting what the RPM contains. There is no test suite and no CI on pull requests, so run these locally before opening one.

```sh
# Lint the sources (all of these should pass)
rpmlint openwebstart.spec
desktop-file-validate openwebstart.desktop openwebstart-settings.desktop
xmllint --noout openwebstart.xml
sh -n javaws-keepalive-wrapper.sh          # shellcheck is not installed

# Build outside the working tree and outside ~/rpmbuild
B=<scratch dir>; mkdir -p "$B/SOURCES"
cp openwebstart.desktop openwebstart-settings.desktop openwebstart.xml \
   javaws-keepalive-wrapper.sh "$B/SOURCES/"
spectool -g -C "$B/SOURCES" openwebstart.spec   # or copy a cached .deb from ~/rpmbuild/SOURCES
rpmbuild -bb --define "_topdir $B" --define "_sourcedir $B/SOURCES" openwebstart.spec

# Inspect the result
rpm -qlp "$B"/RPMS/x86_64/*.rpm | grep -v '^/opt/OpenWebStart/jre/'
rpm -qp --requires "$B"/RPMS/x86_64/*.rpm
```

The README's build instructions stage files in `~/rpmbuild`. That is the user's own setup. `~/rpmbuild/SOURCES` keeps earlier upstream `.deb` files (about 70 MB each), which saves a download.

Output that is expected and should not be "fixed":
- `rpmlint openwebstart.spec` gives 7 warnings: an unversioned `Provides: javaws`, no `%build`/`%check` section, and macros named in comments. Look only at warnings beyond these.
- The build warns about the absolute symlinks in `/usr/bin`.
- `rpmlint` on the built RPM gives about 500 errors (`dir-or-file-in-opt`, rpath, soname and so on). They come from the bundled upstream JRE and install4j launchers.
- `desktop-file-validate` prints a hint about `Categories=` in the settings entry. It is not an error.

## How the pieces fit together

**The javaws swap.** This is the reason the package exists. In `%install` the spec renames upstream's `/opt/OpenWebStart/javaws` to `javaws.real` and installs `javaws-keepalive-wrapper.sh` (Source4) at `/opt/OpenWebStart/javaws`. `/usr/bin/javaws` and the `Exec=` line in `openwebstart.desktop` both point at `/opt/OpenWebStart/javaws`, so every launch runs the wrapper first. The wrapper then `exec`s `javaws.real`.

**The wrapper** (POSIX `sh`) works around a Dell iDRAC 7/8 HTTPS bug: the server hangs when a kept-alive connection is reused. OpenWebStart forwards a JVM property from `JAVAWS_VM_ARGS` only if the property is on its whitelist. So the wrapper does two things:
1. It appends `deployment.jvm.arguments.whitelist=-Dhttp.keepAlive,-Dhttp.maxConnections` to `~/.config/icedtea-web/deployment.properties`, but only if no such line is there yet. It must stay idempotent and never rewrite lines the user already has.
2. It appends `-Dhttp.keepAlive=false -Dhttp.maxConnections=1` to any `JAVAWS_VM_ARGS` the user has set, keeping their values.

`JAVAWS_NO_KEEPALIVE_FIX=1` (any value except empty or `0`) skips both and launches `javaws.real` directly. The check has to stay above both steps. The README documents this opt-out for users.

**The path `/opt/OpenWebStart` is written in four places:** `%global oo_path` in the spec, `OWS_DIR` in the wrapper, and the `Exec=`/`Icon=` lines of both `.desktop` files. Change all four together.

**What the spec assumes about the upstream `.deb`.** A new upstream release can break any of these:
- The payload member is named `data.tar.gz`. `ar p … data.tar.gz | tar -xz` needs that exact name and compression, so a switch to `.xz` or `.zst` breaks the build. Check with `ar t`.
- The payload contains `opt/OpenWebStart/{javaws,itw-settings,Icon-512.png}`.
- OpenWebStart still reads the `JAVAWS_VM_ARGS` environment variable and the `deployment.jvm.arguments.whitelist` property. Both names are string constants in the classes of `openwebstart.jar`.

The `rm -f` of `.install4j/install4j_*-itw-settings.desktop` in `%install` is a safeguard: neither 1.14.1 nor 1.15.0 contains such a file.

**Binary-repack settings in the spec:** debuginfo, stripping and build-id links are turned off, and `AutoReqProv: no` is set, so the bundled JRE's libraries do not create dependencies or provides. The `Requires:` lines are written by hand. `Conflicts: icedtea-web` and `Provides: javaws` are there because only one package can own `/usr/bin/javaws`. The upstream release is a `linux` (x86_64) `.deb`, hence `ExclusiveArch: x86_64`.

## Updating to a new upstream release

1. Set `Version:` and `%global deb_underscored` together (for example `1.14.1` and `1_14_1`). The second builds the `Source0` file name. Set `Release:` back to `1`.
2. Read the upstream release notes, and check the new `.deb` against the assumptions listed above. Also compare the bundled JRE with the previous release: `jre/release` for the version, and `blocked.certs` and `cacerts` in `jre/lib/security/` for trust changes. Use the payload, not the release notes: those of 1.15.0 named JDK 11.0.31.1 while the `.deb` contains 11.0.33.1. The spec header comment, `%description` and `README.md` name the runtime (Temurin 11), and they once went stale.
3. Add a `%changelog` entry. Use the format and identity of the previous entry, and say what changed upstream, not only "update".
4. Build and inspect the RPM as shown above. Confirm that `javaws` (the wrapper), `javaws.real`, `itw-settings`, the two desktop files and the MIME XML are all in it.

A change to the packaging alone (wrapper, desktop files, spec logic) raises `Release:`, not `Version:`. For example, the wrapper first shipped in `1.13.0-2`.
