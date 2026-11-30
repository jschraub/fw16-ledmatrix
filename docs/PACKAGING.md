# Install Matrix Studio on Linux

Download the **[signed v1.0.0 release for Arch/CachyOS x86-64](https://github.com/jschraub/fw16-ledmatrix/releases/tag/v1.0.0)**.
Under **Assets**, save the package (`.pkg.tar.zst`), its `.sig`, `matrix-studio-release.asc`,
and `SHA256SUMS` in one directory. Open a terminal there and inspect the key:

```sh
gpg --show-keys --fingerprint matrix-studio-release.asc
```

Compare the **primary** fingerprint with your trusted copy of the Matrix Studio
release fingerprint: `E690 112A 479B 5E66 E287 1D0B 0BC7 4A50 2CD9 1654`.
If it matches, verify the download:

```sh
gpg --import matrix-studio-release.asc
sha256sum -c SHA256SUMS
gpg --verify fw16-ledmatrix-1.0.0-1042-x86_64.pkg.tar.zst.sig fw16-ledmatrix-1.0.0-1042-x86_64.pkg.tar.zst
```

Continue only if the checksum reports **OK** and GnuPG reports a **Good signature**
from Matrix Studio Release Signing.

If upgrading a running installation, close the desktop and stop its daemon first. If migrating from the Python prototype, follow the [migration guide](MIGRATION.md) before starting Matrix Studio.
On first install, add the verified key to pacman’s separate keyring and trust that fingerprint, then install the package:

```sh
sudo pacman-key --add matrix-studio-release.asc
sudo pacman-key --lsign-key E690112A479B5E66E2871D0B0BC74A502CD91654
sudo pacman -U ./fw16-ledmatrix-1.0.0-1042-x86_64.pkg.tar.zst
```

The package installs the desktop, daemon, Claude helper, launcher, opt-in systemd user service and Framework USB access rule. Installation does not start the service or enable assistant polling. Physical panel tests used CachyOS with Hyprland.

## Installed usage

For a machine that ran the proof of concept, follow [one-way migration and
Rust recovery](MIGRATION.md) before starting the packaged service.

Administrative access is for package management only. Launch **Matrix Studio**
from the desktop menu (searching “Framework LED Matrix” also matches the entry).
The package installs the phosphor-dot M as a scalable hicolor icon with a 512 px
PNG fallback. The desktop's **Start daemon** button uses the
binary alongside the desktop; closing the UI leaves rendering running.

For **future graphical logins**, open **Configuration → Login startup → Check
login startup**, then choose Enable or Disable. The preference is independent
of panel drafts and the daemon connection. The desktop rechecks the persistent
systemd unit state after changing it. An absent package, masked service or
unavailable user manager cannot be enabled from this control. CLI equivalent:
`systemctl --user enable fw16-ledmatrix.service`; `disable` reverses it.
`enable` alone does not start another daemon now. The desktop session must
activate `graphical-session.target` and import its session environment. Check
the POC service, qualification units and serial ownership before switching to
installed output; see [HARDWARE-HANDOFF.md](HARDWARE-HANDOFF.md).

Upgrade via `pacman -U` with a newer version or package revision. Stop the
installed service and close the desktop before switching running versions;
also stop an explicitly launched standalone daemon if present. For removal,
disable/stop the installed service before `sudo pacman -R fw16-ledmatrix`.
User configuration and feeds are retained: the package owns no files in home
directories. Optional cleanup is manual after backing up the user's selected
paths. Do not remove assistant settings or the POC backup.

## Build and test without installing

Use the repo's pinned Rust and Node versions, the Tauri Linux build prerequisites,
Arch `base-devel`, Python 3 and `npm ci` in `apps/desktop`. From the checkout:

```sh
bash packaging/arch/build.sh
PKGREL=2 bash packaging/arch/build.sh
bash packaging/arch/check-package.sh target/packages/fw16-ledmatrix-1.0.0-{1,2}-x86_64.pkg.tar.zst
```

The release version comes from the Cargo workspace; `PKGREL` distinguishes
package revisions. The source commit timestamp sets `SOURCE_DATE_EPOCH`. Build
from a known clean commit for distribution. The check needs `fakeroot`,
`desktop-file-utils` and `bubblewrap`; it uses a temporary pacman root/database,
skips dependency installation there, and probes the installed binary with
host libraries and hidden serial devices. This is packaging evidence, not a
fresh OS install or a real desktop-login qualification.

## CI candidates

The **Arch package candidate** GitHub Actions workflow builds changes on `main`
and can be run manually. It passes only the tracked commit to an x86-64 Arch
container, uses the repo's Rust/Node/npm pins and lockfiles, and runs `makepkg`
as an unprivileged user. Two revisions from the same source exercise the pacman
upgrade path, not compatibility across different app versions. The newer
revision is `1000 + 2 × workflow run number`. Successful runs upload only this
tested package and `SHA256SUMS`, in an artifact named with the commit SHA.
Before upload, CI scans the finished archive, including stripped binaries and
package metadata, for Linux home-directory paths other than the generic container builder
and a documented example. To check a candidate yourself, run
`python3 packaging/arch/check-release-paths.py /path/to/package.pkg.tar.zst`
(requires `zstd`). Use CI candidates for distribution: a build from your own
checkout can embed your home path even after stripping.
Unpack the Actions artifact and run `sha256sum -c SHA256SUMS` there before
installing. This is an unsigned candidate, not a signed pacman repository.
The Arch base and system libraries are rolling; pinned app toolchains and
version metadata do not imply byte-identical rebuilds.

[Run 45287031083](https://github.com/jschraub/fw16-ledmatrix/actions/runs/45287031083)
built and transaction-tested the unsigned `0.1.0-1004` x86-64 candidate from
`ace4452`. After download, `sha256sum -c SHA256SUMS` passed and `pacman -Qp`
reported `fw16-ledmatrix 0.1.0-1004`.

**2026-11-23, CachyOS x86-64:** built `0.1.0-1` and `0.1.0-2` from release
binaries. The scratch-root check passed install, upgrade (`pacman -Qk`: zero
missing files), desktop-entry validation, installed daemon probe with zero
accessible panels, and uninstall with the pre-existing settings fixture intact.
No package was installed on the host and no login-startup setting was changed.

**Installed desktop check (CachyOS, `0.1.0-3`):** The user clicked Enable and
then Disable under Login startup and saw the status text update after each
click. Afterward, systemd independently reported `fw16-ledmatrix.service`
disabled and inactive, with the handoff daemon still active. This verifies the
control in the installed app, not daemon startup at an actual graphical login.

**Existing-account graphical login (CachyOS/Hyprland, `0.1.0-3`):** After
logout and login, the owner saw the clock and battery gauge return. The enabled
packaged service had a new PID and was the only visible owner of both serial
ports. Default IPC reported revision 26 and firmware 0.20 on both open ports.
The old POC service remained disabled/inactive and the handoff daemon inactive.
This verifies startup on the migrated account, not a fresh-user installation.
