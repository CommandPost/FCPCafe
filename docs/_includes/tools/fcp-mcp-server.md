### fcp-mcp-server

A free, open source MCP server that lets Claude or another MCP client read, check and edit Final Cut Pro XML.

![The fcp-mcp-server timeline view, showing clips, waveforms and markers](/static/ss-fcp-mcp-server.png)

Export your project with **File > Export XML**, then ask for the job: remove silences, add markers, find flash frames and gaps, build a rough cut, edit by transcript (Whisper runs on your Mac) or export for another editor. By default, edits are written to a new file, and Final Cut can import it.

- **Free:** MIT license. You bring your own AI plan.
- **No patching:** it works through FCPXML and Apple's Open Document event.
- **Limits:** I found no scripted XML export in Final Cut, so you export it yourself. Setup uses the terminal or a config file; some jobs need ffmpeg or the optional Whisper install. Checked in Final Cut Pro 12.4. On 13.0, one export, edit and import round trip (a marker and a speed change) passed on a generated test clip. The speed change put the clip's video quality back to Normal, because 13.0's new motion blur frame sampling is not supported yet. Camera footage is not yet tested.

Made by DareDev256. Use version 0.36.1 or later; that release was a security fix. Source and setup on [GitHub](https://github.com/DareDev256/fcp-mcp-server).

[!button text="Visit GitHub" target="blank" variant="info"](https://github.com/DareDev256/fcp-mcp-server)
