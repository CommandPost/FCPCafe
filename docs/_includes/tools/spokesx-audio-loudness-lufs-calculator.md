### SpokesX Audio Loudness & Ducking Calculator

Summing a `-16.0 LUFS` dialogue role, a `-36.0 LUFS` music bed and a `-24.0 LUFS` SFX stem (`15%` duty cycle) produces `-15.9 LUFS` integrated loudness with `20.0 dB` dialogue-to-music separation. SpokesX Audio Loudness & Ducking Calculator checks summed loudness, **WCAG 1.4.7** (`20 dB`) background separation and lossy `AAC-LC` / `Opus` inter-sample True-Peak overshoot (`+0.3` to `+0.8 dB`) against YouTube, TikTok/Reels (`-14 LUFS`, `-1.5 dBTP`), Video Podcast (`-16 LUFS`) and Broadcast EBU R128 (`-23 LUFS`) delivery targets before or after exporting a master from Final Cut Pro.

You can also copy local `ffmpeg loudnorm` and `sidechaincompress` commands or export `.csv`, `.json` and `.md` audio spec sheets for client delivery handoff.

The free calculator runs in the browser with no login or media upload, outside Final Cut Pro. It computes deterministic loudness and ducking math from entered role levels rather than reading `.fcpxbundle` libraries or audio files directly (SpokesX's main AI video workspace is a separate paid service).

[!button text="Visit Website" target="blank" variant="info"](https://www.spokesx.com/tools/video-audio-loudness-lufs-calculator)
