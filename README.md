# DOOm

3D Wi-Fi planning for a four-floor engineering college block, in a single HTML file.

![DOOm screenshot](docs/screenshot.png)

## Features
- L-shaped building with a seminar hall, classrooms, teachers’ room, washrooms and connected stairs
- Wi-Fi access point planning, channel assignment, wave rings and per-floor heatmaps
- Signal, user, bandwidth and co-channel interference estimates
- Fiber, Ethernet (Cat6A) and wireless links with cable length and cost (₹)
- Add, fail and remove devices; save and load a project as JSON

## Run
Open `index.html` in a modern browser. An internet connection is needed, because Three.js and Tailwind CSS load from CDNs.

## Signal model
Estimates use 5 GHz log-distance path loss with 6 dB per wall and 18 dB per floor. They are not a replacement for a site survey.

## Built with
HTML, JavaScript, Three.js r128, Tailwind CSS

## Project layout
- `index.html`: the whole app
- `docs/building-spec.md`: description of the demo building
