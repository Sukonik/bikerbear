<div align="center">

<img src="assets/branding/bikerbear-header.png" alt="BikerBear — Two wheels. One bear. Endless roads." width="100%">

<h1>BikerBear 🐻🚲</h1>

<p><strong>Every road has a story. Let BikerBear map it.</strong></p>

<a href="#the-bikerbear-experience"><img alt="Explore BikerBear" src="https://img.shields.io/badge/EXPLORE_BIKERBEAR-234B38?style=for-the-badge&logo=openstreetmap&logoColor=white"></a>
<a href="#first-adventures"><img alt="First Adventures" src="https://img.shields.io/badge/FIRST_ADVENTURES-C36B28?style=for-the-badge&logo=komoot&logoColor=white"></a>
<a href="#development-roadmap"><img alt="Development Roadmap" src="https://img.shields.io/badge/ROADMAP-76513A?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="https://github.com/Sukonik/bikerbear/issues"><img alt="Ideas and Feedback" src="https://img.shields.io/badge/IDEAS_%26_FEEDBACK-425F72?style=for-the-badge&logo=github&logoColor=white"></a>

<a href="#development-roadmap"><img alt="Status: Pre-alpha" src="https://img.shields.io/badge/STATUS-PRE--ALPHA-234B38?style=flat-square&labelColor=76513A"></a>
<a href="LICENSE"><img alt="License: MPL 2.0" src="https://img.shields.io/badge/LICENSE-MPL_2.0-234B38?style=flat-square&labelColor=76513A"></a>
<a href="https://github.com/Sukonik/bikerbear"><img alt="Public open-source repository" src="https://img.shields.io/badge/OPEN_SOURCE-PUBLIC-C36B28?style=flat-square&labelColor=76513A"></a>

<h3>Two wheels. One bear. Endless roads.</h3>

</div>

---

BikerBear is an open-source, cycling-first mapping, route simulation and visual storytelling project. Follow an adventurous brown bear on his hybrid bicycle as he explores coastal roads, city greenways, mountain passes, bike trails and extraordinary destinations around the world.

Our goal is to make cycling geography as fun to watch as it is useful to explore: turn a simple idea into an interactive route, calculate the adventure, and bring it to life as an animated journey.

**Built for cyclists, explorers, map enthusiasts and creators.**

> Project status: Foundation / pre-alpha. The functionality below is the planned roadmap, not a list of features already implemented.

## The BikerBear experience

| Module | Vision |
| --- | --- |
| **Routes** | Discover, plan and compare cycling-friendly journeys. |
| **Explorer** | Find trails, beaches, parks, landmarks and points of interest. |
| **Simulator** | Follow BikerBear along real mapped routes with simulated progress and ride statistics. |
| **Studio** | Create animated maps and export short-form cycling adventures. |
| **Ride Replay** | Import GPX tracks and visualize real recorded rides separately from simulations. |

## What makes BikerBear different?

- Cycling-first routing: favor bike paths and bike-permitted roads; account for surface, gradient and access where data allows.
- Ride statistics: distance, elevation gain/loss, estimated moving time, average speed, stop counts and difficulty.
- Route challenges: visit every mapped destination of a chosen type, with configurable areas and practical stop limits.
- Weather-aware planning: explore wind direction, rain and temperature, with potential integration with [ClearSky](https://sukonik.github.io/weather-app/).
- Animated mascot: a friendly brown bear riding an original upright comfort-hybrid bicycle.
- Video-ready storytelling: follow-camera, route traces, progress overlays and vertical or landscape exports.
- Transparent data: label estimates, simulated journeys, GPS recordings, routing gaps and incomplete geographic datasets.

## First adventures

- Every boardwalk on Long Island, New York
- Cycling the Hudson River Greenway
- The beaches of Grenada, where access permits
- Coastal cycling routes around Mallorca
- Lighthouse-to-lighthouse rides
- Exploring every mapped bike trail within a selected region

## Proposed technical foundation

| Component | Candidate |
| --- | --- |
| Map rendering | [MapLibre GL JS](https://maplibre.org/) |
| Geographic data | [OpenStreetMap](https://www.openstreetmap.org/) / [Overpass](https://overpass-turbo.eu/) |
| Cycling routing | [GraphHopper](https://github.com/graphhopper/graphhopper) or [Valhalla](https://github.com/valhalla/valhalla), configured for bicycles |
| Geographic calculations | [Turf.js](https://turfjs.org/) |
| Multi-stop optimization | [OR-Tools](https://github.com/google/or-tools) or a lightweight heuristic |
| Video rendering | Browser capture and optional [FFmpeg](https://ffmpeg.org/) pipeline |
| Hosting | GitHub Pages for the web client; optional local/backend processing for larger jobs |

Public map and routing services have usage limits; production deployments will need suitable providers or self-hosted infrastructure. Map data and third-party assets retain their own licenses and attribution requirements.

## Development roadmap

- [x] Establish public repository and MPL-2.0 license
- [x] Define project vision and brand direction
- [ ] v0.1 — Interactive map, map pins, cycling route preview
- [ ] v0.2 — Multi-stop challenges, route statistics and configurable bicycle profiles
- [ ] v0.3 — BikerBear animated journey playback and camera tracking
- [ ] v0.4 — Studio recording and video export
- [ ] v0.5 — GPX ride imports, elevation profiles and weather overlays
- [ ] v1.0 — Polished public cycling explorer and creator toolkit

## Inspiration

Inspired by the entertaining geographic route challenges of [Duck Duck Route](https://www.instagram.com/duckduckroute/). BikerBear is an independent cycling-focused project with its own mascot, artwork, branding and implementation, and is not affiliated with Duck Duck Route or any bicycle manufacturer.

## License

BikerBear source code is available under the [Mozilla Public License 2.0](LICENSE). Contributions and feedback are welcome. OpenStreetMap data and other third-party materials remain subject to their respective terms.

**See you on the next route. 🐻**
