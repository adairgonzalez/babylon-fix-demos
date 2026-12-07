# babylon-fix-demos

Three real Babylon.js bugs. Each folder has a `before.html` that has the bug and an `after.html` with the fix. No build step: each page loads Babylon from `cdn.babylonjs.com` and is 15-40 lines. They're ugly on purpose, so the counters are the only thing to look at.

Live: https://adairgonzalez.github.io/babylon-fix-demos/

Open any fixed page and poke at it. View source, change a number, break it again.

Record all six pages in Chrome, served from this folder:

```
python3 -m http.server 8000
```

Open `http://localhost:8000`. Close any survey or info bars before you start. Use that one Chrome window for every clip. Don't record from `file://` or from Firefox. All six pages share a 48px Scene Viewer header; keep it in the crop. Crop the browser chrome (tabs and the URL bar) out of every clip — page content only, header included. For dead-session, crop to header + status + Enter VR button + the docked Console tab.

| Folder | Broken | Fixed | Fix |
|---|---|---|---|
| `leak` | [leak/before](https://adairgonzalez.github.io/babylon-fix-demos/leak/before.html) | [leak/after](https://adairgonzalez.github.io/babylon-fix-demos/leak/after.html) | Share one material and texture across spawns, so the `textures: N` counter stays flat. |
| `drawcalls` | [drawcalls/before](https://adairgonzalez.github.io/babylon-fix-demos/drawcalls/before.html) | [drawcalls/after](https://adairgonzalez.github.io/babylon-fix-demos/drawcalls/after.html) | Draw 10,000 colored boxes as thin instances with a color buffer: about 10,000 draw calls down to 1. Override the grid size with `?n=200`. |
| `dead-session` | [dead-session/before](https://adairgonzalez.github.io/babylon-fix-demos/dead-session/before.html) | [dead-session/after](https://adairgonzalez.github.io/babylon-fix-demos/dead-session/after.html) | Request the XR session inside the click handler, not from a timer, and show a fallback when immersive-vr and immersive-ar are both unsupported. |

## Clips

Recorded on the live Pages URLs in Brave 1.100 (Chromium 158) on an AMD Radeon RX 6700 XT, page content only. Each GIF is 8 s at 480 px.

| | Before | After |
|---|---|---|
| **drawcalls** ([before](https://adairgonzalez.github.io/babylon-fix-demos/drawcalls/before.html) / [after](https://adairgonzalez.github.io/babylon-fix-demos/drawcalls/after.html)) | ![drawcalls before: 10,000 draw calls, 10,000 materials, 16 FPS](media/drawcalls-before.gif) | ![drawcalls after: 1 draw call, 1 material, 60 FPS](media/drawcalls-after.gif) |
| **leak** ([before](https://adairgonzalez.github.io/babylon-fix-demos/leak/before.html) / [after](https://adairgonzalez.github.io/babylon-fix-demos/leak/after.html)) | ![leak before: textures counter climbing toward 80](media/leak-before.gif) | ![leak after: textures counter flat at 1](media/leak-after.gif) |
| **dead-session** ([before](https://adairgonzalez.github.io/babylon-fix-demos/dead-session/before.html) / [after](https://adairgonzalez.github.io/babylon-fix-demos/dead-session/after.html)) | ![dead-session before: click, 6 s wait, red SecurityError in the status line and in the browser console](media/dead-session-before.gif) | ![dead-session after, recorded in the Immersive Web Emulator: click, immersive view, console without a SecurityError](media/dead-session-after-emulator.gif) |

Both dead-session clips use the same frame: the page on top and the browser's own DevTools console below it, captured live from the same Brave setup. The before console is filtered to Errors only and shows the browser's real red `SecurityError` line. The after clip is recorded in the Immersive Web Emulator (Meta), not on a physical headset, and says so on screen. It shows the click at about 1 s and the emulator's immersive view for the rest of the clip; the emulator's view covers the page header, status line and button while the session runs. The after console uses the DevTools filter `-glb -generic -importMesh`, which hides Babylon's controller-model messages (the demo page has no glTF loader, so Babylon logs a hand-mesh warning and error); the panel's "hidden" and issue counters stay visible, and no `SecurityError` appears.

## What to watch

- **leak**: the `textures: N` counter in the top-left corner, and the same number logged to the console every 250 ms. Spawning stops at 20 s (~80 spawns). Broken climbs by one per spawn. Fixed holds flat. Camera sits at radius 9 aimed at the origin, so the pile stays in frame.
- **drawcalls**: the Inspector opens on the Statistics tab (`debugLayer.show({ initialTab: 2 })`). Read **Draw calls** under **Count**. Collapse **Performance Viewer** and **FRAME STEPS DURATION** so that row is legible at 640 px. Default grid is N=100 (10,000 boxes); change it with `?n=`. Broken is one draw call per box. Fixed is 1. The FPS readout sits in the top-left corner.
- **dead-session**: click the 220×60 Enter VR button at the bottom of the viewport. The status line under the header flips to `Status: requesting session…`, then to the failure or the success. Dock DevTools on the Console tab (F12) before recording — the same `SecurityError` text is the payload in both the status line and the console. The viewport is a slowly rotating torus knot, not an empty field.

## dead-session: where each page fails and where it runs

Chrome treats a click as user activation for 5 seconds (`kActivationLifespan` in Chromium's `user_activation_state.h`). `navigator.xr.requestSession()` for an immersive session checks that activation before anything else, including whether a headset is connected. `before.html` waits 6 seconds after the click, so Chrome rejects it with:

```
SecurityError: Failed to execute 'requestSession' on 'XRSystem': The requested session requires user activation.
```

A 1-second timer would still be inside the window, and the request would go through to the device check. The 6-second delay is what makes the failure reliable.

The broken state only reproduces without the emulator — IWER is permissive about user activation. Recorded broken on hardware-absent desktop Chrome, fixed under the emulator.

- **before.html fails in desktop Chrome with no headset and with the Immersive Web Emulator turned off for the page.** Chrome runs the activation check before it looks for a headset, so you get the real SecurityError with no hardware. It fails the same way on a Quest Browser and on Chrome for Android.
- **before.html does not fail in the Immersive Web Emulator.** The emulator replaces `navigator.xr` with its own runtime (IWER), and IWER does not check user activation. In the emulator, the delayed request starts a session. Don't record the broken clip there.
- **after.html runs in the Immersive Web Emulator, on a Quest Browser, and on Chrome for Android with ARCore** (it falls back to immersive-ar). In desktop Chrome with no headset and no emulator, it shows the fallback message instead of a dead button.

**Emulator label:** the dead-session after clip is recorded in the Immersive Web Emulator and carries the on-screen chip "Emulator — no headset". The before clip is recorded in a desktop Brave profile with no extensions and carries the chip "No headset, emulator off".

## License

MIT, see [LICENSE](LICENSE).
