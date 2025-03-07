# Flatpak

Alpaca used to include Ollama in it's Flatpak packages, this changed to make Ollama optional.

## Flathub

Go to Alpaca's store page in your system's app store and look for the extension called `Ollama Instance` and install it, then reopen Alpaca and enjoy running local models!

You can also install the extension with this command:

```BASH
# Check which installation type you have
flatpak list --columns=app,installation | grep Alpaca

# If you have a system installation
flatpak install com.jeffser.Alpaca.Plugins.Ollama

# If you have a user installation
flatpak install --user com.jeffser.Alpaca.Plugins.Ollama
```

### AMD GPU Support

AMD GPUs require ROCm to be used with AI tools, Alpaca also packages it as an extension, so, in addition of `com.jeffser.Alpaca.Plugins.Ollama` you will also need to install `com.jeffser.Alpaca.Plugins.AMD`, available as an Alpaca extension in your system's app store as `Alpaca AMD Support`.

# Snap

Alpaca's Snap packages are distributed in the [releases page](https://github.com/Jeffser/Alpaca/releases) of the repository, please make sure you install the package that **doesn't** include `-no-ollama` in the name by following the instructions in the [installation wiki page](https://github.com/Jeffser/Alpaca/wiki/Installation#snap).

### AMD GPU Support

Alpaca doesn't support AMD GPUs on Snap because of a lack of testing, it **should** work by itself, if not try installing ROCm on your system.

# MacOS

Alpaca includes Ollama in MacOS by default.

# Arch Linux

> [!IMPORTANT]
> Alpaca doesn't support Arch Linux officially

Ollama is installed in Arch Linux the same way as any other package, the base `ollama` package is available in the stable repo, whilst there are other alternatives available in the AUR.

- [ollama](https://archlinux.org/packages/?q=ollama)
- [ollama-rocm-git](https://aur.archlinux.org/packages/ollama-rocm-git)
- [ollama-git](https://aur.archlinux.org/packages/ollama-git)
- [ollama-nogpu-git](https://aur.archlinux.org/packages/ollama-nogpu-git)
- [ollama-cuda-git](https://aur.archlinux.org/packages/ollama-cuda-git)

# NixPkgs

> [!IMPORTANT]
> Alpaca doesn't support Nix officially
>
> The Nix package is maintained by [@Aleksanaa](https://github.com/Aleksanaa), any issues with the package should be reported at [NixPkgs issues](https://github.com/NixOS/nixpkgs/issues/new/choose)

Please read the [installation instructions](https://search.nixos.org/packages?channel=unstable&show=alpaca&from=0&size=50&sort=relevance&type=packages&query=alpaca), there you can learn how to select between `ollama-cuda` and `ollama-rocm`.