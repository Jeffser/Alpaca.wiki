Alpaca is open source and welcomes external packaging, whilst my intentions with the project is for it to be package in sandboxed universal solutions (Snap and Flatpak), I'm also willing to [publicize](https://github.com/Jeffser/Alpaca/wiki/Installation) other packaging methods.

# Summary

- Running Alpaca outside a sandbox might be dangerous.
- There are required dependencies you must include for Alpaca to run.
- You shouldn't make Ollama a requirement, Alpaca can run without a local instance.

# Understanding the Importance of Sandbox

When packaging Alpaca you need to be aware of the importance in sandboxing Alpaca, that mainly has to do with [how code running work](https://github.com/Jeffser/Alpaca/wiki/Dangers-of-Code-Runner#how-does-code-running-work).

# Dependencies

Alpaca uses many Python libraries and other open source projects to include functionality, mainly the connection to Ollama, attachment handling, YouTube caption extraction, ETC.

## Needed

### Python

| Name                                                                        | Reason                                               |
| --------------------------------------------------------------------------- | ---------------------------------------------------- |
| [Requests](https://github.com/psf/requests)                                 | Communication with Ollama instance.                  |
| [Pillow](https://github.com/python-pillow/Pillow)                           | Handling images.                                     |
| [YouTube-Transcript-API](https://github.com/jdepoix/youtube-transcript-api) | Extracting transcripts from YouTube videos.          |
| [HTML2Text](https://github.com/Alir3z4/html2text/)                          | Extracting text from webpages.                       |
| [PyDBus](https://github.com/LEW21/pydbus)                                   | Publishing Alpaca to DBus.                           |
| [ODFPy](https://github.com/eea/odfpy)                                       | Extracting text from ODT files.                      |
| [PyICU](https://gitlab.pyicu.org/main/pyicu)                                | Translating language names for models.               |
| [Matplotlib](https://github.com/matplotlib/matplotlib)                      | Rendering LaTeX equations.                           |
| [OpenAI](https://pypi.org/project/openai/)                                  | Handling instance connection                         |
| [MarkItDown](https://github.com/microsoft/markitdown)*1                     | Converting Microsoft Office and PDF Docs to Markdown |
| [OpenCV](https://github.com/opencv/opencv-python)                           | Camera picture attachment                            |

### Libraries

| Name                                                                        | Reason                                               |
| --------------------------------------------------------------------------- | ---------------------------------------------------- |
| [VTE](https://gitlab.gnome.org/GNOME/vte)                                   | Internal terminal for running scripts.               |
| [LibSpelling](https://gitlab.gnome.org/GNOME/libspelling)                   | Spellchecker.                                        |


## Optional

### Python

| Name                                                                        | Reason                                               |
| --------------------------------------------------------------------------- | ---------------------------------------------------- |
| [OpenAI Whisper](https://github.com/openai/whisper)                         | Speech Recognition                                   |
| [Kokoro](https://github.com/hexgrad/kokoro)                                 | Text-to-Speech Models                                |
| [SoundDevice](https://github.com/spatialaudio/python-sounddevice)           | Playing Text-to-Speech Audio                         |
| [RemBG](https://pypi.org/project/rembg/2.0.28/)                             | Background remover activity/tool                     |

### Libraries

| Name                                                                        | Reason                                               |
| --------------------------------------------------------------------------- | ---------------------------------------------------- |
| [LibPortAudio](https://www.portaudio.com/)                                  | Microphone recording                                 |

## Removed

| Name              | Reason                       | Since Version |
| ----------------- | ---------------------------- | ------------- |
| PyPDF             | Replaced by MarkItDown       | 6.0.0         |
| Lxml              | Dependency for DuckDuckGo    | 8.0.0         |
| DuckDuckGo-Search | Replaced by built-in browser | 8.0.0         |

# Ollama Involvement

Alpaca has been made in a way that makes it work with or without an included Ollama instance, this is important because many people might want to run Alpaca with existing Ollama instances in external servers or containers.

So, Ollama **should not** be included in any repackaging of Alpaca.

-----

*1: Use these options `markitdown[pptx,docx,xlsx,pdf,youtube-transcription]`