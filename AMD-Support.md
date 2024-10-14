# How Ollama interfaces with AMD GPUs

Ollama uses ROCm libraries directly to interact with AMD GPUs, because of the way it is implemented the Alpaca Flatpak can't interact directly with ROCm, that's why an extension was created.

# Installation

## System Package

If you are using an unofficial system package Ollama will work by itself, you might need a different Ollama package to use ROCm in different distros like [Arch Linux](https://archlinux.org/packages/extra/x86_64/ollama-rocm/)

## Flatpak

### Graphically

In your [software store](https://jeffser.com/sl?id=alpaca) you should be able to directly install the extension, if it's not listed there you should try installing it from the terminal

### Terminal

```BASH
# System installation
flatpak install flathub com.jeffser.Alpaca.Plugins.AMD
```

```BASH
# User installation
flatpak install --user flathub com.jeffser.Alpaca.Plugins.AMD
```