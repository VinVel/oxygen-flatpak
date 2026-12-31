# Oxygen Qt style and icon Flatpak extensions

This project builds two Flatpak extensions: the Qt 6 Oxygen widget style for
`org.kde.Platform//6.11`, and the Oxygen icon theme for the Freedesktop Platform
25.08 runtime used by KDE Platform 6.11. The style manifest is pinned to Oxygen
6.8.4. A small patch omits Plasma workspace components that the KDE application
runtime does not ship; the widget style and its helper library build against the
SDK. The icon extension is pinned to Oxygen Icons 6.33.0 and installs the theme
under the lowercase `oxygen` name used by Plasma settings.

## Recreate the Distrobox

`distrobox.ini` declares the Fedora 45 image and every top-level package that was
installed in `kde-builder`. DNF installs the dependencies for those packages as
well. On a new machine with Distrobox and Podman available, create the container
with:

```sh
distrobox assemble create --file distrobox.ini
```

If a `kde-builder` container already exists and you want to replace it from the
manifest, use `--replace`. This removes and recreates that container; keep any
container-only data you need first. The project is under the host home directory,
so its source files and Flatpak build outputs remain outside the container.

```sh
distrobox assemble create --replace --file distrobox.ini
```

Enter the container and work on this project:

```sh
distrobox enter kde-builder
```

The manifest pins the Fedora major version and package names. Fedora repositories
can update package versions over time; exact package-version reproduction would
require a repository snapshot or a separately pinned container image.

## Build environment

The `kde-builder` Distrobox contains Fedora build dependencies: Git, CMake, Ninja,
ECM, Qt 6 development packages, KDE Frameworks development packages, Plasma
development files, Flatpak, and Flatpak Builder. Flatpak runtimes and build output
are isolated under this project directory.

To rebuild from inside the container:

```sh
export XDG_DATA_HOME="$PWD/.flatpak-data"
export XDG_CONFIG_HOME="$PWD/.flatpak-config"
export XDG_CACHE_HOME="$PWD/.flatpak-cache"
flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak-builder --disable-rofiles-fuse --user --install-deps-from=flathub \
  --repo="$PWD/repo" --force-clean "$PWD/build-dir" \
  "$PWD/org.kde.KStyle.Oxygen.json"
flatpak-builder --disable-rofiles-fuse --user --install-deps-from=flathub \
  --repo="$PWD/repo" --force-clean "$PWD/icon-build-dir" \
  "$PWD/org.freedesktop.Platform.Icontheme.Oxygen.json"
```

`--disable-rofiles-fuse` is needed when building inside this Distrobox because the
container cannot mount the FUSE overlay used by Flatpak Builder by default.

## Install the local build on the host

The built repository is at `~/Projekte/oxygen-flatpak/repo`. To install the
extension in your normal user Flatpak installation, run these commands on the host:

```sh
flatpak remote-add --user --no-gpg-verify oxygen-local ./repo
flatpak install --user oxygen-local org.kde.KStyle.Oxygen//6.11
flatpak install --user oxygen-local org.freedesktop.Platform.Icontheme.Oxygen//1.0
flatpak override --user --env=QT_STYLE_OVERRIDE=Oxygen application.of.choice
```

If your application of choice is installed system-wide and does not see the user extension, install both the extension and the override in the system scope instead:

```sh
sudo flatpak remote-add --system --no-gpg-verify oxygen-local ./repo
sudo flatpak install --system oxygen-local org.kde.KStyle.Oxygen//6.11
sudo flatpak install --system oxygen-local org.freedesktop.Platform.Icontheme.Oxygen//1.0
sudo flatpak override --system --env=QT_STYLE_OVERRIDE=Oxygen application.of.choice
```

To undo the override, remove just this environment setting with the matching
scope, for example:

```sh
flatpak override --user --unset-env=QT_STYLE_OVERRIDE application.of.choice
```
