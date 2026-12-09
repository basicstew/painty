# Painty

Turn videos (and photos) into animated paintings, right in your phone's browser. Nothing is uploaded: all processing happens on your device's GPU.

## Use it

Open `index.html` in Safari (iPhone) or Chrome (Android). It is one self-contained file.

1. Tap **Open** and pick a video or photo from your library.
2. Pick a style: **Oil**, **Watercolor**, **Impressionist**, **Gouache** or **Ink & wash**.
3. Fine-tune brush size, detail, brush strokes, paint relief, outlines, color, canvas texture and wobble.
4. **Motion**: *On twos*/*On threes* hold each painted frame for a hand-animated feel (and run faster).
5. Tap **Export video**. It records in real time, so keep the screen on until it finishes, then **Save** or **Share** (on iPhone, Share → *Save Video* puts it in Photos). **Still** saves the current frame as a JPEG.

Settings are remembered between visits. To keep it on your home screen, host it (below), open it in Safari, then Share → *Add to Home Screen*.

## Hosting

Any static host works, as long as it serves HTTPS (needed for video recording on phones). For example, GitHub Pages: repo Settings → Pages → deploy from branch → root.

## How it works

A WebGL 2 pipeline runs per frame:

1. **Wobble**: the source frame is warped by a noise field that changes a few times per second ("boiling", like hand-drawn animation).
2. **Structure tensor**: Sobel gradients, Gaussian-smoothed, give the local edge direction at every pixel.
3. **Anisotropic Kuwahara filter**: 8 elliptical sectors aligned to that direction; the least-varied sectors win, giving flat, brush-like color regions that follow edges.
4. **Finish** (at output resolution): line-integral-convolved noise along the flow field for brush strokes, lit as a height map for impasto relief, edge darkening/ink lines, color grading, watercolor wash and pigment granulation, paper or canvas weave.

Export uses `canvas.captureStream()` plus the clip's audio, recorded with `MediaRecorder` (MP4 where supported, otherwise WebM).

## Limits

- Export runs at playback speed; on a slow phone, use **Fast** quality and **On twos/threes** for a smooth result.
- Needs WebGL 2 (iOS 15+, any recent Android Chrome).
