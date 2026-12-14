# Breadcrumbs

Draws the path you walk from a building entrance and guides you back out along it.
Single static file (`index.html`), no API keys, no build step.

## Deploy
1. Create a GitHub repo and add `index.html` (and this README).
2. On vercel.com choose "Add New > Project", import the repo, and deploy. Framework preset: "Other". No settings needed.
3. Open the Vercel URL on your phone (HTTPS is required for sensors) and tap Start at the entrance.
   On iPhone, allow "Motion & Orientation" when asked. On Android, Chrome works.
   Tip: "Add to Home Screen" makes it launch like an app.

## How it works
- **Steps:** peak/valley detection on the accelerometer. Step length adapts to how you walk (Weinberg model, 0.45 to 0.9 m) instead of a fixed 0.7 m.
- **Direction:** the gyroscope gives a smooth heading, and the compass slowly corrects it toward true north. This removes most of the jitter and magnetic noise indoors. It is tilt-safe, so it works with the phone flat or upright.
- **Floors:** you tap ▲ / ▼ when you change floors (web browsers can't read the barometer).
- **Return:** replays your own path in reverse with loops removed, so it never routes through walls. The arrow aims about 3 m ahead along the route, not at the next breadcrumb, so it stays steady.
- **Arrival:** the arrival zone grows with distance walked (2.5 to 6 m) to absorb drift. "I'm at the entrance" snaps you home manually.
- **Map:** drag to pan, pinch, scroll or double-tap to zoom. Use the expand button (or tap the sheet handle) for a full-screen map. The compass button switches between north-up and heading-up.
- Everything is stored only in your phone's localStorage.

## Limits
- Dead reckoning still drifts. Expect a few metres of error after a long walk, worse near big metal, lifts, or with the phone in a pocket.
- It can't see walls or building layouts; indoor maps aren't available through Google's or OpenStreetMap's public APIs for most buildings.
