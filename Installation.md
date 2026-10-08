# Installation

Ferry runs on Linux with a GNOME desktop, or any desktop that has GTK 4 and libadwaita. Packages for 64-bit x86 systems are attached to each [release](https://github.com/MehmetNuri/ferry/releases/latest).

| System | File | Install with |
| --- | --- | --- |
| Any distribution (Flatpak) | `Ferry-<version>-linux-x86_64.flatpak` | `flatpak install --user` |
| Fedora 43 and later | `Ferry-<version>-linux-x86_64.rpm` | `dnf` |
| Debian 13, Ubuntu 25.04 and later, Pardus 25 | `Ferry-<version>-linux-amd64.deb` | `apt` |
| Arch Linux | `Ferry-<version>-linux-x86_64.pkg.tar.zst` | `pacman` |

Download the file for your system, open a terminal in the folder where you saved it and run the command from the matching section below.

## Flatpak (any distribution)

The Flatpak bundle uses the GNOME 50 runtime (`org.gnome.Platform` 50), which comes from Flathub. Add the Flathub remote once if you do not have it yet:

```sh
flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Then install the bundle. Flatpak fetches the runtime from Flathub as part of the install:

```sh
flatpak install --user Ferry-*-linux-x86_64.flatpak
```

Start Ferry from the applications overview, or with:

```sh
flatpak run io.github.mehmetnuri.Ferry
```

The Flatpak has network access, access to your Downloads folder, the SSH agent and GNOME Online Accounts. Other folders are reached through the file chooser.

## Fedora 43 and later

```sh
sudo dnf install ./Ferry-*-linux-x86_64.rpm
```

## Debian 13, Ubuntu 25.04 and later, Pardus 25

```sh
sudo apt install ./Ferry-*-linux-amd64.deb
```

Keep the `./` in front of the file name, so `apt` installs the local file instead of searching the repositories.

Ubuntu 24.04 is not supported: its libadwaita is older than the version Ferry needs (1.6). Use the Flatpak there.

## Arch Linux

```sh
sudo pacman -U Ferry-*-linux-x86_64.pkg.tar.zst
```

## First start

After installing, open Ferry from the applications overview. The start page shows a tile for each provider. Choose one to add your first connection, as described in [[Connecting to services]].

![The start page of Ferry](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/welcome.png)

## Optional extras

These are not needed to run Ferry. Install them for the features listed.

| Package | Used for |
| --- | --- |
| `fuse3` | Mounting a bucket as a folder |
| `gnome-online-accounts` | Google Drive, through Settings › Online Accounts |
| `gnupg` (`gnupg2` on Fedora) | Connection backups encrypted with a GnuPG key |
| `age-plugin-yubikey` | Connection backups encrypted with a YubiKey |

The `.deb` recommends `fuse3` and suggests the others. The `.rpm` recommends `fuse3` and suggests `gnome-online-accounts` and `gnupg2`. The Arch package lists all four as optional dependencies.

## Verifying the download

Each release has a `SHA256SUMS` file with the checksum of every package. The packages themselves are not signed. Download `SHA256SUMS` into the same folder as the package and run:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

The line for your file must end in `OK`. `--ignore-missing` skips the packages you did not download.

## Updating

Download the newer file and install it the same way. Your connections and settings are kept.

| System | Command |
| --- | --- |
| Flatpak | `flatpak install --user --reinstall Ferry-*-linux-x86_64.flatpak` |
| Fedora | `sudo dnf install ./Ferry-*-linux-x86_64.rpm` |
| Debian, Ubuntu, Pardus | `sudo apt install ./Ferry-*-linux-amd64.deb` |
| Arch Linux | `sudo pacman -U Ferry-*-linux-x86_64.pkg.tar.zst` |

If **Run in Background** is on in Preferences, Ferry keeps running after its window closes. Choose **Quit** from the main menu before you update.

## Uninstalling

| System | Command |
| --- | --- |
| Flatpak | `flatpak uninstall --user io.github.mehmetnuri.Ferry` |
| Fedora | `sudo dnf remove ferry` |
| Debian, Ubuntu, Pardus | `sudo apt remove ferry` |
| Arch Linux | `sudo pacman -R ferry` |

Uninstalling leaves your connections, settings and keyring entries in place. For Flatpak, `flatpak uninstall --user --delete-data io.github.mehmetnuri.Ferry` removes the app's data folder as well. See [Where Ferry keeps its data](#where-ferry-keeps-its-data) to remove the rest by hand.

## Building from source

Ferry needs Rust (stable), GTK 4.16 or later, libadwaita 1.6 or later, blueprint-compiler, gettext and Meson. GtkSourceView 5 is optional and adds syntax highlighting to text previews.

On Fedora:

```sh
sudo dnf install gtk4-devel libadwaita-devel blueprint-compiler meson gcc openssl-devel gtksourceview5-devel
```

Build and install with Meson. This also installs the desktop file, icons, settings schema, search provider and translations:

```sh
git clone https://github.com/MehmetNuri/ferry.git
cd ferry
meson setup build -Dprofile=default   # -Dsourceview=enabled|disabled|auto
meson compile -C build
meson install -C build
```

To try Ferry without installing it, `cargo build --profile fast` builds an optimized binary and `cargo run` runs a development build.

To build the Flatpak yourself:

```sh
flatpak run org.flatpak.Builder --user --force-clean --repo=repo build build-aux/io.github.mehmetnuri.Ferry.json
flatpak build-bundle repo ferry.flatpak io.github.mehmetnuri.Ferry
```

## Where Ferry keeps its data

| What | Native package | Flatpak |
| --- | --- | --- |
| Connections, backup jobs, the transfer queue, recent objects (`profiles.json`, `backups.json`, `queue.json`, `recent.json`) | `~/.config/io.github.mehmetnuri.Ferry/` | `~/.var/app/io.github.mehmetnuri.Ferry/config/io.github.mehmetnuri.Ferry/` |
| Cache: thumbnails, folder listings, data for resuming transfers, temporary files | `~/.cache/ferry/` | `~/.var/app/io.github.mehmetnuri.Ferry/cache/ferry/` |
| Settings (GSettings schema `io.github.mehmetnuri.Ferry`) | dconf, path `/io/github/mehmetnuri/Ferry/` | inside `~/.var/app/io.github.mehmetnuri.Ferry/config/` |
| Secret keys, passwords, session tokens, SSE-C keys | GNOME keyring (Secret Service) | an encrypted keyring file in `~/.var/app/io.github.mehmetnuri.Ferry/data/keyrings/`, unlocked through the Secret portal |

The configuration folder is created with permissions `0700` and its files with `0600`, so only your user can read them.

Keyring entries are labelled `Ferry: <connection name> (<field>)` and can be viewed or removed in Passwords and Keys (Seahorse). Deleting a connection in Ferry removes its keyring entries too.

If no keyring can be opened when you save a connection, Ferry asks first and, only if you choose **Save in File**, stores the secret in `profiles.json` instead. It moves the secret into the keyring the next time one is available. See [[FAQ]].

To reset the settings of a native install:

```sh
gsettings reset-recursively io.github.mehmetnuri.Ferry
```

## Next steps

- [[Connecting to services]]
- [[Command line]]
- [[Troubleshooting]]
