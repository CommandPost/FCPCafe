# Latest News

**FCP Cafe is a community for professional Final Cut Pro editors and developers.**\
_This website has been thrown together by [Chris Hocking](/latenite/#chris-hocking) at [LateNite](/latenite/)._

!!!tip Sponsored
The **Final Cut Bro's Pro Zooms 5** completely changes the way you zoom in Final Cut Pro... _forever!_\
[Download a free trial today!](https://fcbplugins.com?af=af6b2441744bfbb)
!!!

---

<a href="https://www.buymeacoffee.com/latenitefilms" target="_blank"><img src="https://img.buymeacoffee.com/button-api/?text=Buy us a coffee &emoji=&slug=latenitefilms&button_colour=5F7FFF&font_colour=ffffff&font_family=Poppins&outline_colour=000000&coffee_colour=FFDD00" /></a>

---

# 2026
## December

### [27th December 2026](/news/20261227)

Happy Sunday! 👋

Hope everyone had a fun and relaxing Boxing Day yesterday! 📦

**BRAW Toolbox v4.3.0 (Build 115)** is currently awaiting App Store review.

It's a pretty big update, and contains the following changes:

**🥳 New Features:**
- Added new **Immersive Shot Effects** for Final Cut Pro and Motion (with bundled Motion templates), including **World Pose**, stereo **Flip** and **Flop**, and a calibrated **Immersive Edge Blend Mask**. The Apple Vision Pro app can also design, preview, and share stereo edge blend masks.
- Added **Lens Projection** for Final Cut Pro and Motion, allowing you to project connected layers (such as titles and graphics) through calibrated camera lens profiles, with Choose and Paste profile buttons directly in the Inspector.
- Added the **Immersive Backdrop** generator for adding USDZ environments to your timeline, complete with a `Choose USDZ…` picker and preview thumbnails. **Immersive Export** embeds timed USDZ environments in both normal and foveated `.aivu` files, and the Apple Vision Pro app follows the Final Cut Pro playhead to project them live.
- Added native immersive side-by-side **A/V Output** resolutions up to **16K (16320×7200)** (alongside 7680×3840 VR180 and 8640×4320 Apple Immersive), plus up to **8 custom named resolutions** with a Match Project helper.
- Added **2D and 3D (Side-by-Side / Over-Under) streaming** from Final Cut Pro to Apple Vision Pro via a new **Content** setting, displaying rectilinear timelines in an aspect-matched Shared Space window.

**🔨 Improvements:**
- Major under-the-hood **Media Extension** pipeline improvements on Apple silicon for faster clip opening, improved read-ahead and multi-card handling, direct 24-bit and 32-bit PCM audio reading, smarter `.sidecar` checking, and improved decoder context reuse across cuts on 12K clips to reduce memory spikes. Special thanks to Anthony Joey L!
- Improved the **Quick Look** extension with live compact and full-size RAW parameter inspectors, LUT mode options matched to each clip's embedded or sidecar LUT, cleaner separation between RAW edits and media prefetch, and removal of the "Open in BRAW Toolbox" button.
- The **Format Reader** now exposes standard QuickTime metadata fields (`Keywords`, `Description`, `Director`, `Producer`, `Author`, `Comment`, `Software`, `Make`, `Model`, and `CreationDate`, plus `Immersive` and `Stereoscopic` keywords for stereoscopic clips).
- Improved **A/V Output** frame buffer sizing so 16K and custom rasters stay within a sensible memory budget.

**🐞 Bug Fixes:**
- Fixed a bug where the Format Reader reported audio track data rates 8× higher than the actual value (bits per second instead of bytes per second).
- Fixed an issue where live Custom grade edits in `.sidecar` files could get out of sync across exports while a project remained open.
- Improved Quick Look frame timeout handling so slow clip loads fail cleanly instead of stalling previews.

Hopefully it will hit the Mac App Store soonish!

You can learn more on the [BRAW Toolbox website](https://brawtoolbox.fcp.cafe).

Sadly I'm still waiting on **Marker Toolbox v2.0.0** to be approved by Apple.

The latest **CommandPost v3** and **LateNite Animator** builds are also waiting to be approved by Apple.

In other news...

A few more handy applications have been added to the [FCP Cafe Tools page](/ecosystem/tools/) over the Christmas break. Thanks to everyone who's been contributing!

First up, **[PausePen](https://en.wadadigitallab.com/qmark)** is an iPhone and iPad app that lets you scribble on a paused video with your finger or Apple Pencil, add notes and mark ranges of time. It's a nice way of explaining a fiddly revision when words alone just don't cut it!

The really useful bit for Final Cut Pro editors is the FCPXML export. It creates a separate reference project containing the reviewed video and markers for the notes. The drawings themselves are available as exported stills, rather than appearing as editable graphics in Final Cut Pro.

Marking up videos is free. Exporting requires an in-app purchase.

**[LogSortie](https://logsortie.com/)** is a Mac utility from Adrian Sava for sorting DJI footage before you import it. It reads the camera's embedded metadata and groups clips by camera, colour profile, resolution and frame rate, which is particularly handy if you've got a mixture of D-Log, D-Log 2 and D-Log M clips that need different LUTs.

It moves files without transcoding them, so make sure you've backed up your card first and sort your footage BEFORE importing it into an edit. If you enable **From folders** under Keywords in Final Cut Pro's import window, those folders can become Keyword Collections.

There's also a [free browser-based clip checker](https://logsortie.com/check/) if you just want to identify a clip's colour profile. LogSortie itself is an independent, unsigned app for Apple silicon Macs.

Another handy link is SiliconSlap's [Mac Port Speed Checker](https://siliconslap.com/mac-ports), which compares the ports on different Apple silicon Macs and estimates external drive copy times using published benchmarks. It's a useful reference when deciding where to plug in your editing SSD, but it doesn't measure the speed of your own drive or cable.

That's all for today... hope you have a lazy Sunday!

[!button text="Discuss this news item" variant="info"](news/20261227/#discuss-this-page)

---

!!!tip Sponsored
**Jump to the best parts of editing.**\
A powerful machine learning search engine for your footage.\
**_No clouds. No uploads. All on device._**\
Read the origin story on [FCP Cafe](/news/20241106/) or [download a free trial](https://getjumper.io/?ref=fcpcafe)!
!!!

---

### [26th December 2026](/news/20261226)

Happy Boxing Day! 👋

I had an awesome Christmas day swimming our cousin's pool, eating delicious food and sleeping on the couch! Yay!

However, because I have no self-control I also pushed out some CommandPost updates, haha.

<div style="position: relative; padding-top: 56.25%;">
  <iframe
    src="https://customer-2n8dqn7i3032pr6x.cloudflarestream.com/ae706653c5a42275a32b7fca0050dccc/iframe?poster=https%3A%2F%2Fcustomer-2n8dqn7i3032pr6x.cloudflarestream.com%2Fae706653c5a42275a32b7fca0050dccc%2Fthumbnails%2Fthumbnail.jpg%3Ftime%3D%26height%3D600"
    loading="lazy"
    style="border: none; position: absolute; top: 0; left: 0; height: 100%; width: 100%;"
    allow="accelerometer; gyroscope; autoplay; encrypted-media; picture-in-picture;"
    allowfullscreen="true"
  ></iframe>
</div>

**CommandPost v3.5.0 (8197)** includes:

**🎉 New Features:**
- Added **Zero-Render FCPXML Timeline Compare & Change List** (`fcp.timeline-compare.*` and `fcpxml_compare_*`) to compare cuts across exported Final Cut Pro timelines without rendering, review recut delta maps across primary and connected storylines, and export structured change lists.
- Added **Conform Preflight & Post-Conform Slip Verification** (`fcp.conform.*` and `conform_*`), featuring **DaVinci Resolve** picture-only preparation and a 1-frame slip rebuild checker, **Pro Tools** and **Logic Pro** editable-versus-rebuild audio audits, a **WAV** and **BWF** sample-slip and drift verifier, and single-clip **Final Cut Pro** ↔ **Logic Pro** round-trip planning.
- Added the **VFX Plate Round-Trip Bridge** (`fcp.vfx.*` and `fcp_vfx_*`) with shot extraction using configurable frame handles, return specifications covering **ProRes 4444**, **ProRes 4444 XQ** and **ProRes 422 HQ** plus **EXR** naming, manifest and sequence-gap checks (not EXR image transcoding), **Watch Folder** return matching with settling verification, and non-destructive connected-lane DTD-validated **FCPXML** return.
- Added the **Freeform Selects & Storyboard Board** (`selects-board.*` and `selects_board_*`), offering an infinite pan-and-zoom canvas stored in versioned `.cpboard` packages with clip and reference cards, colour-coded groups, labelled connections, **Browser Sync** from exported Browser XML that preserves your marks, notes and layout, preparation of **Connect**, **Insert**, **Append** and **Overwrite** timeline edits, DTD-valid string-out **FCPXML** export and AI/MCP auto-layout.
- Added **Audio, Loudness, ADR & Companion Upgrades** (`audio-suite.*` and `audio_suite_*`), including a live read-only third-party **Audio Unit** meter host alongside **Game Audio** loudness presets, an **ADR** cue engine with visual countdown streamers, an **iPad** talent prompter and reviewed take comping, 4-corner **Foley** X/Y blending, a **5.1 surround** role panner with **LFE** gain preview and a 6-channel **ITU-R BS.1770-4** meter (positioning roles without reconfiguring hardware output or the Final Cut Pro mix), and a companion touch automation curve editor across paired **iPhone**, **iPad** and **Apple Vision Pro** devices.
- Added **Final Cut Pro Notes HUD Upgrades** (`fcp.notes.*` and `fcp_notes_*`) featuring timecode-pinned, Mac-only **Voice Notes**, a SHA-256 deduplicated shared media resource tray, and one-click **ZIP** plus **HTML** index handoff export.
- Added the clean-room **Procedural Foley Studio** (`foley_*`) synthesising vehicles (12 engine configurations), footsteps, whooshes, weather, impacts, cloth and room tone with live performance, seeded take replay and Broadcast Wave export, unified with the **Audio Design Suite** (**DAW Sync Bridge** with MTC, MMC and OSC, **Sound Spotter** with Sync-Point Triggers and Smart Replace, **SnapCut**, **Cue Sheets** and **Auto-Level**, 25 paired Audio Design actions and MCP tools, plus 76 Foley Studio assignable actions and 20 direct MCP tools, and a shared Mac and Final Cut Pro Workflow Extension panel). Thanks Justin Wilson!

**🔨 Improvements:**
- Added **83 new assignable Actions** across the **Post Workflow Suite**, each paired 1:1 with a matching MCP tool, spanning the Mac app, **Final Cut Pro Workflow Extension** and **iPhone**, **iPad** and **Apple Vision Pro** Companions, and expanded the Mac-only microphone purpose description to cover **Voice Notes** and **ADR Cue Recording** alongside Screen Recording and Push-to-Talk Voice Commands while keeping the **Final Cut Pro Workflow Extension** microphone-free.
- Added macOS 27.3 per-app **System & App Protection Override › Choose Apps** support in **CommandPost Helper** so targeted keyboard shortcuts, text typing, paste actions, **Final Cut Pro** commands and installed content, supported host app shortcuts and MCP workflows (reporting `perTargetAccessActive: true` in `settings_get`, `commandpost://settings`, `helper_refresh` and `action_discover`, and accepting `targetApplicationID` in `action_execute`) run cleanly for apps authorised as **Always** without requiring unrestricted full-Mac override access, while clearly flagging and refusing unlisted or **Ask First** targets and actions that still require global Mac override access ([#3669](https://github.com/CommandPost/CommandPost/issues/3669)). Thanks Mohamed Amine!
- Added adjustable **Loupedeck CT** and **CT v2** wheel and 12 touch-button indicator and label sizes (`wheelLabel`, `wheelIndicator`, `touchLabel` and `touchIndicator`) with clipping protection, **Hardware Settings › Display Sizes** sliders, a **Reset Display Sizes** button, live Mac app previews, four assignable actions (`commandpost.settings.loupedeck-ct-sizes-get`, `-set`, `-adjust` and `-reset`) and four direct MCP tools (`loupedeck_ct_sizes_get`, `_set`, `_adjust` and `_reset`) ([#3646](https://github.com/CommandPost/CommandPost/issues/3646)). Thanks Nariman Gafurov!
- Added an optional `connectVideo` (**Connect rendered video above original**) mode to **Final Cut Pro** **Bounce in Place (Render and Import)** (`fcp.timeline.bounce-in-place` and `fcp_timeline_bounce_in_place`) that verifies timeline timing via **CommandPost Helper**, switches to Video Only, auto-connects the rendered video on lane 1 directly above the original clip at the matching timecode while keeping original audio intact, and attempts to restore your previous **Edit › Source Media** choice (warning if it cannot confirm restoration) ([#3646](https://github.com/CommandPost/CommandPost/issues/3646)). Thanks Nariman Gafurov!

**🐞 Bug Fixes:**
- Fixed **Loupedeck CT** and **CT v2** wheel artwork being covered by `"Unreadable"` overlays on value-less turns (such as **Go Forward 10 Frames**) and **Shuttle Playback** turns, fixed the greater-than-5-second post-turn shuttle restoration delay so artwork restores two seconds after the final rate result, and added a **Show Wheel and Dial Values** toggle in **Hardware Settings** (on by default, so you can turn it off whenever you want) with three assignable actions (`commandpost.settings.loupedeck-turn-values-get`, `-set` and `-toggle`) and three direct MCP tools (`loupedeck_turn_values_get`, `_set` and `_toggle`) ([#3670](https://github.com/CommandPost/CommandPost/issues/3670)). Thanks lwflaxman!

You can buy **CommandPost v3** on the Mac App Store today! You can learn more on the [CommandPost Website](https://commandpost.fcp.cafe).

Based on user feedback, I'm also already working on **CommandPost v3.6.0** - stay tuned!

In other news, [nablet's free X-OCN Media Extension v1.3.1](https://nablet.com/media-extension-plugins/) is available. It's a particularly useful download if you're working with Sony FX5, BURANO or VENICE footage in Final Cut Pro, without having to transcode the camera originals before import. nablet lists macOS Tahoe 26 and Final Cut Pro 12.4 or later as the requirements for the current extension.

**Important security update for CatDV Server users:** Quantum has [confirmed a security incident involving a customer running CatDV Server 10.8.0](https://www.quantum.com/en/service-support/security-bulletins/december-2026-zero-day-catdv-vulnerability). The two vulnerabilities were added to the US Cybersecurity and Infrastructure Security Agency's list of known exploited vulnerabilities on 23 December.

If CatDV Server is part of your post-production workflow, please check your server version. Quantum recommends upgrading to [CatDV Server 10.8.1](https://www.quantum.com/en/service-support/downloads-and-firmware/catdv/) immediately, particularly for servers accessible from the internet. If you can't update yet, Quantum recommends taking the server offline until you can. It's also worth reviewing administrator accounts and server logs with your IT team. This advisory concerns CatDV Server, not Final Cut Pro itself.

The developer of **PasserBlur** writes:

> **PasserBlur** is a new Final Cut Pro plug-in for blurring the faces of passersby in long clips. It analyzes each clip once in the background inside the project, then lets editors click the people who should stay visible while the other faces it found stay covered with Blur, Mosaic, or Block. Once analysis finishes, timeline playback, editing, and export work as usual, and video stays on the Mac with no upload. PasserBlur 1.0.5 is in English and requires Apple silicon, macOS 15 or later, and Final Cut Pro 13 or later. It costs $69 once ($49 launch price until January 31, 2027, 23:59 UTC), with a free watermarked trial: [greedygoose.app](https://www.greedygoose.app/go/fcpcafe)

Have a great Boxing Day!

Onwards & Upwards!

[!button text="Discuss this news item" variant="info"](news/20261226/#discuss-this-page)

---

!!!tip Sponsored
_Tight. Terse. Terrific. Bim. Bam. Boom._ – Cut/daily reader<br />
Post Production insight delivered to your inbox.<br />
Sign up for **free** at [Cut/daily.com](https://www.cut-daily.com)
!!!

---

### [25th December 2026](/news/20261225)

**Merry Christmas Team!** 🎄 🎅🏻

I hope you all have an absolutely wonderful fun and relaxing day full of yummy food, sleeps on hammocks, and well-behaved children!

First up, introducing **LateNite Animator v1.0.0 (Build 1)**!

You can download it on [TestFlight](https://testflight.apple.com/join/REc5jQD1).

LateNite Animator is similar to Adobe Animate/Flash and Toon Boom Storyboard Pro & Harmony.

I grew up on Macromedia Director (Lingo for the win!) - so it also has a lot of Director in it!

It's version one, so there's obviously heaps of bugs and issues - and requires a lot more human testing.

It comes with a silly and terrible demo project, so you can see how it all fits together.

And yes, this was absolutely assisted by LLMs.

I'm currently using [Orca](https://orca.dev) with the Gemini Neon Orchestrator, and Claude, Codex, Gemini and Grok.

Whilst a lot of this code is LLM generated, it also uses a lot of CommandPost v3's frameworks, included human-generated frameworks such as [FCPXMLKit](https://fcp.cafe/latenite/#fcpxmlkit).

CommandPost v3 has a HUGE collection of purpose build frameworks for all kinds of things (mostly build from the human-coded CommandPost v2), so it's pretty fast and easy for me to "spin up" new apps, as we already have all the building blocks.

I've also spent a lot of time and energy really designing good workflows for LLM assistance - and have a lot of helper apps, scripts and workflows to make things easier.

For example, each time I do a CommandPost v3 update, I run a 12 hour test of ALL the control surfaces to make sure there's no regressions on the actual hardware.

Yes... that's a lot of buttons!

![](/static/lots-of-buttons-xmas.jpg)

Here's a sneak peak at **LateNite Animator**:

![](/static/latenite-animator-01.png)

![](/static/latenite-animator-02.png)

![](/static/latenite-animator-03.png)

![](/static/latenite-animator-04.png)

![](/static/latenite-animator-05.png)

![](/static/latenite-animator-06.png)

![](/static/latenite-animator-07.png)

**CommandPost v3** has also been bashing along with lots of massive updates!

**CommandPost v3.2.3 (8194)** included:

**🎉 New Features:**
- Added an expanded **A/V Output Monitor** QC and colour-inspection suite featuring an **HDR Nit Inspector**, **Clip Check Zebras**, **Rec. 709** and **Display P3** gamut warnings, live **Peak / Avg / MaxCLL / MaxFALL** telemetry with clickable telemetry pills, a **Hover Pixel Probe** and persistent **Colour Pins**, **A/B Difference QC**, GPU 3D `.cube` **Viewing LUTs** with camera log presets, single-key **Raw Bypass** and **LUT Split Wipe**, an **8× Detail Loupe**, **Multi-View Monitor Windows**, **Golden Ratio**, **Golden Spiral**, **Diagonal** and **Symmetry** framing guides, and frame and scope reuse when paused to reduce GPU work.
- Added a summonable **Radial Shuttle & Jog Wheel HUD** across **Final Cut Pro**, **Adobe Premiere Pro**, **DaVinci Resolve**, **Avid Media Composer** and **Logic Pro**, with Force Touch trackpad haptics.
- Added **Companion Review** with live GPU **Ink** and ephemeral **Laser** draw-over across **iPad**, **iPhone**, **Apple Vision Pro** and **Mac**, timecode-pinned **Frame Notes** and a view-only **NDA Watermark** preset.
- Added a sandboxed **Zero-Compression ZIP64 Packager** available in the Everyday Mac UI, via **Finder Selection** and **Watch Folders**, and through assignable actions and MCP.
- Added an **A/V Output Monitor** GPU **Blanking QC** overlay and **SDR / HDR Calibration Test Patterns**, with optional Clean Feed and **Blackmagic Design DeckLink** routing.
- Added 9 cross-NLE **Timeline Playhead Bookmarks** across **DaVinci Resolve**, **Final Cut Pro**, **Adobe Premiere Pro** and **Avid Media Composer** with live control surface feedback, plus a **Baked-Master Notcher** for XML, EDL, FCP 7 XML and OpenTimelineIO (OTIO) with DTD-validated **FCPXML** export.
- Expanded the **DaVinci Resolve Toolkit** with one-tap **Clip Property Cycling**, quick timeline and database project utilities, a searchable parametric **Timeline Index** with **Autocolour**, **Autogroup** and **Autoflag**, a **Clip & Media Pool Metadata Inspector**, **Marker Toolbox** sync with filtered batch editing, CSV and HTML colour swatch reports and **Batch Render from Markers**, local on-device Vision visual clip clustering to copy grades and Fusion compositions between timelines or apply grades from Gallery stills, and an opt-in read-only local-LAN **Web Companion** dashboard.
- Added a sandboxed **Dolby Vision XML QC Inspector** (CM 2.9, 4.0 and 5.1.0) with an **L1 Peak-Luminance Heatmap**, custom deliverable validation presets, trimmed subclip XML and **CMX 3600 EDL** export, batch folder processing and optional **DaVinci Resolve** playhead sync.
- Added **Push-to-Talk Voice Commands** and **Instant Action Grammar** with on-device speech recognition, a non-focus-stealing HUD, contextual repeat phrases, an optional local loopback Whisper server (127.0.0.1 / [::1]) and opt-in Search Console AI Help fallback.
- Added **Guide Mode** and a click-through visual overlay anchored to application windows, including **Show Me** directly from **Search Console**.
- Added **CommandPost Helper** UI element inspection and precision actions, automation execution modes (**Dry Run**, **Background** and **Drive**) with window-occlusion safety checks, a **Double-Escape Kill Switch** (working in CommandPost, or in any app when CommandPost Helper's global kill switch is armed) with **User-Input-Wins** priority for input-posting automations, a **Floating Safety Confirmation Pill**, **Private Single-App Capture** and **Screen Change Triggers**, **Per-App Automation Notes**, automatic secret redaction, a live **What Leaves Your Mac** privacy disclosure, **Diagnostics Doctor** and a 6-stage **Action Latency Profiler**.

**CommandPost v3.3.0 (8195)** included:

**🎉 New Features:**
- Added a **Roles-Based Final Cut Pro Audio Mixer & Loudness Suite** with a Dark Mode broadcast console and a compact **Workflow Extension** HUD, embedding 8 live Role Bus AUv3 strips plus a Master Bus inside one sandbox-safe **CommandPost Role Strip** extension with an explicit **Make Share Safe** live-audition safeguard, a WAL-safe library role index with exact active-project matching and live role-reassignment detection, FCPXML **Commit**, **Bake**, **Auto-Duck** and **Mix Stage** finishing, a full **ITU-R BS.1770-4 Loudness Suite** (11 delivery presets plus Custom, a 3-state **Hit Target** LED, role-anchored dialogue loudness, standalone **Check Export**, **Export Watcher** and a non-destructive audio-only remux fix), assignable action and MCP support, and motorised control-surface integration with clean quit reset.
- Added a standalone **ALE/CSV Metadata Import Tool** for existing **Final Cut Pro** clips, importing technical camera and colour metadata (including focal length, `ASC_SOP` and `ASC_SAT`) and custom **CommandPost Metadata View** properties alongside FCPXML without syncing, while carrying grading comments through to cuts-only EDLs, complete with preview and apply actions and MCP tools ([#3665](https://github.com/CommandPost/CommandPost/issues/3665)). Thanks iván de paz!
- Added a **Favourites** menu to the CommandPost app menu bar (next to **Control**), a separate **Favourites** sub-menu in the menu bar icon right-click contextual menu (after **Settings**), a **Favourites** section in Settings, assignable Favourites actions and scoped MCP tools. Thanks Iain Anderson!
- Added **Audio Layback** to replace the soundtrack of a **ProRes MOV** master with a revised **WAV** or **BWF** mix while passing through the original compressed picture and keeping source files intact, featuring sample-exact BWF timecode alignment, discrete or grouped mono, stereo, 5.1 and 7.1 channel routing, reusable delivery presets, waveform and meter auditioning, batch and **Watch Folder** intake, independent readback verification, **BS.1770** loudness, true-peak, silence, clipping and phase QC reports (CSV and PDF with SHA-256 checksums), assignable actions and MCP tools.
- Added the **CommandPost Motion Utilities** FxPlug 4 power pack for **Final Cut Pro** and **Apple Motion**, featuring an Inspector UI and built-in documentation, **Smart Drop Zone** and **Multi-Source Switcher**, **Smart Text** and typography controls, shapes, masks, safe-zone guides, auto-layout and a `.cube` **LUT Loader**, **Vision** object tracking and frame analysis, a **Motion Utilities** Settings view, 21 assignable actions and 9 MCP tools.
- Added **Script Alignment** to match **Fountain**, **Final Draft**, PDF and plain-text screenplays to recorded takes using **Final Cut Pro** transcripts, **DaVinci Resolve** Media Pool transcripts, transcript files or cached on-device speech recognition, with per-line take navigation across **Final Cut Pro**, **DaVinci Resolve**, **Adobe Premiere Pro** and **Avid Media Composer**, **Start / Reset / End** detection (including opt-in **Sync Footage** markers), **O.S. / O.C. / V.O.** and action cue markers, Media Composer line markers and subclips, PDF, HTML and CSV coverage and pickup reports, 19 assignable actions and 16 MCP tools.
- Added clean-room **Matroska** (`.mkv`) and **WebM** (`.webm`) reading to the **Cinema Format Reader** Media Extension alongside pure-Swift bitstream inspection for **HDR10**, **HDR10+**, **Dolby Vision** and **E-AC-3 JOC** metadata, plus three assignable actions and read-only MCP tools to check system decoder support and inspect media metadata.
- Added local-network **AirPlay** adaptive HLS Clean Feed streaming from **A/V Output** (with assignable actions, MCP controls and A/V Output toolbar and Settings controls) alongside the bundled `commandpost-cli` command-line tool inside **CommandPost Helper** (supporting `probe`, `mhl verify`, `fcpxml inspect`, `markers export`, `action list`, `action run` and `doctor`), installed via a non-destructive save-panel symlink installer with a Terminal command fallback.
- Added a **Pro Media Quick Look Player** inside **CommandPost Helper**’s Quick Look preview for supported video formats (including clips decoded by enabled Media Extensions), with play/pause, **J/K/L** shuttle and frame stepping, thumbnail scrubbing, source timecode, loop, mute, volume, audio level meters, format, codec, resolution, frame-rate and HDR badges and auto-hiding controls, while preserving the metadata card for stills, FCPXML and non-playable files, plus Settings defaults, an assignable action and MCP configuration.
- Expanded **FCPXML-to-AAF** audio turnover with an interactive pre-flight check, silent and unused clip handling choices, marker exports, **Pro Tools** clip comments and metadata, **Find Media** relinking, reusable delivery presets, batch export, assignable actions and MCP tools.
- Added native direct **DaVinci Resolve Mini Panel** support over USB and Ethernet with per-key lighting, dual 5-inch structured LCD labels, a graphical device panel, **Final Cut Pro** starter layouts, seven assignable Action and MCP hardware operations, a per-device ownership toggle, sleep and lock blackout, and automatic handback to **DaVinci Resolve** and **DaVinci Control Panels Setup**.
- Added **Blackmagic ATEM** switcher control, live tally button lighting, a live **Cut Logger** (compatible with ATEM Exporter logs) and **ATEM ISO** `.drp` to **Final Cut Pro** FCPXML 1.15 multicam or flattened project export, including camera originals and external audio attachment, audio routing presets, key and fade-to-black overlay reconstruction, offline export, media relinking, saved `.cpatem` projects, 31 assignable actions and matching MCP tools.
- Expanded **A/V Output Monitor** reference display QC with opt-in external display **refresh-rate matching** (with automatic restoration on pause, close, move or quit), **per-display SDR and HDR PQ `.cube` calibration** profiles, a real-time GPU **Field Combing QC** overlay and telemetry, and adaptive **GPU resource budget** controls across the monitor and **Pro Scopes**.
- Added sandboxed **Pro Media Spotlight** indexing (preserving nested folder grants, offline claims and Watch Folder arrivals) alongside **CommandPost Helper** Spotlight importer and Quick Look thumbnail/preview extensions covering 18 cinema and post-production formats, with Settings controls, assignable actions and MCP tools.
- Added a dark-mode **Diagnostics Console** accessible from the Menu Bar, Help menu, Activity, Settings and Search Console, featuring live error and status capture across actions, workflows, Watch Folders, CommandPost Helper, hardware, MCP and the External Action Bridge, automatic credential redaction, Copy Filtered, Plain Text, JSONL and PDF export, an on-demand `OSLogStore` snapshot, four assignable actions and three MCP tools ([#3635](https://github.com/CommandPost/CommandPost/issues/3635)). Thanks Producer Ben!
- Expanded **Watch Folders** with eight assignable actions and four MCP tools to create and retarget Watch Folders, route imports to the active **Final Cut Pro** library and event, perform guarded Connect, Append and Insert timeline placement, send opt-in review notifications with Approve and Skip buttons, and triage items from the Menu Bar or **Watch Folder Review** window ([#3635](https://github.com/CommandPost/CommandPost/issues/3635)). Thanks Producer Ben!
- Added **Final Cut Pro Timeline Multicam Clip & Angle Selection** actions and MCP tools to index and select timeline cuts by multicam source and active camera angle with atomic Helper selection and readback ([#3635](https://github.com/CommandPost/CommandPost/issues/3635)). Thanks Producer Ben!
- Added **Settings › Integrations** (with assignable actions and MCP controls) so you can choose which application, control surface and service integrations load on the next launch, including a streamlined **Final Cut Pro + Loupedeck CT** preset ([#3647](https://github.com/CommandPost/CommandPost/issues/3647)). Thanks Nariman Gafurov!
- Extended **Move Mouse to Screen Coordinates** with nine calculated screen position presets (top-left through bottom-right on either the main display or the display under the pointer) across assignments, the SwiftUI editor, Search Console help and MCP ([#3636](https://github.com/CommandPost/CommandPost/issues/3636)). Thanks David Peterson!
- Added single-action **Toggle Viewer Grid** and **Toggle Draggable Viewer Guide** actions (with MCP parity) to toggle the grid or individual guides without disturbing other active Final Cut Pro Viewer overlays ([#3634](https://github.com/CommandPost/CommandPost/issues/3634)). Thanks Bruce Snyder (Captvid)!
- Added a polite Mac App Store rating prompt using Apple’s native StoreKit review request after regular use when Settings opens, a permanent **Rate CommandPost on the Mac App Store** link in **Settings › Diagnostics & Licenses**, Search Console help and matching assignable actions and MCP controls.

**🔨 Improvements:**
- Added seamless **TourBox Elite** USB-to-Bluetooth handover so a single unit preserves its assignments, banks and vibration settings across cable swaps without changing profile storage, including linking units without a Bluetooth Device Information serial via **Find Over Bluetooth**, recognising `FFF3` characteristics and scan-response names, deferring the first-use **Find Over Bluetooth** countdown while macOS requests Bluetooth permission, redacting `00000001` factory serials in diagnostics, and keeping TourBox ports excluded from CyberMaster serial adapter listings.
- Updated new **Final Cut Pro** clip volume MIDI fader assignments (in both standard and Creator Studio editions) to map the full range from silence (−96 dB / −∞) through +12 dB with exact 0 dB unity and finer steps above −10 dB, while keeping existing saved mappings unchanged ([#3663](https://github.com/CommandPost/CommandPost/issues/3663)). Thanks Iain Anderson!
- Numbered **Monogram Core** buttons as **Button 1** and **Button 2** (preserving saved control IDs) and matched new **Scroll Mouse** and relative mouse move/drag defaults under **Speed** to the **Monogram Orbiter** and gamepad stick axes ([#3662](https://github.com/CommandPost/CommandPost/issues/3662)). Thanks Iain Anderson!
- Combined **Profiles** and **Startup** into a single **Profiles & Startup** section at the top of Settings (with **Show Welcome Again**, **What’s New**, login and profile folder controls), keeping existing section assignments, Search Console help and MCP section routing compatible.
- Updated **Help › CommandPost Help** (with matching `commandpost.help.open` action and MCP parity) to open the online CommandPost documentation directly in your default browser.
- Added **Avid Command|8** motorised fader motion to **Party Mode**, sharing Port 1 fairly between faders and visuals, retrying unavailable outputs and protecting fader parking.
- Expanded **Yamaha CC1** motorised fader support with per-track volume, gain and automation controls across **Adobe Audition** and **Logic Pro** (including **Logic Control** mode with optional DAW banks, ordered fader touch and unassigned-fader protection), plus broader fader-assignable actions and MCP parity ([#3639](https://github.com/CommandPost/CommandPost/issues/3639)). Thanks Juox Aeon!
- Updated **Send Final Cut Pro Library to iPad** to support **Final Cut Pro 13.0.1** (both standard and Creator Studio libraries) targeting **Final Cut Pro for iPad 4.0**, covering upgraded libraries and unsupported version pairs.
- Improved **Modify Marker** and **Marker Type Change** refusal diagnostics in **Final Cut Pro** to name the exact cause (such as no selected clip, multiple selected items, a storyline, unreadable clip timing, an unreadable playhead or a playhead outside the clip) ([#3655](https://github.com/CommandPost/CommandPost/issues/3655)). Thanks Vigneswaran Rajkumar!
- Added searchable **Search Console** help topics with direct action links for **Pro Media Spotlight & Quick Look**, **Motion Utilities** and **Safety**, improved equal-match ranking to prioritise the frontmost application and favour directly runnable actions over commands without a default shortcut, and added `AI`, `AI Help` and `Apple Intelligence` search keywords to **Settings › Menu Bar** ([#3658](https://github.com/CommandPost/CommandPost/issues/3658)). Thanks freppair!
- Upgraded **Final Cut Pro Draggable Viewer Guides** with 24-point numbered grips, hover and pressed hand cursors and reliable first-click dragging that keeps Final Cut Pro active, and expanded **Search Console** keywords and help for Viewer Grid and Guide actions ([#3634](https://github.com/CommandPost/CommandPost/issues/3634)). Thanks Bruce Snyder (Captvid)!
- Added assignable Read, Set and Reset actions and scoped MCP read/write controls for **Loupedeck CT** continuous 2D wheel screen dragging, and sorted MCP JSON reply keys deterministically ([#3646](https://github.com/CommandPost/CommandPost/issues/3646), [#3647](https://github.com/CommandPost/CommandPost/issues/3647)). Thanks Nariman Gafurov!
- Improved **Final Cut Pro** Motion Template and content scan error diagnostics in Settings and `fcp.content.rescan` with clear typed failure details and catalogue retention status ([#3634](https://github.com/CommandPost/CommandPost/issues/3634)). Thanks Bruce Snyder (Captvid)!
- Hardened baseline stability and compatibility across archive packaging, embedded Media Extensions, Motion OpenFX conversions, SRT and AirPlay VoiceOver labels, persistent import dialogs, ordered undo and MIDI delivery, moved blocking media sample reads onto a shared cancellation-safe decode pool, and refined **Keyboard Shortcuts** permission checklist wording on macOS 27.3.

**🐞 Bug Fixes:**
- Fixed **ALEXA Classic ARRIRAW** (`.ari`) sequences showing false colour, variable truncated clip lengths and intermittent black clips by negotiating 16-bit half-float (`64RGBAHalf`) intermediates exclusively, opening sequence frames on demand with retry handling and bounding playback sibling readers ([#3661](https://github.com/CommandPost/CommandPost/issues/3661)). Thanks jeffreysundin!
- Fixed the **Logitech Options+ and Loupedeck 6.5** (`LogiPluginService` 6.5) plugin failing to locate `CommandPostLogiBridge` when loaded from a detached plugin path, and added **CommandPost v2** **Loupedeck CT** Trim and Select migration guidance ([#3664](https://github.com/CommandPost/CommandPost/issues/3664)). Thanks FlowEdit!
- Fixed filled **SF Symbols** losing their interior cutouts and square SF Symbols stretching in the **Icon Designer** and on hardware labels by drawing symbols in monochrome at their natural proportions with uniform scaling and alpha-preserving tinting ([#3660](https://github.com/CommandPost/CommandPost/issues/3660)). Thanks Iain Anderson!
- Fixed the **Icon Designer** `+ Add` layer menu clipping at narrow pane widths and improved layer toolbar, selection and nudge layout in compact Settings panes.
- Fixed **Party Mode** stop cleanup (restoring profile pixels, clearing Tangent Arc displays and parking temporary sessions cleanly) and added a universal quit reset across assigned control surfaces that blanks screens, turns off button lights and parks eligible motorised faders to the bottom while respecting **Motors Off** and **Pause Output** settings.
- Fixed the **A/V Output Monitor** stretching the video frame in Fit mode, losing responsive controls and failing to draw Overlays and Safe Guides after closing, reopening and resizing the window, and aligned toolbar, action and MCP **Safe Guides** to the corrected 93% and 90% frames ([#3642](https://github.com/CommandPost/CommandPost/issues/3642)). Thanks FernKraft!
- Fixed repeated **Final Cut Pro** **Adjust Custom Speed** turns from the **Loupedeck CT** stalling on subsequent turns by protecting pending speed text drafts, verifying the selected clip and speed handle before confirming changes, and negotiating ordered turns with CommandPost Helper ([#3643](https://github.com/CommandPost/CommandPost/issues/3643)). Thanks Nariman Gafurov!
- Fixed **Move the Playhead by Frames** stalling in **Final Cut Pro** Compound and Multicam clips by fencing relative moves against sequence identity and timing when no project UID is reported ([#3652](https://github.com/CommandPost/CommandPost/issues/3652)). Thanks Robert Black!
- Fixed **Batch Rename** failing on **Final Cut Pro** Browser projects when the Info Inspector switches to Project Properties by editing and verifying the Browser Name field against the project header and reporting multi-selection restoration status cleanly ([#3653](https://github.com/CommandPost/CommandPost/issues/3653)). Thanks Vigneswaran Rajkumar!
- Fixed **Device Doctor** falsely listing `WindowServer` and macOS system processes as port or USB conflicts for **duckyPad**, updated the status badge to **Permission required**, and updated Input Monitoring guidance so **Allow Input Monitoring** opens System Settings and prompts you to relaunch CommandPost ([#3654](https://github.com/CommandPost/CommandPost/issues/3654)). Thanks Vigneswaran Rajkumar!
- Fixed **Search Console** listing hidden or drifted **Final Cut Pro** Logic audio effects (such as `DeEsser` instead of `DeEsser 2`) and failing to apply audio effects like **Compressor** due to mismatched theme prefixes, updating Logic and Audio Unit rules to match Final Cut Pro 12.3–13.0.1 ([#3656](https://github.com/CommandPost/CommandPost/issues/3656), [#3657](https://github.com/CommandPost/CommandPost/issues/3657)). Thanks freppair!
- Fixed **Search Console** effects failing with `"The Timeline visibility is not readable from a live control"` and stalling the Effects pane when large **Final Cut Pro** libraries are open by omitting Browser Filmstrip clips and List selection from installed-content reads ([#3659](https://github.com/CommandPost/CommandPost/issues/3659)). Thanks freppair!
- Fixed a **CommandPost Helper** Accessibility `AXChildren` 2,048-item snapshot limit that could block **Adjust Timeline Zoom** and Audio Inspector **Set / Adjust Volume** when large Final Cut Pro Browser filmstrips are open.
- Fixed portrait (9:16) **Final Cut Pro** projects stretching horizontally over **A/V Output** and on iPhone by adding native `1080×1920` and `2160×3840` vertical rasters across all colour spaces, preserving aspect geometry through the Mac relay, clean feed, encoder and iPhone Fit and Fill viewer, and reading format clean apertures directly ([#3649](https://github.com/CommandPost/CommandPost/issues/3649)). Thanks muyusufatay!
- Fixed **Final Cut Pro 13.0.1** (both standard and Creator Studio editions) being excluded from **Final Cut Pro Advanced Preferences**, ensured copies in the Trash are skipped when reading closed editions, and kept the **Quick-Toggle Toolbar** bound to the frontmost edition ([#3648](https://github.com/CommandPost/CommandPost/issues/3648), [#3649](https://github.com/CommandPost/CommandPost/issues/3649)). Thanks Matthieu Laclau and muyusufatay!
- Fixed **Search Console** failing to apply installed Final Cut Pro effects, markers, timeline and project actions and panel toggles when the **Timeline** toolbar button is absent (such as in **Final Cut Pro Creator Studio 13.0.1**), and allowed the Effects browser grid to redraw after restoring filters before hiding remembered browsers and the Timeline ([#3650](https://github.com/CommandPost/CommandPost/issues/3650), [#3629](https://github.com/CommandPost/CommandPost/issues/3629)). Thanks freppair!
- Fixed intermittent **No Signal** warnings in **OmniScope** and other A/V Output consumers when pausing a **Final Cut Pro** timeline or Browser clip by continuously pacing held frames with monotonic timestamps across pauses, handovers, late-joining readers and format switches ([#3637](https://github.com/CommandPost/CommandPost/issues/3637)). Thanks FernKraft!
- Fixed **A/V Output Monitor** **HML Split** vectorscopes stretching horizontally and overlapping labels by keeping all three plots 1:1 circular with aligned traces, graticules, pill labels and colour pins across wide, square and portrait panes (switching cleanly between 3-column horizontal and 3-row vertical layouts) on macOS, iPadOS and visionOS ([#3638](https://github.com/CommandPost/CommandPost/issues/3638)). Thanks FernKraft!
- Fixed greyed-out **Final Cut Pro** library packages in the **Master Library Search** destination picker and fixed multicam import timing, black playback and disabled-angle or stale-ID preflight warnings across 23.976, 24 and 29.97 DF/NDF projects ([#3640](https://github.com/CommandPost/CommandPost/issues/3640), [#3641](https://github.com/CommandPost/CommandPost/issues/3641)). Thanks FernKraft!
- Fixed the **CommandPost** menu bar menu and Attached or Floating **Search Console** opening on the wrong display in multi-display setups, including stacked and overlapping screens, hidden or obstructed menu bars and disconnected displays ([#3645](https://github.com/CommandPost/CommandPost/issues/3645)). Thanks Nariman Gafurov!
- Hardened **CommandPost Helper** lifecycle, queue, status and command-set cache memory management (bounding command-set invalidation, retiring cancelled Final Cut Pro waiters, skipping redundant cold status file probes, refreshing localisation lists after bundle updates and fixing Italian, Korean and Traditional Chinese command-set matching) ([#3644](https://github.com/CommandPost/CommandPost/issues/3644)). Thanks Nariman Gafurov!
- Fixed intermittent stalls and duplicate overwrite prompts in **Export Timeline Index as CSV** and **Export Browser Columns as CSV** by checking saved-folder filename collisions off the main thread, showing live Activity progress with Cancel and Show Dialog, and letting the native Save panel handle Replace once ([#3635](https://github.com/CommandPost/CommandPost/issues/3635)). Thanks Producer Ben!
- Fixed **Find Paired Dial** (and TourBox and Pilot Pro Bluetooth searches) returning silently while Settings preview mode is active, fixed Bluetooth discovery of renamed **Ulanzi D100H** dials and remembered **TourBox Elite** aliases, and fixed **Final Cut Pro Advanced Preferences** per-edition readback past 40 rows and stale-read overwrites ([#3634](https://github.com/CommandPost/CommandPost/issues/3634)). Thanks Bruce Snyder (Captvid)!

**CommandPost v3.4.0 (8196)** includes:

**🎉 New Features:**
- Added native direct **DaVinci Resolve Advanced Panel** control surface support via a pure-Swift 6 multi-module USB driver spanning all three console modules — **Left** (`1edb:da02`), **Centre** (`1edb:da04`) and **Right** (`1edb:da00`) — with 195 keys, 165 RGB-lit keys (16-entry colour palette per module), 39 turn-and-push knobs, four trackballs and rings, a T-bar, a jog/shuttle search dial and five pixel-addressed `640×480` colour LCD screens (60 soft controls with differential updates). Includes local per-Mac module grouping in **Hardware Settings** (**Console Modules** › **Group Modules**, never written to profiles, exports or MCP replies), cold-start and ownership diagnostics without bundling or uploading firmware, automatic handback to **DaVinci Resolve**, **DaVinci Control Panels Setup**, panel firmware updates and the DaVinci panel service, quit, sleep and screen-lock blackout, a 3-piece graphical vector device panel with **Left**, **Centre** and **Right** tabs and switchable **Original** and **2020** key legends, an interactive simulator, **Final Cut Pro** starter layouts (Colour Wheels, Colour Board, Colour Adjustments and Editing) and full Action and MCP parity (`surface.hardware.blackmagic.advanced-panel.*`). Built and tested against a simulated console only (no physical console has been tested yet) — TestFlight and App Store users with physical Advanced Panel hardware are invited to test all six hardware checklist areas and share their copied diagnostic report: (1) cold start from full power loss, (2) Mac App Store sandbox USB access and Resolve/daemon ownership handback, (3) physical input across every key, knob, trackball, ring, T-bar and search dial (Original and 2020 caps), (4) RGB lamps and all five LCD screens, (5) quit blackout and sleep/wake lifecycle, and (6) agreement between the diagram, simulator and physical console in Final Cut Pro.
- Added **Auto Sequence** for **Final Cut Pro** (`fcp.xml.auto-sequence`) to rebuild exported FCPXML 1.13–1.15 projects in original source timecode order for source-timecode sync maps and Metadata Burn-In dailies sequences that preserve exact source timecode for clean relinking, stacking overlapping clips as connected clips with transitive overlap grouping, preserving sequence formats on moved clips, supporting optional **Remove Gaps**, handling untrimmed clips, standard clips, compound, multicam and synchronised clips, auditions and linear retimes, validating output against Apple’s FCPXML DTDs, and reporting every omitted item with its reason ([#3667](https://github.com/CommandPost/CommandPost/issues/3667)). Thanks iván de paz!
- Added **Titles to Keywords** (`fcp.xml.titles-to-keywords`) and **Create Titles from Text** (`fcp.xml.titles-from-text`) alongside a unified **FCPXML Tools** window (with drag-and-drop, paste, report preview, direct send to Final Cut Pro, drag-out and save), turning titles connected over a timeline into merged keyword ranges on the underlying Browser clips (including compound, multicam and synchronised clips) with configurable frame handles, optional `FAVORITE` and `REJECT` rating conversion, new-event or merge-into-existing-event output, Basic Title project generation from text lists (up to 500 titles), Watch Folder support, assignable actions and five dedicated MCP tools ([#3667](https://github.com/CommandPost/CommandPost/issues/3667)). Thanks iván de paz!
- Added deep **Adobe InDesign** desktop support (`indesign.*` for Adobe InDesign 22.0.1 and later via the optional **CommandPost Helper**, with zero new entitlements and zero Adobe cloud calls), featuring 57 fixed scripted actions (documents, pages and spreads, view and zoom, layers, tools, preflight, and non-overwriting PDF and IDML export), 54 reviewed English menu bar items, 50 reviewed Default shortcut-set keys guarded against typing into active text stories, dialogs or sheets, 9 bounded idle display state fields (document name, unsaved changes, current page, current spread, zoom, active layer, active tool, selection kind and preflight errors), an opt-in local `.jsx` and `.idjs` **Run Script File** runner (`indesign.script.run-file`, verified per run by canonical path, user ownership, size limit, compiled-script refusal and SHA-256 digest, cleared on layout export and off by default for AI assistants, external plug-ins and automations), and full Action and MCP parity; English menus are required for menu and shortcut-set actions, and live Apple Event and Accessibility desk verification remains owed once Automation consent is allowed ([#3668](https://github.com/CommandPost/CommandPost/issues/3668)). Thanks Iain Anderson!
- Added an opt-in **Resting Clock** wheel widget for **Loupedeck CT** and **CT v2** in **Hardware Settings** (off by default, stored locally per profile and device without altering portable layouts) displaying local time and configurable date formats (`System`, `12-hour` or `24-hour` time; `Day and month`, `Month and day`, `Year-month-day` or `No date`) after five seconds of wheel inactivity with live timezone and locale refresh, instant first-gesture control restoration, priority preservation for preview, Party Mode, power management and quit blanking, three assignable actions (**Read**, **Set** and **Toggle Resting Clock**) and three scoped MCP tools (`loupedeck_wheel_clock_get`, `loupedeck_wheel_clock_set`, `loupedeck_wheel_clock_toggle`), alongside **Google Antigravity** support in **AI Coding Agent Status** (`mac.ai-agent.status` and **All Agents**) via per-conversation atomic signal-folder JSON files or the authenticated loopback webhook, with **Copy Google Antigravity Hook Snippet** in **Settings › AI Coding Agents** (`~/.gemini/config/hooks.json` `PreInvocation` and `Stop` handlers) and a matching assignable action; physical CT checks and live Antigravity hook testing remain queued, and two separate clarifying questions remain open on [#3646](https://github.com/CommandPost/CommandPost/issues/3646). Thanks Nariman Gafurov!
- Added optional **AJA SDI and HDMI** Rec. 709 SDR video playout support alongside **Blackmagic Design DeckLink** in **Settings › A/V Output** and the **A/V Output Monitor** inspector, powered by a dedicated, separately signed bridge process inside **CommandPost Helper** (build 8196 or later) and the user’s separately installed **AJA Retail Driver**, with shared single-route hardware reservation across AJA and DeckLink, live owner health monitoring, four assignable actions and the read-only `aja_status_get` MCP tool. This initial release covers Rec. 709 SDR video playout only (capture, HDR, audio and embedded timecode are not yet included); driver access and physical SDI/HDMI hardware verification (including multi-channel format switching) remain subject to live hardware testing.

**🔨 Improvements:**
- The **Final Cut Pro Workflow Extension** now persists your active panel selection (including the **Roles Mixer** and every extension tool) across closing and reopening the window and relaunching Final Cut Pro, holding the Roles Mixer’s place while reconnecting to a mix, retrying Automation access checks cleanly, and adding assignable **Show Workflow Extension Panel** and **Read Workflow Extension Panel** actions with MCP support through `action_execute`.
- Extended the **Roles-Based Final Cut Pro Audio Mixer** **Load FCPXML** action (`fcp.mixer.load`) and MCP workflow to accept inline FCPXML project text directly alongside local file selection.

**🐞 Bug Fixes:**
- Fixed the **Roles-Based Final Cut Pro Audio Mixer** empty-state message sitting off-centre in both the standalone console and compact Workflow Extension HUD by centring it across the visible canvas independently of the scrolling strip deck while respecting the Loudness sidebar.
- Fixed dragging **Final Cut Pro** Library projects onto the **Roles-Based Audio Mixer** by adding a shared drag-and-drop canvas across both the standalone window and the Workflow Extension panel (empty and loaded states) supporting Final Cut Pro projects, `.fcpxml` files and `.fcpxmld` bundles up to 4 MiB with visual drop highlighting.
- Fixed the **Load FCPXML** file chooser failing to appear visibly or ignoring repeat clicks by presenting anchored, cancellable host-window file panels in both CommandPost and the Workflow Extension.
- Fixed **Follow Project** in the **Roles-Based Audio Mixer** hiding the `.fcpbundle` permission sheet behind Final Cut Pro or dropping updates mid-read by bringing CommandPost forward when a new read-only library grant is needed, remembering verified library grants per Final Cut Pro edition for silent repeat reuse, validating the active project before replacing an existing watch, keeping per-edition tracking across panel reconnections, and replaying pending timeline changes once a Follow check finishes.

I'm also currently working on **CommandPost v3.5.0** with some new features and bug fixes as requested from our community. Thanks team!

You can buy **CommandPost v3** on the Mac App Store today! You can learn more on the [CommandPost Website](https://commandpost.fcp.cafe).

**SpliceKit v4.2.0 (Build 4)** was also released:

**🎚️ Roles Based Mixer:**
- **Built in on Apple silicon.** Mix roles, subroles and the master bus directly in your timeline. Choose **Splices → Roles Based Mixer → Show Role Mixes**, then press **Command-8** to open the mixer beside the viewer. You’ll find the illustrated manual under **Roles Based Mixer Help**, even when you’re offline.
- **Upgrading from the plug-in?** SpliceKit keeps your saved mixes and your on/off setting, and skips the older plug-in. The mixer is on by default for new users. While it’s enabled, **Command-8** opens the mixer in place of Final Cut Pro’s Audio Enhancements.
- **Hardware faders through [CommandPost 3](https://commandpost.fcp.cafe/).** Control eight strips at a time, switch banks, adjust levels and pan, solo or mute roles, and start or stop playback. Arm a strip to record automation in the current project. Hardware control is off by default. Open **CommandPost Setup Help** in the mixer menu for [setup and control mappings](https://github.com/latenitefilms/SpliceKit/tree/4.2.0-build-4/Sources/RolesBasedMixer#hardware-faders).

**🐞 Bug Fixes:**
- Projects with gaps or custom audio roles can play again. **Show Role Mixes** preserves the project’s duration. Hiding mixes and bypassing effects now respect saved settings.
- **Duplicate**, **Snapshot** and **Convert to Native Mix** now follow the correct project copy and carry over its mixes.

Thanks to [Brian Cassin](https://github.com/bcassin) of InnerParakeet for [PR #7](https://github.com/latenitefilms/SpliceKit/pull/7). We adapted hardware control from [Roles Based Mixer 1.2.2](https://github.com/InnerParakeet/roles-based-mixer/tree/v1.2.2) and tested it with simulated controls and CommandPost 3.2.3’s DAW Bridge code. Physical hardware remains unverified.

You can download and learn more on the [SpliceKit Website](https://splicekit.fcp.cafe).

In other news, [fcp2aaf v26.12.03](https://fcp2aaf.com/changelog/) came out on Wednesday. There are some welcome improvements for anyone sending a Final Cut Pro edit to sound post, including better handling of retimed clips, dissolves across different roles, volume keyframes and fades.

Sections muted within a clip now travel as separate AAF clips with their gain turned all the way down, so the sound editor can bring them back if needed. As always, it's worth checking the converted session and the conversion report before handing it over.

James Olusoga has released [fcp-mcp-server v0.48.0](https://github.com/DareDev256/fcp-mcp-server/releases/tag/v0.48.0).

There's a really handy new feature for anyone using AI tools to work with FCPXML. You can keep an approved cut as your reference and ask for a summary of what's changed in a later export, including edits to clip timing, markers, titles and roles.

The tool can also produce an HTML report of an editing run, including what was done and how to undo each step. It's an open-source FCPXML tool, rather than a plug-in that controls the live Final Cut Pro timeline. It's an interesting approach to keeping track of the changes an agent makes to your edit.

There's also a new addition to the [FCP Cafe Tools directory](https://fcp.cafe/ecosystem/tools/#lutloom): LUTloom, a free browser-based utility for creating a .cube LUT from a before-and-after pair of the same photo. The maker reports testing the LUTs in Resolve and FFmpeg, but not yet in Final Cut Pro. An interesting little tool to experiment with on a spare clip!

**Developer-submitted workflow note (Qiming Wang, Siu):** When starting with a folder of travel clips, describe the film you want to make, then review the proposed story and selected shots. The developer’s [76-second Australia demo](https://siu.siuwork.com/en/demo/australia/) shows music alignment (00:16), a story revision (00:40), a single-shot replacement (00:56) and export (01:06). The exported MP4 can be brought into Final Cut Pro as a reference while editing the original clips. It is a flattened video, not an editable FCPXML timeline or a Final Cut Pro Workflow Extension. [Siu is in the Tools directory](/ecosystem/tools/#siu).

Have a wonderful Christmas! 🎄

Onwards & Upwards!

[!button text="Discuss this news item" variant="info"](news/20261225/#discuss-this-page)

---

!!!tip Sponsored
Native Blackmagic RAW support in Final Cut Pro.<br />
[Download BRAW Toolbox](https://brawtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

### [23rd December 2026](/news/20261223)

Happy Wednesday! 👋

It's super interesting... whilst LLMs never really benefited **CommandPost v2**, since LLMs have become mainstream we're now seeing a lot more pull requests to FCP Cafe!

FCP Cafe now has [62 contributors](https://github.com/CommandPost/FCPCafe/graphs/contributors)! 🥳

Thanks to EVERYONE who's added stuff to FCP Cafe!

My original intention for FCP Cafe was to just build a platform that everyone else ran and did all the hard work, haha.

Alas, it never really became that, and FCP Cafe really just became "my voice" - but it's still awesome to see people contributing apps, updating FAQ items, and correcting things in my news posts.

I can't wait to see how FCP Cafe evolves in 2027!

There's a few exciting things happening the Final Cut Pro land in this lazy holiday week!

First up... **Time in Pixels** has some exciting news...

> **Final Cut Pro meets OmniScope 🫶**
>
> Want to monitor your edit with professional video scopes directly alongside Final Cut Pro? With Nobe OmniScope A/V Output, you can connect Final Cut Pro to OmniScope and follow your timeline in real time.
> Merry Christmas from all of us at Time in Pixels! Wishing you a wonderful holiday season.

![](/static/time-in-pixels-scopes-fcp-1.jpg)

![](/static/time-in-pixels-scopes-fcp-2.jpg)

![](/static/time-in-pixels-scopes-fcp-3.jpg)

![](/static/time-in-pixels-scopes-fcp-4.jpg)

![](/static/time-in-pixels-scopes-fcp-5.jpg)

![](/static/time-in-pixels-scopes-fcp-6.jpg)

You can download and learn more on the [Time in Pixels website](https://timeinpixels.com).

Whilst **CommandPost v3** also has scopes built-in, **Tomasz (Tom) Huczek** is an absolute genius in this department, so I would absolutely try out this solution first!

There's a new audio mixer for Final Cut Pro! 🥳

**Russ Hughes** from **Production Expert** has released [FCP Mixer Pro](https://www.production-expert.com/fcp-mixer-pro), a free public beta that gives you channel faders, automation, Audio Unit inserts and sidechain ducking. Assign clips to a mixer channel and control them together rather than adjusting each clip individually.

**Beta 142** adds a dedicated loudness panel. Its **Hit Target** finishing tool uses a master effect on a compound clip, while **Check Export** measures the actual exported file and can save a corrected copy without changing the picture or original export. The live meter is an approximation, so the developer recommends measuring the finished deliverable before QC.

It's been tested by the developer with Final Cut Pro 13 on Apple silicon and macOS 27. This is still a beta with no formal support, so try it on a spare project first.

You can learn more on the [FCP Mixer Pro website](https://www.production-expert.com/fcp-mixer-pro).

Funnily enough, whilst Russ Hughes has been working on this, and Brian Cassin has been working on adding a mixer to SpliceKit, I've also been working on a CommandPost v3 update with an audio mixer.

This is actually something I've been tinkering with for years, and was originally going to be released as a standalone product (it even had it's own channel on the FCP Cafe Discord) - but before LLMs, Audio Units were HARD. Audio development was this black box, that very few understood - myself included.

However, now with Claude, Codex, Gemini and Grok - you can basically build anything - so I've been doing just that with CommandPost v3's audio mixer. I'm still working on it as I write this post, but it's scheduled for the next **CommandPost v3.3.0** release.

I've also been working on a major **Marker Toolbox v2** update, which is currently awaiting App Review approval.

I'm also working on a new **LateNite Animator v1** product, which is NEARLY ready for TestFlight testing.

In other news...

Here's a handy FREE and open source tool from Mike Cerisano: [BitMatch](https://bitmatchapp.github.io/).

It lets you offload a camera card to multiple physical drives at once, so you can make a working copy and a separate backup before you start editing. You can queue the next card while the first one copies, too.

BitMatch has four verification modes. The **Standard** mode reads each copy back and checks its SHA-256 checksum against the card, whereas **Quick** checks file sizes only. You can export PDF, CSV or JSON reports and keep ASC MHL records alongside the footage for the handover to post.

The Mac app requires macOS 15.5 or later. There's also an iPhone and iPad **TestFlight alpha**, which can copy directly to connected drives or remotely control the Mac app.

Another handy addition to the [FCP Cafe Tools directory](/ecosystem/tools/#kinoq) is **KINOQ**, a standalone Mac app by Daisuke Odawara for keeping track of productions. One particularly useful idea: record which SSD and folder each project lives on, so when a client comes back for another version months later, you know which drive to get off the shelf. It also tracks shoot prep, missing edit assets, deadlines and who needs to act next. It's a planner, not a backup or relinking tool.

Apple has also released **macOS Golden Gate 27.3.1**, **Tahoe 26.7.5**, **Sequoia 15.8.5** and **Sonoma 14.8.10**, along with Safari 27.3.1 for Tahoe and Sequoia. These are security updates rather than Final Cut Pro updates. If you're doing maintenance over the holidays, you can install the relevant patch without jumping to a new major version of macOS. See [Apple's security release notes](https://support.apple.com/en-au/100100).

And for an interesting post-production read, [Variety Australia](https://au.variety.com/2026/film/news/ben-affleck-netflix-ai-animals-interpositive-deal-43911/) reports that Ben Affleck was asked to remove AI work from *Animals* while Netflix was negotiating to buy InterPositive, then asked to restore some of it just two weeks before the film came out. Affleck recounts this in [a conversation with Nicholas Thompson](https://www.iheart.com/podcast/1333-the-most-interesting-thin-245468708/episode/ben-affleck-on-how-ai-will-change-movies-352364964/). It's an interesting reminder that deciding whether and how to use new tools on a film can be as much a creative and production decision as a technical one.

Thanks team! 👋

[!button text="Discuss this news item" variant="info"](news/20261223/#discuss-this-page)

---

!!!tip Sponsored
Gyroscope Stabilisation in Final Cut Pro.<br />
[Download Gyroflow Toolbox](https://gyroflowtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

### [22nd December 2026](/news/20261222)

Happy Tuesday! 👋

Lots of updates today! 🥳

I'm also still working on a massive **CommandPost v3** update, major **Marker Toolbox** update, and a new **LateNite Animator** product for Mac and iPad! 🤯

**Transfer Toolbox v2.1.1** is out now!

**🔨 Improvements:**
- Added support for converting Final Cut Pro v13.0.1 (for Mac) and Final Cut Pro Creator Studio v13.0.1 (for Mac) libraries to Final Cut Pro Creator Studio v4.0 (for iPad).

You can learn more and download on the [Transfer Toolbox website](https://transfertoolbox.fcp.cafe).

**Jumper v2026.12.20** is out now! 🥳

**🥳 New Features:**
- DaVinci Resolve: multicam clips are finally supported in Resolve!
- People: select one or many faces from a face group and move them to another named person.
- Face grouping: a new strictness slider lets you pick a point between the presets when regrouping. Thanks Stoyan!
- AI agents can read your tag collections, create new ones and save moments to them.
- Filter the media table by Summary Analysis. Thanks Stoyan!
- A snazzier redesigned Jumper launcher app for macOS.

**🔨 Improvements:**
- Premiere Pro: Match frame now searches exactly what the Program Monitor shows, titles, effects and speed changes included. Thanks Max B!
- When a Jumper search result's file isn't in your project, the warning message now offers to add it.
- Avid: speech results in sync clips with pre-roll land where they're heard, also when the master clips' bin isn't loaded. Thanks Pablo R!
- Avid: timelines written by AI agents give each audio track its own channel of the clip. Thanks Pablo R!
- Jumper's media table reliably shows file durations, not just after a file is analyzed.

**🐞 Bug Fixes:**
- Visual results from 23.976, 29.97 and 59.94 fps clips land on the exact frame Jumper shows, instead of up to 3.6 seconds early an hour into a clip. This fix affects Jumper in Premiere Pro, DaVinci Resolve and using Jumper via AI agents.
- Drag-and-dropped items from a Jumper search result to the timeline now behave the same as Jumper's "Add to timeline" button.
- Final Cut Pro: jumps to frames in phone clips with odd frame rates (e.g. 30.02 fps) land on the right frame, and so do results in 23.976, 29.97, 59.94 and drop-frame clips after Jumper restarts.
- Premiere Pro: fix an issue where multicam clips would not be detected/usable in Jumper when they were in a bin (not root of project).
- Regrouping more than 100,000 faces at Loose no longer puts everyone in one group. Thanks for reporting Mr. Berns!
- Summary Analysis (macOS for now, Windows in the next update): summaries that follow the transcript's language now come out in Russian, Cantonese, Thai, Hindi, Malay, Filipino, Persian and Darija (written in Arabic), not English. The same goes for Chinese, Japanese, Korean, Vietnamese and Arabic transcripts made before the December 13 update.
- Settings are no longer lost when the disk is full, or on Windows while antivirus reads the file.
- Plus many other small improvements and bug fixes!

You can download and learn more [here](https://getjumper.io/?ref=fcpcafe).

**SpliceKit v4.1.0 (Build 3)** is out now!

Whilst **CommandPost v3** is now closed source (and heavily tested), SpliceKit is now our open source community driven experiment.

Most of the changes below were submitted by the SpliceKit Community, and pretty much all generated by LLMs. 🤯

**⚠️ Before You Update:**
- Move any copy of the 4.0.1 audio ducking example out of `~/Library/Application Support/SpliceKit/lua/auto/` before launching the enhanced editor. It can run at startup and silence an entire clip. Updates preserve your existing scripts. Use the patcher’s **Migration Guide…** to [switch to the versioned example and helper together](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#updating-lua-examples).

**🔨 Improvements:**
- **Installation and recovery**. New installations and rebuilds require internet access and [Apple’s Command Line Tools or Xcode](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#apple-command-line-tools) to build a verified setup helper, with guided installer prompts and recovery instructions. Update, Repair and Restore work without a compiler. Keep any recovery folder shown after an interrupted replacement; Uninstall moves only the selected enhanced editor to the Trash. See [Setup and recovery](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#updating-or-removing-splicekit).
- **Roles Based Mixer 1.1**. Turning the mixer off now saves and hides verified mixes as projects open, and turning it on restores them; a pending restore keeps its saved mute and shows **M!** on the strip. Convert to Native Mix works on a confirmed duplicate, places subroles inside the compound and roles outside, and stops before any compound edit if it cannot read a connected clip or a subrole’s parent role. This [optional plug-in](https://github.com/latenitefilms/SpliceKit/tree/4.1.0-build-3/Plugins/RolesBasedMixer) installs separately on Macs with Apple silicon; keep the original project, review the conversion report and listen to exports. Thanks to [Brian Cassin (bcassin)](https://github.com/bcassin) of InnerParakeet for [PR #6](https://github.com/latenitefilms/SpliceKit/pull/6).
- **Audio automation**. Both MCP servers can write a linear volume keyframe at the playhead and verify the stored key and curve, stopping on an unconfirmed write instead of falling back to a constant volume. The standalone mixer requires a compatible bridge and disables stale controls after a lost connection.
- **Transcripts**. Format 4 transcripts remain readable. [Transcribe the current timeline again](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#text-based-editor) before deleting or moving words or removing pauses; untranscribed speech stays protected through later edits.
- **Editing safeguards**. Preview Command Palette requests with Tab and confirm with Return. Timeline ranges are marked like Final Cut Pro In/Out and verified on read-back, preserving snapping and empty-selection state. Batches and deferred edits stay bound to the project and selection they were submitted for and report progress for each action. SpliceKit leaves insufficient-media transition prompts to you. Transcript and scene edits require precise change timestamps on local APFS for the original media. See [Before applying an edit](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#before-applying-an-edit).
- **Interchange**. FCPXML and OpenTimelineIO imports distinguish acceptance from confirmed import. Exports create a new file by default; replacing an existing file requires explicit permission, and the [replaced file is kept](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#recovering-a-replaced-export) in a hidden folder beside the output.
- **Preferences**. Setup and startup leave Final Cut Pro’s Cloud Content preferences unchanged.
- **SpliceKit Patcher 4.1.0 (Build 3)**. The patcher and developer commands coordinate changes across editions and verify each replacement before retiring the previous files. See [Developer deployment and recovery](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#developer-deployment-and-recovery) and the full [changelog](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/CHANGELOG.md).

You can download and learn more on the [SpliceKit Website](https://splicekit.fcp.cafe).

In other news...

[ATEM TO FCP 2.0](https://apps.apple.com/au/app/atem-to-fcp/id6760610577) reworks how an ATEM ISO recording becomes an editable Final Cut timeline. You can now assign several camera-original clips to each ATEM input and sync them by waveform or timecode, including when a camera stops and starts. If you cut a show live but recorded better-quality originals in the cameras, you can keep the live cuts and swap in that footage for the edit. [Marco Bucci’s workflow guide](https://www.marcobucci.eu/atem-to-fcp.html) shows how it fits together.

[Reference X 1.9.2](https://apps.apple.com/au/app/reference-x/id1291743117) can now play Blackmagic RAW clips if you have Blackmagic RAW 6.1 or later installed. Handy if you’re checking source footage alongside a Final Cut project. This is playback in Reference X, not a change to how Final Cut imports BRAW.

[Brent Schooley shared a walkthrough of Cutroom](https://x.com/chefbrent/status/2134098397699231957?s=20), an internal video review tool he built at OpenAI. Reviewers leave timecoded notes and mark the batch as ready. His dot then sends those notes back to the original Codex editing session to make a revision. Brent says he edited the walkthrough with the same workflow. The clever bit is that the reviewer decides when the notes are ready, rather than kicking off a new cut with every comment.

For a longer read, there’s Elad Gil’s [AI 10X in 2027](https://blog.eladgil.com/p/ai-10x-in-2027). The headline is a prediction. The part that feels more immediately useful to a post team is his point that tools can improve much faster than people change how they work. A better tool doesn’t, on its own, make for a better handoff.

Thanks team! 👋

[!button text="Discuss this news item" variant="info"](news/20261222/#discuss-this-page)

---

!!!tip Sponsored
**Keyframe Toolbox brings full keyframe animation graphs to Final Cut Pro.**\
Way beyond simple easing, Keyframe Toolbox offers advanced animation control with support for oscillations, bounces, user presets, linking animation to audio, 360° reframing and now speed ramping. More updates coming soon — [grab it from the Mac App Store now](https://apps.apple.com/app/keyframe-toolbox/id6759331578)!
!!!

---

### [19th December 2026](/news/20261219)

Happy Saturday! 👋

It's holiday time! Yay! 🥳

Yesterday was my last official work day of the year (although I still need to do accounting/payruns on Monday) - so I'm officially on holidays! Yippee!

There's been two CommandPost releases since my last post. I've mainly been concentrating on user feedback, bug fixes and user interface improvements.

**CommandPost v3.2.2 (8193)** contains the following changes:

**🎉 New Features:**
- Added an opt-in, App Sandbox-safe **Virtual Mackie Control** (`CommandPost MCU`) CoreMIDI **DAW Bridge** in **Settings › Control Surfaces › DAW Bridge** (off by default), letting control surfaces and companion devices drive DAWs with a **Logic Pro** MCU starter layout, interactive **Self-Test**, port conflict checks, diagnostics and read-only MCP status.
- Added **Virtual HUI** (`CommandPost HUI`) surface mode to the **DAW Bridge** with **Generic HUI**, **Pro Tools** and **Cubase or Nuendo** host mappings, 14-bit motorised faders with reflection quarantine and volume guards, scoped automation controls with local confirmation in Settings, a **Pro Tools** HUI + PTSL starter layout, interactive HUI **Self-Test**, diagnostics and redacted MCP status.
- Added **Gemini Image Studio** (generate, edit, outpaint and split layers using your Gemini API key with opt-in cloud consent) alongside **Prompt-to-Icon** in the Icon Designer and **Prompt-to-Wallpaper** in the Page Wallpaper editor, layered **Final Cut Pro** (`.fcpxmld`) and **Apple Motion** (`.motn`) subject cutout exports, an **AI Still** proxy in the Final Cut Pro Workflow Extension, **Cross-NLE Clean-Feed Capture** directly into Gemini Image Studio, optional **DaVinci Resolve Media Pool** sRGB still import via CommandPost Helper, and approval-gated actions and MCP tools.
- Added a native **USB-C & Hardware Port Inspector** for Apple Silicon Macs displaying cable e-marker ratings, USB Power Delivery, Thunderbolt and DisplayPort link speeds, and port health counters, with custom port labels, health warning alerts (cable limits, overcurrent events and rapid reconnects), automation triggers, live surface feedback, actions and MCP tools.
- Added a custom **Final Cut Pro** **Clip Export** share destination and **ProRes Extraction** window for lossless ProRes clip extraction from timelines and standalone movies, complete with clip filters, job review, assignable actions and MCP tools.
- Added native sandboxed **Dyson Purifier** (`HP09` Hot+Cool and `TP09` Cool) local-network MQTT control and Bonjour discovery in **Settings › Studio Lighting & Smart Home**, with 33 assignable actions, coalesced dials, live button labels, Keychain password storage and MCP tools.
- Added an optional one-time **Import from MyDyson…** sheet in **Settings › Studio Lighting & Smart Home** using email, password and verification-code sign-in to fetch local MQTT credentials for Dyson purifiers without a Wi-Fi password sticker; account details live only in memory for the sheet and are never stored or logged.
- Added **Semantic Button Lights** with live state and role-based colour feedback across supported control surfaces (including Yamaha CC1, Loupedeck, X-Touch One, nanoKONTROL2, Mackie HUI, Command|8 and BCF2000), plus the read-only `button_lights_get` MCP tool.
- Added a pure-Swift **EDL Engine** with multi-event match preflight review and verified cuts-only outbound EDL export (**CMX 3600**, **File32** and **File129**).
- Added an **Avid EDL to Final Cut Pro** conform engine that conforms resolved EDL reviews into browser-linked **FCPXML** Sync Clips and Multicam Clips, preserving J/L split edits, retimes and sound-only edits with sandboxed preview and publication.
- Added the **Pro Tools EDL Bridge** with upgraded EDL preflight, media-free **Offline Guide AAF** export, **Reconform Change Markers** and live Pro Tools session and marker handoff (Pro Tools 2025.06 or later for live actions; offline guide AAF export works without Pro Tools).
- Added **Compressor** CLI MXF proxy preparation with reel metadata annotations, MobID-clean naming and post-render verification of reel, filename, duration and timecode.
- Added an assignable and MCP-callable **Final Cut Pro** pasteboard action that wraps copied clips in an alternate-size, DTD-valid **Sync Clip**, leaving non-XML clipboard contents untouched.
- Added **Play Trackpad Haptic Tap** (`mac.haptic.perform` under **Mac › Sound**) using public macOS Force Touch trackpad haptics (Generic, Alignment and Level Change), opt-in **AI Coding Agents** trackpad haptic cues in Settings with matching MCP tools, and a shared `HapticRateGovernor` rate cap covering both Force Touch trackpad and Loupedeck vibration calls.

**🔨 Improvements:**
- Added an always-visible **Source**, **Category**, **Subcategory** and **Clear** filter bar directly underneath the **Search Console** search field ([#3633](https://github.com/CommandPost/CommandPost/issues/3633)). Thanks Matthieu Laclau!
- **Search Console** now saves your active drill-down filter, hidden sources and an opt-in **Hide Uninstalled Apps** toggle across relaunches strictly as global preferences on your Mac, with new controls in **Settings › Menu Bar**, a **Sources Shown** menu, five setting actions and optional MCP preference fields ([#3630](https://github.com/CommandPost/CommandPost/issues/3630)). Thanks freppair!
- Expanded native **Elgato Key Light** support across **Key Light**, **Key Light Air**, **Key Light Mini**, **Key Light Neo**, **Key Light Pro**, **Ring Light** and **Light Strip** with full HSB colour, brightness and temperature control (21 actions), live semantic feedback and four dedicated MCP tools.
- Expanded **Footage Sync** with dynamic continuity metadata passthrough and matching Final Cut Pro Metadata View export, multi-event bin planning and writing (matching Avid MobID names and duplicate sound files), tab-delimited **ALE** export, and opt-in offline audio enhancements (**Voice Isolation** and **Loudness** on external sound).
- Added offline **FCPXML** pre-parse DTD validation covering Apple’s official FCPXML 1.0–1.15 DTDs (`fcp.xml.validate-dtd`) and a direct **FCPXML 1.13** OpenTimelineIO-to-FCPXML writer gated by DTD, semantic and readback verification, with full action and MCP parity.
- Improved **Yamaha CC1** support with companion software conflict diagnosis, sleep and lock blackout power policy, updated setup documentation and a **Logic Pro** starter bank.

**🐞 Bug Fixes:**
- Fixed **Final Cut Pro** Effects and Transitions panes staying visible after running **Search Console** Apply commands by restoring pane visibility reliably even after slow timeline re-reads or project changes ([#3629](https://github.com/CommandPost/CommandPost/issues/3629)). Thanks freppair!
- Prevented Camera Extension update status text from truncating in **Settings › A/V Output** ([#3631](https://github.com/CommandPost/CommandPost/issues/3631)).
- Protected **Final Cut Pro** Inspector and menu edits in **CommandPost Helper** so adjustments stop safely instead of targeting the wrong control when the selected clip or Inspector controls change mid-edit.
- Restored **Final Cut Pro** Reorient 360 **Convergence** adjustments when both a slider and a numeric field appear together in the Video Inspector.
- Fixed **Adobe Audition 2027** workspace focus detection blocking `audition.key.*` shortcut actions and eliminated a **CommandPost Helper** shortcut XML polling spike by caching unchanged shortcut presets ([#3632](https://github.com/CommandPost/CommandPost/issues/3632)). Thanks Juox Aeon!

**CommandPost v3.2.3 (8194)** contains the following changes:

**🎉 New Features:**
- Added an expanded **A/V Output Monitor** QC and colour-inspection suite featuring an **HDR Nit Inspector**, **Clip Check Zebras**, **Rec. 709** and **Display P3** gamut warnings, live **Peak / Avg / MaxCLL / MaxFALL** telemetry with clickable telemetry pills, a **Hover Pixel Probe** and persistent **Colour Pins**, **A/B Difference QC**, GPU 3D `.cube` **Viewing LUTs** with camera log presets, single-key **Raw Bypass** and **LUT Split Wipe**, an **8× Detail Loupe**, **Multi-View Monitor Windows**, **Golden Ratio**, **Golden Spiral**, **Diagonal** and **Symmetry** framing guides, and frame and scope reuse when paused to reduce GPU work.
- Added a summonable **Radial Shuttle & Jog Wheel HUD** across **Final Cut Pro**, **Adobe Premiere Pro**, **DaVinci Resolve**, **Avid Media Composer** and **Logic Pro**, with Force Touch trackpad haptics.
- Added **Companion Review** with live GPU **Ink** and ephemeral **Laser** draw-over across **iPad**, **iPhone**, **Apple Vision Pro** and **Mac**, timecode-pinned **Frame Notes** and a view-only **NDA Watermark** preset.
- Added a sandboxed **Zero-Compression ZIP64 Packager** available in the Everyday Mac UI, via **Finder Selection** and **Watch Folders**, and through assignable actions and MCP.
- Added an **A/V Output Monitor** GPU **Blanking QC** overlay and **SDR / HDR Calibration Test Patterns**, with optional Clean Feed and **Blackmagic Design DeckLink** routing.
- Added 9 cross-NLE **Timeline Playhead Bookmarks** across **DaVinci Resolve**, **Final Cut Pro**, **Adobe Premiere Pro** and **Avid Media Composer** with live control surface feedback, plus a **Baked-Master Notcher** for XML, EDL, FCP 7 XML and OpenTimelineIO (OTIO) with DTD-validated **FCPXML** export.
- Expanded the **DaVinci Resolve Toolkit** with one-tap **Clip Property Cycling**, quick timeline and database project utilities, a searchable parametric **Timeline Index** with **Autocolour**, **Autogroup** and **Autoflag**, a **Clip & Media Pool Metadata Inspector**, **Marker Toolbox** sync with filtered batch editing, CSV and HTML colour swatch reports and **Batch Render from Markers**, local on-device Vision visual clip clustering to copy grades and Fusion compositions between timelines or apply grades from Gallery stills, and an opt-in read-only local-LAN **Web Companion** dashboard.
- Added a sandboxed **Dolby Vision XML QC Inspector** (CM 2.9, 4.0 and 5.1.0) with an **L1 Peak-Luminance Heatmap**, custom deliverable validation presets, trimmed subclip XML and **CMX 3600 EDL** export, batch folder processing and optional **DaVinci Resolve** playhead sync.
- Added **Push-to-Talk Voice Commands** and **Instant Action Grammar** with on-device speech recognition, a non-focus-stealing HUD, contextual repeat phrases, an optional local loopback Whisper server (127.0.0.1 / [::1]) and opt-in Search Console AI Help fallback.
- Added **Guide Mode** and a click-through visual overlay anchored to application windows, including **Show Me** directly from **Search Console**.
- Added **CommandPost Helper** UI element inspection and precision actions, automation execution modes (**Dry Run**, **Background** and **Drive**) with window-occlusion safety checks, a **Double-Escape Kill Switch** (working in CommandPost, or in any app when CommandPost Helper's global kill switch is armed) with **User-Input-Wins** priority for input-posting automations, a **Floating Safety Confirmation Pill**, **Private Single-App Capture** and **Screen Change Triggers**, **Per-App Automation Notes**, automatic secret redaction, a live **What Leaves Your Mac** privacy disclosure, **Diagnostics Doctor** and a 6-stage **Action Latency Profiler**.

The feedback from **CommandPost v3** has been AMAZING! I'm absolutely blown away by what people are doing with it.

You can buy **CommandPost v3** on the Mac App Store today! You can learn more on the [CommandPost Website](https://commandpost.fcp.cafe).

**SpliceKit v4.0.1 (Build 2)** is also out now.

It includes the following changes:

**🔨 Improvement:s**
- **Localized Final Cut Pro menus.** SpliceKit now finds menu commands across supported interface languages, including the View menu for the frame rate meter. Thanks to [p0page](https://github.com/p0page) for [#4](https://github.com/latenitefilms/SpliceKit/pull/4).
- **Roles Based Mixer.** Mix audio on role, subrole and master busses without creating compound clips. Thanks to [bcassin](https://github.com/bcassin) / InnerParakeet for [#5](https://github.com/latenitefilms/SpliceKit/pull/5). Two rounds of follow-up fixes improved security, thread safety and stability. The [optional plug-in and installation instructions](https://github.com/latenitefilms/SpliceKit/tree/4.0.1-build-2/Plugins/RolesBasedMixer) are available separately for Mac computers with M-series chips running macOS 14 or later.
- **SpliceKit Patcher 4.0.1 (Build 2).** Developer ID release builds now sign bundled hardened-runtime executables with secure timestamps.

You can learn more on the [SpliceKit website](https://splicekit.fcp.cafe).

**A roles-based mixer for Final Cut Pro:**

Inner Parakeet built a roles-based mixer for Final Cut Pro as a free SpliceKit plug-in. The creator calls it alpha software, so try it on a test project before relying on it for a job.

[![I Built Final Cut Pro's Missing Roles-Based Mixer](/static/youtube-PciJj14XmCA.jpg)](https://www.youtube.com/watch?v=PciJj14XmCA)

In other news from around the web (just quickly as I need to run!)...

**Media Sync Tool, Simon Says and fcp2aaf:**

[Media Sync Tool 2.1.1](https://apps.apple.com/au/app/media-sync-tool/id1559556642) adds Final Cut Pro 13 and FCPXML v1.15 support. If several shoot days live in one folder, you can now use date keywords to keep them separate. The update also warns about mixed shoot days and mismatched frame rates before you hand the sync off.

[Simon Says 3.9.94](https://apps.apple.com/au/app/simon-says-transcription/id1441555493) fixes an awkward spot in the transcription workflow: if a job doesn't start after checkout, you can retry from the same window without going through checkout again. That applies in both the Mac app and the Final Cut Pro extension.

For sound turnovers, [fcp2aaf 26.12.02](https://fcp2aaf.com/changelog/) adds a French interface and manual, lets you enter a start timecode for 29.97 and 59.94 drop-frame sessions, and lets you export just markers as MIDI or CSV from projects with no audio to deliver.

**Blackmagic Camera v3.6 and Resolve v21.2.2:**

[Blackmagic Camera v3.6](https://apps.apple.com/au/app/blackmagic-camera/id6449580241) adds support for Cinematic clip metadata on iPhone 18 Pro, along with a separate depth-of-field slider and search in camera settings. If you plan to adjust focus in post, it’s worth testing a short clip in your edit before the shoot.

[DaVinci Resolve v21.2.2](https://apps.apple.com/au/app/davinci-resolve/id571213070) has also reached the Mac App Store with Blackmagic RAW 6.1 support. That’s useful if you cut in Final Cut Pro but also open newer BRAW footage in Resolve for colour or finishing.

**UniFi Remote:**

If you look after edit suites across more than one site, [Ubiquiti’s UniFi Remote](https://blog.ui.com/article/introducing-unifi-remote) brings screen sharing and remote desktop for Macs and Windows PCs into UniFi Site Manager, with no software licence fee. There’s also a separate 4K hardware KVM for getting eyes on a machine that won’t boot far enough for remote desktop.

**Pro Zooms 5.0:**

Dylan Bates (The Final Cut Bro) has released [Pro Zooms v5.0](https://fcbplugins.com/b/prozooms) for Final Cut Pro. The plug-in puts zoom, focus and tracking controls in the viewer, so you can set up a punch-in or reframe a moving subject without building the move from scratch with keyframes.

**FinalStack extensions for Final Cut Pro**

**Constellations** is a freeform board built during the edit of its creator’s first feature. Drag clips from the Final Cut Pro Browser onto the board, play one take while the alternatives stay in view, then drag just the range you want into the timeline. [Watch the 85-second demo](https://video.wixstatic.com/video/75d607_2017657189d54597b64ffe9c59a4b68e/1080p/mp4/file.mp4).

[And And And Films’ FinalStack extensions](https://www.andandandfilms.art/extensions-fcp) also include **Audio Suite** for mixing by role, recording ADR, performing Foley and designing sound, **Notebook** for searchable, timecoded notes, and **Loudness Monitor** for checking LUFS and true peak. Constellations and these three extensions each offer a 14-day trial.

**Timeline Compare** shows moved or trimmed clips, speed and effect changes, and individual volume keyframes. You can search by source or timeline timecode and export a PDF, CSV or EDL. The separate [FinalStack Audio Remote](https://apps.apple.com/au/app/finalstack-audio-remote/id6845007608) lets you ride faders and draw fades from an iPad or iPhone paired with the Mac extension.

DaVinci Conform, Pro Tools Conform, VFX Bridge and Logic Link are listed as coming soon.

**Halate Pro brings colour grading tools to Final Cut Pro:**

Matching Log footage from different cameras usually means a round-trip to another app. [Halate Pro](https://halatepro.com/) keeps that work inside Final Cut Pro: it's a colour grading app for Apple silicon Macs that connects through an FxPlug 4 plug-in.

Colour Space Transformation brings each camera into a common working space, with tone mapping and saturation compression to keep highlights and strong colours under control before delivering in Rec.709. Clip Groups share that conversion across shots from the same camera, and Flow shows the order of every correction, so you can move a curve before or after a LUT, or bypass one step to see what it adds.

There are also Primary and Log wheels, curves, HSL and shape masks, LUTs with adjustable intensity, Waveform, RGB Parade and Vectorscope, False Color and Skin False Color, Stills and Wipe comparisons, noise reduction, and detachable panels for multi-display setups.

[![Halate Pro’s Skin False Color and Flow](/static/halate-pro-false-color.jpg)](https://halatepro.com/assets/halate-pro-motion-v5.mp4)

[Watch the demo](https://halatepro.com/assets/halate-pro-motion-v5.mp4) or [try all the tools free for 60 days](https://halatepro.com/pricing/). The developer says no credit card is required. There's also [documentation](https://halatepro.com/docs/) and a playlist of [quick tutorials](https://www.youtube.com/playlist?list=PLX2uIypX6XWo) on YouTube.

**MotionPrep:**

If you build Final Cut Pro templates in Motion, Century Creatives’ [MotionPrep](https://fxfactory.com/info/motionprep/) is an FxFactory app that docks beside your project to publish, organise and rename parameters in bulk. Nine Smart Commands handle toggles, in and out animations, staggered timing and on-screen controls, and the app stays in sync with Motion without writing changes until you click Apply Changes. MotionPrep requires Apple silicon and FxFactory, is currently US$49 (regularly US$59), and has a demo and tutorial on the product page.

**PostWatch 5:**

San Francisco editor and developer Chris Roy has released [PostWatch 5](https://chrisroyfilms.com/postwatch/). It sends a Pushover alert to your phone when a watched export or encode finishes or fails. Handy if you’ve stepped away from a long export in Final Cut Pro, Premiere Pro, Resolve, Compressor, Media Encoder or HandBrake. Version 5 is a major rebuild with a refreshed interface, simpler setup and macOS Golden Gate support. Chris also makes [PostSync](https://chrisroyfilms.com/postsync/) for syncing settings and presets across edit machines.

**Apple’s Creators Call tutorials:**

Apple has posted four new Creator Studio tutorials, [as spotted by MacRumors](https://www.macrumors.com/2026/12/15/apple-creator-studio-tutorial-videos/). Filmmaker Samba walks through [starting your first Final Cut Pro edit](https://www.youtube.com/watch?v=kdpmdDd4WlE) and [editing faster in Final Cut Pro](https://www.youtube.com/watch?v=_QqU9Z6N7ag). The other two videos cover Logic Pro with musician Ellie Dixon.

[![Starting your first Final Cut Pro edit](/static/youtube-kdpmdDd4WlE.jpg)](https://www.youtube.com/watch?v=kdpmdDd4WlE)

[![Editing faster in Final Cut Pro](/static/youtube-_QqU9Z6N7ag.jpg)](https://www.youtube.com/watch?v=_QqU9Z6N7ag)

**Three generations of trailer editors:**

In [3 Generations of Video Editors Create the Same Trailer](https://www.youtube.com/watch?v=lrnuhs3o2uE), the Windows YouTube channel gives three editors the same brief and has them tackle it with tools from different eras, from physically cutting tape to adding visual effects digitally.

[![3 Generations of Video Editors Create the Same Trailer](/static/youtube-lrnuhs3o2uE.jpg)](https://www.youtube.com/watch?v=lrnuhs3o2uE)

**AI and the editor’s job, with Philip Hodgetts:**

Digital CONNtent Creators’ second episode of *CONNected* talks with Philip Hodgetts about what AI means for the editor’s job.

[![CONNected Episode 02: AI and the Editor's Job, with Philip Hodgetts](/static/youtube-N4g5OpOh1TM.jpg)](https://www.youtube.com/watch?v=N4g5OpOh1TM)

**Two free apps from Ripple Training:**

[Ripple Training’s apps page](https://www.rippletraining.com/apps/) brings together two free tools from Mark Spencer. **3D to Timeline** turns USDZ models into animated Final Cut Pro titles, one at a time or in batches, without needing Motion installed. [Ripple Tips](https://apps.apple.com/au/app/ripple-tips/id6822088256) puts a short Final Cut Pro or Motion tip in a daily widget on your Mac or iPad, with searchable past tips and favourites.

**nablet Winter Deal:**

nablet is offering **33% off all products in its [online shop](https://nablet.com/shop/)** with the code `nablet-Winter-Deal` at checkout. The offer covers its Avid Media Composer AMA plug-ins, n.Player, Video Search, mediaEngine Express and MXF, MP4 and TS utilities. The December newsletter doesn’t specify an end date.

**Waves Audio warns customers about a third-party breach:**

In an email to customers, Waves Audio said a vendor that handles product reviews and ratings for its website reported a data breach. Waves says its own systems were not breached. The affected data may include names, email addresses, order numbers and dates, and products purchased. Waves says payment card details, bank details and Waves account passwords were not included.

If you get an unexpected email about a Waves order or refund, don’t click through, even if it names a plug-in you bought. Go directly to [Waves customer support](https://www.waves.com/contact-us) if you need to check it.

**A clearance lesson from *6 Underground*:**

[The Guardian reports](https://www.theguardian.com/world/2026/nov/30/netflix-italian-court-michelangelo-joke) that a Florence appeals court ordered Netflix Italy and two production companies to pay €420,000 and remove the image of Michelangelo’s *David* from a car-chase scene in Michael Bay’s *6 Underground*. The ruling concerned both the lack of authorisation to use the image and how the film depicted the sculpture. Netflix Italy said it intended to appeal. One for the clearance checklist: even a digital depiction of a centuries-old artwork can raise issues beyond copyright.

**Which *Thunderbirds* episodes should get a 4K restoration?**

Back in April we [covered a separate *Thunderbirds* film rescue](/news/20260430). Now Anderson Entertainment is [asking fans to pick two of the 28 original episodes](https://gerryanderson.com/en-sc/pages/thunderbirds-4k-vote) still awaiting a 4K restoration. Voting is open through Monday 21 December, and the team intends to restore the winners if the film elements, rights and production work allow it.

Thanks team! 👋

[!button text="Discuss this news item" variant="info"](news/20261219/#discuss-this-page)

---

!!!tip Sponsored
**ScriptStar brings text transcripts to the Final Cut Pro browser.**\
Transcribe in FCP or using one of our free models, then embed your transcripts as named favorites so you can find the right line straight away. You can also export client-friendly timecoded transcripts — [grab it from the Mac App Store now.](https://apps.apple.com/app/scriptstar/id6759045715)!
!!!

---

### [15th December 2026](/news/20261215)

Happy Tuesday! 👋

**Final Cut Pro v13.0.1** is out for Mac! 🥳

Apple lists four fixes, and two are particularly useful if you cut multicam.

**Sync Selection to Monitoring Angle** now aligns clips as intended, and the progress bar is back when you create a multicam clip.

The update also fixes a bug that could stop short Browser selections from dragging into the timeline, and restores the **Content Created** field for multicam, compound and synced clips.

If you’re halfway through a job, now’s a good time to revisit our [update guide](/update-guide/) before installing.

**Dylan Bates (The Final Cut Bro)** has a timely companion to the update notes:

[![](/static/fcbro-fcp13-0-1.jpg)](https://www.youtube.com/watch?v=__u_01Mm8go)

Before we get too geeky, in other news...

Yesterday we mentioned the SpeedScriber rename. With Digital Heaven’s formal [**CaptionMaster** launch](https://captionmaster.video/), here’s the bit worth a closer look...

The app creates either animated open (burned-in) captions or closed captions. Both types use a transcript view and timeline with words, lines and captions on their own layers. Shot change detection is built in and shown as dashed lines.

You can check reading speed for closed captions, or bring styled open captions back into the edit as ProRes or PNG sequences with transparency. The drag and drop Final Cut Pro integration for clip transcripts is still there.

Digital Heaven says there’s no subscription, new users get 15 transcription minutes free, and purchased minutes don’t expire. The introductory rate is **US$0.25 per minute through 31 December**.

You can find CaptionMaster on the [Mac App Store](https://apps.apple.com/app/captionmaster-video-captions/id1101502006).

And for a coffee break, [**Mark Spencer’s year-end AI workflow update**](https://www.youtube.com/watch?v=BReFVnC-aOc) goes through how he uses AI agents across two Macs, from morning briefings to client projects.

If you’re short on time, skip to [**6:58 for the tools he built for editors**](https://www.youtube.com/watch?v=BReFVnC-aOc&t=418s).

Ok, now for the geeky deep-dive...

Let's have a look under the hood of **Final Cut Pro v13.0.1**! 🤓

For the curious (and for third-party developers), we compared the **13.0** and **13.0.1** application bundles for both **Final Cut Pro** and **Final Cut Pro Creator Studio**, file by file.

The short version - this is a very surgical update.

- **No files were added or removed.** Each bundle grew by only ~1.4 KB uncompressed (`+1,442` bytes for Standard, `+1,446` bytes for Creator Studio).
- **All of the real code changes are in `Flexo.framework`** (`+1,964` bytes of arm64 code), with an identical patch in both editions.
- **No external symbols changed** in any executable. Almost everything else that changed is code signatures, version plists, build stamps and recompiled `.nib` files.

| | Standard | Creator Studio |
| --- | --- | --- |
| Bundle ID | `com.apple.FinalCut` | `com.apple.FinalCutApp` |
| Build | `460023` → `461052` | `460023` → `461052` |
| `ProductBuildVersion` | `4E127a` → `4E1003` | not present |
| Minimum macOS | `26.6` | `26.6` |

Fun fact - if you query Apple's iTunes Lookup API for Creator Studio (`com.apple.FinalCutApp`), it still says version **4.0**, because it's a shared multi-platform listing. The Mac App Store page (`?platform=mac`) correctly shows **13.0.1**, released 14 December 2026, with the same four fixes as Standard.

**Apple's Four Fixes, Mapped to Flexo:**

| Apple's fix | What changed inside `Flexo.framework` |
| --- | --- |
| Short Browser selections could fail to drag | New selection-edge hit-testing on `FFFilmstripSelectionLayer` (`leftSelectionEdge`, `rightSelectionEdge`, `visibleSelectionWidth`, `touchHitRectForSelectionEdge:…`), and both handle hit-rect methods shrink from 324 to 184 bytes |
| Sync Selection to Monitoring Angle could misalign clips | `operationAudioSyncMultiAngleItems:rootItem:error:` grows from 556 to 580 bytes, and `FFMultiAngleManager` drops its `allItemsSyncedByAudio` getter and two stored flags |
| Missing progress bar when creating a multicam clip | `FFMultiAngleManager` initialisers and `progressController` accessors changed |
| Empty Content Created field for multicam, compound and synced clips | `FFAnchoredCollection` gains `metadataContentCreated` and `setMetadataContentCreated:` |

There's also one change Apple didn't mention - the **Viewer's transport controls** gained an auto-hide flag. `FFTransportViewController` adds `_autohideEnabled` with `isAutohideEnabled` and `setAutohideEnabled:`, `showControlsWithAnimation:autohide:` and `startAutohideTimer` grow slightly, and `FFTransportControlsOSC`'s `mouseDown:` (+84 bytes) and `mouseExited:` (+100 bytes) handlers changed. Two rarely-used error paths in the Browser filmstrip's synthetic accessibility code (`syntheticUIElement:setValue:forAttribute:`) also changed, although the accessibility labels themselves are the same.

**What Didn't Change:**

- All **577** commands and all **10** default Command Sets.
- The **MainMenu**, and every `.strings` and `.stringsdict` localisation file, in every language.
- All **16** FCPXML DTDs (`1.0` to `1.15`), the Core Data models, and all `com.apple.flexo.*` pasteboard types.
- `fcptool` (only its embedded version numbers changed).
- Every built-in Motion effect, title, transition and generator, the Compressor settings, themes and colour presets.
- All **34** Core ML models. No model weights changed, only metadata field ordering.
- Document types, UTIs, the URL scheme and every sandbox entitlement.

The **50** (Standard) and **49** (Creator Studio) changed `.nib` files decode to the same classes, labels, menus and accessibility fields. They were just recompiled, with different object ordering and encoding.

**Developers:** if your plugin, workflow extension, script or utility checks for exact build numbers, or verifies `.nib` checksums, you'll want to re-validate against build `461052`.

**Standard vs Creator Studio in v13.0.1:**

| | Standard | Creator Studio |
| --- | --- | --- |
| Uncompressed size | ~7.77 GB | ~8.92 GB (~1.16 GB more) |
| Compressed size | ~6.53 GB | ~7.18 GB (~651 MB more) |
| Sandbox container | `com.apple.FinalCut` | `com.apple.FinalCutApp` |
| MotionVFX | — | 11 XPC services, `mExtension Studio`, Tooltip, 2,053 extra fonts and 292 extra presets |
| Extra frameworks | `ProOnboardingFlowModelOne` | Content Hub, image generation, subscriptions, messaging, `ProOnboardingFlow` |
| Extra entitlements | — | `group.com.apple.creatorstudio`, subscription, CloudKit and account services |

The MotionVFX fonts (~542 MB), mFilmLook (~227 MB) and mFlare 2 (~118 MB) alone make up about 77% of the uncompressed gap.

Importantly, **13.0.1 doesn't introduce any new split between the two editions**. Both got the same Flexo patch.

The only paths that newly differ or converge between editions are two helper tools with different code signatures and twelve `.nib` files with different encoding.

That's it for today. I'm VERY CLOSE to having a new **CommandPost v3** update, but that'll have to wait until tomorrow's news.

Onwards & Upwards! 🚀

[!button text="Discuss this news item" variant="info"](news/20261215/#discuss-this-page)

---

!!!tip Sponsored
_Advanced Keyframes + Text-based Editing + BRAW + Gyro Stabilisation + Email Comments + iCloud Sharing + MORE!_\
Get all of the **LateNite** Tools on the [Mac App Store](/latenite/#pro-editor-bundles) today!
!!!

---

### [14th December 2026](/news/20261214)

Happy Monday! 👋

It's only Monday, but it's already a big day of updates for you all to check out! There's LOTS of goodies!

**BRAW Toolbox v4.2.0 (Build 112)** is out now on the Mac App Store! 🥳

This is a big update that just focuses on **PERFORMANCE**.

Now that Blackmagic has a free Media Extension, we want BRAW Toolbox to be better, faster, and more feature rich.

**🔨 Improvements:**
- This update is all about PERFORMANCE. Woohoo!
- BRAW Toolbox v4.2.0 decodes 6K Blackmagic RAW footage faster and uses less memory when working at native resolution.
- In tests on an Apple M4 Max Mac Studio, native 6K decode throughput was up to 1.35× that of BRAW Toolbox v4.1.0. Even on a 47-minute, 197 GB clip, throughput increased by 35%. Single-frame seeks took up to 28% less time on 6K footage and 5–6% less time on 16K dual-eye immersive footage. At the end of native decoding, the RAW Processor used 52–55% less memory on the 6K clips and 44% less on the 16K stereo clip.
- Compared with Blackmagic RAW Player Media Extension v6.1 on the same 6K clips, decode throughput was 21–22% higher at native resolution (up to 1.22×) and 32–49% higher at half resolution (up to 1.49×). On the 47-minute clip, the first playback frame appeared about 10% sooner. Every pixel of the sampled native 6K frames matched both reference decoders bit for bit in 16-bit half-float output.
- BRAW Toolbox Player opens clips more reliably, including after a relaunch. In Final Cut Pro, the reader makes fewer file-length queries when opening long clips.

You can download and learn more on the [BRAW Toolbox website](https://brawtoolbox.fcp.cafe).

**Keyframe Toolbox v2.1.0 (Build 61)** is out now on the Mac App Store! 🥳

This release is all about incremental improvements and bug fixes for existing users.

**🔨 Improvements:**
- You can now link all matching keyframes across multiple graphs in one go! Simply right-click in a graph, or open the graph menu, and choose **Link All Synced Keyframes**. Any keyframes at the same point in time across visible graphs will automatically be linked together.
- You can now repeatedly `Command-click (⌘)` or `Option-click (⌥)` on a keyframe to cycle through the available easing presets, without having to open a menu. This also works with multiple selected keyframes and linked keyframes.

**🐞 Bug Fixes:**
- Fixed an issue where settings saved using **Save Current Settings as Default** weren’t always applied correctly to new instances of Keyframe Toolbox.
- Fixed an issue where Motion Blur could appear incorrectly near the edges of the frame.

You can download and learn more on the [Keyframe Toolbox website](https://keyframetoolbox.fcp.cafe).

And the biggest update of all, **CommandPost v3.2.1 (Build 8192)** is out now! 🥳

Whilst BRAW Toolbox was all about performance, Keyframe Toolbox was all about improvements, this release is all about better on-boarding and feature discovery.

After a long, long, long chat with Iain Anderson, I went to work trying to improve the experience for new users installing CommandPost v3 for the first time.

![](/static/commandpost-v3-20261214-01.png)

![](/static/commandpost-v3-20261214-02.png)

![](/static/commandpost-v3-20261214-03.png)

![](/static/commandpost-v3-20261214-04.png)

![](/static/commandpost-v3-20261214-05.png)

![](/static/commandpost-v3-20261214-06.png)

![](/static/commandpost-v3-20261214-07.png)

![](/static/commandpost-v3-20261214-08.png)

![](/static/commandpost-v3-20261214-09.png)

![](/static/commandpost-v3-20261214-10.png)

![](/static/commandpost-v3-20261214-11.png)

![](/static/commandpost-v3-20261214-12.png)

![](/static/commandpost-v3-20261214-13.png)

I suck at user interface design (see **CommandPost v2**, and well, all my apps) - but I feel like **CommandPost v3** is SLOWLY getting there.

As usual with CommmandPost, there's a LOT of new stuff to dig into:

**🎉 New Features:**
- Use the new sidebar in **Settings** to browse categories or search for a setting. Select a category to see its options on the right.
- Added **Learn** to **Press Keyboard Shortcut** and **Hold Keyboard Shortcut**. Click Learn and press a shortcut on your keyboard to fill in the key and its modifiers together. Thanks Scott Simmons!
- The new Welcome window opens with a Power On animation and chime, finds supported devices and apps, and helps you set up Apple companion surfaces and Custom Menus. When you update, Welcome opens once if you haven’t seen this tour. You can close it, revisit Welcome or replay the opening animation from Help. Special thanks to Iain Anderson for all his ideas and support!
- Type a timecode calculation such as `01:00:00:00 + 00:00:10:00` straight into **Search Console**. Choose the frame rate to see the result in timecode, frames and elapsed time. Press Return to copy the timecode. There’s also an assignable **Timecode Calculator** action and a read-only MCP tool (`timecode_calculate`).
- When **Search Console** finds no matching action, click **Ask** or press Return to ask a question about CommandPost. **AI Help** can use Apple Intelligence where available or a cloud provider you approve. Choose a provider or turn off AI Help in **Settings › Menu Bar**.
- Added native **Behringer X-Touch One** control surface support in **MidiRel** mode over USB, with an offline-editable panel diagram, a **Final Cut Pro** Editing starter bank, motorised fader feedback, 13-segment encoder ring, eight-position level meter, 12-cell segment display and two-line scribble strip ([#3627](https://github.com/CommandPost/CommandPost/issues/3627)). Thanks CaptainNibbers!
- Added **Blackmagic Design DeckLink** and **UltraStudio** options to **A/V Output**. Choose a device and display mode in **Settings › A/V Output** or the **A/V Output Monitor** inspector. Four assignable actions control output, and MCP can read its status (`decklink_status_get`). This feature requires the optional **CommandPost Helper** and **Blackmagic Desktop Video**.
- Added 27 **Final Cut Pro** actions for use with **CommandPost Helper**. For example, you can select the active library, list **Command Editor** groups, use **Replace All** in just the selected title and read **Timeline Duration**. The new actions also cover Browser clips and columns, **Photos, Videos, and Audio**, **Keyword Shortcuts**, **Timeline Solo**, **Project History** and **Inspector Full Height**.
- Save the positions of your Mac displays and your choice of main display in named layouts. Seven assignable actions in **Mac › Displays** also work over MCP. You can inspect, list, save, restore or apply layouts and turn automatic recall on or off. Automatic recall by port is off by default. If a dock or adaptor hides the port, apply a named layout to the same compatible displays.
- Customise Tangent labels for a whole control, a single event such as Press or Turn, or a bank heading. The Set Tangent Display Text action lets you change or clear a label from a control or automation. Thanks Matt Cohen!
- With the CommandPost panel connected in Premiere Pro, **Read Lumetri Colour State** shows the selected video count and the first selected video’s settings. Apply Lumetri Colour to ungraded clips or adjust Exposure on selected video clips. If a clip has several Lumetri effects, adjustments target the last one.
- With CommandPost Helper, reset Capture One white balance to Shot, adjust Colour Balance hue and Keystone, or check the active layer.

**🔨 Improvements:**
- In **Search Console**, start a search with the app’s full name to prioritise matching commands for that app. With **Compressor** frontmost, `final cut pro go to end` selects Final Cut Pro’s **Go to End**. Typing `go to end` selects the Compressor command.
- The **action catalogue** returns matches faster as you type.
- **Send FCPXML to Logic Pro** and **Send Current Project to Logic Pro** can now open the exported AAF in **Logic Pro Creator Studio**. If both Logic Pro editions are running, CommandPost prefers the active one. The **Mackie HUI** port warning also recognises Creator Studio.
- Updated **Logic Pro Creator Studio 13.0.1** menu actions to recognise more titles in German, Spanish, French, Italian, Japanese, Korean, Portuguese, Simplified Chinese and Traditional Chinese. You can now assign **Logic Pro › Intelligence Features › Reset Permissions**. A saved **File › Share › Song to iTunes…** assignment also works when the menu shows **Song to Music…** with Tracks focused.
- **Settings › Software Updates** now shows a green tick beside **Installed Helper** when it matches CommandPost. The Helper and virtual keyboard settings show less routine status text and still explain problems that need attention.
- Grouped related controls in **Settings** for **Slack**, **Discord**, **OBS Studio**, **Studio Lighting & Smart Home** and other integrations so they’re easier to read in narrow windows. When a control can’t run an action, its message stays visible for the same length of time even if you switch windows. Where relevant, it links to **CommandPost Helper** setup.

**🐞 Bug Fixes:**
- Fixed a crash that could prevent CommandPost from opening on macOS 15 Sequoia (thanks for reporting Stig Håvard Dirdal!).
- Right-clicking or Control-clicking the **CommandPost menu bar icon** now opens its menu directly beneath the highlighted icon. A regular click still toggles the **Search Console**. Thanks Vigneswaran Rajkumar!
- Fixed full-screen image updates on the **Elgato Stream Deck Neo Infobar**, the small display between the two touch points.
- Improved automatic detection for **Loupedeck CT Revision 2** units where the upper screen stayed blank while the wheel updated. On the **Loupedeck CT** and **CT Revision 2**, choose **Automatic**, **Original Loupedeck** or **Razer** in **Hardware Settings → Top Screen Method**. CommandPost remembers your choice for each device. Thanks M. F. Ruckus!
- In the **A/V Output Monitor**, project and clip captions now follow the incoming picture when no timeline is selected. An Avid SRT picture shows **Avid Media Composer (SRT)**, including in Automatic mode. You can switch between clean and burned-in programme output without titles from the previous setting reappearing on the stream.
- **Settings › Avid Media Composer** now recognises the released, unsigned 1.0.0 `CommandPost.avpi` panel after a manual install. Settings can update that copy when a replacement is available and leaves modified or unknown panel files in place.
- Fixed **Tangent Element** panels rejecting the first display command after connection. CommandPost can now write text or clear a line as soon as the panel is ready.
- Fixed **Monogram Core** failing to reconnect when part of an earlier USB reply was still in its buffer. The Core also stays connected when firmware 2.0.18 returns error 203 during a brightness change.
- Fixed the size of USB commands sent to the wired **XPPen Pilot Pro (ACC02-A)** during startup and when changing dial speed or haptic strength.
- Fixed **Physical USB Keyboard** failing to list assignable keys on the **Work Louder Nomad [E]** typing interface and the **Logitech Unifying USB receiver** with product ID `C52B`.
- Fixed an intermittent problem in Final Cut Pro where choosing a sound effects source immediately after listing the sources could leave the previous source selected.
- Fixed a problem where pressing Return in Search Console could run an earlier search result after you changed the search or closed the window.
- In Final Cut Pro, CommandPost Helper checks the selected Browser clip again when reading RAW settings.
- Fixed a problem adjusting **Reorient 360** Convergence on a stereo clip in Final Cut Pro Creator Studio.

You can buy **CommandPost v3** on the Mac App Store today! You can learn more on the [CommandPost Website](https://commandpost.fcp.cafe).

In other news from around the web...

[**CaptionMaster v4.0.4**](https://apps.apple.com/au/app/captionmaster/id1101502006) fixes two crashes - one when deleting the first speaker range, and another when signing in with Google. If the name doesn’t ring a bell, it’s **SpeedScriber** with a new name.

There’s also a smaller but useful [**Simon Says v3.9.93**](https://apps.apple.com/au/app/simon-says-transcription/id1441555493) update that fixes a crash when selecting an export format and a pause when signing in on Mac or in the Final Cut Pro extension. It also improves media import, password resets and transcript navigation near the end of a clip.

[**Glass Craft**](https://fxfactory.com/info/glasscraft/) is a new FxFactory plug-in for Final Cut Pro and Motion, among other hosts. Instead of just blurring what’s behind a shape, it bends and magnifies the footage underneath and can split the edges into colours. There’s a Final Cut tutorial on the product page if you want to see what that looks like on moving footage.

If you're working with Canon Cinema RAW, [**Canon's RAW Plugin for Final Cut Pro**](https://app.ssw.imaging-saas.canon/app/en/rpf.html) is worth bookmarking. It lets you import and edit `.crm` clips from supported cameras, including the EOS C50, C80, C400 and R5 C. Canon lists the full set of supported bodies on the download page.

Still got a stack of old **Digital Juice** discs? Michael Jennings-Offen’s [**ReJuicer**](https://github.com/rampantoctopus/ReJuicer) can browse supported discs and folder copies and recover the original media without the old Juicer app. It’s free, open source and runs offline on Apple silicon Macs with macOS 14 or later. The [v0.2.1 release](https://github.com/rampantoctopus/ReJuicer/releases/tag/v0.2.1) is up on GitHub.

For a coffee break... In [**The swamp of brilliant ideas**](https://ssg.dev/the-swamp-of-brilliant-ideas/), Sedat makes a case for building something people can try instead of adding to the ideas pile. The editing equivalent: give someone a rough cut they can watch. You’ll learn more from where they lean in or get lost than from another page of notes about what the cut could be.

And for a very different kind of prototype, CodingWalaXD’s [**I Simulated a Flat Earth in C++ With Real Gravity**](https://www.youtube.com/watch?v=SgHKrR-PfFY) takes a ridiculous premise and makes it something you can actually see. What happens if you give a flat map as much rock and iron as Earth, then switch gravity on?

[CineD's write-up on **GPT-6.3 Astra**](https://www.cined.com/openai-gpt-6-3-astra-video-audio-understanding-storyboard-editing/) is worth a look from an editor's point of view. The bit that caught our eye in [OpenAI's announcement](https://openai.com/index/introducing-gpt-6-3-astra/) is that the model can reason about motion and sound together.

A transcript can tell you what someone said - the timing of a look or a sound can change how the whole cut reads. OpenAI also shows storyboard-led video examples.

And, in a rather different corner of AI, The VOD Remembers has put together [**7 Minutes of xQc’s Most Unhinged Vibe Coding**](https://www.youtube.com/watch?v=sOTJA_XfWUA). What a fricken crazy world we live in.

I've already got some exciting CommandPost v3 features in the works for tomorrow's release - stay tuned!

Onwards & Upwards! 🚀

[!button text="Discuss this news item" variant="info"](news/20261214/#discuss-this-page)

---

!!!tip Sponsored
The **Final Cut Bro's Pro Zooms 5** completely changes the way you zoom in Final Cut Pro... _forever!_
[Download a free trial today!](https://fcbplugins.com?af=af6b2441744bfbb)
!!!

---

### [10th December 2026](/news/20261210)

Well, yesterday was an unexpectedly MASSIVE day. 🤯

First up, as [explained yesterday](/news/20261209/), **Kredi Gyro** entered the game - which was weird and unexpected.

Nariman Gafurov also released his own Gyroflow app. It seems yesterday was the day that everyone got into gyroscope metadata!

Then later in the day, something even more surprising happened. 😮

Blackmagic very quietly announced **Blackmagic RAW v6.1**, with one MAJOR line in the release notes:

- Adds support for Panasonic SHX1 Blackmagic RAW clips.
- Adds support for Sony FX6 Blackmagic RAW clips.
- **Adds support for Apple Media Extensions.**

Yes, after first announcing it back in [13th November 2024](/news/20241113) at the **2024 FCP Creative Summit**, two years later, it's *finally* out. 🤯

**BRAW Toolbox v3.0.0 (Build 84)** was released on **Wednesday 22nd April 2026**, with the first ever Media Extension on the Mac App Store.

Jump forward to last night, and now Blackmagic has released a Media Extension into the world totally for **free**.

When enabled, you get a set of powerful RAW controls directly within Final Cut Pro:

![](/static/blackmagic-raw-inspector.png)

In comparison, here's BRAW Toolbox RAW Inspector:

![](/static/braw-toolbox-inspector.png)

For MOST users, the Blackmagic RAW implementation is probably good enough.

It doesn't seem to have any de-bayer controls, however the performance seems really solid.

Whilst it uses the official Blackmagic RAW SDK, it's using an undocumented `IBlackmagicRawMediaExtensionsFlow2` interface.

It seems they've optimised their BRAW SDK specifically for Media Extensions!

So is BRAW Toolbox now redundant? Nah, I don't think so - especially if you're working with Blackmagic RAW Immersive clips.

BRAW Toolbox has DEEP Immersive integration, which is why Apple demoed it at their Apple Immersive Event.

![](/static/dashwood-immersive.jpg)

The Blackmagic RAW Media Extension will just display the left eye for Immersive clips, and offers no workflow for Immersive in Final Cut Pro.

So, for now, BRAW Toolbox remains the go-to tool for professionals really pushing the boundaries and image quality of Blackmagic RAW.

However, for most casual Final Cut Pro users, unless you already own BRAW Toolbox, there's probably very little incentive to upgrade to BRAW Toolbox unless you need maximum quality, better playback controls, a better QuickLook Plugin or Immersive workflows.

I do REALLY care about BRAW Toolbox and want it to continue to grow and improve, and the proof is in the pudding...

Yesterday I released **BRAW Toolbox v4.1.0 (Build 111)** which contains the following:

**🔨 Improvements:**
- Updated the Vision Pro icon. Thanks Matthew Skiles - you're awesome!
- Updated from Blackmagic RAW SDK v6.0 to v6.1. Thanks Blackmagic team!
- Added support for Panasonic SHX1 Blackmagic RAW clips.
- Added support for Sony FX6 Blackmagic RAW clips.
- Renamed the Workflow Extension to "BRAW Toolbox (Legacy)" and added an explanation when first launching it.

**🐞 Bug Fix:**
- Fixed a potential crash. Thanks for reporting Garrett Batty!

I'm continuing to improve BRAW Toolbox, and am very focussed on making it the most performant Media Extension.

Currently in our initial testing, whilst BRAW Toolbox beats Blackmagic in a lot of speed tests, the official Blackmagic solution also has the edge in some situations - so I'll continue to optimise.

I also have a HEAP of Immersive features currently in the pipeline that I'm SUPER excited about.

And just when I thought that the Blackmagic RAW Media Extension was going to be the big news of the day, CommandPost was finally approved on the Mac App Store! 🥳

This has been LONG journey.

The first time we ever submitted CommandPost to the Mac App Store was back on **7th August 2025**. 🫠

However, CommandPost v3 is totally different to **CommandPost v2.0.0 (Build 1)** build we submitted last year - it's a complete re-write and re-design in Swift.

Thanks to all the improvements in Swift, Swift UI, macOS Frameworks, and of course, the power of LLMs, I've been able to jam a HUGE amount into CommandPost v3 in a pretty short period of time.

This is mostly because the CommandPost v2 building blocks were so strong - everything in CommandPost v2 is incredibly well documented... in Lua.

The version that finally hit the Mac App Store was **CommandPost v3.1.3 (Build 8187)**, which includes:

**🎉 New Features**
- Added **Live A/V Output Remote Streaming** to stream real-time Final Cut Pro A/V Output to Apple Vision Pro, iPhone and iPad, including HDR, 360° and stereoscopic timelines over Wi-Fi or Developer Strap.
- Added **Final Cut Pro Team Collaboration** ([#3553](https://github.com/CommandPost/CommandPost/issues/3553)) to package, merge and synchronise Final Cut Pro library and event changes with versioned snapshots, SHA-256 open-library safety guards and built-in conflict review. Thanks fleelife!
- Added **External Action Bridge & Optional Plugins** with an opt-in loopback bridge in Settings, interactive Allow pairing and sensitive-action gating, plus optional notarised User-Domain `.pkg` installers on the [3.1.3-build-8187 release](https://github.com/CommandPost/CommandPost/releases/tag/3.1.3-build-8187) for [Elgato Stream Deck](https://github.com/CommandPost/CommandPost/releases/download/3.1.3-build-8187/CommandPost-StreamDeck-Plugin-3.1.3-8187.pkg), [Logitech Options+ & Loupedeck 6.x](https://github.com/CommandPost/CommandPost/releases/download/3.1.3-build-8187/CommandPost-Logitech-Plugin-3.1.3-8187.pkg) and [Raycast](https://github.com/CommandPost/CommandPost/releases/download/3.1.3-build-8187/CommandPost-Raycast-Plugin-3.1.3-8187.pkg). Thanks Scott Simmons!
- Added **Apple Motion Quick Look Extensions** for Finder thumbnails and animated Quick Look views of `.motn`, `.moti`, `.moef` and `.motr` files rendered through CommandPost Helper.
- Added a floating **Tangent Ripple HUD** ([#3608](https://github.com/CommandPost/CommandPost/issues/3608)) displaying assigned Ripple controls and live control values. Thanks Iain Anderson!
- Added **Analogue Stick Dead Zones & Threshold Triggers** ([#3610](https://github.com/CommandPost/CommandPost/issues/3610), [#3612](https://github.com/CommandPost/CommandPost/issues/3612)), including per-controller analogue dead zones, clearer Speed vs Move assignment guidance and configurable one-shot threshold triggers on analogue sticks, triggers, sliders and faders. Thanks Iain Anderson!
- Added **Lightroom Classic Develop Temperature** Set, Adjust and Reset actions for global Develop Temperature. Thanks Iain Anderson!

**🔨 Improvements**
- Improved dial and trackball responsiveness on **Tangent Ripple** and **Blackmagic Micro Color Panel** ([#3608](https://github.com/CommandPost/CommandPost/issues/3608), [#3547](https://github.com/CommandPost/CommandPost/issues/3547)). Thanks Iain Anderson!
- Cached active **Final Cut Pro Command Set** lookup to eliminate rapid-trigger timeouts and preserve ordered trigger bursts ([#3611](https://github.com/CommandPost/CommandPost/issues/3611)). Thanks Iain Anderson!

**🐞 Bug Fixes**
- Fixed **Korg nanoKONTROL2** `CTRL` port matching and generic MIDI CC button learning ([#3609](https://github.com/CommandPost/CommandPost/issues/3609), [#3613](https://github.com/CommandPost/CommandPost/issues/3613)). Thanks Iain Anderson!

However, this build is a few behind... our TestFlight users have already tested...

**CommandPost v3.1.4 (Build 8188)**:

**🎉 New Features**
- Added deep **Adobe Audition 2027**, **Adobe Lightroom (Desktop)** and **Adobe Animate 2027** support with native typed actions, shortcuts, menus, state feedback and starter control surface layouts for all three applications, keeping Lightroom desktop separate from Lightroom Classic.
- Added **Canon `.rmf` Cinema RAW Controls** in Final Cut Pro with clean-room Media Extension RAW processing (10 parameters, 7 output colour spaces and persistent sidecars).
- Added **Automations Duplication & Inline Creation** ([#3614](https://github.com/CommandPost/CommandPost/issues/3614), [#3615](https://github.com/CommandPost/CommandPost/issues/3615)) to duplicate whole automations and individual steps (including nested steps), and create a new automation seeded with the selected action directly from the binding editor. Thanks Iain Anderson!
- Added **Multi-Mac Companion Pairing & Vision Pro Control Access** on iPhone, iPad and Apple Vision Pro so you can pair with another Mac or switch between paired Macs without forgetting existing pairings, follow the active paired Mac for Live A/V Output, and open Settings or Control Surface directly from the Vision Pro A/V Monitor bottom ornament and status overlay.
- Published all seven matching signed and notarised companion installers on the [3.1.4-build-8188 release](https://github.com/CommandPost/CommandPost/releases/tag/3.1.4-build-8188): [CommandPost Helper](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Helper-3.1.4-8188.dmg), Apple Motion plug-ins for [DaVinci Resolve](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Motion-Resolve-3.1.4-8188.pkg), [Adobe Premiere Pro](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Motion-Premiere-3.1.4-8188.pkg) and [Avid Media Composer](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Motion-Avid-3.1.4-8188.pkg), plus External Action Plugins for [Elgato Stream Deck](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-StreamDeck-Plugin-3.1.4-8188.pkg), [Logitech Options+ & Loupedeck 6.x](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Logitech-Plugin-3.1.4-8188.pkg) and [Raycast](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Raycast-Plugin-3.1.4-8188.pkg).

**🔨 Improvements**
- Defaulted newly assigned **Blackmagic Micro Color Panel** relative controls to `0.1` sensitivity ([#3616](https://github.com/CommandPost/CommandPost/issues/3616)). Thanks Iain Anderson!
- Hardened execution deadlines, cancellation, queues, host panels and error handling across Final Cut Pro, Adobe Creative Cloud, DaVinci Resolve, Avid Media Composer, Capture One, Toon Boom, Everyday Mac, Creator Studio and Core Bridges.

**🐞 Bug Fixes**
- Fixed false host-language mismatch errors in **Lightroom Classic** and automatically resolved Library and Develop module `Settings` counterparts (such as `Paste Settings from Previous`) ([#3616](https://github.com/CommandPost/CommandPost/issues/3616)). Thanks Iain Anderson!
- Resolved **Apple Vision Pro A/V Output** VideoToolbox encoder crashes, Vision Pro black-screen recovery, clean-feed IOSurface pool exhaustion, Final Cut Pro audio capture, unexpanded overlay fallback tokens and locale formatting on ports and process IDs.
- Fixed **Apple Motion** plug-in animated template parameter XML curve patching, Adobe Premiere Pro frame-0 scrubbing stalls and Dark Mode contrast in Edit Template Settings.

**CommandPost v3.1.4 (Build 8189):**

**🎉 New Features**
- Added **Multi-Display ProRes Screen Recording & 5-Angle Final Cut Pro Multicam** to record left and right 5K displays (plus optional bottom-right webcam picture-in-picture) alongside webcam video and Sound Devices MixPre audio to ProRes, then build a DTD-valid five-angle Final Cut Pro multicam timeline directly in a new or existing library.
- Added **Universal Pasteboard & Motion Template Relinker** ([#47](https://github.com/CommandPost/CommandPost/issues/47), [#3049](https://github.com/CommandPost/CommandPost/issues/3049), [#2785](https://github.com/CommandPost/CommandPost/issues/2785)) to convert copied Final Cut Pro items for Apple Motion and Apple Motion `OZPasteListType` back to Final Cut Pro, convert Final Cut Pro clips and keyframes for Adobe Premiere Pro and After Effects, inspect active pasteboard formats and relink missing Motion Templates directly on the pasteboard.
- Added **Copy Table Under Pointer** ([#2448](https://github.com/CommandPost/CommandPost/issues/2448)) to copy any table or outline beneath the mouse cursor as TSV or RFC 4180 CSV via CommandPost Helper.
- Added **Edit Clip in Adobe Audition** ([#1891](https://github.com/CommandPost/CommandPost/issues/1891)) to resolve a selected Final Cut Pro timeline or browser clip's media file and open it directly in Adobe Audition.
- Added a **Scan For Motion Templates** button in Settings and an assignable `fcp.content.rescan` action so newly installed templates and presets can be rescanned on demand ([#3618](https://github.com/CommandPost/CommandPost/issues/3618)). Thanks TechMixr!
- Published all seven matching signed and notarised companion installers on the [3.1.4-build-8189 release](https://github.com/CommandPost/CommandPost/releases/tag/3.1.4-build-8189): [CommandPost Helper](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Helper-3.1.4-8189.dmg), Apple Motion plug-ins for [DaVinci Resolve](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Motion-Resolve-3.1.4-8189.pkg), [Adobe Premiere Pro](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Motion-Premiere-3.1.4-8189.pkg) and [Avid Media Composer](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Motion-Avid-3.1.4-8189.pkg), plus External Action Plugins for [Elgato Stream Deck](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-StreamDeck-Plugin-3.1.4-8189.pkg), [Logitech Options+ & Loupedeck 6.x](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Logitech-Plugin-3.1.4-8189.pkg) and [Raycast](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Raycast-Plugin-3.1.4-8189.pkg).

**🔨 Improvements**
- Sped up **Blackmagic Micro Color Panel** and **Tangent Ripple** colour wheel updates when no clip is selected (playhead target) via an anchored playhead fast path, and raised Tangent Ripple outer trackball normal sensitivity to match Midtones and Micro Color Panel ([#3617](https://github.com/CommandPost/CommandPost/issues/3617)). Thanks Iain Anderson!

**🐞 Bug Fixes**
- Fixed saved `.effectsPreset` items failing as unavailable in Final Cut Pro, traversed non-localised and symlinked Motion Template directories safely and improved preset category resolution ([#3618](https://github.com/CommandPost/CommandPost/issues/3618)). Thanks TechMixr!
- Fixed inline **Automation** step and numeric parameter edits being lost on navigation or duplication by automatically debouncing and flushing live edits and adding `Cmd+S` save without affecting modal binding sheets ([#3619](https://github.com/CommandPost/CommandPost/issues/3619)). Thanks TechMixr!

...and the version currently sitting in Mac App Store Review, **CommandPost v3.1.4 (Build 8190):**

**🎉 New Features**
- Added direct USB and Bluetooth support for the **XPPen Pilot Pro Editing Console** (`ACC02-A`), verified **Ulanzi Deck Dock D200H** support ([#3520](https://github.com/CommandPost/CommandPost/issues/3520)), and added the **Razer Stream Controller X**. Thanks Scott Simmons and captvid-cmd!
- Added **Multi-NLE Interactive Streaming & Native Clean Feeds** to stream interactive windows (with per-app audio, saved crop regions and View-Only click protection) from Final Cut Pro, Adobe Premiere Pro, DaVinci Resolve and Avid Media Composer to Apple Vision Pro, iPad and iPhone, plus native Clean Program / A/V Output feeds via the new **Adobe Mercury Transmit** plug-in (Premiere Pro, After Effects and Audition) and built-in **Avid Media Composer SRT** ingest with automatic NLE failover.
- Added **Pro 2D Scopes & Apple Vision Pro Volumetric 3D Scopes** (including a dedicated Vision Pro Scopes window with 3D Colour Cube and 3D Hectorscope) alongside **Customisable Companion Gestures** across Apple Vision Pro (Shared Space & dual-hand Full Space with safety clutch), iPad/iPhone multi-touch pads and Apple Watch (Digital Crown, Double-Tap and clutched wrist motion).
- Added deep **Avid Pro Tools** support with 178 direct actions (transport, edit modes, tools, zoom presets and custom commands), 543 menu actions, automation event triggers and tailored starter layouts.
- Added a companion **Cinema Format Reader** Media Extension supporting ARRI ARRIRAW (`.ari` and `.mxfcp`), Phantom (`.cine`), Magic Lantern (`.mlv`), Lossless JPEG CinemaDNG, Nikon N-RAW (`.nev`) and R3D NE (`.r3dcp`).
- Added a major **Control Surface & Loupedeck Pro Upgrade**:
  - **Interactive Virtual Device Simulator** across 40+ modelled surfaces, **Settings Preview Mode** (previewing the selected app layout on connected surfaces while editing in Settings), unified **Device Doctor**, and **Control Surface Party Mode** in Settings (festive lights, motorised faders and *Jingle Bells* across all connected surfaces).
  - **Two-State Toggle** keys, **N-State** buttons, **Companion Device Groups** (multi-deck sync), **Loupedeck CT** interactive 240×240 wheel widgets (2D colour wheel, live slider ring and haptic list scrub) and hardware **Fn** Hold/Latch shift layer, per-dial side **Strip Tap** zones with Bar/Arc gauges, **Loupedeck Live S** dial overlays, independent knob pages, **Reusable Dial Presets**, **TogglePage / Select & Last Profile** actions, **Dim mode** and **Console Sleep/Lock Blackout** with self-healing wake recovery.
  - Multi-layer **Icon Designer** templates and custom SVG/PNG **Icon Packs**, per-bank **Page Wallpapers**, cross-model `.cplayout` import, a checksum-verified **Community Profiles** browser, and expanded `.lp5` profile import.
- Added a major **Final Cut Pro & Workflow Extension Suite**:
  - **14 Editor Quick-Win Actions** (including Match Frame Multicam to Source and Reverse Match Frame), opt-in **Auto-Trim to Selected Clip** on pasted items/titles/generators, a curated **Final Cut Pro Advanced Preferences** pane, **Floating Timeline Quick-Toggle Strip**, **Live Timeline Minimap**, **Quick-Title & Quick-Inspector HUDs**, **Bounce in Place** and **1-Click Save Video Thumbnail**.
  - **Workflow Extension** upgrades adding a Master File Browser, opt-in Clipboard History Manager, Per-Library/Project Notes & PDF HUD, and an Always-Visible Project Tabs Bar.
  - Sandboxed **Pro Media, Audio & Post-Production Toolkits**: Trimmed Media Manager, Offline Cross-Library Searchable Database, Complete Project Dependency Archiver, Force Relink & Volume Path Remapper, Final Cut Pro Crash Report & Plug-in Culprit Analyser, Offline Audio Ducker, MarkerToolbox exports (CSV/Markdown/YouTube/PDF and Gap Marker Track), Batch Multicam Flatten and 1-Click Send to Logic Pro.
- Added **Beat Grid Markers, Footage Sync, NLE Project Toolkits & Media Integrity** (all sandboxed): offline beat/downbeat markers and Cut-to-Beat QC, upgraded audio cross-correlation and clock-drift sync, offline **Premiere Pro** (`.prproj`/`.mogrt`/proxy) and read-only **DaVinci Resolve** (`.drp`/`.drt`/`.dra`) project toolkits, **ASC MHL v2.0** and legacy `.mhl` verification with MHL-safe Finder Batch Rename, a **Camera Telemetry Inspector**, dark/print HTML-to-PDF reports, cloud-evicted media and mount guards, and AI/MCP visual QC tools.
- Added native sandboxed **Slack**, **Discord**, **OBS Studio** (WebSocket 5), **Elgato Key Light**, **Home Assistant** and **WLED** actions, **OffShoot Pro / EditReady Pro / LucidLink** automations, **Capture One** custom shortcut sets, **Lightroom Classic** export presets and module-following banks, and **Claude Code / Codex** live status & haptic keys.
- Added **Live-Saving Automations** (with context menu, search, filtering, sorting and `.cpautomation` import/export), **Any SF Symbol / Emoji / Icon Designer** profile icons, live **Stopwatch**, custom audio **Soundboard** toggle, **Mac System Meters** & Clock/Date widgets, CoreAudio active-device lit keys, and an **MCP Safety Net** (pre-mutation backups, Undo and sensitive-action approvals).

**🔨 Improvements**
- Added separate **Turn Left / Turn Right** dial actions in Settings so dials can trigger independent actions in each direction ([#3624](https://github.com/CommandPost/CommandPost/issues/3624)). Thanks Jonathan Kesselman!
- Added smooth 2D and diagonal dragging on the **Loupedeck CT** wheel touchscreen ([#3625](https://github.com/CommandPost/CommandPost/issues/3625)). Thanks Nariman Gafurov!
- Remembered each open and browse file dialog’s last folder independently, audited default control surface layouts across all models (including iPad starter banks), and added diagram zoom (50–300%) with hover tooltips, **Try Action**, Copy/Paste Bank, Duplicate Profile, live running/focused dots on App Launcher keys, RGB565 dithering, Loupedeck haptic safety guards and CT outer-rim ghost-touch filtering.

**🐞 Bug Fixes**
- Fixed **Adobe Audition** editor focus detection and **Yamaha CC1** starter mappings ([#3620](https://github.com/CommandPost/CommandPost/issues/3620)). Thanks E-nigma-77!
- Fixed **Blackmagic Micro Color Panel** and **Tangent Ripple** colour wheels slowing down with no timeline clip selected when Browser items are selected ([#3621](https://github.com/CommandPost/CommandPost/issues/3621)). Thanks Iain Anderson!
- Fixed **Final Cut Pro Audio Inspector** volume actions failing under French and other non-English region settings ([#3624](https://github.com/CommandPost/CommandPost/issues/3624)). Thanks Jonathan Kesselman!
- Fixed intermittent **Final Cut Pro Adjust Custom Speed** updates during rapid **Loupedeck CT** wheel turns ([#3625](https://github.com/CommandPost/CommandPost/issues/3625)). Thanks Nariman Gafurov!
- Fixed **Full Disk Access** detection and recovery on macOS 26.7.3 / 27.3 and updated CommandPost to cleanly quit **CommandPost Helper** whenever CommandPost quits.
- Fixed a Settings window minimum-width overflow caused by the Final Cut Pro Advanced Preferences category picker.

...and once that's reviewed and approved, the next update **CommandPost v3.2.0 (Build 8191):**

**🎉 New Features**
- Added **Analysed Final Cut Pro Library Search** so **Master Library Search** finds analysed transcripts, Find People results and visually similar clips across analysed Final Cut Pro 13.0 libraries, and imports matching clips, multicams and keywords ([#3626](https://github.com/CommandPost/CommandPost/issues/3626)). Thanks FernKraft!
- Added native **Mackie HUI** support for the Mackie HUI, Baby HUI and controllers in HUI mode, with motorised faders, V-Pots, scribble strips, timecode and meters.
- Added **Final Cut Pro Appearance, Marker & Import Windows** control, so the Timeline and Browser **Clip Appearance** popovers, the **Marker Editor**, the **Transcode Media** sheet and the **Media Import** window can be driven with the Window or Inspector actions. Marker and Transcode changes stay staged until you choose **Done** or **OK**.
- Added a **Clear All** button in Settings that clears every function of the selected control in one undoable step. Thanks Larrie X!
- Added **After Effects** animation preset, mask feather, opacity and expansion, **Show Render Queue** and **Start Render** actions, and **Avid Pro Tools** AudioSuite actions that follow the Flat List and Manufacturer layouts.
- Added **Mercury Transmit Auto-Pairing**: with CommandPost Helper installed, the Mercury Transmit plug-in in Adobe Premiere Pro, After Effects and Audition pairs automatically once CommandPost has verified Adobe's signature.
- Expanded control surface support with **Sleep and Lock Blackout** on the **Ulanzi D200H** and **D200X**, **Logitech G13**, **Xencelabs Quick Keys** and **Avid MC Color**, **MIDI 2.0** groups and per-note controls, and **DualSense adaptive trigger** actions.

**🔨 Improvements**
- Kept fast **Scale** and **Position X and Y** dial turns in Final Cut Pro responsive: switching between axes no longer rebuilds the Inspector, and **Scroll Mouse** dials on TourBox, Loupedeck, Stream Deck +, MIDI and other surfaces no longer queue up and stall. Thanks Larrie X!
- Restored fast-turn joining for After Effects, Premiere Pro and held-drag dial turns on non-panel surfaces, and **Tangent** and **Blackmagic Micro Color Panel** trackballs now pair held drags on both axes.
- Added a revertible **Loupedeck** placeholder upgrade notice, Loupedeck CT 2D wheel drag in printed bank sheets and **Work Louder** status in Hardware Settings. Razer keypads now stay lit in Manual Off when a control is set to Run While Off.
- Listed the Duplicate Color Mask, Color Mask type and softness, single-view wheel and curve, and Match Color Apply and Cancel actions from Build 8181 in the Final Cut Pro action register.
- Made **Rec. 601** sources read the same in the 2D and 3D **Pro Scopes**, and Premiere Pro captions now read as plain text in project inspections.
- Container presets, effects and transitions, the dial turns and new Final Cut Pro windows, Mercury Transmit auto-pairing and the After Effects and Pro Tools actions need the updated **CommandPost Helper**.

**🐞 Bug Fixes**
- Fixed effects, transitions, titles and generators not applying reliably from the **Search Console** and **Loupedeck CT** with large third-party plug-in libraries, including when Final Cut Pro is not in front ([#3623](https://github.com/CommandPost/CommandPost/issues/3623)). Thanks Jonathan Kesselman and Nariman Gafurov!
- Fixed **Final Cut Pro Creator Studio** effects and colour presets saved in its container folder not appearing as actions ([#3622](https://github.com/CommandPost/CommandPost/issues/3622)). Thanks TechMixr!
- Fixed a control that only inherits thresholds not being removable from All Applications. Thanks Larrie X!

**HUGE THANK YOU** to all our amazing TestFlight users who have been pushing CommandPost v3 to the max, and offering so many ideas and suggestions. It's been an epic adventure!

So what's my favourite feature in CommandPost v3... it's gotta be party mode, haha:

<div style="position: relative; padding-top: 177.77777777777777%;">
  <iframe
    src="https://customer-2n8dqn7i3032pr6x.cloudflarestream.com/049d36ba7ef10047745504f6ac1861c0/iframe?poster=https%3A%2F%2Fcustomer-2n8dqn7i3032pr6x.cloudflarestream.com%2F049d36ba7ef10047745504f6ac1861c0%2Fthumbnails%2Fthumbnail.jpg%3Ftime%3D%26height%3D600"
    loading="lazy"
    style="border: none; position: absolute; top: 0; left: 0; height: 100%; width: 100%;"
    allow="accelerometer; gyroscope; autoplay; encrypted-media; picture-in-picture;"
    allowfullscreen="true"
  ></iframe>
</div>

You can buy CommandPost on the Mac App Store today! You can learn more on the [CommandPost Website](https://commandpost.fcp.cafe).

In other news...

Ever got a title looking just right, then had to dig through an old timeline to use it again? **Dylan Bates (The Final Cut Bro)** has a free, pay-what-you-want [Template Saver](https://fcbplugins.com/b/templatesaver/af6a17ab82b925e). 🥳

It saves customised titles, generators, clips and audio as reusable presets in a Final Cut workflow extension. Drag them straight back into another project when you need them.

[Frame.io Upload Links](https://help.frame.io/en/articles/17719235-upload-links) are handy when you're chasing footage from someone outside your team. Choose a destination folder and send them the link. They verify their email with a one-time code, then they can send files or whole folders with the structure intact. No Frame.io account needed, and they can't see the rest of your project or anyone else's uploads.

Over on [Daring Fireball](https://daringfireball.net/2026/12/macos_27-3_live_activity_protection_override), John Gruber looks at the menu-bar Live Activity in the [macOS 27.3 release candidate](https://developer.apple.com/news/releases/release-20261207e/) that shows when apps use System & App Protection Override privileges. The expanded view tells you which apps used those privileges and when. Gruber's point is if the indicator is always there because of utilities you trust, it's easy to stop noticing it.

Two very different reads on AI: [ABC News](https://www.abc.net.au/news/2026-12-09/microsoft-ai-warning-brad-smith/107479002) reports that Microsoft president Brad Smith is calling for urgent safeguards, including mandatory safety testing for the most advanced models. Meanwhile, [Shopify Engineering](https://shopify.engineering/rust) explains how its team used AI agents to rewrite its Storefront Renderer in Rust. The interesting bit is how they checked the new renderer against the old one and moved traffic over gradually. Shopify says the Rust renderer handled 80 billion requests on Black Friday.

And a bit of Apple-adjacent news - [The New York Times](https://www.nytimes.com/2026/12/07/climate/lisa-jackson-laurene-powell-jobs-waverley-street.html) reports that Lisa P. Jackson, formerly Apple's environmental policy executive, is joining Laurene Powell Jobs-backed Waverley Street Foundation. [The foundation says](https://www.waverleystreet.org/news/waverley-street-foundation-announces-lisa-p-jackson-as-president-and-ceo) she'll start as president and CEO in April 2027. Finally, some good news for the world!

It's been a MASSIVE day - I'm going to go and have a lie down, haha.

Onwards & Upwards! 🥳

[!button text="Discuss this news item" variant="info"](news/20261210/#discuss-this-page)

---

!!!tip Sponsored
_Tight. Terse. Terrific. Bim. Bam. Boom._ – Cut/daily reader<br />
Post Production insight delivered to your inbox.<br />
Sign up for **free** at [Cut/daily.com](https://www.cut-daily.com)
!!!

---

### [9th December 2026](/news/20261209)

Happy Wednesday! 👋

Well, sometimes even I get it completely wrong. Let me explain...

This morning I came across this Facebook post:

> Finally gyro stabilization in Final Cut!!!

...with a link to this video:

[![](/static/kredi-gyro-youtube.jpg)](https://www.youtube.com/watch?v=ylOd2NkXwL0)

Now, as you can imagine, given that **Gyroflow Toolbox v1.0.0-beta.1** shipped on **21st December 2022**, you can imagine my reaction, haha.

As Wes Plate put it:

> So "Finally" was used incorrectly, intentionally?

Yep, [Gyroflow Toolbox](https://gyroflowtoolbox.fcp.cafe) has been bring gyroscope controls to Final Cut Pro for four years, haha.

Also... Nariman Gafurov also shared this today:

> I quickly created a free, lightweight, and simple extension for Final Cut that uses Gyroflow data. Simply copy the desired file from the timeline and paste it into the extension, adjust settings, and click Stabilize. Once the file is ready, transfer it from the extension to the timeline. You must have the free Gyroflow installed for installation and use! I think it's convenient for most tasks! Download and use it. [https://narimangafurov.ru/en/ng-stabilize](https://narimangafurov.ru/en/ng-stabilize)

...so my first instinct was... "garnsnabbit... vibe-coders have moved on from colour grading tools to gyro data". Urgh.

However, at this point, I hadn't actually looked deeply at Kredi Gyro, and I hadn't actually watched the video yet.

When I finally downloaded and inspected Kredi Gyro, I noticed something REALLY interesting...

![](/static/kredi-gyro-01.png)

Wait... what? `Formal Imaging Ltd`? That sounds *very* familiar.

Could it be related to `Formal Technology Ltd`? Ummm...

And then Riccardo Fasoli confirmed my suspicion...

Kredi Gyro was coded by... **Dmitry Lavrov**.

*Genius* Dmitry Lavrov.

*Color Finale creator* Dmitry Lavrov.

Dmitry is an industry veteran. He worked at Art Tek - one of the first computer graphics studios in Russia.

He's worked at Steepler Graphics Group - where he was product specialist for 3D systems from Wavefront, Alias and TDI.

He's worked at FilmLight and MPC.

He knows a **LOT** about colour science.

Inspecting Kredi Gyro - this wasn't some "vibe-coded" app.

Whilst it uses the same OpenCV fisheye model and GPMF tags as Gyroflow, it doesn't appear to have any of the same code - Dmitri built this from *scratch*. 🤯

I'm good virtual friends with the INSANELY talented [AdrianEddy](https://github.com/AdrianEddy) - the creator of Gyroflow.

I honestly reckon he's one of the smartest and hardest working people I know in the entire world. He's a literal genius.

So the thought of anyone tackling gyroscope metadata without a degree in mathematics or computer science seemed *very* unlikely.

However, once I heard Dmitri was behind this one... it all made sense. Dmitri is insanely smart.

We've also had cat-an-mouse dances before...

Color Finale Transcoder added transcoding of Blackmagic RAW to Final Cut Pro via a Workflow Extension.

Then [BRAW Toolbox](https://brawtoolbox.fcp.cafe) did this natively/directly in Final Cut Pro via FxPlug.

Color Finale wasn't impressed, haha...

![](/static/color-finale-twitter.png)

Of course, [BRAW Toolbox](https://brawtoolbox.fcp.cafe) was on the Mac App Store, so it was approved and notarised by Apple - nothing "illegal" - although definitely some big workarounds.

In fact, jump forward to 2026, and Apple's even promoting BRAW Toolbox at their Apple Immersive Event, haha.

![](/static/dashwood-immersive.jpg)

Eventually Color Finale decided to compete with [BRAW Toolbox](https://brawtoolbox.fcp.cafe) directly and added their own FxPlug - using the same technique as [BRAW Toolbox](https://brawtoolbox.fcp.cafe), haha.

I've been in touch with Dmitri a few times over the years with CommandPost, trying to get Tangent panels playing nicely with CommandPost + Color Finale. He's INSANELY smart - one of the best in the industry.

So yeah... this wasn't some vibe-coded app, it was something built by someone who knows what he's doing.

But still... just like Color Finale - it wasn't the first. [BRAW Toolbox](https://brawtoolbox.fcp.cafe) was first to bring native Blackmagic RAW to Final Cut Pro, and [Gyroflow Toolbox](https://gyroflowtoolbox.fcp.cafe) was the first to bring gyroscope data to Final Cut Pro.

Gyroflow Toolbox is also [open source](https://github.com/latenitefilms/GyroflowToolbox) and only **USD$9.99** on the Mac App Store if you don't want to build it yourself - so I'm not *entirely* sure why Riccardo Fasoli & Dmitry Lavrov decided to go head-to-head with an open source and cheap app, but here we are.

However, I'm now getting at least 20 emails a day about vibe-coded apps, so it's nice to be surprised by a product that has an AMAZING launch video, great looking website, and built by someone who knows more than I will ever know about colour science.

Crazy times!

So whilst I would **personally** recommend you try [Gyroflow Toolbox](https://gyroflowtoolbox.fcp.cafe) - I also suggest you try [Kredi Gyro](https://kredi-lab.com/gyro/) as well - because the world still needs geniuses like Dmitry employed to come up with original ideas and techniques.

In other news... **Jumper** has just had a **BIG** update!

![](/static/jumper-mobile.jpg)

**Jumper v2026.12.08 (Build 3749)** contains:

**🥳 New Features:**
- **Remote view:** send a link, and a producer, director or client can use your Jumper from any browser or phone, without installing Jumper or having the footage. They can search, pick favorite shots into tag collections, comment and color-mark clips, and download subclips.
- **Group by clip:** see a visual search's results clip by clip, best clip first, instead of scattered through the list. Thanks to @Toni_Melis!
- **Hide people:** tidy up a Face Collection by hiding extras and background faces without deleting them. Thanks @Bryan Fugal!
- **Mapped mounts:** Mac and Windows computers sharing an Analysis folder can open each other's results. Thanks @BoxMan_Actual!
- **Tags:** add all of a tag's clips to your timeline in one click.
- **Lifetime licenses:** Jumper warns you before an update your license doesn't cover, and you can renew right in Jumper.
- **Final Cut Pro:** AI agents can now read your Final Cut Pro 13 timeline.

**🔨 Improvements:**
- Summary Analysis writes clearer overviews and sections, and names people and speakers more reliably.
- Reference photos name people more reliably, and Jumper tells you who it couldn't name and why.
- **Avid:** speakers in Op Atom files can now be named from the faces on screen, and Summary Analysis combines the Op Atom files of a Master Clip into one summary. Thanks for reporting @Ben B!
- Teammates' tag comments show up within seconds.
- Cancelling a face analysis no longer throws away the faces it already found.

**🐞 Bug Fixes:**
- **Final Cut Pro:** drop-frame clips (e.g. 29.97 DJI, Sony, Canon) now land on the right frame.
- Fixed Summary Analysis failing or crashing Jumper on very long transcripts, such as song lyrics.
- Fixed a Mac crash on launch caused by a media file that couldn't be read. Thanks for reporting Simon Kofkin-Hansen!
- Fixed issues with shared Analysis folders on NAS and SMB shares.
- Fixed an issue where Jumper could leave some UI buttons unresponsive after a license was first activated.
- Plus many other small improvements and bug fixes!

You can read all the details on the [official blog post](https://getjumper.io/blog/release_notes_december_08_2026).

Now this is a BIG update, and an exciting one for me!

Back on **29th April 2025**, I wrote on the Jumper Discord:

> Curious… if you could create a magic/share link in Jumper Standalone and send it to someone so they could open the exact same Jumper user interface in their web browser - would that be of interest? Instead of “Reveal in Finder”, you’d have a “Download” button. There wouldn’t be any cloud uploads - your local Jumper machine would essentially act as a server. It wouldn’t be like Frame.io for example, were you could “play” the clip - it would be the same 1fps search results you currently see in Jumper for FCP/Premiere/Avid/Resolve. We could add some buttons to flag/tag/favourite search results, so remote users can make selects. Thoughts? Ideas? Concerns?
>
> Well, technically all the Jumper Engine (ie JumperHelper.app) does is act as a local web server anyway for the current user interface for Jumper Standalone so even today if you had a VPN, and set things up correctly you could access the Jumper UI remotely. But yes, the idea would be that we would use Google Cloud Platform and CloudFlare to host the web interface (same as our existing Accounts website), then just create a secure connection between the web interface and the Jumper Engine on your local machine, to pass all the metadata and thumbnails across. Basically we just transmit a big blob of JSON data, back and forth and away we go.

Then on **3rd May 2025** I wrote:

> Ok… so here’s my grand plan - curious to hear your feedback!
>
> We have Jumper for Final Cut Pro, Jumper for Avid Media Composer, Jumper for DaVinci Resolve and Jumper for Adobe Premiere Pro. These are our existing products with a more expensive Pro tier.
>
> We will also have Jumper Standalone - which should come free with any of the above NLE products, but you should also be able to buy it as standalone. There will also be Jumper Standalone Pro (more on this shortly…).
>
> From a practical perspective - this is all just the one Mac DMG - just like the current beta which has all four NLEs and Standalone built in.
>
> The new feature will be “Remote Users”. This should be a Pro only feature. So by owning Jumper Pro (NLE or Standalone) you get access to “Remote Users”.
>
> We add a new product on the website and Accounts page to sell “Remote Users”. You can buy as many “Remote Users” as you need.
>
> Now, when using Jumper Pro (NLE or Standalone) - you get a new button enabled in the Media Panel - a share icon. When you click on it, you get a list of emails and ability to add a new email. This will share the CURRENT Media Panel contents - ie the media panel state is frozen in time.
>
> So let’s say I’m the editor. I have a Jumper Pro for FCP license and 5 remote user licenses. I can see all six licenses in my Accounts page.
>
> I want to share my Media Page with Max. I simply put in Max’s email and press share.
>
> If Max has an existing Jumper Account, we’re good to go, but if we don’t have Max’s email in Jumper’s license system we send Max an email explaining he needs a Jumper account to use “Remote Users”.
>
> Once Max signs into the accounts page, he’ll see no existing Jumper licenses - Max has never bought Jumper before, but he will see one “Active Share”.
>
> Max clicks on the “Active Share” and this opens a new window, with the Jumper UI (same as the NLE’s and Standalone). The Media Table is populated with the data that was saved when the share was created - ie it’s frozen in time.
>
> The Frontend Jumper UI is actually passed along from Chris’s Mac - ie Chris’s Mac is basically acting as the “server”, and passing both the UI and the Jumper results to Max - no cloud processing or storage,
>
> So basically, as far as Max is concerned - it LOOKS like he’s just using our regular Jumper Standalone app, but it’s in the browser, and all the work is actually being done on a Mac somewhere and NOT in the cloud.
>
> In terms of licensing, when Max opens that link, we simply checkout one of Chris’s “Remote User” Licenses, and return it when the account has been logged out or inactive for 5mins.
>
> So if you want to share 5 share links with 5 different people, you need 5 “Remote User” licenses.
>
> Easy!
>
> Basically now a “Remote User” can browse through Jumper’s search results in EXACTLY the same way and UI as if they were locally working on the machine using Jumper Standalone.
>
> We can then add new buttons to favourite/flag shots, so Max can use Jumper remotely in his browser to search for the shots he wants, and mark them, which Chris can then see.
>
> We won’t be “streaming” video - the “Remote User” will work exactly the same as the current Jumper for NLEs, in that we just pass along metadata with the 1fps (or whatever frame rate it is for the ML analysis) thumbnails.
>
> Basically we give remote users access to the Jumper UI on another machine.
>
> Maybe we could add another Toggle in the Jumper UI next to “search all analysis files” to “only show favourites”, and when ticked in Jumper (NLE or Standalone), we only show favourites - which would have been selected by a “Remote User”.
>
> So client uses remote account to make selects, then editor can search Jumper, but only show what the client as selected.
>
> We could do “favourite range” and “favourite entire clip” buttons on the Remote User UI.
>
> Remote users should also be able to add range and clip comments.
>
> Basically, we’ll need to update the Jumper internal database to have a whole bunch of internal metadata fields - both for the entire clip, and clip ranges. We could also pre-populate, and also expose all that metadata in Jumper’s UI, taking it from the NLE.
>
> For example, in FCP-land, when you import a clip, we could read ALL the metadata fields for each clip, and insert that into Jumper’s internal database, and allow you to see that metadata in the Jumper UI. Maybe this could be a new search method - ie visuals, speech, metadata - so you can search by metadata, but add some ML intelligence so that, for example, if a BRAW clip contains GPS metadata - you can search for “Melbourne”, and it will find clips that have Melbourne GPS data.
>
> Thoughts?
>
> It also means you could share multiple share links with different media table contents to the same person. For example, one client (ie an ad agency creative) might have three different jobs from the same editor.

Jump forward to today, and Max & Anton have finally built what I always wanted... a "Remote view". 🥳

I can't WAIT to hear what Jumper users do with it - EXCITING!

You can download and learn more [here](https://getjumper.io/?ref=fcpcafe).

**CommandPost v3.1.4 (Build 8189)** also shipped to our TestFlight users:

**🎉 New Features**
- Added **Multi-Display ProRes Screen Recording & 5-Angle Final Cut Pro Multicam** to record left and right 5K displays (plus optional bottom-right webcam picture-in-picture) alongside webcam video and Sound Devices MixPre audio to ProRes, then build a DTD-valid five-angle Final Cut Pro multicam timeline directly in a new or existing library.
- Added **Universal Pasteboard & Motion Template Relinker** ([#47](https://github.com/CommandPost/CommandPost/issues/47), [#3049](https://github.com/CommandPost/CommandPost/issues/3049), [#2785](https://github.com/CommandPost/CommandPost/issues/2785)) to convert copied Final Cut Pro items for Apple Motion and Apple Motion `OZPasteListType` back to Final Cut Pro, convert Final Cut Pro clips and keyframes for Adobe Premiere Pro and After Effects, inspect active pasteboard formats and relink missing Motion Templates directly on the pasteboard.
- Added **Copy Table Under Pointer** ([#2448](https://github.com/CommandPost/CommandPost/issues/2448)) to copy any table or outline beneath the mouse cursor as TSV or RFC 4180 CSV via CommandPost Helper.
- Added **Edit Clip in Adobe Audition** ([#1891](https://github.com/CommandPost/CommandPost/issues/1891)) to resolve a selected Final Cut Pro timeline or browser clip's media file and open it directly in Adobe Audition.
- Added a **Scan For Motion Templates** button in Settings and an assignable `fcp.content.rescan` action so newly installed templates and presets can be rescanned on demand ([#3618](https://github.com/CommandPost/CommandPost/issues/3618)). Thanks TechMixr!
- Published all seven matching signed and notarised companion installers on the [3.1.4-build-8189 release](https://github.com/CommandPost/CommandPost/releases/tag/3.1.4-build-8189): [CommandPost Helper](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Helper-3.1.4-8189.dmg), Apple Motion plug-ins for [DaVinci Resolve](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Motion-Resolve-3.1.4-8189.pkg), [Adobe Premiere Pro](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Motion-Premiere-3.1.4-8189.pkg) and [Avid Media Composer](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Motion-Avid-3.1.4-8189.pkg), plus External Action Plugins for [Elgato Stream Deck](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-StreamDeck-Plugin-3.1.4-8189.pkg), [Logitech Options+ & Loupedeck 6.x](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Logitech-Plugin-3.1.4-8189.pkg) and [Raycast](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8189/CommandPost-Raycast-Plugin-3.1.4-8189.pkg).

**🔨 Improvements**
- Sped up **Blackmagic Micro Color Panel** and **Tangent Ripple** colour wheel updates when no clip is selected (playhead target) via an anchored playhead fast path, and raised Tangent Ripple outer trackball normal sensitivity to match Midtones and Micro Color Panel ([#3617](https://github.com/CommandPost/CommandPost/issues/3617)). Thanks Iain Anderson!

**🐞 Bug Fixes**
- Fixed saved `.effectsPreset` items failing as unavailable in Final Cut Pro, traversed non-localised and symlinked Motion Template directories safely and improved preset category resolution ([#3618](https://github.com/CommandPost/CommandPost/issues/3618)). Thanks TechMixr!
- Fixed inline **Automation** step and numeric parameter edits being lost on navigation or duplication by automatically debouncing and flushing live edits and adding `Cmd+S` save without affecting modal binding sheets ([#3619](https://github.com/CommandPost/CommandPost/issues/3619)). Thanks TechMixr!

Alas, we're still waiting on Apple to approve or reject the Mac App. 🫠

![](/static/still-waiting.png)

However, the next build for **CommandPost v3** is going to be BIG! Hopefully I'll be able to share more tomorrow!

In other news...

[**Worx4 X 1.3.13**](https://apps.apple.com/au/app/worx4-x/id1195903030) now reads **FCPXML v1.15** and fixes a crash when opening RED `.R3D` media. If you're trimming a project down to just the media it uses before an archive or handoff, you can now give Worx4 X a v1.15 export without going back to Final Cut to export an older XML version.

If you've ever cut an explainer to a scratch voice-over, [Reckon’s Speech & Sound Effects](https://fxfactory.com/news/reckon-speech-sound-effects-finalcutpro/) has a neat trick: put the script in a title on your Final Cut timeline, audition a few takes, then drag the one you want back into the edit. It can generate short stereo sound effects from a description, too. There are local models that run offline after download, and online models are optional.

Also new on FxFactory is [Flowchart for Final Cut Pro](https://fxfactory.com/news/flowchart-finalcutpro/). It gives you animated connectors, labels, icons and media placeholders to build a process diagram in the edit. Handy when a training video needs to show which step leads where without a detour into Motion.

And for something a bit weirder, [Visions](https://fxfactory.com/news/visions-finalcutpro-motion-davinciresolve/) from Herbistry works with the textures and movement already in your footage. Think walls that seem to breathe and motion trails for a stylised POV shot. It's available for Final Cut Pro, Motion and DaVinci Resolve.

That's all for today. Thanks team! 👋

[!button text="Discuss this news item" variant="info"](news/20261209/#discuss-this-page)

---

!!!tip Sponsored
Native Blackmagic RAW support in Final Cut Pro.<br />
[Download BRAW Toolbox](https://brawtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

### [7th December 2026](/news/20261207)

Happy Monday! 👋

First up, let's start with a video - [Ai -1 | Me - 0](https://www.youtube.com/watch?v=CGoFUxCmBdA) by kold and Daniel Tremsky:

[![](/static/15years-youtube.jpg)](https://www.youtube.com/watch?v=CGoFUxCmBdA)

It's absolutely STUNNING. So insanely well put together - love it!

You can also watch the behind the scenes:

[![](/static/15years-bts-youtube.jpg)](https://www.youtube.com/watch?v=58SmaHMgsZo)

Oh man, I would have LOVED these tools when we did [The Wizards of Aus](https://twoa.tv) many years ago!

Whilst we're watching videos, I appeared on the Final Cut Grill:

[![](/static/chris-on-fcp-grill-2026.jpg)](https://www.youtube.com/watch?v=21LyfvTCEUY)

If you're more a podcast person, you can also listen to Final Cut Grill in your [favourite podcast app](https://grill.fcp.cafe).

If you're more a reader, read: [Panavision: The Shopkeeper, the Monopoly and the Murder](https://roughcut.heyeddie.ai/p/panavision-the-shopkeeper-the-monopoly).

...and then read: [Nearly 80% of ACE Editors Surveyed Are Using AI, New Report Finds: ‘You Adapt or Die’](https://variety.com/2026/biz/news/surveyed-ace-editors-using-ai-avid-data-finds-1236947004/).

In software news...

**CommandPost v3** has also been full-stream ahead.

**CommandPost v3.1.4 (Build 8188)** includes:

**🎉 New Features**
- Added deep **Adobe Audition 2027**, **Adobe Lightroom (Desktop)** and **Adobe Animate 2027** support with native typed actions, shortcuts, menus, state feedback and starter control surface layouts for all three applications, keeping Lightroom desktop separate from Lightroom Classic.
- Added **Canon `.rmf` Cinema RAW Controls** in Final Cut Pro with clean-room Media Extension RAW processing (10 parameters, 7 output colour spaces and persistent sidecars).
- Added **Automations Duplication & Inline Creation** ([#3614](https://github.com/CommandPost/CommandPost/issues/3614), [#3615](https://github.com/CommandPost/CommandPost/issues/3615)) to duplicate whole automations and individual steps (including nested steps), and create a new automation seeded with the selected action directly from the binding editor. Thanks Iain Anderson!
- Added **Multi-Mac Companion Pairing & Vision Pro Control Access** on iPhone, iPad and Apple Vision Pro so you can pair with another Mac or switch between paired Macs without forgetting existing pairings, follow the active paired Mac for Live A/V Output, and open Settings or Control Surface directly from the Vision Pro A/V Monitor bottom ornament and status overlay.
- Published all seven matching signed and notarised companion installers on the [3.1.4-build-8188 release](https://github.com/CommandPost/CommandPost/releases/tag/3.1.4-build-8188): [CommandPost Helper](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Helper-3.1.4-8188.dmg), Apple Motion plug-ins for [DaVinci Resolve](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Motion-Resolve-3.1.4-8188.pkg), [Adobe Premiere Pro](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Motion-Premiere-3.1.4-8188.pkg) and [Avid Media Composer](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Motion-Avid-3.1.4-8188.pkg), plus External Action Plugins for [Elgato Stream Deck](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-StreamDeck-Plugin-3.1.4-8188.pkg), [Logitech Options+ & Loupedeck 6.x](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Logitech-Plugin-3.1.4-8188.pkg) and [Raycast](https://github.com/CommandPost/CommandPost/releases/download/3.1.4-build-8188/CommandPost-Raycast-Plugin-3.1.4-8188.pkg).

**🔨 Improvements**
- Defaulted newly assigned **Blackmagic Micro Color Panel** relative controls to `0.1` sensitivity ([#3616](https://github.com/CommandPost/CommandPost/issues/3616)). Thanks Iain Anderson!
- Hardened execution deadlines, cancellation, queues, host panels and error handling across Final Cut Pro, Adobe Creative Cloud, DaVinci Resolve, Avid Media Composer, Capture One, Toon Boom, Everyday Mac, Creator Studio and Core Bridges.

**🐞 Bug Fixes**
- Fixed false host-language mismatch errors in **Lightroom Classic** and automatically resolved Library and Develop module `Settings` counterparts (such as `Paste Settings from Previous`) ([#3616](https://github.com/CommandPost/CommandPost/issues/3616)). Thanks Iain Anderson!
- Resolved **Apple Vision Pro A/V Output** VideoToolbox encoder crashes, Vision Pro black-screen recovery, clean-feed IOSurface pool exhaustion, Final Cut Pro audio capture, unexpanded overlay fallback tokens and locale formatting on ports and process IDs.
- Fixed **Apple Motion** plug-in animated template parameter XML curve patching, Adobe Premiere Pro frame-0 scrubbing stalls and Dark Mode contrast in Edit Template Settings.

**CommandPost v3.1.3 (Build 8187)** includes:

**🎉 New Features**
- Added **Live A/V Output Remote Streaming** to stream real-time Final Cut Pro A/V Output to Apple Vision Pro, iPhone and iPad, including HDR, 360° and stereoscopic timelines over Wi-Fi or Developer Strap.
- Added **Final Cut Pro Team Collaboration** ([#3553](https://github.com/CommandPost/CommandPost/issues/3553)) to package, merge and synchronise Final Cut Pro library and event changes with versioned snapshots, SHA-256 open-library safety guards and built-in conflict review. Thanks fleelife!
- Added **External Action Bridge & Optional Plugins** with an opt-in loopback bridge in Settings, interactive Allow pairing and sensitive-action gating, plus optional notarised User-Domain `.pkg` installers on the [3.1.3-build-8187 release](https://github.com/CommandPost/CommandPost/releases/tag/3.1.3-build-8187) for [Elgato Stream Deck](https://github.com/CommandPost/CommandPost/releases/download/3.1.3-build-8187/CommandPost-StreamDeck-Plugin-3.1.3-8187.pkg), [Logitech Options+ & Loupedeck 6.x](https://github.com/CommandPost/CommandPost/releases/download/3.1.3-build-8187/CommandPost-Logitech-Plugin-3.1.3-8187.pkg) and [Raycast](https://github.com/CommandPost/CommandPost/releases/download/3.1.3-build-8187/CommandPost-Raycast-Plugin-3.1.3-8187.pkg). Thanks Scott Simmons!
- Added **Apple Motion Quick Look Extensions** for Finder thumbnails and animated Quick Look views of `.motn`, `.moti`, `.moef` and `.motr` files rendered through CommandPost Helper.
- Added a floating **Tangent Ripple HUD** ([#3608](https://github.com/CommandPost/CommandPost/issues/3608)) displaying assigned Ripple controls and live control values. Thanks Iain Anderson!
- Added **Analogue Stick Dead Zones & Threshold Triggers** ([#3610](https://github.com/CommandPost/CommandPost/issues/3610), [#3612](https://github.com/CommandPost/CommandPost/issues/3612)), including per-controller analogue dead zones, clearer Speed vs Move assignment guidance and configurable one-shot threshold triggers on analogue sticks, triggers, sliders and faders. Thanks Iain Anderson!
- Added **Lightroom Classic Develop Temperature** Set, Adjust and Reset actions for global Develop Temperature. Thanks Iain Anderson!

**🔨 Improvements**
- Improved dial and trackball responsiveness on **Tangent Ripple** and **Blackmagic Micro Color Panel** ([#3608](https://github.com/CommandPost/CommandPost/issues/3608), [#3547](https://github.com/CommandPost/CommandPost/issues/3547)). Thanks Iain Anderson!
- Cached active **Final Cut Pro Command Set** lookup to eliminate rapid-trigger timeouts and preserve ordered trigger bursts ([#3611](https://github.com/CommandPost/CommandPost/issues/3611)). Thanks Iain Anderson!

**🐞 Bug Fixes**
- Fixed **Korg nanoKONTROL2** `CTRL` port matching and generic MIDI CC button learning ([#3609](https://github.com/CommandPost/CommandPost/issues/3609), [#3613](https://github.com/CommandPost/CommandPost/issues/3613)). Thanks Iain Anderson!

Today I'm also working on a bunch of cool new things, and some improvements based off real-world feedback from our 58 TestFlight users.

Exciting times!

In other news...

[getautoghost](https://github.com/getautoghost) writes:

> **AutoGhost 1.2** is out. [AutoGhost](/ecosystem/tools/#autoghost) is a Mac app that edits multicam podcasts and interviews. Drop in your camera and audio files and it syncs them by sound, works out who is speaking, cuts to the right camera, trims long pauses and evens out the voices.
>
> You can finish in Final Cut Pro as a real multicam project, or stay in **AutoGhost Studio**, which adds name graphics, your logo, intro, outro and music, and exports the finished video (horizontal or vertical) without any editing software. It can also learn a regular show's style from a few finished episodes, and it works in English and Arabic.
>
> Version 1.2 is built for real shoots: an episode recorded in parts is joined into one edit, and a camera that stopped and started again stays one camera instead of becoming a new angle.
>
> There's now a one-time **Lifetime** licence (USD$299, no subscription, updates included) alongside the monthly and yearly plans, and a 7-day free trial. Learn more on the [AutoGhost website](https://autoghost.studio/?ref=fcpcafe).

That's it for today. Chat later! 👋

[!button text="Discuss this news item" variant="info"](news/20261207/#discuss-this-page)

---

!!!tip Sponsored
Gyroscope Stabilisation in Final Cut Pro.<br />
[Download Gyroflow Toolbox](https://gyroflowtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

### [6th December 2026](/news/20261206)

Happy Sunday! 👋

First up... I love The Muppets:

[![](/static/muppets-yule.jpg)](https://www.youtube.com/watch?v=dFUAkdwrOT4)

In more general world news, this article was super interesting:

- [Inside the ‘horrible game of telephone’ that set off panic on AI and encryption](https://edition.cnn.com/2026/12/05/business/ai-companies-doomsday-forecasts-blind-spot)

Crazy times.

Ok, back to Final Cut Pro... Let's start off with same MASSIVE **CommandPost v3** news...

[CommandPost v3.1.3 (8186)](https://commandpost.fcp.cafe/commandpost-v3/release-notes/) brings an **A/V Output Monitor** to Final Cut Pro. 🥳

You can put the picture on a fullscreen reference display with scopes, anamorphic de-squeeze, framing guides and even metadata burn-in (yes, I've Sherlocked my own [Metaburner](https://metaburner.fcp.cafe)). 🤯

You can also take this feed, and output it to a Blackmagic DeckLink, so your clients can also see what you're seeing.

There’s also a new CommandPost v3 **Media Extension**, which adds support for Canon Cinema RAW `.rmf` clips, including their WAV sidecars.

Whilst we can't override Final Cut Pro's native RAW still image support - we have a workaround! Add `cp` to the end of the file extension for `.dng`, `.nef`, `cr2`, etc and the Media Extension will bring in the RAW still as a one-frame video with RAW controls!

But it's not just Final Cut Pro that gets the love...

The [optional Apple Motion plug-ins](https://github.com/CommandPost/CommandPost/releases/tag/3.1.3-build-8186) let you load Apple Motion templates in DaVinci Resolve, Adobe Premiere Pro and Avid Media Composer! 😳

This is pretty awesome, as it means ALL video edits on Mac can now make use of Motion's insanely awesome ecosystem of effects, generators, titles and transitions.

![](/static/commandpost-v3-avid.png)

![](/static/commandpost-v3-resolve1.png)

![](/static/commandpost-v3-resolve2.png)

![](/static/commandpost-v3-resolve3.png)

This is a BIG update - but we're not done yet...

We're also STILL waiting on Apple to review the Mac app. Sigh.

Here's the full release notes:

**🎉 New Features**
- Added **Final Cut Pro A/V Output Monitor** (sandboxed CoreMediaIO Camera Extension with GPU scopes, anamorphic desqueeze, framing mattes, metadata burn-ins and fullscreen reference displays), plus optional **Blackmagic DeckLink** bridge support in CommandPost Helper.
- Added built-in **Multi-Format Media Extensions** supporting Canon `.rmf` Cinema RAW clips (with Metal/CPU debayering and `.wav` sidecars) and 24 `.*cp` RAW still and image sequence formats (`dngcp`, `nefcp`, `cr2cp`, `cr3cp`, `arwcp` and more).
- Added optional notarised **Apple Motion plug-in** installers (Build 5, Apple Silicon) on the [3.1.3-build-8186 release](https://github.com/CommandPost/CommandPost/releases/tag/3.1.3-build-8186) for [DaVinci Resolve](https://github.com/CommandPost/CommandPost/releases/download/3.1.3-build-8186/CommandPost-Motion-Resolve-5.pkg), [Adobe Premiere Pro](https://github.com/CommandPost/CommandPost/releases/download/3.1.3-build-8186/CommandPost-Motion-Premiere-5.pkg) and [Avid Media Composer](https://github.com/CommandPost/CommandPost/releases/download/3.1.3-build-8186/CommandPost-Motion-Avid-5.pkg).
- Added Final Cut Pro workflow actions including **Jumper Selects**, **Timeline QC**, **Compare Two Cuts**, **Preview Timeline Handoff**, eased **Motion & Speed Presets**, **Export Open Project to AAF**, **Import AAF Audio to FCPXML** (with reusable mixer layouts), **Viewer Guides**, **Keyword Editor Sets**, **Timeline Lanes**, **Multicam** angle/component bindings, **Distinct-Source Transcoding** and **Clipboard Captions**.
- Added **Everyday Mac** actions including **Countdown Timers**, **Hold to Mute Mac Microphone**, saved **Window Workspaces**, **Undo Last Window Move**, **Copy Text from Screen**, **Clipboard Slots**, **Clean Clipboard Text**, **Join Next Meeting**, **Compare Times Across Cities**, **Make Shareable Images from Finder**, **Batch Rename Finder Selection** and **Run Automation on Finder Selection**.
- Added **Adobe Premiere Pro 27** timeline editing and turnover actions and **Premiere Pro Project Downgrader**.
- Added direct USB **Insta360 Link** camera controls and assignable hand gestures, **Sound Devices MixPre-3 II** USB audio settings, **Search Console** pinned/hidden actions and named macro/Shortcut/menu discovery, five-step first-install onboarding overview, and a post-update **What’s New** screen.

**🔨 Improvements**
- Added **Logitech G13** Logitech Gaming Software XML profile import, custom button labels showing assigned shortcuts, 4-way assignable thumb-stick directions and live application/bank LCD status ([#3605](https://github.com/CommandPost/CommandPost/issues/3605)). Thanks Adkimery!
- Added **Blackmagic Speed Editor** Timeline Snapping lamp feedback, **Binepad BNK16 Wireless** HID boot-keyboard pairing, and per-file **Watch Folder** review before dispatch.
- Enabled automatic **CommandPost Helper** updates by default once installed so staged matching Helper updates finish in place when idle. Thanks Larrie X!
- Improved **Workflow Extension** playhead scrubbing speed and responsiveness, renamed the extension entry cleanly to **CommandPost v3** in Final Cut Pro, remembered the last selected source in **Assign Press**, fitted device diagrams cleanly beside the inspector and wrapped the **Assignments For** layout status note. Thanks Larrie X!

**🐞 Bug Fixes**
- Fixed **Tangent Ripple** starter dial direction so clockwise turns increase brightness and saturation ([#3606](https://github.com/CommandPost/CommandPost/issues/3606)), and corrected Button **A** and Button **B** positions between the trackballs in the Ripple diagram ([#3607](https://github.com/CommandPost/CommandPost/issues/3607)). Thanks Iain Anderson!
- Fixed AppKit control assignment drag-and-drop initiation and compatible drop-target highlighting ([#3565](https://github.com/CommandPost/CommandPost/issues/3565)). Thanks Iain Anderson!
- Fixed **Adobe Premiere Pro 27** native **Apply Preset** delivery across both normal and wide Effects panels using unmodified pointer events and Effect Controls confirmation.
- Fixed Final Cut Pro **Choose Workspace**, **Colour Wheels** Temperature and Tint live refresh and reset, and optional Final Cut Pro workspace recall in **Select Bank**. Thanks Larrie X!
- Fixed paired iPhone, iPad, Apple Watch and Apple Vision Pro button availability refreshing on Mac foreground application switches and clearer unavailable-control explanations. Thanks Alister Robbie!

I'm currently also working on some really cool things based on community feedback:

- Various bug fixes and user interface improvements based on feedback from our 55 TestFlight users
- QuickLook support for Apple Motion files
- Stream from A/V Output to CommandPost's Vision Pro and iPhone/iPad app
- Plugin for the official Loupedeck software
- Plugin for the official Stream Deck software
- Plugin for the official Raycast software

Exciting times!

In other news...

[SendToX v1.2.11](https://apps.apple.com/au/app/sendtox/id496926258) fixes how it identifies the installed copy of Final Cut Pro. A small update, but worth trying if an XML handoff from Premiere or an older Final Cut project is stumbling when it tries to open Final Cut.

Enjoy your Sunday! 👋

[!button text="Discuss this news item" variant="info"](news/20261206/#discuss-this-page)

---

!!!tip Sponsored
**Keyframe Toolbox brings full keyframe animation graphs to Final Cut Pro.**\
Way beyond simple easing, Keyframe Toolbox offers advanced animation control with support for oscillations, bounces, user presets, linking animation to audio, 360° reframing and now speed ramping. More updates coming soon — [grab it from the Mac App Store now](https://apps.apple.com/app/keyframe-toolbox/id6759331578)!
!!!

---

### [5th December 2026](/news/20261205)

Happy Saturday! 👋

A few interesting things hit my inbox this morning...

**moonpost** writes on the FCP Cafe Discord:

> another potential option appears: framerate.tv just sent out an email announcing "Transfers" to send/receive/store files on your account. 15GB included to start, $0.08/gig/month above that. only pay for what you store, unlimited sending and receiving.

You can learn more on the [FrameRate website](https://framerate.tv).

**Lucas Stanus** writes on Facebook:

> I built a little Mac/iPhone app to find which drive my footage is on (even unplugged) and clean up render files
>
> Hey everyone,
>
> I'm Lucas, I shoot mostly outdoor stuff in the French Alps. Like a lot of you I ended up with a drawer full of T7s, a few LaCies and a NAS, and every time a client asked for an old project it was the same thing: plug in drive after drive until I find it.
>
> So about a year ago I started building a small app for myself to fix that. It's called Disk Finder. Basically it's a big catalog of all your drives. You plug a drive in once, it indexes everything on it, and after that you can search your files even when the drive is unplugged and sitting on a shelf. You type the name of a project or a clip and it tells you which drive it's on.
>
> I've used it every day since, and all my friends in production ended up using it too (they're the ones who pushed me to put it out there, honestly). So it's on the App Store now.
>
> What it does:
>
> - Search all your drives at once, plugged in or not. It also works from Spotlight: cmd+space, type a file name, and you see which drive it's on.
> - See how much space is left on every drive, and which one has room for your next project.
> - A breakdown of your storage: videos, photos, audio, drives almost full, drives you haven't updated in months, duplicates. It also finds old render files from Final Cut, Premiere and Resolve. On my side it found 180 GB I had completely forgotten about.
> - Team libraries: you share a library with your crew, everyone adds their own drives, and everybody can search the whole thing.
> - Works with a NAS too, and there's an iPhone/iPad version so you can check from set.
>
> For context, it tracks 19 drives for me right now, about 65 TB and 90,000 video files.
>
> It's $9.99 / €9.99, one time, for Mac, iPhone and iPad. No subscription, no account, your catalog stays in your own iCloud.
>
> I'm a one-person dev (and a video guy first), so if something feels weird or you'd like a feature, tell me, I read everything.

You can learn more on the [Mac App Store](https://apps.apple.com/app/disk-finder-offline-catalog/id6834516751).

If Final Cut Pro has ever rejected a flattened multicam timeline with a “DTD validation failed” error, [Multicam Flattener v1.2.4](https://apps.apple.com/au/app/multicam-flattener/id6463757987?mt=12) is worth a look.

The update fixes a specific case where Final Cut Pro exports a clip without all its media details. Multicam Flattener now rebuilds those details so the flattened timeline can import back into Final Cut. Handy if you’re committing your angle choices before a turnover and the XML won’t come back in.

That's it for today. Thanks team!

[!button text="Discuss this news item" variant="info"](news/20261205/#discuss-this-page)

---

!!!tip Sponsored
**ScriptStar brings text transcripts to the Final Cut Pro browser.**\
Transcribe in FCP or using one of our free models, then embed your transcripts as named favorites so you can find the right line straight away. You can also export client-friendly timecoded transcripts — [grab it from the Mac App Store now.](https://apps.apple.com/app/scriptstar/id6759045715)!
!!!

---

### [4th December 2026](/news/20261204)

Happy Friday! 👋

**CommandPost v3** continues to bash along.

I've got some REALLY exciting features in the works which I can't wait to share... soon!

Alas, I'm still waiting for Apple to review the Mac App though. 😭

![](/static/commandpost-waiting.png)

On a more positive note, we also have some new toys in the lab:

![](/static/commandpost-lab-1.jpg)

![](/static/commandpost-lab-2.jpg)

![](/static/commandpost-lab-3.jpg)

...and CommandPost v3 now supports 100 devices! 🤯

![](/static/commandpost-v3-20261204-1.png)

Here's a sneak peak of some of the new features:

![](/static/commandpost-v3-20261204-2.png)

![](/static/commandpost-v3-20261204-3.png)

![](/static/commandpost-v3-20261204-4.png)

![](/static/commandpost-v3-20261204-5.png)

In other news...

Another day, another syncing app! I've just come across [Wedding Sync](https://weddingzone.ro/wedding-sync/en/) - which is free.

I haven't had a chance to test it yet, although I generally just ignore apps that say:

> Wedding Sync is an independently developed project and is currently not digitally signed. Windows or macOS may display a security warning during installation or first launch. Please download it directly from the official website.

If you’ve ever had to move a cut between Final Cut Pro and Premiere Pro, the developer of [OpenOlder](https://openolder.com/fcpxml-to-xml/) has [submitted their free XML converter to the FCP Cafe directory](https://github.com/CommandPost/FCPCafe/pull/595).

It works in both directions and runs in your browser without uploading your XML or media.

Think of it as a way to hand over the cut, not the finish. The developer says it carries clip timing and media references across, but transitions become straight cuts, and things like grades, titles and speed changes don’t carry over.

The [Premiere-to-Final Cut converter](https://openolder.com/xml-to-fcpxml/) writes FCPXML v1.8. Try it on a short duplicate sequence first and check the relink before relying on it for a handoff.

That's it for today. Chat later!

[!button text="Discuss this news item" variant="info"](news/20261204/#discuss-this-page)

---

!!!tip Sponsored
_Advanced Keyframes + Text-based Editing + BRAW + Gyro Stabilisation + Email Comments + iCloud Sharing + MORE!_\
Get all of the **LateNite** Tools on the [Mac App Store](/latenite/#pro-editor-bundles) today!
!!!

---

### [3rd December 2026](/news/20261203)

Happy Thursday! 👋

If you use MovieSlate for your shoot notes, [KeyClips v27.0](https://apps.apple.com/app/id1164219162) is out with Final Cut Pro 13 support. It reads FCPXML v1.15 and can now pick up `.fcpxmld` packages from a watch folder. The update also fixes exports that could fail with an "Invalid edit" error, and gets markers and keywords back where they belong in the cut. It requires macOS 14.6 or later.

[Simon Says Transcription v3.9.92](https://apps.apple.com/app/simon-says-transcription/id1441555493) fixes an issue with filenames containing percent signs, improves upload error handling and updates compatibility with current macOS and Final Cut Pro development tools. A small update, but worth knowing about if a batch of clips is refusing to upload.

And if you jump between Final Cut and Resolve, [DaVinci Resolve v21.2.1](https://www.blackmagicdesign.com/support/family/davinci-resolve-and-fusion) is out. The handy change for shoots with several mics is that Auto Sync Audio now brings across all the audio tracks embedded in a clip. You can also add a volume keyframe from the application menu on the Edit page. [Blackmagic’s announcement](https://lr.linkedin.com/company/blackmagic-design/) has the details.

**CommandPost v3.1.3 (8181)** is also out on TestFlight with some REALLY cool things:

**🎉 New Features**
- Added pure-Swift **Export Final Cut Pro Timeline to AAF** (`AAFKit`, zero third-party AAF libraries or Python runtime) for **Pro Tools**, **DaVinci Resolve (Fairlight)**, **Logic Pro** and **Adobe Audition**, supporting embedded 16-bit or 24-bit PCM audio with configurable handles or linked Broadcast Wave files while preserving audio roles, volume automation, fades, crossfades, pan and timeline markers.
- Added **Yamaha CC1 (Direct USB)** native USB CDC-ACM serial driver with direct access to all 12 colour 72x72 LCD keys, 15 RGB button LEDs, 4 rotary encoders, jog wheel, 100 mm touch-gated motorised fader (**Follow**, **Stay** or **Off**) and four Final Cut Pro starter banks with no vendor driver required.
- Added **Smart Trim** actions, 20 new **Command Editor** and **Colour Inspector** actions (single-view switching for Color Wheels, Color Curves and Hue/Saturation Curves, Match Color source read, Apply and Cancel, and Color Mask duplicate, type, softness, colour and onscreen toggle), generic Inspector direct **Reset** and row button presses, and Browser state capture in **Window Layout Snapshots** for Final Cut Pro.
- Added signed-verified DaVinci Resolve Fusion **Step Back One Frame** beside **Step Forward One Frame**.
- Added an **Adobe Premiere Pro 27** C++ Control Surface SDK transport bridge with 17 `premiere.transport.*` actions and transparent routing of 20 transport key actions with automatic Helper fallback.

**🔨 Improvements**
- Completed **Razer** (`0x00`) and **Tangent Element** LED dimming across control surfaces.
- Updated **Blackmagic Micro Color Panel** starter bindings with Jog, Play/Pause, Previous/Next Edit and Play Selection ([#3590](https://github.com/CommandPost/CommandPost/issues/3590)), finer tenth-step Color Adjustments ([#3592](https://github.com/CommandPost/CommandPost/issues/3592)), smooth coalescing **Temperature** and **Tint** scrubbers ([#3588](https://github.com/CommandPost/CommandPost/issues/3588)), ~340 ms **Toggle Color Correction** ([#3589](https://github.com/CommandPost/CommandPost/issues/3589)) and 0.2 s ring stillness ([#3593](https://github.com/CommandPost/CommandPost/issues/3593)).
- Added `fcptool` XML validation for OpenTimelineIO-to-FCPXML round-trips and completed live verification across DaVinci Resolve Studio 21.2.0.6, Adobe Lightroom Classic 16.0.1, all eight English Apple Creator Studio apps, Jumper, Yamaha CC1 and Korg nanoKONTROL2.
- Updated iPhone, iPad, Apple Watch and Apple Vision Pro companion builds for CommandPost 3.1.3 (8181).

**🐞 Bug Fixes**
- Fixed Helper updater recovery so stale or interrupted Helper update transactions no longer block permanently with `"A different Helper update is awaiting completion"`, bypassed cached Info.plist and trust lookups so manual Helper replacement in `/Applications` is picked up immediately on Check Now, and added clearer Gatekeeper approval guidance for quarantined downloads ([#3596](https://github.com/CommandPost/CommandPost/issues/3596)).
- Allowed deleting an active device without stalling or failing ([#3586](https://github.com/CommandPost/CommandPost/issues/3586)).
- Fixed **Reset Color Wheels** actions to act on the clip under the playhead without requiring explicit selection first ([#3587](https://github.com/CommandPost/CommandPost/issues/3587)).
- Routed Final Cut Pro Audio Inspector volume adjustments through `AXValue` plus `AXConfirm` so live-playback volume rides do not pause playback ([#3575](https://github.com/CommandPost/CommandPost/issues/3575)), and fixed playhead-clip audio keyframe insertion when Browser rows are selected ([#3594](https://github.com/CommandPost/CommandPost/issues/3594)).
- Fixed **Adjust Output Volume** to carry sub-step turns cleanly on quantised CoreAudio devices ([#3595](https://github.com/CommandPost/CommandPost/issues/3595)).
- Fixed Final Cut Pro full-screen Space-transition settling and closed-menu pruning for nested custom Camera LUT folders in CommandPost Helper.

You can learn more on the [CommandPost website](https://commandpost.fcp.cafe).

Thanks team!

[!button text="Discuss this news item" variant="info"](news/20261203/#discuss-this-page)

---

!!!tip Sponsored
The **Final Cut Bro's Pro Zooms 5** completely changes the way you zoom in Final Cut Pro... _forever!_
[Download a free trial today!](https://fcbplugins.com?af=af6b2441744bfbb)
!!!

---

### [2nd December 2026](/news/20261202)

Ah, dammit, I missed "pinch and a punch" day. Doh!

Oh well - welcome to December! 🎅🏻

There were two handy additions to the FCP Cafe directory this week, one for showing a cut and one for handing it over to sound:

[**Cliplifter**](https://cliplifter.app/for/final-cut-pro) is now listed in our Workflow Extensions directory. It sends picture and sound from Final Cut Pro’s A/V Output straight to a client’s browser. They join with a link, without an account or an app. Handy when the director asks to see the other ending and you’d rather play it than export another file! It requires an Apple silicon Mac running macOS 14 or later.

We’ve also added a Tools entry for [**AAF Everything**](https://fcp.cafe/ecosystem/tools/#aaf-everything). We’ve mentioned the converter before, but the workflow extension is worth a look if you’re sending a cut to Pro Tools or Nuendo. It takes the current Final Cut timeline without a separate manual XML export, and turns your audio roles into named tracks. The [developer’s demo](https://aafeverything.app/) converts the first two minutes, so you can check the handoff on your own timeline first.

A couple of Mac App Store updates are out now:

- [**ATEM TO FCP v1.6.4**](https://apps.apple.com/au/app/atem-to-fcp/id6760610577?mt=12) improves exports from long ATEM ISO sessions, including recordings split across files or running past midnight. It fixes a one-frame gap between segments and a bug that could drop ISO or mic audio in Final Cut. There’s also improved LTC sync and a way to select which external audio channels to include.
- [**CoreTrim v1.2.1**](https://apps.apple.com/au/app/coretrim/id6759543723?mt=12) adds FCPXML 1.15 compatibility and fixes multicam exports that were larger than they needed to be. Its export report now gives you more detail on every file, including the ones you chose to skip.

And three from last week in case you missed them:

- [**Reading Is Fundamental! v1.1.3**](https://apps.apple.com/au/app/reading-is-fundamental/id1596591603?mt=12) fixes a possible crash when you close all documents and a layout issue on macOS Sonoma.
- [**Frame.io for Mac v2.11.0**](https://apps.apple.com/au/app/frame-io-video-collaboration/id992958444?mt=12) fixes a bug that could stop uploads from Final Cut Pro on macOS 27.
- [**GPS to FCP Converter v1.5**](https://apps.apple.com/au/app/gps-to-fcp-converter/id6772071749?mt=12) redesigns the SpeedBeat overlay, including a layout for vertical video. You can also rename sports, and the overlays now show consistent speed readings.

In macOS news: [macOS 27.3: New "Accessibility" Permission Warning Is Beyond Ridiculous](https://wojciechkulik.pl/blog/macos-27-3-new-accessibility-permission-warning-is-beyond-ridiculous/).

I haven't tested macOS 27.3 yet, so I'm not really sure what impact it'll have on CommandPost v3 and Jumper... time will tell!

Michael Schmidt has posted a new video on YouTube: [Final Cut Pro 13 to Logic Pro 13 for Sound-mixing... does it work again?](https://www.youtube.com/watch?v=znoHCBy-dkU).

Also **Charles Teton** writes:

> For anyone who is interest, these videos, by Cullen Kelly, are the clearest explanation of ACES: https://www.youtube.com/@CullenKelly/search?query=aces
>
> This is probably the best one for me, the whole series 'ACES explained' is great, this one comes from the angle of DOP/Photographer. Resolve is looking a lot less daunting IMO. https://www.youtube.com/watch?v=rgq-e4bINcE

I'm still working on getting CommandPost v3 approved on the Mac App Store - stay tuned!

[!button text="Discuss this news item" variant="info"](news/20261201/#discuss-this-page)

---

!!!tip Sponsored
_Tight. Terse. Terrific. Bim. Bam. Boom._ – Cut/daily reader<br />
Post Production insight delivered to your inbox.<br />
Sign up for **free** at [Cut/daily.com](https://www.cut-daily.com)
!!!

---

## November

### [30th November 2026](/news/20261130)

Happy Monday! 👋

Oh dear - it's nearly December! Ahhhh! That went far too quickly.

Not much news to report, however **CommandPost v3** is improving at a rapid pace!

Here's a sneak peak:

![](/static/commandpost-v3-20161130-1.png)

![](/static/commandpost-v3-20161130-2.png)

![](/static/commandpost-v3-20161130-3.png)

![](/static/commandpost-v3-20161130-4.png)

![](/static/commandpost-v3-20161130-5.png)

![](/static/commandpost-v3-20161130-6.png)

![](/static/commandpost-v3-20161130-7.png)

![](/static/commandpost-v3-20161130-8.png)

![](/static/commandpost-v3-20161130-9.png)

![](/static/commandpost-v3-20161130-10.png)

![](/static/commandpost-v3-20161130-11.png)

![](/static/commandpost-v3-20161130-12.png)

![](/static/commandpost-v3-20161130-13.png)

![](/static/commandpost-v3-20161130-14.png)

![](/static/commandpost-v3-20161130-15.png)

![](/static/commandpost-v3-20161130-16.png)

![](/static/commandpost-v3-20161130-17.png)

Exciting times!

In other news...

![](/static/doza-assist-studio.jpg)

**Chris Cardoza** has launched **Doza Assist Studio**, which adds Share to [Doza Assist](/ecosystem/tools/#doza-assist).

Instead of sending a transcript link to your client or producer and then hunting down every timecode they mention, you send one Studio link. They highlight the moments they want in the transcript, in any browser, and each pick lands in your Doza Assist project as a select with their name on it, ready to go to Final Cut Pro. Collaborators don't need an app or an account, and your video never uploads.

It's handy for interviews, panels and events where a producer or client wants to read everything. You can watch the [three minute tutorial](https://vimeo.com/1250832938/136f85a7a4), and learn more on the [Doza Assist website](https://doza.ai/studio/?ref=fcpcafe). Studio is **30% off** for the first year until 1st December with the code `BLACKFRIDAY`.

Chris also makes **Doza Cuts**, which automatically cuts multicam podcasts and interviews to whoever is talking, and it's now on our [Tools](/ecosystem/tools/#doza-cuts) page. It's also **30% off** with the same code.

That's it for today! Chat later!

[!button text="Discuss this news item" variant="info"](news/20261130/#discuss-this-page)

---

!!!tip Sponsored
Native Blackmagic RAW support in Final Cut Pro.<br />
[Download BRAW Toolbox](https://brawtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

### [28th November 2026](/news/20261128)

Happy Saturday! 👋

I have a really mixed relationship with Large Language Models (LLMs) like ChatGPT and Claude. Half of me loves them, half of me hates them.

I do think that LLMs will eventually destroy the world.

When LLMs first hit the scene, and people started using them for coding - honestly, it made me super depressed.

What I loved about CommandPost was building things that people told me were impossible, for example, I added to Final Cut Pro:

- A scrolling timeline, a decade before Apple added it
- The original FCPX Hacks "injected" commands into the Command Editor
- Copy on one Mac and paste on another with Pasteboard Sharing
- Thousands of little workflow improvements that Apple never got around to

...and of course BRAW Toolbox, brings Blackmagic RAW to Final Cut Pro before Apple and Blackmagic, and more recently, bringing Blackmagic RAW Immersive to Vision Pro. 🥳

I love the creative and technical problem solving - I love the process, I love playing around with physical hardware and making it do stuff that it's not supposed to.

I love buttons and wires.

But with LLMs - you basically outsource those tasks to the LLM to solve.

LLMs didn't take away the tasks I didn't enjoy doing - they took away the tasks I actually enjoyed doing.

LLMs, at least in the early days were crap at user interface design and Apple Frameworks - so the one thing I needed help with, they weren't much help with - but could do all the stuff that I enjoyed doing faster and better.

I felt the same way a lot of filmmakers feel about Generative AI.

So whilst I used LLMs like Codex and Claude - I kinda hated them.

I started collaborating with amazing people like [Iain Anderson](https://iain-anderson.com) on [ScriptStar](https://scriptstar.fcp.cafe) and [Keyframe Toolbox](https://keyframetoolbox.fcp.cafe).

This kinda of relationship works way better - because Iain is a design and products brain - he's also a great communicator, so he can "chat" with LLMs and come up with really clever user interfaces and logical designs.

He know what he wants to build - he just doesn't have the engineering or programming skill to do it by hand.

I HATE just "chatting" to an LLM. I'm more a "guy hiding in a server closet" kinda guy - than someone that likes small talk - so for me, LLMs just didn't work for my brain.

But for people like Iain - they perfectly complement his skills. And then, once Iain's done a pass, I can come in and offer technical ideas and advice, and more importantly, be a sounding board and a bull-shit filter for when the LLM is wrong or "lying".

For example, the reason Iain never build Keyframe Toolbox himself before we started collaborating is because he wasn't sure it was technically possible within Final Cut Pro's very strict plugin architecture - whereas I was confident we could make it work.

Since then, there's been a HEAP of other "vibe coded" apps that tackle similar problems - because once a human solves the issue, LLMs can easily solve things.

But whilst LLMs have kinda depressed me and annoyed me, I also saw people like [Knut Hake](https://www.knuthake.de) do some absolutely INSANE things with his [applications](https://www.knuthake.de/apps) - it's totally inspiring what he's built.

And so over the last few weeks I've been trying to learn all the techniques, processes and workflows that innovators like Knut have been pioneering - and get my head around the latest frontier models, agents, and orchestration software. It's been super interesting.

CommandPost v3 is being heavily developed using LLMs - but there's a human behind it, and it's being driven by 10 years of manual coding.

It's also really easy for LLMs to work on CommandPost v3 because CommandPost v2 is so heavily documented - by humans.

Certainly, very interesting times!

In other news...

**Arthur Moore** has **50% off** all his plugins!

You can learn more on [Arthur's website](https://arthurmoorefx.sellfy.store).

Wada Digital Lab has posted two handy Final Cut Pro 13 walkthroughs. The first goes from [Ken Burns and speed ramps to cutting on the beat](https://en.wadadigitallab.com/blog/final-cut-pro-zoom-slow). The second shows how to [pixelate a moving face and keep colour on just one part of a shot](https://en.wadadigitallab.com/blog/final-cut-pro-mosaic).

A neat little tip - if your viewer is set to add a Magnetic Mask when you drop an effect, hold **Command** as you drag to get the Tracker instead.

In Black Friday news, [ProxyForge](https://proxyforge.app/) is **US$9.99**, down from **US$14.99**, through 1st December on the Mac App Store. It makes batches of proxies locally and has a Final Cut Pro naming mode to make relinking easier. It requires macOS 26 or later. No code needed. You can find the [sale details on the Floor 1.2 website](https://floor1point2.com/black-friday).

A quick heads-up if you use the third-party FCPXML tool **fcp-mcp-server**: its developer recommends updating to [v0.36.1](https://github.com/DareDev256/fcp-mcp-server/releases/tag/v0.36.1), a security release.

And for a weekend watch - after [Ian Failes’s book appeared here last week](/news/20261118), Ian has a new video on [how Tippett Studio brought RoboCop’s ED-209 to life with stop-motion](https://beforesandafters.com/2026/11/27/i-mean-how-freakin-cool-was-ed-209/). Worth a look if you love seeing how a practical effect comes together!

Thanks team! Have a great weekend!

[!button text="Discuss this news item" variant="info"](news/20261128/#discuss-this-page)

---

!!!tip Sponsored
Gyroscope Stabilisation in Final Cut Pro.<br />
[Download Gyroflow Toolbox](https://gyroflowtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

### [27th November 2026](/news/20261127)

Happy Friday! 👋

**Dylan Bates (aka The Final Cut Bro)** just 100K subscribers on YouTube! 🥳

HUGE congratulations Dylan - that's MASSIVE! Who knew there were 100K hardcore Final Cut Pro users! 🤯

![](/static/fcp-bro-and-chris.jpg)

Reminder that he's also having a MASSIVE Black Friday sale on his [website](https://fcbplugins.com/collection/all).

**CommandPost v3** development continues at a rapid pace - I'm so excited about it!

Whilst Final Cut Pro remains the priority I've also added:

- DaVinci Resolve Panel & thousands of actions using the official APIs
- Adobe Premiere Panel & thousands of actions using the official APIs
- Avid Media Composer Panel  & thousands of actions using the official APIs

I'm currently working on adding **Lego Cybermaster** actions, because... well, it's cool.

Here's a sneak peak:

![](/static/commandpost-v3-20161127-1.png)

![](/static/commandpost-v3-20161127-2.png)

![](/static/commandpost-v3-20161127-3.png)

![](/static/commandpost-v3-20161127-4.png)

![](/static/commandpost-v3-20161127-5.png)

![](/static/commandpost-v3-20161127-6.png)

![](/static/commandpost-v3-20161127-7.png)

![](/static/commandpost-v3-20161127-8.png)

I recently posted on social media:

> CommandPost v3 is currently on TestFlight and coming to the Mac App Store soon (well, as soon as Apple eventually reviews it)! 🥳
>
> There's also a Vision Pro, iPhone, iPad, and Apple Watch app!
>
> The iPhone/iPad/Watch app is already live on the App Store.
>
> CommandPost v3 is a one-time payment of AUD$79.99 in Australia and USD$79.99 elsewhere in the world.
>
> This single payment gives you access to the Mac, iPhone, iPad, Apple Watch and Vision Pro versions of CommandPost v3.
>
> It has 81 control surfaces it supports - all directly and natively - no additional software required.
>
> This is a complete re-write from scratch in Swift & SwiftUI, using the last decade of experiences I had building CommandPost v2. This isn't another "vibe-coded" app - CommandPost v2 has been used by industry professionals for decades, well before LLMs changed the world. Unlike CommandPost v2 however, it will be closed source - for the simple reason that very few ever contributed to CommandPost v2.
>
> CommandPost v2 has been used for projects at Netflix, Pixar and the BBC. People at companies such as Apple, Avid and Adobe use it daily. All of the 2024-2026 Apple Worldwide Developer Conference (WWDC) videos were graded using Tangent panels in Final Cut Pro controlled by CommandPost v2. 🤯
>
> Originally CommandPost was entirely focussed on Final Cut Pro, but we've now added a DaVinci Resolve Panel, Avid Media Composer Panel and Adobe Premiere Panel. These new panels are still very much a work-in-progress, but we're getting there.
>
> It can do some insane things already. Watch Folders, Triggers, LLM support, deep MCP support - and soon Lego Cybermaster actions, because, you know... it's fun.
>
> If you're interested in learning more and trying out join the FCP Cafe Discord. Thanks team!
>
> [https://commandpost.fcp.cafe](https://commandpost.fcp.cafe)

Exciting times!

In other news Sebastian writes:

> **FidelityFuze 3.0 Released: Real-Time Upscaling That Tells Detail From Noise**
>
> Hi there, Sebastian here.
>
> **FidelityFuze 3.0** is out now.
>
> If you're new here, [FidelityFuze](https://fidelityfuze.com) is my plugin for upscaling footage directly in the Final Cut Pro timeline on Apple Silicon.
>
> At its core is a complete rebuild of Temporal Upscaling. Temporal is hard. Borrowing detail from neighboring frames sounds simple, until the camera moves or the shot cuts. Lean on the wrong frame, and you get ghosting. Lean on none, and you lose the very detail the neighbors were holding.
>
> ![Yellowstone coyote comparison](/static/01-yellowstone-coyote.png)
>
> Earlier versions asked whether a neighboring frame looked similar enough to trust. The trouble is that no single answer fits every camera. Set the bar loose, and grain slips through as detail. Set it strict, and real texture gets thrown away. So 3.0 asks a different question: **is this difference more than your footage's own noise would explain?** FidelityFuze no longer guesses where the line between detail and noise sits. It measures it, in your footage, and the new **Noise Profile** lets you keep that measurement for the whole clip.
>
> **The Noise Profile: Every Camera Has Its Own Signature**
>
> Every camera, sensor setting, and grade leaves its own pattern of noise, and it is not even the same across one frame: shadows carry more than highlights, and color noise behaves differently from brightness noise. **Temporal Upscaling now measures that signature** and judges every difference against it. Clean footage gets more room to reveal its fine detail. Noisy footage gets a more careful hand, so grain is less likely to be mistaken for something worth bringing forward.
>
> Without a profile, FidelityFuze works this out automatically. With one, the whole clip is judged against the same picture of your footage's noise, so the result stays consistent from the first frame to the last. Building a **Noise Profile** takes one click: turn on Temporal Upscaling, park the playhead on a representative frame, and click **Build** in the new Noise Profile section of the inspector. The profile stays with your project, and a status tag shows when it is in effect.
>
> Two new controls let you adjust the result to taste. **Noise Baseline** moves the measured line between detail and noise, from 50% to 200%. Raise it to allow more temporal smoothing, or lower it to keep more of the original frame. **Edge Emphasis** controls how strongly outlines stand out. Push it for a crisper image, or ease it back for a softer, more natural feel.
>
> ![Night street comparison](/static/02-noise-night-street.png)
>
> If you have a grainy night shot you were never quite happy with, this is the release to try it on. Build a profile, move the sliders, and see where it starts to feel right.
>
> **Footage Rarely Makes It Easy**
>
> Slow pans across fine textures. A little camera shake. A light switching on halfway through the shot. Motion alignment is now FidelityFuze's own, built to follow those small movements precisely. It is measured on the denoised image, so grain no longer nudges each frame a little differently, and neighboring frames line up steadily, one after another. Exposure shifts and flicker are handled more carefully, too, so a change in one frame is less likely to spill into its neighbors.
>
> ![Yellowstone bison face comparison](/static/03-yellowstone-bison-face.png)
>
> And when in doubt, it lets go. A cut, a flash, or an abrupt change in the grade closes the door to the neighboring frames. Losing a little temporal help is better than blending two shots. In those moments, and during very fast motion, the current frame is still denoised on its own. It is not magic, and I would rather you see that on your own footage than read a promise here.
>
> **Lighter on Your Mac**
>
> Reaching further across time used to cost a lot of memory. Not anymore. Each neighboring frame is now taken in and let go before the next one arrives, so the Temporal Window can reach ±5 frames while **memory use no longer grows with it**. For a 4K-to-8K render with Supersampling and a ±4-frame window, peak memory drops from around **32 GB to around 15 GB**, and Final Cut Pro can render several frames at once again.
>
> ![Yellowstone raven comparison](/static/04-yellowstone-raven.png)
>
> There is one less setting to think about, too. FidelityFuze now reads Rec. 709 or Rec. 2020 directly from your project, so the manual Color Space setting is gone.
>
> **What Is FidelityFuze?**
>
> FidelityFuze is a native Final Cut Pro plugin that upscales your footage in real time, right in the timeline, from 1080p to 4K or 4K to 8K. No proxies, no exports, no round-tripping. Detail Recovery, Noise Reduction, and Temporal Upscaling are there for the shots that ask for more, and all of it is about keeping the character of your image.
>
> ![FidelityFuze logo](/static/fidelityfuze-logo-lockup.png)
>
> It does not rely on generative AI. It adds clarity only where the footage can genuinely support it, and it runs exclusively on Apple Silicon, accelerated with Metal, so you see the result in the viewer while you edit.
>
> **Before You Update**
>
> If you're in the middle of a 2.7 project, I recommend **finishing it before updating**. Temporal Quality Mode, Temporal Window, and Noise Reduction Strategy return to their defaults in 3.0. Noise Reduction strength has also been recalibrated, so check any clips where you've used it.
>
> Major updates do not install themselves, so download 3.0 from the website. If you already own FidelityFuze, **3.0 and all 3.x updates are included at no additional cost**.
>
> **Requirements**
>
> - A Mac with Apple Silicon (M1 or newer); Intel Macs are not supported
> - macOS 13 Ventura or later
> - Final Cut Pro 11.0 or later (11.1 or newer recommended)
> - Recommended: M1 Pro, M1 Max, or newer
>
> Temporal processing and 8K projects ask for more. The [system requirements](https://fidelityfuze.com/user-guide#system-requirements) list the details.
>
> **Black Friday Offer**
>
> **Lifetime License:** no subscriptions.
>
> Use this code for **40% off**, valid until Monday, November 30th, 23:59 UTC:
>
> ```
> BLACKFRIDAY2026
> ```
>
> **Get FidelityFuze 3.0**
>
> If you want to judge FidelityFuze before trying it, the website has been rebuilt around real renders. No original was made worse and no render made better, so the imperfections FidelityFuze leaves are in there too. There is a full-resolution frame you can zoom into pixel by pixel and switch against the original.
>
> FidelityFuze 3.0 is available now, with a free trial if you would like to see it on your own footage first.
>
> → [https://fidelityfuze.com](https://fidelityfuze.com)
>
> Thank you to everyone who sent footage, questions, and honest feedback over the past year. A lot of this release started as one of your messages. If anything comes up, whether it is a question, a hiccup, or something you notice in your workflow, feel free to contact me at [contact@fidelityfuze.com](mailto:contact@fidelityfuze.com). I will have an open ear.
>
> Sebastian

Thanks team! Chat again soon!

[!button text="Discuss this news item" variant="info"](news/20261127/#discuss-this-page)

---

!!!tip Sponsored
**Keyframe Toolbox brings full keyframe animation graphs to Final Cut Pro.**\
Way beyond simple easing, Keyframe Toolbox offers advanced animation control with support for oscillations, bounces, user presets, linking animation to audio, 360° reframing and now speed ramping. More updates coming soon — [grab it from the Mac App Store now](https://apps.apple.com/app/keyframe-toolbox/id6759331578)!
!!!

---

### [25th November 2026](/news/20261125)

Happy Wednesday! 👋

**Jumper** is currently **30% off**! 🥳

If you haven't played with Jumper yet, it's totally worth downloading the free trial and taking it for a spin!

You can learn more on the [Jumper website](https://getjumper.io/).

The amazing **Jonny Elwyn** has all the latest Black Friday deals on his [website](https://jonnyelwyn.co.uk/film-and-video-editing/the-best-black-friday-post-production-deals-2026/).

**CommandPost v3.1.0** is now available to purchase for iOS on the App Store! 🤯

It's is a one-time payment of **AUD$79.99** in Australia and **USD$79.99** elsewhere in the world. Sorry - there's no Black Friday sales or anything like that.

This single payment gives you access to the **Mac**, **iPhone**, **iPad**, **Apple Watch** and **Vision** Pro versions of CommandPost v3.

Alternatively, you can download the open-source [CommandPost v2](https://commandpost.fcp.cafe/commandpost-v2/introduction/) - although I will no longer be updating or maintaining this.

To be honest, there's been many times when I've never thought the CommandPost icon would make it to the App Store - but here we are. Amazing.

Unfortunately however, the Mac App is still "waiting for review" and the Vision Pro App is "ready for review".

I've already been rejected once for the Vision Pro app, because App Review request a demo video, which I've since sent.

Fingers and toes crossed we can get both those apps approved over the next couple of days.

There's also been LOTS of improvements since we first submitted these builds to TestFlight, so we'll try and do fairly regular updates once we're approved and live.

Until then, I'm busy testing all the control surfaces and building out new features and functionality.

Here's a look at my crazy testing lab - most of these devices are connected:

![](/static/latenite-lab-buttons.jpg)

![](/static/latenite-lab-screens.jpg)

![](/static/latenite-lab-devices.png)

Thanks to EVERYONE who's [given feedback](https://github.com/CommandPost/CommandPost/issues) on CommandPost v3 - it's a MASSIVE undertaking.

Now in nerdy news...

We have a new Developers Case Study on FCP Cafe! 🥳

Check out [Building Creator Companion & GPS to FCP Converter](/developer-case-studies/creator-companion/). Thanks Dirk!

Beginning with **FxFactory v9.0.8**, it is now possible to build and distribute native plug-ins that use custom FxCore plug-ins created through the FxCore SDK! 🤯

You can learn more on the [FxFactory developer website](https://fxfactory.com/developer/distribute-fxcore-plugins-in-fxpacks/).

Also, a reminder that FxFactory is having a Black Friday sale - get **30% off** with the offer code `BLACKFRIDAY`.

You can learn more on the [FxFactory website](https://fxfactory.com).

And this is SUPER interesting...

**Robbie Tilton** (Designer/Founder/Reinventing the computer) writes:

> I made a video editor that lets you cut by hand or with AI agents. It's called **Editroom**.
>
> It's 100% free and open source. I built it for myself since I found iMovie unusable, Resolve too complicated, and Premiere too heavy.
>
> the app includes:
> • Color grading + LUTs, with HDR and Log support
> • Speed ramps, transitions and fades
> • Auto captions, timed word by word
> • Search footage by what's said or what's in the shot
> • AI editing: on-device, or with Claude and ChatGPT
> • Built-in MCP server
>
> Editroom is 23 MB. Premiere is 6.95 GB, Resolve 6.34 GB, and iMovie 4.29 GB

You can learn more on [Robbie's website](http://robbietilton.com/editroom).

**Wes Plate** at Automatic Duck writes:

> **Clip Exploder v1.2.2** is now on available on the Mac App Store and on FxFactory.
>
> Clip Exploder answers the question "How can I export each timeline clip as a separate movie, with added handles and clip effects intact?" by creating a separate FCP project for each timeline clip, with the original effects intact (only effects that round-trip via FCPXML) and user-defined handles added.

You can learn more on the [Automatic Duck website](https://automaticduck.com/#clip-exploder).

A few days ago I posted a whole bunch of Feedback Assistant topics.

I was then asked by a few people what my priorities would be... so... here you go:

```
**GENERAL:**
FB12100432: There's no "area" for Final Cut Pro, FxPlug4 or Workflow Extensions on Feedback Assistant

**APPLE IMMERSIVE FEATURE REQUESTS:**
FB25511001: [Final Cut Pro] A/V Output should support full timeline resolution
FB25511023: [Final Cut Pro] A/V Output should support metadata tracks
FB22574049: Icon missing for Media Extensions
FB22227341: [FxPlug 4] Add ability for an EFFECT to behave like a GENERATOR/TITLE

**FINAL CUT PRO BUGS:**
FB7383600: [Final Cut Pro] Missing an accessibility method for applying an individual effect/transition
FB6151118: Cannot detect when Final Cut Pro is playing or paused using the Accessibility API
FB6159440: No Accessibility Object for Audio Fade Handles in Final Cut Pro
FB6151137: Accessibility Object for "Show/Hide" buttons in Final Cut Pro Inspector disappear when mouse is not hovering
FB6151156: Changing a slider value in Final Cut Pro via the Accessibility API doesn't update correctly
FB6158831: Color Mask Controls in Final Cut Pro has no Accessibility Objects in the Viewer
FB12359441: [Final Cut Pro 10.6.6] Generator with Effect doesn't update correctly during playback
FB12359669: [Final Cut Pro 10.6.6] Changing Color Adjustments Sliders via Accessibility API do not update correctly
FB12051540: [Final Cut Pro 10.6.5] No Accessibility Object for Audio Group in Audio Effects Browser
FB9006078: [Final Cut Pro 10.4.10] Accessibility Issue with detecting selected clips when Video Animation visible
FB9963855: [Final Cut Pro 10.6.1] Pan Mode Dropdown has wrong AXValue
FB13434162: [Final Cut Pro 10.7] FCPXML doesn't support all Title Parameters
FB21876245: [Final Cut Pro 12] Regression - Effects Inspector painfully slow when scrolling #507
FB25636418: [Final Cut Pro] Final Cut Pro doesn't treat Blackmagic HyperDeck / Cloud Store recordings as growing files
FB25636450: Quick Look in Finder spins forever on a QuickTime reference movie whose media is on an SMB volume
FB21914652: [Final Cut Pro 12] One pixel boundary at the frame edges on Viewer and in Export #511
FB21914564: [Final Cut Por 12] Downscaling within FCPX leaves edge bleed from clips below top one
FB21885502: [Final Cut Pro 12] Viewer freezes when rapidly hovering thumbnails generated by FxPlug #510
FB13547810: [Final Cut Pro 10.7.1.] When all Libraries are closed the Viewer doesn't go black/transparent
FB13525033: [Final Cut Pro 10.7.1] Renders being lost/missing after restart
FB13525010: [FCXPML / Final Cut Pro 10.7.1] Missing smooth position keyframes in FCPXML
FB13486195: [Final Cut Pro 10.7.1] Incorrectly shows "Missing Plugin" Red Error Message when Media if Offline
FB13477599: [Motion 5.7] Creating a new Motion Category is painfully slow
FB12209024: [Final Cut Pro 10.6.6] FCPXML v1.11 doesn't support Soundtracks

**FINAL CUT PRO FEATURE REQUESTS:**
FB12100407: [Final Cut Pro 10.6.5] Improve AV Output
FB12377845: [Final Cut Pro (for iPad) v1.0.1] Add ability to set custom start timecode for timeline
FB21937500: [Final Cut Pro 12] Batch sync audio and video clips using timecode/audio waveform all at once
FB21807628: [Final Cut Pro 12.0.0] Add Focus Mode to Beat Detection Grid

**FXPLUG/WORKFLOW EXTENSIONS REQUESTS:**
FB12043900: [FxPlug4] Add methods to access source clip timecode & frame number
FB12179692: [Final Cut Pro 10.6.5] Add ability to trigger commands in Final Cut Pro via Workflow Extension
FB13524991: [FxPlug 4 / Final Cut Pro] Add API for setting the font
FB13500590: [FxPlug4 / Final Cut Pro 10.7.1] Can't collapse or uncollapse Parameter SubGroup's programatically
FB13500385: [FxPlug / Final Cut Pro 10.7.1] Bad documentation for FxOnScreenControl keyDownAtPositionX
FB13500374: [FxPlug / Final Cut Pro 10.7.1] Can't change ParameterSubGroup Name in parameterChanged
FB13477747: [Motion 5.7/Final Cut Pro 10.7] FxPlug Parameter with an parameterID of 300 incorrectly shows a slider
```

Fingers and toes crossed Apple can tick some of these off the list.

That's it for today - hopefully I'll have some more CommandPost news tomorrow! Thanks team!

[!button text="Discuss this news item" variant="info"](news/20261125/#discuss-this-page)

---

!!!tip Sponsored
**ScriptStar brings text transcripts to the Final Cut Pro browser.**\
Transcribe in FCP or using one of our free models, then embed your transcripts as named favorites so you can find the right line straight away. You can also export client-friendly timecoded transcripts — [grab it from the Mac App Store now.](https://apps.apple.com/app/scriptstar/id6759045715)!
!!!

---

### [22nd November 2026](/news/20261122)

Happy Sunday! 👋

A couple of updates for you...

**Transfer Toolbox v2.1.0** is out now! 🥳

**🔨 Improvements:**
- Added support for Final Cut Pro v13 (for Mac), Final Cut Pro Creator Studio v13 (for Mac) and Final Cut Pro Creator Studio v4.0 (for iPad).

You can learn more on the [Transfer Toolbox website](https://transfertoolbox.fcp.cafe).

**Capacitor v1.3.0 (Build 8)** is out now too!

**🔨 Improvements:**
- Added support for Final Cut Pro v13.0, Final Cut Pro Creator Studio v13.0 and FCPXML v1.15.
- Added support for Final Cut Pro 7 XML.

You can learn more on the [Capacitor website](https://capacitor.fcp.cafe).

**Keyframe Toolbox v2.1.0 (Build 61)** has been sent out to our awesome TestFlight testers, so once we get the tick of approval from them, we'll release.

**CommandPost v3.0.0 (Build 8169)** is also currently on TestFlight.

We've already received SO MUCH amazing feedback - THANKS TEAM!

I hope to submit a new build with LOTS of improvements today or tomorrow.

Here's a sneak peak of some of the new features:

![](/static/commandpost-v3-21.png)

![](/static/commandpost-v3-22.png)

![](/static/commandpost-v3-23.png)

![](/static/commandpost-v3-24.png)

Yes... there'll be an iPhone, iPad and even an Vision Pro app. 🤯

![](/static/commandpost-iphone-vision-pro.png)

In other news from the community...

**Marker Data v2.2.0** has been released.

> Support for FCPXML 1.15 and have been tested and verified with Final Cut Pro 13.

You can learn more on the [Marker Data website](https://markerdata.theacharya.co).

**Swift DAW File Tools v0.9.4** is also out now with Final Cut Pro v13 support.

You can learn more on [GitHub](https://github.com/orchetect/swift-daw-file-tools).

That's is for today. Enjoy the rest of your weekend!

[!button text="Discuss this news item" variant="info"](news/20261122/#discuss-this-page)

---

!!!tip Sponsored
_Advanced Keyframes + Text-based Editing + BRAW + Gyro Stabilisation + Email Comments + iCloud Sharing + MORE!_\
Get all of the **LateNite** Tools on the [Mac App Store](/latenite/#pro-editor-bundles) today!
!!!

---

### [21st November 2026](/news/20261121)

Happy Saturday! 👋

I recently was going through Apple's Feedback Assistant (previously Radar) to look at all my unresolved issues... there's a lot, haha.

```
FB25636450: Quick Look in Finder spins forever on a QuickTime reference movie whose media is on an SMB volume
FB25636418: [Final Cut Pro] Final Cut Pro doesn't treat Blackmagic HyperDeck / Cloud Store recordings as growing files
FB25628258: [FxPlug] Views from effects get cut off when an FxPlug plugin is using a full-width parameter + Hidden parameters break first inspector layout height after launch
FB25511023: [Final Cut Pro] A/V Output should support metadata tracks
FB25511001: [Final Cut Pro] A/V Output should support full timeline resolution
FB22574049: Icon missing for Media Extensions
FB22227341: [FxPlug 4] Add ability for an EFFECT to behave like a GENERATOR/TITLE
FB22046427: [Final Cut Pro v12] Unexpected FCPXML Output
FB22029579: [Final Cut Pro v12] Crashes Exporting FCPXML #521
FB21982683: [Motion v6.0] Launching Motion is painfully slow #519
FB21950978: [Final Cut Pro 12] Library is damaged
FB21937500: [Final Cut Pro 12] Batch sync audio and video clips using timecode/audio waveform all at once
FB21914652: [Final Cut Pro 12] One pixel boundary at the frame edges on Viewer and in Export #511
FB21914564: [Final Cut Por 12] Downscaling within FCPX leaves edge bleed from clips below top one
FB21885502: [Final Cut Pro 12] Viewer freezes when rapidly hovering thumbnails generated by FxPlug #510
FB21878003: [Final Cut Pro 12] Crash in -[PEAppController validateUserInterfaceItem:] on quit #509
FB21876245: [Final Cut Pro 12] Regression - Effects Inspector painfully slow when scrolling #507
FB21807751: [Final Cut Pro 11.2] Unexpected behavior for blade cuts and markers
FB21807628: [Final Cut Pro 12.0.0] Add Focus Mode to Beat Detection Grid
FB18138320: [Final Cut Pro 11.1.1] Fails to Copy All Project Media to a New Location After a Previously Cancelled or Failed Copy Operation
FB15896946: [Final Cut Pro 11] Custom Overlays no longer working
FB15658613: [Final Cut Pro 10.8.1] Add ability to reorder auditions
FB15619066: [Final Cut Pro 10.8.1] Background Tasks - Sharing - Percentage Error with Multiple Export: Resets after each completes + lack of "completed" exports
FB15619054: [Final Cut Pro 10.8.1] Background Tasks - Sharing View - Pending exports should be re-arrangeable by drag-and-drop
FB15619039: [Final Cut Pro 10.8.1] Pending Exports disappear if/when Final Cut Pro crashes or Force Quit required
FB15619026: [Final Cut Pro 10.8.1] Export and Real Time Performance Issues with Clips of Alpha=0, not optimized out of render pipeline
FB15619021: [Final Cut Pro 10.8.1] Maximum Performance Mode? Using more than 2 cores... What about others? Does Metal Matter?
FB15619012: [Final Cut Pro 10.8.1] Batch Export all (or select) Picks in an Audition
FB15619009: [Final Cut Pro 10.8.1] New Export Settings Option for H.264 10 bit (Re-label existing H.264 appending "8-bit")
FB14069164: [Final Cut Pro 10.8] Freezing when making adjustments in the Viewer using Transform Tool
FB14069085: [Final Cut Pro 10.8] No audio when going frame-by-frame via arrow keys
FB13773396: [Final Cut Pro 10.7.1] Can't extend compound clip length in timeline
FB13569363: [Final Cut Pro 10.7.1] Change Audio Role of Sync Clip
FB13569343: [Final Cut Pro 10.7.1] Crash when copying Project to a different Library
FB13563506: [Final Cut Pro 10.7.1] Crashes when importing BRAW Toolbox FCPXML on macOS Sonoma 14.3
FB13550229: [Final Cut Pro 10.7.1] Internal Stabilisation issues and resulting crashes
FB13547810: [Final Cut Pro 10.7.1.] When all Libraries are closed the Viewer doesn't go black/transparent
FB13545557: [Final Cut Pro 10.7.1.] Crashed when exporting to ProRes
FB13525033: [Final Cut Pro 10.7.1] Renders being lost/missing after restart
FB13525010: [FCXPML / Final Cut Pro 10.7.1] Missing smooth position keyframes in FCPXML
FB13524991: [FxPlug 4 / Final Cut Pro] Add API for setting the font
FB13515704: [Final Cut Pro 10.7.1] Repeated crashing during export
FB13515702: [Final Cut Pro 10.7.1] File Storage Issue when Transferring Projects between Libraries
FB13502566: [FxPlug 4 / Final Cut Pro 10.7.1] Crash when trying to set a Font Menu string in FxPlug
FB13500590: [FxPlug4 / Final Cut Pro 10.7.1] Can't collapse or uncollapse Parameter SubGroup's programatically
FB13500385: [FxPlug / Final Cut Pro 10.7.1] Bad documentation for FxOnScreenControl keyDownAtPositionX
FB13500374: [FxPlug / Final Cut Pro 10.7.1] Can't change ParameterSubGroup Name in parameterChanged
FB13486195: [Final Cut Pro 10.7.1] Incorrectly shows "Missing Plugin" Red Error Message when Media if Offline
FB13477747: [Motion 5.7/Final Cut Pro 10.7] FxPlug Parameter with an parameterID of 300 incorrectly shows a slider
FB13477599: [Motion 5.7] Creating a new Motion Category is painfully slow
FB13472516: [Final Cut Pro 10.7] Crash when exporting a FCPXML via Menu and drag from Browser
FB13464670: [Final Cut Pro 10.7] Hanging when updating Libraries from older versions
FB13459536: [Final Cut Pro 10.7] Dragging files in the Browser window to a Keyword Collection incorrectly switches projects
FB13456780: [Final Cut Pro 10.7] Crash when creating a Snapshot
FB13454447: [Final Cut Pro 10.7] Cannot Detect Blackmagic Video Monitoring Card for AV Output
FB13453542: [Final Cut Pro 10.7] Plug-Ins from various developers stop working and crashing in FCP
FB13453528: [Final Cut Pro 10.7] Crash when using Color Wheels
FB13453507: [Final Cut Pro 10.7] Crash when exporting a FCPXML due to TextStyleExport
FB13441881: [Final Cut Pro 10.7] Imports wrong asset when importing from Photos stored on an external drive
FB13436367: [Final Cut Pro 10.7] Scrolling Timeline Misbehaves at certain Zoom Levels
FB13435050: [Final Cut Pro 10.7] "Send to Compressor" does not use third-party Audio Units
FB13435003: [Final Cut Pro 10.7] Inspector Button Tooltips no longer show
FB13434993: [Final Cut Pro 10.7] Random Red Lines in Timeline Render Bar
FB13434977: [Final Cut Pro 10.7] Font Variation Popup Menu is not functional in Text Inspector
FB13434162: [Final Cut Pro 10.7] FCPXML doesn't support all Title Parameters
FB12877339: [Final Cut Pro 10.6.8] Crashed after creating transition
FB12877328: [Final Cut Pro 10.6.8] Crash when right-clicking on library
FB12812982: [Final Cut Pro 10.6.7] Retiming in secondary timeline borks the primary timeline
FB12812962: [Final Cut Pro 10.6.7] Crash on launch
FB12698894: [Final Cut Pro 10.6.7] Some 4K H264 10bit 422 Footage is blurry when paused on M1 Ultra Mac Studios
FB12684321: [Final Cut Pro 10.6.7] Imported iMovie picture in picture border and drop shadow does not rotate with picture
FB12683841: [Final Cut Pro 10.6.7] Viewer Goes Black Requiring Restart of Final Cut Pro
FB12683338: [Final Cut Pro 10.6.7] Ignores Opacity of 0% in Motion Template
FB12434013: [Final Cut Pro 10.6.6] Avid MXF Audio File Fails to Import
FB12384661: [Final Cut Pro (for iPad) v1.0.1] Add support for Custom Fonts
FB12377845: [Final Cut Pro (for iPad) v1.0.1] Add ability to set custom start timecode for timeline
FB12359669: [Final Cut Pro 10.6.6] Changing Color Adjustments Sliders via Accessibility API do not update correctly
FB12359441: [Final Cut Pro 10.6.6] Generator with Effect doesn't update correctly during playback
FB12209024: [Final Cut Pro 10.6.6] FCPXML v1.11 doesn't support Soundtracks
FB12208094: [Final Cut Pro 10.6.6] Audio Presets don't migrate correctly from earlier versions of Final Cut Pro
FB12179692: [Final Cut Pro 10.6.5] Add ability to trigger commands in Final Cut Pro via Workflow Extension
FB12100432: There's no "area" for Final Cut Pro, FxPlug4 or Workflow Extensions on Feedback Assistant
FB12100407: [Final Cut Pro 10.6.5] Improve AV Output
FB12051540: [Final Cut Pro 10.6.5] No Accessibility Object for Audio Group in Audio Effects Browser
FB12043900: [FxPlug4] Add methods to access source clip timecode & frame number
FB12015616: [Final Cut Pro 10.6.5] User Interface Glitch When Renaming Folders
FB11982829: [Final Cut Pro 10.6.5] Red Lines Above Syncronised Clip from BRAW Toolbox
FB9963855: [Final Cut Pro 10.6.1] Pan Mode Dropdown has wrong AXValue
FB9954787: Finder's "Go to folder" AXSheet Lacks Accessibility Action to "Go"
FB9006078: [Final Cut Pro 10.4.10] Accessibility Issue with detecting selected clips when Video Animation visible
FB7383600: [Final Cut Pro] Missing an accessibility method for applying an individual effect/transition
FB6159440: No Accessibility Object for Audio Fade Handles in Final Cut Pro
FB6158831: Color Mask Controls in Final Cut Pro has no Accessibility Objects in the Viewer
FB6151156: Changing a slider value in Final Cut Pro via the Accessibility API doesn't update correctly
FB6151137: Accessibility Object for "Show/Hide" buttons in Final Cut Pro Inspector disappear when mouse is not hovering
FB6151118: Cannot detect when Final Cut Pro is playing or paused using the Accessibility API
```

However... on a happier note, there's more fixed, than there is outstanding! 🥳

Make sure you post your Final Cut Pro bugs on FCP Cafe's [Bug Tracker](/bugtracker/)! It really does help!

![](/static/jumper-nov-26.png)

**Jumper v2026.11.20** is out now with Final Cut Pro v13 Creator Studio support!

**🥳 New Features:**
- Face Collections use a new storage format, so renaming, merging, moving and deleting people and adding clips are much faster in large collections. Collections from earlier versions stay searchable. Jumper asks to upgrade one the first time you change it, or use "Upgrade collection" in the People tab's collection menu. Earlier Jumper versions can't use new or upgraded collections, so update every computer that shares an Analysis folder.
- New UI for reading Summary Analysis which uses a timeline you can scrub.
- Summary Analysis can now be started via Watch Folders. Thanks for reporting steve62179!

**🔨 Improvements:**
- Many UI improvements across the whole app, plus a unified look and feel of UI components across standalone apps and NLE plugins.
- Visual analysis of long, high-resolution videos is much faster, since each file is decoded once instead of once per batch. Thanks for reporting Awakening!

**🐞 Bug Fixes:**
- Final Cut Pro: Add to timeline no longer inserts one-frame clips on French and other keyboard layouts when Paste Timecode has no shortcut. If the playhead doesn't move, Jumper stops and tells you. Thanks for reporting ro1960!
- Final Cut Pro: clicking a speech result no longer shows "Failed to start playback". The clip opens at that point in the Viewer, and Space plays and pauses.
- Final Cut Pro: fixed finding Libraries and Events in Final Cut Pro 13 (Creator Studio edition).
- Final Cut Pro: Events and Libraries with accented letters in their names are now found.
- Premiere Pro: Copy buttons now work in Script, search results and the AI Agents settings.
- Dragging results onto the timeline no longer leaves placeholder files piling up. In Premiere Pro, unused placeholders are cleared from the "Jumper drag placeholders" bin when the panel starts.
- Tags: a visual search result that's already tagged now shows as tagged, and ticking it again no longer adds a duplicate.
- Search results you removed no longer come back when you show more.
- Typing @ in a search field opens the people picker again on keyboards that type @ with Option or AltGr, such as Swedish and other Nordic layouts.
- Summary Analysis now find visual analysis made with older visual models.
- Plus many other small improvements and bug fixes!

You can download and learn more on the [Jumper Website](https://getjumper.io/?ref=fcpcafe).

In other news from the community...

First up, my amazing co-worker, the fabulous **Kevin Luk** has released his first Mac App Store app for the Final Cut Pro community, called **Simple Script Sync**.

![Simple Script Sync subtitle synchronization screenshot](/static/simple-script-sync-app-01.png)

![Simple Script Sync matching controls screenshot](/static/simple-script-sync-app-02.png)

![Simple Script Sync subtitle timing screenshot](/static/simple-script-sync-app-03.png)

> Turn an existing script and WAV recording into timed SRT subtitles. Keep every script line intact with local processing on your Mac.
>
> **Simple Script Sync: Script-Based Subtitles for macOS**
>
> Simple Script Sync turns your existing script and a recording into accurately timed SRT subtitles. Instead of generating subtitle text from automatic speech recognition, the app uses your script as the source of truth and determines when each line was spoken.
>
> **SCRIPT-BASED SUBTITLE SYNCHRONIZATION**
>
> Keep your original wording intact. Each caption corresponds to one complete line of your script, with no splitting, merging, or replacing words with transcription errors.
> Import a plain text script with one caption per line, or use an existing SRT file to retime subtitles for a different take. You can also import a transcript created with another tool and synchronize its timing without running speech recognition.
> The recording does not need to be a perfect read. Retakes, pauses, stumbles, and variations in delivery are expected.
> Simple Script Sync matches the spoken audio to the script and shows you where lines could not be matched.
>
> **MORE CONTROL OVER MATCHING**
>
> Review the engine output and matching scores to understand why a line did or did not match. Adjust the matching effort and settings to suit the recording, then check captions against the audio and fine-tune their timing before exporting.
> For more targeted matching and better results, split your recordings and scripts into smaller sections where practical.
> Use batch mode to process multiple takes in one go, with each recording matched to its corresponding script. Simple Script Sync matches recordings with their corresponding script files by filename, processes each take, and writes the resulting captions alongside the recording. Long recordings are processed in chunks.
>
> **A WORKFLOW FOR FINAL CUT PRO**
>
> Use Simple Script Sync to prepare script-based subtitles for your editing workflow. Together with our Caption to Keywords app (coming soon!), it can also support a script-based approach to searchable media organization in Final Cut Pro, as an alternative to workflows such as Avid Media Composer's ScriptSync.
>
> **LOCAL PROCESSING AND PRIVACY**
>
> Your audio stays on your Mac. Simple Script Sync does not upload your recordings to external servers.
> The app supports several speech recognition options, including Whisper Model, Whisperkit on Apple silicon, and Apple's on-device speech recognition. If you choose a Whisper model or Whisperkit, an internet connection is needed to download the required model. You can also import an existing SRT transcript and skip speech recognition entirely.
>
> **DESIGNED FOR SCRIPTED PRODUCTIONS**
>
> Simple Script Sync is built for video editors working with prepared scripts and recorded dialogue. It is especially useful when the wording is already known and subtitle accuracy matters, from scripted videos and presentations to productions with multiple takes.
> Synchronize your script, review the timing, and export an SRT subtitle file ready for your next editing step.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/simple-script-sync/id6820304943).

**Watch Import v1.5.0** is out now with the following improvement:

> - Re-order the watches assigned to a library.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/watch-import/id6805610470).

![](/static/fxfactory-black-friday.png)

All products at **FxFactory**, including [Metaburner](https://metaburner.fcp.cafe) and Automatic Duck products, are **30% off** for Black Friday. Sale ends November 30.

You can learn more on the [FxFactory website](https://fxfactory.com).

**Dylan Bates (The Final Cut Bro)** is having a sale...

> MY BIGGEST SALE OF
> THE YEAR STARTS NOW!
> EVERYTHING in my store is
> 35% off with code BF35
>
> BUT! That's not all!
> BUNDLES = BIG SAVINGS!
> This year I'm offering several
> bundle packs with an even
> BIGGER DISCOUNT - 40% OFF!

You can learn more on [Dylan's website](https://fcbplugins.com).

**Sebastian** writes:

> **FidelityFuze v3.0** is available today. I've been working on it since February, and it grew into the biggest release I've made so far.
>
> At its core is a complete rebuild of Temporal Upscaling. Temporal is hard: lean on the wrong neighboring frame, and you get ghosting. Lean on none, and you lose the detail it was holding. So 3.0 asks a new question: is this difference more than your footage's own noise would explain? FidelityFuze no longer guesses where the line between detail and noise sits. It measures it, in your footage.
>
> Use code `BLACKFRIDAY2026` for **40% off**! Valid until Monday, November 30th. If you know someone who might benefit, feel free to pass it on.

You can learn more on the [FidelityFuze website](https://www.fidelityfuze.com).

**Vigneswaran Rajkumar** writes:

> Hey everyone! **Production Data v1.0.4** and **Shot Data v1.0.1** are now live on the Mac App Store.
>
> Both apps now support FCPXML v1.15 and have been tested and verified with Final Cut Pro 13.

You can learn more on [The Acharya website](https://tech.theacharya.co).

**Robbie Patton** writes:

> I made a previs app that’s super simple to use called Scene Planner. It allows you to build a set quickly, and move lights and cameras around and then save the stills so you can send them to your team. It even supports camera and character movement and lets you export those as video clips. It’s available on iOS, iPad and Mac.
>
> If you try it and have feedback please let me know, I’d love to improve it quickly.

You can learn more on the [Scene Planner website](https://sceneplanner.app).

**Erik Lindgren** writes:

> **Cutler**
>
> Until **Cyber Monday (30 November)**, the Cutler founder licence is **€25 instead of €59** (one-time, no subscription), limited to the first 100 licences.
>
> No code is needed: the founder price is applied at checkout.
>
> After that, you can get **€10 off** the €59 licence until **31 December** with the discount code: `FCPCAFE`.
>
> You can learn more on the [Cutler website](https://cutler.miracontents.com/?ref=fcpcafe).

Have a great weekend! 👋

[!button text="Discuss this news item" variant="info"](news/20261121/#discuss-this-page)

---

!!!tip Sponsored
The **Final Cut Bro's Pro Zooms 5** completely changes the way you zoom in Final Cut Pro... _forever!_
[Download a free trial today!](https://fcbplugins.com?af=af6b2441744bfbb)
!!!

---

### [20th November 2026](/news/20261120)

Happy Friday! 🥳

**ScriptStar v1.6.3 (Build 37)** is out now with support for Final Cut Pro v13.

You can learn more on the [ScriptStar website](https://scriptstar.fcp.cafe).

There's a new Final Cut Grill out on [YouTube](https://www.youtube.com/watch?v=4fFslPL4aFA), titled: **FCP 13, Finally here - Dylan, Rafael and Brad**:

[![](/static/fcp-grill-fcp13.jpg)](https://www.youtube.com/watch?v=4fFslPL4aFA)

**Doza Assist v1.2.5** is out now with support for the new `fcptool`.

This is the first product I know of that's added support for this new interesting tool (aside from the upcoming CommandPost v3).

You can learn more on the [Doza Assist website](https://doza.ai/changelog/1.2.5/).

One thing I forgot to mention yesterday...

**Pro Video Formats v3.2** was also released.

> The Pro Video Formats package includes the iPhone ProRes RAW plug-in, allowing supporting applications to provide more controls for ProRes RAW video shot on iPhone.
>
> It also provides support for the following codecs used in professional video workflows:
>
> - Apple ProRes RAW and ProRes RAW HQ³
> - Apple Intermediate Codec
> - Avid DNxHD® / Avid DNxHR® decoder
> - AVC-Intra 50 / 100 / 200 / 4:4:4 / LT
> - AVC-LongG
> - XAVC
> - XF-AVC
> - XF-HEVC
> - DVCPRO HD
> - HDV
> - XDCAM EX / HD / HD422
> - MPEG IMX
> - Uncompressed 4:2:2

It contains the following files:

![](/static/pro-video-formats-update.png)

This update should appear in System Settings if you have one of the ProApps installed.

Apple's released a new support article titled: [About the intelligence features in Apple Creator Studio](https://support.apple.com/en-au/127888)

Long story short - you only get certain amount of "credits" for Generate Image in Final Cut Pro, and if you go over the limit - you need to pay more.

Matthew O'Brien's post a new video on YouTube titled: **Is 13 The Best Final Cut Pro Update, Like, Ever???**

[![](/static/matt-fcp13.jpg)](https://www.youtube.com/watch?v=jArMlogETFk)

**Gerardo** writes:

> Hey everyone 👋
>
> I'm Gerardo, a video editor. I have been working a lot with SpliceKit, fixing some things for me and other friend. I've been building something for my own Final Cut workflow and I'd love some honest feedback from fellow FCP editors.
>
> It's called Glow Captions, a Mac app for animated captions that exports straight into Final Cut:
>
> • Real layered glow on the keywords (not a basic outer glow)
> • Speed curves on every word, plus stacked and zigzag layouts
> • A sound for every word, from my own sound designs
> • Transcribes on your Mac, nothing gets uploaded
> • Export → it lands in your timeline, synced, with the SFX on their own track
>
> FCP 13's new subtitles are cool for clean captions, but for reels and ads I wanted something more premium, so I built it.
>
> It's in closed beta. I'm picking 20–30 editors: free license if you use it on 2 real projects and tell me what breaks 🙏

You can learn more on the [Glow Captions website](https://glowcaptions.com/).

We're getting closer and closer to releasing **CommandPost v3** - it's looking so great!

![](/static/commandpost-v3-20.png)

We currently have a small group of people testing physical control surfaces via TestFlight whilst we wait for Apple's feedback for the Mac App Store.

You can see a HEAP of buttons connected in the LateNite Lab:

![](/static/commandpost-buttons1.jpg)

![](/static/commandpost-buttons2.jpg)

![](/static/commandpost-buttons-01.png)

![](/static/commandpost-buttons-02.png)

That's it for today. Chat later! 👋

[!button text="Discuss this news item" variant="info"](news/20261120/#discuss-this-page)

---

!!!tip Sponsored
_Tight. Terse. Terrific. Bim. Bam. Boom._ – Cut/daily reader<br />
Post Production insight delivered to your inbox.<br />
Sign up for **free** at [Cut/daily.com](https://www.cut-daily.com)
!!!

---

### [19th November 2026](/news/20261119)

Happy Thursday! I'm back in beautiful Melbourne. Home at last! 🥳

Yesterday I was up in Sydney for the [ARIA Music Awards](https://www.aria.com.au) - doing fast turnaround edits in Final Cut Pro (although the rest of the team was in Blackmagic DaVinci Resolve). 🎸

![](/static/aria-awards-2026.png)

Everything worked perfectly - however, one REALLY annoying thing about Final Cut Pro that's a big deal is that Final Cut Pro doesn't support Blackmagic **growing files** that DaVinci Resolve can use.

This SUCKS. Whilst Final Cut Pro can support SOME growing files - the fact it can't support growing files from Blackmagic HyperDeck's is a MAJOR workflow pain.

As usual, Apple has it's own method for growing files - see: [Sending media to Final Cut Pro as it’s recorded](https://developer.apple.com/documentation/professional-video-applications/sending-media-to-final-cut-pro-as-it-s-recorded?language=objc).

Sadly, Blackmagic doesn't use this method - so no growing files in Final Cut Pro. 😭

I've started creating an app to workaround this - but I really shouldn't have to - HOPEFULLY this is something Apple can easily fix. Otherwise, maybe I'll just push the fix to [SpliceKit](https://splicekit.fcp.cafe).

I've filed feedback to Apple via Feedback Assistant ID: **FB25636418**

Here's what it says:

> **SUMMARY**
>
> Final Cut Pro can edit a QuickTime movie while it is still recording only if the recorder writes movie fragments ("Sending media to Final Cut Pro as it's recorded"). Blackmagic HyperDeck recorders writing to a Blackmagic Cloud Store keep the file editable in a different way, so Final Cut Pro imports their in-progress recordings as ordinary fixed-length clips. DaVinci Resolve edits the same files while they record. Please recognise this kind of file as a growing file.
>
> **HOW THE RECORDER WRITES THE FILE**
>
> Observed on ProRes 422 1080p50 recordings (2-channel 24-bit PCM, timecode track):
> - Layout: ftyp (24 bytes), one mdat with a 64-bit size, then a complete moov as the last box. Ordinary sample tables (stts, stsc, stsz, co64). No mvex and no moof.
> - Every 5 seconds of recording, the new media is written over the previous moov, a new complete moov is appended, and the mdat size in the header is patched. Between updates the file is a complete, self-contained movie containing everything recorded so far. Existing samples never move.
> - While recording, the file has the extended attribute com.blackmagicdesign.metadata:recording = {"r":1, "uuid":"..."} and an empty .mcc sidecar next to it. Both are removed when recording stops.
>
> **STEPS TO REPRODUCE**
>
> With Blackmagic hardware:
> 1. Record ProRes QuickTime on a HyperDeck to a Blackmagic Cloud Store and mount the share on the Mac.
> 2. While it records, import the clip into Final Cut Pro with "Leave files in place".
>
> Without hardware, using the attached files:
> 1. Run: python3 bmd_growing_sim.py seed_prores422_1080p50.mov ~/Movies/GrowingTest/TEST_0001.mov --seconds 300
>    It writes a test pattern in real time with the layout, 5-second update, extended attribute and sidecar described above.
> 2. While it runs, import TEST_0001.mov into Final Cut Pro with "Leave files in place".
>
> **EXPECTED RESULTS**
>
> The clip is treated as a growing file: it gets longer as recording continues, the same as a fragmented QuickTime movie or a growing MXF file.
>
> **ACTUAL RESULTS**
>
> AVAsset.containsFragments is NO for these files. From what I can see in Final Cut Pro 12.3, QuickTime media is only marked as growing when that property is YES (FFAVFMediaReader::initMetadata in Flexo).
>
> **NOTES**
>
> 1. Opening the file during an update can fail. AVURLAsset returned AVFoundationErrorDomain -11829 "Cannot Open" (underlying OSStatus -12848) on 2 of 6 opens of a live recording over SMB. The simulator has the same window on every update (its --torn option sets the length), and opening the file inside it gives the same error. A refresh would need to retry instead of treating the clip as damaged.
> 2. The media itself works as a growing file. The attached growbridge.py writes a second, small QuickTime file that holds only an index: a moov with mvex, then a moof every 10 seconds, with data references that point into the Blackmagic file. For that file AVFoundation reports containsFragments = YES, the duration increases every 10 seconds while recording, and the sample data read through it is byte-identical to the source. I checked this on live and finished HyperDeck recordings.
>
> **REQUEST**
>
> Treat a QuickTime movie as growing when either:
> (a) the recorder has marked it, using the Blackmagic extended attribute above or a marker Apple documents for recorders that don't write fragments (the QuickTime equivalent of the MXF "duration unknown" rule), or
> (b) its modification date changes after import and re-reading it gives the same tracks with a longer duration.
> Then refresh it on the same schedule as a fragmented growing file.
>
> **CONFIGURATION**
>
> Final Cut Pro 12.3, macOS 26.5 (25F71), MacBook Pro (M1 Max, MacBookPro18,2).
> Recorder: Blackmagic HyperDeck recording to a Blackmagic Cloud Store Max 24TB, mounted over SMB.

Fingers and toes crossed Apple can fix! 🤞

I also have a Feedback Assistant submission **FB25636450** for: **Quick Look in Finder spins forever on a QuickTime reference movie whose media is on an SMB volume**.

So work adventures aside... yesterday was... interesting. 😬

**Final Cut Pro v13** was SUPPOSED to ship, and Apple Marketing gave all the influencers and media people permission to post, but alas, Apple had some MAJOR outages, and App Store Connect was totally busted.

![](/static/app-store-connect-busted.png)

Apple said:

> “Many of our systems are back up and running after an internal update caused some outages this morning,” an Apple spokesperson had told NBC News early in the afternoon. “We’re working to get the remaining systems online as soon as possible.”

Whilst most services were restored pretty quickly... **App Store Connect** took a long while to finally get fixed.

![](/static/apple-outage-green.png)

It's pretty scary and crazy that it can take over a day to fix an outage like this.

Putting on my conspiracy theory hat, today was also the first time I've ever seen this:

![](/static/app-review-robot.png)

Apple adds AI review to App Store Connect... then... boom. 💥

It's pretty disappointing that Apple hasn't said anything or sent out an apology letter to developers.

We're giving them 15-30% of all our income when we sell stuff on the Mac App Store, and we get NO explanation or help with a MAJOR update that spans multiple days. That's pretty poor form.

But, the good news is... the outage is fixed, and **Final Cut Pro v13** is out now on the Mac App Store! 🥳

There's already [some bug reports](https://www.youtube.com/shorts/IuIH_0Yui0o) in Final Cut Pro v13 - so tread with care.

Our [Upgrade Guide](/update-guide/) has been updated.

The handsome, talented and clever Iain Anderson has posted a detailed blog post over on ProVideo Coalition: [Final Cut Pro 13 — a deep dive](https://www.provideocoalition.com/final-cut-pro-13-a-deep-dive/).

**Always make a backup of the Final Cut Pro application and your libraries before updating!**

Ok... let's go... 🚀

The official release notes say:

**New features in Final Cut Pro in Apple Creator Studio:**

- **Built-in Motion VFX:**
 - Transform your video projects with the full power of MotionVFX, with access to a large collection of effects, titles, transitions, and more.
 - Elevate your edits with powerful visual effects, featuring advanced AI rotoscoping, intelligent 3D camera and surface tracking, and dynamic 2D animation tools.
 - Browse, preview, and apply MotionVFX assets right from a dedicated tab, or pop the panel out into a standalone floating window for a flexible multi-display workspace.

- **Integrated Media Library and Advanced Image Tools:**
 - Tap into the Content Hub, a library of Apple-curated stock videos, photos, and backgrounds to finish your edits or spark new projects.
 - Generate high-quality images from a text description right in your project, apply quick edits, and adjust the style.
 - Open an image from your timeline in Pixelmator Pro to use advanced editing tools, then see your changes in Final Cut Pro.

- **New features for Final Cut Pro (one-time purchase) and Final Cut Pro in Apple Creator Studio:**
 - **Workflow Enhancements:**
  - Keep timeline clips in place by disconnecting them from the primary storyline, combining precise control with the full power of the Magnetic Timeline.
  - Animate your footage with more precise keyframe easing options to fine-tune speed, position, scale, and more.
  - Add realistic, optical-flow-based Natural Motion Blur to any video clip using an intuitive shutter angle slider with full support for retimed footage.
  - Generate captions and search transcripts in 23 new supported languages.*
  - Closed captions now default to the SRT format when adding them manually or using Generate Captions.
  - Use intuitive two-finger trackpad gestures to zoom and navigate the viewer.
  - Updates FCPXML to version 1.15.

**Bug Fixes:**
- Fixes an issue where creating a new event left the search field active, preventing keyboard shortcuts from working.
- Fixes an issue that prevented on-screen controls from appearing when editing titles in the viewer.
- Fixes an issue where ease settings for the Ken Burns effect were not saved.
- Fixes an issue where Match Color applied incorrect adjustments in Wide Gamut HDR libraries when clips contained prior color corrections.
- Fixes an issue where searching transcripts in the browser failed if words did not include accents or special characters.
- Fixes an issue that caused an unnecessary warning alert to appear when importing an FCPXML with retimed clips.
- Improves playback performance and memory efficiency when working with RED RAW media.
- Fixes an issue where third-party A/V output devices failed to reconnect after waking a Mac from sleep.
- Improves touch responsiveness and timeline gesture navigation when using Final Cut Pro on an iPad with Sidecar.
- Includes stability and performance improvements.

**Motion v7.0** includes new features, enhancements, and fixes:

- **New features for Motion in Apple Creator Studio:**
 - **Built-in MotionVFX:**
  - 3D object tracking
  - Lens flares
  - Animated graphics from static images
  - Stylized visual effects
- **Advanced Image Tools:**
  - Generate high-quality images from a text description right in your project, apply quick edits, and adjust the style.
  - Open an image from your project in Pixelmator Pro to use advanced editing tools, then see your changes in Motion.

- **New features for Motion (one-time purchase) and Motion in Apple Creator Studio:**
 - **Creative and Animation Enhancements:**
  - Animate your graphics with more precise keyframe easing options in the Canvas and Keyframe Editor to fine-tune speed, position, scale, and more.
  - Add dynamic visual distortion to your graphics and video using the new Displacement filter, featuring customizable refraction, chromatic aberration, and preset styles.

- **Bug Fixes:**
 - Fixes an issue that prevented using the Space bar to pan in the Keyframe Editor.
 - Fixes an issue where adjusting curve handles in the Keyframe Editor could cause the view to jump when Auto-Scale was disabled.
 - Fixes an issue where choosing Ease Both on a keyframe caused its curve setting to display incorrectly in the Keyframe Editor.
 - Fixes an issue where adding keyframes across multiple selected layers could cause Motion to stop responding.
 - Fixes an issue where moving an animated object before its first keyframe could unexpectedly change the shape of an animation path.
 - Fixes an issue where onscreen controls failed to display motion paths created by Behaviors.
 - Improves performance and responsiveness when scrubbing clips with a Magnetic Mask applied.
 - Fixes an issue where replicators did not display at full HDR brightness when using Automatic color processing.
 - Fixes an issue that could cause Motion to quit when adding the Unstabilize tracking behavior to a clip.
 - Fixes an issue that could cause Motion to quit when opening a project that contains missing text styles.
 - Improves touch responsiveness and drawing accuracy when using Motion on an iPad with Sidecar.
 - Includes stability and performance improvements.

**Compressor v6.0** includes the following enhancements and fixes:

- Apply Cinematic mode effects to video recorded with iPhone 18 Pro or iPhone Duo. (Requires macOS 27 or later.)
- Use the Update Droplets button in Advanced settings to convert existing droplets to watch folders.
- Fixes an issue preventing batches from starting for Add to TV Home Videos job action.
- Fixes an issue where the Run Automator Workflow job action failed.
- Fixes a crash that occurs when caption text dictated using Siri is used in a batch.
- Fixes an issue where the Privacy & Analytics window does not appear when selected from the Compressor menu.
- Fixes an issue where video preview is not shown when file is selected using VoiceOver.
- Fixes an issue where VoiceOver plays on a loop in the Active tab while a job is processing.
- Transcoded files save to the Movies folder by default; the Source and Automatic built-in locations are no longer available.
- Removes Save as Droplet option.
- Includes stability and performance improvements.

**Final Cut Pro for iPad v4.0** includes the following features and enhancements:

- Tap into the Content Hub, a library of Apple-curated stock videos, photos, and backgrounds to finish your edits or spark new projects.
- Generate high-quality images from a text description right in your project, apply quick edits, and adjust the style.
- Open an image from your timeline in Pixelmator Pro to use advanced editing tools, then see your changes in Final Cut Pro.
- Keep timeline clips in place by disconnecting them from the primary storyline.
- Animate your footage with more precise keyframe easing options to fine-tune speed, position, scale, and more.
- Generate captions and search transcripts in 23 new supported languages. (Requires iPadOS 27 or later.)

**Improvements and bug fixes:**
- Reveal the source of any timeline clip in the browser.
- Fixes an issue that prevented the inspector from updating when the active video angle of a multicam clip was changed.
- Addresses an issue that caused crop values to not be applied after the onscreen keypad was closed.
- Resolves an issue that prevented audio fade values from updating after an undo.
- Improves reliability when entering audio fade values in languages that use a comma as the decimal separator.
- Fixes an issue that caused opening the browser to take focus away from a timeline selection.
- Addresses an issue that prevented media analysis from resuming after a browser clip was selected while analysis was paused.
- Resolves an issue that caused Cinematic mode focus points to not appear after leaving and then returning to Final Cut Pro.
- Fixes an issue that caused the Edit button in the Keywords panel to disappear after all keywords were deleted.
- Addresses an issue in the angle editor that allowed the viewer to be dragged offscreen.
- Improves reliability when tapping a Live Multicam angle’s camera settings.
- Resolves a Live Multicam issue that interrupted the video preview from a connected device after its color space was changed.
- Improves VoiceOver support for moving onscreen keyboards and settings panels.
- Improves VoiceOver support for navigating a browser clip’s Media Info settings in the inspector.
- Fixes an issue that caused VoiceOver navigation to stop at the viewer options when the inspector was open.
- Addresses an issue that caused the playback controls to scale inconsistently when enabling the Larger Text accessibility setting.
- Resolves an issue that prevented Background Tasks from being dismissed with Voice Control.
- Adds caption support to the Introducing Allie Sherlock demo project preview.
- Includes other stability and performance improvements.

**New keyboard shortcuts:**
- Disconnect Connected Clips: Option-Grave Accent (\`)
- Go to Range Start: Shift-I
- Go to Range End: Shift-O
- Select Clip Above: Command-Up Arrow
- Select Clip Below: Command-Down Arrow
- Show/Hide Keyword Editor: Command-K
- Show/Hide Video Animation Editor: Control-V
- Show/Hide Angles: Shift-Command-7
- Show/Hide Video Scopes: Command-7
- Clip Mode: A
- Range Mode: R
- Edge Mode: T
- Reveal Source in Browser: Shift-F
- Apply Dialogue Role: Control-Option-D
- Apply Effects Role: Control-Option-E
- Apply Music Role: Control-Option-M
- Apply Titles Role: Control-Option-T
- Apply Video Role: Control-Option-V
- Exit Full-Screen Playback: Escape
- Copy Keyframes: Option-Shift-C
- Cut Keyframes: Option-Shift-X
- Paste Keyframes: Option-Shift-V

**Final Cut Camera v3.0** includes the following improvements and bug fixes:

- Improves the appearance of the false color overlay when monitoring HDR footage.
- Fixes an issue that caused the timecode to always switch to External Source after quitting and reopening the app.
- Addresses an issue that caused the monitoring panel to open incorrectly after a two-finger tap was used to hide and show the interface.
- Resolves an issue that caused monitoring tools to turn off after the media browser was opened and closed.
- Fixes an issue that prevented settings from switching to manual when locking AE/AF in a priority mode.
- Addresses an issue that caused the ISO slider to not appear when switching from the front camera to the rear camera with manual exposure enabled.
- Resolves an issue that prevented the zoom level from returning to 1x after turning off digital zoom while zoomed in.
- Includes stability and performance improvements.

For the developers amongst us...

There's a new [Creator Studio Document Format](https://github.com/apple/creator-studio-doc-format).

The **FxPlug v4.3.6** SDK includes the following:

- Improved stability and reliability.
- FxPlug SDK requires macOS 14.6 or later.
- `FxRemoteWindowAPI_v4` allows plug-ins to request a remote window by specifying its minimum and maximum size, style mask, appearance, and background color.
- FxGenerator plug-ins should not use parameter IDs 300, 301, or 302. These are reserved for the generator's Width, Height, and Pixel Aspect Ratio parameters. The host currently allows them and logs a warning, but a future version will reject them.
- Fixed an issue where setting the interpolation type of one keyframe with `FxKeyframeAPI` changed all keyframes on the parameter.
- Fixed an issue where custom parameter data set more than once at the same time created an extra keyframe.
- Fixed an issue where exported FCPXML files for effects with custom parameter data could grow excessively large.
- Fixed an issue where custom UI parameters could corrupt the Inspector layout on launch in Final Cut Pro.
- Fixed an issue where Inspector controls were clipped for effects stacked with an effect using full-width custom parameter UI.
- Fixed an issue where FxAnalysisAPI plug-ins could use another app's analyzer extension when multiple versions of Final Cut Pro or Motion are installed.
- Fixed an issue where Final Cut Pro could consume excessive memory while running FxAnalysisAPI plug-ins.
- Fixed memory leaks during dynamic plug-in registration.
- The `FxAnalysisAPI` start methods now return YES when the host accepts an analysis request, which may be before analysis actually begins. While a pass is running, the host can queue one more request, including one made from `-cleanupAnalysis:`. Wait for `-setupAnalysisForTimeRange:frameDuration:error:` before you expect frames. Don't call a start method a second time to check whether analysis is already running.
- Added the `-setRemoteWindowFrame:` and `-remoteWindowWithContentRect:minimumSize:maximumSize:windowCentered:windowStyleMask:appearance:backgroundColor:reply:` methods to `FxRemoteWindowAPI_v4`.
- Updated the XPC connection version to 12.

**Workflow Extensions SDK v1.0.3** remains the latest - no updates there sadly.

**FCPXML v1.15** is out now with some additions:

```
<!ENTITY % ao_attrs "
	lane CDATA #IMPLIED
	offset %time; #IMPLIED
	flags CDATA #IMPLIED
">

<!ATTLIST keyframe interp (linear | ease | easeIn | easeOut | hold | bezier | passthrough) "linear"> <!-- interpolation type for point. -->

<!ATTLIST pan-rect interp (linear | ease | easeIn | easeOut ) "ease">

<!-- An 'adjust-natural-motion-blur' defines the intrinsic Natural Motion Blur effect. It is supported only on primitive 'video' elements. -->
<!ELEMENT adjust-natural-motion-blur (param*)>
<!ATTLIST adjust-natural-motion-blur enabled (0 | 1) "1">
<!-- amount is #IMPLIED (0-100); when absent the application assumes the effect's default. -->
<!ATTLIST adjust-natural-motion-blur amount CDATA #IMPLIED>

<!-- The primitive video intrinsic params are a superset of intrinsic-params-video, adding adjustments supported only on 'video' elements. -->
<!ENTITY % intrinsic-params-primitive-video "(%intrinsic-params-video;, adjust-natural-motion-blur?)">


<!ELEMENT video (param*, note?, %timing-params;, %intrinsic-params-primitive-video;, (%anchor_item;)*, (%marker_item;)*, (%video_filter_item;)*, reserved?)>

<!ATTLIST gap flags CDATA #IMPLIED>

<!ENTITY % mask_item "(mask-shape | mask-isolation | mask-semantic)">

<!-- The 'mask-semantic' element describes a semantic mask used for a mask filter. -->
<!ELEMENT mask-semantic (param*)>
<!ATTLIST mask-semantic name CDATA #IMPLIED>
<!ATTLIST mask-semantic enabled (0 | 1) "1">
<!ATTLIST mask-semantic blendMode (add | subtract | multiply) "add">
<!ATTLIST mask-semantic type CDATA #IMPLIED>

<!ATTLIST conform-rate frameSampling (floor | nearest-neighbor | frame-blending | optical-flow-classic | optical-flow | optical-flow-frc | vsa-motion-blur) "floor">

<!ATTLIST timeMap frameSampling (floor | nearest-neighbor | frame-blending | optical-flow-classic | optical-flow | optical-flow-frc | vsa-motion-blur) "floor">
```

This is AWESOME, and ticks off a bunch of stuff we requested for [Metaburner](https://metaburner.fcp.cafe). THANK YOU APPLE!

But the big/interesting news is under the hood with a new addition of `fcptool` CLI:

![](/static/fcptool.png)

This isn't MCP, and it really isn't for end users - it's for developers and companies like Hedge to improve [PostLab](https://hedge.co/products/postlab).

It'll be super interesting to see what happens with this!

FWIW - **CommandPost v3** will have full support of the CLI.

Ok... we'll get REALLY nerdy in a sec, but first...

The amazing **Jenn Jager** has posted some great videos on YouTube:

[![](/static/jenn-jager-fcp13.jpg)](https://www.youtube.com/watch?v=OjHScukQhk0)

[![](/static/jenn-jager-motion.jpg)](https://www.youtube.com/watch?v=WrdvrmVqhIU)

**Rafael Ludwig** has posted a video titled: **Apple Actually Did It... MotionVFX in Final Cut Pro**:

[![](/static/rafael-ludwig-fcp13.jpg)](https://www.youtube.com/watch?v=cwN4BJ5YF1o)

Ok, with the fun videos out of the way... let's get REALLY nerdy...

YES - I used various internal tools and LLMs to put this together...

A few things to know before we dive in:

- This compares what's inside the **Final Cut Pro 12.4** (build 454072) and **Final Cut Pro 13.0** (build 460023) app bundles. Both are the one-time purchase version (`com.apple.FinalCut`), so the Apple Creator Studio version isn't covered here.
- Almost all of it comes from reading the two app bundles, not from running the apps.
- Anything marked **Inferred** is an educated guess based on class names, strings or disassembly. It's not something Apple has documented.
- Not a developer? Read the summary below, then skim the *In short* line at the top of most sections.

Here's the big nerdy under-the-hood changes:

1. **There's a new command-line tool.** `fcptool` lives inside the app at `Contents/MacOS/fcptool`. It's a sandboxed Swift tool that loads Flexo (the core Final Cut Pro framework) directly, with 12 commands in four groups (`library`, `event`, `xml` and `metadata-view`), each with a `--json` option. Two more groups, `timeline` (5 commands) and `access` (4 commands), are compiled in but not registered. The code is in there, but you can't run them.
2. **FCPXML 1.15 is here, and it's now the export default.** It adds two elements, a `flags` attribute on every anchored item, three keyframe interpolation values and one frame sampling value. The 1.13 and 1.14 DTDs are byte-identical to the ones in 12.4.
3. **Five new commands.** Four are added to `NSProCommands.plist` (572 to 576) and one to `NSProCommandsAdditional.plist` (0 to 1). None is removed or renamed. Every language's default command set grows from 398 to 402 entries.
4. **The main menu gains six items and loses none.** No existing item changes its title, shortcut, action or tag in `MainMenu.nib`.
5. **Seven new frameworks** (54 to 61 top-level entries): `AppEditIn`, `ArgumentParser`, `ArgumentParserToolInfo`, `MVFXAuth`, `MVFXContentKit`, `MVFXDecrypt` and `ProAppUI`. None is removed. Of the 146 binaries (Mach-O files) both releases share, 106 were rebuilt and 40 are the same code.
6. **A lot of new code.** Objective-C classes go from 8,794 to 9,009 (226 added, 11 removed) and protocols from 1,980 to 2,027. In the binaries both releases share, 1,338 selectors (methods) are added and 422 removed. Flexo accounts for 732 and 205 of those.
7. **New subsystems:** MotionVFX content delivered through a Workflow Extension, Edit in Pixelmator Pro, image generation, the Content Hub, unconnected clips (called “static clips” internally), keyframe easing, Natural Motion Blur, transcription languages and regions, and touch input handling.
8. **AppleScript and Shortcuts haven't moved.** The AppleScript dictionary is unchanged (`ProEditor.sdef` has the same SHA-256) and remains read-only. No Shortcuts or App Intents metadata exists in either release. One URL scheme is new: `com.apple.apps.finalCutPro-edit-in`.
9. **Accessibility is almost unchanged in the interface files:** one description changed and two help tags were added across 632 nibs. In code, though, TimelineKit now adds a space after the delimiter in timeline item descriptions, so “AV-Clip:Smoke Clip A” in 12.4 becomes “AV-Clip: Smoke Clip A” in 13.0. Worth knowing if you automate Final Cut Pro through Accessibility.

Before we go deeper, here's a quick cheat sheet for the names that come up over and over:

- **Flexo** is the core Final Cut Pro framework: libraries, the editing model and most of the interface. Its classes start with `FF`.
- **TimelineKit** draws and handles the timeline (`TLK`).
- **Ozone** is the Motion engine that lives inside Final Cut Pro (`OZ`).
- **LunaKit** is the Pro Apps interface toolkit: windows, panels, commands and the Command Editor (`LK`).
- **ProCore** is shared Pro Apps plumbing (`PC`).
- **Interchange** handles FCPXML import and export (`IX`).
- **DeepSkyLite** is the database layer that libraries are saved with (`DS`).
- **ProEditor** is the internal project name for the Final Cut Pro app itself (`PE`).
- A **nib** is a compiled interface file (a window, menu or panel layout), a **selector** is the name of an Objective-C method, a **Mach-O** file is a Mac executable or framework binary, and a **DTD** is the rulebook that defines what a valid FCPXML file can contain.

**Architectures and size:**

*In short: still a universal app (Intel and Apple silicon), and only about 58 MB bigger. About 36 MB of that is a MotionVFX promo video.*

- 12.4 has 146 binaries (Mach-O files) and 13.0 has 154. In both, all but five are universal (`x86_64` and `arm64`). The same five codec binaries are still Intel-only (`x86_64`): `AppleAVCIntraEncoder`, `AppleAVCLGCodecEmbedded`, `AppleHEVCProCodec`, `mc_dec_avc` and `mc_dec_hevc` (checked with `lipo -archs`).
- The file count rises from 38,253 to 38,662, and symbolic links from 319 to 340.
- Added together, the file sizes rise from 7,709,281,215 to 7,767,411,303 bytes. That's an increase of 58,130,088 bytes (about 58 MB), or 0.75%. Disk usage is not comparable, because the installed 13.0 copy is stored compressed by the App Store.
- Comparing every file by its SHA-256 digest: 1,470 files added, 1,040 removed, 1,262 changed and 36,270 identical.
- The growth is mostly in `Contents/Resources` (61,353,830 to 100,854,768 bytes). `MotionVFXPromoBackground.mp4` is 35,923,292 bytes (about 36 MB), `MVFXManifest.bundle` is 1,410,358 bytes and `Assets.car` grows by 1,850,752 bytes. `Contents/MacOS` grows by 5,040,336 bytes: the application binary grows from 6,252,448 to 8,161,200 bytes (+30.5%) and `fcptool` adds 3,131,584 bytes.

**Signing and entitlements:**

*In short: signed and sandboxed exactly as before. Entitlements are the permissions baked into an app's signature, and the only changes are a new app group for MotionVFX and seven entitlements for `fcptool`.*

- Both releases are signed by `Apple Mac OS Application Signing` under `Apple Worldwide Developer Relations Certification Authority` and `Apple Root CA`, team `PTN9T2S29T`, with the hardened runtime flag. Both carry `Contents/_MASReceipt/receipt`.
- The application has 30 entitlement keys in both releases. One value changes: `com.apple.security.application-groups` gains `PTN9T2S29T.com.apple.motionvfx` beside `PTN9T2S29T.com.apple.VAWorkspace` and `PTN9T2S29T.com.apple.videoProApps`.
- The sandbox is otherwise the same: `com.apple.security.app-sandbox`, the absolute path read and write exception for `/`, the Apple events exceptions for `com.apple.itunes`, `com.apple.mail`, `com.apple.motionapp` and `com.apple.TV`, the scripting target `com.apple.Photos` with `com.apple.Photos.spotlight`, the Mach lookup exception `com.newtek.NDIAssistant` and the same fifteen `sbpl` rules.
- The entitlement key counts of the eight nested executables are unchanged: `ProMSRendererTool_sb` 2, `FCPAEHelper` 5, `OOPDebayerService` 3, `OOPProResRawService` 2, `RegisterProExtension` 5, `ProTranscoderTool_sb` 2, `FxAnalyzer` 1 and `InternalFiltersXPC` 1.
- `fcptool` is new, signed as `com.apple.FinalCut.fcptool` with its own seven entitlements (listed in the command-line tool section further down).

**Info.plist:**

*In short: `Info.plist` is where an app declares what it is and what it can open. It has just five differences, and the interesting one is a new URL scheme.*

`Contents/Info.plist` has five differences. Everything else is identical, including `CFBundleDocumentTypes`, `UTExportedTypeDeclarations`, `UTImportedTypeDeclarations`, the four privacy usage strings, `NSAppleScriptEnabled`, `OSAScriptingDefinition` (`ProEditor.sdef`) and `NSPrincipalClass` (`PEApplication`).

| Key | 12.4 | 13.0 |
| --- | --- | --- |
| `CFBundleShortVersionString` | 12.4 | 13.0 |
| `CFBundleVersion` | 454072 | 460023 |
| `CFBundleURLTypes` | absent | one entry: name and scheme `com.apple.apps.finalCutPro-edit-in`, role `Editor` |
| `CKSendToCompressorMatchIndex` | 3 | 4 |
| `SKIncludeConsumableInAppPurchaseHistory` | absent | true |

Neither Info.plist has `NSServices`, `NSUserActivityTypes` or any intents key. Neither bundle contains a `Metadata.appintents` folder, an `.intentdefinition` file or `extract.actionsdata`. So there's still nothing here for Services or Shortcuts.

**Helpers, services and plug-ins:**

The sets are identical in both releases (directory listings):

- XPC services in Flexo: `FCPAEHelper.xpc`, `OOPDebayerService.xpc` and `OOPProResRawService.xpc`.
- `Contents/Helpers/RegisterProExtension.app`, `Flexo.framework/Versions/A/Helpers/ProMSRendererTool_sb` and Compressor's `ProTranscoderTool_sb`.
- `Contents/PlugIns`: `Codecs`, `Codecs-x86-only`, `Compressor`, `DAL`, `FormatReaders`, `FxAnalyzer.appex`, `InternalCodecs`, `InternalFiltersXPC.pluginkit`, `MediaProviders` and `RADPlugins`, with the same bundles inside each.

The only new executable is `Contents/MacOS/fcptool`.

**New frameworks and binaries:**

`Contents/Frameworks` has 54 entries in 12.4 and 61 in 13.0. Nothing is removed.

| New binary | Identifier | Version (build) | Bytes | Linked by | Role |
| --- | --- | --- | ---: | --- | --- |
| `AppEditIn.framework` | `com.apple.AppEditIn` | 1.0 (30) | 748,880 | Flexo, weak | Edit sessions shared between Apple apps, and a Pixelmator document reader |
| `ArgumentParser.framework` | `com.apple.ArgumentParser` | 1.0 (1) | 2,961,424 | `fcptool` | Swift Argument Parser |
| `ArgumentParserToolInfo.framework` | `com.apple.ArgumentParserToolInfo` | 1.0 (1) | 402,992 | `fcptool`, `ArgumentParser` | Swift Argument Parser tool description |
| `MVFXAuth.framework` | `com.apple.motionvfx.mvfxauth` | 1.0 (1) | 415,424 | application | MotionVFX access tokens, kept in the keychain |
| `MVFXContentKit.framework` | `com.apple.MVFXContentKit` | 1.0 (1) | 330,976 | application, `MotionEffect.fxp` weak | MotionVFX manifest, download and install |
| `MVFXDecrypt.framework` | `com.apple.motionvfx.mvfxdecrypt` | 1.0 (1) | 241,216 | application, `MotionEffect.fxp` weak | MotionVFX content decryption |
| `ProAppUI.framework` | `com.apple.ProAppUI.ProAppUI` | 1.0 (460000.0.3) | 366,416 | application | SwiftUI theme tokens |
| `Contents/MacOS/fcptool` | `com.apple.FinalCut.fcptool` | 13.0 (460000.0.23) | 3,131,584 | none | Command-line tool |

The roles are inferred from class and string names. In the “Linked by” column, “weak” means the link is optional, so the binary still loads if that framework is missing.

**Changed binaries:**

Of the 146 binaries both releases have, 40 have the same `LC_UUID` (a build fingerprint) and size, so their code is unchanged and at most the signature differs. They are the whole of EDEL apart from two Swift interface frameworks, `MusicUnderstandingEmbedded`, `AudioMixEngine`, the neural tracker frameworks, `SwiftASN1` and most codecs. The other 106 were rebuilt. Many rebuilt binaries have the same size and differ only in their embedded project version.

The size changes that suggest real work was done:

| Binary | 12.4 bytes | 13.0 bytes | Change |
| --- | ---: | ---: | --- |
| `Final Cut Pro` | 6,252,448 | 8,161,200 | +30.5% |
| `DeepSkyLite` | 585,760 | 745,024 | +27.2% |
| `StompTypes` (Compressor) | 4,220,320 | 5,003,440 | +18.6% |
| `OOPDebayerService` | 145,472 | 162,960 | +12.0% |
| `AppleProResRAWCodecEmbedded` | 459,920 | 509,152 | +10.7% |
| `ProOnboardingFlowModelOne` | 1,526,528 | 1,657,568 | +8.6% |
| `AudioAnalysis` | 673,760 | 726,736 | +7.9% |
| `ProChannel` | 3,625,168 | 3,824,656 | +5.5% |
| `CloudContent` | 5,962,000 | 6,230,560 | +4.5% |
| `TimelineKit` | 6,322,000 | 6,471,632 | +2.4% |
| `ProCore` | 4,455,440 | 4,559,664 | +2.3% |
| `Interchange` | 6,338,080 | 6,480,160 | +2.2% |
| `Ozone` | 29,188,544 | 29,652,176 | +1.6% |
| `Flexo` | 78,772,992 | 79,731,952 | +1.2% |
| `LunaKit` | 5,140,672 | 5,198,560 | +1.1% |
| `FxPlugProvider` | 771,968 | 736,192 | -4.6% |

No binary shrank or grew enough to suggest a rewrite of an existing framework. The application binary grew most because the MotionVFX, feature promotion and launch presentation code lives there. DeepSkyLite, the layer that saves libraries to disk, replaced its save and sync coders (`DSSaveContext`, `DSSyncContext`) with `DSEncoder` and `DSDecoder`.

Notable bundle version changes: `FxPlug` 4.3.5 to 4.3.6, the embedded Compressor frameworks 5.4 to 6.0, `AppleMediaServicesKit` 2026.1.5 to 2026.26.28, `CloudContent` and `PMLCloudContent` build 1 to 41.5.6, `AppAnalytics` build 573 to 595, `MXFExportSDK` 236.1.3 to 237.0.4, `VAML` 45.4.1 to 45.8.1 and the ProRes codecs 60804 to 60810.

**Linked library changes:**

*In short: what a binary links against shows what it has started (or stopped) using. Flexo and Ozone now reach for four image generation frameworks that aren't inside the one-time purchase app.*

- **Flexo** adds weak links to `AppEditIn`, `AppImageGenerationModel`, `AppImageGenerationUI`, `AppsGen` and `AppsGenUI`, and to the Swift overlays `libswiftIntents`, `libswiftCoreLocation`, `libswiftAppleArchive` and `libswiftCompression`. It adds a strong link to `libswiftObservation`. It drops `DeveloperToolsSupport` and its weak link to `MusicUnderstandingEmbedded`.
- **Ozone** adds `SwiftUI` and the same four weak image generation frameworks.
- The four frameworks `AppImageGenerationModel`, `AppImageGenerationUI`, `AppsGen` and `AppsGenUI` are **not in this bundle**. Inferred: they ship only with the Apple Creator Studio version, and the one-time purchase version runs without them.
- **Final Cut Pro** adds `MVFXAuth`, `MVFXContentKit`, `MVFXDecrypt`, `ProAppUI`, `AVFoundation` and `libswiftCoreMedia`.
- **MotionEffect.fxp** adds weak links to `MVFXContentKit` and `MVFXDecrypt`.
- **StompTypes** links the Swift runtime and `CryptoKit` for the first time. **OOPDebayerService** adds `CoreVideo`. **AppAnalytics** adds `AppKit`.
- **fcptool** links `ArgumentParser`, `ArgumentParserToolInfo`, `Flexo`, `ProAppsFxSupport`, `ProCore`, `AppKit` and `Foundation`, with the run path `@executable_path/../Frameworks`.

**Objective-C and Swift code:**

*In short: a rough measure of how much changed, by counting the classes, protocols and methods (selectors) that each binary declares. Flexo saw by far the most work, followed by TimelineKit, Ozone and the app itself.*

| Measure | 12.4 | 13.0 |
| --- | ---: | ---: |
| Objective-C classes | 8,794 | 9,009 |
| Objective-C protocols | 1,980 | 2,027 |
| Categories on classes of another binary | 268 | 270 |
| Swift type descriptors | 4,418 | 4,966 |

226 classes are added and 11 removed. 49 of the added classes are in the eight new binaries. In the binaries both releases share, 1,338 selectors (methods) are added to existing classes and 422 removed.

| Binary | Classes | Added | Removed | Changed classes | Selectors added | Selectors removed |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `Flexo` | 3,129 to 3,199 | 77 | 7 | 173 | 732 | 205 |
| `TimelineKit` | 313 to 327 | 14 | 0 | 26 | 123 | 33 |
| `Final Cut Pro` | 193 to 220 | 27 | 0 | 21 | 94 | 13 |
| `Ozone` | 649 to 659 | 10 | 0 | 26 | 107 | 43 |
| `DeepSkyLite` | 26 to 25 | 2 | 3 | 15 | 62 | 34 |
| `Interchange` | 179 to 181 | 2 | 0 | 17 | 33 | 2 |
| `CloudContent` | 245 to 258 | 13 | 0 | 2 | 6 | 0 |
| `ProCore` | 46 to 58 | 12 | 0 | 3 | 3 | 1 |
| `ProExtensionSupport` | 13 to 13 | 0 | 0 | 3 | 19 | 1 |
| `ProCurveEditor` | 58 to 58 | 0 | 0 | 7 | 21 | 11 |
| `ProChannel` | 60 to 60 | 0 | 0 | 5 | 13 | 5 |
| `FxPlug` | 57 to 59 | 2 | 0 | 5 | 13 | 1 |
| `LunaKit` | 217 to 220 | 3 | 0 | 4 | 9 | 3 |
| `ProInspector` | 95 to 95 | 0 | 0 | 1 | 1 | 0 |

A changed class is one that exists in both releases and gained or lost a selector or changed its superclass.

Flexo's method symbols (read with `nm`) also name the category each method came from. A category is a named group of methods added onto a class. Flexo has 561 named categories in 12.4 and 596 in 13.0, with 36 added and one removed (`FFVoiceOverController(macOS)`). The added category names are the clearest map of the new work and are used below.

**New subsystems, grouped by feature:**

*In short: this is where all that new code went, feature by feature. Each one starts with a plain-English line before the class names.*

**Unconnected clips (called “static clips” internally).** A clip can be disconnected from the primary storyline and stay where it is.

- Flexo classes: `FFClipConnectionsFeature`, `FFToggleClipConnectionsCommand`, `FFBreakConnectionsCommand`, `FFRestoreConnectionsCommand`, `FFConnectedItemsCollection`, `FFGapInsertionReverter`, `FFRippleObserver`, `FFTimelineIndexStaticClipsFilterToken`. Protocol `FFClipConnectionsCommand`.
- Flexo categories: `FFAnchoredSequence(StaticCompoundClip)` with 31 methods such as `markObjectAsStaticClip:`, `unmarkStaticClips:`, `restoreStaticClips:` and `isAutoGeneratedGapMark:`, `FFAnchoredCollection(ClipConnections)`, `FFAnchoredTimelineModule(ClipConnections)`, `FFStory(ToggleClipConnections)`, `FFStory(BreakConnections)`, `FFStory(RestoreConnections)`, `FFXMLExporter(StaticExport)` and `FFXMLImporter(StaticImport)`.
- The protocols `FFStoryline` and `FFStorylineClip` gain `staticClips`, `isStatic` and `canBecomeStatic`. The marks are stored under the names `__staticClipMark` and `__autoGeneratedGapMark`.
- TimelineKit classes: `TLKClipConnectionVisibilityPolicy`, `TLKDrawClipConnectionsSuboperation`, `TLKConnectedItemBorderLayer`, `TLKTriangleAnchorTailLayer`. `TLKItemLayoutInfo` gains `isUnconnectedClip`, `canShowConnectionLine` and `showsConnectionLine`. `TLKDataSourceProxy` gains `fetchUnconnectedItemsForTrack:`.

**Timeline selection and hit testing.** The code that works out what you clicked on, and what's selected, was reworked. TimelineKit moves selection into the view model and adds a magnetic selection of connected items.

- New classes: `TLKSelectObjectsCommand`, `TLKSelectionUtilities`, `TLKVerticalSelectionQuery`, `TLKReloadMagneticSelectionSuboperation`, `TLKTimelineHitTester`, `TLKTimelinePermissiveHitTester`, `TLKEventInputDetector`.
- `TLKTimelineViewModel` gains `selectObjects:byExtendingSelection:selectionMask:`, `selectedObjects`, `deselectAll`, `rangeSelection` and `isMagneticSelectionEnabled`. `TLKTimelineHandler` loses nine private selection helpers and `TLKTimelineView` loses `showAnchors` and `setShowAnchors:`.

**Model commands and queries.** Flexo gains small command and query objects that act on the project data directly, without needing a view on screen: `FFAddMarkerCommand`, `FFAddTitleCommand`, `FFBreakApartCommand`, `FFCopyEffectsCommand`, `FFPasteEffectsCommand`, `FFNextEditPositionQuery`, `FFPlaybackSelectionQuery`, `FFSelectedRangesOfMediaQuery`, `FFStoryItemsAtTimeQuery` and `FFStoryItemEnumerator`. `FFStory` gains 20 methods, including `breakApartClipItems:`, `copyEffects`, `pasteEffects`, `deleteClips:error:`, `deleteRanges:error:` and `toggleClipConnectionsForItems:`. Inferred: this is the same move away from view-bound editing code that makes a command-line tool possible.

**Edit in Pixelmator Pro.** Open an image in Pixelmator Pro, edit it there, and see the changes back in Final Cut Pro or Motion.

- `AppEditIn`: `AEICoordinator`, `AEIEditingSession`, `AEISessionFilePresenter`, `AEIUniversalLinkHandler`, `AEIPixelmatorDocumentInfo`, `AEIPixelmatorDocumentPreviewProvider`, `AEIPixelmatorDocumentSQLiteReader` and `AEIPixelmatorDocumentZIPArchive`.
- Flexo: `FFEditInPixelmatorManager`, `FFEditInSession`, `FFEditInSessionState`, `AEICoordinatorBridge`, `AEIEditingSessionBridge`, and a media provider for Pixelmator documents (`.pxd` files), `FFProviderPXD`, with `FFSourceVideoPXD`, `FFStreamVideoPXD`, `FFSourceMetadataPXD` and `FFStreamMetadataPXD`. `FFAnchoredObject` gains `isPXD` and `isEditedInPixelmator`.
- Application: `PEEditInPixelmatorHost`. Ozone: `OZEditInPixelmatorManager`, `OZEditInPixelmatorHost`, `OZEditInPixelmatorButtonController`.

**MotionVFX content.** The plumbing that authorises, downloads, decrypts and installs MotionVFX content.

- Application: `MVFXAuthProvider`, `MVFXDownloadController`, `MVFXOnboardingRecord`, `MVFXRemoteContext`, `MVFXCloudContentCatalog`, `MVFXDownloadRegistry`, `MotionVFXInstallStateProbe`, `PEZipExtractor`.
- `MVFXContentKit`: `MVFXContentService`, `MVFXContentProvider`, `MVFXContentDownloader`, `MVFXInstaller`, `MVFXManifest`, `MVFXManifestFetcher`, `MVFXManifestCache`, `MVFXNetworkClient`. `MVFXAuth`: `MVFXTokenProvider`, `MVFXAccessToken`, `KeychainTokenStore`. `MVFXDecrypt`: `MVFXContentDecryptor`, `MVFXContentKeyStore`.
- Flexo: `MVFXDownloadTask` (a `FFBackgroundTask`), `FFMotionVFXExtensionButtonView`, protocol `FFMVFXContentDownloading`. `FFMotionEffectBundle` gains `installUserTemplateAtRelativePath:` and `isMVFXManagedUserTemplateRelPath:`.
- `ProExtensionHost`: `FCPXMVFXContent`. The application adopts `PXProExtensionHostMVFXContextProtocol`.

**Workflow Extensions in the Browser.** Extensions can be hosted in a Browser sidebar tab and in a floating panel.

- Flexo: `FFMDWorkflowExtensionModule`, `FFProjectExtrasWorkflowExtensionNode`, `_FFMExtensionContainerView`. `FFEventLibraryModule` gains 44 methods such as `showExtensionsSidebarAction:`, `openWorkflowExtensionWithMode:sender:` and `isExtensionsSidebarActive`. `FFExternalProvidersManager` gains `blockedExtensionBundleIdentifiers` and `sidebarExtensionBundleIdentifiers`.
- Application: `PEWorkflowExtensionWindow`, `PEWorkflowExtensionWindowModule` and the category `PEAppController(WorkflowExtension)`. ProCore: `PCWorkflowExtensionBrowserFeature`.

**Image generation and intelligence features.** The code behind File › Import › Generate Image… and the new Intelligence Features menu. Flexo: `FFImageGeneration`, `FFImageGenerationInvocationData`, `FFAppsGenAvailability`, `FFAppsGenConfigurator`, `FFIntelligenceFeatures`, `FFAgeVerificationHelper`, protocol `FFImageGenerationDelegate`. Ozone: `OZImageGenBridge`, `OZAppGenBridge`. `PEWindowModule` gains `openImageGenerationEditorForEvent:` and `ff_imageGenerationInsertItem:imageData:`.

**Content Hub.** Apple's library of stock videos, photos and backgrounds, with downloads you can pause, resume and cancel. Flexo: `FFContentHubImportTask`, `FFContentHubMediaTraits`, `FFEventLibraryNewContentBadgeView`, the category `FFAsset(ContentHub)` with `isContentHubAsset` and `contentHubPersistentID`. `FFOrganizerFilmstripModule` gains `pauseContentHubDownload:`, `resumeContentHubDownload:` and `cancelContentHubDownload:`. `CloudContent` gains 13 classes for model, embedding and service endpoint items.

**Keyframe easing.** Keyframes gain a speed setting and more interpolation types. `FFCurveEditorDataSource` gains 14 methods such as `keyframeSpeedAtTime:isLeft:`, `setKeyframeSpeed:speed:` and `supportsCustomInterpolation`. `ProCurveEditor`, `ProChannel` and `ProOSC` gain speed and interpolation selectors. Ozone adds `OZMoCurveEditorRenderController` and `OZTimingModuleChannelCopyPaste`.

**Natural Motion Blur.** A new built-in effect for video clips. Flexo: `FFMotionBlurEffect` (a `FFHeliumEffect`), `FFMotionBlurEffectNotificationHandler`. `FFEffectStack` gains `addMotionBlurEffect` and `motionBlurEffect`. Interchange: `IXNaturalMotionBlur`.

**Displacement filter.** The Filters bundle adds `PAEDisplacement`. That's the new Displacement filter from the Motion release notes.

**Transcription languages.** Transcription now works with locales (a language plus a region). Flexo: `FFTranscriptionLocalePicker`, `FFTranscriptionLocaleMenuController`, `FFLocaleGrouper`, `FFLocaleGroup`, `FFLegacyTranscriptionCoordinator`, protocol `FFTranscriptionCoordinating`. `FFTranscriptionCoordinator` replaces `supportedLanguagesWithCompletionHandler:` with `supportedLocalesWithCompletionHandler:` and `qualifiedLocalesWithCompletionHandler:`. `FFLibrary` gains `transcriptionLocale`, `shouldTranscribeAudio` and `findOrCreateSubRoleWithLanguageIdentifier:forMainRoleWithUID:`. `FFRole` gains `isLanguageNamedSubRole`. The removed Swift class `FFGenerateCaptionsLanguagePicker` was the 12.4 picker.

**Touch input.** New gesture classes appear across the interface: `FFEffectLibraryTouchLiftObserver`, `FFOrganizerFilmstripTouchLiftObserver`, `TLKRulerTouchOverlayView`, `TLKRulerTouchPanGestureRecognizer` and `LKScrollPanSuppressingGestureRecognizer`. `FFPlayerVideoModule` gains `handlePan:`, `handlePinch:` and `handleDoubleTap:`. `LKContainerView` gains five `touch…SeamResize…` methods and `PECaplessContainerModule` gains `touchSeamPanAction:`. Inferred: the interface is being prepared for direct touch, which fits the release note about better touch responsiveness on an iPad with Sidecar.

**Feedback, notifications and launch.** New plumbing for alerts, notifications and what appears at launch. ProCore adds `PCFeedbackDelegate`, `PCFeedbackPolicy`, `PCFeedbackPolicySet`, `PCFeedbackProviderAppKit`, `PCFeedbackProviderConsole`, `PCFeedbackReply`, `PCFeedbackRequestContext` and `PCFeedbackTemplate`, which let Flexo ask the same question through an alert in the app or through a console (which is how `fcptool` answers them). It also adds `PCNotificationsFeature`. The application adds `PEFeaturePromoHelper`, `PEWhatsNewModalWindowController`, `PELaunchPresentationCoordinator` and `PEDefaultPushNotificationsGate`.

**Other bits and pieces.** `FFVoiceoverSession` and `FFVoiceoverSession_macOS` replace much of `FFVoiceOverController`. `FFDestNonRealTime` becomes the superclass of `FFDestRenderer`, `FFDestQTExporter` and `FFDestProMSExporter`. `FFRoleImportApplier`, `FFModelLockSettingsObserver`, `FFUndoSignpostEmitter` and `FFAutomaticAudioProcessor` are new. `LKSBSavePanel` is a new save panel for the sandbox.

**Removed classes:**

Eleven classes are removed. Seven are in Flexo: `CMIOProducerWrapper`, `FFDestVideoCMIO`, `FFAudioUnitValidationProgressState`, `FFModifyAccessoryLayersOperation`, `FFSearchQuery`, `FFTextField` and `FFGenerateCaptionsLanguagePicker`. Three are in DeepSkyLite (`DSObject_FaultHandler`, `DSSaveContext`, `DSSyncContext`) and one in AudioAnalysis (`UnsupportedSpeechRecognitionModule`). Inferred: the CoreMediaIO video output path is gone.

**Trial support is gone too.** `LKAboutPanel` loses `isTrial`, `setTrial:` and `sharedTrialAboutPanel`. Interchange loses `isFinalCutProTrialWithIdentifier:`. The string `com.apple.FinalCutTrial` is gone from Ozone, ProAppSupport and ProExtensionHost, and twelve `PETrial…` strings are gone from `PELocalizable.strings`.

**Method changes in the areas automation tools care about:**

*In short: if you build tools that poke at Final Cut Pro, this is where things moved. The timeline and the Browser changed a lot, while the Inspector and AppleScript classes barely changed. These are private, undocumented methods, so they can change in any release.*

| Area | Class | Change |
| --- | --- | --- |
| Timeline | `FFAnchoredTimelineModule` | 22 added, 9 removed. Adds `toggleClipConnections:`, `editInPixelmator:`, `pasteAdjustmentsMotionBlur:`, `gotoAdjacentEdit:`, `generateCaptionsByTranscribingSelectionWithLocaleIdentifier:`. Removes `gotoAdjacentEdit:includeAnchored:`, `setOverrideConnections:`, `generateCaptionsByTranscribingSelectionWithLanguage:`, `addBasicTitleOrLowerThirdFromPasteboard` |
| Timeline | `FFAnchoredSequence` | 53 added, 4 removed. The paste attributes operation gains a `customEffect:` argument. `pasteWithSelection:atTime:error:` is removed |
| Timeline | `FFTimelineEditor` | 13 added, 1 removed. Adds `enableOverrideConnectionsMode`, `toggleOverrideConnectionsMode`, `playSelected`. `initWithTimelineViewModel:` becomes `init` with `setTimelineViewModel:` |
| Timeline Index | `FFTimelineIndex` | `reloadDataWithRootItem:` and `reloadDataWithRootItem:filterText:` become `reloadData`, `reloadDataWithFilterText:` and `reloadItems` |
| Browser | `FFEventLibraryModule`, `FFOrganizerFilmstripView`, `FFOrganizerFilmstripModule`, `FFMediaDetailContainerModule` | 44, 17, 4 and 11 added, none removed. All for the extensions sidebar, MotionVFX, Content Hub downloads and touch lift |
| Inspector | `FFInspectorModuleVideoChannels` | No selector change. One new outlet, `_editInPixelmatorButton`. No other `FFInspector…` class changes |
| Share and export | `FFDestRenderer` | Superclass `FFDestVideo` becomes `FFDestNonRealTime` and 22 selectors move out. No `FFShare…` class changes |
| Library management | `FFLibraryDocument` | Adds `cancelAndWaitForBackgroundTasksWithCompletionHandler:`, `initWithCatalog:store:ofType:validate:libraryItem:error:`, `writeBackupWithOptions:validate:backupURL:error:`. The menu helpers move to the new category `FFLibraryDocument(AppKitSupport)` |
| Library management | `FFLibrary`, `FFStorageManager`, `FFStorageLocation` | `FFLibrary` adds `importItemsFromURLs:intoEvent:error:` and drops `openOrSaveAllowedFileTypes` and `proposedLibraryName:usingLocation:`. Storage locations are keyed by volume URL in place of a volume reference number |
| Library management | `FFModelDocument` | Adds `compiledCatalogBranchID` and `withCustomCatalogBranchID:block:` |
| Command handling | `PEAppController` | 32 added, 1 removed. Adds `toggleOrganizerWithExtensionsSidebarTab:`, `toggleWorkflowExtensionFloatingPanel:`, `toggleUsageStatusWindow:`, `resetImageGenPermissions:`, `suppressMenuItemsForCompiledOutFeatures`, `openFirstTimelineInLibraryWithURL:`. Removes `_registerDefaults` |
| Command handling | `PEEditorContainerModule` | Adds `stepForward10Frames:`, `stepBackward10Frames:`, `stepForwardField:`, `stepBackwardField:`, `stepForwardSubframe:`, `stepBackwardSubframe:` |
| Command handling | LunaKit | Only `LKContainerView`, `LKViewModule`, `LunaKit` and `LKAboutPanel` changed, so the command, command set and Command Editor classes are as they were |
| Undo | `FFUndoHandler` | Adds `beginNonUndoableSession`, `endNonUndoableSession`, `performUndoIfTopOfHistoryMatches:` |
| Pasteboard | `FFPasteboard` | Adds `writePasteboardItems:`, `payloadEffectIDsOfType:`, `containsAllOfflineEffectsOfType:`. Removes `writeAnchoredObjects:options:` and `writeEffects:clearContents:`. New class `FFCopyPasteEffectsPasteboard` |
| FCPXML | `FFXML` | 11 class methods added, including `validateFCPXMLDocument:error:`, `supportedExportVersionStrings`, `defaultExportVersionString`, `isSupportedExportVersionString:`, `versionStringForFCPXMLDocument:error:` |
| FCPXML | `FFXMLTranslationTask` | Adds `exportToFile:withOptions:taskDelegate:` and `newXMLDataWithOptions:taskDelegate:` |
| FCPXML | `FFXMLImporter`, `FFXMLExporter` | 7 and 9 added. `processFlagsAttributeInItem:forObject:`, `addNaturalMotionBlur:effectStack:toObject:`, `addSemanticMask:effect:toObject:`, `markItemAsStaticIfNeeded:`, `newNaturalMotionBlurFromEffectStack:` |
| Start-up | `Flexo` | `finishInit` and `finishInitWithFeatureFlags:` become `finishInitWithFlexMusicProvider:featureFlags:userDefaults:`. Adds `feedbackDelegate`, `versionString`, `contentHubEnabled`, `isWorkflowExtensionBrowserEnabled` |
| AppleScript | `FFGetCommand`, `PEApplication` | No change |

**Commands and shortcuts:**

*In short: five new commands, each with a default shortcut. Nothing is removed or renamed, and no existing shortcut changes. (`NSProCommands.plist` is the file that defines the commands you see in the Command Editor.)*

`NSProCommands.plist` has 572 definitions in 12.4 and 576 in 13.0. Four are added, none removed and none of the 572 changed. `NSProCommandsAdditional.plist` was empty and now has one.

| Command | Selector | English name | English description | Group | Default shortcut |
| --- | --- | --- | --- | --- | --- |
| `ToggleClipConnections` | `toggleClipConnections:` | Disconnect/Reconnect Clip | Disconnect selected clips in the timeline, or reconnect selected unconnected clips | Editing | Option-Grave Accent (\`) |
| `ToggleContentHub` | `showContentHub:` | Show/Hide Content Hub | Show or hide the Content Hub | Windows | Option-Command-5, also on the keypad |
| `ToggleEventExtensionsBrowser` | `toggleOrganizerWithExtensionsSidebarTab:` with `downTag` 0 | Go to MotionVFX | Go to MotionVFX | Windows | Shift-Option-Command-1, also on the keypad |
| `ToggleWorkflowExtensionFloatingPanel` | `toggleWorkflowExtensionFloatingPanel:` | Show/Hide MotionVFX Floating Panel | Show or hide the MotionVFX floating panel | none | Command-8, also on the keypad |
| `ShowImageGeneration` (Additional) | `showImageGenerationEditor:` | Generate Image… | Create an image based on a description, another image, or suggested prompts. | none | Shift-Option-G |

- `NSProCommandGroups.plist` keeps its 11 groups. Editing grows from 159 to 160 commands and Windows from 44 to 46. `ToggleWorkflowExtensionFloatingPanel` and `ShowImageGeneration` are in no group.
- The English names table grows from 596 to 600 entries and the descriptions table from 586 to 590. No existing name changes.
- One existing description changes. `Import` was “Import media from a device, camera, archive, or Image Playground” and is now “Import media into the library”.

**Default command sets:**

- Every language's `Default.commandset` grows from 398 to 402 entries. The four new entries are the same four commands in every language. No existing entry is removed or changed in any language.
- In English 385 commands had a key in 12.4 and 389 have one in 13.0.
- `Default-CommandSetAdditions.plist` was empty and now assigns `ShowImageGeneration` to `g` with `shift option` (Shift-Option-G).
- None of the five new default shortcuts was assigned to another command in 12.4, and the 13.0 English set has no key assigned to two commands.
- The other languages use their usual localised keys. German assigns `ToggleClipConnections` to Option with `<`. French assigns the Content Hub, MotionVFX and floating panel commands to `(`, `&` and `!` with the same modifiers, each with a keypad alternative.
- Every language has translated names and descriptions for the four commands, and gains the two `Additional` tables for `ShowImageGeneration`.

**Menus, windows and controls:**

*In short: six new menu entries, with nothing removed and nothing renamed. And (inferred) some of them can be hidden when their feature isn't available, so you might not see all six.*

The main menu (`MainMenu.nib`) gains six entries. Nothing is removed, and no existing item changes its title, key equivalent, modifier mask, action, tag or outlet.

| Path | Action | Key equivalent | Outlet | Position |
| --- | --- | --- | --- | --- |
| Final Cut Pro › Intelligence Features | submenu | none | `intelligenceFeaturesMenuItem` | New submenu in the application menu |
| Final Cut Pro › Intelligence Features › Show Usage Status | `toggleUsageStatusWindow:` | none | `usageStatusMenuItem` | First item |
| Final Cut Pro › Intelligence Features › Reset Permissions | `resetImageGenPermissions:` | none | `resetPermissionsMenuItem` | Second item |
| File › Import › Generate Image… | `showImageGenerationEditor:` | Shift-Option-G | `_fileImportImageGeneration` | After Image Playground…, before Transcode Media… |
| Clip › Disconnect Clips | `toggleClipConnections:` | none | none | After Break Apart Clip Items |
| Window › Show in Workspace › Content Hub | `showContentHub:` | none | `contentHubMenuItem` | After Transitions |

- The title “Disconnect Clips” in the menu file is only a placeholder, and is replaced while the app is running. `FFLocalizable.strings` adds `FFDisconnectClips` “Disconnect Clips”, `FFDisconnectConnectedClips` “Disconnect Connected Clips”, `FFReconnectClips` “Reconnect Clips” and `FFReconnectToPrimaryStoryline` “Reconnect to Primary Storyline”, and `FFStory` gains `localizedMenuTitleForTogglingConnectionsForItems:`.
- `PEAppController` gains `suppressMenuItemsForCompiledOutFeatures`. Inferred: Intelligence Features, Generate Image… and Content Hub can be hidden when their feature is unavailable, so don't be surprised if some of them are missing from your menus.
- The same disconnect and reconnect action is added to the timeline's context menu in `FFAnchoredTimelineModule.nib` through `insertClipConnectionsContextMenuItems`.

A few other menu items might look new if you haven't noticed them before. Checked against 12.4, only one of them is:

| Menu item in 13.0 | In 12.4 |
| --- | --- |
| Edit › Copy Timecode, Paste as Connected Clip, Add Adjustment Clip, Connect Title, Insert Generator, Generate Captions, Closed Captions, Find…, Find and Replace Title Text… | Not new. All present at the same paths in the 12.4 nib |
| Clip › Reference New Parent Clip, Solo Animation, Show Tracking Editor, Rename Clip | Not new. All present in the 12.4 nib |
| Clip › Show Magnetic Mask Editor, Show Cinematic Editor | Not new. Titles set at run time in both releases, from `FFSegmentationMaskEditorShow` and `FFCinematicShowCinematicEditor` |
| Clip › Enable Beat Detection | Not new. Both nibs hold Detect Beats, and both `NSProCommandNames.strings` tables name `DetectBeats` “Enable Beat Detection” |
| Clip › Disconnect Connected Clips | **New in 13.0** |
| Top-level menus Final Cut Pro, File, Edit, Trim, Mark, Clip, Modify, View, Window, Help | Not new. The same ten in both nibs |

**Interface files (nibs):**

*In short: the interface files show exactly where the new buttons, checkboxes and menu items landed. Only 14 of the existing 630 really changed.*

There are 630 `.nib` files in 12.4 and 632 in 13.0. 570 are byte-identical. Two are new. 14 changed in their strings, custom classes, connections or identifiers. 46 were recompiled with none of those changes. These are the ones that changed:

| Nib | What it is | Change |
| --- | --- | --- |
| `MainMenu.nib` | Menu bar | Six entries, above |
| `FFAnchoredTimelineModule.nib` | Timeline and its context menus | “Edit in Pixelmator Pro” items in two context menus, both with `editInPixelmator:` |
| `FFEventLibraryModule.nib` | Browser container with the sidebar buttons | New `FFMotionVFXExtensionButtonView` with `motionVFXExtensionButtonAction:`. The new content badge becomes `FFEventLibraryNewContentBadgeView`. Three layout constraint outlets |
| `FFOrganizerFilmstripModule.nib` | Browser filmstrip and its context menu | Menu items Pause Download, Resume Download and Cancel Download for the Content Hub |
| `FFInspectorModuleVideoChannels.nib` | Video Inspector channels header | New “Edit in Pixelmator Pro” button with a help tag |
| `FFAnalyzeMediaSheet.nib` | The “Analyze and Fix” sheet | Checkbox “Transcribe in English” becomes “Transcribe audio”, with new Language and Region pop-up buttons |
| `PEAppImportPreferencesModule.nib` | Settings, Import pane | The same checkbox change, under a new “Transcription:” label, with Language and Region pop-up buttons |
| `PEImportOptionsModule.nib` | Media Import window options | The same checkbox change in a new collapsible Transcription box with a Hide button |
| `FFRAWProcessorSettings.nib` | RAW settings window | New “Save Sidecar File” button with `saveSidecar:` |
| `FFKeywordEditor.nib` | Keyword Editor | Two outlets, `disclosureButton` and `disclosureTouchTarget` |
| `LKAboutPanel.nib` | About window | The trial version label is removed |
| `OZFootageListModule.nib`, `OZLayerListModule.nib`, `OZTimelineModule.nib` | Motion's footage list, layer list and timeline, inside Ozone | An “Edit in Pixelmator Pro” menu item in the footage list (`openMediaInPixelmator:`) and in the layer list (`editLayerInPixelmator:`), and an “Open Copy in Pixelmator” item in the timeline (`editLayerInPixelmator:`) |
| `LKSBSavePanelAccessoryView.nib` (new) | Save panel accessory | A “Save As:” field for `LKSBSavePanel` |
| `EditInPixelmator.nib` (new) | Ozone Inspector button | An “Edit in Pixelmator Pro” button |

The default workspace layout, `Contents/Resources/Workspaces/Factory 1 - Default.moduleLayout`, also changed (24,795 to 24,872 bytes). It isn't a property list, and it hasn't been decoded.

**String tables:**

*In short: all the text you see in the interface lives in `.strings` files, one set per language. There's lots of new text for the new features, and the Italian and Traditional Chinese translations look like they were revised throughout.*

Outside the bundled content package there are 19,072 `.strings` files in 12.4 and 19,173 in 13.0.

| Language | Tables added | Tables removed | Tables changed | Keys added | Keys removed | Keys changed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| English (`en`) | 4 | 2 | 22 | 323 | 48 | 16 |
| German (`de`) | 11 | 2 | 39 | 376 | 55 | 52 |
| Spanish (`es`) | 11 | 2 | 44 | 376 | 55 | 119 |
| French (`fr`) | 11 | 2 | 36 | 376 | 55 | 67 |
| Italian (`it`) | 11 | 2 | 55 | 376 | 55 | 571 |
| Japanese (`ja`) | 11 | 2 | 39 | 376 | 55 | 62 |
| Korean (`ko`) | 11 | 2 | 35 | 376 | 55 | 54 |
| Brazilian Portuguese (`pt_BR`) | 11 | 2 | 43 | 376 | 55 | 144 |
| Simplified Chinese (`zh_CN`) | 11 | 2 | 42 | 376 | 55 | 198 |
| Traditional Chinese (`zh_TW`) | 11 | 2 | 62 | 376 | 55 | 257 |

- New English tables: `FFImageGenBridge.strings` in Flexo, `OZImageGenBridge.strings` and `OZCinematicEverywhereLocalizable.strings` in Ozone, and `FileTransformer.strings` in Compressor's StompTypes.
- Removed English tables: `OZImagePlayground.strings` in Ozone and `PEWhatsNewAdditional.strings` in the application.
- The other nine languages each gain eleven tables, because they also carry tables paired with new nibs and resources: `PELocalizable_ContentHub.strings`, `LKSBSavePanelAccessoryView.strings`, `EditInPixelmator.strings`, ProAppUI's `Localizable.strings`, a second `FFImageGenBridge.strings` in the application and the two `Additional` command tables.
- `FFLocalizable.strings` gains 59 keys and changes 4. `PELocalizable.strings` gains 29, loses 12 and changes 2. The Filters tables gain 56 keys, all for `PAEDisplacement`.
- Italian changes 571 existing values and Traditional Chinese 257, far more than the new features need. Inferred: those translations were revised throughout.

**Preferences:**

*In short: ten new preference keys were found, and nothing was removed (even though at first glance it looks like 13 went missing).*

These numbers come from a script that scans the binaries for the places where preferences (user defaults) are read, written or registered:

| Measure | 12.4 | 13.0 |
| --- | ---: | ---: |
| Binaries read | 76 | 83 |
| Call sites | 2,133 | 2,156 |
| Keys named at call sites | 849 | 858 |
| Registrations found | 21 | 23 |
| Settings nib bindings | 9 | 9 |

Ten keys appear in 13.0 and not in 12.4:

| Key | Type | Binary | Read or written in | Registered default |
| --- | --- | --- | --- | --- |
| `EditIn.PersistedSessions` | dictionary | Flexo | `+[FFEditInSession persistState:forSession:]` | none |
| `FFAudioVoiceOverCountdown` | boolean | Flexo | `-[FFVoiceoverSession_macOS enableCountdownWithPrerollTimeInSeconds:]` | none |
| `FFLibraryTaskCopyOptions` | untyped | Flexo | `+[FFLibraryTaskOptionsView chooseObjects:forDestination:isCopy:moveLibrary:]` | none |
| `FFShouldBypassQualifiedTranscriptionLocalesFilter` | boolean | Flexo | `+[FFTranscriptionCoordinator filterToQualifiedLocales:]` | none |
| `OZPreferenceManager::RenderingTechnology` | untyped | Ozone | Registered in the `OZPreferenceManager` constructor | not resolved |
| `PEFeaturePromoDisplayedForAppVersion` | dictionary | Final Cut Pro | `FeaturePromoVersion.markDisplayedForCurrent` | none |
| `PEMotionVFXOnboardingPendingForAppVersion` | string | Final Cut Pro | `+[MVFXOnboardingRecord recordPending]` | none |
| `editInPixelmatorAcknowledged` | boolean | Final Cut Pro, Ozone | `-[PEEditInPixelmatorHost confirmFirstUseWithCompletion:]` | none |
| `isAppSubscriptionsNotificationsEnabled` | boolean | ProCore | `-[PCNotificationsFeature shouldEnable]` | true |
| `isWorkflowExtensionBrowserEnabled` | boolean | ProCore | `-[PCWorkflowExtensionBrowserFeature shouldEnable]` | true |

Three more keys are strings in `AppEditIn` that the scan doesn't pick up, because the framework reads them in Swift: `DebugEditIn.AskForSharedDirectory`, `DebugEditIn.SessionExpirationOverride` and `DebugEditIn.SharedDirectory`. Flexo also adds the strings `FFBreakOnModelLockViolations`, `FFClipTranscriptionEnabled` and `FFClipTranscriptionLanguage`. It's not yet clear whether those three are preference keys.

Now for a false alarm. The scan finds 13 keys in 12.4 that it doesn't find in 13.0: `FFAllowOverlappedEdits`, `FFAudioScrubbingUseVarispeed`, `FFBrowseSequenceContent`, `FFDrawConformHint`, `FFEffectPickerSkimmingMode`, `FFEnableScreenSizeOverride`, `FFMovePlayheadWithSelection`, `FFNearestNeighborKey`, `FFSequenceAutoSpatialConform`, `FFSequenceTransMinDuration`, `FFSequenceVideoFormatDisplay`, `NSProDebugPaneEmphasis` and `PEAuditionPanel`. It also shows 31 keys, such as `FFPlayerQuality`, `FFAutoRenderDelay` and `FFDisableSnapping`, as having lost their registered default.

**None of this is a real removal.** In 12.4 the application registered 45 defaults in `-[PEAppController _registerDefaults]`. That method is gone. In 13.0 the scan finds a registration in `+[Flexo finishInitWithFlexMusicProvider:featureFlags:userDefaults:]` that it can't follow, and all 13 key strings are still in the 13.0 binaries. Inferred: the registration moved into Flexo so that the application and `fcptool` register the same defaults, and the dictionary is now built in a way the scan can't read.

So no key is known to be removed. The Settings nibs `PEAppEditingPreferencesModule`, `PEAppGeneralPreferencesModule`, `PEAppSharePreferencesModule` and `LKPreferences` are byte-identical. `PEAppPlaybackandRenderPreferencesModule.nib` was recompiled with the same seven bindings.

**Feature flags:**

Feature flags are internal on/off switches for features. Flexo has `FlexoConfig.` strings and a `_loadFeatureFlagsFromUserDefaults` method in both releases, so each flag name is a candidate preference key. 12.4 has 102 flag names and 13.0 has 103.

- Added: `FlexoConfig.allowsClipLevelAudioEffects`, `FlexoConfig.contentHubEnabled` and `FlexoConfig.isWorkflowExtensionBrowserEnabled`.
- Removed: `FlexoConfig.enableFlexMusicCloudContent` and `FlexoConfig.supportsAssigningSubroles`.

`fcptool` passes seven of these flags when it starts Flexo: `hasProCameraSupport`, `isConsumerTimeline`, `loadsFCPProjects`, `mediaExtensionsEnabled`, `messageTracerEnabled`, `visualSearchEnabled` and `semanticTextSearchEnabled`.

**FCPXML:**

*In short: FCPXML 1.15 adds Natural Motion Blur, semantic masks, more keyframe interpolation types and a `flags` attribute that (inferred) marks unconnected clips. The raw DTD changes are further up the page. This is the readable version.*

Both releases ship DTD 1.0 to 1.14, fifteen files, byte-identical between the releases. 13.0 adds `FCPXMLv1_15.dtd`, so it ships sixteen.

**Elements added (2)**

- `adjust-natural-motion-blur`, content `(param*)`, attributes `enabled` `(0 | 1)` default `1` and `amount` `CDATA #IMPLIED`. The DTD comment says the amount is 0 to 100 and that the element is supported only on primitive `video` elements.
- `mask-semantic`, content `(param*)`, attributes `name` `CDATA #IMPLIED`, `enabled` `(0 | 1)` default `1`, `blendMode` `(add | subtract | multiply)` default `add` and `type` `CDATA #IMPLIED`.

**Content models changed (2)**

- `video` now takes the new entity `intrinsic-params-primitive-video`, which is `intrinsic-params-video` followed by an optional `adjust-natural-motion-blur`.
- `filter-video-mask` accepts `mask-semantic` through the `mask_item` entity, which is now `(mask-shape | mask-isolation | mask-semantic)`.

**Attributes added (14)**

- `flags` `CDATA #IMPLIED` is added to the `ao_attrs` entity, so it applies to the twelve anchored items `asset-clip`, `audio`, `audition`, `caption`, `clip`, `live-drawing`, `mc-clip`, `ref-clip`, `spine`, `sync-clip`, `title` and `video`. It is also declared on `gap`.
- `pan-rect` gains `interp` `(linear | ease | easeIn | easeOut)` default `ease`.

**Enumerations extended (3)**

- `keyframe` `interp`: `(linear | ease | easeIn | easeOut)` gains `hold`, `bezier` and `passthrough`.
- `conform-rate` `frameSampling` and `timeMap` `frameSampling` each gain `vsa-motion-blur`.

**Fixed value.** `fcpxml` `version` is `#FIXED "1.15"`.

**What the code adds on top of the DTD:**

- Interchange adds the classes `IXNaturalMotionBlur` and `IXMaskSemantic`, the Swift type `Versioned_1_15`, the type identifier `com.apple.finalcutpro.xml.v1-15` and a `flags` property with `setFlags:`.
- The DTD does not say what `flags` holds. In Flexo, `-[FFXMLImporter(StaticImport) processFlagsAttributeInItem:forObject:]` calls `makeStaticItemIfNeeded:associatedObject:`, which tests bit 0 of the item's `flags` and then runs a command on the item in its sequence. **Inferred from that disassembly:** `flags="1"` marks an unconnected clip. No other bit was identified.
- `FFXMLExporter(StaticExport)` adds `createGapForStaticObject:containerObject:` and `nestStaticItem:forStaticObject:inSpineItem:spineParent:containerObject:`. Inferred: an unconnected clip is exported nested in a gap, which is why `gap` gained `flags`.
- `fcptool xml export` can write versions 1.15, 1.14 and 1.13, and defaults to 1.15. `FFXML` gains `supportedExportVersionStrings` and `defaultExportVersionString`.
- Flexo adds the type identifiers `com.apple.finalcutpro.xml`, `com.apple.finalcutpro.xmld` and `com.apple.finalcutpro.xml.validation`.
- Inferred: a 1.15 document won't validate in 12.4, which has no 1.15 DTD. So if an FCPXML needs to open in an older version of Final Cut Pro, export it as an earlier version.

**The command-line tool:**

*In short: `fcptool` can inspect, create and update libraries, list, create and copy events, and validate, import and export FCPXML, all without going through the Final Cut Pro interface. It can't list or change timelines.*

`fcptool` is new in 13.0, and lives inside the app at `Contents/MacOS/fcptool`. To have a look yourself, run this in Terminal (it only prints the help):

```
"/Applications/Final Cut Pro.app/Contents/MacOS/fcptool" --help
```

Some facts about the binary itself:

- 3,131,584 bytes, universal `x86_64` and `arm64`, minimum macOS 26.6, source version `460000.0.23`.
- It is two Swift modules, `fcptool` and `fcptoolkit`, both from `ProEditor-460000.0.23` (the `@(#)PROGRAM` strings). It has 143 Swift type descriptors and nine Objective-C visible classes.
- Its embedded `__TEXT,__info_plist` gives the identifier `com.apple.FinalCut.fcptool`, version 13.0 (460000.0.23), `LSBackgroundOnly` true, `PlugInKitHost` with `UsesEmbeddedCode` true, and six imported types, covering Final Cut Pro libraries, iMovie libraries and projects, and FCPXML: `com.apple.FinalCutProLibrary` (`fcpbundle`), `com.apple.iMovieLibrary` (`imovielibrary`), `com.apple.iMovie.iMovieTrailer`, `com.apple.iMovie.iMovieMobile`, `com.apple.finalcutpro.xmld` (`fcpxmld`) and `com.apple.FinalCutPro.xml` (`fcpxml`).
- It is signed by Apple Mac OS Application Signing for team `PTN9T2S29T` with the hardened runtime, and it is **sandboxed**. Its seven entitlements are `com.apple.security.app-sandbox`, `com.apple.security.assets.movies.read-write`, `com.apple.security.assets.music.read-only`, `com.apple.security.assets.pictures.read-only`, `com.apple.security.files.downloads.read-write`, `com.apple.security.files.user-selected.read-write` and the absolute path read and write exception for `/`.

**Commands.** Every command accepts `-v` or `--verbose` (status messages, warnings and progress on stderr), `--json` (output results as JSON) and `-h` or `--help`. The root command also accepts `--version`.

| Command | Arguments and options | What the help says it does |
| --- | --- | --- |
| `library info <path>` | none | Information about a library |
| `library new <path>` | none | Create a new library |
| `library settings <path>` | `-u` or `--update`, `--color-processing-mode` (`standard-gamut-sdr`, `wide-gamut-hdr`, `legacy-wide-gamut`), `--media-location` (`project` or a path), `--cache-location` (`project` or a path), `--motion-content-location` (`project` or `templates`), `--backup-policy` (`none`, `default` or a path) | Display or update library settings |
| `library update <path>` | none | Updates a library to the current catalog version |
| `event list <path>` | `--update`, `--no-headers` | List the events in a library |
| `event new <path>` | `--name`, `--update` | Create a new library event |
| `event copy` | `--name`, `--from`, `--to`, `--update`, `--without-media`, `--include-original-media`, `--include-optimized-media`, `--include-proxy-media`, `--copy-external-media`, each `true` or `false` | Copy an event from one library to another |
| `xml validate <path>` | none | Validate an FCPXML document against its DTD |
| `xml import <fcpxml-path>` | `--new`, `--into`, `--conflict-resolution` (`cancel`, `keep-both`, `replace`, default `cancel`), `--update` | Import FCPXML or FCPXMLD into a library |
| `xml export <library-path>` | `--output`, `--dtd-version` (1.15, 1.14, 1.13, default 1.15), `--metadata-view`, `--update` | Export FCPXML or FCPXMLD from a library |
| `xml versions` | none | List the supported FCPXML DTD versions for export |
| `metadata-view list` | `--no-headers` | List the available metadata view sets |

`--update` is described as “Automatically update the library when it is opened”. Careful with that one: once a library has been updated, it can't be opened in 12.4.

**Rules.** Read from the strings in the binary:

- `xml import` needs exactly one of `--new` and `--into` (“Either --new or --into must be specified”, “--new and --into are mutually exclusive”).
- `xml export` requires an output path ending in `.fcpxml` or `.fcpxmld`.
- `event copy` refuses the same library for `--from` and `--to`, and `--without-media` cannot be combined with the three include options.
- A deprecated colour processing mode cannot be set as a new value.

**JSON output.** These shapes are read from the Swift field descriptors (`__swift5_fieldmd`). They're the types the tool is built to encode, not observed output.

| Command | JSON shape |
| --- | --- |
| `--version` | `appVersion`, `appBuild`, `catalogVersion`, `oldestSupportedCatalogVersion` |
| `library info` | `library` with `name`, `location`, `libraryType`, `creationDate`, `modificationDate`. `catalog` with `catalogVersion`, `catalogVersionBase`, `catalogBranchID`. `openability` |
| `library settings` | `colorProcessingMode`, `mediaLocation`, `motionContentLocation`, `cacheLocation`, `backupPolicy`. Locations and the backup policy encode a `policy` and a `url` |
| `event list` | `events`, each with `name`, `modified`, `clipCount`, `timelineCount`, `stillsCount`, `audioCount` |
| `xml validate` | `valid`, `version`, `errors` |
| `xml versions` | `versions`, `default` |
| `metadata-view list` | `viewSets`, each with `name`, `properties`, `builtIn` |

- `openability` is one of `compatible`, `requiresUpdate`, `tooOld`, `tooNew` and `unknown`.
- `libraryType` is one of `FCPLibrary`, `FCPProject`, `iMoviemacOSLibrary`, `iMovieiOSLibrary`, `FCPXML` and `FCPXMLBundle`. `location` is `filesystem` or `localManaged`.
- Without `--json` the list commands print a table, and `--no-headers` omits the headers and separators.

**Exit codes.** The help text doesn't document any. Every help call exited with 0. Inferred from the Swift Argument Parser library: a successful command exits with 0, a usage or validation error with 64 and a thrown error with 1. This was not observed.

**Errors.** The tool has one error type, `fcptoolkit.LibraryError`, with 25 cases: `platformError`, `unsupportedDocument`, `unsupportedLibraryType`, `unsupportedLibraryLocation`, `libraryIsInTrash`, `libraryNotReachable`, `libraryAlreadyOpen`, `libraryPermissions`, `libraryVersionUnsupported`, `libraryNotFound`, `libraryRequiresUpdate`, `libraryCatalogTooNew`, `libraryBackupFailed`, `libraryTaskFailed`, `eventNameAlreadyInUse`, `eventWithNameNotFound`, `projectWithNameNotFound`, `importCancelledByConflict`, `internalError`, `notYetImplemented`, `invalidSettingValue`, `invalidPath`, `resourceNotAccessible`, `bookmarkExpired` and `deprecatedColorProcessingMode`. Each has a message, such as “Library already open: ”, “Library requires update: ” and “Pre-update backup failed; library left unchanged: ”.

**How it works.** The tool links Flexo directly and doesn't talk to the Final Cut Pro app:

- It imports the classes `Flexo`, `FFLibraryDocument`, `FFModelDocument`, `FFLibraryTask`, `FFLibraryTaskOptions`, `FFLibraryBackupTask`, `FFBackgroundTask`, `FFBackgroundTaskQueue`, `FFEventRecord`, `FFSequenceRecord`, `FFMediaEventProject`, `FFAnchoredSequence`, `FFEffect`, `FFStorageManager`, `FFMetadataViewSet`, `FFXML`, `FFXMLExportOptions`, `FFXMLImportOptions` and `FFXMLTranslationTask`.
- Start-up selectors: `finishInitWithFlexMusicProvider:featureFlags:userDefaults:`, `ensureEffectsRegisteredWithCompletionHandler:`, `applicationDidLaunch` and `applicationWillTerminate`. The Swift type `FlexoRuntimeConfig` has the cases `editor` and `commandLineTool`, and `FlexoRuntimeType` has `FCPMacOS` and `iMovieMacOS`.
- Libraries: `initWithURL:isTemporary:createDefaultEvent:error:`, `readLibraryVersionInfo:`, `versionCurrent`, `versionOldest`, `compiledCatalogBranchID`, `updateColorProcessingMode:error:`, `setExternalMediaLocation:error:`, `setExternalCacheLocation:error:`, `setExternalBackupLocation:error:`, `setBackupsEnabled:` and `setTemplateStorageLocation:`.
- Events and copies: `insertNewEvent:name:error:` and `prepareMove:to:options:copy:isSnapshot:moveLibrary:error:`.
- FCPXML: `validateFCPXMLDocument:error:`, `translationTaskForFile:bundleURL:origin:`, `translationTaskForLibrary:`, `importClipsWithOptions:taskDelegate:`, `exportToFile:withOptions:taskDelegate:`, `setConflictResolutionType:` and `setMetadataViewName:`.
- Its class `fcptoolkit.CLITaskDelegate` implements `FFXMLImportTaskDelegate`, and `fcptoolkit.ModalProgress` implements `FFModalProgress`, so progress and the import questions go to the console (your Terminal window).
- It answers Flexo's alerts through ProCore's new feedback classes with `PCFeedbackProviderConsole` and eight keys: `FlexoFeedbackKeyLibraryIncompatibleCatalog`, `FlexoFeedbackKeyLibraryPreUpdateBackupFailed`, `FlexoFeedbackKeyLibraryTaskConsolidateMissingMedia`, `FlexoFeedbackKeyLibraryTaskMismatchedColorProcessing`, `FlexoFeedbackKeyLibraryTaskOptionsConfirmation`, `FlexoFeedbackKeyLibraryUpgradeConfirmation`, `FlexoFeedbackKeyProjectBranchBuildUpdate` and `FlexoFeedbackKeyProjectPrereleaseUpdate`.

**AppleScript:**

*In short: nothing new, and still read-only. You can ask about libraries, events, projects and sequences, but you can't change anything.*

`Contents/Resources/ProEditor.sdef` is byte-identical in both releases: 169 lines, 8,133 bytes, SHA-256 `91a59d695bb807523da0eccac9a02b6302d0d2137e1f4c6037c3944096afe4af`. The dictionary is read-only.

- Suite “Final Cut Pro Library” (`fxlm`): classes `sequence` (`FFAnchoredSequence`), `item` (`FFLibraryItem`), `project` (`FFSequenceRecord`), `event` (`FFEventRecord`) and `library` (`FFLibrary`), the record type `media time` and the enumeration `timecode formats`.
- Suite “Final Cut Pro Application” (`fxap`): one command, `get` (`FFGetCommand`), and the `application` extension with the element `library`.
- `sequence` has `name`, `id`, `container`, `start time`, `duration`, `frame duration`, `timecode format` and `essential properties`. `library` also has `file`, the file URL of the library. `event` has the elements `sequence` and `project`.
- Every property and element is marked `access="r"` except `name` and `properties` on the base class `item`, which carry no access attribute. The access group is `com.apple.FinalCut.library.inspection`, read only.

**URL schemes and universal links:**

*In short: one new URL scheme and (inferred) it's there to hand edit sessions between Apple apps like Pixelmator Pro, not for general automation.*

- New in the Info.plist: `com.apple.apps.finalCutPro-edit-in`.
- `AppEditIn` handles it. The framework names sibling schemes for other apps (`com.apple.apps.pixelmator-edit-in`, `com.apple.apps.motion-edit-in`, `com.apple.apps.keynote-edit-in`, `com.apple.apps.numbers-edit-in`, `com.apple.apps.pages-edit-in`, `com.apple.apps.freeform-edit-in`), universal link hosts such as `finalcutpro.apple.com` and `pixelmatorpro.apple.com`, the group `group.com.apple.creatorstudio` and a shared directory watched with `NSFilePresenter`.
- Its selectors are `sessionFromUniversalLinkUserActivity:`, `launchApp(_:forEditSessionID:)` and `evaluateExistingSessions()`. The application has no associated domains entitlement, so only the URL scheme is registered.
- Inferred: the scheme carries an edit session identifier between two apps and is not a general automation entry point.
- `PEAppController` gains `openFirstTimelineInLibraryWithURL:` and `openFirstTimelineInLibraryWhenReady:` in the category `OpenFirstTimeline`. It's not yet clear what calls them.

**Services, Shortcuts and App Intents:**

Neither Info.plist declares `NSServices`. Neither bundle has App Intents metadata or an intent definition, so there are still no Shortcuts actions. Flexo newly links `libswiftIntents` weakly, which on its own isn't evidence of an intent.

**Workflow Extensions:**

*In short: MotionVFX is itself a Workflow Extension, hosted in a Browser sidebar tab or a floating panel. And (inferred) the host now checks the code signature of the extension that connects to it.*

- `ProExtension` moves from 45000.4.7 to 460000.0.3 and loses two selectors on one class (`ProExtensionRequestHandling` drops `init` and `dealloc`). `ProExtensionHost` adds the class `FCPXMVFXContent`, and `FCPXHost` replaces `+copyFCPBundleIDsIncludingTrial:` with `+copyFCPBundleIDs` and gains `-mvfxContent`.
- `ProExtensionSupport` adds 19 selectors on three classes. `PXProExtensionHost` replaces `processHostActionFor:action:auxiliaryInfo:reply:` with `processHostActionFor:action:auxiliaryInfo:callerIsPrivileged:reply:` and gains eleven MotionVFX observer and notification methods. `ProExtensionHostContext` gains `callerIsPrivileged` and `enforcePeerCodeSigningRequirement:`. The binary adds the strings `anchor apple generic`, `com.apple.privileged` and `com.apple.ProExtension.embeddedDiscovery`.
- Inferred: the host now checks the code signature of the extension that connects to it and treats Apple's own extension as a privileged caller. `anchor apple generic` is the requirement any Apple-issued certificate meets, which a Developer ID or Mac App Store signature does and an ad hoc signature does not. It's not yet clear what an unprivileged caller is refused.
- The application adopts the new `PXProExtensionHostMVFXContextProtocol` with `requestMVFXContentIndexWithReply:`, `requestMVFXContentKeyWithReply:`, `requestMVFXOnboardingStateWithReply:` and `requestMVFXRemoteConfigRefreshingIfCurrent:WithForce:Reply:`. `PXProExtensionHostTargetProtocol` gains `hostMVFXContextTarget`.
- MotionVFX is itself a Workflow Extension. Flexo names its bundle identifier `com.apple.motionvfx.mextension.app`, and the Browser hosts it in a sidebar tab or a floating panel.
- Neither bundle contains a header file, so the public SDK surface can't be compared from the apps themselves.

**FxPlug and Motion templates:**

*In short: `FxPlug.framework` moves from 4.3.5 to 4.3.6, the 1,135 built-in Motion templates are untouched, and three older FxPlug protocols have dropped out of the host's metadata.*

- `FxPlug.framework` moves from 4.3.5 to 4.3.6. It adds `FxRemoteLicenseHandler` and `FxRemoteVideoSegmentationHandler` and the protocols `FxLicenseAPIPrivate`, `FxRemoteWindowAPIPrivate`, `FxRemoteWindowAPI_v4` and `FxVideoSegmentationAPI_Private`.
- `FxPlugProvider.fxp`, Ozone, ProAppsFxSupport and the Filters bundle no longer hold the protocol metadata for `FxTemporalImageAPI`, `FxTimingAPI` and `FxTimingAPI_v2`. `FxPlugProvider` gains `FxTemporalImageAPI_v2`. It's not yet clear whether a plug-in that uses the older host APIs still loads.
- `MotionEffect.fxp` has the same 1,135 Motion templates at the same paths in both releases. It gains weak links to the MotionVFX frameworks, 27 selectors and 18 localisation files for the Subtitles title category.
- `FFMotionEffectBundle` gains class methods that install user templates and mark MotionVFX-managed template folders, and Flexo adds the notification name `FFUserMotionTemplatesDidChangeOnDiskNotification`.

**Media extensions:**

RAW media extensions can now save a sidecar file. `FFRAWProcessorSettings.nib` gains a “Save Sidecar File” button, `FFAsset` gains `addVTRAWSidecarMediaRepIfNeededForURL:`, Flexo adds the identifier `com.apple.flexo.vtraw.sidecar` and four `FFVTRAW…Sidecar…` messages, such as “Media Extension did not provide any sidecar data to save.”

**Notifications, services and endpoints found in strings:**

All of these are strings added in the 13.0 binaries. It's not yet clear whether any of the notifications are distributed between processes (in other words, whether other apps can listen for them).

- Notification names in Flexo: `FFEditInPixelmatorMediaDidChangeNotification`, `FFEditInPixelmatorNotInstalledNotification` and `FFUserMotionTemplatesDidChangeOnDiskNotification`.
- Keychain and service identifiers: `com.apple.motionvfx.mvfxauth.token`, `com.apple.motionvfx.decrypt.key`, `com.apple.motionvfx.mvfxdecrypt.contentkey`, `com.apple.FinalCut.MotionVFX` and `com.apple.FinalCut.FeaturePromo`.
- Network endpoints in the application: `https://api.videoapps.creatorstudio.apple.com`, its path `/mvfx/*` and `https://infoapps-auth-service.infoapps.apple.com/api/v1/urlAccessTokens`.
- CloudKit container names in CloudContent: `com.apple.videoapps.cloudcontent.motionapp` and its `.private` form.
- An internal URL format in Flexo: `contenthub://ContentHubImportTaskUnreachable/%@/%@`.
- Metadata keys: `com.apple.proapps.recordingAngleName` and `com.apple.proapps.recordingAngleNumber`.
- The application's Mach lookup entitlements are unchanged.

**New features as the binaries reveal them:**

*In short: where each new feature leaves its fingerprints in the app, plus a few smaller things spotted along the way.*

The app's own What's New list (`en.lproj/PEWhatsNew.strings`, which gains eleven entries) has three headline features: **Keyframe Easing**, **Disconnect Timeline Clips** and **Expanded Transcription Languages**. The 12.4 entry, Cinematic Video, was in the removed `PEWhatsNewAdditional.strings`.

`PELocalizable.strings` adds a feature promotion with two forms. `PEFeaturePromo_Title_OTP` is “Get Premium Content” with the button “Learn More”. `PEFeaturePromo_Title_SPV` is “MotionVFX, Now Built In” with the button “Explore”. Its background is `MotionVFXPromoBackground.mp4`. Inferred: the first is for the one-time purchase and the second for a Creator Studio subscription.

| Feature | Evidence |
| --- | --- |
| MotionVFX content | Three frameworks, `MVFXManifest.bundle`, the application group `PTN9T2S29T.com.apple.motionvfx`, the command Go to MotionVFX and the strings “Show MotionVFX” and “Open MotionVFX in a floating panel” |
| Edit in Pixelmator Pro | `AppEditIn`, a button in the Video Inspector, timeline context menu items, the URL scheme and the first-use alert “Open in Pixelmator Pro?” |
| Generate Image | The command `ShowImageGeneration`, File › Import › Generate Image…, `FFImageGenBridge.strings`, the Intelligence Features submenu and “Final Cut Pro will always ask before sending content to third-party providers to generate images.” |
| Content Hub | The command `ToggleContentHub`, Window › Show in Workspace › Content Hub, Pause, Resume and Cancel Download items and `FlexoConfig.contentHubEnabled` |
| Unconnected clips | The command `ToggleClipConnections`, Clip › Disconnect Clips, the Timeline Index filter “Unconnected Clips” and the FCPXML `flags` attribute |
| Keyframe easing | Curve names Bezier, Continuous, Ease Both, Exponential, Hold, Logarithmic and From Path, the Speed menus in ProCurveEditor and ProOSC, and the FCPXML `interp` values `hold`, `bezier` and `passthrough` |
| Natural Motion Blur | `FFMotionBlurEffect`, the strings “Natural Motion Blur” and “VSA Based Motion Blur”, the element `adjust-natural-motion-blur` and the sampling value `vsa-motion-blur`. One message says the effect is not supported on some devices |
| Transcription languages | Language and Region pop-up buttons in three nibs, `FFTranscriptionLocalePicker` and the strings Change Language, Change Region and “Project Locale (%@)” |
| Semantic masks | The element `mask-semantic` and `IXMaskSemantic` |
| Displacement filter | `PAEDisplacement` in the Filters bundle with 56 strings and the presets Waves, Magnify, Heat and Custom |
| Histogram overlay in the Viewer | `VideoHistogramModeOverlay_HL` “Histogram” |
| Copy and paste effects | `FFCopyEffectsCommand`, `FFPasteEffectsCommand` and `FFCopyPasteEffectsPasteboard` |
| Transition trimming alert | “Clips were trimmed to create the transition.” with Keep Transition and Remove Transition |
| Multicam angle syncing | 23 selectors added to `FFMultiAngleAudioSyncTask`, the protocols `FFMulticamProgressControlling` and `FFMulticamProgressDelegate`, and “Clip angles are syncing.” |
| RAW sidecar files | A “Save Sidecar File” button in the RAW settings window, `addVTRAWSidecarMediaRepIfNeededForURL:` on `FFAsset` and the identifier `com.apple.flexo.vtraw.sidecar` |
| Embedded Compressor 6.0 | Six `CQFileTransformer…` classes in StompTypes and messages for IMF, image sequences and cinematic analysis |

**Assets, models, templates and formats:**

*In short: no new machine-learning models, the same 1,135 built-in Motion templates, and a MotionVFX catalogue of 8,399 items that's listed in the app but downloaded separately.*

- **Machine-learning models.** Both bundles hold the same 34 `.mlmodelc` models. None is added or removed. 21 `coremldata.bin` files and some `metadata.json` files inside them differ with identical sizes. Inferred: they were recompiled, not retrained.
- **Asset catalogues.** The application's `Assets.car` grows from 11,458,328 to 13,309,080 bytes and ProOnboardingFlowModelOne's from 3,191,272 to 5,791,800. Flexo's shrinks from 15,439,032 to 15,120,824. ProAppUI adds one of 30,728 bytes. Their contents haven't been listed.
- **Images and fonts.** Flexo's Resources gain 15 `AudioEffect-….png` thumbnails, 11 effect and transition thumbnails such as `Cross_Dissolve.png` and `Chromakey_192x108.png`, and `Fonts/Geneva.ttf`.
- **Shaders.** Four Metal libraries changed. `Filters` grows from 49,760 to 69,328 bytes, Helium's from 52,336 to 61,696, and MDPKit's `default.metallib` shrinks from 317,912 to 140,728.
- **MotionVFX index.** `MVFXManifest.bundle/Contents/Resources/MVFXIndexManifest.json` lists 6,456 titles, 1,166 transitions, 191 effects, 151 generators and 435 compositing elements, 8,399 in all. Each has a `token`, `name`, `version`, `folder`, `size` and a `src` path such as `/mvfx/v1/elements/file/30/mac/fcp`. The folders include `DesignStudio` and `motionVFX Freebies`. The content itself is downloaded.
- **Bundled content package.** `Contents/Resources/Bundled Package/VideoAppsFinalCutAppAssets` grows from 3,270 to 3,510 files, with 1,260 added, 1,020 removed and 179 changed.
- **Motion templates.** The 1,135 templates in `MotionEffect.fxp` are unchanged.
- **Formats.** Pixelmator documents are a new media source, with the types `com.pixelmatorteam.pixelmator.document.binary` and `com.pixelmatorteam.pixelmator.document.package` and the extension `pxd`. FCPXML 1.15 is new. `AppleProResRAWCodecEmbedded` grew by 10.7%. No codec or format reader bundle was added or removed.
- **Metadata.** In `LiveMulticamMetadata.plist` the two values of `com.apple.proapps.authorIdentifier` change from the integers 0 and 1 to the strings `REMOTE_ORIGINAL_AUTHOR` and `REMOTE_SCRATCH_AUTHOR`.

**Accessibility:**

*In short: almost nothing changed in the interface files. The change that bites is in code: timeline item descriptions gain a space after the delimiter.*

Counted across every nib in each release:

| Measure | 12.4 | 13.0 |
| --- | ---: | ---: |
| Accessibility attribute connectors | 1,541 | 1,541 |
| Accessibility relationship connectors | 50 | 50 |
| Help tag connectors | 332 | 334 |
| `NSUserInterfaceItemIdentifier` values | 137 | 137 |
| `NSIdentifier` values | 207 | 207 |
| Other identifier and autosave name values | 92 | 92 |

- **One description changed.** In `FFAnalyzeMediaSheet.nib` the checkbox description “transcribe in english” is now “transcribe audio”.
- **Two help tags were added**, both “Use Pixelmator Pro to edit this image with advanced editing tools.”, in `FFInspectorModuleVideoChannels.nib` and the new `EditInPixelmator.nib`.
- **No identifier changed.** No role changed, because no existing control changed its class.
- A scan of the nibs finds 640 controls in 174 nibs for 12.4 and 647 for 13.0. The seven extra are the six Language and Region pop-up buttons and the Edit in Pixelmator Pro button. One is retitled.
- **Timeline descriptions.** In 12.4, `-[TLKMarkerLayer accessibilityDelimiterString]` returns the localised string for the key `FFTimelineAccessibilityDelimiter`. In 13.0 the layers forward to a new method, `-[TLKTimelineView(Accessibility) accessibilityDelimiterString]`, which formats that same localised string with `%@ ` and so appends a space. The key's value did not change in `FFLocalizable.strings`. Inferred from that disassembly: every timeline description built with the delimiter gains the space in every language. And that's exactly what the running app shows: “AV-Clip:Smoke Clip A” in 12.4 becomes “AV-Clip: Smoke Clip A” in 13.0.
- **New timeline labels.** `FFLocalizable.strings` adds `FFTimelineAccessibilityItemLocationUnconnectedLabel` “Unconnected” and `FFTimelineAccessibilityItemTypePixelmatorLabel` “Pixelmator Image”. TimelineKit refers to a new key, `FFTimelineAccessibilityItemLocationPrimaryStorylineLabel`. `TLKContainerLayer` gains `accessibilityHasEmptySpine`, `accessibilityIsEmptyAngle`, `accessibilitySpineFrame` and `accessibilityRect`.
- **Effects browser.** `FFEffectLibraryItemView` gains `accessibilityCustomActions`, `accessibilityCustomActionName` and `accessibilityPerformDoubleClickAction`. `FFLocalizable.strings` adds `FFEffectLibraryAddToTimelineAction` “Add to Timeline” and `FFEffectLibraryApplyToSelectedClipAction` “Apply to Selected Clip”. Inferred: those are the names of the custom actions.
- **New labels.** Flexo adds “Transcription Language pop-up accessibility label”, “Transcription Region pop-up accessibility label” and a description for the extension pop-out button, “Open MotionVFX in floating panel”. The application adds a label for the feature promotion's close button and calls `setAccessibilityIdentifier:`, which it did not in 12.4.
- **Search field identifiers.** Flexo holds the strings `editor/timelineIndex/search`, `editor/browserContent/search` and `editor/browserMedia/search`, and LunaKit holds the suffixes `/menuButton` and `/textField`, **in both releases**. So the Timeline Index identifiers that show up in the running 13.0 app aren't new strings. Whether 12.4 exposes them at run time hasn't been checked.
- The SwiftUI views added in 13.0, such as the transcription locale picker, the feature promotion and the What's New window, have no nib. Their Accessibility can't be read without running the app.

Apologies... that was nerdy, haha.

I'm currently working on updating **CommandPost v3** to support **Final Cut Pro v13** - stay tuned.

In other news, **Sydney Woodward** writes:

> Hi everyone. I'm Sydney, and I run the Folklore Creative Company. I've been editing in Final Cut for 20 years and always dreamed of a tool that would take the tedious work off my plate. So we built one. It's called SIFTfcp.
> It isn't trying to make your film for you. Shaping the story is the creative part of editing, and I think it's the part most of us love. SIFTfcp does the groundwork before it: the scrubbing, the logging, the ums.
>
> SELECTS
> Point it at your Final Cut library and it reads every frame, leaving out shaky, soft, dark and blown-out shots. You get a selects project in Final Cut, with a reason for everything left out, and you can fine-tune any select with I and O.
>
> PAPER EDIT (IN BETA)
> • Interviews are transcribed on your Mac, laid out question by question
> • Highlight the lines you want and send them to the edit
> • Delete words from the text and they're cut from the video too
> • Every cut lands in the quiet between words, and where a gap is too short, the interview's own room tone fills it, so the joins sound smooth and the pace stays natural
> • Take out every um and ah in one go
> • Need an "and" or a "so" to join two lines? Type it, and SIFTfcp finds every time that person said it, ranked by how cleanly it lifts out. Choose by ear and it's cut in.
> • Each paper edit opens in Final Cut as its own project
>
> NO AI NEEDED
> Everything above works without AI, and your footage never leaves your Mac. The one exception is the optional paper edit generator: describe the film you want and it drafts a starting point from your interviews, using Apple Intelligence, Claude or ChatGPT.
> Free for 7 days, every feature, no card needed:
>
> Needs macOS 15 or later (macOS 26 for the paper edit). Questions welcome in the comments.

You can learn more on the [SIFTfcp website](https://siftfcp.com). I haven't played with it yet.

Chat again tomorrow for more fun and games!

Onwards & Upwards!

[!button text="Discuss this news item" variant="info"](news/20261119/#discuss-this-page)

---

!!!tip Sponsored
Native Blackmagic RAW support in Final Cut Pro.<br />
[Download BRAW Toolbox](https://brawtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

### [18th November 2026](/news/20261118)

Happy Wednesday from sunny Sydney! 🇦🇺

It's **Final Cut Pro v13** release day! 🥳

However, unfortunately as of right now, it's looks like poor Apple is having some serious issues:

![](/static/apple-down.png)

Apple's support pages are also down, so I can't even get to the release notes.

I'm GUESSING that the poor ProApps team can't actually get into App Store Connect to press publish.

Apparently the whole of Apple Corporate is offline. 😬

![](/static/apple-down.jpg)

Hopefully I didn't accidentally start Skynet whilst building **CommandPost v3**.

![](/static/lots-of-buttons.jpg)

In the meantime...

**CommandPost v3** continues development and testing - it's coming together really nicely!

Here's another sneak peak...

![](/static/commandpost-v3-14.png)

![](/static/commandpost-v3-15.png)

![](/static/commandpost-v3-16.png)

![](/static/commandpost-v3-17.png)

![](/static/commandpost-v3-18.png)

![](/static/commandpost-v3-19.png)

Whilst we're all waiting for the Final Cut Pro v13 update to appear...

**Dylan Bates (The Final Cut Bro)** has posted a video on [YouTube](https://www.youtube.com/watch?v=0sUBpg8N6j8):

[![](/static/dylan-fcp-13.jpg)](https://www.youtube.com/watch?v=0sUBpg8N6j8)

**Brad West** has also posted a video on [YouTube](https://www.youtube.com/watch?v=e1d6m_2fxNc):

[![](/static/brad-west-fcp13.jpg)](https://www.youtube.com/watch?v=e1d6m_2fxNc)

**Ripple Training** has also posted a video on YouTube:

[![](/static/ripple-training-fcp-13.jpg)](https://www.youtube.com/watch?v=kf_giU9jq7k)

**Scott Simmons** writes on **ProVideo Coalition**: [Final Cut Pro 13 adds MotionVFX for one of the biggest updates ever](https://www.provideocoalition.com/final-cut-pro-13-adds-motionvfx-for-one-of-the-biggest-updates-ever/)

**CineD** writes: [Final Cut Pro 13 First Look – The MotionVFX Library Is Why I Am Subscribing to Apple Creator Studio](https://www.cined.com/final-cut-pro-13-first-look-the-motionvfx-library-is-why-i-am-subscribing-to-apple-creator-studio/).

I'm on a fast turnaround edit today, so I won't be looking at Final Cut Pro v13 deeply until tomorrow unfortunately, so if you get a chance to play, please share your feedback in the comments!

In other news today...

**AudioSwift v3.0.1** is out now:

> This version fixes an issue with updating within the app, so future updates will work smoothly from inside AudioSwift again.

It's also **30% off** until November 30th.

You can learn more on the [AudioSwift website](https://audioswiftapp.com).

The incredible **Ian Failes** has a new book!

It's called **WHOA! Great Moments in Effects History Vol. 1**.

> The book is the first volume in a series about my favorite effects shots and moments from films, TV shows and more. There's 50 in this first book.

You can learn more on the [Befores & Afters website](https://beforesandafters.com/whoa/).

Chat again tomorrow! 👋

[!button text="Discuss this news item" variant="info"](news/20261118/#discuss-this-page)

---

!!!tip Sponsored
Gyroscope Stabilisation in Final Cut Pro.<br />
[Download Gyroflow Toolbox](https://gyroflowtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

### [17th November 2026](/news/20261117)

**CommandPost v3** continues development and testing. Exciting times ahead!

Here's a sneak peak...

![](/static/commandpost-v3-09.png)

![](/static/commandpost-v3-10.png)

![](/static/commandpost-v3-11.png)

![](/static/commandpost-v3-12.png)

![](/static/commandpost-v3-13.png)

In other news...

**WaveXML 2.0.2** is out now. You can download on the [WaveXML website](https://wavexml.com).

**Doza v1.1.16** is out now:

> For editors who cut multicam interviews and for anyone working in more than one language.
>
> One timeline in story order. A collection of multicam interviews now exports as one Final Cut timeline.
> The sound Final Cut plays. Doza Assist now plays every sound angle that is switched on in your multicam clip.
> Clips keep their volume and grades. A clip sent back to Final Cut carries the volume, color corrections and switched-off channels of the clip it was cut from.
> Translate a transcript. A switch on the Transcript tab shows the original, the translation, or both side by side.
> Other languages are more accurate by default. Languages other than English are transcribed by the model that is told the language and stays in it. It takes longer than before.
> Quiet recordings are raised in the player. Your files and your exports are not changed.
> Studio: a share link can include a translation, and your client chooses the language.

You can find the full release notes on the [Doza website](https://doza.ai/changelog/1.1.16/).

I'm off to Sydney today for a fast-turnaround edit. Chat later this week!

[!button text="Discuss this news item" variant="info"](news/20261117/#discuss-this-page)

---

!!!tip Sponsored
**Keyframe Toolbox brings full keyframe animation graphs to Final Cut Pro.**\
Way beyond simple easing, Keyframe Toolbox offers advanced animation control with support for oscillations, bounces, user presets, linking animation to audio, 360° reframing and now speed ramping. More updates coming soon — [grab it from the Mac App Store now](https://apps.apple.com/app/keyframe-toolbox/id6759331578)!
!!!

---

### [16th November 2026](/news/20261116)

It's that crazy time of year already!

**BretFX** is having a Black Friday sale:

> Act now and save 81% on the Everything Bundle lifetime license, or 50% off individual product lifetime licenses at BretFX.com!

You can learn more at [BretFX](https://www.bretfx.com).

So is **uncompressed.io**:

> [uncompressed.io](https://uncompressed.io) hosts, reviews and delivers films, with an extension that works inside Final Cut Pro.
>
> You can get **30% off** every yearly plan of [uncompressed.io](https://uncompressed.io/black-friday), film hosting, client review and delivery with an extension for Final Cut Pro. The 30% stays at every renewal while you stay subscribed. No code needed, from November 23 (12:01 am Eastern) to November 30, 2026 (11:59 pm Eastern).

I'm sure there'll be a billion others, so will post more as they hit our inbox.

Just to set expectations, all [LateNite's apps](https://fcp.cafe/latenite/) will remain their usual pricing for this crazy November.

However, [Metaburner](https://metaburner.fcp.cafe) will be discounted on FxFactory during their sale.

Thanks team!

[!button text="Discuss this news item" variant="info"](news/20261116/#discuss-this-page)

---

!!!tip Sponsored
**ScriptStar brings text transcripts to the Final Cut Pro browser.**\
Transcribe in FCP or using one of our free models, then embed your transcripts as named favorites so you can find the right line straight away. You can also export client-friendly timecoded transcripts — [grab it from the Mac App Store now.](https://apps.apple.com/app/scriptstar/id6759045715)!
!!!

---

### [15th November 2026](/news/20261115)

Greetings from Melbourne, Australia! 🇦🇺

I'm back down under, after an amazing week in Cupertino!

**CommandPost v3** is now full steam ahead. 🥳

Here's a sneak peak of what I'm currently working on:

![](/static/commandpost-v3-05.png)

![](/static/commandpost-v3-06.png)

![](/static/commandpost-v3-07.png)

![](/static/commandpost-v3-08.png)

I'll continue to work over this over the coming weeks and months, and hopefully push to TestFlight in the not-so-distant future.

In other news...

There's a new kid on the block... introducing **Density*.

> Grade groups instead of single clips, set up a whole timeline in one go, and finish with a film look you can keep shaping. All inside Final Cut Pro, no round trip to Resolve. Try Density free.

I haven't played with it yet - but it looks interesting.

You can learn more on the [Density website](https://density.film).

**Watch Import v1.4.1** is out now with the following improvements:

- New Help menu item to prepare diagnostic flies for support

You can learn more on the [Mac App Store](https://apps.apple.com/app/watch-import/id6805610470).

**GPS to FCP Converter v1.4.1** is out now with the following improvements:

- Faster and more accurate for long recordings
- Long recordings spanning several hours now export reliably, and maps and videos render much faster.
- More accurate data: GPS outliers are filtered out, and speed, distance and elevation gain are more realistic and consistent across maps and overlays.
- Smoother track line with clean colour transitions.
- Overlays are exported as HEVC with transparency: files up to 90x smaller, faster rendering, and the same size and position in Final Cut Pro as before.

You can learn more on the [Mac App Store](https://apps.apple.com/app/gps-to-fcp-converter/id6772071749).

**ATEM to FCP v1.6.3** is out now with the following improvements:

- Added a complete in-app User Guide with searchable Help.
- Added quick access to the product website and Terms & Privacy.
- Updated documentation and improved overall reliability.

You can learn more on the [Mac App Store](https://apps.apple.com/app/atem-to-fcp/id6760610577).

**Worx4 X v1.3.12** is out now with the following improvements:

- Built with support for ARM64 chips.
- Support for FCP XML 1.14.

You can learn more on the [Mac App Store](https://apps.apple.com/app/worx4-x/id1195903030).

That's it for today. Chat later! 👋

[!button text="Discuss this news item" variant="info"](news/20261115/#discuss-this-page)

---

!!!tip Sponsored
_Advanced Keyframes + Text-based Editing + BRAW + Gyro Stabilisation + Email Comments + iCloud Sharing + MORE!_\
Get all of the **LateNite** Tools on the [Mac App Store](/latenite/#pro-editor-bundles) today!
!!!

---

### [13th November 2026](/news/20261113)

Today's my last day in sunny Cupertino - I fly back to Melbourne tonight. 🛫

Apple's **Create immersive media experiences for spatial computing** event yesterday was absolutely fantastic.

You can watch the recording of the event on [YouTube](https://www.youtube.com/live/iDbHBdI7nq0):

[![](/static/apple-live-stream.jpg)](https://www.youtube.com/live/iDbHBdI7nq0)

Thanks to EVERYONE at the event that came up to me to get a demo of **BRAW Toolbox v4**!

![](/static/chris-immersive-demo.jpg)

You can read more about BRAW Toolbox v4 on [yesterday's post](/news/20261112/), and on the [BRAW Toolbox website](https://brawtoolbox.fcp.cafe).

![](/static/chris-immersive-demo-02.jpg)

It was actually amazing, and kinda surprising how many people came up to me and told me they love cutting in Final Cut Pro.

![](/static/chris-immersive-demo-03.jpg)

The biggest news of the event was without a doubt the new B.A.M - **Blackmagic Ambisonic Microphone**. 💥

![](/static/bam.png)

I got to see it up close, and it looks AWESOME.

More importantly though, it sounds AMAZING.

![](/static/chris-and-bam.jpg)

Designed and built by Australian's - so cool. 🦘

You can download the **Blackmagic Ambisonic Recorder** on the [Blackmagic website](https://www.blackmagicdesign.com/products/blackmagicambisonic) to hear what it sounds like on Apple AirPods.

If you drag this sample file into Final Cut Pro, you'll just get the 64 mono tracks.

The amazing **Hugh Hou** has posted an awesome video titled: [Blackmagic Ambisonic Microphone: 108 Mics, 7th Order Spatial Audio for Apple Immersive](https://www.youtube.com/watch?v=L8MTyqy6erE)

[![](/static/hugh-hou-bam-youtube.jpg)](https://www.youtube.com/watch?v=L8MTyqy6erE)

**Strada** was on the table next to me - again, you can learn more about their new Vision Pro app on [their website](https://strada.tech/visionpro).

![](/static/strada-vision-pro.png)

I've played around with the Vision Pro app, and it's insanely impressive.

**Colorfront** was also on a table next to me demoing the awesome **Colorfront Immersive Utility**.

You can buy the Colorfront Immersive Utility on the [Mac App Store](https://apps.apple.com/app/colorfront-immersive-utility/id6758009531).

Aside from BRAW Toolbox there wasn't really any other Final Cut Pro news yesterday.

My experiments with **CommandPost v3** continue! Once I get back to Australia I'll start testing with different control surfaces.

That's all for today team! Chat again when I'm back down under.

Onwards & Upwards!

[!button text="Discuss this news item" variant="info"](news/20261113/#discuss-this-page)

---

!!!tip Sponsored
The **Final Cut Bro's Pro Zooms 5** completely changes the way you zoom in Final Cut Pro... _forever!_
[Download a free trial today!](https://fcbplugins.com?af=af6b2441744bfbb)
!!!

---

### [12th November 2026](/news/20261112)

Today's the day! **BRAW Toolbox v4.0.0 (Build 109)** is out today! 🥳

![](/static/braw-v4-enabled.png)

I'll be demoing this at Apple's **Create immersive media experiences for spatial computing** event today at the Apple Developers Centre in Cupertino.

You can watch the live stream of the event on [YouTube](https://www.youtube.com/live/iDbHBdI7nq0):

[![](/static/apple-live-stream.jpg)](https://www.youtube.com/live/iDbHBdI7nq0)

I've been working on this since the start of July.

63,070 lines of code were added, 4,069 lines of code were removed.

We did 19 TestFlight builds.

This is a MASSIVE update - because BRAW Toolbox now has a **Vision Pro** app!

![](/static/vision-pro-playback.png)

The Blackmagic URSA Cine Immersive camera shoots `16320x7200` at `90fps` - so that's a LOT of data to handle.

I wasn't sure streaming to Vision Pro would even be remotely possible - but after a lot of work... it is.

![](/static/braw-player-immersive.png)

The release notes explain:

**🥳 New Features:**
- We've added a Vision Pro app! You can now stream Blackmagic URSA Cine Immersive clips from the BRAW Player and Final Cut Pro to your Vision Pro via Wifi and with the Developer Strap.
- We've added a new Quick Look extension, allowing you to better preview Blackmagic RAW clips in Finder. It includes an Immersive view and Debayer controls.
- We've added new Immersive Tools! **Batch Export** allows you to convert multiple Blackmagic URSA Cine Immersive clips into Apple Immersive Video Universal files that you can AirDrop to your Apple Vision Pro.
- The **Compressor** Immersive Tool allows you to create dual-track ProRes files that you can use in Apple's Compressor or Colorfront Immersive Utility.

**🔨 Improvements:**
- We've made various under-the-hood improvements to improve playback performance of the Media Extension. Thanks pratap!
- We've made various user interface improvements to make the BRAW Toolbox application more user friendly. Thanks for your feedback Iain Anderson!
- Updated from Blackmagic RAW SDK v5.1 to v6.0. Thanks Blackmagic team for all your amazing work and the new APIs!
- Added support for Blackmagic Generation 6 Color Science.
- Blackmagic URSA Cine Immersive clips in the Media Extension now display side-by-side with a QR code containing the camera identifier, so that the matching Immersive Lens Profile Data can be matched.
- We've improved the Immersive Transitions. There's now a checkbox in the Final Cut Pro Transition Inspector so you can globally enable and disable the transition rendering - so you can preview the transition in Final Cut Pro, and disable it in one click for exporting. You can also now Dip to Color.
- We've added a Static Foveation option to the Final Cut Pro Immersive Tool.
- The Media Extension now supports more than two audio tracks. Thanks for reporting Anthony Joey L!

![](/static/vision-pro-connect.png)

The Quick Look extension is also going to be incredibly handy for Immersive creators!

![](/static/quick-look-immersive.png)

Back on [13th November 2024](/news/20241113/), at the Final Cut Pro Creative Summit, Bill Davis announced that Blackmagic would be adding official support for Blackmagic RAW to Final Cut Pro.

This is something I always knew that was coming - and once it happened, that would basically be the end to BRAW Toolbox.

However, jump forward to today, and it's CRAZY to be back in Cupertino, having Tim Dashwood showcase BRAW Toolbox to the world. 🤯

BRAW Toolbox has come a long back since 2024, and a heck of a long way since the first public beta back in 23rd December 2022.

The original version of BRAW Toolbox was a bit hacky - using an FxPlug Effect to trick Final Cut Pro from reading BRAW.

The Media Extension makes everything a lot more official and a lot more simple. Blackmagic RAW now just feels native in Final Cut Pro.

![](/static/fcp-side-by-side.png)

But to get Immersive content from Final Cut Pro to Vision Pro - that also required some similar out-of-the-box thinking.

To solve this, the Media Extension encodes the Immersive content as side-by-side, and puts a QR code in the bottom left with the Blackmagic camera's unique identifier.

This QR code allows us to match the live video content (playing from Final Cut Pro's A/V Output), with the Lens Profile Data (which is baked into the BRAW files).

So now, when you stream from Final Cut Pro to Vision Pro, the Vision Pro can use this Lens Profile Data (which is unique to each camera - and calibrated at manufacturing time using robots) to accurately display the Immersive content.

Up until today the only way to really edit Immersive content was with Blackmagic DaVinci Resolve - but now, thanks to BRAW Toolbox, you can finally use Final Cut Pro. 🥳

You can download **BRAW Toolbox v4.0.0 (Build 109)** from the Mac App Store today. BRAW Toolbox continues to be a one-time purchase, with no upgrade fee if you already own BRAW Toolbox.

The Vision Pro application is included with the Mac application - there's no additional cost.

HUGE THANK YOU to everyone that helped make BRAW Toolbox v4 happen! There was a lot of help behind the scenes with testing, as I'm totally new to this Immersive world.

You can learn more on the [BRAW Toolbox website](https://brawtoolbox.fcp.cafe).

There's a section on the website for [Immersive & Vision Pro](https://brawtoolbox.fcp.cafe/immersive/) explaining things in more detail.

And whilst this is the main exciting news for today, I also wanted to share a sneak peak.

Over the last few days, whilst I've been in Cupertino, I've been thinking a lot about CommandPost, and also chatting to a lot of very enthusiastic CommandPost users.

To be honest, I've been a little unsure about what to do with CommandPost, and how much time I should spend on it.

But after chatting to a bunch of people that really love and depend on CommandPost for their day-to-day editing work, I decided to start working on **CommandPost v3.0.0**.

One of my big goals for CommandPost has to always been to get it on the Mac App Store. Last year I tried a heap of things to make this happen, but App Review simply made it too hard.

I'm HOPING that with CommandPost v3, that I might FINALLY be able to bring it to the Mac App Store.

This is a MASSIVE mission, and I'm sure App Review will put up many roadblocks - but it's something I've always wanted to do.

CommandPost v3 will be a complete re-write and re-design - all written entirely in Swift and Swift UI.

Over the years, a lot of people have taken ideas from CommandPost and released new products.

For example, Dylan's [DropHawk Pro](https://fcbplugins.com/b/drophawkpro) makes CommandPost's watch folders redundant.

[![](/static/drophawk-pro-youtube.jpg)](https://www.youtube.com/watch?v=0UtDuvGeoLA)

Knut's [ScriptSync Pro](https://www.studiomalibu.de/apps/syncscript-pro) makes a lot of CommandPost's Toolbox's redundant.

![](/static/05-keywords-timeline.webp)

So, the focus of CommandPost v3 will really be on:

- Deep Control Surface Support
- Deep Automation Controls
- Deep Integration with Final Cut Pro
- Deep MCP Support

Whilst CommandPost v3 will never be able to do all the INSANE things that [SpliceKit](https://splicekit.fcp.cafe) can do, CommandPost can continue to be the tool that people use to automate Final Cut Pro, without having to mess with it's insides.

The idea is that CommandPost v3 will continue to be the most powerful tool for controlling and automating Final Cut Pro.

Of course, people will still be able to use CommandPost v3 to control other applications, and we may add deeper support for other applications in the future - but the main focus will be on good old Final Cut Pro.

Here's a quick sneak peak at the initial ideas for the re-design (subject to change of course!):

![](/static/commandpost-v3-01.png)

![](/static/commandpost-v3-02.png)

![](/static/commandpost-v3-03.png)

![](/static/commandpost-v3-04.png)

If you have any ideas, comments or suggestions, let me know!

In other news...

**Strada** is also here in Cupertino, and they're also releasing a Vision Pro application!

![](/static/strada-vision-pro.png)

I've tested this Vision Pro app, and it's AWESOME. I can literally watch Blackmagic RAW clips that are sitting on my Mac Studio in the office back in Australia, from a Cupertino hotel room. INSANE.

You can learn more on the [Strada website](https://strada.tech/visionpro).

Sticking with our Immersive trend, the amazing **Hugh Hou** writes:

> Monitor and control a URSA Cine Immersive from inside Apple Vision Pro.
>
> Wired to a MacBook Pro. No Wi-Fi, no NDI, no expensive setup!
>
> This is the new **Spatial Film Live Camera v2.0**
>
> URSA Cine Immersive → 12G-SDI → MacBook Pro → Apple Vision Pro, wired with Apple's Developer Strap (or wireless with WiFi 6)
>
> What the director sees is the final format: correct 3D 180 Apple Immersive Video, built from the camera's own lens profile and streamed at up to 80 Mbps. No STMap to build and no converter in the chain.
>
> From the headset, you can change ISO, shutter, white balance and ND, roll the camera, and instant replay the last take in 3D 180 Apple Immersive Video format.
>
> Then there is progressive immersion. The director watches the immersive frame and still sees the talent and the real set. A true mixed reality directing experience.
>
> Spatial Film Live Camera on VisionOS and our new desktop livestream app Spatial Film AirStream are FREE. From one filmmaker to another! We love the immersive filmmaking community and are willing to share our knowledge to help everyone to succeed!

You can watch him explain on YouTube:

[![](/static/hugh-hou-vision-pro-stream.jpg)](https://www.youtube.com/watch?v=jdz6AjiDxwo)

**CoreMelt** has released a bunch of **free** assets online, and are putting up new ones every week!

You can download Motion Templates, USDZ 3D Models and LUT files, from the [CoreMelt website](https://coremelt.com/pages/coremelt-free-assets-for-final-cut-pro).

Also, all their [5 Pack's](https://coremelt.com/collections/5-packs) are currently free too!

Everything's been [tested and confirmed compatible](https://coremelt.com/blogs/news/coremelt-information-on-macos-27-golden-gate-and-final-cut-pro-12-4) with macOS 27 Golden Gate and Final Cut Pro 12.4.

The **Doza** team writes:

> **Doza Assist v1.1.15** is out. It transcribes your interviews, finds the best moments and sends them to Final Cut Pro.
>
> What's new:
> - Simpler layout
> - Faster chat
> - Soundbite and story finder is smarter
> - Works with Claude and ChatGPT over MCP, so your assistant can read a transcript and pull selects for you
>
> We also launched [Doza Cuts](https://doza.ai/cuts/). It switches your multicam podcast or interview to whoever is talking and hands back a live multicam in Final Cut Pro.
>
> [Free guide](https://doza.ai/final-cut-pro-mcp/) on the MCP workflow.
>
> [Release notes](https://doza.ai/changelog/1.1.15/).
>
> The direct download updates in the app, and the FxFactory version of Doza Assist is on its way.

That's it for today! Tomorrow I'll be posting stories from Apple's Immersive Event! Stay tuned.

[!button text="Discuss this news item" variant="info"](news/20261112/#discuss-this-page)

---

!!!tip Sponsored
_Tight. Terse. Terrific. Bim. Bam. Boom._ – Cut/daily reader<br />
Post Production insight delivered to your inbox.<br />
Sign up for **free** at [Cut/daily.com](https://www.cut-daily.com)
!!!

---

### [11th November 2026](/news/20261111)

Hello again from Cupertino! 🇺🇸

Tomorrow we'll finally be releasing **BRAW Toolbox v4** into the wild! 🥳

In the meantime, **Gyroflow Toolbox v1.4.0 (Build 31)** is out now, and it's a BIG update!

We now use the latest Gyroflow Core v1.7 renderer, and include a lot more parameters that you can also find in the official Gyroflow app and plugins.

There's a lot of under-the-hood changes too, which should improve performance.

As always, HUGE thank you to the amazing [AdrianEddy](https://github.com/AdrianEddy) for all his ongoing help, assistance, genius and support!

**🔨 Improvements:**
- We've updated to the latest Gyroflow Core v1.7 Renderer. HUGE thank you to the amazing [AdrianEddy](https://github.com/AdrianEddy) for all his ongoing help, assistance, genius and support!
- 16 lens profiles have been updated from the hero Gyroflow project. Thanks to EVERYONE who has submitted lens profiles and another HUGE thank you to [AdrianEddy](https://github.com/AdrianEddy) for all the work that goes into managing them.
- Added Metal-powered KLT and optional GMFlow (AI) tracking. Amazing work Yasunori Morishima!
- Reworked keyframe handling to use Gyroflow’s native keyframe engine. Added a **Use Gyroflow Keyframes** option to preserve animation saved in imported Gyroflow projects.
- Exported Gyroflow projects now include your current Inspector settings and animation.
- Added more stabilisation controls directly in Final Cut Pro, including smoothing methods, zoom modes and limits, automatic horizon locking, additional rotation and 3D translation.
- Added controls for rolling shutter correction, lens breathing compensation, focal length stabilisation, light refraction, output projection and image interpolation.
- Updated RED motion-data handling to recognise accurately timed gyro data, avoiding unnecessary automatic synchronisation.
- Added automatic motion-data synchronisation directly in Final Cut Pro, with manual adjustment available through Additional Sync Offset.
- Added optical stabilisation using Final Cut Pro’s background analysis. Analyse images to improve recorded motion data or stabilise footage without gyro data.
- Added **Save as Default** and named presets for saving and recalling stabilisation settings.
- Added focal-length-only lens setup and automatic lens metadata delay analysis for supported zoom footage.
- Improved rotation and framing for vertical footage, including portrait clips on matching vertical timelines.
- Improved renderer caching and memory management, and reduced unnecessary recalculation when adjusting settings.
- Improved preset importing so settings can be reused without replacing the current clip’s motion data or synchronisation offsets.
- Updated alerts to consistently display the Gyroflow Toolbox icon.

You can learn more on the [Gyroflow Toolbox website](https://gyroflowtoolbox.fcp.cafe).

**CorridorKey by LateNite v2.0.1 (Build 13)** is also out now with some improvements and bug fixes.

**🔨 Improvements:**
- The Final Cut Pro effect now only loads the CorridorKey v2 model when needed, reducing memory usage. Thanks for reporting Duvi19 and tommyw!
- Now runs on **macOS Sequoia 15.6** or later (on Apple Silicon only). Thanks for reporting tommyw!

**🐞 Bug Fix:**
- Fixed support for footage with non-square pixels.

You can learn more on the [CorridorKey by LateNite website](https://corridorkeybylatenite.fcp.cafe).

**Keyframe Toolbox v2.0.1 (Build 60)** is also out now, with a bug fix for people on older versions of Final Cut Pro.

**🐞 Bug Fix:**
- Downgraded the Motion Templates so that Keyframe Toolbox still works on older versions of Final Cut Pro. Thanks for reporting dedicatedfilm!

You can learn more on the [Keyframe Toolbox website](https://keyframetoolbox.fcp.cafe).

**Jumper v2026.11.09** is also out now.

**🥳 New Features:**
- Script Editor: correct transcripts word by word. Edit a line's text, use find and replace (with Match case and Whole words), and undo. Exports, Copy script, Copy transcript and Send transcript to Avid use the corrected text.
- Script Editor: push your corrections to the Analysis folder so that speech search and everyone's Script Editor use them. Teammates' corrections show their name and date.
- Script Editor: "Show edits" shows the transcribed words struck through next to each correction.

**🔨 Improvements:**
- The Media table stays responsive with hundreds of thousands of files.
- Script Editor: switching between transcripts is about twice as fast. Narrow panels now have a transcript dropdown with filter, running time and export menu.
- The update prompt is now a round green download button next to the version number.
- Analysis no longer starts when the Analysis folder's drive isn't connected. Jumper asks you to reconnect it or pick another folder.
- Final Cut Pro: when the Final Cut Pro Automation Engine (Jumper Accessibility Helper) doesn't answer, Jumper asks you to open FCP and the Jumper extension, instead of showing a connection error.
- AI agents: exporting transcripts accepts the segments the transcript tools return, several MCP clients can start sessions at the same time, and missing media files or Face Collections are explained instead of failing the job.

🐞 Bug Fixes
- People: drag-and-dropping reference face images on a person now adds them. Thanks for reporting Igor Geekademy!
- Avid: jumping to, marking and adding results now works in group clips where Media Composer says "Can't find timecode of loaded mob."
- Avid: Load Media no longer stops with "No media files received" when Media Composer sends an empty bin entry.
- Avid: SubCap export now works for audio-only clips and uses the project frame rate, so clips at another frame rate get the right timecodes. Thanks for reporting Fedmadboss!
- Avid: visual and face analysis now works on heavily compressed Avid MJPEG MXF files. Thanks for reporting Kevin O'Donnell!
- Windows: Avid and DaVinci Resolve marking, splice-in and overwrite now work with non-Latin keyboard layouts such as Hebrew. Thanks for reporting Nati!
- Windows: English transcription now works on computers where App Control blocks the onnx library.
- Windows: a settings file saved with a byte order mark no longer resets your settings and license key.
- Windows: non-English characters in file names and metadata are read correctly in AAF export.
- Speech Analysis: audio with many unlabeled channels, such as 20-channel MXF from broadcast recorders, is now transcribed, with speech from every channel and track at full level.
- A search including an MXF on a slow NAS no longer fails when reading that file times out.
- Finding media skips a network folder that refuses its listing, instead of stopping.
- A file whose analysis lock fails, for example because a sync client holds it open, is skipped instead of stopping the whole job.
- Watch folders no longer pick up files for speech analysis when the speech model is missing.
- The analysis of an offline media file can now be deleted.
- Deleted visual and speech models can be downloaded again without restarting Jumper. Thanks for reporting Steve!
- Quitting while a new Analysis folder is loading no longer saves the search index into the wrong folder.

You can learn more on the [Jumper website](https://getjumper.io/?ref=fcpcafe).

In other news **Jeff Roy** reports:

> **macOS 27.2** bug affecting .fcpbundle files on NTFS servers.
>
> Most of you probably were not affected by this, but I was. In **macOS 27.2** there was a bug that prevented you from copying `.fcpbundle` files from a SMB server to any other volume. It also prevented you from changing the extension or zipping it. I don’t know if this affected other server formats, but ours is NTFS and I tested it on eight different Macs. The **macOS 27.1** devices and earlier were not impacted.
> I’m happy to report that today’s **macOS 27.2.1** update fixed the issue! 🎉

This is great news for people editing with Final Cut Pro in a network shared storage environment!

**9to5Mac** writes: [Apple launches $50 ‘intelligence usage packs’ for select AI features](https://9to5mac.com/2026/11/09/apple-launches-50-intelligence-usage-packs-for-select-ai-features/).

I wonder if we'll see the same thing for Final Cut Pro in the next update?

**WaveXML v2.0.1** is out now. You can learn more on the [WaveXML website](https://wavexml.com/update).

Finally, Hugh Hou has released a great video titled [I Tested the Touchscreen MacBook Pro for Editing in DaVinci Resolve 21.2 - It Actually Works!](https://www.youtube.com/watch?v=yOmPybdkv0o):

[![](/static/hugh-hou-macbook-touch.jpg)](https://www.youtube.com/watch?v=yOmPybdkv0o)

It'll be interesting to see how things work in the next Final Cut Pro update!

Chat again tomorrow! Thanks team!

[!button text="Discuss this news item" variant="info"](news/20261111/#discuss-this-page)

---

!!!tip Sponsored
Native Blackmagic RAW support in Final Cut Pro.<br />
[Download BRAW Toolbox](https://brawtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

### [10th November 2026](/news/20261110)

Greetings from the USA! 🇺🇸

Yes, this post is from the future, because I'm still working on Australian time.

I'm currently in Cupertino, for Apple's upcoming **Create immersive media experiences for spatial computing** event later this week.

![](/static/chris-san-fran-2026.jpg)

I've also got a few exciting app updates in the pipeline - just waiting on Apple's App Review.

![](/static/november-app-update.png)

I now get HEAPS of emails every day from people writing their own software and website tools using LLMs - it's kinda crazy.

And because people are now hooking up their emails to LLMs as well, most, if not all those emails are automated.

Every time someone "vibe codes" an app, they now get their LLM to come up with a marketing and promotion strategy, and because FCP Cafe is an important news site for the Final Cut Pro community - I now get an email.

Now, I could counter this by getting my own "AI agent" to read all these emails and automate the posting of them on FCP Cafe... but, then what's the point?

I want FCP Cafe to always remain honest, real, and human. I want it to have an authentic voice, an opinion, and be of real-world use for professional video editors.

I'd rather miss posting for a few weeks when I'm busy, than have an LLM just post a bunch of stuff pretending to be human.

In other news...

Make sure you check out the latest episode of the **Final Cut Grill** on [YouTube](https://www.youtube.com/watch?v=i5slV2X6emQ):

[![](/static/fcp-grill-228.jpg)](https://www.youtube.com/watch?v=i5slV2X6emQ)

You can also listen to the old Podcast Episodes on the [Final Cut Grill website](https://grill.fcp.cafe).

**Editor Toolkit 1.0 for SpliceKit** is out now!

**pratap** writes:

> Editor Toolkit for SpliceKit: 14 new Final Cut Pro plugins 🎬
>
> Small native plugins for Final Cut Pro. Most bring over a Resolve habit that Final Cut doesn't have. Grab all of them, a preset, or just the ones you want.
>
> Download on [GitHub](https://github.com/ishubhampratap/SpliceKit/releases/tag/editor-toolkit-v1.0.0)
> How to install: unzip → right-click Install.command → Open → restart Final Cut Pro
> (macOS asks once since it's from the internet. If there's no Open button: System Settings → Privacy & Security → Open Anyway)
>
> **RAW**
> - RAW Tab: Edit RAW Properties as its own inspector tab
> - RAW Multi: change RAW settings on many selected clips at once
> - RAW Gyro Presets: one-click gyro stabilisation + a strength dial
> - Shortcuts: assign keys to Edit RAW Properties, Toggle Stabilization, Zoom to Fit and more
>
> **Layered timelines (put "lock" in a clip's name)**
> - Grade Lock: grade layers can't be selected by accident
> - Grade Lock Skim: the inspector shows the shot under the grade
> - Paste Below Lock: pasted clips land under your grade layers
> - Topmost Clip Editing: Blade/Copy hit the top visible clip
>
> **Editing**
> - Batch Sync Audio: sync many clips to external audio at once
> - XML Clips: imported XML clips show up in the browser
> - Flip: Flip H/V + Image Orientation in Transform
>
> **Monitoring & workspace**
> - Playback Frame Rate: live FPS + dropped frames in the viewer
> - Workspace Collapse: full-height timeline in a vertical workspace
> - Workspace Fix: stops the custom-workspace crash
>
> Needs an Apple Silicon Mac with SpliceKit already working. Tested on FCP 12.4 / SpliceKit 3.3.9.
> Source + PR on [GitHub](https://github.com/elliotttate/SpliceKit/pull/100).

It's absolutely amazing to see what the editing community is doing with [SpliceKit](https://splicekit.fcp.cafe).

It's actually really interesting - originally I created CommandPost with the intention of building a community and open platform where ANYONE and EVERYONE could enhance Final Cut Pro.

However, aside from David Peterson, no one really ever jumped on-board the CommandPost train. Even though we were using [Lua](https://commandpost.fcp.cafe/developer/lua-overview/), which is SUPER fun and easy to code - the bar was too high, and very few people contributed.

Jump forward to 2026, and still, no one's really contributing to CommandPost. Instead, people are "vibe coding" their own apps that duplicate CommandPost functionality. And because CommandPost is open source, and LLMs have been trained on it's code - it's insanely easy for LLMs to build upon CommandPost's foundations.

Rather than enhancing CommandPost, and fixing bugs, issues and limitations for the CommandPost community - people are just building their own products - and in most cases attempting to sell them and keep them closed source.

SpliceKit on the other hand, is instead fostering what CommandPost always intended to do - video editors, without any real coding experience, are enhancing Final Cut Pro in all kinds of complex, weird and wonderful ways.

SpliceKit has become the open platform, that CommandPost always intended to be, but never really reached.

And CommandPost has kinda gone the opposite direction - it's still open source, but if you download it from the website, you need to have a paid LateNite app installed.

My original idea with this was that if I can generate enough income, I can spend more time on CommandPost, but it hasn't really worked out like that so far.

Ironically, I think if CommandPost to live on, it probably requires a complete re-write in Swift, and actually be closed source.

Although... now that anyone can build anything they want with LLMs - does CommandPost even need to exist?

Certainly interesting times!

[Kollaborate](https://www.kollaborate.tv) has recently had a big update, adding a bunch of transcription features to significantly improve your captioning workflow.

**Neat Video v6.1.4** is out now. It includes:

- New Apple hardware: support for macOS 27 (Golden Gate) and the latest Apple M5 Ultra & M6 GPUs.
- New Versions of Host Applications: support for Avid Media Composer 2026, Premiere Elements 2027, BorisFX Silhouette 2026, and the latest versions of MAGIX, Mistika, and DIAMANT.
- New Quick/Slow processing option for Premiere: Choose on-the-fly processing for faster hardware, or use the render cache when your hardware can't process the project fast enough.
- Improved stability: a fix for a rare render crash on systems with two or more GPUs, plus GUI improvements.

You can learn more on the [Neat Video website](https://www.neatvideo.com).

**Anthony Shorten** writes:

> **Source Cut v1.6 is out, and it's 40% off until 16 Nov**
>
> Source Cut is a small Mac app I built because Final Cut Pro can't batch-export timeline clips with their original camera filenames. Share your timeline to Source Cut and every clip lands as its own file, still named after its camera source. DJI_0042.MOV stays DJI_0042.MOV.
>
> What it does:
> • Works as a share destination right inside Final Cut, or drop a master export plus its FCPXML onto the app
> • Frame-accurate cuts with no re-encode (passthrough from a ProRes master)
> • Or encode every clip to H.264, HEVC or ProRes at 1080p, 4K or original size
> • Keeps the original camera timecode on every clip
> • Handles on the head and tail
> • Renames on export: prefix, suffix, numbering, tokens like {source}, {seq}, {project}, {date}, and saved presets
> • Relink XML, so your timeline reconnects to the cut clips in Final Cut or Resolve
> • CSV manifest with timeline and source timecodes
> • An .srt caption file for each clip, including from Final Cut's Generate Captions
> • Review copies for client dailies
> • Pre-flight check that warns about missing audio or a codec that can't cut cleanly
> • Handles multicam, compound and synced clips, repeated clips (_2), gaps and transitions
> • Everything stays on your Mac: no account, no upload, no subscription
>
> New in 1.6: cleaner names when you add a prefix or suffix, because it now puts the underscore in for you.
>
> It's US$17.99 until 16 Nov (normally US$29.99), and you pay once. Search "Source Cut" on the Mac App Store. Happy to answer questions. The last few releases came straight from editor requests, so tell me what you'd want next.

You can download Source Cut on the [Mac App Store](https://apps.apple.com/app/source-cut/id6779178347).

That's all for today team! Hopefully tomorrow Apple will approve a bunch of our updates.

Onwards & Upwards!

[!button text="Discuss this news item" variant="info"](news/20261110/#discuss-this-page)

---

!!!tip Sponsored
Gyroscope Stabilisation in Final Cut Pro.<br />
[Download Gyroflow Toolbox](https://gyroflowtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

### [4th November 2026](/news/20261104)

...and just like that, it's November. 🤯

Apologies again for the radio silence, and complete lack of posts in October. 😬

Ironically, it's actually been a pretty busy and interesting period for Final Cut Pro editors!

On 29th September, **Final Cut Pro v12.4** was released.

It included the following enhancements and fixes:

- Edit videos with Cinematic mode effects recorded in Final Cut Camera to adjust focus points and depth of field. (Requires macOS 27 Golden Gate.)
- Fixes an issue that could cause a title's font type to revert after being changed.
- Fixes an issue that could cause Final Cut Pro to quit when importing a project created in Final Cut Pro for iPad.
- Fixes an issue that could cause Final Cut Pro to quit unexpectedly when closing a project.
- Fixes an issue that prevented pasting keyframes in the Animation Editor.
- Fixes an issue that could cause multicam angle switches to be delayed when clicking angles in the angle viewer during playback.
- Fixes an issue that caused audio waveforms to take a long time to generate, or fail to generate, in the timeline.
- Fixes an issue that prevented backing up a library to a network volume.

Unfortunately though, soon after release the community started [reporting issues](https://discussions.apple.com/thread/256371421) with exports using the **Voice Isolation** - there's inconsistent and random audio pops/clicks on export.

There's also been [reports](https://discussions.apple.com/thread/256385777) of issues with **SMB shares** on macOS 27 and Final Cut Pro v12.4.

I've installed Final Cut Pro 12.4 on our non-production testing machine, and have been able to reproduce the issues.

As a result, we've stuck with **Final Cut Pro v12.3** on our main editing machines, and hope that Apple will push out a bug fix for this soon.

**Final Cut Pro for iPad v3.4** was also released.

It included the following features and enhancements:

- Edit videos with Cinematic mode effects recorded in Final Cut Camera to adjust focus points and depth of field.
- Focus on your edits with a redesigned Liquid Glass interface that adapts to your content and expands your timeline.

**Improvements and bug fixes:**
- Easily access App Settings and Project Settings from within an open project.
- Adds new menu bar options to delete, duplicate and rename projects.
- Fixes an issue that caused undo and redo to be cleared after using Montage Maker.
- Addresses an issue that prevented the Go to Range Start/End keyboard shortcuts from updating the timecode for media browser clips.
- Improves reliability and accuracy when switching multicam angles.
- Resolves an issue that prevented Final Cut Pro for iPad from controlling a Final Cut Camera angle after it reconnected in a Live Multicam session.
- Fixes an issue that caused audio fade timing to unexpectedly change while modifying multiple clips with different audio fade timings.
- Addresses an issue that caused the microphone permission prompt to not appear when microphone access was disabled in Settings.
- Resolves an issue that caused the keyboard to unexpectedly disappear while using Voice Control to search in the media browser.
- Improves Voice Control accessibility support for navigating and browsing the content browser.
- Improves the VoiceOver accessibility description for the Project Menu button.
- Improves Larger Text and Bold Text accessibility support in the VoiceOver feature.
- Includes stability and performance improvements.

**New keyboard shortcuts:**
- Add Basic Title: `Control-T`
- Add Basic Lower Third: `Control-Shift-T`
- Copy Effects: `Option-Command-C`
- Paste Effects: `Option-Command-V`
- Copy Keyframes: `Option-Shift-C`
- Cut Keyframes: `Option-Shift-X`
- Paste Keyframes: `Option-Shift-V`
- Play Rate .5: `Option-L`
- Play Rate -.5: `Option-J`
- Delete Project: `Command-Delete`
- Duplicate Project: `Command-D`

**Compressor v5.4** was also released.

It includes the following enhancements and fixes:

- Convert regular video with Cinematic mode effects recorded in Final Cut Camera to previous Cinematic mode format. (Requires macOS 27 Golden Gate.)
- Create HEVC MPEG-4 files to upload to social platforms with new export presets, including 10-bit options recommended for HDR content.
- Includes new optimisations for Liquid Glass.
- Improves VoiceOver navigation functionality.
- Improves Voice Control related to Preview controls.
- Fixes an issue where the app would crash when submitting a job that includes a job action.
- Fixes an issue where the app would hang when playing back an image sequence.
- Fixes an issue where job failures occurred when adding chapter markers to longer movies with high frame rates.
- Removes distributed processing functionality.
- Includes stability and performance improvements.

**Motion v6.4** was also released.

It includes the following enhancements and fixes:

- Edit Cinematic mode videos recorded with Final Cut Camera and adjust focus points and depth of field. (Requires macOS 27 Golden Gate.)
- Fixes an issue that could cause Motion to unexpectedly quit after dragging an mTracker 3D Group into a project.
- Fixes an issue that prevented the “Go to App Store” button from opening the App Store when Pixelmator Pro isn’t installed.

**Final Cut Camera v2.4** was also released.

It includes the following features and enhancements:

- Explore a beautiful new design featuring easy-to-access settings, customisable overlays, two-finger tap to put focus on the viewfinder, a tally light to indicate recording, and much more.
- Capture stunning video using the 48MP Fusion Main camera with variable aperture from F1.48 to F4, with aperture priority, shutter priority, and manual modes. (Requires iPhone 18 Pro.)
- Monitor your video with the RGB parade and histogram. (Requires iOS 27.)
- Dial in your exposure with false colour and clipping indicators with threshold settings.
- Nail focus using improved focus peaking with sensitivity control.
- Get Cinematic mode effects from regular video, including support for ProRes and Apple Log, to achieve beautiful bokeh you can adjust in Final Cut Pro. (Requires iPhone 18 Pro.)
- Send a clean video signal using an HDMI-to-SDI converter for broadcast quality streams. (Requires iPhone 17 Pro or later and iOS 27.)
- Set your genlock frame delay to compensate for image artefacts from a recorded display or latency differences between your iPhone and other genlocked cameras. (Requires iPhone 17 Pro or later.)

**Improvements and bug fixes:**
- Easily see your camera settings like aperture, shutter angle, ISO, and more at a glance.
- Tap a camera setting to quickly open the corresponding controls and make adjustments.
- Swipe overlays to minimise them, tap to expand them for more information, or two-finger tap to clear the viewfinder.
- Adds the option to use Shutter Angle for manual exposure setting.
- Adds tint controls for precise white balance adjustments.
- Adds sensitivity and colour settings to focus peaking lines.
- Adds exposure threshold settings to clipping and zebra indicators.
- Fixes an issue that prevented settings from being saved after Final Cut Camera was closed.
- Addresses an issue that prevented Audio Mix from working with Spatial Audio video captured in Final Cut Camera.
- Resolves an issue that prevented Final Cut Pro for iPad from controlling a Final Cut Camera angle after it reconnected in a Live Multicam session.
- Includes stability and performance improvements.

The **FxPlug** SDK wasn't updated - it remains on `v4.3.5`.

The **Workflow Extensions** SDK wasn't updated - it remains on `v1.0.3`.

I'll dig deeper into Final Cut Pro v12.4 over the coming weeks and hopefully share my findings here, as there seems to be quite a few under-the-hood changes.

So that you can get from Final Cut Pro on Mac to iPad, I've finally released **Transfer Toolbox v2.0.0**!

![](/static/transfer-toolbox-v2.png)

You can now export from Final Cut Pro v12.4 (on Mac) to Final Cut Pro v3.4 (on iPad).

You can learn more on the [Transfer Toolbox website](https://transfertoolbox.fcp.cafe).

Of course, Final Cut Pro v12.4 wasn't the big news - Apple also announced the upcoming **Final Cut Pro v13**.

You can read Apple's official press release: [Apple Creator Studio adds powerful new AI features and even more creative tools](https://www.apple.com/au/newsroom/2026/10/apple-creator-studio-adds-powerful-new-ai-features-and-even-more-creative-tools/).

![](/static/acs-fcp-13-01.jpg)

> Final Cut Pro for Mac now includes built-in MotionVFX — an expansive collection of visual effects, plug-ins, transitions, templates, and motion graphics tools — as well as seamless editing in Pixelmator Pro.

Apple bought MotionVFX in March, and everyone's been wondering what they're going to do with it. It seems like a lot, if not most of their products will be included in Apple Creator Studio! 🤯

It seems that the only tools not coming across are **mCaptionsAI** and **mUpscalerAI**.

It's super interesting that Apple has decided to keep the MotionVFX brand alive, and has literally placed a MotionVFX button in the Browser.

> If you are an active subscriber to any of the MotionVFX plans, your workflow stays the same — all tools included in your plan are accessible through mExtension.

![](/static/acs-fcp-13-02.jpg)

> Apple’s curated Content Hub now includes video assets and is available in Final Cut Pro.
> Editors can tap into the Content Hub directly within Final Cut Pro and access a library of Apple-curated stock video, photos, and backgrounds to fill gaps, add polish, or spark new ideas without leaving their workflow.

Given Apple's video production quality is always top notch (just look at the Apple TV screen savers!) - it'll be super interesting to see what video content they include in the new Content Hub.

> Final Cut Pro introduces powerful workflow improvements, including more keyframe easing options for finer animation control

![](/static/acs-fcp-13-03.jpg)

Back in March, we released [Keyframe Toolbox](https://keyframetoolbox.fcp.cafe) into the world, finally adding powerful keyframing tools to Final Cut Pro - and it seems like Apple is now playing catch up.

> 23 new transcription languages, making it easier than ever to caption and search footage

![](/static/acs-fcp-13-04.jpg)

More transcription languages is great news!

> the ability to disconnect clips from the primary storyline to place them anywhere on the timeline

![](/static/acs-fcp-13-05.jpg)

The ability **Disconnect Connected Clips** is a super interesting one - I can't wait to test this out and see if it's actually useful.

One of the most powerful things, and one of the things I love most about Final Cut Pro is the magnetic timeline, so I'll be very curious to see how this feature works.

![](/static/acs-fcp-13-06.jpg)

> Cross-app workflows and visual creation also take a major leap forward in Final Cut Pro. Editors can open any image from their timeline directly in Pixelmator Pro, take advantage of advanced editing tools, and save changes back to the project automatically — no reimporting required. With advanced image generation, users can create stunning images from text descriptions right inside their project, apply quick edits, and adjust visual styles.

Admittedly, I'm not currently a big Pixelmator Pro user - but I really need to dig into it deeper.

Whilst Keynote, Pages, and Numbers all get Model Context Protocol (MCP) support - it seems that Final Cut Pro will have to wait for that - maybe next year.

Overall, whilst not a particularly surprising update - it's a big one, simply because you get all the MotionVFX content as part of your Apple Creator Studio subscription.

Of course, the other big news is **hardware**.

![](/static/mbp-proled-xdr-01.jpg)

You can read Apple's official press release: [Apple unveils groundbreaking MacBook Pro with PROLED XDR Display and Touch for the first time on Mac](https://www.apple.com/au/newsroom/2026/10/apple-unveils-groundbreaking-macbook-pro-with-proled-xdr-display/).

![](/static/mbp-proled-xdr-02.jpg)

Funnily enough, I've been predicted a Mac Touch Screen [since 2009](/blog/mac-hardware-predictions-death-to-the-mouse/)!

I would absolutely LOVE to buy this fully-kitted out MacBook Pro - but oh boy, it's expensive.

![](/static/mbp-proled-xdr-03.png)

I think I'll be stuck with my trusty **2021 16-inch MacBook Pro (M1 Max, 64GB, 8TB SSD)** for a while to come, haha.

In other news, I also updated **CorridorKey by LateNite v2**.

![](/static/corridorkey-by-latenite-v2.png)

It now uses the [CorridorKey 2.0](https://github.com/nikopueringer/CorridorKey2.0/) model, which was designed and trained by Zachary Harris, in direct collaboration with Niko & Corridor Digital.

It brings an Effect directly into Final Cut Pro, as well as a Standalone Editor - optimised for ProRes in and out.

It has been built and optimised for Apple Silicon Mac's - written in Swift & SwiftUI, built around Metal and MLX.

If you're working with ProRes or HEVC, it makes use of Apple Silicon's hardware encoders and decoders.

It uses Apple's Vision Framework to use machine learning to "cut out" any foreground people, to use as a "hint" for CorridorKey. You can also add manual hints.

It's totally free and open source.

You can learn more on the [CorridorKey by LateNite website](https://corridorkeybylatenite.fcp.cafe).

**Jumper v2026.10.25** was also a MASSIVE update. It included:

**🥳 New Features:**
- Timeline search: search the timeline open in Premiere, Resolve, Avid or FCP. Jumper shows how much of the timeline is analyzed, analyzes only the parts the timeline uses, and clicking a visual or speech match moves the playhead there. Visual and speech search supported.
- Drag visual and speech search results onto the Premiere, Resolve, Avid and FCP timeline. Only the matched range is placed.
- Avid: send a clip’s transcript into Media Composer from the Script panel. It shows up in Avid’s Transcript Tool and PhraseFind AI with its language, speakers and word timings.
- Export transcripts as SRT subtitles or Avid SubCap captions, and export many transcripts at once from the Script Editor.
- People: delete a face collection or a single person, jump from a face to the frame it was found in, and choose a profile picture for each named person.
- Search results: select individual visual results so batch actions (Tag, Add to timeline, Add to project, Export subclips, Copy to clipboard) apply only to those.

**🔨 Improvements:**
- Speech Analysis now transcribes every audio track of multi-track files (e.g. MXF and multi-track MOV), and the channel picker lists the channels of every track.
- Choose where exported subclips are saved.
- Choose face grouping when starting an analysis. The new Auto default keeps an existing collection’s grouping.
- Media tab: new “Reload shared analysis” option picks up analysis that teammates added to a shared Analysis folder.
- Search result card settings are saved separately for each editor, and buttons that don’t fit on a card move into a More menu.
- Summary Analysis and AI agents now see named speakers instead of SPEAKER_00-style IDs.
- Summary Analysis now recommends the Large model on every Mac, since Extra large is much slower.
- Faster media table in large libraries, and imports show real progress bars.
- AI agents can read word-level timings of new transcripts, put far less load on NAS Analysis folders while analyzing, and use Bionic as well as LM Studio for local thumbnail descriptions.

**🐞 Bug Fixes:**
- Tag Collections: fixed other collections being deleted when the tag file couldn’t be read (e.g. a NAS timeout) while creating or sharing a collection.
- Shared Analysis folders: a brief NAS hiccup during a search no longer removes clips from everyone’s searches, a Standard-license machine re-analyzing a clip no longer deletes another machine’s analysis, and naming a speaker no longer erases names saved on another machine.
- People: faces found while the collection file is in use on a network share are kept instead of thrown away, and adding files to a collection no longer resets its grouping or drops names.
- Exported subclips of phone, camera and screen-recording footage now start and end exactly where requested, instead of up to several seconds early.
- Transcript PDF exports now show Japanese, Chinese, Korean, Russian, Greek and other non-Latin text.
- Speech model downloads no longer hang on a stalled connection.
- Avid: fixed media import and linking failures.
- Premiere: fixed the panel plugin failing to install in some setups.
- Agent-built timelines: music with embedded album art now lands on audio tracks, and OTIO import/export handles mixed frame rates in Resolve.
- Plus various minor bug fixes!

Being able to drag-and-drop from Jumper to the Final Cut Pro timeline is SUPER cool, and something I've wanted in Jumper from day one.

You can learn more on the [Jumper website](https://getjumper.io/?ref=fcpcafe).

![](/static/immersive-event-2026.jpg)

In other very exciting news, next week I'll be attending Apple's **Create immersive media experiences for spatial computing** event in Cupertino! 🛫

> Throughout the day, you'll hear directly from Apple engineers and designers, and from creators like you. You'll get the latest on visionOS 27 and be among the first to see new tools designed to streamline how you create. Exclusive guest speakers will share the experiences creators are shipping today, and you'll dive into advanced production workflows for Apple Immersive Video. We'll also give you a first look at how to produce Live in Apple Immersive.
> In the afternoon we'll be hosting intimate breakout sessions where you can go deeper on specific technical topics with Apple teams, connect with fellow experienced creators, and get hands-on with advanced workflows and equipment from Apple Immersive technology partners.

You can [apply to attend in person](https://developer.apple.com/events/view/K4R8XALMM3/dashboard) and [apply to watch online](https://developer.apple.com/events/view/7BV2U53325/dashboard).

I'll definitely be posting about it all next week!

In other news...

There's been a million updates to the large collection of [Studio Malibu Berlin apps](https://www.studiomalibu.de/apps/):

- Malibu SyncSlate v0.17.21
- SyncScript Pro v1.2.85
- Malibu Meter v1.31
- MalibuMesh v0.1.128
- MalibuBurn v0.3.63
- Malibu Conform v0.1.11
- MalibuClip v2.6.0
- MalibuDictate v0.10.7

**EMUL8 v3 Film Emulation for Final Cut Pro** is out now!

> The Film Emulation we always wanted. So we built it.
>
> If you're looking for a real Dehancer alternative that doesn't slow your Mac down or break the bank, this is it. We've used Dehancer for years. And yes, the looks are solid. But the performance is terrible. The price? Ridiculous. And half the settings are just useless.
>
> So we built a Film Emulation Plugin for Final Cut Pro that does what matters. Instant results: Cinematic looks with rock-solid color science and the aesthetics of analog film in under 2 minutes.
>
> Blazing fast performance. At a fraction of the cost of Dehancer.
>
> Real-time playback with bloom, halation, chromatic aberration, film grain and beautiful film looks. No lagging sliders. No features you don't use anyway.

You can learn more on the [EMUL8 website](https://cinem8.co/products/film-emulation-for-final-cut-pro-dehancer-alternative).

**PostLab 26.2** is out now, and it's a big update! You can read all about it on the [Hedge blog](https://hedge.co/blog/postlab-26-2).

**Doza Cuts** for Final Cut Pro is now on [FxFactory](https://fxfactory.com/info/dozacuts/)!

There's an interesting read over at Pro Video Coalition: [Desert Palms captured with Blackmagic URSA Cine Immersive](https://www.provideocoalition.com/desert-palms-captured-with-blackmagic-ursa-cine-immersive/).

**Sebastian** from **FidelityFuze** writes:

> I’ve been quiet, but busy. **Since March, I’ve been building the next major version of FidelityFuze.**
> Version 2.8 never really shipped. I ran into some obstacles along the way, and I’m sorry for leaving you waiting.
> What’s coming has grown quite a bit. More on that soon. 🙂
>
> **A little help with footage**
> For testing and new website examples, I’m looking for original 720p or 1080p footage you’re happy for me to use in public before-and-after comparisons and promotional material.
>
> Stock footage hasn’t been a great fit. Most of it is already very clean or over-sharpened, and the 720p downloads are usually downsampled from higher resolutions. I’d like to work with the actual limitations of the original recording.
>
> **What would be useful?**
> Nicely composed shots with fine detail, movement, or real low-light noise would be great. Clean footage is welcome too. 5–20 seconds is enough.
>
> Thank you!

You can jump on the [FCP Cafe Discord](https://ltnt.tv/discord) to chat with Sebastian and follow along with [FidelityFuze](https://www.fidelityfuze.com).

**Erik Lindgren** at **Mira Contents** has released **Cutler**, a Mac app that turns Claude or ChatGPT into an assistant editor for Final Cut Pro.

> **Turn hours of raw footage into an editable Final Cut Pro first cut**
>
> Cutler lets Claude or ChatGPT work through a folder of raw footage the way an assistant editor would. It transcribes everything locally, syncs cameras and separate audio recorders by waveform (no timecode needed), and logs every shot, including soft, dark and shaky takes, from still frames the AI actually looks at.
>
> The AI then writes a paper edit with a reason for every clip and asks about the judgement calls. Cutler delivers it as a normal Final Cut Pro project on your original media, with keyword collections, roles and native multicam. Every FCPXML is checked against Apple's DTD before Final Cut sees it.
>
> Cutler runs inside the Claude or ChatGPT plan you already have, through MCP, so there are no credits or API keys.

It's available now for **€25** (founder price for the first 100 licences) as a one-time purchase with no subscription, with a free 7-day trial. It requires an Apple silicon Mac running macOS 14 or later.

You can learn more on the [Cutler website](https://cutler.miracontents.com).

**Antonio Marogna** at **evrApps** writes:

> EVRApps has released Readback Check 1.0, a free, open-source macOS app. It answers a question that matters to anyone who copies camera cards: **when an offload app verifies a copy, does it actually read the data back from the destination device?**
>
> **Why it matters**
>
> Verification is what crews rely on before formatting a card, and it's the one step nobody sees working.
> Right after writing, macOS may keep recently written data in its file cache, as much as available memory allows. When an app verifies that data, macOS can satisfy the read from memory instead of requesting it from the destination device. In that case, the app checks the data returned from the cache, not necessarily what was actually stored on the destination.
> This is particularly relevant for the files written last, or when an entire card fits within the available cache. Potential problems with a cable, enclosure, card reader or destination drive may therefore go undetected, until the original card has been formatted.
>
> **How it works**
>
> Readback Check never looks inside the offload app and doesn't rely on what its maker says.
> It measures how many bytes each storage device reads and writes while the app copies a folder of generated test files. It then validates its measurements against two reference-copy tests, designed to distinguish cached reads from reads reaching the destination device.
> A guided test takes a few minutes and ends with a plain answer: the copy was read back from the destination device, it wasn't, or it can't be determined on that device.
>
> **Why open source**
>
> EVRApps also makes offload software, evrExpanse. Readback Check grew out of an internal tool we built to test the verification of evrExpanse's offload module.
> Making it open source lets anyone inspect how it measures, run it with any offload app, and check the results for themselves.
> It doesn't rank or grade apps: a result describes one app, on one device, with one set of settings.
>
> **Key facts**
> - Free and open source (GPL-3.0)
> - macOS 14 or later, Apple silicon and Intel; signed and notarized, nothing else to install
> - Works with any offload app
> - No data leaves the Mac

You can learn more on [GitHub](https://github.com/evrApps/ReadbackCheck).

**Jan Weiner** writes:

> We've released tuu, a Mac app for card offloads that ends in Final Cut Pro – maybe something for FCP Cafe's news:
>
> - Copies each card to the main drive and any number of backups at once, reads every file back (XXH3, optionally MD5/SHA/C4) and writes ASC MHL v2.0 and an offload certificate on every drive.
> - Recognizes camera and operator by serial number and sorts cards into a folder template per project.
> - Syncs picture and recorder sound by timecode or waveform and creates an FCPXML with the synced clips – also XML for Premiere Pro and Resolve.
> - 14-day trial with every feature, then tuu Free; subscription $89/year, license $219.

You can learn more on the [tuu website](https://tuuapp.de).

**Alex** at **Praxlane Resources** writes:

> I made Presenter Push after we kept rebuilding the same presenter-and-graphic moves for weekly host videos at our midsize church. We wanted something simpler for staff who aren’t deeply trained in Final Cut Pro.
>
> It’s a native Motion title that moves the presenter aside while a photo or video slides in. There’s a keyframeable push slider, separate zoom and framing controls, and media selectors for each side. It’s $7 once, with no helper app needed. Framing and keyframes are manual; there’s no face tracking.

You can learn more on the [Presenter Push website](https://payhip.com/b/eHcXp).

And that's it for today. I'm sure there's a billion other things I forgot to include from the last month, so I'll try and update FCP Cafe a bit more regularly towards the end of the year!

Onwards & Upwards! Thanks team!

[!button text="Discuss this news item" variant="info"](news/20261104/#discuss-this-page)

---

!!!tip Sponsored
**Keyframe Toolbox brings full keyframe animation graphs to Final Cut Pro.**\
Way beyond simple easing, Keyframe Toolbox offers advanced animation control with support for oscillations, bounces, user presets, linking animation to audio, 360° reframing and now speed ramping. More updates coming soon — [grab it from the Mac App Store now](https://apps.apple.com/app/keyframe-toolbox/id6759331578)!
!!!

---

## September

### [14th September 2026](/news/20260914)

Happy Monday! 👋

**Iain Anderson** has released a new app on FxFactory called **Softbox**.

> **Gently and Selectively Smooth Skin and Sharpen Details**
>
> Softbox lets you target parts of the image by their tones or by their texture. This allows you to smooth midtone areas while sharpening shadows, or smooth areas with moderate texture while preserving fine details. By default, results look natural, but you can turn the settings up if you want a strong “beauty filter” effect.
>
> This is not a simple Gaussian Blur, and you have full control over the strength of the effects. Under the surface, Softbox uses Selective Clarity and Frequency Separation, as well as dedicated detail enhancement and blemish smooth algorithms.
>
> **Smooth Tones** and **Sharpen Tones** use Selective Clarity. This allows tonal ranges in the image to be treated differently, each offering independent Texture and Clarity slider. It's similar to the controls offered in Pixelmator Pro, and goes beyond what’s included in Photoshop or Lightroom.
>
> **Smooth Textures** and **Sharpen Textures** use Frequency Separation. This algorithm, used in high-end retouching, recognizes areas by how much detail they include, allowing you to smooth parts of people’s skin far more selectively and naturally. Smooth Blemishes recognizes small spots and pimples to target them alone, and can be used independently or with one of the other smoothing effects.
>
> **Sharpen Details** is a sharpening algorithm with detail awareness that avoids introducing haloing artifacts. You can use this for final finishing, to re-sharpen a clip you’ve smoothed, or potentially rescue a shot that’s just out of focus.
>
> By default, Softbox affects the entire image, and if you’re planning to smooth skin, we recommend using Final Cut Pro’s new Auto Mask functionality set to Skin, for smoothing, or Skin (Inverted) for most kinds of sharpening . There’s no need to track, and though Auto Mask does increase processing time, it gives excellent results.

You can learn more on [FxFactory](https://fxfactory.com/info/softbox/).

**Vigneswaran Rajkumar** at **The Acharya**, the creator of [Marker Data](https://markerdata.theacharya.co), has released **Production Data**, a lightweight spreadsheet creation application crafted for Final Cut Pro users seeking a straightforward, native way to turn timeline metadata into structured production reports.

It is now available on the Mac App Store for **USD$5.99**, with no subscriptions and no in-app purchases.

You can download and learn more on the [Production Data website](https://productiondata.theacharya.co).

**Wes Plate** at **Automatic Duck** has released a new app called **Watch Import**.

> **Auto-import new media into Final Cut Pro**
> Watch Import watches your media folders and automatically sends new files to Final Cut Pro. Render from After Effects, save a graphic from Photoshop, or drop new tracks into your music folder — they're imported into your library the moment they land, with no dragging and no import dialog.

You can learn more on the [Automatic Duck website](https://automaticduck.com/watch-import/).

**gSplatting v2** is out now. You can learn more on the [GPHYX website](https://www.gphyx.com).

[!button text="Discuss this news item" variant="info"](news/20260914/#discuss-this-page)

---

!!!tip Sponsored
**ScriptStar brings text transcripts to the Final Cut Pro browser.**\
Transcribe in FCP or using one of our free models, then embed your transcripts as named favorites so you can find the right line straight away. You can also export client-friendly timecoded transcripts — [grab it from the Mac App Store now.](https://apps.apple.com/app/scriptstar/id6759045715)!
!!!

---

## August

### [18th August 2026](/news/20260818)

Happy Tuesday! 👋

**BretFX** is celebrating 10 years in the business! HUGE congratulations Bret!

To celebrate this incredible milestone, every BretFX product is just **$10 for the next 10 days**!

You can learn more on the [BretFX website](https://www.bretfx.com).

The **Final Cut Grill** has been releasing a heap of awesome episodes!

Make sure you check out the latest, [The Making of Final Cut Pro at Apple - Colleen Pendergast](https://www.youtube.com/watch?v=XTfoEVg9CPg).

Film editor **Knut Hake** has announced a whole suite of incredible applications to the world - many of which focus on Final Cut Pro improvements.

Knut edited **Blood & Gold** - which has a [great case study on FCP Cafe](/case-studies/blood-and-gold/).

Knut writes:

> 20+ apps. Built by one editor who got tired of missing tools. 🛠️
> Over the past months I built more than 20 Mac and iOS apps — for video editing and post-production, plus a bunch of everyday macOS tools. Built with Claude's help, but to a real quality bar, originally just for myself.

Unlike a lot of vibe-coded apps being released at the moment, all these apps are actually notarised, code-signed and written in Swift.

Fun random fact, the [SyncScript Pro](https://www.knuthake.de/apps/syncscript-pro) icon, created by the amazing [Matthew Skiles](https://matthewskiles.com), features the name of my University film, [SAKOOZ](https://www.youtube.com/watch?v=Wfmk7tLZSw0).

You can learn more on [Knut's website](https://www.knuthake.de/apps).

**Rafael Ludwig** has released **PowerEQ**:

> PowerEQ brings the one-click broadcast-voice engine of EQ Studio to Final Cut Pro, DaVinci Resolve, and Premiere Pro — play a few seconds, press Analyze, and your dialogue is cleaned, EQ-matched, leveled and loudness-targeted in real time. Also runs in Logic and any VST3/AU host.

You can learn more on [Rafael's website](https://rafaelludwig.com/apps/powereqvst/).

There's a bunch of new Final Cut Pro apps hitting the market, but most of them aren't notarised or code-signed (yet?) - so I haven't dug into them deeply yet.

For example:

**WaveXML** by Matt Deguara:

> A free macOS beta that lines Zoom / MixPre / Sound Devices audio up to the cameras, then an FCPXML or FCP7 XML timeline back into Final Cut, Resolve, or Premiere. Local. Full app, no clip limits.

You can learn more on the [WaveXML website](https://wavexml.com).

**AAF Everything** by Jerome Gardie:

> Final Cut Pro writes FCPXML and has no AAF import or export in any version, while the mix runs on AAF. Getting a locked cut to audio post has always needed a third party step. AAF Everything converts between AAF, Premiere Pro XML, FCPXML and FCPXMLD in any direction, in batch, with no editing application in between.

You can learn more on the [AAF Everything website](https://aafeverything.app).

**AAFx**:

> AAFx turns a Final Cut Pro FCPXML file or .fcpxmld bundle into a self-contained AAF: roles become named tracks, every region keeps its source timecode, and the audio travels inside the file.

You can learn more on the [AAFx website](https://aafx.app).

---

**Media Sync Tool v2.1** is out now with the following changes:

- Convert continuity report PDF to CSV for seamless clip logging! Supports ScriptE Editor Logs, Peter Skarratt's templates and other common continuity formats.
- Review the converted CSV, then import it as usual.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/media-sync-tool/id1559556642)

---

**Cut Shelf v1.1.4** is out now with the following changes:

- Improves the behavior or dragging items between shelves. Now dragging between shelves moves the item instead of copying. To copy an item to another shelf, hold down Option.
- If you drag an item to the empty space under your shelves, the app now offers to create a new shelf.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/cut-shelf/id6757250209)

[!button text="Discuss this news item" variant="info"](news/20260818/#discuss-this-page)

---

!!!tip Sponsored
_Advanced Keyframes + Text-based Editing + BRAW + Gyro Stabilisation + Email Comments + iCloud Sharing + MORE!_\
Get all of the **LateNite** Tools on the [Mac App Store](/latenite/#pro-editor-bundles) today!
!!!

---

### [12th August 2026](/news/20260812)

Happy Wednesday! 🥳

Well, July really zipped along, and now it's August already - yikes. This year is really racing ahead.

Apologies for the radio silence, I did intend to post more in the second half of this year, but it hasn't worked out that way yet. Sorry!

It's certainly interesting and crazy times... I'm seeing more and more people jumping on the LLM bandwagon and building apps specifically for video editors, especially for Final Cut Pro editors.

Almost every day I get a new message about a new tool - but most of them are not code-signed or notarised by Apple (a big warning sign if the developer can't afford USD$99/year), a lot of them accidentally bundle their own source code (opps!), and many of them contain clues that someone has just told an LLM to reverse engineer an existing app and just copy it.

I'm also constantly getting screenshots from people showing an LLM referencing my public code or a FCP Cafe post - it's a crazy world, where most visitors to FCP Cafe are machines and not human!

Now that anyone can make anything (with enough time and tokens) - it really opens up a world of possibilities - and I'm starting to see some really cool and innovative products hit the market. But there's also a lot of weird implementations.

Over the coming weeks and months I hope to have some time to really dig into some of these new tools, and explore them in detail for FCP Cafe. Stay tuned.

If you find anything that's really cool and useful, please feel free to share!

In developer news, FxFactory reports:

> Final Cut Pro 12.3, the most recent version available via the Mac App Store, regrettably includes a regression that affects all third-party plugins that perform frame-by-frame video analysis.

You can read more on the [FxFactory blog](https://fxfactory.com/news/finalcutpro-12.3-regression/).

Catching up on my own tools, **CommandPost v2.1.0** is finally out!

This release includes the following bug fixes:

- Fixed applying Effects & Transitions in Final Cut Pro v12.3. As of Final Cut Pro v12.3 you can no longer use the Accessibility API to programatically change the Search textboxes - annoyingly, they are now all read only. As a workaround we now have to use the Pasteboard to paste in the required text to trigger a search. Thanks to EVERYONE who reported this issue!
- Fixed the **Save Timeline Index to CSV** action for Final Cut Pro v12.3. Thanks to EVERYONE who reported this issue!
- Fixed a bug where the Effects actions could fail to load if there's a Motion Template with an invalid Property List file. Thanks for reporting freppair!
- Fixed menubar actions when using the Final Cut Pro v11 free trial. Thanks for reporting CharlesTeton!

You can download and learn more on the [CommandPost website](https://commandpost.fcp.cafe).

There were quite a few under-the-hood changes in terms of the Accessibility API for Final Cut Pro v12.3, so there may be other bugs that still need to be addressed - please let us know if you run into any issues with CommandPost!

**Keyframe Toolbox v1.5.0 (Build 57)** is also out now, with some great additions.

**🔨 Improvements:**
- **Audio can now be imported into keyframe graphs**.
  - To animate a parameter along to an audio track, you’ll need an audio file from the same part of your timeline as the clip you’re animating with Keyframe Toolbox. The audio file needs to be the same length as the clip to which Keyframe Toolbox has been applied. If you don’t have the audio file already, an easy way to create this file is to:
  1. Press R, to select the **Range Selection tool**.
  2. **Click the clip you plan to animate**, to select it as a range.
  3. Choose **File > Share > Export File (⌘E)** and save an **audio-only file** as a WAV.
  - In Keyframe Toolbox, choose the parameter you want to animate, such as Scale, click the graph menu, then choose **Import Audio as Graph**.
  - After processing, controls appear below the graph:
    - **Upper limit** — the highest value produced.
    - **Lower limit** — the lowest value produced.
    - **Bend** — to smooth the transition between keyframes. This will not be visible with shorter clips, where one keyframe will be added for each video frame, but can be important for longer clips.
    - **Number of keyframes** — lower numbers are faster to work with, but less precise. The maximum value is 1000, and it’s recommended to limit the duration of audio to about 5 minutes.
    - **Lower Frequency** — the lowest frequency recognised.
    - **Upper Frequency** — the highest frequency recognised.
  - **Control the lower and upper frequency values** to reveal specific instruments or sounds from your exported file.
  - **Important**: the Upper and Lower limit of the audio controls are set beyond the Upper and Lower limits of the graph, the audio graph will be clipped. This allows you to remove quieter parts of the graph by setting the audio lower limit to a lower value than the graph’s lower limit.
  - As with the presets, the controls disappear if you move a keyframe manually.

- **Optional Scale X and Scale Y graphs have been added.**  Thanks for requesting, yoggypap and many others!
  - If you wish, enable "Scale X" and/or "Scale Y" graphs in Settings.
  - You can use any combination of Scale, Scale X and Scale Y that you wish.

- **Velocity graphs have been added.**  Thanks for requesting, Alex Lindsay!
  - Enable "Velocity" in Settings to show a velocity graph behind each keyframe graph, instead of the default grid lines.
  - The Velocity graph shows change in speed, is scaled automatically to fill the space available, and cannot be edited directly.

 - **Numeric editing for all below-graph controls and limits**, including the new Import Audio to Graph feature.
   - Double-click any value or limit, then type a number, or use up+down arrows to change values by 1. Add Shift for ±10, Option for ±100.

 - **Opacity can optionally fade to black**. This helps to avoid strange results when applying some third-party filters after Keyframe Toolbox is set to a low opacity. Note that this can also be an issue with FCP’s built-in opacity controls.

**🐞 Bug Fixes:**
- The Fit button to the right of the graph now expands to show handles on all keyframes.

You can download and learn more on the [Keyframe Toolbox website](https://keyframetoolbox.fcp.cafe).

**ScriptStar v1.6.1 (Build 35)** is also out now, with the following changes:

**🔨 Improvements:**
- The transcription language can now be explicitly set when using Whisper.
  - When using the Whisper model for transcription, it's now possible to manually choose the language. This can help if the wrong language is chosen automatically. Note that Parakeet always auto-detects the transcription language.

**🐞 Bug Fixes:**
- The Options panel could sometimes obscure other parts of the user interface.
- The way in which we combine multiple audio channels before transcription has been improved; this should make quiet transcriptions with multi-channel audio files more reliable.
- In some circumstances, digits (0-9) weren't always separated correctly from the neighbouring word; this has been fixed.

You can download and learn more on the [ScriptStar website](https://scriptstar.fcp.cafe).

There's also some new interesting tools to explore such as, **CoreTrim**, by Tony Black, who also created [FontAudition](https://edit-tools.com/fontaudition.html).

> CoreTrim is a Workflow Extension that exports a Final Cut Pro project with only the media the timeline actually uses, trimmed by stream copy with no re-encoding, and relinked so it imports back into Final Cut identically. Every source must prove it can be trimmed flawlessly before CoreTrim commits to a method, and the finished archive — media and project file alike — is verified again before it ships. Originals are never touched, anything that can't be proven safe is copied in full, and every export includes a report of exactly what was done. Multicam projects can keep all angles or be checkerboarded down to the shots in the cut.

![](/static/coretrim-plan-view.png)

You can download now on the [Mac App Store](https://apps.apple.com/app/coretrim/id6759543723) and learn more on the [CoreTrim website](https://edit-tools.com/coretrim.html).

**Footage Manager** also looks really interesting.

> Reconnect missing Final Cut Pro media
> Analyze libraries, find media across SSDs and NAS, then repair or move it in one flow.

You can learn more on the Footage Manager [website](https://footagemanager.com/en/).

**Metaman** also looks very useful, for anyone who's ever used [Wave Agent](https://www.sounddevices.com/product/wave-agent-software/):

> **Metaman** is the Metadata Manager built into Aurista, also available as a standalone free tool for everyone. It is a modern replacement for Wave Agent, which has grown long in the tooth. Open WAV files, edit scene, take, tape, notes, track names, circled / wild, and timecode, then save back into the files. Generate custom Sound Reports with your company, crew, and logo (PDF / CSV / ALE).
>
> - Drag-and-drop or open multiple WAVs
> - Edit production metadata and track names
> - Write changes back to BWF / iXML
> - Play any file from the list with a graphical track mixer
> - Live playback timecode (23.976 / 29.97 DF & NDF / 24 / 25 / 30 / 59.94)
> - Generate custom Sound Reports (PDF / CSV / ALE) with company, crew, and logo

You can download and learn more on the [Metaman website](https://aurista.net/utilities.html).

**Final Crack Pro** allows you to convert FCP7 projects into FCPXML, which is fun!

It looks like it's entirely vibe-coded, and is a mixture of Python scripts and a web browser UI, so tread with care - but it's cool to see people building these kinds of crazy open-source projects.

You can learn more on [GitHub](https://github.com/davidarice/final-crack-pro).

**Custom Title Path** is now available on [FxFactory](https://fxfactory.com/info/customtitlepath/) which is worth testing out!

Thanks team!

---

**Sync-N-Link X v1.3.9** is out now with the following change:

- Bug fix for audio offset when creating multicam clips

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/sync-n-link-x/id517599985).

---

**MC Auto Cut v1.0.10** is out now with the following changes:

- Adds a feature to create sample audio files and bundle them with diagnostic logs for users who want to share their results with us so we can improve the algorithm
- Now warns user when their mutliple audio tracks have the same content, which is a problem if you want to have per-speaker automatic editing which needs individual and different audio angles for each speaker

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/mc-auto-cut/id6761138330).

---

**FontAudition WFE v2.0.2** is out now with the following changes:

- Much faster view switching: Universal View and Font Families View now swap instantly, even with thousands of fonts installed. Hiding fonts, starring, and collections respond faster too, and the font grid now updates automatically when you install or remove fonts. And collection export is all new: it now saves a styled specimen page showing every font in your collection - shareable with anyone, even if they don't have the fonts installed. Plus: an easier way to show hidden fonts (right-click the grid), a confirmation before deleting a collection, and style filtering that now recognizes many more fonts - in collections too.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/fontaudition-wfe/id1554676357).

---

**Cut Shelf v1.1.3** is out now with the following changes:

- Tooltips now show full clip name when the name is truncated in the shelf

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/cut-shelf/id6757250209)

---

**EDL-X v2.15** is out now with the following changes:

- Updated to process FCP XML Version 1.14

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/edl-x/id539666579)

---

**Creator's Best Friend v1.3.9** is out now with the following changes:

- Bug fix for a workflow extension crash

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/creators-best-friend/id1524172135)

---

**ScriptBlade v2.0.4** is out now with the following changes:

- Improved FCPXML export reliability for synchronized clips.
- Fixed an issue where Break Apart Clip Items could create excessively long gaps in Ripple timelines.
- Improved preservation of synchronized camera and audio tracks.
- General stability improvements.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/scriptblade/id6758888024).

---

**captionTranslator v1.0.7** is out now with the following changes:

- New feature: translates Subtitles in your project
- Bug fix for translating to multiple languages

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/captiontranslator/id6737919696).

---

**SendToX v1.2.10** is out now with the following changes:

- Bug fix for identifying the installed Final Cut Pro's bundle ID

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/sendtox/id496926258)

---

**X2Pro v5.0.53** is out now with the following changes:

- Handle graphics files in projects.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/x2pro5/id6467014654)

---

**Media Sync Tool v2.0.2** is out now with the following changes:

- Improved shooting-day grouping — numbered folders and unconventional layouts now sync correctly.
- "Convert Scene metadata to keywords" option no longer requires Clip Logging to be enabled.
- Fixed sync skipping sound clips with a surround channel layout.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/media-sync-tool/id1559556642)

[!button text="Discuss this news item" variant="info"](news/20260812/#discuss-this-page)

---

!!!tip Sponsored
The **Final Cut Bro's Pro Zooms 5** completely changes the way you zoom in Final Cut Pro... _forever!_
[Download a free trial today!](https://fcbplugins.com?af=af6b2441744bfbb)
!!!

---

## July

### [2nd July 2026](/news/20260702)

Happy July! 🥳

Yesterday was a big day for Apple with updates across their **Apple Creator Studio** suite of products.

The [official press release](https://www.apple.com/au/newsroom/2026/06/apple-creator-studio-gets-smarter-faster-and-more-connected/) explains:

> **Apple Creator Studio gets smarter, faster and more connected** \
> Updates bring new integrations with Pixelmator Pro across Final Cut Pro, Keynote, Pages and Numbers; even more intelligent tools in Final Cut Pro; the ability to generate shapes to further customise a project; and a new Producer Project in Logic Pro

Given there's so many talented creators that get early access to the Final Cut Pro update prior to launch, I didn't bother to rush out a post yesterday, but instead spent the day cutting on Final Cut Pro 12.3 on a real-world job to see how it goes.

Good news - it was rock solid, I didn't run across any issues, and actually used a bunch of the new features, such as **Detect Edits**, and the new **Super Highlights** control in the Color Adjustments effect.

However, as there are user interface changes, and an updated **FxPlug v4.3.5 SDK**, developers may have to make changes to make 3rd party plugins work correctly with the update - for example, I need to make some changes to [CommandPost](https://commandpost.fcp.cafe) for certain features.

Despite the new features, there's no update to FCPXML - it's still on **FCPXML v1.14**. There's also no changes to the Workflow Extensions SDK.

This release is great one. It has a bunch of incredibly useful features, yet it doesn't bloat the user interface, or complicated things - it's just a bunch of incremental improvements that simply make Final Cut Pro better.

Interestingly, it seems like the Vision Pro team is working very closely with the Compressor team, as there's lot of bugs fixes and enhancements for Immersive workflows.

I'll post more about the Final Cut Pro update over the coming weeks, as I really put it through it's paces.

In the meantime...

**Iain Anderson** wrote a great [blog post on ProVideo Coalition](https://www.provideocoalition.com/surprise-its-final-cut-pro-12-3/) about the Final Cut Pro update.

In terms of YouTube videos talking about the update, you can't go past:

- [Ripple Training](https://www.youtube.com/watch?v=aQck6TQf1wQ)
- [POST-PROfessionals](https://www.youtube.com/watch?v=fVhRqFopgq0)
- [Dylan Bates (The Final Cut Bro)](https://www.youtube.com/watch?v=r1vZW_zmQ3I)
- [Matthew O’Brien](https://www.youtube.com/watch?v=ZdRCpTGYGm4)

**Alex "4D" Gollner** also wrote a [blog post on his website](https://alex4d.com/apple-creator-studio/item/final-cut-pro-12-3-and-summer-apple-creator-studio-updates) with links to many articles and videos.

The official release notes state:

**Final Cut Pro v12.3** includes these features, enhancements, and fixes:

**Powerful intelligence features:**
- Use Generate Captions to quickly add subtitles and easily customize their look to create accessible, ready-to-share content for social media and video platforms. (Requires a Mac with Apple silicon, available in U.S. English only).
- Isolate recognized objects with Auto Mask to effortlessly color correct or enhance your video, eliminating the need for manual tracking.
- Match your video's color across different cameras, lighting conditions, and cinematic styles with the all-new Match Color tool, unifying the look of your timeline.
- Analyze any rendered video with Edit Detection to reveal its shot changes and automatically split it into separate clips with just a click.

**Workflow Enhancements:**
- Accurately fine-tune your edits with a persistent two-up display that stays locked in view while you're trimming in the timeline using keyboard shortcuts or with the Precision Editor.
- Send any frame directly to Pixelmator Pro with one click, streamlining your workflow for custom thumbnails and social media graphics.
- Instantly swap clip positions in the primary storyline with a new keyboard shortcut for faster editing.
- Easily copy and paste complex edits across timelines with a new option to select a primary storyline clip and all its connected media simultaneously.
- Proxy media is now generated using HEVC instead of H.264, for improved compression efficiency and HDR support.
- Background rendering is now set to Off by default.
- Easily convert existing closed captions to subtitles.
- Quickly select all subtitles with a single command.
- Adjust the position, rotation, scale, alignment, and other parameters for multiple selected subtitles at once from the inspector.

**Bug fixes:**
- Fixes an issue that could cause segmented RAW media files to not open if the original media was copied into the library first.
- Fixes an issue that caused mixed photo and video assets recorded in a different time zone to be sorted incorrectly by creation date in the browser.
- Fixes an issue that could cause Final Cut Pro to quit when exporting more than one project using the Export File preset.
- Fixes an issue that could cause a damaged library alert to appear.
- Fixes an issue that caused proxies generated from Canon Log and other log-encoded formats to have a noticeable color tint.

**Compressor v5.3** includes the following enhancements and fixes:

- View immersive, temporal, and dynamic metadata before encoding with the new immersive metadata viewer.
- Encode 180º video to view on Apple Vision Pro with 180º Apple Projected Media Profile (APMP) support.
- Preview stereoscopic video with a new anaglyph view option
- Added a 5.1 AAC audio option to Apple Device export settings.
- Added support for data rate limits when encoding to HEVC with Apple silicon devices.
- Added support for transcoding immersive sources without WAV file to Apple Immersive outputs.
- Fixes an issue where changes to the camera log menu in the inspector could not be undone.
- Fixes an issue where changing field order, colorspace, or start timecode on a source file incorrectly reset the spatial metadata.
- Fixes an issue where dragging certain files from Photos into Compressor resulted in an unusable job with an erroneous "A media extension is missing or turned off" message.
- Fixes a crash that occurred when previewing a setting applied to a job whose source file was previously missing but had since become available.
- Includes stability and performance improvements.

**Motion v6.3** includes the following features, enhancements, and fixes:

- Import SVG files that scale to any size and keep graphics razor-sharp at any resolution.
- Take command of your timeline with intuitive new controls that let you instantly stagger, cascade, or reverse clips to build complex animations in seconds.
- Work faster and stay focused with performance updates that keep your workflow fluid and responsive.
- Fixes an issue where 3D Motion templates appeared flat in Final Cut Pro.
- Fixes a crash that could occur when adjusting Object Tracker regions.
- Fixes a crash related to shape onscreen controls during playback.
- Fixes a crash that could occur when using the Keyer's color selection control in the inspector.
- Fixes an issue where changes made to keyframe timing for third-party FxPlug effects in the timeline were lost when the project was closed.
- Fixes a regression where high-value keyframes were cropped at the top edge of the Keyframe Editor.
- Fixes an issue where saving a project in a vertical snapshot would offset the anchor point of a title background by 1 pixel with each save.
- Fixes an issue where dragging to select vertices on a Bezier Mask did not work.
- Fixes an issue where 3D text and particle emitters occasionally used the wrong texture media during playback.
- Fixes an issue where some color correction filters rendered visibly brighter on macOS 26 than on previous releases.
- Includes additional stability and performance improvements.

**FxPlug v4.3.5** contains the following changes:

- Improved stability and reliability.
- FxPlug SDK requires macOS 13.0 (Ventura) or later.
- Fixed a crash when the user deletes a plugin during analysis.
- Fixed a crash in the parameter handler due to an assertion failure.
- Fixed an issue with FxRemoteTiming where plugin was retrieving the incorrect value for start time of the input.
- Fixed a crash in setStateForPlugIn caused by a lifetime issue with the mutex.
- Fixed an issue where FxPlugs could render incorrectly after the length of the MotionEffect is changed by the user when resizing the clip, title, transition, or generator in the timeline.
- Fixed a potential hang when cancelling an analysis.
- Fixed a texture resolution discrepancy between FCP 12 and FCP 11.1.1 where frames were larger than expected.
- Added a new method to FxTimingAPI that allows plug-ins to detect whether the timeline is using drop-frame or non-drop-frame timecode.
- Fixed an issue where drop zones feeding auxiliary images to FxPlugs always used the first frame regardless of the selected frame.
- Fixed a crash in Final Cut Pro related to nested parameter change handling.
- Improved responsiveness of FxPlug on-screen controls in Final Cut Pro 12.

In other news, **ScriptStar v1.6.0 (Build 31)** is out now with the following improvements:

**🔨 Improvements:**
- **File-based transcription**
 - If you drag one or more audio or video files from the Finder (not FCP) to the ScriptStar window, they will be locally transcribed using your chosen model. This lets you create a transcription (PDF/DOC/CSV) or SRT for any file, including output from FCP or any other app.
 - ScriptStar can now be used as a transcription tool without Final Cut Pro.

- **Length limits**
 - You can define the maximum number of characters or words in ScriptStar's output.
 - This applies to transcripts sent back to FCP as Named Favorites (or Notes on Keywords) as well as the limits for SRTs.
 - Controlling the  maximum number of characters or words in each line sent back to FCP allows you to control their width, making it easier to work with a smaller Browser.
  - Please note, because each line of dialogue must be separated from the next by at least one frame, we advise keeping this value above 80 characters to avoid too many discontinuities.
 - Controlling the maximum number of characters or words in an SRT caption file can be set as low as one word per caption.
 -   This allows you to make sure your captions aren’t too long to be read, and also to use tools that convert FCP captions or SRT files to burned-in word-by-word captions.

You can download and learn more on the [ScriptStar website](https://scriptstar.fcp.cafe).

Thanks team!

---

**FCP Library Cleaner v0.8.2** is out now with the following changes:

- External Drives: Fixed an issue that prevented libraries from being cleaned properly on exFAT external hard drives.
- Responsiveness: Reduced UI freezes during slow file operations by improving how background tasks are handled.
- File Operations: Refactored internal I/O handling to improve robustness, performance, and error handling across the app.
- Missing Files: Stopped reporting missing files that are not relevant.
- User Interface: Added small interface improvements, including additional tooltips and loading indicators.
- Translations: Added Italian and Vietnamese translations to make the app accessible to more users.
- Translations: Fixed an issue where unsupported languages could display German instead of English.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/fcp-library-cleaner/id6499542720).

---

**Media Sync Tool v2.0** is out now with the following changes:

- Meet the ground-up reinvention of Media Sync Tool!
- A brand-new interface, a sync engine rebuilt from scratch, and the biggest addition yet — automatic clip logging.
- Log clips automatically — import the script supervisor's continuity report (CSV) and skip manual data entry entirely.
- A rebuilt sync engine - faster, more reliable, and overlapping timecode now resolves itself automatically.
- A fresh new look — a Liquid Glass redesign that feels right at home on your Mac.
- More control over your sync - MOS, wildtracks, and unmatched takes, each under their own keyword.
- Automatic iXML track naming - your boom, lavs, and mix come in as named audio subroles, no relabeling by hand.
- And hundreds of bug fixes — no more hiccups, no more workarounds.
- Thanks for syncing with us.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/media-sync-tool/id1559556642).

[!button text="Discuss this news item" variant="info"](news/20260702/#discuss-this-page)

---

!!!tip Sponsored
_Tight. Terse. Terrific. Bim. Bam. Boom._ – Cut/daily reader<br />
Post Production insight delivered to your inbox.<br />
Sign up for **free** at [Cut/daily.com](https://www.cut-daily.com)
!!!

---

## June

### [28th June 2026](/news/20260628)

Happy Sunday! 🥳

And just like that... a month completely disappeared, and now it's nearly the middle of the year. 🤯

My sincerest apologies for the radio silence over the last month and a bit!

I had a few interstate work trips, some crazy busy periods, and just general life chaos, so the month got away from me. Sorry team!

As July rapidly approaches, I'll try go back to more regular posting over the coming days and weeks.

To bring you up to speed...

We have a new **Developer Case Study** on the website about [First Rush](/developer-case-studies/first-rush)! Thanks heaps Jinkyu!

**BRAW Toolbox v3.1.4** is out now with the following improvements:

**🔨 Improvements:**
- We've made some changes to how "Better Performance" mode works for the Media Extension in Final Cut Pro which improves quality and performance in some cases. Thanks for your help and support Final Cut Pro team!

You can download and learn more on the [BRAW Toolbox website](https://brawtoolbox.fcp.cafe).

The feedback from the BRAW Toolbox Media Extension has been really great - people love that you can now just drag-and-drop BRAW files directly into Final Cut Pro, and treat them like regular QuickTime files.

Over the coming weeks and months, I'm going to continue to work on some Immersive improvements to BRAW Toolbox - stay tuned!

**Keyframe Toolbox v1.4.0 (Build 55)** is also out now with the following changes:

**🔨 Improvements:**
- **Keyframe Toolbox 360 Reframe** has been added. Thanks for requesting, many people! Please read and follow the Quick Start instructions in the effect or shown below before using it.
  - To reframe 360° footage, you'll apply the new, dedicated effect: **Keyframe Toolbox 360 Reframe**. If you don't see it, please run the Keyframe Toolbox app, then restart FCP.

  - **QUICK START INSTRUCTIONS** — to work correctly, this effect needs to sidestep FCP's native 360° processing. To get started:
    1. Using your camera manufacturer's tools, process your original 360° camera footage into equirectangular (panoramic) format.
    2. Import the equirectangular clips into FCP, then select them in the Browser.
    3. In the Info Inspector, set the *Projection Mode* to *Rectangular* (not Equirectangular).
    4. Add your 360° clips to a regular (not 360º) timeline and set *Spatial Conform* to *Fill*.
    5. Add the Keyframe Toolbox 360 Reframe effect to your 360° timeline clips.

  - Standard Keyframe Toolbox graph controls can be used with a new set of properties, including Pan, Tilt, Field of View and Roll. Additionally, Opacity, Distortion and Blur can be added in Settings.
  - A new Projection button at the top switches between five ways to reframe your footage:
    - **Rectilinear** will never curve a straight line, but allows Field of View up to 180°.
    - **Wide/Panini** is a cylindrical view that allows a Field of View up to 220°.
    - **Fisheye** allows more distortion around the edges of frame, and allows a Field of View up to 360°.
    - **Stereographic** is the default projection, and it allows smooth transitions between a normal Field of View and (if Pan is adjusted down) a Tiny Planet-style view.
    - **Tiny Planet** is a stereographic projection with a Tilt and Field of View offset to make it easier to achieve this effect — it defaults to looking down, with a wider FOV.
    - In each Projection, Field of View is interpreted slightly differently, and each has different Distortion parameters behind the scenes too.
   - To animate smoothly between perspectives, choosing the Stereographic projection and recording keyframes on the Field of View property is usually enough. However, if you want more control, consider also animating the Distortion parameter. This graph is disabled by default, but can be enabled in Settings.

 - **New keyframes now maintain existing curves more closely**.
   - Previously, newly added keyframes defaulted to linear, unless Command was held. Now, if the new keyframe is along a curve, it will be created with handles that maintain that curve.
   - While creating a new keyframe in the OSC, you can still hold Command or Option to force new flat handles to be created.
   - If you want a linear keyframe, it's still easy to Command- or Option-click on a keyframe to remove its handles.

- **The Keyframe Toolbox effect now uses a more flexible height**.
  - The Inspector will always maintain enough space for all visible graphs to be shown at standard size.
  - Graphs can still be minimized to make more room for larger graphs, but minimized graphs will be returned to standard size next time the effect is loaded. If any graphs are expanded, they will remain expanded.
  - To force the Inspector to update, simply select any other clip, then reselect a clip with Keyframe Toolbox.
  - In some rare situations, when most graphs were hidden and are then all made visible at once, there may not be enough space to show the header and the graphs in the limited space available. This is temporary. Simply select any other clip, then reselect the clip you want to work on, and the Inspector will return to normal.

**🐞 Bug Fixes:**
- An issue with incorrect Position values being shown in Better Performance mode has been fixed.
- Linking keyframes is now more reliable and resilient.
- Previous/next keyframe buttons in the OSC are more reliable.
- Keyframes now light up (when the playhead is over them) more reliably.
- Performance improvements have been made to the regular Keyframe Toolbox effect. If you ever experienced a delay when loading a timeline with multiple instances of Keyframe Toolbox, this has now been improved.
- Potential issues with very large images have been resolved. Note that Keyframe Toolbox is now limited to images no larger than 8500px across.

This is a big update! You can download and learn more on the [Keyframe Toolbox website](https://keyframetoolbox.fcp.cafe).

You can also watch **Iain Anderson** talk about Keyframe Toolbox on [Final Cut Grill](https://www.youtube.com/watch?v=u2csDy7tnwk):

[![](/static/iain-anderson-fcp-grill.jpg)](https://www.youtube.com/watch?v=u2csDy7tnwk)

In **Jumper** news, the team has also been working on a big update, that's nearly ready to launch!

![](/static/jumper-june-update.png)

Max writes on the Jumper Discord:

> We have a pretty big update we're about to release, which includes some much requested features like:
>
> - **Adding custom tags:** ability to create add custom tags to search results segments or whole clips, and use them in searches, e.g. combining them with people search and regular visual searches. Tags exist as personal or shared "Tag Collections". They have support for commenting on individual items, adding color markers, sorting, searching, etc.
> - Everyone using the same analysis folder on a team has access to the shared Tag Collections inside it, and can modify them by adding comments, markers, new clips, etc.
> - Personal tag collections are user-only, and can probably be used as a kind of "bookmarks" or an ephemeral "working area"?
>
> - Ability to specify one or several audio channels for transcription (if mulitple channels, we do a "smart merge" to de-duplicate).
> This is something many have requested, and something that I don't believe any of the transcriptions in e.g. Premiere, FCP, or Resolve support?
>
> - Added **speaker detection**, automatic speaker detection and the ability to name speakers in order to do speech search filtered to only things spoken by a specific person.
> Either auto-detect speaker count, or if you already know how many speakers there are, specify it in the transcription options for increased accuracy.
>
> - Added new **improved speech-to-text models**. This includes single-language fine-tuned models for:
>  - Japanese, state-of-the-art
>  - Swedish, state-of-the-art (shoutout my fellow alumni at Linköping University)
>  - Moroccan Arabic (Darija), state-of-the-art (shoutout @Youssef Toufik)
> - New model types coming in two sizes (faster vs more accurate) for: Chinese (with 20+ dialects support), Arabic, Hindi, Cantonese, Korean, Thai, Vietnamese, Filipino, Russian etc..
> - Faster analysis on all other languages on Windows with Nvidia GPUs

If you would like to test out this upcoming release, the best way to chat to the Jumper team is on their [Discord](https://discord.getjumper.io).

You can download a free trial of Jumper and learn more on the [Jumper website](https://getjumper.io/?ref=fcpcafe).

In other news...

**Dylan Bates (aka The Final Cut Bro)** has released an awesome new product called **DropHawk Pro** into the world.

You can try DropHawk Pro for free for 14 days, and it's also currently on sale, so now's a [great time to buy](https://fcbplugins.com/b/drophawkpro)!

You can watch the promo video on [YouTube](https://www.youtube.com/watch?v=0UtDuvGeoLA):

[![](/static/drophawk-pro-youtube.jpg)](https://www.youtube.com/watch?v=0UtDuvGeoLA)

You can buy and learn more on [Dylan's website](https://fcbplugins.com/b/drophawkpro) - there's currently lots of discounts and sales on the site, so it's worth checking out!

Whilst CommandPost has had Watch Folder support for years, it was never really a popular feature, and it was implemented fairly poorly.

There was a handful of people that loved and used CommandPost's Watch Folder support in some very bespoke and niche workflows, but for most users it was buggy and unreliable - so it never really took off.

Lots of tricks and techniques we use in other areas of CommandPost (and in our other paid products) never made it into the Watch Folder feature, so it was kinda just left dormant.

DropHawk Pro on the other hand is a super clean, slick and easy-to-use menubar application, that just works. It's simple - but powerful, and we highly recommend you take it for a test run!

Earlier in the month, Dylan also did a [YouTube video](https://www.youtube.com/watch?v=C0uK9dphNp0) on **SilenceScout**:

[![](/static/silencescout.jpg)](https://www.youtube.com/watch?v=C0uK9dphNp0)

The website reads:

> **Find and Remove Silence in Final Cut Pro and DaVinci Resolve Without Ever Leaving your Timeline.**
>
> SilenceScout is a silence and freeze-frame detection plugin for Final Cut Pro and DaVinci Resolve. Apply it to any clip, dial in the threshold and minimum duration, and click Process — your timeline is restructured automatically. No external app. No FCPXML or EDL export/import dance. Never leave your NLE. One license covers both Final Cut Pro and DaVinci Resolve.
>
> Other tools require you to leave your NLE, import media into a separate app, configure, process, export FCPXML or EDL, switch back, and import. That's too many steps across multiple apps, and you have to repeat it if you switch NLEs. SilenceScout does it all without ever leaving your timeline. In DaVinci Resolve, it also offers a live waveform preview — a visual feedback loop that standalone tools structurally cannot offer.

You can purchase and learn more on [FxFactory](https://fxfactory.com/info/silencescout/).

Dylan also appeared on **Final Cut Grill**, which you can watch on [YouTube](https://www.youtube.com/watch?v=-YYFQwgbVVs):

[![](/static/fcg-205.jpg)](https://www.youtube.com/watch?v=-YYFQwgbVVs)

Speaking of which, since I last posted on FCP Cafe, there's actually been quite a few **Final Cut Grill** episodes absolutely worth checking out!

[![](/static/fcg-204.jpg)](https://www.youtube.com/watch?v=-lN_lZf1sAU)

[![](/static/fcg-206.jpg)](https://www.youtube.com/watch?v=y44xQ-Mu-IU)

[![](/static/fcg-207.jpg)](https://www.youtube.com/watch?v=0yby9PPqWOA)

[![](/static/fcg-209.jpg)](https://www.youtube.com/watch?v=EFa05zW-M30)

[![](/static/fcg-210.jpg)](https://www.youtube.com/watch?v=jBN7x0WUkMU)

**Richard Taylor** recently recorded a live stream celebrating Final Cut Pro's birthday with Gabriel, Bill, Philip, Richard, Cirina and Brad.

You can watch on [YouTube](https://www.youtube.com/watch?v=MdOfWGDyLbM):

[![](/static/final-cut-tv-birthday.jpg)](https://www.youtube.com/watch?v=MdOfWGDyLbM)

---

**Sequence Shortener v1.0.3** is out now with the following changes:

- Stability improvements and cleaner Final Cut Pro imports

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/sequence-shortener/id6757253020).

---

**captionTranslator v1.0.6** is out now with the following changes:

- **New feature:** disable the Go button after clicking it

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/captiontranslator/id6737919696).

---

**MC Auto Cut v1.0.9** is out now with the following changes:

- Fixes a problem parsing a live Multicam from Final Cut Pro for iPad

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/mc-auto-cut/id6761138330).

---

**Captionator for Final Cut v2.2.1** is out now with the following changes:

- Multi-languages always assumed English, but it is now fixed to work correctly

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/captionator-for-final-cut/id1627843786).

---

**Creator's Best Friend v1.3.8** is out now with the following changes:

- Bug fix for a workflow extension crash

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/creators-best-friend/id1524172135).

---

**FinalCap Ultimate v1.3** is out now with the following changes:

- New Frutiger Metro based UI
- Use Compound Clips to upload audio straight from Final Cut Pro
- Save Presets for faster use

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/finalcap-ultimate/id6748661641).

---

**Cut Shelf v1.1.1** is out now with the following changes:

- Fixes a bug where clips dropped onto a shelf stored in an iCloud Drive folder could silently disappear after a refresh (offloaded iCloud files were mistaken for deleted ones).

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/cut-shelf/id6757250209).

[!button text="Discuss this news item" variant="info"](news/20260628/#discuss-this-page)

---

!!!tip Sponsored
Native Blackmagic RAW support in Final Cut Pro.<br />
[Download BRAW Toolbox](https://brawtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

## May

### [20th May 2026](/news/20260520)

Happy Wednesday! 👋

The love continues for [Keyframe Toolbox](https://keyframetoolbox.fcp.cafe), which is nice! 🥰

The amazing and wonderful **Jenn Jager** has released an awesome video about Keyframe Toolbox on [YouTube](https://www.youtube.com/watch?v=t4n7wQKtHT0):

[![](/static/jenn-jager-keyframe-toolbox.jpg)](https://www.youtube.com/watch?v=t4n7wQKtHT0)

Creator of Keyframe Toolbox, the equally amazing [Iain Anderson](https://iain-anderson.com) has also written in-depth about [Why you should care about keyframe graphs](https://www.provideocoalition.com/why-you-should-care-about-keyframe-graphs/) over on **ProVideo Coalition**, which is definitely worth a read!

If you haven't yet looked into [Keyframe Toolbox](https://keyframetoolbox.fcp.cafe) and you're a Final Cut Pro editor, you absolutely should - Iain has worked really hard on the documentation on the website.

Unrelated, I watched [I'm Still Here (2024)](https://www.imdb.com/title/tt14961016/) at the cinema on Monday night, and it's such a beautifully crafted film. Highly recommended!

---

Mat X's **BackupTrust v1.4** is now available on the Mac App Store.

> BackupTrust backs up changing folders from your menu bar with hourly, daily, or weekly schedules, incremental copy, multi-destination support, and verification.
>
> BackupTrust is a macOS menu bar app for scheduled, incremental folder backup.
>
> Choose a source folder, add one or more destinations, and set an hourly, daily, or weekly schedule. BackupTrust runs quietly in the background and copies only files that are new or changed, helping protect active projects without repeating a full backup every time.
>
> BackupTrust is built for real working folders and supports locally mounted storage including internal drives, external SSDs, RAID volumes, network shares, NAS destinations, and other folders macOS can access.
>
> Features include:
> - Incremental backup for new and changed files
> - Multi-destination backup to multiple locations at the same time
> - Menu bar access with quick status, progress, and manual run controls Busy windows to defer backups during working hours
> - File filters for include-only rules, excluded extensions, hidden files, and file size limits
> - Directory exclusion presets plus custom exclusion rules
> - Conflict handling with overwrite, skip, or version-and-keep behavior
> - Mirror mode to remove destination files that no longer exist in the source Retention controls for stored previous versions
> - Optional post-copy verification for extra confidence
> - Preflight space warnings before a run
> - Notifications, logs, and diagnostics to help monitor backup health Optional overflow destination for oversized or long-filename files
> - BackupTrust is designed for users who want dependable background backups for project folders, media libraries, and other data that changes over time.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/backuptrust/id6767965282).

---

**MC Auto Cut v1.0.4** is out now.

It contains the following changes:

- Improved user interface for selecting angles for each speaker

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/mc-auto-cut/id6761138330).

[!button text="Discuss this news item" variant="info"](news/20260520/#discuss-this-page)

---

!!!tip Sponsored
Gyroscope Stabilisation in Final Cut Pro.<br />
[Download Gyroflow Toolbox](https://gyroflowtoolbox.fcp.cafe) today from the Mac App Store.
!!!

---

### [15th May 2026](/news/20260515)

Happy Friday! 👋

**MITOの하루** has released a fun little video on [YouTube](https://www.youtube.com/watch?v=yokr3IioYCk) about [Keyframe Toolbox](https://keyframetoolbox.fcp.cafe):

[![](/static/mito-keyframetoolbox-youtube.jpg)](https://www.youtube.com/watch?v=yokr3IioYCk)

I love this video - it's so fun, honest, and true to itself.

Speaking of videos, Apple has also invested in a bunch of commissioned Apple Creator Studios clips.

[![](/static/apple-creator-studio-commision-01.jpg)](https://www.youtube.com/shorts/554NS4IIRGQ)

[![](/static/apple-creator-studio-commision-02.jpg)](https://www.youtube.com/shorts/JMgzfIorID4)

[![](/static/apple-creator-studio-commision-03.jpg)](https://www.youtube.com/shorts/9swmN_LGVJo)

[![](/static/apple-creator-studio-commision-04.jpg)](https://www.youtube.com/shorts/jOUqLqlw39E)

You can read more on [9to5Mac](https://9to5mac.com/2026/05/14/apple-promotes-creator-studio-with-three-commissioned-pieces/).

Have a great weekend team!

---

**Cut Shelf v1.0.5** is out now.

It contains the following changes:

- Fix: joining shelves from LucidLink, iCloud Drive, Google Drive, and other shared volumes no longer fails with an "Invalid Folder" error.
- Press 9, to open Settings. New `Reveal in Finder` button next to iCloud Drive in Settings, and a new `Open iCloud Folder` command in the Cut Shelf app menu - both useful when iCloud Drive's sidebar doesn't surface the Cut Shelf folder.
- You can now delete shelves that still contain items - the confirmation dialog spells out the item count first.

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/cut-shelf/id6757250209).

[!button text="Discuss this news item" variant="info"](news/20260515/#discuss-this-page)

---

!!!tip Sponsored
**Keyframe Toolbox brings full keyframe animation graphs to Final Cut Pro.**\
Way beyond simple easing, Keyframe Toolbox offers advanced animation control with support for oscillations, bounces, user presets, linking animation to audio, 360° reframing and now speed ramping. More updates coming soon — [grab it from the Mac App Store now](https://apps.apple.com/app/keyframe-toolbox/id6759331578)!
!!!

---

### [14th May 2026](/news/20260514)

Happy Thursday! 👋

We'll certainly be posting more about this in the coming weeks and months, but in the meantime...

> **Felipe Baez** — the workflow architect behind productions at Accenture, McKinsey, and HBO's Emmy-nominated Q: Into the Storm — joins the show to break down what's broken in today's editor tooling and why he founded Nuvon, a privacy-first cloud built as an honest alternative to the hyperscalers. We dig into the upcoming launch of Kinora, the importance of data sovereignty, and what the cloud giants keep getting wrong about creative work.

You can watch Felipe explain his new platform on [YouTube](https://www.youtube.com/live/6-P-_3rroVE):

[![](/static/felipe-baez-youtube.jpg)](https://www.youtube.com/live/6-P-_3rroVE)

I known Felipe for a very long time now, and he's helped me on MANY projects - he's one of the nicest, smartest and hardest working people in the industry, so when he comes out with something new, it's definitely worth paying attention to.

You can follow along on the [Kinora website](https://kinora.media).

Also out now is a new free tool for Final Cut Pro!

**Eric Lenz** writes:

> Final Cut Pro colorists have long struggled with LUT-based workflows that lock footage into Rec.709 too early, sacrificing dynamic range before any meaningful grading can happen. KOLOR's new Colour Space Transform plugin brings DaVinci Resolve-style colour space transformation natively to FCP. It supports all major cameras and is completely free.

You can watch Eric explain on [YouTube](https://www.youtube.com/watch?v=WLi1eiKug_U):

[![](/static/kolor-youtube.jpg)](https://www.youtube.com/watch?v=WLi1eiKug_U)

You can download and learn more on the [KOLOR website](https://kolor.company/colour-space-transform-plugin-for-final-cut-pro/).

Finally, a fun post... Someone on [CommandPost Discussions](https://github.com/CommandPost/CommandPost/discussions/3517) just posted some photos of using dual Blackmagic Speed Editors in Adobe Premiere Pro. 🔥

![](/static/dual-speed-editor.jpg)

![](/static/dual-speed-editor2.jpg)

To be honest, I don't really even remember building multiple Speed Editor support into CommandPost - and I don't think it's ever actually been tested until now. Very cool!

Onwards & Upwards!

---

**Creators Best Friend v1.3.7** is out now with the following bug fix:

- Critical bug fix for workflow extension failing to load

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/creators-best-friend/id1524172135).

[!button text="Discuss this news item" variant="info"](news/20260514/#discuss-this-page)

---

!!!tip Sponsored
**ScriptStar brings text transcripts to the Final Cut Pro browser.**\
Transcribe in FCP or using one of our free models, then embed your transcripts as named favorites so you can find the right line straight away. You can also export client-friendly timecoded transcripts — [grab it from the Mac App Store now.](https://apps.apple.com/app/scriptstar/id6759045715)!
!!!

---

### [13th May 2026](/news/20260513)

Happy Wednesday! 👋

I'm currently up in Sydney on an editing job all week - so it's been go, go, go!

![](/static/sydney-2026.jpg)

**Mark Spencer** at **Ripple Training** has released an awesome new video course, [AI-Enhanced Workflows in Creator Studio](https://www.rippletraining.com/products/final-cut-pro/ai-enhanced-workflows-in-creator-studio/).

Definitely worth checking out!

In interesting industry news, MacRumours writes [Apple Bought Color Grading Tool Color.io in January](https://www.macrumors.com/2026/05/11/apple-color-io-acquisition/):

> Apple purchased a small, one-person company called Patchflyer back in January, according to new acquisition disclosures provided by the European Union. Patchflyer was owned by Jonathan Ochmann, who created Color.io, a web-based color grading tool popular with photographers and filmmakers.

I wasn't actually aware of Color.io personally - you can read more about it here:

- [Color.io on Wayback Machine](https://web.archive.org/web/20251211160331/https://www.color.io/)
- [20th April 2021 - CineD - Color.io Photon for 3D Color Grading Released](https://www.cined.com/color-io-photon-release-announcement/)
- [5th December 2023 - Color.io - Review and Tutorial](https://www.youtube.com/watch?v=-423w_hv4So)
- [16th December 2025 - CineD - Color.io Shutting Down – Popular Film Emulation and Color Grading Tool Goes Offline December 31](https://www.cined.com/color-io-shutting-down-popular-film-emulation-and-color-grading-tool-goes-offline-december-31/)

PetaPixel [writes](https://petapixel.com/2026/05/12/apple-has-acquired-popular-web-based-color-grading-tool-color-io/):

> Now all of that technology Ochmann built is part of Apple, as is Ochmann himself. It is reasonable to expect that, at some point down the road, at least some of the tools Ochmann built at color.io will be integrated into Apple’s own creative software, including, most likely, Final Cut Pro. However, many photographers found color.io’s tools intuitive and powerful for photo editing as well, so it would not be shocking to see integration in Photos or Pixelmator Pro, another of Apple’s recent major creative software acquisitions.

It'll be interested to see where Jonathan Ochmann ends up at Apple - maybe we'll see him on-stage at NAB?

I wouldn't be surprised if Apple uses his skills for the Photos app, and ProRAW workflows - we'll see.

**Final Cut Grill** Episode 203 is out now!

The description reads:

> Sam and I get pretty deep here and things get kind of philosophical. Sam asks “do you want to be 1984 or Star Trek”?
>
> Meeting Sam is one of my favorite NAB stories of all time and I’m so glad you get to meet him and hear from this inspirational guy. Sam is kind of famous for not so much thinking outside the box but ACTUALLY thinking ABOUT the box!

You can watch **This is so Fixable!** on [YouTube](https://www.youtube.com/watch?v=C_XZueqITio):

[![](/static/fcg-203.jpg)](https://www.youtube.com/watch?v=C_XZueqITio)

There's also some fun [YouTube Shorts](https://www.youtube.com/@finalcutgrill/shorts) on the channel.

You can find all the past podcast episodes on the [Final Cut Grill website](https://grill.fcp.cafe).

Some interesting things that have popped up recently...

**Ryan McCann** (CEO, Claris, an Apple company), writes [How Claris is building for what comes next](https://www.claris.com/blog/2026/how-claris-is-building-for-what-comes-next).

**MacPaw** writes, [Vibe-coded Mac apps are arriving fast — here is what gets lost in the process](https://hackernoon.com/vibe-coded-mac-apps-are-arriving-fast-here-is-what-gets-lost-in-the-process).

**Alex "4D" Gollner** writes on [LinkedIn](https://www.linkedin.com/posts/alex-4d_creator-studio-category-film-landscape-activity-7459613971365588992-fj_R?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAVQe00BED_arbD9zXel9tHXRnlUZRE3o1g):

> **New:** Apple promoting Apple software
>
> During a YouTube visit just now, I saw a new preroll advert for Apple Creator Studio.
>
> So what? I’ve seen Apple videos about Final Cut Pro and Logic on YouTube.
>
> Apple has posted public videos about their hardware and software for years. The official launch video for Apple Creator Studio has been watched over 547,000 times.
>
> But the advent of ACS has brought with it Apple spending money on marketing of a software service.
>
> One of the cutdown edits of the launch video has now been watched 26 million times:
>
> [![](/static/apple-creator-studio-ad.jpg)](https://www.youtube.com/watch?v=5rjjSgEOA38)
>
> It is unlisted and posted by Apple UK, which means it has been served as an ad 26 million times to people just in the UK.
>
> Another new development: Apple are spending time and money to promote ACS away from a specific update.
>
> The advert:
>
> [![](/static/apple-creator-studio-ad-2.jpg)](https://www.youtube.com/watch?v=-Jbus7LemY4)
>
> After years of Apple not advertising their creative apps, I’m very happy that they want to be seen to promote their tools.
>
> That was one of the requests we included in our letter to Tim Cook just over four years ago. 🤓

You can read more about the [Open Letter on FCP Cafe](/openletter/).

Finally, **BRAW Toolbox** has had a couple of updates since I last posted.

**BRAW Toolbox v3.1.2 (Build 88)** contains the following changes:

**🔨 Improvements:**
- The Media Extension now supports **Better Performance** mode in Final Cut Pro. Thanks for your help and support Final Cut Pro team!
- Up until the M5-series, Apple Silicon only supports a maximum of 16,384 pixel Metal textures, whereas the M5-series supports up to 32,768 pixels. Due to this and limitations with Media Extensions in Final Cut Pro, when working with Blackmagic RAW footage greater than 16K on machines older than the M5-series, BRAW Toolbox now forces a lower decode quality so that the footage can import and play. On an M5-series Mac, full decode quality is supported. This is only relevant for cameras such as the Blackmagic URSA Cine 17K 65.

**🐞 Bug Fixes:**
- Fixed a bug where Gyroflow stabilisation would only work on macOS 26.
- Fixed a bug where Gyroflow stabilisation would only work at full decode quality.
- Fixed colour space handling in Apple Compressor. Thanks for your help and support Final Cut Pro team!
- Fixed a bug where an Apple Immersive Video Universal (`.aivu`) file from the **Immersive Export** could fail to load on Apple Vision Pro due to unsupported audio formats.

**BRAW Toolbox v3.1.3 (Build 89)** contains the following changes:

**🐞 Bug Fix:**
- When using the **Immersive Export** feature, if you do an **Immersive Fade** at the of a clip, on a Apple Vision Pro, it would hold on the last frame of the Blackmagic RAW footage. We now apply a **Default Camera** for any non-Blackmagic RAW clips to fix this issue. Thanks Tim!

This is still very much early days for Immersive workflows in BRAW Toolbox - so expect lots more updates and improvements and we dig deep into Blackmagic Immersive and Vision Pro Immersive workflows.

You can learn more and download on the [BRAW Toolbox website](https://brawtoolbox.fcp.cafe).

---

**Cut Shelf v1.0.4** is out now with the following bug fix:

- Fixes a problem that prevented shelves being stored on LucidLink

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/cut-shelf/id6757250209).

[!button text="Discuss this news item" variant="info"](news/20260513/#discuss-this-page)

---

!!!tip Sponsored
_Advanced Keyframes + Text-based Editing + BRAW + Gyro Stabilisation + Email Comments + iCloud Sharing + MORE!_\
Get all of the **LateNite** Tools on the [Mac App Store](/latenite/#pro-editor-bundles) today!
!!!

---

### [8th May 2026](/news/20260508)

Happy Friday! 👋

And a **HUGE** happy birthday to the incredible **Sir David Attenborough** who turns 100 today! 🥳

This is one of my all time favourite photo collages:

![](/static/david-attenborough.jpg)

Whilst my brother was hanging out with David Attenborough, my sister was touring with Carrie Fisher. 🤯

Thank you Sir David Attenborough for EVERYTHING you've done for the world. Hopefully you live another decade - the world needs you!

Secondly, **HUGE** thank you to the over **4020** video editors who have purchased BRAW Toolbox since it's launch! 🥳

Back on 23rd December 2022, I launched **BRAW Toolbox v1.0.0 (Build 14) - Public Beta 1** into the world.

It was very incomplete, it was buggy, but it was on TestFlight, and it was working. It was a big deal just getting it past TestFlight App Review!

Lots of very smart people told me adding native Blackmagic RAW support to Final Cut Pro was impossible as a third party, but that didn't stop me.

It was a giant jigsaw puzzle, with a huge amount of complexity, because of the sandboxed nature of Apple's FxPlug and Workflow Extensions.

I spent **225 hours** developing version v1.0.0.

On 30th January 2023, **BRAW Toolbox v1.0.0 (Build 27)** hit the Mac App Store, and it was a success. Yay!

People LOVED the fact they could import Blackmagic RAW without having to create proxies or transcode.

They LOVED that you had full access to all the RAW controls, and unlike DaVinci Resolve, you can even keyframe the RAW controls.

It's been used on feature films, televisions series and high-end television commercials.

This was my first proper Objective-C application, the first time working with FxPlug, the first time dealing with the Mac App Store, the first time selling software.

I learnt a LOT.

On Wednesday 4th February 2026, I released **BRAW Toolbox v2.0.0 (Build 80)** into the world.

The release notes mention:

> This is a MASSIVE update. We've made HUGE changes under the hood to improve performance on Apple Silicon Mac's. BRAW Toolbox should now be faster and more stable than ever before. HUGE thank you to the amazing Anton Marini for all his help, guidance, genius and support! However, due to the sheer number of under-the-hood changes, we highly recommend making a ZIP of your current version of BRAW Toolbox before updating for safety, so that you can rollback if needed.

However, whilst it dramatically improved performance, it had a big bug/regression that I totally missed - due to caching, if you zoomed in to the footage, using the scale parameters in Final Cut Pro, you lost quality. Doh!

The most magical and wonderful part of the FCP Cafe community is everyone is patient, lovely and just plain awesome.

Despite this major bug, people were so understanding and patient, and anyone I spoke to quite happily rolled back to the previous version whilst I tried to fix things.

It took a lot longer than I hoped, but on Sunday 12th April 2026, **BRAW Toolbox v2.1.0 (Build 82)** hit the Mac App Store finally fixing this bug, whilst also adding better support for Blackmagic URSA Cine Immersive clips.

Then on Wednesday 22nd April 2026, I released **BRAW Toolbox v3.0.0 (Build 84)** into the world.

As you can tell from the build numbers, I had done a LOT of work between version 1 and version 3.

Every time there was a Blackmagic RAW SDK update, I was one of the first third party developers to update, test, and release - a lot of the time even beating DaVinci Resolve!

BRAW Toolbox v3 however brought with it something new - again, something that lots of very smart people told me was impossible to do as a third party - I added native Media Extension support.

Back on [20th November 2024](/news/20241120), I posted:

> Whilst Apple did announce at the 2024 Final Cut Pro Creative Summit that **Final Cut Pro 11** now supports the new macOS system-wide [MediaExtension Framework](https://developer.apple.com/documentation/mediaextension), and that Blackmagic will at some point release a Blackmagic RAW Media Extension - there is currently no time frame, so we have no idea if this is coming in days, weeks, or months.
>
> In [2023](https://x.com/chrisatlatenite/status/1667015417175625734) Apple announced a new framework called **MediaExtension**, that provides a means for developers to create format readers and video decoders for media that the system doesn’t natively support - such as **Blackmagic RAW** and **Nikon NRAW**.
>
> This was supposed to come in **macOS Sonoma**, but they silently killed it - only for it to reappear in this years WWDC for **macOS Sequoia**.
>
> Whilst it's been out for a while, the documentation is insanely complicated and limited and the only person I know who's done ANYTHING with it so far is the incredible [Anton Marini](https://x.com/_vade), who's been building an **ffmpeg** Media Extension over on GitHub [here](https://github.com/vade/FFMPEGMediaExtension).
>
> I originally started playing with and testing MediaExtension's both back in 2023, and during the macOS Sequoia beta's, but never made much progress, as Final Cut Pro 10.8.1 didn't support Media Extensions anyway.
>
> However, given there's no certainty as to when Blackmagic will release a Blackmagic RAW Media Extension, we're going to go back and see if we can bring a Blackmagic RAW Media Extension to market sooner rather than later.
>
> Apple announced 3rd party Motion Templates were "coming soon" to iPad at launch, and that functionality is still not out - so we don't really want to waste time waiting for something that could be a year away.
>
> We'll continue to keep you posted on our progress on FCP Cafe.

As you can see, I've been working on Media Extensions for a LONG time. I even contracted [Anton Marini](https://x.com/_vade) for a while to help me navigate the complexities of Media Extensions.

Eventually, after a lot of hard work, and a lot of swearing, I was able to get it working.

**BRAW Toolbox v3.0.0 (Build 84)**  was a MASSIVE milestone.

BRAW Toolbox was the first application in the world to bring an FxPlug to the Mac App Store.

Now BRAW Toolbox was the first application in the world to bring a Media Extension to the Mac App Store.

And just like with the original BRAW Toolbox release, once it was out there in the wild, getting tested on real-world feature films, televisions series and high-end television commercials, I started getting feedback.

Unfortunately, like with version 2, version 3 also had a big bug/regression that I totally missed - due to system resource limitations, after rendering 4096 frames, BRAW Toolbox would stop rendering new BRAW frames and just show black in Final Cut Pro. Doh!

No crashes, no errors - just black frames. Thanks to the amazing FCP Cafe community, I was eventually able to reproduce and fix in **BRAW Toolbox v3.1.1 (Build 86)**, which is out now.

BRAW Toolbox has certainly been an adventure, and I'm so proud that over **four thousand** Final Cut Pro professionals find it useful.

It's still entirely possible, and even likely that Blackmagic & Apple will release a free version of the Blackmagic RAW Media Extension at some point - and whilst Blackmagic engineers are probably the best in the business and do AMAZING things with DaVinci Resolve, they will never have access to some of the greatest minds in the Final Cut Pro community to test things out, and improve based on real-world feedback - so I would be VERY surprised if their version has the same level of polish and feature-set at BRAW Toolbox.

BRAW Toolbox v3 also moves forward towards deeper and better Immersive support - which is something that will definitely continue over the coming months.

We want Final Cut Pro to be just as powerful and useful for Immersive editing as DaVinci Resolve - which is a MASSIVE challenge and undertaking, but I'm up for the challenge.

So stay tuned... as we move towards BRAW Toolbox v4. Exciting times ahead!

![](/static/swell-11-years-ago.jpg)

Amazingly, it's been **11 years** since we built a bar entirely underwater for a music video for **American Doubles** track, **The Swell**. 🤿

![](/static/swell3.jpg)

This was an absolutely insane music video - with so many technical and creative challenges.

You can watch the finished clip on [YouTube](https://www.youtube.com/watch?v=BobK7ZC3afE):

[![](/static/swell-youtube.jpg)](https://www.youtube.com/watch?v=BobK7ZC3afE)

You can also watch a fun little behind the scenes video on YouTube:

[![](/static/swell-youtube-bts.jpg)](https://www.youtube.com/watch?v=evteZPWnG_o)

You can find the credits on the [LateNite website](https://latenitefilms.com/collaborations/american-doubles-the-swell/).

Yes, this was cut in Final Cut Pro by myself. It was graded by the incredible CJ Dobson at [Moodlab](https://moodlab.online).

As you've no-doubt released from FCP Cafe (especially if you've ever had a look at the old [Off-topic Rants](/blog/) - I'm a MASSIVE movie nerd. I love films.

This year, I've been a proud member of the [Croydon Film Society](https://www.croydonfilms.org.au), and I've already watched some AMAZING films:

![](/static/2026-film-list-small.jpg)

I've already talked about some of these films on FCP Cafe, but wanted to quickly mention the last one I saw.

The 2024 Documentary, [No Other Land](https://www.imdb.com/title/tt30953759/) is such a powerful and insanely well crafted documentary - I HIGHLY recommend you watch it.

A co-production between Palestine and Norway, the film was selected for the Panorama section at the **74th Berlin International Film Festival**, where it had its world premiere on 16 February 2024, winning the Panorama Audience Award for Best Documentary Film and the Berlinale Documentary Film Award. The film also won Best Documentary Feature Film at the 97th Academy Awards.

Despite this, it never had a major USA theatrical release.

Variety posted a very interesting article, [Palestinian, Israeli Activists Talk ‘No Other Land’ Doc on Eradication of Palestinian Villages and Hopes It Can Help ‘Find a Political Solution’](https://variety.com/2024/film/global/palestinian-israeli-no-other-land-doc-eradication-palestinian-villages-political-solution-1235910522/):

> First of all, Basal’s family and neighbors had a huge archive of videos that were filmed over the course of 20 years. And then we as activists, we were there on the ground together, working together for almost five years, and we filmed a lot. We had Rachel, the cinematographer and co-director of the film, who was shooting us. So there was an abundance of footage. The military entered Basal’s home twice and confiscated computers and cameras. So we were always very, very stressed. It was complicated logistically and quite stressful, but in the end we managed.

I also found this quote super inspiring from [Screen Daily](https://www.screendaily.com/features/no-other-land-filmmakers-on-making-palestinian-israeli-documentary-the-camera-is-the-one-and-only-tool-we-have/5199890.article):

> People ask a lot where I get the hope or strength,” says Adra. “I don’t know if it’s strength. It’s hard to talk about these things when living this reality. What keeps me moving is the community not giving up, we have a steadfastness facing these horrific conditions. We’re not strong, we don’t have hope and we don’t have power against this oppressive machine which is doing whatever it can to uproot us from our land. The camera is the one and only tool we have to show and document the evidence.

It's definitely worth checking out.

Until next time... Onwards & Upwards!

---

**Creator's Best Friend v1.3.6** is out now with the following bug fix:

- Bug fix for accessing XML in the Workflow Extension

You can learn more and download on the [Mac App Store](https://apps.apple.com/app/creators-best-friend/id1524172135).

---

**Library Slim v1.0.2** is out now with the following improvements:

- Improvements to app diagnostic logging

You can learn more and download on the [Mac App Store](https://apps.apple.com/app/library-slim/id6761352856)

[!button text="Discuss this news item" variant="info"](news/20260508/#discuss-this-page)

---

!!!tip Sponsored
The **Final Cut Bro's Pro Zooms 5** completely changes the way you zoom in Final Cut Pro... _forever!_
[Download a free trial today!](https://fcbplugins.com?af=af6b2441744bfbb)
!!!

---

### [7th May 2026](/news/20260507)

Happy Thursday! 👋

It's release day at **FCP Cafe**! 🥳

**BRAW Toolbox v3.1.0** and **CorridorKey by LateNite v1.0.0** are out now on the Mac App Store! 🔥

This release of BRAW Toolbox has **MAJOR** under-the-hood improvements for the Media Extension in terms of playback performance.

The playback performance now more closely matches the legacy BRAW Toolbox Workflow Extension. It's not quite as good as DaVinci Resolve - but it's *super* close now.

I'm also continuing to explore more niche Immersive workflows.

You can now edit `16320x7200 90fps` side-by-side Blackmagic URSA Cine Immersive directly in Final Cut Pro, add Immersive transitions, export out a ProRes 4444 + FCPXML, then use BRAW Toolbox to create a `.aivu` (Apple Immersive Video Universal) file that you can watch in the [Apple Immersive Video Utility](https://apps.apple.com/app/apple-immersive-video-utility/id6477489398) and also AirDrop to your Apple Vision Pro!

![](/static/braw-immersive-export.png)

However, full disclosure, this is still **VERY MUCH** a work-in-progress proof-of-concept.

![](/static/braw-toolbox-immersive-player.png)

I don't expect anyone shooting on Blackmagic URSA Cine Immersive cameras to drop DaVinci Resolve today and start cutting in Final Cut Pro.

![](/static/braw-toolbox-immersive-fcp.png)

But it does help open a lot of workflows and possibilities.

Now if you own a Blackmagic URSA Cine Immersive camera, rather than having to fire up DaVinci Resolve to preview your Blackmagic RAW files, you can just press `SPACEBAR` in Finder, and use QuickLook.

If you want to preview a bunch of Immersive files on your Vision Pro, you can easily just throw the clips on a FCP timeline, export a ProRes and FCPXML, then use BRAW Toolbox to quickly create a `.aivu` (Apple Immersive Video Universal) file.

This is really just the beginning though... streaming from Final Cut Pro to Vision Pro is definitely something I'm experimenting with.

There's also a lot of features in DaVinci Resolve like masking and graphics/titles - that I need to solve in Final Cut Pro.

There's been a lot of discussion in the nerd media recently about how "Apple has given up on Vision Pro".

For example, MacRumors wrote [Apple Has Given Up on the Vision Pro After M5 Refresh Flop](https://www.macrumors.com/2026/04/29/apple-vision-pro-m5-flop/).

AppleInsider wrote [Rumored Apple Vision Pro team break-up isn't a death knell for the product](https://appleinsider.com/articles/26/04/29/rumored-apple-vision-pro-team-break-up-isnt-a-death-knell-for-the-product).

People **LOVE** to hate on the Vision Pro and Immersive. Especially Mark Gurman.

I don't personally own a Vision Pro, but I have used [Iain Anderson's](https://iain-anderson.com) at an airport, and I did get an amazing demo at Apple Park during the Final Cut Pro Creative Summit.

![](/static/chris-vision-pro.jpg)

Back on [14th November 2024](/news/20241114) I wrote:

> Yesterday, I mentioned that I saw something I wasn't allowed to talk about, but today it's out and I can finally talk about it!
>
> As part of my Apple Vision Pro Demo at Apple Park I was very lucky to watch a sneak peak of **The Weeknd: Open Hearts** on Apple Vision Pro.
>
> It's a new immersive music experience that features Canadian singer-songwriter The Weeknd, filmed in ultra-high resolution 180-degree Apple Immersive Video with Spatial Audio.
>
> You can watch a trailer here:
>
> [![](/static/fcpcs24-the-weeknd.jpg)](https://www.youtube.com/watch?v=AMGNe9_gD_0)
>
> It's insane. It was such an amazing experience on Apple Vision Pro.
>
> The most amazing part is that there's a section in the music video, where there's a lot of smoke from smoke machines.
>
> As someone who worked in live productions and concert lighting for many years, I've worked with smoke machines a LOT.
>
> When watching this music video in Apple Vision Pro, I could literally TASTE the smoke machines.
>
> My brain was apparently so convinced that what I was seeing was real, that it somehow triggered some prior memories and made me taste and feel something, that wasn't actually real.
>
> This is super interesting, and it's really something you need to watch on Apple Vision Pro to experience.
>
> The music video is amazing - it has some incredible visual effects, and the fact you can look around the frame is pretty amazing - the 2D trailer above really doesn't do it justice.
>
> If you get a chance to experience this epic music video in Apple Vision Pro, please do. You can watch it for free through the Apple TV app on Apple Vision Pro.

As someone who fricken LOVED Twisters in 4DX (my DREAM JOB is programming 4DX experiences) - you can watch a fun little video on [YouTube](https://www.youtube.com/watch?v=d67EV4YsjEY):

[![](/static/twisters-4dx.jpg)](https://www.youtube.com/watch?v=d67EV4YsjEY)

...I can absolutely see the appeal of Immersive video.

Needless to say, I think the rumours of Apple "giving up" on Vision Pro are simply that... dumb rumours.

Brenton Henry writes on his blog post, [Mark Gurman Has Been Burying the Apple Vision Pro Since Before It Shipped. I’m Out of Patience](https://www.frontrow.co/blog/mark-gurman-has-been-burying-the-apple-vision-pro-since-before-it-shipped-im-out-of-patience/):

> Mark Gurman has personally written some variant of "the Apple Vision Pro is dying" roughly every three months for the past three years. MacRumors has syndicated each one. 9to5Mac has helped — including one delicious case I'll come back to in a minute. AppleInsider has occasionally played referee. The story has been wrong every single time. It is wrong this time too. And the cumulative damage of three years of inaccurate obituaries is being paid by the thousands of developers, studios, broadcast engineers, surgeons, educators, and small-business operators trying to build companies on this platform — me included.

If you search for Vision Pro jobs on Apple's Jobs site - there's literally [600+ jobs listed](https://jobs.apple.com/en-us/search?search=vision+pro&sort=relevance&location=united-states-USA).

Apple is not giving up on Vision Pro. Blackmagic is not giving up on Immersive - in fact, if you watch Blackmagic's pre-NAB video, you'll see they're going more full-steam-ahead with Immersive than any other company in the world.

Dan Moren writes on Six Colors, [The Vision Pro: Not quite dead yet](https://sixcolors.com/post/2026/04/the-vision-pro-not-quite-dead-yet/):

> Now, I’m not privy to MacRumors’s sources but I’m going to say that I’m skeptical of this pronouncement. And I’m not the only one: Jonathan Wight, who worked in Apple’s AR/VR group until 2022, disputed the report on [Mastodon](https://mastodon.social/@schwa/116490616429431828), and that jibes with what I’ve heard privately.

John Gruber writes on Daring Fireball, [On the Future of Apple’s Vision Platform](https://daringfireball.net/2026/04/on_the_future_of_apples_vision_platform):

> It’s a strange thing for MacRumors to state so categorically something I believe has no truth to it whatsoever. And if there is *some* truth to it, it’s not what the article implies, which is that the whole thing has been shut down, somehow without the world knowing until now. Just two weeks ago John Ternus and Greg Joswiak were interviewed by Mark Spoonauer at Tom’s Guide, and [both spoke of a bright future for spatial computing](https://www.youtube.com/watch?v=kkBudtxgor0&t=746s). Joz describing Vision Pro as a product pulled into the present from the future is a good way of emphasizing the *yet* regarding a product — and category — that’s not there yet. Apple executives know how to give a non-answer answer to a question they don’t want to answer honestly. (Exhibit A: [Tim Cook “squashing” rumors that he was about to retire](https://daringfireball.net/2026/03/squashing) ... one month before he announced he was stepping aside as CEO.) The way Ternus and Joz were talking about the platform, and immersive content, *this month* was not lacking in enthusiasm. It was asking for patience.

I think Immersive is here to stay. I think the Immersive team at Apple is working as hard as every other department at Apple.

The Vision Pro is expensive, yes. But if you get to watch **The Weeknd: Open Hearts** music video on Apple Vision Pro, it'll blow your mind - it's incredible.

Whilst I don't imagine I'll be buying a Blackmagic URSA Cine Immersive or a Vision Pro anytime soon - I LOVE the idea of supporting Immersive filmmakers who WANT to use Final Cut Pro.

This is the key for me... I don't like the fact that people are FORCED to use DaVinci Resolve.

Whilst I absolutely LOVE Blackmagic, and especially Grant (you can read my previous [massive blog post about Blackmagic's history](/news/20260413/)) - I still strongly maintain that Final Cut Pro is just more fun to do creative editing with.

I'm sure eventually, we'll see **Vision Air** from Apple. It's just a matter of time.

It's also interesting to see what lays ahead for Apple, for example, [Tim Cook returned $1 trillion to shareholders. John Ternus is being given permission to keep it](https://thenextweb.com/news/apple-ternus-ceo-buyback-cash-strategy).

Alina Maria Stan [writes](https://thenextweb.com/news/apple-ternus-ceo-buyback-cash-strategy):

> Apple dropped its net cash neutral policy after seven years, signalling that incoming CEO John Ternus will have greater flexibility to invest in AI infrastructure and acquisitions rather than returning all excess cash to shareholders. The shift came alongside Q2 2026 results of $111.2 billion in revenue and a new $100 billion buyback, but analysts read the policy change as preparation for a more investment-led strategy.

Certainly interesting times ahead!

In the meantime...

**BRAW Toolbox v3.1.0 (Build 85)** contains the following changes:

**🔨 Improvements:**
- This release has MAJOR under-the-hood improvements for the Media Extension in terms of playback performance. The playback performance now more closely matches the legacy BRAW Toolbox Workflow Extension. It's not quite as good as DaVinci Resolve - but it's super close now. Thanks for reporting Dustin Painter & Robin! Thanks for your help Final Cut Pro team! Thanks for your ideas and suggestions AdrianEddy & Brian Elliott Tate!
- Gyroflow support in the Media Extension has also had MAJOR under-the-hood improvements. The results in the Media Extension should now exactly match the official Gyroflow application and Gyroflow Toolbox. Thanks for reporting mhbsavant! Thanks heaps AdrianEddy!
- The Media Extension now has the ability to read Gyroflow projects as sidecar files. If your BRAW file has a `.gyroflow` file with the same filename next to it, the Media Extension will use the Gyroflow settings from that file.
- There's a new **Immersive Export** feature in BRAW Toolbox. If you create a 16320x7200 @ 90fps timeline in Final Cut Pro and cut together Blackmagic RAW Immersive clips using the Media Extension, you can now export a ProRes and FCPXML, and use BRAW Toolbox to generate an Apple Immersive Video Universal (`.aivu`) file that can be loaded on the Apple Vision Pro.
- We now bundle two transitions in Final Cut Pro, **Immersive Fade** and **Immersive Cross Fade**, that don't do anything visually in your Final Cut Pro timeline, but tell the **Immersive Export** tool to apply transitions to these clips via metadata.

**🐞 Bug Fix:**
- The BRAW Toolbox v3.0.0 Media Extension was creating cache files that were not always correctly cleaned up - wasting hard drive space. This is now fixed. Thanks for reporting Iain Anderson & Christian Miranda!
- If the BRAW Toolobox v3.0.0 Media Extension was unexpectedly taking up hard drive space, please manually delete the `/Users/YOUR-USER-NAME/Library/Containers/com.latenitefilms.BRAWToolbox.FormatReader` and `/Users/YOUR-USER-NAME/Library/Containers/com.latenitefilms.BRAWToolbox.RAWProcessor` folders on your system to clean up the space.
- Fixed a bug where Blackmagic RAW clips were not displaying correctly in Apple Compressor. Thanks for your help Final Cut Pro team!
- The **Launch Final Cut Pro** button in the BRAW Toolbox application now works with Final Cut Pro Creator Studio (subscription) and the Final Cut Pro v11 free trial. Thanks for reporting Sebastian Leitner!
- Fixed a bug in the Final Cut Pro Workflow Extension, where the **Relink BRAW Clips within an LIBRARY / EVENT / PROJECT** Toolbox didn't support Final Cut Pro Creator Studio (subscription) or Final Cut Pro v11 free trial. Thanks for reporting Aldo!
- Reduced the application bundle file size by compressing a TIFF. Thanks for reporting Dmitry Lavrov!

You can download and learn more on the [BRAW Toolbox website](https://brawtoolbox.fcp.cafe).

As for CorridorKey by LateNite...

![](/static/corridorkey-by-latenite-icon.png)

**CorridorKey by LateNite** brings [Corridor Digital's](https://www.corridordigital.com) [CorridorKey](https://github.com/nikopueringer/CorridorKey) to Final Cut Pro. 🥳

This is **NOT** a fork. We've taken the blue and green CorridorKey models, converted them to MLX and built a completely new Swift & Swift UI engine powered by modern Apple frameworks. 🔥

Whilst there are already some great fork's of CorridorKey, such as [EZ-CorridorKey](https://github.com/edenaion/EZ-CorridorKey), none of them are purposely build for **Mac & Apple Silicon**.

It brings an Effect directly into **Final Cut Pro**, as well as a **Standalone Editor**.

Optimised for **ProRes** in and out with hardware decoding and encoding. 🏎️

It has been built for **Final Cut Pro** editors.

It gives you all the power of CorridorKey, directly in your Final Cut Pro timeline.

![Footage courtesy of Corridor Digital's Benchmark Test Footage](/static/corridor-key-build-4.png)

It has been built for **Apple Silicon Mac's**.

It makes full use of the GPU, Neural Engine, Metal and MPX - pushing the hardware to the max. 🔥

If you're working with ProRes or HEVC, it makes use of Apple Silicon's hardware encoders and decoders.

It uses Apple's [Vision Framework](https://developer.apple.com/documentation/vision) to use machine learning to "cut out" any foreground people, to use as a "hint" for CorridorKey.

![Footage courtesy of Corridor Digital's Benchmark Test Footage](/static/corridorkey-by-latenite.png)

**CorridorKey by LateNite v1.0.0 (Build 10)** contains the following changes:

**🔨 Improvements:**
- This is the first release on the Mac App Store! 🥳
- We now have a new icon, designed by the amazing [Matthew Skiles](http://matthewskiles.com)!
- Now runs on macOS Sonoma 14.6 or later (on Apple Silicon only).
- Increased the default window size for the Standalone Editor.
- Added a built-in default **Custom Image Background** of a castle for easier testing out-of-the-box.
- Combined two MLX render stages for slightly faster performance.

You can download and learn more on the [CorridorKey by LateNite website](https://corridorkeybylatenite.fcp.cafe).

And because it's a FREEZING day in Melbourne, here's some interesting videos I've come across to keep you warm and entertained:

Marques Brownlee shares [My Take on The New Apple](https://www.youtube.com/watch?v=i9TvUGeTltE):

[![](/static/my-take-on-the-new-apple.jpg)](https://www.youtube.com/watch?v=i9TvUGeTltE)

Matthew O'Brien shares [So How Do We Feel About Final Cut Pro?](https://www.youtube.com/watch?v=sVjszn23-eA):

[![](/static/how-do-we-feel-about-apple.jpg)](https://www.youtube.com/watch?v=sVjszn23-eA)

Jenn Jager shares [9 Time Saving (and Butt Saving!) AI Tools in FCP](https://www.youtube.com/watch?v=tF825ywlf8I):

[![](/static/time-saving-ai-tools.jpg)](https://www.youtube.com/watch?v=tF825ywlf8I)

I also came across this AWESOME project:

> We’re working on 3D Movie Maker Remastered, a browser-based community remake of Microsoft’s 3D Movie Maker from 1995.
>
> We already have an early editor prototype with characters, animations, depth-based backgrounds, timeline tools, onion skin, take management, and early video export.
> Long term, it could also grow into a lightweight tool for previs, storyboard animation, scene blocking, and 2D/3D animation/compositing.
>
> We’re currently looking for help with assets, especially backgrounds, characters, textures, rigging, animation, cutscenes, and general Blender/compositing work.
>
> It’s currently a community passion project, but if you’re into retro software, animation tools, or pre-rendered 90s workflows, feel free to reach out.
>
> Juls / 3DMM Remastered

I grew up on 3D Movie Maker - and I fricken LOVE it - so this is an awesome project!

You can learn more on their [website](https://phantomcrew.eu/3DMM/).

Finally, **FCG 203: Social Media Tutorial** is out now on YouTube:

[![](/static/fcp-grill-ep203.jpg)](https://www.youtube.com/watch?v=QZ9xCgDJI30)

There's also some fun [YouTube Shorts](https://www.youtube.com/@finalcutgrill/shorts) on the channel.

You can find all the past podcast episodes on the [Final Cut Grill website](https://grill.fcp.cafe).

---

**Sebastian Leitner** has released four free vibe-coded apps on his [website](https://sebastianleitner.com/apps/):

> **Make It BRAW**
> A small FCPXML/MLD tool that bulk-relinks .mov proxy edits (created externally) back to their original .braw media automatically. It also updates metadata in bulk so you can stay in FCP without loss of applied adjustments/effects – if you just installed BRAW Toolbox v3 but started the proxy edit without it before, that is.
>
> **Make It RELINK**
> An advanced and specialized tool designed for "impossible" relinking scenarios. While FCP's native relink command is strict—requiring nearly identical metadata (duration, format, audio channels), this app is for when you know the media is correct despite those differences. The app uses a "global replace" logic to bypass FCP's internal restrictions.
>
> **Make It Move**
> A simple tool for cloning used-media only, copying all source clips referenced in a project/edit to a new location. No need to give someone else 20 TB if you can hand over your actually used clips only. A much-needed step when working with multiple editors or transferring an edit to a different machine.
>
> **Make It SRT**
> A small but mighty subtitles utility for DCI workflows, which cleans and checks SRTs exported from an NLE or delivered by a transcription AI to make them SMPTE standard-compliant. It takes FPS conversions, character limits depending on resolution, and fixed time shifts into account. It also batch-extracts SRTs from given FCPXMLs.

You can hear him talk about them on Richard Taylor's YouTube channel:

[![](/static/richard-youtube-live.jpg)](https://www.youtube.com/live/GvR8NEb3OAA)

You can download and learn more on his [website](https://sebastianleitner.com/apps/).

---

**Tomislav Brdjanović** writes:

> Hey Final Cut Pro community!
>
> I'm a filmmaker and videographer with 23 years in broadcast television. I got tired of retyping timecodes on paper, so 1 built AVScript.
>
> What it does:
> - Mark IN/OUT points with JKL navigation
> - Transcribe footage with Al select text to set IN/OUT automatically
> - Story Al analyzes your project and suggests narrative structure
> - Export FCPXML 1.13 with full metadata directly into Final Cut Pro
> - Works on web, mobile and desktop
>
> New in v2 - MetaFlow:
> Import one FCPXML and get your entire project in FCP with transcripts, speaker tags, emotion markers and scene keywords. Already tagged. Already searchable.
> The core editor is free and open source.
>
> Looking for 10-15 people to test the workflow and tell me what's broken, what's missing, what doesn't make sense.
>
> First testers get 3 months Pro free. No credit card needed.
> Happy to answer any questions!

You can learn more on the [AVScript website](https://avscript.tv).

---

**Doza Assist v3.2.2** is out now.

> A pre-beta security release plus a Transcript-tab editing pass: search, highlighter-strength label colors, right-click to remove a label, and a multi-step Undo button.

You can find the full release notes on [GitHub](https://github.com/DozaVisuals/doza-assist/releases/tag/v3.2.2).

You can download and learn more on [GitHub](https://github.com/DozaVisuals/doza-assist/).

[!button text="Discuss this news item" variant="info"](news/20260507/#discuss-this-page)

---

!!!tip Sponsored
_Tight. Terse. Terrific. Bim. Bam. Boom._ – Cut/daily reader<br />
Post Production insight delivered to your inbox.<br />
Sign up for **free** at [Cut/daily.com](https://www.cut-daily.com)
!!!

---

### [2nd May 2026](/news/20260502)

Happy Saturday! 👋

Episode 2 of The Grill is now live with special guest [Alex "4D" Gollner](https://alex4d.com)! 🔥

You can watch **FCG-202: The Final Cut Grill is Back!!!!** on [YouTube](https://www.youtube.com/watch?v=zGNBWtY_a_o):

[![](/static/fcp-grill-202.jpg)](https://www.youtube.com/watch?v=zGNBWtY_a_o)

The description reads:

> It’s been way too long since I sat with my friend Alex Gollner and discussed the state of our industry, the world of Apple Computer and our favorite editorial application, Final Cut Pro. We discuss a bunch of fun stuff including the “Open Letter to Apple” and what it means now that Tim Cook is stepping down and John Ternus will take the CEO chair at Apple. Surprisingly we don’t pan Premiere all that much. Don’t worry, we got Alex’s mic distortion sorted about 5 minutes in, but then, he went out of sync. Whatever… its color, it moves and its on the internet. Sorry about that.

You can find all the past podcast episodes on the [Final Cut Grill website](https://grill.fcp.cafe).

In random news, I came across this cool app - [WhatCable](https://github.com/darrylmorley/whatcable).

> A small macOS menu bar app that tells you, in plain English, what each USB-C cable plugged into your Mac can actually do, and why your Mac might be charging slowly.
>
> USB-C hides a lot under one connector. Anything from a USB 2.0 charge-only cable to a 240W / 40 Gbps Thunderbolt 4 cable, all looking identical in your drawer. macOS already exposes the relevant info via IOKit; WhatCable surfaces it as a friendly menu bar popover.

You can download for free on [GitHub](https://github.com/darrylmorley/whatcable).

---

**Jeff Asher**, from our awesome Final Cut Pro community has released his first app on TestFlight!

**PromptKit v1.5.0** contains the following changes:

**Facial Recognition:**
- New face detection feature that automatically identifies faces in your images
- Assign faces to named characters and manage them through a new Character Manager
- Faces are grouped and tracked across your media assets in the inspector

**Smart Collections & Folders:**
- New Smart Collections with customizable predicates to auto-organize assets
- New sidebar Folders support for manual organization
- Improved sidebar with better project and keyword row management

**Bug Fixes & Tweaks:**
- Various fixes to the asset detail view and keyword editor
- Improvements to comparison preview and asset card layout
- Asset import helper improvements
- Sidebar and keyword browser stability fixes

You can learn more and download on [TestFlight](https://testflight.apple.com/join/H87x62sH).

---

**CorridorKey by LateNite v1.0.0 (Build 9)** is now up on TestFlight.

It contains the following changes:

**🔨 Improvements:**
- **Screen Colour: Blue** now uses Corridor Digital's dedicated blue-screen MLX model (`CorridorKeyBlue v1.0`). Previously the renderer rotated blue footage into the green domain so the green-only model could process it. The new path feeds blue source straight into a model trained on actual blue-screen footage and produces noticeably cleaner mattes on hair, motion blur, and translucent fabric.
- Despill, edge decontaminate, and the chroma-prior alpha hint are now screen-colour aware throughout — every post-process stage operates on the user's chosen screen colour rather than always assuming green.
- Green-screen behaviour and quality are unchanged. The green model and pipeline continue to ship as the default.
- **Hint: Apple Vision Framework** now layers the Vision subject mask on top of the chroma prior. Vision's foreground-instance detector segments people, animals, and salient subjects but ignores generic foreground objects. On shots with props (a sword, an instrument, a piece of set dressing) those would previously fall out of the matte. The combined hint keeps Vision's strong subject signal where it fires and falls back to chroma everywhere else, so foreground props in front of the screen stay in the key.
- Every parameter row in the **Standalone Editor** inspector now shows a **↺ Reset to Default** button next to the value when it differs from the factory default, so a single click restores the factory default value without the user having to remember the original number.
- **Despill Strength** now also pulls matte alpha toward zero in pixels strongly biased toward the screen colour, matching the original CorridorKey reference's "premultiply despilled foreground by alpha" output convention. Previously, model-error pixels in the screen background showed up as a coloured halo on the composite — light blue at strength 0, greenish at strength 1 — because the despilled colour stayed bound to a non-zero alpha. Pushing the slider up now does what the name implies: the spill goes away, transparently.
- The **Standalone Editor** now auto-detects the **Screen Colour** from the first frame on import and sets the picker accordingly, so a blue-screen plate keys correctly without the user having to flip the popup first. The user's manual choice still takes precedence after import — the auto-detect only runs once per clip load.
- The Standalone Editor now remembers the last used **Quality**, **Hint**, and **Upscale Method** between sessions, so a user who's tuned their workflow doesn't have to re-pick the same three popups every time the editor opens. Per-clip parameters (sliders, screen colour) still start fresh — the Reset to Default affordance covers factory recovery for those.
- The Standalone Editor now also remembers the last-picked **Player Background** (checkerboard / white / black / yellow / red / custom colour / custom image) between sessions, so the preview opens with the same backdrop the user left it on. The custom-image bookmark already survived restarts. The new persistence covers the picker's current case so the choice itself is no longer reset to checkerboard on every launch.
- The **Player Background** picker now shows a small coloured swatch next to each preset (white / black / yellow / red) so the rows are visually distinguishable, and the **Custom Colour…** row mirrors the user's current swatch so the menu shows what you'll actually get without opening the colour wheel first. The previous icons were all rendered with the system foreground tint and were indistinguishable from each other.
- Quitting the **Standalone Editor** while an analyse pass is in progress now drains MLX's GPU stream and every Metal command queue before the process exits. Without this, Debug builds with Metal API Validation enabled would trip a `notifyExternalReferencesNonZeroOnDealloc` assertion when global pipeline state objects released while a command buffer still referenced them. Release builds were not crashing, but the lifecycle was racy - both paths are now deterministic.
- **Despill Strength** range expanded from 0–1 to 0–5 in both the Final Cut Pro inspector and the Standalone Editor. Pushing past 1 over-corrects the chroma in problem regions (heavy reflection on hair, dense motion-blur edges) and the new spill-alpha attenuation pulls the matte to zero in spill regions, so the over-correction lands as transparency instead of a garish anti-screen tint. The default stays at 0.5 - existing projects open identically.

This is still very much a work-in-progress, so ideas, feedback, comments and suggestions welcome!

Once our fancy new icon is ready, we'll release on the Mac App Store.

You can learn more on the [CorridorKey by LateNite website](https://corridorkeybylatenite.fcp.cafe).

---

**Sequence Shortener v1.0.2** is out now.

It contains the following changes:

- Added new mode: Target Duration. Specify the duration you want to get down to and let Sequence Shortner take more from longer clips and less from shorter clips
- Improvements resulting in fewer XML warnings on import

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/sequence-shortener/id6757253020).

---

**MC Auto Cut v1.0.3** is out now.

It contains the following changes:

- Improvements to the speaker detection algorithm
- New controls you to specify the speakers and and their angle relationship in your multicam clip, allowing you to choose different picture and sound sources

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/mc-auto-cut/id6761138330).

---

**Cut Shelf v1.0.2** is out now.

It contains the following changes:

- Improved iCloud Drive handling
- Fix to case where FCP reported a frame alignment error on import

You can download and learn more on the [Mac App Store](https://apps.apple.com/app/cut-shelf/id6757250209).
