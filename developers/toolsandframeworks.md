# Tools & Frameworks

This section of the site is dedicated third party developer tools and frameworks.

---

## A

### Airlift

![](/static/airlift-social-card.png)

Airlift provides and automated method to upload & merge *.csv or *.json data files with attachments to [Airtable](https://www.airtable.com) database.

Some of the core features include :

- Automated uploading of `.csv` or `.json` data to Airtable
- Ability to update and auto-create new entries for [single select field](https://support.airtable.com/docs/single-select-field) and [multiple select field](https://support.airtable.com/docs/multiple-select-field)
- No subscription of third party platform required
- Ability to upload attachments via build-in Dropbox client
- Ability to upload attachments to multiple attachment columns
- Uses long-lived refresh token for Dropbox client

If you are a FCP user or developer who is trying to send or upload data to Airtable, you can use our tool!

Spearheaded by [Vigneswaran Rajkumar](https://bsky.app/profile/vigneswaranrajkumar.com).

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/TheAcharya/Airlift)

---

## C

### CSV2Notion Neo

![](/static/csv2notion-neo-social-card.png)

CSV2Notion Neo provides an advance method to upload & merge *.csv or *.json files with images to Notion database.

Some of the core features include :

- Merge CSV or JSON with the existing database, using the first column as a key to combine existing rows
- Choose column types manually instead of letting Notion detecting them automatically
- Link or create new entries in relation columns based on their values automatically
- Easily upload files into the designated "Files & Media" column
- Assign a icon for each row for quick identification
- Set a cover or embed an image for each row to enhance visual representation
- Upload image files for covers or icons

If you are a FCP user or developer who is trying to send or upload data to Notion, you can use our tool!

Spearheaded by [Vigneswaran Rajkumar](https://bsky.app/profile/vigneswaranrajkumar.com).

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/TheAcharya/csv2notion-neo)

---

## F

### fcpxml-premiere-xml

**fcpxml-premiere-xml** is a small, dependency-free JavaScript library that converts Final Cut Pro FCPXML timelines to Final Cut Pro 7 XML (XMEML) for Adobe Premiere Pro, and Premiere Pro XML back to FCPXML.

It handles sequences, video and audio tracks, clip positions and in and out points, gaps, connected clips, secondary storylines, compound clips (flattened), multicam clips (active angle), stereo audio and media links. It runs in the browser or in Node.js, and is MIT licensed.

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/shenjiayi692-maker/fcpxml-premiere-xml)

---

### FxCore

**FxCore** is a node-based compositing engine inspired by Quartz Composer and designed for the demanding workloads of visual effects hosted by video applications.

FxCore powers the most advanced products you see in FxFactory, providing Metal GPU acceleration to our plugins running in Final Cut Pro, Premiere Pro, After Effects and Motion.

[!button text="Visit Website" target="blank" variant="info"](https://fxfactory.com/fxcore/)

---

### FxGrip

**FxGrip** is an open-source (MIT License) Objective-C framework for building FxPlug 4 plugins for Final Cut Pro and Apple Motion. It wraps Apple's FxPlug host APIs and adds features the SDK does not provide, from custom inspector controls to presets, FCPXML, and ML inference. Plugins subclass `FxGripTileableEffect` or `FxGripTileableGenerator` and adopt only the parts they need. It targets macOS 13.5+ and FxPlug 4.3.5.

#### Core Features

- **Host API wrappers** – Versioned wrappers for the FxPlug host APIs, plus FxGrip APIs for parameter tags, grouping, bounds, presets, and custom parameter creation
- **Custom controls** – Curves, curve sets, sections, banners, switches, progress and status bars, live image previews, web views, and an object tracker
- **On-screen controls** – A base class and parts for points, paths, polygons, and tracked objects
- **Shader effects** – Metal fragment shaders and Slang compute kernels described by JSON5 parameter metadata
- **Presets & FCPXML** – A typed FCPXML document model with schema validation and pasteboard support, and `.fxpreset` files compatible with FxFactory
- **ML inference** – A backend-neutral inference layer with image and video effect and generator templates and a persistent model cache
- **Analysis** – FxAnalyzer frame analysis with per-frame data storage
- **3D Space** – A SceneKit engine with physics and particles, and a Swift RealityKit engine (macOS 15+)
- **Licensing** – A store-neutral licensing extension with FxFactory and Mac App Store (StoreKit 2) providers
- **Workflow extensions** – A companion framework that links a plugin to a Final Cut Pro workflow extension

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/belisoful/FxGrip)

---

### FxKit

An open-source (MIT License) Swift implementation of FxPlug plugins for Final Cut Pro and Apple Motion.

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/jslinker/FxKit)

---

## M

### MarkersExtractor (CLI & Library)

![](/static/markersextractor-social-card.png)

MarkersExtractor is Marker metadata extraction and conversion tool for Final Cut Pro. It is both a CLI Tool and an API Library.

Some of the core features include :

- Accurately extract Markers from FCP's FCPXML/FCPXMLD
- Ability to batch extract and render stills or animated GIFs based on each marker's timecode
- Ability to batch burn-in labels of each marker's metadata onto the stills or animated GIFs

Spearheaded by [Vigneswaran Rajkumar](https://bsky.app/profile/vigneswaranrajkumar.com).

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/TheAcharya/MarkersExtractor)

---

## O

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

### OpenTimelineIO

![](https://raw.githubusercontent.com/AcademySoftwareFoundation/OpenTimelineIO/main/docs/_static/OpenTimelineIO%403xDark.png)

OpenTimelineIO is an interchange format and API for editorial cut information. OTIO contains information about the order and length of cuts and references to external media. It is not however, a container format for media.

For integration with applications, the core OTIO library is implemented in C++ and provides an in-memory data model, as well as library functions for interpreting, manipulating, and serializing that data model. Within the core is a dependency-less library for dealing strictly with time, `opentime`.

The project also supports an official python binding, which is intended to be an idiomatic and ergonomic binding for python developers. The python binding includes a plugin system which supports a number of different types of plugins, most notably adapters, which can be used to read and write legacy formats into the OTIO data model.

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/AcademySoftwareFoundation/OpenTimelineIO)

---

## S

### SubtitleKit

Package for creating, modifying, and managing subtitle files, such as SubRip (.srt).

Supported formats

| Format | File extension | Is supported |
| --- | --- | --- |
| SubRip | .srt | Yes |
| WebVTT | .vtt | Partially |
| SubViewer | .sub | No |
| YouTube Captions | .sbv | No |
| TTML | .ttml | No |
| DXFP | .dxfp | No |

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/ggoraa/SubtitleKit)

---

### swift-daw-file-tools

A Swift library for reading and writing common import/export file formats between popular DAW and video editing applications with the ability to convert between formats.

#### Supported File Formats

|              Format               |        Read         |                Write                |
| :-------------------------------: | :-----------------: | :---------------------------------: |
|     Cubase: Track Archive XML     | marker tracks only† |         marker tracks only†         |
| Pro Tools: Session Info text file |    full support     |                 n/a                 |
|        Standard MIDI File         |       planned       | convert marker tracks to MIDI files |
|            Logic Pro X            |      planned‡       |              planned‡               |
|    Final Cut Pro XML (FCPXML)     |    full support     |            basic support            |
|        Adobe Premiere XML         |       planned       |               planned               |
|          SubRip SRT File          |    full support     |            full support             |

*† Full read/write support for Cubase Track Archive XML files is implemented for marker tracks only at this time, and only when in absolute timebase or musical timebase where the tempo track uses only 'Jump' tempo events and there are no 'Ramp' tempo events.* Full support for all track and event types may come in a future version of this library on an as-needed basis.

*‡ Research is needed for Logic Pro X to determine what file formats are common and the viability of their implementation*.

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/orchetect/swift-daw-file-tools)

---

### swift-timecode

![](/static/swifttimecode-banner.png)

The most robust, precise and complete Swift library for working with SMPTE timecode. Supports 22 industry timecode frame rates, including conversions to/from timecode strings and offering timecode-based calculations.

Timecode is a standard for representing video frames and used for video burn-in timecode (BITC), or display in a DAW (Digital Audio Workstation) or video playback/NLE applications.

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/orchetect/swift-timecode)

---

### SwiftSecuencia

SwiftSecuencia provides a type-safe, Swift-native API for creating and exporting media timelines. Build timelines programmatically and export to professional formats for Final Cut Pro, audio production, and more.

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/intrusive-memory/SwiftSecuencia)

---

## V

### Vuo

Vuo is a visual programming tool using patches and 'noodles' to construct a composition that will process video. Those compositions will be able to be published directly for use within FCPX. You can build effects, generators and transitions.

[![](/static/yt-vuo.jpg)](https://www.youtube.com/watch?v=bXuDaWpSbiE)

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/vuo/vuo)

[!button text="Visit Website" target="blank" variant="info"](https://vuo.org/why-choose-vuo)

---

## X

### XLKit

![](/static/xlkit-social-card.png)

**XLKit** is a modern Swift library for creating and manipulating Excel (.xlsx) files on macOS and iOS. XLKit provides a fluent, chainable API that makes Excel file generation effortless while supporting advanced features like image embedding, CSV/TSV import/export, cell formatting, and both synchronous and asynchronous operations. Built with Swift 6.0 and targeting macOS 12+ and iOS 15+, it offers type-safe operations, comprehensive error handling, and security features. iOS support is available and tested in CI/CD.

Created by [Vigneswaran Rajkumar](https://bsky.app/profile/vigneswaranrajkumar.com).

[!button text="View on GitHub" target="blank" variant="info"](https://github.com/TheAcharya/XLKit)

---

!!!
Want to contribute? [Learn more here!](/contribute/)
!!!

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
