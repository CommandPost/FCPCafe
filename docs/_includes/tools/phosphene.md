### Phosphene

Phosphene is a free, MIT-licensed open-source media studio for Apple Silicon Macs that generates B-roll with synchronized environmental audio and lip-sync (Lightricks LTX-2.5), straight-alpha RGBA `.png` title and lower-third graphics (Ming-Image 0.2 Design, Ideogram 4.6), uncompressed `48 kHz` stereo `.wav` music stems (ACE Music V1 Flash, YuE2), `24 kHz` `.wav` scratch narration (Qwen3-TTS) and local Whisper `.srt` / `.vtt` captions offline via Apple MLX, with no cloud uploads or account required.

To match an active cut, export a graded still frame from Final Cut Pro (**Share > Save Current Frame**) into **Video > Image to Video**, or restyle a Blender viewport playblast `.mp4` in **Video > Remake**. The companion MIT-licensed [`phosphene-to-fcpxml.py`](https://github.com/mrbizarro/phosphene-skills/blob/main/integrations/video-editors/phosphene-to-fcpxml.py) CLI helper inspects local file durations, dimensions and sample rates and writes an **FCPXML 1.11** (`<!DOCTYPE fcpxml>`) timeline referencing your local files in place: `.mp4` / `.mov` shots on the primary storyline (`<spine>`), transparent RGBA `.png` graphics on `<video lane="1">`, `48 kHz` music on `<audio lane="-1" role="music">`, `24 kHz` dialogue on `<audio lane="-2" role="dialogue">` and `.srt` / `.vtt` captions as an iTT caption lane, editable Basic Titles or timeline markers for **File > Import > XML...** in Final Cut Pro 10.6+ and 11 (or `--open-fcp`).

- **Install:** download the macOS app from [phosphene.video](https://phosphene.video/) or install via [Homebrew](https://formulae.brew.sh/cask/mrbizarro-phosphene) (`brew install --cask mrbizarro-phosphene`). Once open-weight models download, generation runs offline on your Mac and models can be stored on an external Thunderbolt or USB-C SSD.
- **System requirements:** macOS 14 Sonoma or later on Apple Silicon (M1 or newer, 8 GB to 512 GB unified memory). Entry 8 GB Macs run 3-second `640x384` LTX-2.5 audio-video clips (`4.21 GiB` peak) and `1024x1024` Ideogram 4.6 stills (`2.22 GiB` peak) with Final Cut Pro closed; 16 GB+ Macs handle `1024x576` video, RGBA `.png` overlays, `48 kHz` music and 10-language speech. All 8 GB to 32 GB memory limits were measured on a 64 GB M4 Max held to each cap; base M1 to M4 chips have fewer GPU cores and take longer.
- **Licence:** free and MIT open source, maintained by Mr. Bizarro. An optional paid Phosphene Pro add-on unlocks faster local inference from 16 GB+ and `1920x1088` video from 48 GB+.

[!button text="Visit Website" target="blank" variant="info"](https://phosphene.video/)

[!button text="FCPXML 1.11 Workflow Guide" target="blank" variant="info"](https://phosphene.video/blog/final-cut-pro-davinci-resolve-blender-ai-workflow-mac/)

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/mrbizarro/Phosphene)
