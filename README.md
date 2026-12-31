# Hugo Lefer · nktrois

*English · [Français](README.fr.md)*

PhD student in materials science, focusing on metallurgy.

In my free time, I like to tinker and explore whatever catches my interest: 3D printing, electronics, coding, astronomy… I work on these projects mostly to learn and have fun. I share them here in the hope that they’ll be useful to others.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/boo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/boo-light.svg">
    <img alt="Animated ASCII Boo" src="./assets/boo-light.svg" width="380">
  </picture>
</p>

## Scientific tools & open hardware

Apps and 3D-printable parts for the lab and the workshop.

Most of the apps started the same way: I was doing something by hand, so I wrote a small tool to do it for me. They're here for anyone who needs to do the same thing.

- [frame-caliper](https://github.com/nktrois/frame-caliper) — measure distances on video frames and photos: click near the edges, each click snaps to the edge with sub-pixel precision, a ruler gives the scale, results go to CSV · [open the app](https://nktrois.github.io/frame-caliper/)
- [edx-rationaut](https://github.com/nktrois/edx-rationaut) — divide two EDX element maps, see which pixels have enough counts to be trusted, and measure the share of a phase with a threshold · [open the app](https://nktrois.github.io/edx-rationaut/)
- [cad-parts](https://github.com/nktrois/cad-parts) — 3D-printable mechanical parts, workshop accessories, laboratory tools and everyday objects (racks, stands, vessels, filtration parts, decorative trays), with STL/3MF files and editable CAD sources

## Homelab & Local AI

Tools that run at home, on my NAS and Raspberry Pis, where AI models stay under my control.

- [vitrous](https://github.com/nktrois/vitrous) — local web app and MCP tools for Flashforge printers: Claude, Gemini, GPT or a local model can slice, start and follow a real print, and the owner confirms before the machine moves. Here, a four-material figurine (PLA, ASA, PETG, TPU) whose parts a model running on my own PC matched to the loaded spools.

<p align="center"><img src="./assets/vitrous-ghost-loop-en-v3.webp" alt="The ghost figurine printing: printer camera next to the CAD model, then the finished part" width="480"> <img src="./assets/vitrous-ghost.webp" alt="Four-material ghost figurine printed with Vitrous" width="240"></p>

## Astro

Tools and accessories for astrophotography.

- [graviton](https://github.com/nktrois/graviton) — turns a manual telescope into a computer-controlled imaging station, 3D-printed: a motorized focuser with autofocus for a Maksutov 150, a direct drive on both axes of a Sky-Watcher EQ5, ESP32-C6 firmwares, and a desktop app that drives the focuser, the mount and a ZWO camera. Open plans and code, free for non-commercial use. The travel limits of the mount were computed by a simulation, then followed by the real mount without touching anything. Tested on the bench and in daylight. Parts: [hardware](https://github.com/nktrois/graviton-hardware) · [software](https://github.com/nktrois/graviton-software)

<p align="center"><a href="https://github.com/nktrois/graviton"><img src="./assets/graviton-mount-limits-en.webp" width="340" alt="The real EQ5 mount, its simulation, the path along the travel limits and the sky, at the same moment"></a></p>

<p align="center"><a href="https://github.com/nktrois/graviton"><img src="https://raw.githubusercontent.com/nktrois/graviton/main/images/rendu_focuser.png" height="180" alt="Focuser CAD render"></a> <a href="https://github.com/nktrois/graviton"><img src="https://raw.githubusercontent.com/nktrois/graviton/main/images/focuser_boitier.jpg" height="180" alt="Focuser control box, CAD"></a> <a href="https://github.com/nktrois/graviton"><img src="https://raw.githubusercontent.com/nktrois/graviton/main/images/rendu_eclate.jpg" height="180" alt="Exploded view of an EQ5 mount axis"></a></p>

<p align="center"><a href="https://github.com/nktrois/graviton"><img src="https://raw.githubusercontent.com/nktrois/graviton/main/images/graviton-software-demarrage.gif" width="480" alt="Graviton software start-up"></a></p>

- [muon-ciel-profond](https://github.com/nktrois/muon-ciel-profond) — deep-sky framing simulator: your sensor's field on a real sky map · [open the app](https://nktrois.github.io/muon-ciel-profond/)
- [muon-planetaire](https://github.com/nktrois/muon-planetaire) — planetary imaging simulator: target size on sensor, Barlow spacing and sampling · [open the app](https://nktrois.github.io/muon-planetaire/)

## Experimental & Creative

More personal projects: connected objects, games, arcade.

- [crystal-boot](https://github.com/nktrois/crystal-boot) — ASCII crystal boot animations, exported as GIF, video or ESP32 file · [open the app](https://nktrois.github.io/crystal-boot/)
- [gluon](https://github.com/nktrois/gluon) — ESP32 desk companion and alarm clock with animated eyes and a 3D-printed case
- [dionee-botanique](https://github.com/nktrois/cad-parts/tree/main/dionee-botanique) — sculptural 4-color Venus flytrap catch-all tray for wallet, keys and pens, generated in parametric Python and printed in PLA with Vitrous
