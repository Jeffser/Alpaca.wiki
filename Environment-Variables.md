Alpaca uses a couple of environment variables to control it's behavior.

# How To Apply Environment Variables

## Flatpak

```BASH
flatpak override --env=VARIABLE_NAME=VARIABLE_VALUE com.jeffser.Alpaca
```

# Available Variables

## Ollama

You can modify these 3 environment variables from the preferences dialog in Alpaca

- [HSA_OVERRIDE_GFX_VERSION](https://github.com/ollama/ollama/blob/main/docs/gpu.md#overrides)
- [CUDA_VISIBLE_DEVICES](https://github.com/ollama/ollama/blob/main/docs/gpu.md#gpu-selection)
- [ROCR_VISIBLE_DEVICES](https://github.com/ollama/ollama/blob/main/docs/gpu.md#gpu-selection-1)

Any other variable can be added normally.

## Alpaca

### ALPACA_SHOW_HUGE_MODELS

If this variable is equal to `1`, Alpaca will show hidden models that only provide `huge` model sizes.

### ALPACA_SHOW_EMBEDDING_MODELS

By default Alpaca hides embedding models since they don't work directly with Alpaca. To change this behavior set this variable to `1`

### ALPACA_OLLAMA_ONLY

If this variable is set to `1`, Alpaca will hide every instance type that isn't Ollama or Ollama (Managed)

### ALPACA_USE_24H

If this variable is set to `1`, Alpaca will use 24 hour time in message (ISO 8601)