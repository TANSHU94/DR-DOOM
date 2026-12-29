![DR. DOOM — Voice-enabled personal AI assistant](./assets/doom-banner.svg)

# DR. DOOM

A voice-enabled desktop AI assistant with a customizable command-center interface, local and hosted model options, research workflows, and scheduled automation.

This repository contains the DR. DOOM presentation and source distribution based on **MARK LVII by FatihMakes**. The customized visual identity is credited to **ProjectJarvisTech** in the supplied project documentation.

## Capabilities

| Area | Features |
| --- | --- |
| Voice | Live conversations, keyboard input, push-to-talk, optional wake word, and configurable speech components |
| AI providers | Gemini Live and configurable hosted or local language model pipelines |
| Interface | Animated avatar, reactor visualization, audio waveform, activity log, and theme controls |
| Research | Multi-stage research with source references and Markdown reports |
| Tasks | Background work, scheduled routines, reminders, and quiet hours |
| Memory | Local conversation context and a memory review interface |
| Desktop | Application and window interaction, file operations, and document assistance |
| Integrations | Optional messaging, email, calendar, notes, and other plugins |
| Information | Web search, weather, news, and media playback |

Feature availability depends on provider configuration, optional dependencies, and operating-system support.

## Technology

- **Language** · Python
- **Speech** · Gemini Live, faster-whisper, Piper, and other configurable providers
- **Interface** · Desktop GUI and a browser-based dashboard
- **Platforms** · Designed for Windows, macOS, and Linux

## Project structure

| Path | Purpose |
| --- | --- |
| `main.py` | Application entry point |
| `gui/` | Desktop interface and visual components |
| `core/` | Conversation, speech, and application services |
| `providers/` | Model and speech provider integrations |
| `actions/` | Assistant actions and workflows |
| `agents/` | Agent definitions |
| `plugins/` | Extension templates |
| `dashboard/` | Remote dashboard interface |
| `memory/` | Memory and configuration management code |
| `public/` | Visual assets |
| `tests/` | Test files |

## Getting started

1. Install Python 3.11, 3.12, or 3.13.
2. Create and activate a virtual environment.
3. Install dependencies with `python -m pip install -r requirements.txt`.
4. Start the application with `python main.py`.
5. Configure the desired AI and speech providers in the application. Cloud providers may require your own API credentials.

Voice interaction requires a microphone and speakers. Some optional integrations require separate setup.

## Distribution notes

The source is provided here. A standalone Windows executable is not included. Personal runtime data, API key files, logs, and recorded voice test outputs are excluded from this distribution.

## Credits and license

- **Original foundation** · [MARK LVII by FatihMakes](https://github.com/FatihMakes/Mark-LVII)
- **Customized presentation** · ProjectJarvisTech, as credited in the supplied project documentation
- **License** · [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). See [LICENSE](./LICENSE) for the original terms.

Third-party assets and dependencies retain their respective licenses and attribution requirements.