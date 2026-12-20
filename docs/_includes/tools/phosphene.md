### Phosphene

Phosphene is a free, MIT-licensed open-source media studio for Apple Silicon Macs that generates B-roll with synchronized environmental audio and lip-sync (Lightricks LTX-2.5), straight-alpha RGBA `.png` title and lower-third graphics (Ming-Image 0.2 Design, Ideogram 4.6), uncompressed `48 kHz` stereo `.wav` music stems (ACE Music V1 Flash, YuE2), `24 kHz` `.wav` scratch narration (Qwen3-TTS) and local Whisper `.srt` / `.vtt` captions offline via Apple MLX, with no cloud uploads or account required.

To match an active cut, export a graded still frame from Final Cut Pro (**Share > Save Current Frame**) into **Video > Image to Video**, or restyle a Blender viewport playblast `.mp4` in **Video > Remake**. The companion MIT-licensed [`phosphene-to-fcpxml.py`](https://github.com/mrbizarro/phosphene-skills/blob/main/integrations/video-editors/phosphene-to-fcpxml.py) CLI helper inspects local file durations, dimensions and sample rates and writes an **FCPXML 1.11** (`<!DOCTYPE fcpxml>`) timeline for **File > Import > XML...** in Final Cut Pro 10.6+ and 11 (or `--open-fcp`):

- **Primary storyline (`<spine>`):** `.mp4` and `.mov` clips referenced in place.
- **Upper video lane (`<video lane="1">`):** straight-alpha RGBA `.png` overlays and title cards.
- **Music role (`<audio lane="-1" role="music">`):** uncompressed `48 kHz` stereo `.wav` stems.
- **Dialogue role (`<audio lane="-2" role="dialogue">`):** `24 kHz` `.wav` narration stems.
- **Captions:** `.srt` and `.vtt` files mapped to an iTT caption lane, editable Basic Titles or timeline markers.

Install the macOS app from [phosphene.video](https://phosphene.video/) or via [Homebrew](https://formulae.brew.sh/cask/mrbizarro-phosphene) (`brew install --cask mrbizarro-phosphene`). Once open-weight models download, generation runs offline and models can live on an external Thunderbolt or USB-C SSD.

Requires macOS 14 Sonoma or later on Apple Silicon (M1 or newer, 8 GB to 512 GB unified memory). Under an 8 GB memory cap (measured on a 64 GB M4 Max held to 8 GB, with Final Cut Pro closed), 3-second `640x384` LTX-2.5 audio-video clips peak at `4.21 GiB` and `1024x1024` Ideogram 4.6 stills peak at `2.22 GiB`; physical 8 GB M1 to M4 Macs have fewer GPU cores and take longer to render. Macs with 16 GB or more unified memory also run `1024x576` video, RGBA `.png` overlays, `48 kHz` music and 10-language speech (16 GB to 32 GB ceilings were likewise measured on a 64 GB M4 Max held to each cap).

Phosphene is free and MIT open source, maintained by Mr. Bizarro. An optional paid Phosphene Pro add-on unlocks faster local inference from 16 GB+ and `1920x1088` video from 48 GB+.

[!button text="Visit Website" target="blank" variant="info"](https://phosphene.video/)

[!button text="FCPXML 1.11 Workflow Guide" target="blank" variant="info"](https://phosphene.video/blog/final-cut-pro-davinci-resolve-blender-ai-workflow-mac/)

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/mrbizarro/Phosphene)
