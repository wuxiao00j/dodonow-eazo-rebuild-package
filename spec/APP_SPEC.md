# DoDoNow App Specification

## Concept

DoDoNow is a shared task and invisible-labor tracker. It shows who is doing what, how much time tasks take, and each person's current energy state as a battery.

The app feels like a playful iOS-style mobile app inside an orange phone shell. The core screen is a category board with members, avatars, battery status, colored task cards, total time, Done List, and bottom nav.

## Main Screens

### First Run Intro

Show three full-screen image slides:

1. `onboarding-intro-1.jpg`
2. `onboarding-intro-2.jpg`
3. `onboarding-intro-3.jpg`

Each slide:

- White/off-white background.
- Image should be fully visible on mobile; use contain-style behavior, not cropped cover.
- Footer fixed at bottom of intro with black pill counter and orange `下一步` button.
- Clicking the image also advances.

### Login Overlay

Reference: `04_login_overlay.png`.

Fields:

- Login/register segmented buttons.
- Email default may be `olivia@example.com`.
- Password default may be `dodonow123`.
- Primary button text: `进入 DoDoNow`.
- Secondary button: `继续使用前端模式`.
- Seed note can show `种子账号： olivia@example.com / dodonow123`.

If backend is unavailable, app should enter frontend mode instead of showing `Request failed`.

### Main Board

Reference: `05_chores_home.png`.

Top header:

- Logo image left: `winlist-logo-light.png`.
- Date button center: `2025年11月17日` with small orange triangle.
- Right actions: layout toggle icon and moon/sun theme icon.

Tabs:

- `工作`, `家务`, `健身`.
- Active tab is larger/taller.

Members:

- Each member has status title, avatar, green online dot, battery line, name.
- Battery line contains battery bar, percent, and small `?` help dot.

Task card:

- Rounded card with strong shadow.
- Task rows show checkbox, title, optional icons, and duration.
- Owner card actions: plus, trash, rotate.
- Non-owner card actions: plus, `帮他`, trash.
- Total time row underneath each card.

Bottom:

- `Done List!` centered.
- Bottom nav: `我的`, `设置`, `分享`.

### Categories

Chores:

- Members: Olivia, Eric.
- Olivia green card, Eric orange card.

Work:

- Members: Olivia, Barry, Dexter, Lorelai.
- Supports vertical tiled layout and horizontal paged layout.

Fitness:

- Members: Olivia, Eric.

## Responsive Rules

- Phone shell width: max 430px, 100vw on small screens.
- Desktop centers phone shell.
- Do not lock mobile phone height to 936px. Use dynamic viewport height and natural content flow.
- On short mobile webviews, if the whole app cannot fit, scroll vertically; avoid giant empty orange bottom.
- `Done List!` and bottom nav must be below task totals, not overlaying them.

