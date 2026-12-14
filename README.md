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
- Steps: counted from the accelerometer, 0.7 m each.
- Direction: the phone's compass.
- Floors: you tap "went UP / DOWN" (web browsers can't read the barometer).
- Return: replays your own path in reverse with loops removed, so it never routes through walls.
- Everything is stored only in your phone's localStorage.

## Limits
- Dead reckoning drifts. Expect a few metres of error after a long walk, worse near big metal, lifts, or with the phone in a pocket.
- It can't see walls or building layouts; indoor maps aren't available through Google's or OpenStreetMap's public APIs for most buildings.
