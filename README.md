# ISS Live

A phone-friendly web app showing the International Space Station over its current position.

## Publish with GitHub Pages
1. On github.com, create a **public** repository named `iss-tracker`.
2. Choose **Add file → Upload files**, add `index.html` and `README.md`, then commit.
3. Open **Settings → Pages**. Under **Build and deployment**, pick **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. After a minute or two the app is at `https://YOUR-USERNAME.github.io/iss-tracker/`.

## Add to your iPhone
Open that address in Safari, tap **Share**, then **Add to Home Screen**.

## Data
- Orbit elements: [CelesTrak](https://celestrak.org), cached for 6 hours
- Propagation: satellite.js
- Globe and imagery: CesiumJS with Natural Earth II
- Attitude: NASA ISS Live telemetry via Lightstreamer
- Model: NASA IGOAL, web-reduced copy from maximvs101/iss-live

Position is computed from orbit elements, not measured live, so it can drift after a reboost until new elements arrive.

## Roadmap
- [x] Live position on a globe
- [x] 3D model and attitude
- [ ] Solar array and radiator joints
- [x] Visiting vehicles
- [ ] Telemetry panels and ground track

## Visiting vehicles
Edit `vehicles.json`. Use "" for an empty port. Names must match exactly.

| Key | Port | Allowed |
|---|---|---|
| h-fwd, h-zen | Harmony forward, zenith | Crew Dragon, Cargo Dragon, Starliner |
| h-nad, u-nad | Harmony nadir, Unity nadir | Cygnus, HTV-X |
| z-aft, poisk, rassvet, prichal | Zvezda aft, Poisk, Rassvet, Prichal | Soyuz, Progress |

## Vehicle model credits
Soyuz, Progress, Crew Dragon, Cargo Dragon and Cygnus models are from [Space Radar](https://github.com/Sara-Managed-Projects/space-radar) (MIT or CC BY 4.0), re-saved without mesh compression. Starliner and HTV-X are simple shapes.

### Vehicle details
Each port in `vehicles.json` takes either a type name or an object with `type`, `name`, `mission`, `launched`, `docked`, `undock`, `crew` (list), `cargo`, `notes`, `wiki` (Wikipedia page title, used to find the patch) and `patch` (image address or file name, overrides `wiki`). Tap a vehicle in the app to see them.
