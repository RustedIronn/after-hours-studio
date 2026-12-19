# After Hours Studio

**[Open the live studio ↗](https://rustedironn.github.io/after-hours-studio/)** · [View the source](index.html) · [Portfolio](https://sairaghavendra.vercel.app/)

My developer profile sits on a desk overlooking the city. Switch from **Morning** to **Midnight** to watch the skyline light up, then use the monitor to explore two projects.

- **Cadence** shows how elevator service teams track visits, overdue work and reports awaiting review. The preview uses demo data. The application requires sign-in.
- **Astraeus** is an interactive 3D star atlas. The preview shows where the Sun sits among the spiral arms of the Milky Way.

## Explore the desk

| Action | Controls |
| --- | --- |
| Change the lighting | Use the upper-right switch. The studio follows your system theme until you choose one and remembers your choice when storage is available. |
| Browse projects | Use the monitor arrows, press <kbd>←</kbd> or <kbd>→</kbd>, or swipe across the screenshot. |
| Inspect a screenshot | Select the image or **Expand**. Use the magnifier to zoom, then pan or scroll. |
| Return to the desk | Press <kbd>Esc</kbd>, use the close button or click outside the desktop viewer. The monitor keeps your selection. |
| Contact me | **Get in touch** opens your email app. **Copy email** offers a selectable address if the browser blocks copying. |

## Run offline

Download [index.html](https://raw.githubusercontent.com/RustedIronn/after-hours-studio/main/index.html) and open the saved file in a browser. The studio runs offline without a build step, package installation or local server. External links require a connection.

## How it works

The room is drawn in inline SVG. The profile and monitor use semantic HTML so the two can stack on narrow screens while the text and controls stay full size. CSS custom properties coordinate the light across the room and respect reduced-motion preferences.

Vanilla JavaScript keeps the monitor and the native dialog on the same project. Closing the viewer restores keyboard focus and the page’s scroll position. Both WebP screenshots and the Instrument Serif and Manrope fonts are embedded in the HTML, along with the fonts’ SIL Open Font License notices.

GitHub Pages serves the root of `main`. The published page uses the same HTML file as the offline version.

## Verification

Both themes passed at all 11 viewport sizes locally and on GitHub Pages. Testing used Chrome on Windows with emulated viewports and touch input on 19 December 2026.

<details>
<summary>Viewport sizes, interaction checks and limitations</summary>

| Layout | Viewports in CSS pixels |
| --- | --- |
| Desktop and laptop | 1920×1080, 1440×900, 1366×768 |
| Large and ultrawide | 2560×1440, 3440×1440 |
| Tablet | 768×1024, 1024×768 |
| Phone | 390×844, 360×800, 320×568, 844×390 |

Playwright checks covered layout fit, card and monitor separation, font and image loading, control sizes, project navigation, enlargement and keyboard focus restoration. Desktop and mobile screenshots were also reviewed in both themes.

Additional checks covered blocked storage, theme persistence, reduced motion, keyboard focus containment, backdrop dismissal, scroll restoration, touch swipes, vertical scrolling, 2× page scale and clipboard fallbacks. Sampled text contrast exceeded 4.5:1. No console errors were observed.

Physical devices, other browsers and screen reader speech remain untested.

</details>
