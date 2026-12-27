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
