# openFruit

A 16-track drum sampler and step sequencer plugin with four 16-step pattern pages, song arrangement mode, and a pitch-analyzed sample browser.

[Download latest release](https://github.com/alanmarcero/openFruit-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openFruit](docs/screenshots/preview.png)

## Features

openFruit sequences up to 16 drum or sample tracks across four 16-step pattern pages (`A`, `B`, `C`, `D`). Press `Play` to arm host transport sync or run on the internal clock in standalone mode. Track count switches between 4, 8, 12, and 16 lanes, and each lane in the channel rack shows mute, solo, level, and pan next to its 16 pads.

Song mode arranges four sections (`Section 1` to `Section 4`), each assigned to a pattern page and a length of 1 to 32 bars. Enabling `Fill` plays page `D` during the final bar of that section, and `Follow` tracks the active pattern on screen.

Each track provides 4-voice polyphony with anti-aliased pitch-shifted playback (forward or reverse), per-track key tuning and MIDI root note tracking, high-pass and low-pass filters, drive, and an ADSR amplitude envelope. Per-step editing supports velocity, pitch offset (-24 to +24 semitones), probability, 1 to 8 ratchets, timing offset, sample start and end points, reverse playback, and choke groups. Global controls cover swing, periodic accent, humanize, master level, and output trim (-24.0 to +12.0 dB), with 0 samples of reported latency.

The plugin includes the 16-sound synthesized Citrus kit and 5 factory presets (`Citrus`, `Blank`, `Syncopated Hats`, `Halftime`, `Tom Fill`). The sample browser reads WAV/BWF, AIFF/AIFC, MP3, FLAC, Ogg Vorbis, and OS-supported formats, estimates sample pitch and length, filters by root tone, and auditions files live via Autoplay, Preview, or incoming MIDI on the track's channel. Saved DAW sessions embed loaded user samples as FLAC data.

Workflow tools include Undo/Redo, A/B compare (`A>B`, `B>A`), four dark editor themes (`Cyberpunk Neon`, `Fruity Classic`, `Synthwave Outrun`, `Acid Matrix`), searchable user presets with favorites under `Documents/Alan Marcero/openFruit/Presets`, right-click `Lock Param`, and right-click MIDI CC (0-127) assignment.

| Section | Controls | Range / options |
| --- | --- | --- |
| Global transport | Pattern page, Track count, Song mode, Theme | Pages `A`-`D`, 4 / 8 / 12 / 16 tracks, 4 themes |
| Groove and output | Swing, Accent, Accent every, Humanize, Master, Output | Swing 0-50%, Accent 0-100% every 2-16 steps, Humanize 0-100%, Output -24.0 to +12.0 dB |
| Per-track voice (x16) | MIDI channel, Step rate, Pitch, Level, Pan, Drive, Nudge, Groove, Mute, Solo | Channels 1-16, `1/16` / `1/32` / `1/64`, -24 to +24 st, Drive 0-100% |
| Per-track filter & env | High-pass, Low-pass, Attack, Decay, Sustain, Release | HPF 20 Hz-2 kHz, LPF 20 Hz-20 kHz, Attack/Decay 0-10 s, Sustain 0-100%, Release 0-20 s |

## Screenshots

Song mode arrangement bar with four sections and pattern fill controls:

![openFruit Song mode](assets/openFruit-song-mode-screenshot.png)

The Step tab editing a ratcheted, tuned and trimmed step:

![openFruit step editor](assets/openFruit-step-editor-screenshot.png)

Sample library browser with pitch estimation, duration readout, search, and live auditioning:

![openFruit sample library](assets/openFruit-browser-screenshot.png)

The four editor themes (`Cyberpunk Neon`, `Fruity Classic`, `Synthwave Outrun`, `Acid Matrix`):

![Cyberpunk Neon](assets/openFruit-theme-0.png)
![Fruity Classic](assets/openFruit-theme-1.png)
![Synthwave Outrun](assets/openFruit-theme-2.png)
![Acid Matrix](assets/openFruit-theme-3.png)

## Installation

Install with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) (recommended) to download and place plugin binaries automatically.

For manual installation on Windows x64, download `openFruit-Windows.zip` from the [latest GitHub Release](https://github.com/alanmarcero/openFruit-releases/releases/latest), extract it, and copy the formats you use into standard system plugin directories:

- VST3 (`openFruit.vst3`): `C:\Program Files\Common Files\VST3`
- CLAP (`openFruit.clap`): `C:\Program Files\Common Files\CLAP`
- LV2 (`openFruit.lv2`): `C:\Program Files\Common Files\LV2`
- Standalone (`openFruit.exe`): run from any folder

If macOS or Linux release archives are published later, standard plugin folders are `/Library/Audio/Plug-Ins/VST3`, `/Library/Audio/Plug-Ins/Components` (AU), and `/Library/Audio/Plug-Ins/LV2` on macOS, and `~/.vst3` and `~/.lv2` on Linux. Rescan plugins in your DAW after copying files.

## Platform status

All plugins in this collection are in beta, and features or parameters may change between releases. Prebuilt GitHub releases currently target Windows x64; macOS and Linux builds are not yet kept up to date. Source code is available at [alanmarcero/openFruit](https://github.com/alanmarcero/openFruit).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
