# BU MFA Admissions — Interactive Poster

An experimental typographic poster for Boston University School of Visual Arts, built with HTML, CSS and JavaScript. Rotating hands cut through the grid, scatter text and trigger synthesized collision sounds.

## Preview

Serve this folder with a local static server:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 in Chrome. No build step or dependencies are required. The poster has a fixed logical size of **1080 × 1350** and scales to the browser window.

## Video export

Click **Export loop** to record one 15-second rotation at **1080 × 1350**, targeting **30 fps**, with collision audio. Recording starts immediately from the composed opening layout, without the preview’s opening hold and downloads automatically when finished. **Stop recording** saves the current recording early. MP4 is used when supported by the browser; otherwise the export uses WebM.

Keep the tab visible while recording. Audio is enabled by default and starts after the first browser interaction. Use the speaker icon to mute or unmute preview audio; exporting enables audio for the recording.

## Files

- `index.html` — poster, physics, synthesized audio and video exporter.
- `fonts/InterVariable.ttf` — locally hosted Inter variable font.
- `fonts/OFL.txt` — Inter font license (SIL Open Font License 1.1).

Inter is by [The Inter Project Authors](https://github.com/rsms/inter).
