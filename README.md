<p align="center"><img src="images/icon.png" width="128" height="128" alt="PhotoSift icon"></p>

<h1 align="center">PhotoSift</h1>

<p align="center">Fast RAW culling for macOS. Rate, label and reject from the keyboard; Lightroom reads the result.<br>
macOS 14 Sonoma or later · Apple silicon · works offline · updates itself</p>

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
- **Develop settings for Lightroom.** Exposure, tone, white balance, colour, detail and black & white, presets, copy and paste, and spot healing, with an approximate preview. Written to the sidecar for Lightroom to apply on import. Not yet tested with a Lightroom import: try them on a copy of a folder first.
- **Crop, straighten and export.** Crop tool (K), straighten from lines, the horizon or people (⇧K), Upright and Transform, written to the sidecar for Lightroom; export to JPEG, TIFF, PNG or HEIC (⇧⌘E) as new files, never over an original, several sizes and formats in one run, with watermarks (text and picture layers, a tiled proof mode, kept off faces).
- **Tethered shooting for Canon, Nikon and Sony.** File › Start Tethered Session…: the camera connects by itself, reconnects at once after the camera or the Mac sleeps or the cable is pulled, and photos taken meanwhile are fetched; none is lost or fetched twice. Each new photo gets a develop preset or the last photo's settings, a name pattern and creator, copyright and keywords. Remote shutter, exposure settings, live view with overlays (grid, ghost of the last shot, focus peaking) and focus. For studios: a backup copy of every shot, capture folders and SKU names (also from a barcode scanner), a client view on a second display, studio checks as badges, bracketing, interval and focus stacking. Tested with a simulated camera so far; Wi-Fi and Ethernet are not supported yet.
- **Masks and more in Adjust.** Linear and radial gradients and a brush, Color Mixer, white-balance picker, before/after (Y), a RAW preview while you edit, paste from the previous photo or only some settings, Edit Selected, even out exposure across photos, vectorscope and waveform, and composition guides. **One-click masks** for the subject, people, sky or faces, masks limited to a brightness or colour range, drag on the photo to adjust a colour or tone, preset preview on hover, and MIDI controllers for the sliders. Written for Lightroom; masks are not yet checked with a Lightroom import.
- **Presets both ways with Lightroom.** Lightroom's own presets show up in PhotoSift, and presets you save can go straight into Lightroom. **Color Grading** wheels and **Reference Look** (match photos to any picture) in the Adjust panel. Not yet checked in Lightroom itself: try them on a copy of a folder first.
- **Command box (⌘P)** runs any command, preset, folder or filter from a few typed letters. **Grouping** into scenes and similar photos, with the best of each group first.
- **Keywords and batch rename** (⌘K, ⌃⌘R), with undo.
- **Move or copy to a folder.** Right-click the selected photos › Move to / Copy to, or drag them onto a folder in Finder and choose Move or Copy. Each photo always takes its `.xmp` sidecar and its RAW+JPEG partner along.
- **Second display.** ⌃⌘F shows the loupe full screen on another monitor while the grid stays on the first.
- **Keyboard profiles**, including a left-hand layout; every key can be changed.
- **All metadata** of a photo with ⌘I, searchable.
- **Cards.** Cull straight from a card, or import with copies checked before they get their final name, up to two backups, an import history ("only new photos", "safe to format"), presets and resume after an interruption.
- **Camera time sync** for shoots with several bodies.
- **Updates from the app.** When PhotoSift opens it checks this page for a newer version (Settings › Updates turns that off) and offers to update, stay on your version or ignore it. An update is installed only if its signature matches the key built into the app.
- **Lightroom Classic** reads ratings, labels, rejects, keywords and develop settings from the `.xmp` sidecar files PhotoSift writes next to RAW files (for DNG and JPEG, Lightroom reads metadata from inside the file instead). PhotoSift never writes into your image files; it renames files only when you batch rename, and copies or moves them only when you ingest a card, export picks or use Move to / Copy to, and adds new files only when you shoot tethered or export.
- **Works offline.** No account, no upload, no analytics; the only network request is the optional update check. Face analysis runs on your Mac with Apple's Vision framework, and its results stay in PhotoSift's cache on your Mac.

Tested on Canon CR3 (R6, R6 II) and DJI DNG and JPEG. Nikon, Sony, Fujifilm, Panasonic and Olympus RAW files are supported but have not yet been tested with real files.

## Install

<img src="images/install-window.png" width="560" alt="The PhotoSift install window: drag PhotoSift to Applications">

1. Download **PhotoSift-0.6.3.dmg** from [Releases](../../releases/latest), open it, and drag PhotoSift to **Applications**.
2. PhotoSift is not signed or notarised by Apple, so macOS blocks the first start. Allow it once:
   - Open PhotoSift and click **Done**. Then go to **System Settings → Privacy & Security**, scroll to **Security**, and click **Open Anyway**; or
   - in Terminal, run `xattr -dr com.apple.quarantine /Applications/PhotoSift.app`, then open PhotoSift.
3. Read and accept the experimental-software notice PhotoSift shows the first time.

**Install Guide.pdf** (attached to each release and inside the DMG) walks through these steps and the basics of culling.

## Legal notice

PhotoSift is experimental software, provided free of charge **"as is"**, without warranty of any kind, express or
implied. To the fullest extent permitted by applicable law, its authors accept **no liability for any damage or loss**
arising from its use, including loss, corruption or renaming of photos or other data, damage to storage devices,
damage to the operating system or other software, including other image software, and the result of develop settings
as applied by Lightroom. Face, focus and Smart Select hints are suggestions, never decisions. You use it at your own
risk and are responsible for keeping verified backups and for having the right to process photos of people under the
laws that apply to you. The full notice and licence come with the app (Help → Legal Notice) and as
**Legal Notice.pdf** in the DMG.

## About this repository

This repository contains the released builds only. The source code is kept private.
