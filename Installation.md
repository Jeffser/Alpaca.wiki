# Official

## Flatpak (Flathub)

You can find the latest stable version of Alpaca on [Flathub](https://flathub.org/apps/com.jeffser.Alpaca).

Make sure you have [Flathub](https://flathub.org/setup) added as a Flatpak repository before continuing.

Simply install from your system's graphical software store like [Gnome Software](https://apps.gnome.org/Software/) or [Discover](https://apps.kde.org/discover/).

If you prefer to use a terminal to install Flatpak applications, you can use the following command:

```BASH
flatpak install flathub com.jeffser.Alpaca
```

### Ollama Installation

Follow the instructions in [this wiki page](https://github.com/Jeffser/Alpaca/wiki/Installing-Ollama#flatpak).

## Flatpak (Package)

Every time a new version is published they become available on the [releases page](https://github.com/Jeffser/Alpaca/releases) of the repository.

## Snap

Alpaca is not currently distributed in the Snap Store but a Snap package is distributed.

First download the package from the [releases page](https://github.com/Jeffser/Alpaca/releases), then install the package using this command:

```BASH
sudo snap install ./{package name} --dangerous
```

The `--dangerous` option is used because the package is not associated with the Snap Store, Alpaca's Snap sandbox is still present.

## MacOS

1. Download the MacOS DMG from the [releases page](https://github.com/Jeffser/Alpaca/releases) under `assets`.
2. Mount the DMG file by opening it.
3. Drag the `Alpaca.app` file to your apps folder.

# Unofficial

This packages are not maintain by [me](https://github.com/Jeffser), of course, Alpaca is open source and welcomes repackaging when possible but I'm not responsible for the integrity of the packages.

## Arch Linux AUR

>[!WARNING]
>Alpaca is not sandboxed in this installation method, any commands ran with the integrated code runner will run in the host.

Before installing any package from the AUR (Arch User Repository) you first need to install an AUR helper, in this case let's use `yay`.

```BASH
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

Now that `yay` is installed you have this new command to install both AUR and Arch Official packages, simply replace `sudo pacman` with just the command `yay`.

To install Alpaca use the following command:

```BASH
yay -S alpaca-ai
```

## Nix

>[!WARNING]
>Alpaca is not sandboxed in this installation method, any commands ran with the integrated code runner will run in the host.
>
>You can use [Nixpak](https://github.com/nixpak/nixpak) or [Firejail](https://wiki.nixos.org/wiki/Firejail) to sandbox Alpaca, though this is not necessary if you are sure of what you will be running.

Alpaca is also available in Nixpks. See [package info](https://search.nixos.org/packages?channel=unstable&show=alpaca&from=0&size=50&sort=relevance&type=packages&query=alpaca) for installation instructions.