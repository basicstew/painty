# Painty

Turn videos (and photos) into animated paintings, right in your phone's browser. Nothing is uploaded: all processing happens on your device's GPU.

## Use it

Open `index.html` in Safari (iPhone) or Chrome (Android). It is one self-contained file.

1. (Once) pick a style: **Oil**, **Watercolor**, **Impressionist**, **Gouache** or **Ink & wash**, and tweak it if you like. It's remembered.
2. Tap **Open** and select one or more videos (or photos).
3. That's it: each one is painted and exported automatically, one after another, with its sound. Keep the screen on; each video takes about as long as it plays.
4. Tap **Save all** (on iPhone the share sheet's *Save Videos* puts them all in Photos in one go). **Paint again** re-runs the same files, e.g. after switching style.

*On twos*/*On threes* motion holds each painted frame for a hand-animated feel and is lighter on the phone. **Still** saves the current preview frame as a JPEG.

To keep it on your home screen, host it (below), open it in Safari, then Share → *Add to Home Screen*.

## Hosting on GitHub Pages

1. On GitHub: **Settings → Pages**.
2. Under *Build and deployment*, set **Source** to *Deploy from a branch*, pick the branch holding `index.html` and the **/ (root)** folder, then **Save**.
3. After a minute the site is live at `https://<your-username>.github.io/painty/`.

Pages on a private repository needs a paid GitHub plan; on the free plan the repository must be public. Any other static HTTPS host works too.

## How it works

A WebGL 2 pipeline runs per frame:

1. **Wobble**: the source frame is warped by a noise field that changes a few times per second ("boiling", like hand-drawn animation).
2. **Structure tensor**: Sobel gradients, Gaussian-smoothed, give the local edge direction at every pixel.
3. **Anisotropic Kuwahara filter**: 8 elliptical sectors aligned to that direction; the least-varied sectors win, giving flat, brush-like color regions that follow edges.
4. **Finish** (at output resolution): line-integral-convolved noise along the flow field for brush strokes, lit as a height map for impasto relief, edge darkening/ink lines, color grading, watercolor wash and pigment granulation, paper or canvas weave.

Export uses `canvas.captureStream()` recorded with `MediaRecorder` (MP4 where supported, otherwise WebM). The soundtrack is decoded straight from the file with Web Audio and played into the recording in sync with the video, so videos can stay muted and play without extra taps.

## Limits

- Export runs at playback speed; on a slow phone, use **Fast** quality and **On twos/threes** for a smooth result.
- Needs WebGL 2 (iOS 15+, any recent Android Chrome).
