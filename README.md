# Cockpit Chrono (v7: skins)

An aircraft-cockpit instrument panel that runs as a Progressive Web App (PWA): worn gunmetal
panel, matte-black dials with white painted numerals, an orange battery glow on the outer
scale, yellow 7-segment digital clock, lime LCD, attitude indicator, radar and more.
No frameworks, no network calls, no paid APIs. Everything is drawn on one HTML canvas.

> A PWA can't be set as the Android *system* wallpaper (only native apps can).
> Launch it from your home screen as a fullscreen display instead.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app (HTML + CSS + JavaScript) |
| `manifest.webmanifest` | Name, icons, fullscreen/portrait settings for installing |
| `sw.js` | Service worker: offline support, always fetches the newest files first |
| `icon-192.png`, `icon-512.png` | App icons |

## Deploy (GitHub Pages)

1. Put **all five files** in the root of a repo (or folder) and push.
2. Repo **Settings → Pages**: deploy from the branch, root folder.
3. After about a minute open `https://<user>.github.io/<repo>/` in Chrome on your phone.

## Install and use

1. Chrome menu (⋮) → **Install app** (or **Add to Home screen**).
2. Open it from the home screen: fullscreen, locked to portrait.
3. **Tap once** to toggle fullscreen (this also locks portrait in a normal browser tab).
   If the screen is dimmed, the first tap only wakes it.

## Skins

Tap the **CHARGE gauge** (top-left small dial) to cycle skins. The choice is remembered.

- **Cockpit:** worn gunmetal aircraft panel, black dials with white painted numerals, yellow 7-segment digits, lime LCD, steel screws, orange LED bar.
- **Sandstone:** layered sandstone panel with cracks, pits, strata and masonry joints; granite and basalt bezels; engraved (not printed) numerals; bronze studs; turquoise glowing digits and LED bar; terracotta and turquoise dials; carved stone wheels turning behind; falling sand instead of dust; matte surfaces with softer glints.

Tapping anywhere else still toggles fullscreen. To add a skin, copy one of the entries in `SKINS` (top of the script), change the colours, and (for a new panel texture) write a `paint...Panel` function.

## What's on the panel

- **Main chronograph:** white baton hour/minute hands, orange sweep-second hand, minute scale
  with numerals, date window, slim rotating outer ring, and an orange glow along the outer
  scale that shows battery level (turns red when low, shows a travelling spark while charging)
- **Yellow digital clock:** HH:MM with blinking colon and seconds, 7-segment LED style
- **Sub-dial:** big yellow digital seconds with an orbiting marker
- **Four gauges:** charge, hours, minutes+seconds, day of week. Spring-physics needles that
  overshoot and twitch, each with a second live needle
- **Radar scope** and an **attitude indicator** whose horizon follows your phone's tilt
- **Lime LCD** showing battery percentage (with CHG while charging)
- **Right-rail LED bar** that follows battery level, **left-rail caution lamp**
- **Heading tape**, two **odometers** (seconds of day, drifting altitude), a steel cog
- **Switches and lamps** that flip and blink at random, gears turning faintly behind the panel

## Lighting and surfaces

One light source at the top-left. Raised parts (bezels, plates, screws) have a lit edge, a dark
edge and a cast shadow. Sunken parts (dial faces, windows, tubes, lamps) have inner shadows.
Matte surfaces get fine grain; shiny surfaces (chrome bezels, glass, steel rails) get bright
streaks that slide as you tilt the phone. Shadows and bevels are painted once at start-up;
only highlights and shadow offsets animate.

## Always on

- Requests a **screen wake lock** at start-up and renews it automatically.
- **Auto-dims** after 90 s without a touch (deeper 22:00-06:00); first tap just wakes it.
- The picture **drifts about 3 px** over several minutes (OLED burn-in guard).
- Tune `DIM_AFTER`, `DIM_LEVEL`, `NIGHT_LEVEL`, `NIGHT_START`, `NIGHT_END` at the top of the script.
- A web page can't override the phone. For a true always-on dock also enable
  **Developer options → Stay awake** (while charging). Battery saver can still release the lock.

## Live data used

- **Time/date:** device clock
- **Battery level and charging:** Battery Status API (Chrome/Android only). Elsewhere the
  battery shows as 80%.
- **Tilt:** device motion sensor (mouse movement on desktop)

## Updating

Upload the new files over the old ones. `sw.js` checks the network first, so the new version
arrives on the next open (the page reloads itself once when a new service worker takes over).
If an old version seems stuck: reload twice, or clear the site's data in Chrome's site settings.
To force a clean update change `CACHE = 'cockpitwall-v6'` in `sw.js`.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Old design still showing | Reload twice; check `/sw.js` on your site shows `cockpitwall-v6` |
| Rotates to landscape | Install the app, or tap once for fullscreen. Check auto-rotate |
| Tilt moves the wrong way | Flip the sign of `tx` or `ty` in the `devicemotion` handler |
| No tilt on iPhone | Tap once; iOS asks for motion permission |
| Screen still turns off | Battery saver can refuse the wake lock; enable Stay awake |
| Phone runs warm | Reduce the `parts` (dust) count or the gear chains in `buildGears()` |

## Customising (all in `index.html`)

- **Layout:** `layout()` positions everything as fractions of screen size
- **Colours:** `INK`, `STEEL`/`GUN` ring palettes, and the face colours in `buildStatic()`
- **Digital clock colour:** `#FFC61E` in `drawDigital()` and the sub-dial block
- **Fonts:** `FS` at the top of the script

The steampunk brass version is a separate build (v5) and can be added as a third skin.
