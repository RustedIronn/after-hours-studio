# After Hours Studio

Sairaghavendra Sripathi’s developer profile sits on a desk overlooking a city. Switch between Morning and Midnight to change the room lighting, or explore Cadence and Astraeus on the monitor.

## Open and use

Open `index.html` directly in a modern browser. No server, installation or network connection is needed for the studio. External links need a connection and **Get in touch** uses the device’s email handler.

- The upper-right button shows the current lighting. The initial choice follows the operating system until you choose a theme. Reloads remember your choice when storage permits.
- Use **Copy email** or select the address manually if copying is blocked.
- Use the monitor arrows, keyboard left/right arrows or a horizontal swipe on the image. Select the screenshot or **Expand** for details. The magnifier alternates between fit and enlarged views. Scroll or pan the enlarged image.
- Close with the X, Escape or a click outside the desktop viewer. The selected project stays on the monitor.

## Inside the file

Inline SVG draws the room and desk. Responsive HTML keeps text and controls independent of the illustration. CSS custom properties coordinate lighting and respect reduced motion. Vanilla JavaScript shares one project selection between the monitor and a native modal dialog.

The embedded WebP captures show Cadence’s maintenance schedule with synthetic data and Astraeus’s Milky Way view. Project links and technologies were checked against portfolio entries and local project manifests. Cadence requires sign-in. Instrument Serif and Manrope are embedded as Latin WOFF2 fonts with their SIL Open Font License notices in the HTML.

## Local verification

Chrome 159.0.8154.109 on Windows, automated with Playwright on 19 December 2026. Both Morning and Midnight passed the offline file checks below. Viewports and touch were emulated.

| CSS viewport sizes | Result |
| --- | --- |
| 1920×1080, 1440×900, 1366×768 | Pass |
| 2560×1440, 3440×1440 | Pass |
| 768×1024, 1024×768 | Pass |
| 390×844, 360×800, 320×568, 844×390 | Pass |

The matrix checked horizontal fit, card and monitor separation, two-line name, fonts, image decoding, control sizes, project selection, dialog opening, enlargement, Escape and focus restoration. No console errors were observed. Desktop and phone screenshots were also reviewed visually in both themes.

Additional checks passed for system preference, saved choice, blocked storage, reduced motion, keyboard order and focus containment, scroll restoration, backdrop dismissal, touch swipes, vertical scrolling and emulated 2× page scale. Sampled foreground/background text colours exceeded 4.5:1. A local HTTP server served the file at `/after-hours-studio/` for a subpath smoke test, including clipboard readback. Simulated clipboard denial exercised the legacy copy path and forced failure exposed selectable text.

Physical devices, other browsers, screen reader speech and live GitHub Pages were not tested. Link destinations were inspected without sending email or signing in to external services.

## GitHub Pages

After publication approval, push the reviewed main branch to [the repository](https://github.com/RustedIronn/after-hours-studio). In Settings → Pages choose **Deploy from a branch**, select **main** and **/ (root)**, then save. After the deployment finishes, open the URL reported by GitHub and recheck both themes, embedded assets, mobile layout, viewer and contact controls.
