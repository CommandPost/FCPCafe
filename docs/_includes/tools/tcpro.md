### tcpro

A free, open source video editor that runs in the terminal, built so a coding agent can cut while you watch. It writes FCPXML for Final Cut Pro.

![tcpro in a terminal: a 15 second trailer on the timeline, cut by an agent, with its reason for each clip listed beside the viewer](/static/ss-tcpro.png)

Point it at a folder of footage and say what you want. Your agent builds the cut on the timeline one clip at a time, each with its reason. **Space** stops it, you leave a note on the frame, and it fixes that first. **X** throws out any one move it made. What you cut by hand, it cannot touch. The keys follow Final Cut Pro. When the cut is there, export FCPXML and open it in Final Cut.

- **Free:** MIT license. You bring your own AI plan. It starts Claude Code, Codex or pi, each held to tcpro's own tools.
- **Final Cut handoff:** FCPXML 1.13, checked against Apple's DTD. I have done one real import so far, 40 clips, so check yours.
- **Limits:** macOS only, built and tested on Apple silicon. Intel Macs are untested. It needs ffmpeg and a terminal that shows pictures (Ghostty, cmux or Rex); in any other it opens as text only. Install is from the terminal.

Made by DareDev256. Source, install and a one minute film on [GitHub](https://github.com/DareDev256/terminal-video-editor). The footage in the picture is [Sintel](https://durian.blender.org), © Blender Foundation, CC BY 3.0.

[!button text="Visit GitHub" target="blank" variant="info"](https://github.com/DareDev256/terminal-video-editor)
