<p align="center"><img src="images/icon.png" width="128" height="128" alt="PhotoSift icon"></p>

<h1 align="center">PhotoSift</h1>

<p align="center">Fast RAW culling for macOS. Rate, label and reject from the keyboard; Lightroom reads the result.<br>
macOS 14 Sonoma or later · Apple silicon · works offline</p>

<p align="center"><a href="../../releases/latest"><b>Download the latest version</b></a></p>

---

Open a folder or a memory card with thousands of RAW files and start sorting in about a second. PhotoSift shows
the preview each camera stores inside its RAW files, so stepping from photo to photo takes a few milliseconds.

- **Keyboard culling.** 1–5 stars, X reject, colour labels, undo. Hold a number key and press → to rate a run of photos.
- **Clear at a glance.** Every tile shows its stars, colour label and tag under the photo; the top bar filters by colour and by stars (exactly, at least or at most).
- **Smart Select** (⌥⌘A) suggests the best frame of each burst and the strongest photos; **Select like my picks** (⇧⌘S) finds photos that look like the ones you rated highly. Suggestions only: nothing is rated for you.
- **Bursts.** Frames shot within a moment are grouped; collapse them to one tile, step through the frames, reject the rest in one key.
- **Faces and focus.** Close-ups of every face, a hint when eyes may be closed, and the sharpest frame of each burst marked. Hints only: PhotoSift never rates or rejects anything on its own.
- **Zoom to face.** Z goes straight to 100 % on the main face.
- **Compare and survey** up to 16 photos side by side; pin a reference photo and lock zoom across panes.
- **Tag** a quick "maybe" with T, then show tagged or untagged photos with one key. Clipping overlay, slideshow, and a list view with one row per photo.
- **Optional hints**, off by default: a quality score with smart buckets, identical and similar photos (⇧D jumps to the next group), and a people filter that groups photos by face.
- **Develop settings for Lightroom.** Exposure, tone, white balance, colour, detail and black & white, presets, copy and paste, and spot healing, with an approximate preview. Written to the sidecar for Lightroom to apply on import.
- **Keywords and batch rename** (⌘K, ⌃⌘R), with undo.
- **Second display.** ⌃⌘F shows the loupe full screen on another monitor while the grid stays on the first.
- **Keyboard profiles**, including a left-hand layout; every key can be changed.
- **All metadata** of a photo with ⌘I, searchable.
- **Cards.** Cull straight from a card, or ingest with verified copies and skip the photos you rejected.
- **Camera time sync** for shoots with several bodies.
- **Lightroom Classic** reads ratings, labels, rejects, keywords and develop settings from the `.xmp` sidecar files PhotoSift writes. Your image files are never changed.
- **Works offline.** No account, no upload, no analytics, no update checks. Face analysis runs on your Mac with Apple's Vision framework.

Tested on Canon CR3 (R6, R6 II) and DJI DNG and JPEG. Nikon, Sony, Fujifilm, Panasonic and Olympus RAW files are supported but have not yet been tested with real files.

## Install

<img src="images/install-window.png" width="560" alt="The PhotoSift install window: drag PhotoSift to Applications">

1. Download **PhotoSift-0.5.0.dmg** from [Releases](../../releases/latest), open it, and drag PhotoSift to **Applications**.
2. PhotoSift is not signed or notarised by Apple, so macOS blocks the first start. Allow it once:
   - Open PhotoSift and click **Done**. Then go to **System Settings → Privacy & Security**, scroll to **Security**, and click **Open Anyway**; or
   - in Terminal, run `xattr -dr com.apple.quarantine /Applications/PhotoSift.app`, then open PhotoSift.
3. Read and accept the experimental-software notice PhotoSift shows the first time.

**Install Guide.pdf** (attached to each release and inside the DMG) walks through these steps and the basics of culling.

## Legal notice

PhotoSift is experimental software, provided free of charge **"as is"**, without warranty of any kind, express or
implied. To the fullest extent permitted by applicable law, its authors accept **no liability for any damage or loss**
arising from its use, including loss or corruption of photos or other data, damage to storage devices, and damage to
the operating system or other software, including other image software. You use it at your own risk and are
responsible for keeping verified backups. The full notice and licence come with the app (Help → Legal Notice) and as
**Legal Notice.pdf** in the DMG.

## About this repository

This repository contains the released builds only. The source code is kept private.
