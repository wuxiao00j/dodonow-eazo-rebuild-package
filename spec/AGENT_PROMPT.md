# Prompt For Eazo Agent

Build a complete mobile-first web app called **DoDoNow**. Recreate the supplied screenshots as closely as possible. Use the files in this package as the only source of truth.

Use these references:

- Read `APP_SPEC.md`, `VISUAL_STYLE.md`, `INTERACTIONS.md`, `APP_DATA.json`, and `ACCEPTANCE_CHECKLIST.md`.
- Use every image in `assets/` with matching filenames.
- Use screenshots in `screenshots/` as visual references for layout, spacing, colors, typography, and modal states.

Hard requirements:

1. The app opens with three intro images in this exact order: `onboarding-intro-1.jpg`, `onboarding-intro-2.jpg`, `onboarding-intro-3.jpg`.
2. The intro image itself is clickable and advances to the next slide. The footer also has a `下一步` button and a `1/3`, `2/3`, `3/3` counter.
3. After the third intro slide, automatically enter the guided demo. Do not show a separate Demo launcher button.
4. First guided step is login / enter DoDoNow. Then guide through this order: complete task, long press task, status avatar, status help, time mode, poke, take task, work tab, horizontal work swipe, layout toggle, vertical work scroll, card back image/signature toggle.
5. The guided demo must dim the page, spotlight only the intended target, wait until the user performs the target action, wait about 1.5 seconds after the visible result, then advance automatically. Do not require clicking a tour Next button.
6. All visible names and branding must say DoDoNow, not WINlist.
7. Do not show `807652164@qq.com`.
8. Time units must use `m`, not `min`: examples `30m`, `1h30m`, `2 h 10 m`.
9. Mobile layout must not have giant blank orange space at the bottom. On short mobile webviews, the app content should flow naturally and may scroll. `Done List!` and the bottom nav must not overlap task totals.
10. Battery bars must align vertically with their percentage text and help icon.

Technology can be any web stack the Eazo environment supports, but the result must be fully usable in a browser. If there is no backend, implement a durable local frontend mode with local state.

Target viewport:

- Main design is a phone canvas around 430px wide.
- Must also work at iPhone 17 Pro style short webview height around 393 x 657 and 17 Pro Max around 430 x 746.
- Desktop should center the phone app.

Visual priority:

- Match screenshots first, especially spacing, typography weight, color, card shapes, orange shell, task card layout, and bottom navigation.
- Use the supplied assets, not substitutes.

