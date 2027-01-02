# Tools

This page is dedicated to handy applications that can be used in conjunction with Final Cut Pro.

---

!!!
Something missing? Submit your favourite tools! [Learn more here!](/contribute/)
!!!

---

## A

### AAF Everything

![The AAF Everything workflow extension inside Final Cut Pro](/static/ss-aaf-everything-extension.png)

Final Cut Pro has no AAF export of its own. AAF Everything converts FCP projects for Pro Tools, Nuendo or any other DAW or NLE that reads AAF.

An included workflow extension exports AAF directly, without leaving Final Cut Pro. The standalone app also handles the reverse direction, from AAF back into Final Cut.

![The AAF Everything app: drop a timeline, choose the target format and what to include](/static/ss-aaf-everything.png)

Each channel can be written as a separate mono file, as Pro Tools and Nuendo expect. Media can be linked, collected into a single folder or embedded, with adjustable handles. MXF audio is converted to WAV.

![Media options: collect media, transcode MXF audio, separate combined channels, handles](/static/ss-aaf-everything-media.png)

Final Cut roles become named tracks that can be reordered, renamed, merged or excluded. A preview shows the resulting session before export.

![Roles become named tracks: reorder, rename, merge or leave out](/static/ss-aaf-everything-roles.png)

![Track layout preview of the finished session](/static/ss-aaf-everything-layout.png)

Audio placement is sample-accurate. Crossfades, fades, clip gain, volume and pan automation, markers and colours are carried over. Multicam clips, compound clips and auditions resolve to the active angle or take. Polyphonic field recordings keep their metadata. Tested with Final Cut Pro 13. Each conversion produces a short report.

Requires macOS 13 or later, Apple Silicon or Intel. The free demo covers the first 120 seconds of each timeline, no signup required. US$79, one-time purchase.

[Watch the extension in Final Cut Pro](https://youtu.be/Q2W9cj85Q6U)

[!button text="Visit Website" target="blank" variant="info"](https://aafeverything.app)

---

### AAF Look

AAF Look is a macOS utility for checking an AAF before you send it to sound. Select the exported AAF in Finder and press Space. The preview shows the tracks, flags missing linked audio, and shows where the AAF expected to find it. The full app adds a detailed report you can save as a PDF and share with the sound team.

The Finder preview stays free after the 14-day full-app trial. The full app is US$20, one-time. Requires macOS 14 or later and Apple silicon.

[See the Finder health check](https://parkstreetpostsoftware.com/press-kit/screenshots/look-03-quick-look-health-check.png)

[!button text="Visit Website" target="blank" variant="info"](https://parkstreetpostsoftware.com/aaflook)

---

### AAF Player

AAF Player opens an exported AAF as a playable timeline. Load the reference movie to listen against picture without importing the AAF into a DAW. You can solo tracks to spot-check dialogue or music, inspect fades and clip gain, and see timecode and markers.

If the mixer only needs a cue or a handful of clips, select them and export Broadcast WAVE files with handles or a smaller AAF. The original AAF and its media are left untouched.

US$80, one-time, with a fully functional 14-day trial. Requires macOS 14 or later and Apple silicon.

[See playback against reference picture](https://parkstreetpostsoftware.com/press-kit/screenshots/player-08-picture-sync.png)

[!button text="Visit Website" target="blank" variant="info"](https://parkstreetpostsoftware.com/aafplayer)

---

### AAFx

Send a Final Cut Pro timeline to Pro Tools without losing a role or a
timecode. AAFx reads an FCPXML or a `.fcpxmld` bundle and writes a
self-contained AAF: the audio essence travels inside the file, so the
mixer can open the session without ever seeing your rushes.

Every role and subrole becomes a named Pro Tools track. Dialogue opens
the session, then the roles you created in Final Cut, then effects and
music. Clips of the same role that overlap take neighbouring sub-tracks
instead of piling up.

Each region carries the source timecode of its own rush, which keeps
conforming possible months later. When a drive is offline, AAFx names
every missing file, its role, how many clips use it and the volume it
expects — then relinks by source timecode and exact duration rather
than by filename, so two rushes with the same name from different
shooting days can never be confused.

Pro Tools only reads mono audio essence inside an AAF, which is why an
interleaved stereo region turns into saturated noise. AAFx splits every
source into one mono track per channel that actually carries sound, and
discards silent channels — a 16-track field recording does not flood
the session with 16 empty tracks.

Multicam clips are resolved to their active audio angles, compound
clips are expanded, and clips whose audio you disabled in the edit stay
out of the AAF. Handles are adjustable from zero to thirty seconds.

Nothing is installed on your Mac: Python and the audio extractor travel
inside the application. No Homebrew, no ffmpeg, no Terminal. Nothing
leaves your machine.

Requirements

- macOS 11 or later
- Final Cut Pro 10.4 to 12.3, FCPXML up to 1.14, `.fcpxml` and
  `.fcpxmld` bundles
- Pro Tools for AAF import, via File > Import > Session Data

Complete seven-day trial, no watermark and no credit card. One-off
price, no subscription: 79 € for a single Mac, 139 € for four
simultaneous floating seats.

[!button text="Visit Website" target="blank" variant="info"](https://aafx.app/)

---

### AI Video Production Toolkit

839 Studio’s free, open-source Python toolkit uses a transcript or a frame-based cut list to build a linked FCPXML 1.13 timeline, a vertical MP4 and a separate SRT file from one constant-frame-rate source.

Remove the second shot in the [six-second browser demo](https://blacksnapback13-max.github.io/ai-video-production-toolkit/) to see the last caption move to 2 seconds. Download the revised plan and build the files locally with Python 3.10+ and FFmpeg.

The sample XML passed Apple’s FCPXML 1.13 DTD check. Import into Final Cut Pro is still unverified.

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/blacksnapback13-max/ai-video-production-toolkit)

---

### Arctic

![](/static/fclm.png)

!!!
On 2nd April 2024, Hedge took over development of Final Cut Library Manager, and renamed it **Arctic**.<br />
<br />
You can read their blog post: [A new home for Final Cut Library Manager](https://blog.hedge.video/a-new-home-for-final-cut-library-manager/).
!!!

Arctic (formerly known as Final Cut Library Manager) instantly displays all of the Final Cut Pro X libraries that it finds on your Spotlight-indexed drives. When a Library references external media Arctic will automatically create a group to clearly present the distribution of these media files across your system. You can also add other sources : including external disks, or folders, including those not indexed by spotlight.

[!button text="Visit Website" target="blank" variant="info"](https://hedge.co/products/arctic)

---

### ATEM Exporter

**ATEM Exporter** is a native Swift + Swift UI Mac Application that listens to a [Blackmagic ATEM switcher](https://www.blackmagicdesign.com/products/atem), and logs all the camera changes.

> [:icon-desktop-download: Click here to **buy** on the **Mac App Store**](https://atemexporter.fcp.cafe/buy/)

![](/static/atem-exporter-demo-data.png)

You can export the camera changes as a Final Cut Pro `FCPXML`, to use in Final Cut Pro or Blackmagic DaVinci Resolve.

You can export a **Program Cut**, which allows you to use your program feed from an external recorder (such as a [Blackmagic HyperDeck](https://www.blackmagicdesign.com/products/hyperdeck)), and add cut points each time there's a camera change.

![](/static/atem-exporter-program-cut.png)

You can also export a **Multicam**, which allows you to use your program feed as well as any ISO (i.e. independent camera) recordings, and export a Multicam clip for Final Cut Pro or DaVinci Resolve.

![](/static/atem-exporter-multicam.png)

ATEM Exporter was built in a few hours during a live event, and has **only** currently been tested in a real-world live production using an **Blackmagic ATEM Constellation 8K**, Blackmagic HyperDeck's and AJA recorders for ISOs - so we welcome any user feedback for other ATEM's!

You can learn more on the [ATEM Exporter website](https://atemexporter.fcp.cafe).

---

### Audio Design Desk

Audio Design Desk is to audio software what Pro Tools was to the tape machine. It’s an entirely new breed of Digital Audio Workstation that artists can play like an instrument, revolutionizing the process of adding music and sound effects to picture and cutting down what can typically be a full day project to just a few minutes. It comes bundled with 75,000 sounds embedded with patent-pending Sonic Intelligence™, using AI-assisted content creation tools to enable filmmakers, sound designers, composers, and creators to produce cinema-quality compositions at the speed of thought, giving them a level of creative control that is unmatched by any other software.

[!button text="Visit Website" target="blank" variant="info"](https://add.app)

---

### AudioRefine

Removes fan, AC, traffic and cafe noise from voice recordings. Clean the clip before you import it into Final Cut Pro, or clean the finished export. It works with audio files and with MP4, MOV, MKV and WebM video. The picture is copied as it is and only the sound changes.

It's useful when Final Cut Pro's built-in Voice Isolation leaves the voice sounding thin. You can [compare both on the same noisy clip](https://getaudiorefine.com/comparisons/), along with 10 other results. The test was made by AudioRefine's developer.

Everything runs offline on your Mac. It's made for speech, so music and quieter background voices may be reduced. It doesn't read or change Final Cut Pro libraries.

Requires Apple silicon and macOS 14 or later. US$29.99 once, with a 7 day free trial. Also available on the [Mac App Store](https://apps.apple.com/app/audiorefine-ai-noise-remover/id6831219211).

![AudioRefine cleaning a video on a Mac](/static/audiorefine-window.jpg)

[!button text="Visit Website" target="blank" variant="info"](https://getaudiorefine.com)

---

### AutoGhost

**Drop in your camera and audio files. Get back a finished multicam episode.**

AutoGhost is a Mac app that edits multicam interviews and podcasts for you. It syncs the cameras by sound, works out who is speaking (even when everyone is on one audio track), cuts to the right camera, removes long pauses and evens out the voices.

With **AutoGhost Studio** you can then add name graphics, your logo, intro, outro, breaks and music, fix any cut by hand, and export the finished video, horizontal or vertical. Prefer to finish in Final Cut Pro? AutoGhost hands you the edit as a multicam project instead.

- Learns a regular show's style from one to three finished episodes, then edits new ones the same way.
- Works in English and Arabic, including right-to-left name graphics.
- Everything runs on your Mac. No uploads.

USD$19.99 a month, USD$149.99 a year, or USD$299 once for a Lifetime licence. 7-day free trial.

[!button text="Visit Website" target="blank" variant="info"](https://autoghost.studio/?ref=fcpcafe)

---

### AVE

**Build a rough cut on your Mac and finish it in Final Cut Pro.**

Import your footage into AVE, describe the cut you want, then adjust it on the timeline. Export FCPXML with the source clips, trims, gaps and supported audio levels. Captions can transfer as editable subtitles or Basic Titles, and you can include the original media for a portable handoff. The export panel shows what won't transfer, including complex graphics and effects.

Made by Tiny Things. Requires macOS 14 or later on Apple silicon. The seven-day Pro trial doesn't require a card.

[!button text="Final Cut Pro handoff guide" target="blank" variant="info"](https://www.aivideoeditor.app/guides/export-ave-timeline-to-final-cut-pro/)

[!button text="Visit Website" target="blank" variant="info"](https://www.aivideoeditor.app/)

---

## B

### Backups for Final Cut Pro

![](/static/ss-back-ups.png)

Ever had an FCP X library corrupted so you can't launch it? Ever gone down an editing path you didn't like and find you can't undo it? Backups for Final Cut Pro will get you out of such situations.

Install it before you need it!

Backups for Final Cut Pro is like Time Machine® for Final Cut Pro X®! It performs timed and manual snapshots of your FCP X Libraries, Projects and Events.

[!button text="Visit Website" target="blank" variant="info"](http://npassociatesllc.com/backupsforfcp/)

---

### Basecut

Auto edit your own footage. Say what the film is, get an edit you can change.

Basecut is a desktop app. Say in your own words what the film is and how it should feel, and you get a first edit to change shot by shot. On a Mac you can send it to Final Cut Pro. It also sorts every clip as a hero, keeper, maybe or skip and matches your cameras. Sorting and color run on your computer by default. No native ARRIRAW or REDCODE R3D yet. 14-day free trial with 5 exports, then paid.

[!button text="Visit Website" target="blank" variant="info"](https://basecut.app)

---

### BeatMark Pro

Automatic Music-Driven Video Editing for Final Cut Pro.

:::review
<span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span>

This software is awesome. Beautifully built, and incredibly useful.

_Chris Hocking - 3rd June 2023_
:::

[!button text="Visit Website" target="blank" variant="info"](https://ulti.media/beatmark-pro-automatic-music-driven-video-editing-for-final-cut-pro/)

---

### BitMatch

BitMatch is a free, open-source Mac app for backing up camera cards before importing footage into Final Cut Pro.

Choose a card, a working drive and a backup drive. In Standard mode, BitMatch reads each copy back and compares its SHA-256 checksum with the source. You can queue the next card while the first is copying and export a transfer report for the editor.

[!button text="Visit Website" target="blank" variant="info"](https://bitmatchapp.github.io/)

---

### Builder NLE

There's a new app on the Mac App Store! Introducing **Lumberjack System Builder NLE**!

![](/static/builder-nle.jpg)

On the anniversary of the release of Apple’s Final Cut Pro X, [Lumberjack System](https://lumberjacksystem.com) has released their Text Based Editing app as a **one-off purchase** in the Mac App Store.

The original and most complete Text Based Editing solution for Final Cut Pro has long been available as part of the Lumberjack System Membership. This version makes Builder NLE more easily found, and more accessible to Final Cut Pro users who want a complete Text Based Editing environment for Final Cut Pro.

Builder NLE in the Mac App Store is the same app that is available through the membership, but without access to the wider Lumberjack live logging tools. It continues to include unlimited free transcription in 16 languages, closed caption support on Stories, unlimited stories, a comprehensive Keyword Manager, and extremely powerful search and filter tools to get you to your stories faster.

You can learn more about [Lumberjack Builder](https://www.lumberjacksystem.com/builder-nle-2/).

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/us/app/builder-nle/id6450122801?mt=12)

---

## C

### Canister

**Canister** takes the hassle out of LTO.

:::review

So easy... it's like LTO for Dummies.

_Keenan J. Mock, LightIron_
:::

[!button text="Visit Website" target="blank" variant="info"](https://hedge.video/canister)

---

### Capacitor

**Capacitor** allows you to easily convert between FCPXML versions.

For example, if you're working on **Final Cut Pro 10.7**, but you have an online artist on an older Autodesk Flame, you can convert from FCPXML `v1.11` to `v1.9`.

Or if you have an old FCPXML in your archives, you can upgrade from `v1.8` to `v1.10`.

Because Capacitor ensures it outputs FCPXML following Apple's strict DTD rules, you can also use Capacitor to "clean" FCPXMLs.

Learn more [about Capacitor](https://capacitor.fcp.cafe).

---

### Caption Burner

![](/static/captions-window.jpeg)

Caption Burner is a plugin for Final Cut Pro, Premiere Pro, After Effects and Motion that lets you burn captions and subtitles into your video.

Caption Burner helps deliver video for platforms such as Instagram® that do not allow caption information to be submitted as metadata.

[![](/static/caption-burner.jpg)](https://www.youtube.com/watch?v=eh5TjCssOo8)

[!button text="Visit Website" target="blank" variant="info"](https://fxfactory.com/info/captionburner/)

---

### Caption Converter

![](/static/window_import.jpeg)

Caption Converter is an app for macOS that lets you import, export, edit and translate caption and subtitle information in the following formats: iTunes Timed Text (iTT), WebVTT (VTT), SubRip (SRT), SubViewer (SUB), Adobe Encore Script and Adobe Premiere Pro Markers (CSV).

[![](/static/caption-converter.jpg)](https://www.youtube.com/watch?v=2VOY70LfA-4)

[!button text="Visit Website" target="blank" variant="info"](https://fxfactory.com/info/captionconverter/)

---

### Captionator for Final Cut Pro

Captionator for Final Cut Pro uses the hardware inside your Mac to automatically generate captions and high energy titles like you see on all the biggest YouTube and TikTok videos. You can easily keyframe or animate individual words, or entire sentences.

[!button text="Visit Website" target="blank" variant="info"](https://apps.apple.com/us/app/captionator-for-final-cut/id1627843786?mt=12)

---

### Change List X

Finally, you reached picture lock and send the project off so the sound department can start work. Which they do. Except a week or two later, there’s just “a few minor changes when the director took another pass”…

And that’s where a Change List comes in. Because “Final” is never “Final” and “Locked” is regularly “Unlocked” again.

Change List X analyses two Final Cut Pro X Projects and produces a change list comparing the Primary Storylines of the two versions of the edit.

- The report lists the changes that need to be made to the initial cut to match the new edits, step by step
- The report can be created as a PDF, tab-separated text file, or both
- Report times can be shown as either Timecode, Feet+Frames or Frame Count
- Change List X can also create a change pull list (for new footage added to the timeline) and a change discard list (for footage that needs to be removed from the timeline)

What is a Change List and who uses them?

A Change List lists changes made between one edit and another version of the same edit. This comes into play when you’ve handed over the “Final” version to VFX, post audio and a color pass.

Inevitably there will need to be some additional edits, for whatever reason. Another pass by the Director, Studio suggestions, feedback from a focus group: it’s inevitable.

Except those teams have already moved ahead with their jobs and have complex projects built around the timing of the first edit. They can’t take the new edit and start over. What they need are the steps to convert the version they been working on, to the latest revision: how many frames trimmed here, or added there; which shots have been added, and which deleted or replaced.

The Change List is the step-by-step instructions to convert the current project to conform to the new edit. This is frequently a manual process but there are advanced tools that use the text-based change list to automate the changes.

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/au/app/change-list-x/id694746044?mt=12)

---

### Cinecred

Create beautiful film credits without the pain.

Licensed under the GPLv3, everyone can use Cinecred free of charge forever. The source code is publicly available in a GitHub Repository. Contributions, bug reports, and suggestions are welcome!

#### Use Your Favorite Spreadsheet Editor

Cinecred can read the raw credits data from a Credits.xls(x) (Microsoft Excel), Credits.ods (OpenOffice/LibreOffice Calc), or Credits.csv file. Edit it with your preferred spreadsheet tool, integrating perfectly with the rest of your production workflow. Need to add a credit or fix a typo later on? Just change the spreadsheet!

#### Live Visualization

While editing the credits data and its styling, Cinecred continually updates an interactive visual preview and indicates any problems with the Credits file. Optional layout guides (press the red button in the screenshot) make both learning Cinecred and styling your credits dead easy.

#### Interactive Styling

All the styling options Cinecred provides might seem overwhelming at first. But the interactive nature of Cinecred—including contextual input, live application of changes, and easy reverts—make it intuitive and fun to play around with different settings and thereby explore and learn Cinecred’s styling system. In addition, a comprehensive User Guide is readily available.

#### Get Started Immediately

Cinecred initializes new projects with a template that covers many common use cases. Start entering your credits straightaway and learn how to further customize them as you go.

#### Flexible Design

In addition to standard use cases, Cinecred’s flexible styling system enables a wide range of layouts and designs. Whatever you have in mind, Cinecred can likely assist you in implementing it.

#### Your Desired Runtime

Have to add another name, but the score has already been recorded and synced to the earlier version? Just tell Cinecred the desired runtime of the whole credits or specific sections, and it will shrink vertical gaps to exactly match it—without resorting to shimmer-prone fractional scroll speeds. Test it yourself and press the red button in the screenshot!

#### Play Back at Any Time

Want to watch your credits in motion to verify your latest changes? Just like your favorite editing suite, Cinecred offers instant real-time playback at any time. No need to wait for your credits to render out. Also supported are the JKL shuttle keys.

#### Manifold Delivery Options

Does your post-production workflow require ProRes, PNG sequences, or even TIFFs which you animate yourself? Do you want to send around PDFs of the credits for checks? No matter what the need, Cinecred probably has you covered. Expand the red dropdown in the screenshot to see all supported formats.

#### Cinecred Is Not Opinionated

Cinecred was specifically designed to cater to every user’s needs as fully as possible, without adding bloat, making it hard to use, or requiring a steep learning curve.

[!button text="Visit Website" target="blank" variant="info"](https://cinecred.com)

---

### Cleanterview

Cleanterview helps you to clean up effectively and efficiently the audio track of your videos, ideal for interviews, for video-selfie, for any occasion when there is someone talking and… you want to hear it and make it sound better!

[!button text="View on Mac App Store" target="blank" variant="info"](https://ulti.media/cleanterview/)

---

### CommandPost

**The Swiss Army Knife for Post Production Professionals**

CommandPost is a **free** and [open source](https://github.com/CommandPost/CommandPost/blob/develop/LICENSE.md) macOS application that makes your post production and editing life faster and more fun.

![](/static/commandpost-hero.jpg)

It adds **hundreds** of features to Apple’s [Final Cut Pro](https://www.apple.com/final-cut-pro/) to make it even better and more enjoyable to edit with.

It has **extensive** control surface support - allowing you to control your Mac anyway you want. It's also fully **native on Apple Silicon**.

It's been downloaded over **[258 thousand times](https://hanadigital.github.io/grev/?user=commandpost&repo=commandpost)**, and there are over **[3 thousands members](https://www.facebook.com/groups/commandpost/members)** in our active [Facebook Community](https://www.facebook.com/groups/commandpost/).

We also have a growing [Discord community](https://ltnt.tv/discord).

It's been used for projects at **Netflix**, **Pixar** and the **BBC**. People at companies such as **Apple**, **Avid** and **Adobe** use it daily.

All of the 2024 **Apple WWDC** videos were graded using Tangent panels in Final Cut Pro controlled by CommandPost. 🥳

[!button text="Visit Website" target="blank" variant="info"](https://commandpost.io)

---

#### User Quotes

> _“ Titles to Keywords is a huge timesaver when editing complex scenes. Couldn’t live without it anymore. And directors love that every delivery of any line from any take is just one click away! ”_<br />
> **[Knut Hake](http://www.knuthake.de)** <font size="2">- _Editor on Netflix's Blood Red Sky_</font>

> _“ CommandPost and FCP are so intertwined on my day to day that I see them as one app! ”_<br />
> **[Marcos Castiel BFE](http://www.marcoscastiel.com/)** <font size="2">- _Editor on Netflix's Turn of the Tide_</font>

> _“ Command Post started as a FCPX utility but it goes further than that. You can use it to map almost any function to supported hardware devices to work with any app like a BMD Speed Editor and Avid Media Composer! ”_<br />
> **[Marc Bach](https://www.interfacelab.tv)** <font size="2">- _Editor & Colourist_</font>

> _“ Chris's support is the best you will find anywhere on the planet. He was proactive and able to implement features for me on the spot. 5 STAR product 5 STAR support. ControllerMate is what I used to use. CommandPost is faster and easier. ”_<br />
> **[Ross Batten](https://www.roscoaudio.com.au)** <font size="2">- _Senior Sound Designer (ProTools)_</font>

> _“ Search Console is like Spotlight on steroids. It can quickly find and execute any obscure command, NLE and OS-wide, fire up keyboard makros (scripts), and especially, find and place Effects and Effect Templates, directly onto selected clips in my FCP timeline. It constantly saves me clicks. ”_<br />
> **[Florian Duffe](https://florian-duffe.de/en/flow-en/)** <font size="2">- _Editor_</font>

> _“ CommandPost is so many things for so many people. For me it is a Final Cut Pro automation system that unlocks hidden features and uniquely supports advanced workflows. CommandPost’s secret weapon? Deep connections with the postproduction community which mean that it constantly improves as the needs of editors and post professionals evolve. ”_<br />
> **[Alex ‘4D’ Gollner](https://alex4d.com)** <font size="2">- _Motion Template Creator_</font>

> _“ Chris, you have no idea how helpful your Titles to Keywords toolbox has been on our latest production. Without the toolbox these 2-3 hour long timelines (around 900 keywords) would have been nearly impossible to tag with the FCP built in way. It's very long scenes with around 50 lines of text for all characters. ”_<br />
> **[Sam Pluemacher](https://www.imdb.com/name/nm10223233/)** <font size="2">- _Assistant Editor on Netflix's Blood Red Sky_</font>

> _“ As someone who doesn’t like clicking to do things, CommandPost makes my work much more likeable! ”_<br />
> **[Oli Frost](https://olifro.st/)** <font size="2">- _Editor_</font>

> _“ CommandPost supports my Loupedeck, Stream Deck and Razer devices with advanced Final Cut Pro integrations. Eliminating the need for multiple apps and reducing complexity. ”_<br />
> **[Sam Pluemacher](https://www.imdb.com/name/nm10223233/)** <font size="2">- _Assistant Editor on Netflix's Blood Red Sky_</font>

> _“ CommandPost is the first thing you should install If you like to tinker. This genius app extends Final Cut Pro in all kinds of ways, enabling advanced workflows, automation, and even integration with external hardware such as MIDI controllers. Recommended. ”_<br />
> **[Iain Anderson](https://iain-anderson.com)** <font size="2">- _Author of Final Cut Pro Efficient Editing_</font>

---

### Compressor Repair

![](/static/compressor-repair-logo.png)

Compressor Repair checks for problems that could be preventing Compressor from operating correctly. It checks for missing files, incorrect permissions, an invalid hostname, and attempts to manually start the qmasterd process.

[!button text="Visit Website" target="blank" variant="info"](https://www.digitalrebellion.com/compressorrepair/)

---

### Conform

Conform converts Final Cut Pro `.fcpxml` and `.fcpxmld` files to Final Cut Pro 7 XML (XMEML v5) for import into Adobe Premiere Pro. It reads FCPXML v1.6 to v1.14.

Conform also creates a report listing known items that may look or behave differently in Premiere Pro. Each entry includes the item name, timecode and affected range, and the same ranges are marked in the converted timeline. Title text and line breaks become editable text in Premiere Pro.

The 3D appearance of Motion templates, title tracking and leading, and transitions other than Cross Dissolve are not translated. DaVinci Resolve has not been tested. Current versions of After Effects do not import the generated XML, and Avid is not supported.

Conform is made by ZUNO WORKS K.K. and requires macOS 14 or later on an Apple Silicon Mac. The direct-download version is signed with an Apple Developer ID and notarised by Apple. You can analyse a project and export one XML for free. A licence is a one-time purchase.

[!button text="Visit Website" target="blank" variant="info"](https://conform.zunoworks.ai/en/)

---

### Creator Companion PRO

Grade by video role, build YouTube chapters, and archive only the media your edit actually uses.

![Creator Companion PRO's archiving step: roles to trim, trim handles and minimum segment length](/static/creator-companion-pro-disk-space.jpg)

Creator Companion PRO is a Mac app for the end of a Final Cut Pro project, when the edit and the music are done. It reads your FCPXML export and writes a new one. No plugins are involved.

- **Grading by video role:** one colour effect per role, for example one grade per camera, applied to every clip at once. Save the assignments as presets for the next project.
- **YouTube chapters and description:** chapter markers become YouTube chapters and a ready-to-paste description. Optionally, chapter names and descriptions come from your script as a TXT file.
- **Archiving:** every clip is trimmed to the parts used in the edit, plus a handle of 5 to 30 seconds, and re-encoded as HEVC on the Apple Silicon hardware encoder. You get an `.fcpxmld` bundle that opens with every edit in place. You choose per role what gets trimmed, so A-roll can stay complete. On my own projects this saved 12 % to 47 % of storage.
- **What it leaves alone:** RAW formats, multicam and compound clips, speed ramps and audio files are copied in full.

[![Creator Companion PRO walkthrough on YouTube](/static/creator-companion-pro-video.jpg)](https://www.youtube.com/watch?v=ABUwFiU49DM)

Creator Companion PRO is a one-time purchase of $49.99, sold as a notarised download. It requires macOS 26.3 or later and an Apple Silicon Mac. The grading and YouTube tools are also available as [Creator Companion for FCP](https://apps.apple.com/app/creator-companion-for-fcp/id6772694748) on the Mac App Store: free with a default effect, custom effects via in-app purchase. Archiving is PRO only, because it needs a bundled ffmpeg that the Mac App Store doesn't allow.

Made by Dirk Roder, a travel and sports YouTuber ([21hemoon](https://www.youtube.com/@21hemoon)). How and why he built it: [Developer Case Study](/developer-case-studies/creator-companion).

[!button text="Visit Website" target="blank" variant="info"](https://21hemoon.com/creatorpro/)

---

### Csv to Motn Generator

A batch program for Apple Motion. For generating a lot of motion files based on a template. Perfect for bumpers, conference intros, supers(lower 3rd), commercial spots (end posters or the whole thing), graduation yearbooks, information videos or even use it at the house of worship for bible texts.

Input is taken from a CSV file, with all the names and info. Drop it on CSV to motion generator and drop a motion project into it as well, now set up the patching of fields and choose your output folder. Csv to Motn Generator now starts to output one .motn file per line (row) from the CSV file.

[!button text="Visit Website" target="blank" variant="info"](https://www.htjelta.com/csv-to-motn/)

---

### Cuefold Studio

Correct guest names once in the captions for a full interview in Final Cut Pro. Export the video and a matching SRT, then load both into Cuefold Studio to reuse those corrections across short clips. If you don’t have captions, Studio can transcribe English speech locally in desktop Chrome.

Studio suggests cuts based on wording and pauses. Review the words and cut points, then export up to five clips in one batch. You can burn captions into vertical videos or import a clean MP4 and its matching SRT into Final Cut Pro for finishing. MP4 export depends on browser codec support, with WebM as a fallback.

The standalone app costs £15 once per editor. Select **Preview** on the product page for a free 44-second demo, a finished vertical clip, its SRT and a single-clip subtitle trimmer.

[!button text="Visit Website" target="blank" variant="info"](https://payhip.com/getcuefold)

---

### CueSeoul SRT Checker

Before importing a translated SRT into Final Cut Pro, paste the text into CueSeoul or open a UTF-8 file. The free browser tool flags lines over 21 characters if they contain Hangul and over 42 otherwise. These thresholds are CueSeoul’s editing suggestions.

Select **Load example** and then **Check SRT** to see a 200 ms overlap. The export preview shortens the first caption. If two speakers start together, the checker asks you to edit the timing before you can download a copy.

[!button text="Visit Website" target="blank" variant="info"](https://cueseoul.minihippo9.chatgpt.site/#check)

---

### Cutler

Claude or ChatGPT does the assistant editor's work: syncs, logs, picks selects and builds a first cut, then hands Final Cut Pro a real project.

![A Final Cut Pro library after Cutler: keyword collections, flagged defects, and Selects and Unused smart collections](/static/cutler-final-cut.jpg)

Cutler is a Mac app that connects your own Claude or ChatGPT to your footage. Point it at a folder of rushes. It transcribes everything on your Mac, syncs sound by waveform (no timecode needed), builds multicam clips, flags soft, dark and shaky takes, and logs keywords and selects. The AI then proposes a first cut with a reason for every clip, and brings the judgement calls back to you as questions instead of guessing.

![Cutler's cut page: the AI explains its choices on the left, and the proposed cut lists a reason for every clip on the right](/static/cutler.jpg)

The result is a Final Cut Pro project, not a render: an editable timeline with roles, keywords and native multicam, pointing at your original media where it already lives. Nothing is installed into Final Cut Pro, and every FCPXML is validated against Apple's DTD before Final Cut Pro sees it.

![Cutler's panel inside the Claude app: the cut as picture, cover, motion and music lanes, with the decisions Claude made](/static/cutler-claude.jpg)

- **Your AI, your plan:** works through Claude Code, the Claude app, Codex in the ChatGPT app, or Cutler's own window signed in with your ChatGPT account. No API key and no credits. Cutler has no AI of its own and adds nothing to your provider's bill.
- **Local where it matters:** transcription (Whisper) runs on your Mac and video files are never uploaded. When the AI looks at shots, it sees still frames through your own account, or through a local model (Qwen) on Macs with 32 GB of memory or more.
- **Plain-language changes:** ask for "tighten it to four minutes" or "why this take?", and only what you ask for changes.
- **Other NLEs:** Premiere Pro and DaVinci Resolve XML export is in beta, included in every licence.

[![Cutler in 90 seconds, on YouTube](/static/cutler-video.jpg)](https://www.youtube.com/watch?v=gj-KTVQq580)

The app is code-signed and notarized. It's a one-time purchase (€25 for the first 100 founder licences, with 12 months of updates included; the app keeps working after that, no subscription) with a 7-day free trial of the full app, no card needed. Requires an Apple Silicon Mac running macOS 14 or later.

Made by Erik Lindgren, an editor in Cascais, Portugal, with over 20 years of cutting, mostly in Final Cut Pro. The FCPXML import lessons from building Cutler are published as an open-source skill on [GitHub](https://github.com/erikvideos-tech/fcpxml-field-notes). Learn more at [cutler.miracontents.com](https://cutler.miracontents.com/?ref=fcpcafe).

[!button text="Visit Website" target="blank" variant="info"](https://cutler.miracontents.com/?ref=fcpcafe)

---

## D

### DeliveryCheck

After exporting a batch of videos from Final Cut Pro, compare the files with a CSV of expected filenames, dimensions, frame rates and captions. For example, a vertical cut might have the right filename but the dimensions of the landscape master.

DeliveryCheck flags missing files, byte-identical copies, technical mismatches and timing issues in SRT and WebVTT files. It exports an HTML report and a CSV inventory. It doesn't read Final Cut Pro libraries or replace a playback check.

The US$29 one-time download runs offline in desktop Chrome on macOS. It checks up to 250 files per batch, including captions, without uploading footage.

[!button text="Visit Website" target="blank" variant="info"](https://whop.com/deliverycheck/video-delivery-check/)

---

### Detail: Video Studio

Record, remix, and share inspiring video in minutes. Supports exporting to FCPXML.

Detail turns your M1/M2 Mac into a powerful, all-in-one video production studio. Whether you’re creating an engaging online course, an immersive video podcast, or a polished product demo, Detail makes video production simple for everyone.

Shoot Once. Record Everything.
- Record your camera and screen, or multiple camera angles at the same time, in one take.
- Connect your iPhone or iPad to instantly upgrade your video, or use any USB camera, capture card, or webcam.
- When you hit record, Detail captures everything in sync so you never miss a moment.

Shoot Once. Remix Everything.
- Get total flexibility with magic canvas — Seamlessly switch from horizontal to vertical video, or remix your shots to create truly dynamic content.
- Split, cut and reorder your clips, or swap out a whole scene for a better take.

Shoot Once. Share Everywhere.
- Record horizontal and vertical video at the same time.
- Turn your long-form content into bitesize, shareable clips with automatic AI-generated video highlights.
- Easily export videos and clips to share with your audience, your editor or your team.

Get started in seconds.
- Kickstart your next video with tons of free, customizable templates.
- Detail works with the camera(s) you already have so all you have to do is hit record.

One simple app. Everything you need.
- iOS companion app: With Detail for iOS you can use your iPhone or iPad as a high-quality camera with your Mac. Connect multiple iOS devices over WiFi or USB and use any lens on your device.
- Make every shot the perfect shot: AI-powered auto framing means the camera stays on you.
- Live video: Go live on your favorite streaming platform directly from Detail or use Detail as a webcam for work calls, presentations and meetings.
- Get creative: Bring your videos to life with custom branding. Add titles, text, backgrounds, and images.
- Plan and produce: Set up your scenes before you record and spend less time on your edit.

[!button text="Visit on Mac App Store" target="blank" variant="info"](https://apps.apple.com/us/app/detail-video-studio/id6443923358?mt=12)

---

### Doza Assist

Local-first AI transcription and story editing for interview footage. Learns how you tell a story from your own finished work. Runs on your Mac. Nothing uploads by default.

![Doza Assist app window showing a transcribed interview with speakers labelled and selects marked](/static/doza-assist.jpg)

Doza Assist is built for editors who cut long-form interviews: documentaries, podcasts, corporate, journalism, events. Export an FCPXML from Final Cut of either a project or a whole event (so you can transcribe every raw clip before anything is on a timeline), drop it in, and it transcribes everything on-device in 100+ auto-detected languages with speakers labelled. FCPXML versions 1.8 through 1.15 (Final Cut Pro 13) and `.fcpxmld` bundles are read directly. Multicam and synchronized clips are parsed with their structure intact, and the transcript runs in timeline time, so every word lines up with the timecode you cut at.

Search every word, or ask in plain language ("the three best lines about the launch"), tag selects with a 5-colour highlighter, and trim each one to the exact word. One click sends a selects sequence (or colour-coded markers on the original timeline) back to Final Cut Pro, which opens it automatically.

- **Local-first:** transcription, Speaker ID, analysis and chat all run on Apple Silicon by default. Works with Wi-Fi off. No per-minute fees, no upload queue, no credits. If you want a bigger model for specific tasks, you can optionally plug in your own Claude or OpenAI API key. It's off unless you turn it on.
- **Story tools:** ranked soundbites, Story Brief (narrative beats across multiple interviews), Quote Sheet (PDF or Word), Collections across a series or season, and batch processing.
- **Your editorial voice, not a template:** drag in videos you've already edited and My Style analyses how you cut, so the moments it ranks and the sequences it builds follow your structure, your pacing, how you open and what you let breathe. Per-client profiles keep each brand's voice distinct.
- **Round-trip:** FCPXML back to Final Cut Pro. Also exports for Premiere Pro and DaVinci Resolve.

![Doza Assist Studio: a client's pick comes back into the project with their name and note on it](/static/doza-assist-studio.jpg)

**Doza Assist Studio** adds Share. Send your client, producer or co-editor one link, they highlight the moments they want in the transcript in any browser, and every pick lands in your project as a select with their name on it, ready to send to Final Cut Pro. No timecodes typed into a doc, and they don't need an app or an account. Your video never uploads: a link carries compressed audio and text only. Watch the [Studio tutorial](https://vimeo.com/1250832938/136f85a7a4).

The app is code-signed and notarized, built on an open-source core. Doza Assist is a one-time purchase (USD$199, first year of updates included, no subscription) with a free trial that runs every feature on the first 2 minutes of each file. Available direct or on [FxFactory](https://fxfactory.com/info/dozaassist/). Studio is a subscription (USD$29 a month or USD$299 a year) and includes every update; its free trial includes two share links. Requires macOS on Apple Silicon (M1 or later).

Made by Chris Cardoza, a documentary editor with 15 years cutting docs and branded content. Learn more at [doza.ai](https://doza.ai/?ref=fcpcafe).

[!button text="Visit Website" target="blank" variant="info"](https://doza.ai/for/final-cut-pro/?ref=fcpcafe)

[!button text="Doza Assist Studio" target="blank" variant="info"](https://doza.ai/studio/?ref=fcpcafe)

[!button text="View on FxFactory" target="blank" variant="info"](https://fxfactory.com/info/dozaassist/)

---

### Doza Cuts

Automatic camera switching for multicam podcasts, interviews and panels. Doza Cuts listens to every mic, watches every camera and cuts to whoever is talking. Runs on your Mac. Nothing uploads.

![Doza Cuts with a three camera, two mic episode loaded and the Conversational style picked](/static/doza-cuts.jpg)

Export your multicam clip from Final Cut Pro as XML, drop it on Doza Cuts, pick a style and press Cut it. An hour long episode is cut in a couple of minutes, and the result opens back in Final Cut Pro as a new project of real multicam cuts, so you can change any angle in the Angle Viewer. Your original multicam and your media are never touched.

- **Styles:** Conversational, Fast, Interview or Custom. A style sets the shortest shot, how long a reaction holds, when crosstalk goes to the wide and how often a long answer gets a punch-in.
- **Any mic setup:** a mic per speaker works best, but it also handles one recorder's multitrack file, lavs plugged into a camera, camera audio only, or a single shared mic, where it tells the voices apart and matches each to a camera by watching the mouths.
- **Easy to fix:** Swap cameras corrects a wrong face, and Change style recuts the episode without listening to it again. Punch-ins are transforms you can reset in the Inspector.
- **DaVinci Resolve too:** switch Edit in to Resolve and you get a flattened timeline with your mics connected underneath.

[![Doza Cuts in 47 seconds, on Vimeo](/static/doza-cuts-video.jpg)](https://vimeo.com/1239137544)

Works with Final Cut Pro 10.4.1 and later, including Final Cut Pro 13 (FCPXML 1.8 to 1.15). The app is code-signed and notarized. It's a one-time purchase (USD$99, no subscription) and the free trial gives you 3 full exports, no account or card needed. Requires an Apple Silicon Mac (M1 or later) running macOS 14 or later.

Made by Chris Cardoza, a documentary editor with 15 years cutting docs and branded content, and the maker of [Doza Assist](https://doza.ai/?ref=fcpcafe). Learn more at [doza.ai/cuts](https://doza.ai/cuts/?ref=fcpcafe).

[!button text="Visit Website" target="blank" variant="info"](https://doza.ai/cuts/?ref=fcpcafe)

---

## E

### EditingTools.io

**EditingTools.io** is a collection of web-based generators, scripts and converters designed for various post-production purposes. Optimized for workflows with Adobe Premiere Pro, Avid Media Composer, DaVinci Resolve and Apple Final Cut Pro X.

It's an AMAZING website that you should definitely check out.

[!button text="Visit Website" target="blank" variant="info"](https://en.editingtools.io)

---

### EditReady

![](/static/ss-editready.png)

Since 2008, EditReady has had your back when your NLE doesn’t support your camera’s file format. And now, we're turning it up a notch with EditReady Pro!

:::review
<span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span>

I've been using EditReady for years. It's super fast. Very clean, and logical app. Almost perfect.

_Chris Hocking - 3rd June 2023_
:::

[!button text="Visit Website" target="blank" variant="info"](https://hedge.video/editready/)

---

### EDL-X

Create Edit Decision Lists - EDLs - from Final Cut Pro X XML files. The EDLs can conform to the CMX 3600 standard and can be used to bring your cut into post production systems like DaVinci Resolve, Smoke, as well as various non-linear editing systems.

EDL X features flexible Source Reel Name handling:

- Source names can be read from XML files, or directly from the QuickTime files used in the project.
- Alternatively, media file names, or full file paths can be used.
- Source names can be made to conform to strict CMX standards (three numbers), or 8, 16, 32 or unlimited alpha-numerical characters.
- All source names are user-editable, on a per-source basis.

Roles can be used to filter the clips reflected in the EDL.

Metadata associated with the footage - or added in FCP X - can be shown in the EDL as comments. This is provides a way to pass ASC CDL values on to color grading.

EDL-X can be set up so that EDLs can be made directly from Final Cut Pro's Share menu.

The app can list effects including some parameters and keyframes.

EDL-X groups all video and audio clips into as few tracks as possible. Each video track gets its own EDL, with synch audio in the same EDL.

Drag and drop XML files to create EDLs, or drag projects directly out of FCP 10.3.

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/au/app/edl-x/id539666579?mt=12)

---

### evrExpanse 3

More powerful than ever!

How to import EXIF metadata into NLEs?
How to transcode Master files and embed metadata?
How to do these things in an easy and smart way?

New:
- Added Rating Metadata support for Canon and Panasonic Cameras.
- Transcode Plus©: Streamlined Transcoding and Metadata Export
- Rotate Transcoded Files Based on Source Metadata
- Lightning-fast metadata exports with Epstein class engine
- Final Cut Pro XML import with media file and metadata
- Assimilate SCRATCH integration with media and metadata
- ASC MHL integration for creating MHL’s files

[!button text="Visit Website" target="blank" variant="info"](https://www.evrapp.cloud/evrexpanse)

---

### evrX 2

Fast, Simple, Powerful...

evrX 2 makes camera metadata into macOS Finder Tags allowing you to import metadata in Final Cut Pro.

[!button text="Visit Website" target="blank" variant="info"](https://www.evrapp.cloud/evrx)

---

## F

### FCP Cut Finder

**FCP Cut Finder** analyzes a movie and identifies cut and editing points, then sends the result to Final Cut Pro.

[!button text="View on Mac App Store" target="blank" variant="info"](https://ulti.media/fcpx-cut-finder/)

---

### FCP Diet 2

**FCP Diet 2** is the most innovative, powerful and effective solution for managing projects and save space with Final Cut Pro libraries.

[!button text="Visit Website" target="blank" variant="info"](https://ulti.media/fcp-diet-2/)

---

### FCP Library Cleaner

**FCP Library Cleaner** is a free Mac app that frees up disk space by deleting render files, proxies, optimized media and optical flow files from your Final Cut Pro libraries. You can clean several libraries at once, without opening them in Final Cut Pro.

![FCP Library Cleaner showing what takes up space in a library, after deleting 7.9 GiB of optimized media](/static/fcp-library-cleaner.png)

Select a folder to find all the libraries inside it. You can also consolidate external media into a library, or archive a finished project as a copy that contains all its media, including external files.

![FCP Library Cleaner after archiving a cleaned library](/static/fcp-library-cleaner-archive.png)

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/app/fcp-library-cleaner/id6499542720)

---

### FCP SRT Importer 2

Import subtitles in SRT format as titles in Final Cut Pro.

:::review
<span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span>

This is my preferred tool for importing SRT files into Final Cut Pro. Works great - beautifully designed software.

_Chris Hocking - 3rd June 2023_
:::

[!button text="Visit Website" target="blank" variant="info"](https://ulti.media/fcp-srt-importer-2/)

---

### FCP Video Tag

**FCP Video Tag** automatically generates keywords based on media content to be used in Final Cut Pro.

[!button text="Visit Website" target="blank" variant="info"](https://ulti.media/fcp-video-tag-automatic-keyword-generator-for-final-cut-pro/)

---

### fcp-mcp-server

A free, open source MCP server that lets Claude or another MCP client read, check and edit Final Cut Pro XML.

![The fcp-mcp-server timeline view, showing clips, waveforms and markers](/static/ss-fcp-mcp-server.png)

Export your project with **File > Export XML**, then ask for the job: remove silences, add markers, find flash frames and gaps, build a rough cut, edit by transcript (Whisper runs on your Mac) or export for another editor. By default, edits are written to a new file, and Final Cut can import it.

- **Free:** MIT license. You bring your own AI plan.
- **No patching:** it works through FCPXML and Apple's Open Document event.
- **Limits:** I found no scripted XML export in Final Cut, so you export it yourself. Setup uses the terminal or a config file; some jobs need ffmpeg or the optional Whisper install. Checked in Final Cut Pro 12.4. On 13.0, tested on a generated test clip: with 0.37.1, a marker and speed change round trip passed, but the speed change reset the clip's video quality to Normal. With 0.37.2, frame blending and optical flow came back unchanged after a speed change. 13.0's new motion blur mode did not survive one test: Final Cut changed it to nearest neighbor. Camera footage is not yet tested.

Made by DareDev256. Use version 0.36.1 or later; that release was a security fix. Source and setup on [GitHub](https://github.com/DareDev256/fcp-mcp-server).

[!button text="Visit GitHub" target="blank" variant="info"](https://github.com/DareDev256/fcp-mcp-server)

---

### fcp2aaf

**fcp2aaf** turns a Final Cut Pro timeline into an AAF for the sound team. Drop the `.fcpxml` or `.fcpxmld` on the app and the session appears on screen before anything is written, ready to check and to hear.

<p><img src="/static/ss-fcp2aaf.png" alt="The fcp2aaf window: a Final Cut Pro project drawn as the AAF session it will become, with the delivery settings beside it" width="720" height="501" class="max-w-full h-auto"></p>

- Roles and subroles become named tracks, in the order you choose.
- Clip gain, volume automation, pan, fades and crossfades travel into the session.
- The recorder's source timecode, scene, take and sound roll arrive in Pro Tools.
- Markers, to-dos and chapters arrive as Memory Locations, with CSV and MIDI files for Nuendo and Cubase.
- Compound, sync and multicam clips, multitrack recorders and split edits all travel.
- Missing media is named and left out, and a plain-text report comes with every delivery.

Tested against Pro Tools. The AAF is standard, so Nuendo, Cubase, DaVinci Resolve, Media Composer and Premiere Pro can import it too. Native app for Apple Silicon, macOS 14 or later, signed with a Developer ID and notarised by Apple. Your media stays on your Mac.

Free for timelines up to five minutes, with every feature on. 3-Day Pass US$15, Lifetime licence US$79.

[Watch the two-minute guided tour](https://vimeo.com/1221620451)

A product of Soonus, made in Mexico by César Hernández.

[!button text="Visit Website" target="blank" variant="info"](https://fcp2aaf.com)

---

### FCPX AutoDuck

Automatic Ducking for Final Cut Pro X.

:::review
<span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span>

I used to duck audio by hand. Sometimes it took me hours. Now just 5 seconds!

_Rick Untanee_
:::

[!button text="Visit Website" target="blank" variant="info"](https://ulti.media/fcpxautoduck/)

---

### FCPX Headstart

Drop in raw interview footage, get a Final Cut Pro project with the strongest answers in story order.

![FCPX Headstart's review page: the chosen passages in story order, the player and timeline, and the Tightness setting](/static/fcpx-headstart.jpg)

FCPX Headstart is a Mac app for editors who cut interviews. It transcribes your footage on your Mac, an AI picks the strongest answers and puts them in story order, ums, restarts and long pauses are cut, and it writes a Final Cut Pro project with subtitles. Final Cut is the only output. You open it, trim and finish it like any other project. The first hour of an interview edit is done, the rest is yours.

The video files are read in place and are never copied or uploaded. Each piece in the timeline is a normal clip pointing at your original file, so you can trim past the app's cut points.

- **Your AI, four ways:** your own Claude plan through a connector, included Headstart Cloud units, a model running on your Mac, or your own Anthropic key. With your Claude plan only transcript text of the chosen passages goes through, never video.
- **Tightness:** Off, Light, Medium or Tight decides how many pauses, ums, hedges and restarts are cut.
- **Subtitles:** native Final Cut subtitles, also translated, or spoken and translated together.
- **Interview work:** separate mic recordings matched by sound, a B camera stacked above the edit, one clip per chapter for long interviews, and a script mode for scripted retakes that gives you each repeated passage as a Final Cut audition. Cutting ums has only been listened to in English.
- **Checked file:** the FCPXML is checked against Apple's definition and tested with Final Cut Pro 12.

[![FCPX Headstart on YouTube](/static/fcpx-headstart-video.jpg)](https://www.youtube.com/watch?v=Vr7B2fo8HN0)

The app is code-signed and notarized. It's a one-time purchase, no subscription, with lifetime updates: $29 for the first 100 founder licences, then $59. There is a 7-day free trial with no card, and a 14-day refund. Requires macOS 12 or later; an Apple Silicon Mac is recommended.

Made by Leo Schulenburg, a working editor in Copenhagen who cuts interviews in Final Cut Pro. Learn more at [fcpx-headstart.com](https://fcpx-headstart.com/?ref=fcpcafe).

[!button text="Visit Website" target="blank" variant="info"](https://fcpx-headstart.com/?ref=fcpcafe)

---

### FCS Remover

![](/static/fcs-remover-logo.png)

FCS Remover allows you to uninstall all Final Cut Studio, Final Cut Express, Final Cut Server or Final Cut Pro X components with the press of a button.

[!button text="Visit Website" target="blank" variant="info"](https://www.digitalrebellion.com/fcsremover/)

---

### FindrCat

![](/static/ss-findrcat.png)

Simple, Easy & Inexpensive organization for your Final Cut Pro X Media. Translate Keywords into Finder Tags that are fully searchable in macOS Finder. With the Pro upgrade all keyword ranges, notes, markers, favorite and reject ranges and more, are all returned to Final Cut Pro X.

[![](/static/yt-findrcat-01.jpg)](https://www.youtube.com/watch?v=f_njT4qmwV4)

[![](/static/yt-findrcat-02.jpg)](https://www.youtube.com/watch?v=Ke0K_0dV7R8)

[!button text="Visit Website" target="blank" variant="info"](https://intelligentassistance.com/findrcat.html)

---

### FirstCut

**Edit the story before you edit the video.**

FirstCut is a browser-based narrative editor for dialogue-led footage: interviews, documentaries, podcasts and talks. It transcribes your footage, finds the storylines in it, and assembles a rough cut from a short brief (target length, format and rhythm). The cut is laid out as beats, clips and words, so you restructure it like a paper edit: move a beat, drop a clip, cut a sentence, or ask for a change in plain language. Every revision plays in the browser from your local files.

When the story holds together, export FCPXML and choose **File > Import > XML** in Final Cut Pro. The project arrives with the clips in story order, each with its source in and out points. The file references media by filename, so you may need to relink to your originals. Effects, titles, B-roll and extra camera angles are not part of the export. That is the work you do in Final Cut Pro.

- **What uploads:** your browser extracts the audio track and uploads only that for transcription. The video files stay on your disk.
- **What the AI does:** it selects and orders moments from the transcript. It does not analyse the picture, and it never generates images, video or audio.
- **Limits:** source files can be up to two hours each. It is a web app, not a native Mac app or a Workflow Extension.
- **Other exports:** Final Cut Pro 7 XML, CMX3600 EDL and OpenTimelineIO.

There is a free plan (30 minutes of media and 5 AI cuts, no credit card). Paid plans start at USD$15/month.

You can read [how the FCPXML export works](https://firstcut.video/blog/transcript-edit-to-final-cut-pro-fcpxml).

[!button text="Visit Website" target="blank" variant="info"](https://firstcut.video)

---

### FoolCat

Beautiful, customizable, and easily shareable camera reports.

:::review
FoolCat does one thing, and it does it exceptionally well. It is an indispensable tool in my go-to toolbox.

_Philip Grossman_
:::

[!button text="Visit Website" target="blank" variant="info"](https://hedge.video/foolcat)

---

### FrameBoard

FrameBoard checks image sequences before you hand them over to a compositor. In the fictional example that comes with the tool, there are 24 files for 24 frames. Frame 0012 is missing and two files share the number 0014.

Confirm the first and last frame of each shot, then export the gaps as a CSV. You can also send a client an HTML contact sheet showing the first, middle and last frames of each shot.

FrameBoard runs offline in desktop Chrome or Edge, outside Final Cut Pro. It reads numbered PNG and common 8-bit JPEG files. A single-user licence costs US$5.

[!button text="Visit Website" target="blank" variant="info"](https://quotafoil-shop.fourthwall.com/products/frameboard-offline-image-sequence-checker)

---

### FramePair Audit

You’re sending a batch of Live Photos to a Final Cut Pro editor. You can see `IMG_0428.HEIC` in the export folder. Did `IMG_0428.MOV` come with it?

On the Mac you exported from, select that folder in FramePair Audit. The app compares its contents with originals available in your System Photo Library, even if you renamed the files. A still without its motion clip shows up as a partial match. You can save a JSON report of discrepancies before handing off the folder.

The comparison is read-only. FramePair Audit requires macOS 14 or later and is available as a one-time purchase.

[!button text="Visit Website" target="blank" variant="info"](https://kikuai.dev/apps/framepair-audit/)

---

### FxFactory

Expand your abilities with a wide supply of effects, plug-ins & templates for Final Cut Pro & Motion.
Explore your creativity using free watermarked trials. Fully functional testing gives you confidence to purchase products that fit your needs.
Simply browse & install products, then manage your collection as it grows. When switching between systems, your configuration & purchase history is seamlessly available.
Discover how products we deliver will improve your workflow. Watch hundreds of demonstration videos & content previews on our [YouTube Channel](https://www.youtube.com/@fxfactory).

Resources for [Support](https://support.fxfactory.com) & [Developers](https://fxfactory.com/developer/)

[!button text="Visit Website" target="blank" variant="info"](https://fxfactory.com)

---

## G

### gizzMotion

![The gizzMotion editor in a web browser, showing a bar chart template on a transparent background](/static/ss-gizzmotion.png)

gizzMotion is a library of motion graphics templates that you edit in the browser: lower thirds, captions, charts, travel maps and social overlays. Change the text, colors and timing, then export a ProRes 4444 MOV with a transparent background, or an MP4.

It's a website, not a Final Cut Pro plugin or a Motion template, so the exported clip is a flattened video. Rendering happens on your own computer. Free templates have no watermark, a free account is needed after three exports, and a paid plan unlocks the full library.

[!button text="Visit Website" target="blank" variant="info"](https://gizzmotion.com/tools/transparent-overlay-maker/)

---

### GPS to FCP Converter

Turn a GPX file into animated maps and transparent data overlays for Final Cut Pro.

![GPS to FCP Converter overlays on wing foiling footage: a summary card with duration, top speed and distance, and a telemetry bar with heart rate, distance and speed](/static/gps-to-fcp-converter-overlay.jpg)

GPS to FCP Converter takes a GPX file from a Garmin, Apple Watch, Strava or DJI Osmo and renders two kinds of media: animated map videos and transparent data overlays. Both land on the timeline as regular clips, with no plugins and no keyframing.

- **Maps with a speed heatmap:** the route is drawn in seven colour levels based on speed, with separate levels for each sport. In Follow Mode the camera flies above the track on a relief map and turns with the direction of travel. The maps use OpenStreetMap data, so you can use them in monetised videos as long as you credit the map data.
- **Overlays rendered as video:** each title set (Standard, SpeedBeat, Telemetry Glass, Hiking, Telemetry Peaks) is rendered frame by frame as HEVC with alpha, in the full project size, so Final Cut Pro places it 1:1. Telemetry Peaks finds the two fastest moments of a session and puts the timecode in the file name.
- **One data pipeline:** GPS glitches, double timestamps and 2 Hz recorders are cleaned once, so speed, distance and elevation match between map and overlay.
- **Formats:** 2560×1440, 1920×1080, 1080×1080 and 1080×1920 for vertical video.

![GPS to FCP Converter Follow Mode: a speed-coloured track on a relief map](/static/gps-to-fcp-converter-map-follow.jpg)

GPS to FCP Converter is free on the Mac App Store, with additional title sets as in-app purchases. It requires macOS 15.6 or later.

Made by Dirk Roder, a travel and sports YouTuber ([21hemoon](https://www.youtube.com/@21hemoon)). How and why he built it: [Developer Case Study](/developer-case-studies/creator-companion).

[!button text="Mac App Store" target="blank" variant="info"](https://apps.apple.com/app/gps-to-fcp-converter/id6772071749)

---

## H

### Halate Pro

**Halate Pro** solves one of the biggest problems in Final Cut Pro: handling a colour workflow across different cameras. Transform each camera's colour space into a common working space, make all your colour adjustments there and create camera groups. It's fast, with powerful, professional colour grading tools built in.

**Best features**

- **Colour Space Transformation** brings each camera into a common working space, with tone mapping and saturation compression to keep highlights and strong colours under control before delivering in Rec.709.
- **Clip Groups** share that conversion across shots from the same camera.
- **Flow** shows the order of every correction. Move a curve before or after a LUT, or bypass one step to see what it adds.
- **Grading tools:** Primary and Log wheels, curves, HSL and shape masks, LUTs with adjustable intensity, and noise reduction.
- **Scopes and exposure:** Waveform, RGB Parade, Vectorscope, False Color and Skin False Color.
- **Compare and arrange:** Stills, Wipe comparisons, and detachable panels for multi-display setups.

**Every tool is free for 60 days, with no credit card.** After that, keep grading for free with a logo on the image, or go Pro for US$9.99 a month or US$89.99 a year.

Requires a Mac with Apple Silicon, macOS 14.6 or later and Final Cut Pro 11 or later.

[!button text="Visit Website" target="blank" variant="info"](https://halatepro.com/)

---

### How to Convert

Convert almost any file to any other file locally, on Mac, Windows or Linux.

How to Convert is a desktop app for the odd files that turn up in an edit. It converts MKV, WebM, AVI, WMV, FLV, VOB and AVCHD camera files to MP4 or MOV, and handles audio, images and documents too. You can convert and compress straight from your right-click menu, and see a before and after to preview the output quality and the change in file size before you convert. Everything runs on your own computer and nothing is uploaded.

Production Expert named it their [Software Product of the Year for 2025](https://www.production-expert.com/production-expert-1/software-product-of-the-year-2025-how-to-convert). It's a one-off US$29 for up to 5 computers. Made by Jake Manger, a solo developer.

[!button text="Visit Website" target="blank" variant="info"](https://howtoconvert.co)

---

## J

### Jumper

Jump to the best parts of editing.

**A powerful AI search engine for your footage.**
**No clouds. No uploads. All on device.**

Say goodbye to hours wasted on Naming, Tagging, Sorting, and endless searches for footage.

Jumper helps you find the footage you need in seconds, so you can focus on the actual editing.

You can read a detailed article about Jumper on [FCP Cafe](/news/20241106/).

[!button text="Visit Website" target="blank" variant="info"](https://getjumper.io/?ref=fcpcafe)

---

## K

### Kelpie

![The Kelpie window, with a list of Final Cut Pro libraries and the details of the selected library](/static/kelpie.png)

**Kelpie** is a library manager for Final Cut Pro. It finds every library on every drive you own, and shows what is inside each one without opening Final Cut Pro.

It remembers drives that are unplugged, so you can still search library, event, project and media file names, keywords and markers. It compares copies of a library to tell you which one is newer, finds missing media and puts it back, lists the third-party plug-ins a project needs, and frees up space by removing proxy, optimized and render files. Original media is never touched.

There is a free 14-day trial. A licence is a one-time purchase of US$39 (A$59) for two Macs. Requires macOS 14 or later on Apple silicon.

[!button text="Visit Website" target="blank" variant="info"](https://spinifexapps.com/library-manager.html)

---

### KeyClips

![](/static/ss-keyclips.png)

The MovieSlate KeyClips app organizes Final Cut Pro X (FCPX) media into category folders, keywords, selects, and sequences- with notes, markers, and optional bottom-third titles. This helps Editors quickly find the exact footage they need.

While filming a production: log shots, notes, and/or keywords with our MovieSlate 8 app (for iOS). The KeyClips app (for macOS) matches logged MovieSlate metadata with FCPX media to intelligently generate FCPX rough-cut sequences, keywords, selects, notes, and markers.

Two Logging Workflows are supported, and can be used together or separately:

1. Shot-based workflow: project/date/clipname data is used to match log data with clips- well suited for script-based shoots. Log this data from MovieSlate's "Slate" and/or "Camera" tabs.

2. Keyword-based workflow: project/date/timecode is used to match log data with clips- well suited for documentary, reality, and interview shoots. Log this data from MovieSlate's "KeyClips" tab (part of an optional PRO Features subscription; available from MovieSlate's Settings > Store).

How it Works:

1. Logging. Log shots, notes, and/or keywords from MovieSlate 8. Once logging is complete, tap the share button to send the logged data to a Mac running macOS Yosemite (v10.10) or newer.

2. Log+Clip Matching. Run the KeyClips app on macos- which imports logged data from MovieSlate; imports fcpxml files from FCPX; matches logs and clips; builds new fcpxml; and sends its new fcpxml to FCPX.

3. FCPX Organizing. FCPX imports the KeyClips app's new fcpxml file- creating events with category folders, selects, markers, notes, sequences, and bottom-third titles.

[![](/static/keyclips.jpg)](https://www.youtube.com/watch?v=hv8SYotqHbY)

[!button text="Keyword Logging Overview" target="blank" variant="info"](https://www.youtube.com/watch?v=hPuhPrlg_4c)

[!button text="Organization + Editing Overview" target="blank" variant="info"](https://www.youtube.com/watch?v=BkGWW-OX1O4)

[!button text="Visit Website" target="blank" variant="info"](http://www.movie-slate.com/KeyClips/)

---

### KINOQ

A client asks for a vertical cut of last year's film. Which SSD holds the footage? **KINOQ** lets you look up the drive name and folder you recorded for that project before you plug anything in.

For ongoing edits, you can track missing assets and see which projects need your attention and which are waiting for client approval.

KINOQ is a standalone planner that runs alongside Final Cut Pro on macOS 14 or later. After the 30-day trial, you can still read your records. A one-time purchase lets you keep adding and editing entries.

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/us/app/kinoq-video-project-planner/id6818846761)

---

### Kredi Gyro

![Kredi Gyro in the Final Cut Pro inspector, stabilising a clip](/static/kredi-gyro.jpg)

Kredi Gyro stabilises footage in Final Cut Pro and Motion using the motion data your camera records while you shoot, instead of analysing the picture. It stays stable where optical stabilisation struggles: fast pans, low light, motion blur, crowds and water.

Drop the effect on a clip and it finds the camera file by itself. Adjust smoothness, lock the horizon and let auto crop hide the edges. Speed changes and retimed clips follow automatically.

Supported cameras include Sony (FX3, Alpha 7 V and other recent models), DJI (including the Avata) and GoPro (HERO12 Black tested).

Requirements

- Final Cut Pro 12.4 to 13 (including Creator Studio) or Motion
- macOS 15 or later, Apple silicon and Intel

Free download that runs with a watermark until licensed. $29 one-time, updates included.

[!button text="Visit Website" target="blank" variant="info"](https://kredi-lab.com/gyro/)

---

### Kredi Lab

![Kredi Lab in the Final Cut Pro inspector](/static/kredi-lab.png)

Kredi Lab is a color grading plug-in for Final Cut Pro. It grades a whole edit in minutes, in a look that is your own.

Build a look once and apply it across the edit, then sync the grade between clips without adjustment layers. A presets gallery lets you browse looks and LUTs on your own footage.

Requirements

- Final Cut Pro
- macOS 15.1 or later, Apple silicon and Intel

7-day free trial with every feature, no card needed. $99 / year or $299 one-time, for 2 Macs.

[!button text="Visit Website" target="blank" variant="info"](https://kredi-lab.com/)

---

## L

### LogSortie

![LogSortie with Osmo Pocket 4P clips grouped by D-Log, D-Log 2 and Normal](/static/logsortie.jpg)

**LogSortie** sorts DJI footage into folders by color profile, so you know which LUT each clip needs before you import it into Final Cut Pro.

D-Log, D-Log 2, D-Log M, HLG and Normal clips come off the card in the same folder, with almost identical names:

![Osmo Pocket 4P clips straight off the card, with D-Log and D-Log 2 in the same folder](/static/logsortie-before.jpg)

LogSortie reads the profile the camera saves inside each clip. Drag in a folder, check the groups and click Sort.

- Sorts by camera, profile, resolution, frame rate and slow motion
- Plays any clip and previews Log with automatic color
- Works with 23 DJI cameras and drones, including the Osmo Pocket 4P, Osmo Action 6, Mini 5 Pro, Air 3S and Mavic 4 Pro
- Moves the files without re-encoding them, and you can undo it
- Everything happens on your Mac

Then import the sorted folders into Final Cut Pro with **From folders** checked under Keywords, and you get a Keyword Collection for each one.

Requirements

- macOS 13 or later, Apple silicon

First 30 clips free, then $9.99 one-time for 3 Macs. macOS asks you to confirm the first time you open it, and [here are the steps](https://logsortie.com/install/).

If you only want to check one clip, there's a [free page](https://logsortie.com/check/) that reads it in the browser. Nothing gets uploaded.

[!button text="Visit Website" target="blank" variant="info"](https://logsortie.com)

---

### Look Ma No Cloud

**Look Ma No Cloud** is a browser-based, zero-cloud tool for sending large 4K/8K ProRes and raw video folders directly machine-to-machine and collecting timecode review feedback for Final Cut Pro.

Instead of uploading footage to cloud storage and waiting for editors to download it back down, transfers stream directly browser-to-browser over encrypted WebRTC P2P straight to disk (`File System Access API` with OPFS fallback and flat memory usage).

Key Features:

- **Direct P2P Footage Transfers:** Send large 4K/ProRes folders without cloud upload waits, storage caps, or per-GB egress fees.
- **End-to-End Encrypted Rooms:** Client-side AES-256-GCM encryption with keys isolated in the URL `#fragment` (never sent to the signaling server).
- **Live Review & FCPXML Marker Export:** Watch cuts in sync, pin timestamped comments, draw on frames, approve cuts, and export markers straight to **Final Cut Pro (`.fcpxml`)**, DaVinci Resolve (`.edl`), or Premiere Pro (`.xml`).
- **No Paid Guest Seats:** Invited editors, reviewers, and clients can download and leave review notes in the browser without a paid seat.

Free browser utilities (no account required):

- [NLE Marker Converter](https://lookmanocloud.com/tools/nle-marker-converter) — convert pasted timestamp notes or CSVs into `.fcpxml`, `.edl`, or `.xml` locally in the browser
- [Transfer Time & Cost Calculator](https://lookmanocloud.com/tools/transfer-time-calculator) — compare cloud upload+download hops against direct P2P

7-day free trial, then $29/mo flat (no per-GB or per-seat fees).

[!button text="Visit Website" target="blank" variant="info"](https://lookmanocloud.com)

---

### LUT Gallery

![LUT Gallery canvas with a set of photos and the LUT stack](/static/lut-gallery.jpg)

LUT Gallery is a LUT browser for Mac. It finds every LUT you already have installed for Final Cut Pro, DaVinci Resolve and Premiere Pro, and previews thousands of them on your own image in seconds.

Pick a look and send it straight to Final Cut Pro: LUT Gallery installs the .cube and pastes a Custom LUT effect. Or stack LUTs and corrections, then flatten them into a single .cube for your editor. Plug-ins for Final Cut Pro, Premiere Pro and DaVinci Resolve apply the same grade as the app.

Requirements

- macOS 15.1 or later, Apple silicon and Intel

7-day free trial. $99 one-time (Standard) or $149 one-time (Pro), with one year of updates.

[!button text="Visit Website" target="blank" variant="info"](https://lutgallery.com/)

---

### LUTloom

LUTloom is a free website that turns a photo edit into a .cube LUT for the Custom LUT effect in Final Cut Pro. Give it the same photo before and after editing.

It also repairs and resizes .cube files. It runs in the browser, uploads no pictures and needs no account.

[!button text="Visit Website" target="blank" variant="info"](https://lutloom.panicstudios.dev)

---

## M

### Marker Data

![](/static/marker-data-cover-banner.png)

A unique application meticulously crafted for Final Cut Pro users seeking seamless Marker extraction, conversion, and database creation capabilities.

Marker Data optimises the way professionals manage Marker’s metadata within Final Cut Pro projects. With its intuitive interface and robust feature set, Marker Data simplifies the extraction process while ensuring the utmost accuracy in representing Marker’s metadata.

Marker Data offers a multitude of use cases, including creation of Marker Notes Database, VFX Database, Shot Library, Stock footage Database, Music Cue Sheet Database and many more.

Core Features:

- **Precise Marker Extraction:** Marker Data ensures precise extraction of markers, maintaining the integrity of metadata throughout the process.

- **Batch Extraction and Rendering:** Streamline your workflow with functionality for batch extraction and rendering of stills or animated GIFs based on each Marker’s Timecode.

- **Batch Burning-in Labels:** Marker Data offers versatile features for batch burning-in labels and embedding comprehensive metadata onto stills or animated GIFs, enhancing project organisation and communication.

- **Integration with Renowned Databases:** Enjoy native integration with leading databases such as Notion and Airtable, streamlining data management tasks.

- **Native Integration with Final Cut Pro:** With a native Share Destination & Workflow Extension, Marker Data seamlessly integrates with Final Cut Pro, enhancing workflow efficiency.

- **Cloud Database Synchronisation:** Effortlessly synchronise Final Cut Pro’s Marker metadata with cloud databases in just one click, ensuring seamless collaboration and accessibility.

- **Customisable Configurations:** Tailor Marker Data to your specific project requirements with the ability to create multiple configurations, ensuring flexibility and adaptability.

- **Various Export Profiles:** Marker Data is capable of generating spreadsheet-compatible files, including CSV, TSV, and Excel formats, from the Marker metadata in Final Cut Pro including MIDI and YouTube Chapters.

- **Automatic Colour Swatch Analysis:** Automatically analyses and embeds colour swatches from extracted images, providing valuable shot references for colour grading and Shot Library creation.

- **Swift and SwiftUI Integration:** Built using Apple’s Swift language and SwiftUI framework, Marker Data offers a seamless user experience and unparalleled performance.

- **Free and Open-Source:** Marker Data is available as a free and open-source application, empowering the creative community with accessible tools for enhancing Final Cut Pro User’s workflows.

[!button text="Visit Website" target="blank" variant="info"](https://markerdata.theacharya.co)

---

### Media Copy 4.0

Automatic Duck’s Media Copy is a very helpful utility that reads Avid AAF exports or XML files from Final Cut Pro, then copies the media files referenced by the project to a location you specify. This makes it very easy to identify and copy the media you need for a specific AAF or XML File. You can archive the media, or perhaps send to another computer.

[!button text="View on FxFactory" target="blank" variant="info"](https://fxfactory.com/info/mediacopy/)

---

### Media Sync Tool

![](/static/ss-media-sync-tool.png)

Media Sync Tool is a revolutionary sync tool for Final Cut Pro.

By utilizing jam-synced SMPTE timecode and metadata from the source media, it automates the sync process to the point where almost no human involvement is required, while automatically dealing with overlapped timecode.

Now all Final Cut Pro video editors can fully eliminate the time-consuming routine of manually syncing dailies by using Media Sync Tool in a bundle with Final Cut Pro.

[![](/static/media-sync-tool.jpg)](https://www.youtube.com/watch?v=-nBBhmwfj88)

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/app/id1559556642?mt=12)

---

### Metaburner

**Metaburner** is an Advanced Metadata Generator for Final Cut Pro.

!!!success Download Now!
You can download Metaburner via [FxFactory](https://fxfactory.com/install/metaburner) or on the [Mac App Store](https://apps.apple.com/app/metaburner/id6475315396).
!!!

You can access it via a **Title** in the Titles sidebar.

Metaburner gives you **25 text layers** that you can populate with whatever metadata you want.

You can even stack multiple Metaburner Titles on top of each other for **unlimited** metadata fields!

To begin, simply drag your Final Cut Pro Project from the Browser into the Metaburner Title Inspector via a drop zone, and then Metaburner has full access to everything that's in the FCPXML.

There's also a **Lua scripting environment** built-in, so you can even "code" your own text for unlimited possibilities.

You can even share Lua variables between multiple Metaburner titles for some crazy possibilities!

![](/static/metaburner-pro-screenshot.jpeg)

Got ideas or questions? Post them on our [Discussions page](https://github.com/latenitefilms/metaburnerpro/discussions)!

Found a bug? Post about it on our [Issues page](https://github.com/latenitefilms/metaburnerpro/issues).

You can learn [more about Metaburner](https://metaburner.fcp.cafe).

![](/static/metaburner-pro-screenshot.jpeg)

---

## N

### NeoFinder

**NeoFinder** (formally CDFinder) quickly catalogs and manages your entire media and disk library, and your backup archive.

The Holy Grail of Media Asset Management (according to ZDNet).

NeoFinder keeps track of your documents, photos, songs, movies, and folders wherever they are stored.

NeoFinder is your digital treasure chest! It even manages your Affinity Photo and Affinity Designer documents.

Catalog your digital data: SSD, hard disks (internal, external, USB, FireWire, Thunderbolt, HFS+, APFS, NTFS, ExFAT, FAT32), server volumes (AFP, SMB, FTP, Dropbox, Backblaze B2), Blu-rays, LTO volumes, USB sticks, DVD-ROMs, Audio-CDs, and get a full inventory of all files, folders, and important metadata, including thumbnails for your photos, songs, video files and other documents.

Find your files NOW! Whatever you need to find, NeoFinder knows where it is! If you are a desktop user, or work in a small or large network, you stay in control of your data at any time.

:::review
<span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span>

I've been using NeoFinder for over a decade now. We have hundreds of external hard drives and hundreds of LTOs all catalogued.

We store our NeoFinder database on Dropbox and share it between all our staff. It's rock solid and amazing.

_Chris Hocking - 6th June 2023_
:::

[!button text="Visit Website" target="blank" variant="info"](https://www.cdfinder.de)

---

## O

### octuedit

**AI video editor for Mac that hands the edit to Final Cut Pro.**

octuedit is an AI video editor for Mac. Drop in your footage and describe the edit in plain words, and your own Claude Code or Codex cuts it on a real timeline: pauses, filler words and retakes removed, captions, vertical reframes, and multicam podcasts synced by sound.

When you want to finish by hand, export the edit as an FCPXML project and open it in Final Cut Pro with the cuts, chapter markers and chosen camera angles in place. Video files stay on your Mac and transcription runs there too. Your own agent account sees transcript lines and, by default, a few still frames. $99 once, macOS 13 or later, Apple silicon and Intel.

[!button text="Visit Website" target="blank" variant="info"](https://octuedit.com)

---

### OffShoot (formally Hedge)

Offload media lightning fast, whether it's video, stills or audio. Make your life easy and let Hedge do the tedious jobs.

:::review
<span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span>

I've been using Hedge since it first came out. It's my preferred data wrangling tool. I've used it on feature films, television shows, television commercials, music videos, and everything in-between. It's awesome.

_Chris Hocking - 3rd June 2023_
:::

[!button text="Visit Website" target="blank" variant="info"](https://hedge.video/hedge)

---

### OpenFCPXMLKit

![](/static/openfcpxmlkit-social-card.png)

**OpenFCPXMLKit** is a modern Swift 6 framework for working with Final Cut Pro's FCPXML, offering full concurrency support, SwiftTimecode integration, and [XLKit](https://github.com/TheAcharya/XLKit) integration for Excel/PDF reporting. It provides a type-safe API for parsing, creating, and manipulating FCPXML using async/await, and targets macOS 26+ and iOS 26+. The project is currently experimental, developed using AI agents, and covers most core FCPXML attributes with room for future expansion.

#### Core Features

- **Documents & validation** – Read, create, and modify `.fcpxml`/`.fcpxmld` files with support for FCPXML 1.5–1.14, semantic and DTD validation, version conversion, and cut detection
- **Timecode & timing** – SwiftTimecode integration with `CMTime`, arithmetic, frame alignment, and support for common frame rates
- **Typed models** – Resources, events, clips, projects, transitions, multicam, adjustments, filters, captions, keyframe animation, and more
- **Timeline** – Build and export timelines with ripple insert, auto lane, clip queries, markers, and metadata
- **Detached authoring** – A value-graph approach to authoring without live XML ownership
- **Extraction & media** – Presets for captions, markers, roles, titles, effects, plus media extraction and validation
- **Timeline projection** – A mid-layer bridging extraction and reporting, handling channels, lanes, retiming, and overlap analysis
- **Excel & PDF reporting** – Generate detailed reports (role inventory, markers, keywords, titles, effects, etc.) with filtering and export options
- **CLI** – A single portable binary for check, convert, validate, media-copy, create-project, and report commands
- **Architecture** – Protocol-oriented with dependency injection, layered from XML through parsing, modelling, extraction, projection, to reporting

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/TheAcharya/OpenFCPXMLKit)

---

### OpenOlder FCPXML Converter

OpenOlder's FCPXML converter is a free web tool that converts a Final Cut Pro `.fcpxml` timeline to Final Cut Pro 7 XML (XMEML) for import into Adobe Premiere Pro, and a Premiere Pro XML back to FCPXML (v1.8).

It keeps the structure of the edit: sequences, frame rate and frame size, start timecode, video and audio tracks, each clip's position and in and out points, gaps, connected clips and secondary storylines, compound clips (flattened), multicam clips (active angle) and the links to your media files. Effects, transitions, titles, markers and speed changes are counted and listed, but not converted. For an `.fcpxmld` bundle, use the `Info.fcpxml` file inside it.

The conversion runs entirely in your web browser. Your file is never uploaded and no account is needed. The converter code is open source (MIT).

OpenOlder is made by an independent developer and is not affiliated with Apple or Adobe.

[!button text="Visit Website" target="blank" variant="info"](https://openolder.com/fcpxml-to-xml/)

---

## P

### PausePen

Mark up a video in red on your iPad or iPhone, then bring your notes into Final Cut Pro as markers. For example, pause at 1:23, circle the typo in the caption, and type the correct word next to it.

When you export, each marked scene becomes an image with the time on it, plus a list of what to fix and when. If you use iCloud Drive, the files are saved there, so you can open them on your Mac.

The export also includes an FCPXML file. Importing it into Final Cut Pro creates a new project with the video you reviewed and a marker on each marked scene. Each marker is named after your first typed note, or after the stamps if you didn’t type anything. Scenes with only pen marks are named “Pen marks”. Your drawings don’t appear in Final Cut Pro; you can see them in the exported images. If Final Cut Pro can’t find the video, relink it.

PausePen is a separate iPad and iPhone app, not a Final Cut Pro extension. Opening videos and marking them up is free. Exporting, including the FCPXML file, needs an auto-renewing subscription (US$2.99 a month or US$29.99 a year, with a 2-week free trial for new subscribers) or a one-time purchase (US$59.99). It needs iPadOS 26 or iOS 26 or later, and it isn't available in the EU.

[!button text="View on the App Store" target="blank" variant="info"](https://apps.apple.com/us/app/id6831367744)

---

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

---

### Portrait Matte

Portrait Matte is a free browser tool for framing a vertical cut from landscape footage. Enter a frame size to export a black PNG matte with a transparent 9:16 opening. Choose between using the full frame height and an exact-ratio inset. A ready-made 1920 × 1080 PNG is also available.

The HTML tool runs offline. The exported file can be used as a [custom viewer overlay](https://support.apple.com/en-asia/guide/final-cut-pro/verded6d49d7/mac).

[!button text="Visit Website" target="blank" variant="info"](https://haarp888.github.io/bold-mindset-design-samples/portrait-matte/)

---

### PostLab

Collaborating with other editors was never this easy.

[!button text="Visit Website" target="blank" variant="info"](https://hedge.video/postlab)

---

### PostSync

![](/static/postsync-header.jpeg)

More than just sync, PostSync helps prepare your macOS workstation for the daily demands of your post-production workflow.

PostSync is a multi-use tool that is designed as a macOS startup utility; syncing templates and presets, clearing caches, connecting shares, launching apps, etc. But it has many uses beyond that…

PostSync can synchronize 30 different presets and templates (plus user fonts) between several edit workstations to keep all systems current. It can also help when transitioning to working remotely by copying these files to a thumb drive and transferring them to a second workstation. Or the same function can simply be used to create a backup of these files.

PostSync can also backup and restore/transfer application general preferences from Final Cut Pro, Premiere Pro, After Effects and DaVinci Resolve. It makes setting up a new workstation easier.

PostSync can help with nightly cleanup of render/cache files by clearing older files by a set date. Completely customizable for any folder on your Mac.

All this can be done either manually or completely automatic using a Calendar event or launched at login.

Your choice… PostSync is built to be easy to setup and very customizable.

![](/static/postsync.png)

[!button text="Visit Website" target="blank" variant="info"](https://chrisroyfilms.com/postsync/)

---

### PostWatch

Alerts from Post-Production applications and macOS sent to the Pushover smartphone app.

_“Is that file done yet?”_

Working remotely, in the next room or out for a walk?
Need to know as soon as that export or transcode is finished?
Need to know about applications crashing, power going out with out knowing or drives failing or running out of space while you are away?

Now this and more is possible!

PostWatch uses the established subscription free service, for iOS and Android, Pushover to create a dedicated, clean and reliable experience for receiving alerts. What It does not do is clutter up your inbox with texts or emails that often get lost or forgotten.

PostWatch not only alerts you when 14 different Mac apps have completed exporting/encoding, it also monitors the Mac for issues; Such as accidental ejected disks, app crashes/freezes, power loss and more.

No plugins, special application settings or rendering to watch folders. (except setting a few system preferences) Export, render and transcode as you normally do and PostWatch does its magic in the background.

[!button text="Visit Website" target="blank" variant="info"](https://chrisroyfilms.com/postwatch/)

---

### Preference Manager

![](/static/preference-manager-logo.png)

Preference files store information about user preferences, window layouts, toolbar placements and launch settings. Sometimes these can become corrupted, causing problems. Preference Manager allows you to trash corrupted preferences and keep backups of working preference files in order to quickly restore your settings.

[!button text="Visit Website" target="blank" variant="info"](https://www.digitalrebellion.com/prefman/)

---

### Pro Maintenance Tools

![](/static/pro-maintenance-tools-logo.png)

Pro Maintenance Tools keeps your editing system running smoothly so you can quickly get back on track in the event of a problem.

Use the diagnosis tools to determine the cause of the issue by analyzing crash logs or locating corrupt media files, then use the repair tools to fix the problem.

Pro Maintenance Tools supports Final Cut Studio, Final Cut Pro X, Avid Media Composer / Symphony and Adobe Premiere Pro for Mac.

[!button text="Visit Website" target="blank" variant="info"](https://www.digitalrebellion.com/promaintenance/)

---

### Pro Media Tools

![](/static/pro-media-tools-logo.png)

Pro Media Tools is a suite of workflow tools designed to simplify media management and streamline workflows in Final Cut Studio, Final Cut Pro X, Avid Media Composer and Adobe Premiere for Mac.
The suite contains tools for editing QuickTime movie metadata, watching render files, editing markers, and much more. The applications are capable of outputting a variety of file formats to suit different editing systems and workflows.

[!button text="Visit Website" target="blank" variant="info"](https://www.digitalrebellion.com/promedia/)

---

### Producer’s Best Friend

![](/static/ss-producer-best-friend.jpg)

Eliminate Clip Reporting hell! Every Report you need from Final Cut Pro X, in a formatted spreadsheet with no EDL or copy and paste!

Producer’s Best Friend creates a formatted .xlsx spreadsheet report (for Numbers, Excel, Preview, etc.) about the video clips, audio clips, titles, generators, markers, keywords, effects and transitions in your timeline or event to help you make batch lists, cut lists and music cue sheets. Producer’s Best Friend reports on Clips in a Library, Event, Compound Clip or Project. The report includes sheets for:

- Summary (with missing media and generators)
- Clips (with optional thumbnails)
- Roles/Subroles (with optional thumbnails)
- Keywords
- Ratings
- Markers
- Titles & Generators
- Video & Audio Effects
- Transitions

Producer’s Best Friend takes the tedious work out of creating all kinds of clip usage reports. Report on clips in an Event (like Batch List in FCP7), clips in a Compound Clip or clips in a Project in an Excel spreadsheet in seconds. Why spend days doing a boring task when it can take minutes?

Producer’s Best Friend can generate music use reports as well as Video and Audio Effects, Roles and Subroles, Transitions and Markers directly to a fully formatted Excel spreadsheet, without the convoluted use of an EDL or copy/paste techniques.

You can choose which Roles to include in the report (Video, Titles, Dialogue, Music, Effects, and any roles and subroles you’ve created), and Preferences lets you choose whether times are displayed as seconds, frames, feet+frames or HH:MM:SS:FF timecode format.

**Producer’s Best Friend will get you home earlier by:**

- Speeding the reporting of clip usage for music reports, stock footage requests, effects used, markers and keywords with amazing flexibility. Reports are complete in seconds, not hours or days.
- Providing full control over the report: choose which roles/subroles are included.

**Producer’s Best Friend will save you money because:**

- Your clip reports are completed in seconds instead of hours or days.
- You have full control over the report: choose which Roles to include in the report(s) including Roles and Subroles you’ve created.
- Generate as many reports as you need: create a music usage report; create a report of every clip used in a Compound Clip or Project, or every clip in an Event; report stock footage used, to order the full resolution for online; list out all Effects, Transitions, Titles and Generators used to smooth online finishing (the Apple column shows whether it’s a standard effect or transition compared to one created by a third-party); report all the comments in your Markers.
- Generate one report for the whole timeline, or report role-by-role.

Reports can be further processed in your spreadsheet application for formatting and additional detail, if required.

**Clips and Roles/Subroles Reports**
- Video thumbnail; Role ▸ Subrole, Clip Name, Category (primary, secondary, connected); Enabled; Timeline In; Timeline Out; Clip Duration; Source In; Source Out; Source Duration; Markers; Keywords; Effects; Notes; Reel; Scene; Take; Camera Angle; Camera Name; Frame Rate/Sample Rate; Frame Size/Audio Config; Source File Path; then columns for clip metadata.

**Markers Report**
- Marker Name; Type (Standard, Incomplete to-do, Completed to-do, or Chapter); Notes; Timeline Position; Visible; Clip Name; and Role ▸ Subrole; Reel; Source In; Source Out; and Source Duration.

**Keywords and Ratings Reports:**
- Keyword; Notes; Timeline In; Timeline Out; Duration; Clip Name; and Role ▸ Subrole.

**Titles & Generators Report:**
- Name; Enabled; Apple (Apple vs third-party generators); Role ▸ Subrole; Timeline In; Timeline Out; Clip Duration; Font; and Title Text.

**Video & Audio Effects Report**
- Effect name; On/Off; Apple (Apple vs third-party effects); Clip Name; Role ▸ Subrole; Timeline In; Timeline Out; and Clip Duration.

**Transitions Report:**
- Transition name; Category; Apple (Apple vs third-party transitions); Timeline In; Timeline Out; and Duration.

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/au/app/producers-best-friend/id688519794?mt=12)

---

### Production Data

![](/static/production-data-cover-banner.png)

The lightweight spreadsheet creation application crafted for [Final Cut Pro](https://www.apple.com/final-cut-pro/). It serves as a native macOS frontend, allowing users to conveniently export structured Excel production reports from Final Cut Pro projects, powered by [OpenFCPXMLKit](https://github.com/TheAcharya/OpenFCPXMLKit), a free and open-source, experimental FCPXML parsing engine.

#### Core Features

- Functionality allowing export of Excel workbooks (`.xlsx`) from Final Cut Pro timelines.
- Precise extraction of timeline metadata, ensuring an accurate representation of clips, roles, and production information.
- Role-based inventory sheets built from audio and video roles on the timeline, with per-role enable and disable control across matching report sheets.
- Comprehensive timeline functionality, encompassing support for timelines such as Projects and Compound Clips.
- Optional report sheets for Markers, Keywords, Titles & Generators, Transitions, Effects, Speed Changes, Summary, and Media Summary.
- Configurable columns, timecode, disabled-clip exclusion, and optional Role Inventory screenshots.
- Allows the creation of multiple configurations tailored to diverse project requirements, with assignable keyboard shortcuts.
- Export on drop or confirm when you are ready, with automatic and manual export modes.
- Accepts drag and drop and Final Cut Pro timeline drags.
- Each export is saved to a uniquely named timestamped folder within your chosen export destination.
- Optional experimental PDF report export (`.pdf`) alongside the Excel workbook, using the same active Configuration settings.
- Exported Excel workbooks are compatible with Apple's Numbers and other spreadsheet applications.
- Written in Apple Swift language and SwiftUI framework.
- No hidden costs, no subscriptions, no in-app purchases.

[!button text="Visit Website" target="blank" variant="info"](https://productiondata.theacharya.co)

---

## R

### Reelary

**Search your footage by describing the shot. Runs on your Mac, no upload.**

Reelary indexes the video and photo folders you point it at and lets you search every frame in plain language, for example "drone shot over a beach at sunset". The vision model, the footage and the index all stay on your machine, and search works offline once the model is downloaded.

From the results you can lay out a script-driven timeline, one segment per line of your script, then export it as an FCPXML project for Final Cut Pro (or EDL for other NLEs) that references your original files. The free version has unlimited indexing and search; NLE export is in Pro, a one-time purchase that covers Mac and Windows.

[!button text="Visit Website" target="blank" variant="info"](https://reelary.app/local-ai-video-search)

---

### Reference X

![](/static/ss-reference-x.png)

Reference X is designed for FCPXML file. Listing source files from FCPXML, edit and export to new FCPXML. FCPXML is exported from Apple Final Cut Pro, Blackmagic DaVinci Resolve, Autodesk Flame, Luma touch Luma Fusion. FCPXML is simple xml formate for send and received Final Cut Pro editing information designed by Apple.

[!button text="Visit Website" target="blank" variant="info"](http://www.tokyocode.io/index.html)

---

### Rename Avid MXF Files

This simple Python script is used to rename MXF files generated from Avid Media Composer to match the **Package Name** in their metadata.

The script can process a **single file** or a **folder** containing multiple MXF files.

This is useful if you want to move native Avid MXF files from Avid Media Composer to Final Cut Pro.

This script is very basic, and doesn't contain any special error handling or messaging. It may not work in all use cases.

You should duplicate the MXF files you want to process prior to using, as there's no "undo" once you run the script.

Learn more [about Rename Avid MXF Files](https://github.com/CommandPost/RenameAvidMXFFiles).

---

## S

### ScopeBox

All the audio & video scopes you'd expect from hardware, and many, many, more. A custom toolset crafted for creative professionals - colorists, editors, DITs, and sound. Mix and match scopes, save layouts, and be confident that you're seeing every pixel and every frame of your signal.

[!button text="Visit Website" target="blank" variant="info"](https://hedge.video/scopebox/)

---

### ScriptCut

ScriptCut is a browser tool for building a paper edit from interviews. Producers and editors can play a quote in context, arrange selects from different recordings, and send a timecoded cut sheet to the Final Cut Pro editor. The free plan supports manual selects. AI search and client review links require a paid plan.

[!button text="Visit Website" target="blank" variant="info"](https://scriptcut.io/?utm_source=fcp.cafe&utm_medium=referral&utm_campaign=directories&utm_content=fcp.cafe)

---

### SendToX

SendToX (previously called 7toX) brings your Premiere Pro or Final Cut Pro 7 or 6 XML into Final Cut Pro X so you can use Apple’s powerful new professional editing tools to update or finish your older projects. The lightweight application is simple to use, with drag-and-drop support and progress information. SendToX translates important metadata from your Project XML — including bins, clips, subclips and sequences — to a new Event in Final Cut Pro X with the highest fidelity of any translation application for Final Cut Pro. In addition, the application provides clear, detailed reporting after every translation.

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/au/app/sendtox/id496926258?mt=12)

---

### Sequency

Convert camera RAW and image sequences to ProRes, H.264, HEVC or EXR on a Mac, without a Resolve project.

![Sequency's Output Settings: format, size and timing, colour space, LUT and burn-ins for an ACEScg EXR sequence](/static/sequency.jpg)

Sequency is a native Mac converter for camera RAW and image sequences. It turns Blackmagic RAW, ARRIRAW/ARRI MXF, EXR, DPX, TIFF and MKV into ProRes, H.264, HEVC or EXR, with OpenColorIO/ACES colour management, LUTs, burn-ins with timecode, a batch queue and a command-line tool. Everything is processed locally on your Mac.

It's a one-off purchase on the Mac App Store. Made by George Antonopoulos, a compositor.

[!button text="Visit Website" target="blank" variant="info"](https://www.sequencyapp.com)

---

### Shot Data

![](/static/shot-data-cover-banner.png)

The shot list database creation application crafted for [Final Cut Pro](https://www.apple.com/final-cut-pro/). It serves as a native macOS frontend for storytellers who pre-cut a project as a stills timeline, turning that intention into ordered PNG stills and a shot list designed for [Notion](https://www.notion.com) Database before cameras roll, powered by [OpenFCPXMLKit](https://github.com/TheAcharya/OpenFCPXMLKit), a free and open-source, experimental FCPXML parsing engine.

#### Core Features

- Create a Shot List Database for Notion from Final Cut Pro still-image timelines.
- Built for pre-cut stills timelines on the primary timeline.
- Extract as Notion or CSV, with upload to Notion when you choose a Database Profile.
- Notion Queue for extract first, batch upload later.
- Scene Number and Folder Format controls, plus a quick Scene Number badge on Extract.
- Drag and drop `.fcpxml` / `.fcpxmld` files, or timelines from Final Cut Pro.
- Each extract is saved to a uniquely named folder in your Export Folder.
- Written in Apple Swift language and SwiftUI framework.
- No hidden costs, no subscriptions, no in-app purchases.

[!button text="Visit Website" target="blank" variant="info"](https://shotdata.theacharya.co)

---

### Shot Notes X

![](/static/ss-short-notes-x.png)

Shot Notes X, automatically combines notes from a CSV, ScriptE XML, or Movie Slate XML file with clips from Final Cut Pro X and Adobe Premiere.

Use ScriptE, Movie Slate, or your favorite spreadsheet application to take notes on location or while watching dailies, then use Shot Notes X to bring those notes into Final Cut Pro or Adobe Premiere using the template provided by Shot Notes X. CSV files can also be exported from various on set script supervision applications, or FileMaker Pro.

Shot Notes X combines the notes data with clips from a FCPXML, into a Final Cut Event or Premiere bin with complete metadata and named clips. In your NLE the notes are searchable via the search tools, and viewable in the list view enabling editors to quickly find the shot using their notes.

Shot Notes X, reduces the amount of work required to start editing, saving time and money. In only a few seconds Shot Notes X can have all notes from a spreadsheet applied to the footage, making it ready for editing.

Shot Notes X has been a big hit with editors, script supervisors, and post-production supervisors.

[![](/static/shot-notes-x.jpg)](https://www.youtube.com/watch?v=A1Diuxkf8E4)

Features:

- Match clips with notes automatically using filename, clip name, timecode, or scene take and angle.
- Add scene, take, or angle information to your clips
- Rename the clips using the scene and take
- Add a suffix or the camera angle to the clip names
- Add Keywords to your clips (Final Cut Pro Only)
- Add Favorite or Reject to your clips (Final Cut Pro Only)
- Add Notes to your clips
- Set the parent or subrole for your clips (Final Cut Pro Only)
- Create and Event/Bin for each scene with the clips from that scene\
- Supports Synchronized Clips and Multicam clips.
- Export a list of clips with common metadata from your XML that can be opened in spreadsheet applications to aid in logging
- Export a template shot log to take notes with while on set

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/us/app/shot-notes-x/id853468135?mt=12)

---

### Shutter Encoder

Shutter Encoder is one of the best video converter software, it handles images and audio too!

It has been designed by video editors in order to be as accessible and efficient as possible.

Shutter Encoder makes use of FFmpeg to handle its encoding, allowing support for almost every codec you’ve ever heard of, and many more you haven’t.

Don’t just take our word for it though, Avid themselves recommend Shutter Encoder as part of your Media Composer and ProTools ingesting workflow!

[!button text="Visit Website" target="blank" variant="info"](https://www.shutterencoder.com/en/)

---

### Sift Clips

Find any shot across all your drives, then drag it into Final Cut Pro.

![The Sift Clips panel in Final Cut Pro, with results for "laughing"](/static/sift-clips.jpg)

Sift Clips is visual and speech recognition software for Mac, with a workflow extension for Final Cut Pro. Describe a shot, a line or a person, and it finds the moment in any folder or drive you've added, including old projects and footage you never imported. Drives that aren't plugged in stay searchable.

- **Drag in just the moment:** clips arrive trimmed, with a marker, and link to your original files. Nothing is copied into your library.
- **Find similar:** drag a clip from the browser onto the panel to find shots that look like it.
- **People:** name someone once, then search for every clip of them.
- **Selects:** gather your picks and send them to Final Cut Pro as an event, or as a project in order.

Search runs on your Mac, and your footage isn't uploaded to be searched.

Free for 3 days or 25 searches, no card needed. Then USD$99 a year for one computer. Requires an Apple silicon Mac running macOS 15 or later.

Made by Boatner Studios.

[!button text="Visit Website" target="blank" variant="info"](https://siftclips.com/final-cut-pro/?ref=fcpcafe)

---

### SiliconSlap: Mac Port Speed Checker

Is your editing drive in the right port? Choose your Mac to see how fast each port is. On a Mac mini with M4 or M6, for example, the ports on the back reach about 3.2 GB/s with a fast SSD, and the USB-C ports on the front about 0.96 GB/s.

You can also type in the speed your drive reaches to see what may be holding it back, or a size in GB to see how long a copy takes. It covers 41 Macs with Apple silicon and runs in the browser, free and without an account. The speeds come from published tests, and the sources are on the page.

[!button text="Visit Website" target="blank" variant="info"](https://siliconslap.com/mac-ports)

---

### Siu

Siu is a standalone macOS app for making a first cut from your own travel footage. Describe the film you want to make, then review the proposed story and selected shots. You can ask for changes to individual shots before exporting.

The exported MP4 can be used as a reference clip for subsequent editing in Final Cut Pro. This is a flattened video, not an editable FCPXML timeline or a Final Cut Pro Workflow Extension.

[!button text="Visit Website" target="blank" variant="info"](https://siu.siuwork.com/en/)

---

### Smart Video Splitter

Smart Video Splitter is the perfect app for those who create professional or semi-professional stories with videos on social networks like Instagram, Facebook, Whatsapp and Snapchat.

[!button text="View on Mac App Store" target="blank" variant="info"](https://ulti.media/smart-video-splitter-for-instagram-facebook-whatsapp-and-snapchat-stories/)

---

### Snitt

**AI rough cuts that match how you edit.**

Snitt learns a creator's editing style from their published videos — how long pauses are allowed to run, which filler words get cut and which stay, how tight the cuts are — then rough-cuts new raw footage the same way.

You review the cut word-by-word on a transcript, then export straight to Final Cut Pro: media auto-relinks, and everything Snitt removed rides along as disabled connected clips anchored where they were lifted from — drag one back down to restore exactly that material. An MP4 render is optional.

Currently in free beta — new accounts get 10 hours of processing credit. Requires macOS 15 or later.

[!button text="Visit Website" target="blank" variant="info"](https://snitt.ai)

---

### SpectrumMark

If the director, producer and client each need a copy of the same cut with their name on it, export the timeline once from Final Cut Pro. Transfer the finished video to your iPhone and open it in **SpectrumMark**.

Choose **Visible → Review Copies** and enter one name per line. The app makes up to 10 separate files in a batch, on your phone. You can show each name on screen, embed a different hidden ID in each copy, or do both.

For hidden IDs, use an SDR video at least 72.4 seconds long. Keep the key. If a file comes back, open **Verify** with that key to check which copy it matches. Later edits can affect recovery. A match identifies the copy, not the person who shared it.

This workflow uses the standalone iPhone app (iOS 17 or later). US$0.99 includes unlimited visible watermarks and 10 invisible watermark operations per device each calendar month. Protecting three copies uses three operations. Automatic checks are included. A separate successful verification uses another operation. Optional Pro removes the limit for US$1.99/month or US$19.99/year.

[!button text="Visit Website" target="blank" variant="info"](https://inspirationlab.pengyifan-kiko.chatgpt.site/spectrummark)

---

### SpokesX Audio Loudness & Ducking Calculator

Summing a `-16.0 LUFS` dialogue role, a `-36.0 LUFS` music bed and a `-24.0 LUFS` SFX stem (`15%` duty cycle) produces `-15.9 LUFS` integrated loudness with `20.0 dB` dialogue-to-music separation. SpokesX Audio Loudness & Ducking Calculator checks summed loudness, **WCAG 1.4.7** (`20 dB`) background separation and lossy `AAC-LC` / `Opus` inter-sample True-Peak overshoot (`+0.3` to `+0.8 dB`) against YouTube, TikTok/Reels (`-14 LUFS`, `-1.5 dBTP`), Video Podcast (`-16 LUFS`) and Broadcast EBU R128 (`-23 LUFS`) delivery targets before or after exporting a master from Final Cut Pro.

You can also copy local `ffmpeg loudnorm` and `sidechaincompress` commands or export `.csv`, `.json` and `.md` audio spec sheets for client delivery handoff.

The free calculator runs in the browser with no login or media upload, outside Final Cut Pro. It computes deterministic loudness and ducking math from entered role levels rather than reading `.fcpxbundle` libraries or audio files directly (SpokesX's main AI video workspace is a separate paid service).

[!button text="Visit Website" target="blank" variant="info"](https://www.spokesx.com/tools/video-audio-loudness-lufs-calculator)

---

### SpokesX Video Bitrate & File Size Calculator

Exporting a 60-second `1080p30` H.264 master at `8.0 Mbps` video + `192 kbps` AAC audio produces a `61.4 MB` file at `0.129 BPP` (bits-per-pixel), whereas a `4K60` (`3840x2160`) delivery at `35.0 Mbps` HEVC/H.265 requires `263.9 MB` (`0.070 BPP`). SpokesX Video Bitrate & File Size Calculator estimates target video bitrates, BPP compression density, total storage/transfer footprints and upload times across H.264/AVC, HEVC/H.265 and AV1 against YouTube, TikTok, Instagram Reels, LinkedIn, X and client review upload ceilings after exporting from Final Cut Pro.

You can also copy ready-to-run local `ffmpeg` two-pass / CRF transcode commands or export `.csv`, `.json` and `.md` delivery spec sheets for post-production handoff.

The free calculator runs in the browser with no login or media upload, outside Final Cut Pro. It computes deterministic bitrate, BPP and file-size math from resolution, frame rate, codec and duration inputs rather than reading `.fcpxbundle` libraries or media files directly (SpokesX's main AI video workspace is a separate paid service).

[!button text="Visit Website" target="blank" variant="info"](https://www.spokesx.com/tools/video-bitrate-file-size-calculator)

---

### SpokesX Video Thumbnail & HTML5 Poster Contrast Checker

Exporting a still frame from Final Cut Pro for a YouTube thumbnail, vertical Reels/Shorts cover, or web `<video poster>` image often loses legibility once platform duration badges or semi-transparent gradient scrims overlap headline text. SpokesX Video Thumbnail & HTML5 Poster Contrast Checker computes exact IEC 61966-2-1 sRGB linearization, CIE BT.709 relative luminance, and Porter-Duff alpha-composited contrast ratios against WCAG 2.1/2.2 AA (`4.5:1` / `3.0:1`) and AAA (`7.0:1`) thresholds, and solves the minimum scrim opacity `%` required to pass.

You can drop a local exported `.png`, `.jpg`, or `.webp` frame to sample pixel regions directly, preview safe-zone crops and badge collisions across 6 social aspect ratios (`16:9`, `9:16`, `4:5`, `1:1`), and copy zero-CLS HTML5 `<video preload="none" poster>` + `<link rel="preload" as="image">` snippets.

The free checker runs 100% locally in the browser via Canvas API with no login or file upload, outside Final Cut Pro. It evaluates exported still images and hex palettes rather than reading `.fcpxbundle` libraries directly (SpokesX's main AI spokesperson video workspace is a separate paid service).

[!button text="Visit Website" target="blank" variant="info"](https://www.spokesx.com/tools/video-thumbnail-poster-contrast-checker)

---

### SpokesX Video Transcript, SRT / WebVTT Converter & Audio Description Planner

Converting a Final Cut Pro `.srt` caption export to W3C `WEBVTT` (`.vtt`) with `line:82%` desktop or `line:72%` vertical `9:16` safe-zone cues—or shifting all timestamps by `+2500 ms` after inserting a brand intro bumper—normally requires manual re-timing or command-line scripts. SpokesX Video Transcript, SRT / WebVTT Converter & Audio Description Planner bidirectionally converts SubRip (`HH:MM:SS,mmm`) and WebVTT (`HH:MM:SS.mmm`) tracks, auto-times plain spoken scripts (`100–200 WPM`, `38 CPL`), repairs `0 ms` floor clamping and cue overlaps, and scans dialogue silence gaps (`>=1.8 s` at `150 WPM`) for WCAG 2.2 SC `1.2.3` / `1.2.5` Audio Description capacity.

You can also deduplicate rolling captions into clean `[MM:SS]` crawlable HTML5 `<details>` transcripts and export `.vtt`, `.srt`, `.html` (multi-track `<video>`), `.md`, `.json` and starter `.descriptions.vtt` files for post-production web delivery.

The free utility runs 100% locally in the browser with no login or media upload, outside Final Cut Pro. It parses text scripts and `.srt`/`.vtt` subtitle files directly rather than reading `.fcpxml` or `.fcpxbundle` libraries (SpokesX's main AI spokesperson video workspace is a separate paid service).

[!button text="Visit Website" target="blank" variant="info"](https://www.spokesx.com/tools/video-transcript-srt-vtt-converter)

---

### SRT Overlap Check

If one caption ends at `00:00:02,001` and the next starts at `00:00:02,000`, they overlap by one millisecond. SRT Overlap Check lists the cue numbers and duration of each adjacent overlap so you can find those pairs before importing captions into Final Cut Pro.

The free, open-source scanner runs locally with Python 3.9 or later. It reads numbered UTF-8 SRT files and leaves the original untouched. The [Final Cut Pro guide](https://github.com/krisco65/srt-overlap-check/blob/main/FINAL-CUT-SRT-PARTIAL-IMPORT.md) explains how to check for missing captions separately.

[!button text="Visit Website" target="blank" variant="info"](https://github.com/krisco65/srt-overlap-check)

---

### srt2subtitles

Imagine you are using Final Cut Pro to edit videos and want to add built-in subtitles. You may utilize AI audio transcription tools like [Whisper](https://openai.com/research/whisper), [MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper), [Aiko](https://sindresorhus.com/aiko) or any online audio transcription platform, you will get SRT files. **SRT files in [Final Cut Pro](https://www.apple.com/au/final-cut-pro/) cannot be edited** for subtitle text style and timing, unlike software such as [Premiere Pro](https://www.adobe.com/au/lead/creativecloud/premiere.html?), [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve), and [Sony Vegas](https://www.vegascreativesoftware.com/us/vegas-pro/). Final Cut Pro does not provide the capability to edit the style of subtitles within the software. Manually changing the text content and timing of SRT files can be time-consuming. To efficiently batch process AI subtitles and edit their style, such as font, size, position, borders, shadows, etc., the best approach is to make the changes within Final Cut Pro itself. **srt2subtitles** provides the quickest way to convert SRT files into fcpxml files that can be edited for subtitle style within Final Cut Pro. Simply run the command line and open the fcpxml file in Final Cut Pro.

![](/static/srt2subtitles-cli.gif)

[!button text="Visit Website" target="blank" variant="info"](https://github.com/shaishaicookie/srt2subtitles-cli)

---

### Subtitles Extractor

Subtitles Extractor allows you to extract subtitles from movies where they are “printed” (i.e. not on a separate track) and export them to SRT format.

[!button text="View on Mac App Store" target="blank" variant="info"](https://ulti.media/subtitles-extractor/)

---

### Subvert

![](/static/subvert.png)

Subvert expands on Final Cut Pro X's captioning capabilities. It makes editing with captioned footage easy and powerful.

Subvert is a great app to deal with subtitles in FCP. You provide a SRT file and it will create a FCPXML with Captions or Titles. You can precise the Role Name and choose the Text Settings.

When the FCPXML is converted, it can automatically open the FCPXML in FCP, which is very convenient. It will let you choose which library to import the XML into and then it will create a “Subtitles” event.

Something very nice about those Titles: the name of the Titles is matching the content of the Title. So that you can search directly into the index the content of your Titles. And if you want to change what’s written inside the Titles, its name will change accordingly.

It’s also possible to go the other way around. Export a FCPXML of your project with your Titles, and then you’ll be able to convert it into SRT file.

The app is available in the Mac App Store for 19.90USD.

**SRT to FCPXML Titles with Role Name:**

![](/static/subvert-01.png)

**Automatically open into FCP:**

![](/static/subvert-02.png)

**Search Titles into the index by content:**

![](/static/subvert-03.png)

**FCPXML to SRT:**

![](/static/subvert-04.png)

:::review
<span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span><span class="fa fa-star checked"></span>

I use Subvert. Love it.
I remember I prefered Subvert, because when you change the text of the subtitle, it also change the name of the title. So it’s very convenient for searching in the index.

_Matthieu Laclau_
:::

[!button text="Visit Website" target="blank" variant="info"](http://www.subvertapp.com)

---

### Sync-N-Link X

“AutoSync” for Final Cut Pro X: batch sync dual-system sound using jam-synced SMPTE/EBU timecode.

Eliminate the time-consuming chore of manually synchronizing dailies (a.k.a. rushes) by batch processing an Event of unsynchronized clips exported from Final Cut Pro X.

Sync-N-Link X looks for audio whose free-run Timecode matches a video clip’s Timecode (although a matching video and audio clip don’t have to start at the same time, have the same duration, or even have the same frame rate).

Sync-N-Link X uses content created dates to find video and audio that were recorded on the same day for syncing.

Choose whether the synchronized clips are named after the video or audio clips - the original video and audio clip names are available inside the synchronized clips.

Synchronized clips can contain more than one audio clip (for cases where audio recording was stop/started during a take).

Sync-N-Link X adds a "Synced" keyword for the video range (essentially trimming the clip to the video duration). Any unused video and audio clips are marked with a "Not Synced" keyword.

Sync-N-Link X assigns audio Subroles and component names to second-system audio tracks and camera audio, giving the user dynamic control over audio playback during editorial.

[Case study: Electric Entertainment's workflow for "Leverage"](http://www.apple.com/finalcutpro/in-action/electric/).

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/au/app/sync-n-link-x/id517599985?mt=12)

---

## T

### TakeLint

The price is right in the end card, but did the captions change the currency? TakeLint checks a short ad against the approved price and promo code. In the eight-second example, the shelf says ₩3,600 and the Japanese caption says 3,600円. The first place to look is 00:04.5.

For a full timeline export, pair a review MP4 with an SRT file of the same name. In Final Cut Pro, choose **Relative to Timeline** when exporting the captions so the cue times line up with playback, even if the project starts at 01:00:00:00.

The free browser tool reads the captions and samples up to 12 frames locally. Clips can be up to 60 seconds and 150 MB. Play through the cut to check the audio and anything between samples. An optional Studio subscription (US$9/month on the web) adds version comparison and shareable reports.

[!button text="Visit Website" target="blank" variant="info"](https://takelint.pages.dev/#2plus1)

---

### Talking Assembly

**All the talking. One timeline.**

Talking Assembly is a Mac app that turns a folder of raw footage into an editable talking assembly for Final Cut Pro. It finds the speech, keeps some context around it, and gives you a timeline that links back to your original clips.

- **Choose the footage:** select a shoot folder. Nested folders are included, and your media stays on its original drive.
- **Give the talking room:** keep 1, 2, 3 or 5 seconds around speech. Nearby selections are joined so a conversation keeps its flow.
- **Open it in Final Cut:** import the assembly, review the selections and adjust each cut.
- Speech detection runs on your Mac. No uploads, no account, no per-minute fees.

It doesn't make transcripts, identify speakers or make story decisions, and you should review every assembly. MOV and MP4 work best; raw Insta360 INSV files need exporting first.

The app is signed by NEL Innovation Labs Pty Ltd and notarised by Apple. It's a one-time purchase: USD$19 for the first 100 purchases, then USD$39. Requires an Apple Silicon Mac running macOS 14 or later. Final Cut Pro is a separate purchase.

[!button text="Visit Website" target="blank" variant="info"](https://nelinnovationlabs.com/talking-assembly?utm_source=fcp_cafe&utm_medium=referral&utm_campaign=talking_assembly_launch&utm_content=review)

---

### Transcriber

Automatic transcription and subtitles generator.

Transcriber is the ultimate app to transcribe and generate subtitles in sync with the video.

[!button text="Visit Website" target="blank" variant="info"](https://ulti.media/transcriber/)

---

### Transfer Toolbox

Transfer Toolbox allows you to convert **Final Cut Pro (for Mac)** Libraries into **Final Cut Pro (for iPad)** Projects!

![](/static/transfer-toolbox-1-1-0.jpg)

You can now easily get from your Desktop to your iPad!

Simply drag your existing Final Cut Pro library into the application's drop zone.

You should ensure your library only has a single event, and all project timecode starts at **00:00:00:00**.

All Motion Content and Media should be contained within the Library.

If you have custom fonts on the Mac Final Cut Pro library, you should manually install them on the iPad before importing the project.

[!button text="Visit Website" target="blank" variant="info"](https://transfertoolbox.fcp.cafe)

---

### Trusty Calculator — Aspect Ratio Calculator

Will a 4:5 crop cut off one of the speakers in a two-shot? Scroll to **Fit or Fill**, enter a 3840 × 2160 source, choose **Portrait 4:5** (1080 × 1350) and click **Compare Fit and Fill**.

With square pixels, a centered Fill keeps the middle 1728 pixels of the original frame and cuts 1056 from each side. Fit keeps the entire shot and shows how much space is left above and below it. The diagram helps you decide which shots to reframe in Final Cut Pro.

The calculator runs in a browser for free. All you need are the dimensions. No footage or project files are uploaded.

[!button text="Visit Website" target="blank" variant="info"](https://trustycalculator.com/math/aspect-ratio-calculator)

---

## U

### Ulti.Media Converter 2

The Swiss army knife for transcoding, workflow and multimedia file management.

[!button text="Visit Website" target="blank" variant="info"](https://ulti.media/converter/)

---

## V

### Valmera FCPXML Handoff Exercise

Valmera Editorial prepared a short practice exercise for checking a revised picture cut in Final Cut Pro. The download includes two FCPXML 1.10 sequences, a shared silent source video with a visible frame counter, and a separate reference MP4. Shortening one middle shot moves the start of the last shot from 00:08 to 00:06.

The exercise explains how to place or relink the source file and check the result in a practice library. The XMLs passed Apple's structure validation. Check import and relink in your own version of Final Cut Pro.

[!button text="Open the Handoff Exercise" target="blank" variant="info"](https://valmera.io/compare/valmera-vs-cutler#fcpxml-exercise)

---

### VidFinder

**Search all your footage by describing the shot, then drag clips into Final Cut Pro.**

VidFinder brings the video files on your Mac, external drives, iCloud Drive and Google Drive folders into one library, where you can scrub through previews without opening each file. Search by file name, folder name or tag, or type what's in the shot, for example "drone shot over a beach at sunset". The search model runs on your Mac, and your footage is never uploaded, moved or renamed.

When you find the clip, drag it straight into Final Cut Pro. It reads 20 formats including MOV, MP4 and MXF. BRAW and R3D aren't supported yet, and media inside Final Cut Pro libraries isn't indexed, so point it at the folders that hold your original media.

There is a free 7-day trial, then US$15 a month or US$150 a year. Requires macOS 14 or later on Apple silicon.

[!button text="Visit Website" target="blank" variant="info"](https://vidfinder.io)

---

## W

### WordCut

WordCut is a free, open-source browser editor for making a rough cut of an interview. Select a false start in the transcript, delete it and listen across the cut. Export FCPXML 1.10 to keep editing with the original media in Final Cut Pro.

To try the handoff, download `before.mp4` and `after.fcpxml` from the sample page. Import the XML into a test library and relink to `before.mp4`. The 25 fps sequence has five clips. At the first cut, the source counter jumps from `00:03:18` to `00:04:17`.

The XML carries the cuts. To use WordCut's audio mix, export a WAV, line it up at the start of the project and mute the original audio.

[!button text="Try the FCPXML Sample" target="blank" variant="info"](https://zzgtylor.github.io/WordCut/examples/)

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/zzgtylor/WordCut)

---

## X

### X2Pro

![](/static/ss-x2pro.png)

Move your Final Cut Pro X projects to the audio suite simply and quickly. X2Pro Audio Convert takes your FCP X XML and creates an AAF with embedded or referenced audio media which Avid Pro Tools can open as a session, delivering seamless integration between the two applications..

X2Pro Audio Convert is a cutting edge conversion application for delivering FCP X projects for audio finishing, it is easy to use directly from within FCP X.

Taking advantage of the innovative Roles features in FCP X, X2Pro allows you to choose how these are converted to tracks; their order, packing and whether they are included, allowing sound designers to start working immediately.

Media can be embedded in the AAF (and trimmed with handles to minimise file size) to create a single, simple to transfer, file. Alternatively the AAF can reference external media which is ideal when FCP X and ProTools have access to the same shared storage.

Those who do not need the advanced functions of referenced, trimmed media, or close control of the conversion of Roles, can look at the cost effective X2ProLE.

X2Pro faithfully translates your audio timeline along with L-cuts, J-cuts, transitions, levels, automatic gain and fade handles, as well as the incredibly powerful FCP X compound clips. Transitions are converted into linear cross fades. Audio media can be any QuickTime supported audio, non-PCM audio is converted to PCM at either 16 or 24 bit.

R3D media is supported.

Multicam Clips are effectively translated taking across the audio of the selected angle.

X2Pro gives a clear warning when it comes across elements of a sequence which it cannot translate such as time maps and effects.

We recommend rendering an off-line or proxy version of the flattened video and exporting that if a reference is needed within Pro Tools. Only audio media is translated by X2Pro.

Requirements

- FCP X, 10.0.4 or later and XML from 1.1
- X2Pro is tested on the latest release OS and the previous release
- Pro Tools v7.0 or later for AAF import (not LE versions, v7 and v8 require Digitranslator for AAF import)

X2Pro uses Marquis Media Highway technology to integrate FCP X into the established professional audio workflow. Marquis Media Highway is the core technology employed by Marquis’ media integration products – it improves how broadcast production systems interoperate by delivering a seamless and cost-effective integration between leading broadcast content applications. Marquis Broadcast specializes in content workflows and media integration software and has been delivering solutions to broadcast since 1998.

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/ph/app/x2pro-audio-convert/id501688639?mt=12)

---

### Ximport AE

Ximport AE is a powerful After Effects plug-in that imports XML files from Final Cut Pro. This plug-in offers the most complete workflow for translating a timeline from Final Cut Pro to Adobe After Effects.

Watch the QuickStart video at the right to get an introduction to Ximport AE. It is a very powerful plug-in, and the best way to get to know it is to use it.

[!button text="View on FxFactory" target="blank" variant="info"](https://fxfactory.com/info/ximportae/)

---

### Xsend Motion

The missing piece between Final Cut Pro and Motion 5: Xsend Motion from Automatic Duck.

Xsend Motion converts your FCP timeline into a Motion project in just seconds, translating Transforms like Position and Scale, Opacity and blending modes, titles and many third party effects as well.

A new Motion project is created referencing the same media files used by Final Cut Pro, no new media is created. You can easily adjust your footage in Motion, everything is live and not baked-in.

Uploaded by Automatic Duck on 2017-12-05.
You can send an entire project from FCP to Motion, or you can export the contents of a compound clip to XML and translate that into Motion. Your Motion work can be exported back to FCP as a QuickTime movie or published as a Generator. Any time you have a clip or set of clips in FCPX that want to use in Motion, Xsend Motion is the tool you need to send those projects across.

Xsend Motion integrates with the Final Cut Pro Share menu as well as with XML exports from FCP 10.2.1 and later, including Final Cut Pro X 10.6.

[!button text="View on FxFactory" target="blank" variant="info"](https://fxfactory.com/info/xsendmotion/)

---

### XtoCC

The all-in-one tool to move a Final Cut Pro X Event or Project to Premiere Pro, After Effects, Audition, FCP 7 and beyond!

This app translates Final Cut Pro X Library XML (fcpxml) and converts it for import into Adobe's Creative Cloud apps, Premiere Pro CS6, Final Cut Pro 6 or 7, or other applications.

Your Final Cut Pro XML is ready for:

- Premiere Pro, and then to:
- AAF to Avid Media Composer and Pro Tools
- OMF output for ProTools, etc.
- EDL
- After Effects
- Audition
- Final Cut Pro 7
- other Final Cut Pro 7 XML workflow tools

Check the XtoCC Support document for instructions, including listings of what translates and what doesn't.

Requirements:

- Final Cut Pro version 10.0.1 or later
- An application that imports Final Cut Pro XML (such as Final Cut Pro 7 or 6, Premiere Pro CC, After Effects CC, Audition CC, DaVinci Resolve, Color, etc.)

[!button text="View on Mac App Store" target="blank" variant="info"](https://apps.apple.com/au/app/xtocc/id487899517?mt=12)

---

## Discuss this page

<script src="https://giscus.app/client.js"
        data-repo="CommandPost/FCPCafe"
        data-repo-id="MDEwOlJlcG9zaXRvcnk5NTAwMjEwMg=="
        data-category="Website Discussions"
        data-category-id="DIC_kwDOBamd9s4CW0qy"
        data-mapping="pathname"
        data-strict="0"
        data-reactions-enabled="1"
        data-emit-metadata="0"
        data-input-position="bottom"
        data-theme="dark"
        data-lang="en"
        data-loading="lazy"
        crossorigin="anonymous"
        async>
</script>
