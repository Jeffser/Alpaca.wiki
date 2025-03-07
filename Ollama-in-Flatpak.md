# Why Isn't Ollama Included?

Starting with Alpaca 5.1.0, Ollama is no longer included in the base install of Alpaca in Flatpak.

This is because Alpaca now supports a variety of AI providers including ChatGPT and Gemini, Ollama was removed to keep the app as minimal as possible for people who don't need Ollama support.

# Installing Ollama

Ollama is now distributed as an extension for Alpaca, you can find it in Alpaca's store page in your system's app store.

If it doesn't appear graphically you can also use this command to install it:

```BASH
(TODO)
```

# Installing Ollama (With AMD Support)

AMD support requires ROCm to be included with Ollama, AMD GPU user's have a different extension with the name `Ollama Instance (AMD)`

You can find it in Alpaca's store page in your system's app store or install it using this command:

```BASH
flatpak install com.jeffser.Alpaca.Plugins.AMD
```