# Aether Chronometer (v5)

A steampunk cockpit instrument panel that runs as a Progressive Web App (PWA).
It's a live "dashboard wallpaper": a brass chronometer, nixie-tube digital clock,
spring-driven gauges, turning gears, a radar scope, a heading tape and more.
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

1. Put **all five files** in the root of a repo (or a folder) and push.
2. Repo **Settings → Pages**: deploy from the branch, root folder.
3. Wait about a minute, then open `https://<user>.github.io/<repo>/` in Chrome on your phone.

PWAs need HTTPS, which GitHub Pages provides.

## Install and use

1. In Chrome: menu (⋮) → **Install app** (or **Add to Home screen**).
2. Open it from the home screen. The installed app runs fullscreen and locked to portrait.
3. **Tap once** to toggle fullscreen. This also keeps the screen awake and locks portrait.
   (In a normal browser tab, Chrome only allows rotation lock while fullscreen.)

## What's on the panel

- **Main dial:** hour/minute hands with amber lume, red sweeping seconds hand, date window,
  rotating bezel ring, orange battery arc, 1/100-second sub-dial, glass sheen
- **Nixie clock:** 24-hour HH:MM:SS with fading digit changes and tube flicker
- **Four gauges:** battery, hours, minutes+seconds, day of week. Spring-physics needles that
  overshoot and twitch, each with a second live needle
- **Radar scope** and **turbine**
- **Heading tape**, **two odometers** (seconds of day, drifting altitude), and a brass cog
- **Switches and lamps** that flip and blink at random
- **Background:** meshing gears, copper pipes that leak steam, drifting embers
- **Tilt parallax:** layers shift with the phone's motion sensor (mouse movement on desktop)

## Lighting and surfaces

One light source sits at the **top-left** of the panel.

- **Raised parts** (bezels, plates, nameplate, pipe flanges, rivets): lit top-left edge, dark bottom-right edge, soft cast shadow
- **Sunken parts** (dial wells and faces, tape window, odometers, nixie bay, date window, lamps): inner shadow along the top/left edges
- **Matte** surfaces (bronze plates, ivory/green/red dial faces): fine grain and broad soft light falloff
- **Shiny** surfaces (brass bezels, glass, copper pipes, nixie tubes): bright streaks that slide as you tilt the phone
- Needle, hand and gear shadows lengthen and shorten with tilt

Shadows and bevels are painted once at start-up (cheap). Only the highlights and shadow offsets animate.

## Always on

- The app requests a **screen wake lock** as soon as it opens and renews it automatically
  (after switching apps, after the screen turns back on, etc.), so no tap is needed.
- It **auto-dims** after 90 seconds without a touch (deeper between 22:00 and 06:00).
  The first tap on a dimmed screen only wakes it.
- The whole picture **drifts by about 3 px** over several minutes so an OLED screen never
  holds one pixel pattern (burn-in guard).
- Tune `DIM_AFTER`, `DIM_LEVEL`, `NIGHT_LEVEL`, `NIGHT_START`, `NIGHT_END` at the top of the script.
- A web page cannot override the phone itself. For a true always-on dock, also use
  **Settings → Developer options → Stay awake** (while charging) and keep the phone plugged in.
  Battery saver mode and some manufacturers' power managers can still release the wake lock.

## Live data used

- **Time and date:** from the device clock
- **Battery level and charging:** Battery Status API (Chrome/Android only). Where it isn't
  available the battery arc stays at 80%. While charging the arc shows a travelling spark
  and the lamp pulses amber.

## Updating

Upload the new files over the old ones. `sw.js` always checks the network first, so the
new version arrives on the next open (the page reloads itself once when a new service worker
takes over). If an old version seems stuck: open the page, reload twice, or clear the site's
data in Chrome's site settings.

To force a clean update, change `CACHE = 'cockpitwall-v4'` in `sw.js` to a new name.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Old design still showing | Reload twice; check `/sw.js` on your site shows the newest cache name |
| Rotates to landscape | Install the app, or tap once for fullscreen (locks portrait). Also check the phone's auto-rotate setting |
| Tilt parallax moves the wrong way | In `index.html`, flip the sign of `tx` or `ty` in the `devicemotion` handler |
| No tilt effect on iPhone | Tap the screen once; iOS asks for motion permission |
| Screen still turns off | Wake lock can be refused by battery saver. Plug in, turn battery saver off, enable Developer options → Stay awake |
| Phone runs warm / battery drain | The app animates at full frame rate. Lower the load by reducing the `parts` (embers) count or the gear chains in `buildGears()` |
| Battery arc stuck at 80% | Browser has no Battery API (non-Chrome); this is expected |

## Customising (all in `index.html`)

- **Colours:** brass tones are defined near the top (`BRASS`) and in `buildStatic()`
- **Layout:** `layout()` positions every gauge as a fraction of screen size
- **Gear chains:** `buildGears()`
- **Fonts:** `F` (serif labels) and `FN` (nixie digits) at the top of the script

## Notes

- Layout is designed for portrait phones. On wide screens the panel is centred.
- Works offline after the first load.
