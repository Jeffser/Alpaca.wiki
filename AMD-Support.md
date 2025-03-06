# AMD Support is Currently NOT WORKING ⚠️⚠️

Please read [this discussion](https://github.com/Jeffser/Alpaca/discussions/582).

# How Ollama interfaces with AMD GPUs

ROCm is a library used to interact with AMD GPUs, mainly used in machine learning and large language models, this library is required for Ollama to be GPU accelerated with AMD.

# Installation

## Flatpak

Flatpak doesn't provide the ROCm libraries by default, this is why a ROCm extension was created specifically for Alpaca, to install it look for the extension in your software store inside Alpaca's page or use one of these commands:

```BASH
# System installation
flatpak install com.jeffser.Alpaca.Plugins.AMD

# User installation
flatpak install --user com.jeffser.Alpaca.Plugins.AMD
```

If you are unsure of how you installed Alpaca (system / user) you can use the following command to check that:

```BASH
flatpak list --columns=app,installation | grep com.jeffser.Alpaca
```

## Snap

Snap support for ROCm should work without any problems by default, if that's not the case please open an issue.

## Arch Linux AUR Package (Not Official)

When installing Alpaca in Arch, Ollama can be installed like any other package, Arch provides multiple versions of Ollama inside the AUR:

- [ollama](https://archlinux.org/packages/?q=ollama)
- [ollama-rocm-git](https://aur.archlinux.org/packages/ollama-rocm-git)
- [ollama-git](https://aur.archlinux.org/packages/ollama-git)
- [ollama-nogpu-git](https://aur.archlinux.org/packages/ollama-nogpu-git)
- [ollama-cuda-git](https://aur.archlinux.org/packages/ollama-cuda-git)

Just install the one that fits your system the best, in this case `ollama-rocm-git`.

## NixPkgs (Not Official)

Please read the [installation instructions](https://search.nixos.org/packages?channel=unstable&show=alpaca&from=0&size=50&sort=relevance&type=packages&query=alpaca), there you can learn how to select between `ollama-cuda` and `ollama-rocm`.