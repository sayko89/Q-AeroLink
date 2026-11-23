<p align="center">
  <img src="assets/banner.svg" alt="Q-AeroLink: quantum-assisted communication resource management for UAV swarms" width="100%">
</p>

<p align="center">
  <b>Website and live simulation prototype for Q-AeroLink.</b><br>
  <i>A decision layer that shares channels, power and bandwidth across a UAV swarm in real time.</i>
</p>

<p align="center">
  <a href="https://sayko89.github.io/Q-AeroLink/"><img alt="Live site" src="https://img.shields.io/badge/live-open%20site-FFB547?style=flat-square&labelColor=0A0F16"></a>
  <img alt="Stage: MVP" src="https://img.shields.io/badge/stage-MVP-7FA7C9?style=flat-square&labelColor=0A0F16">
  <img alt="Program: TÜBİTAK HANGAR BİGG" src="https://img.shields.io/badge/program-T%C3%9CB%C4%B0TAK%20HANGAR%20B%C4%B0GG-7FA7C9?style=flat-square&labelColor=0A0F16">
  <img alt="No build step" src="https://img.shields.io/badge/build-none%20%C2%B7%20single%20HTML-8FA0B5?style=flat-square&labelColor=0A0F16">
</p>

<p align="center">
  <a href="https://sayko89.github.io/Q-AeroLink/"><b>Open the site</b></a> &nbsp;·&nbsp;
  <a href="https://sayko89.github.io/Q-AeroLink/#simulasyon">Run the simulation</a> &nbsp;·&nbsp;
  <a href="#run-it-locally">Run it locally</a>
</p>

<br>

## Screenshots

<p align="center">
  <img src="assets/genel.jpg" alt="Overview tab: headline, system status panel and shortcut cards to each section." width="49%">
  <img src="assets/simulasyon.jpg" alt="Simulation tab: UAVs on a map with a red jamming zone and links to the ground station; mode, scenario and live metrics on the right." width="49%">
</p>
<p align="center">
  <img src="assets/kimin-icin.jpg" alt="Who it's for tab: three customer segments with their daily job, pain point and gain." width="49%">
  <img src="assets/senaryolar.jpg" alt="Scenarios tab: a border reconnaissance scenario shown as situation, problem, Q-AeroLink and outcome." width="49%">
</p>

<br>

## What's inside

- **Tabbed single-page site** in Turkish and English (EN/TR switch in the header). Each tab has its own link, e.g. `#simulasyon`.
- **Live simulation** comparing a static channel plan with Q-AeroLink's dynamic allocation across three scenarios: defence, disaster response and power-line inspection. Drag the jamming zone, change the swarm size and switch modes.
- **GitHub Pages deployment** on every push to `main`.

> The simulation is illustrative. Its numbers come from a simplified channel model, not field measurements, and the demo uses a classical heuristic in place of the quantum solver.

<br>

## Project structure

| File | Purpose |
|---|---|
| [`index.html`](index.html) | The whole site: HTML, CSS and JavaScript in one file |
| [`assets/`](assets) | Banner and screenshots for this README |
| [`.github/workflows/pages.yml`](.github/workflows/pages.yml) | Publishes the site to GitHub Pages |

No framework and no build step. The simulation is drawn on a `<canvas>`.

<br>

## Run it locally

```bash
git clone https://github.com/sayko89/Q-AeroLink.git
cd Q-AeroLink
python3 -m http.server 8000      # then open http://localhost:8000
```

Or open `index.html` directly in a browser. To update the live site, edit `index.html` and push to `main`; it redeploys in about a minute.

<br>

## Team

**Emir Metin** (Aerospace Engineering) · **Safiye Özkan** (Software Engineering) · **Uğur Furkan Yeşil** (Electrical-Electronics Engineering)

<p align="center"><sub>Q-AeroLink · Periapsis · 2026</sub></p>
