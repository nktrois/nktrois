# Hugo Lefer · nktrois

*[English](README.md) · Français*

Doctorant en science des matériaux, je travaille principalement en métallurgie.

À côté, j’aime bricoler et explorer ce qui m’intrigue : impression 3D, électronique, code, astronomie… Je fais ces projets surtout pour apprendre et m’amuser. Je les partage ici en espérant qu’ils puissent être utiles à d’autres.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/boo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/boo-light.svg">
    <img alt="Boo ASCII animé" src="./assets/boo-light.svg" width="380">
  </picture>
</p>

## Outils scientifiques et open hardware

Des applis et des pièces imprimables en 3D, pour le labo et l’atelier.

La plupart des applis sont nées de la même façon : je faisais quelque chose à la main, alors j’ai écrit un petit outil pour le faire à ma place. Je les mets à disposition de ceux qui ont le même besoin.

- [frame-caliper](https://github.com/nktrois/frame-caliper) — mesure de distances sur les images d'une vidéo ou sur des photos : on clique près des bords, chaque clic se recale sur le bord au sous-pixel, une règle donne l'échelle, les résultats partent en CSV · [ouvrir l'appli](https://nktrois.github.io/frame-caliper/)
- [edx-rationaut](https://github.com/nktrois/edx-rationaut) — divise deux cartes d’éléments EDX, montre quels pixels ont assez de coups pour être crus, et mesure la part d’une phase avec un seuil · [ouvrir l’appli](https://nktrois.github.io/edx-rationaut/)
- [cad-parts](https://github.com/nktrois/cad-parts) — pièces mécaniques, accessoires d’atelier, outils de laboratoire et objets du quotidien imprimables en 3D (portoirs, supports, récipients, filtration, vide-poches), avec les fichiers STL/3MF et les sources CAO modifiables

## Homelab & Local AI

Des outils qui tournent à la maison, sur mon NAS et mes Raspberry Pi, avec des modèles d'IA qui restent sous contrôle.

- [vitrous](https://github.com/nktrois/vitrous) — application web locale et outils MCP pour imprimantes Flashforge : Claude, Gemini, GPT ou un modèle local tranchent, lancent et suivent une vraie impression, et le propriétaire confirme avant que la machine ne bouge. Ici, une figurine en quatre matières (PLA, ASA, PETG, TPU) dont un modèle qui tourne sur mon propre PC a associé les parties aux bobines chargées.

<p align="center"><img src="./assets/vitrous-ghost-loop-fr-v3.webp" alt="La figurine fantôme en cours d’impression : caméra de l’imprimante à côté du modèle CAO, puis la pièce finie" width="480"> <img src="./assets/vitrous-ghost.webp" alt="Figurine fantôme en quatre matières imprimée avec Vitrous" width="240"></p>

## Astro

Outils et accessoires pour l'astrophotographie.

- [graviton](https://github.com/nktrois/graviton) — transforme un télescope manuel en station d'imagerie pilotée par ordinateur, imprimée en 3D : un focuser motorisé avec autofocus pour Maksutov 150, un entraînement direct sur les deux axes d'une Sky-Watcher EQ5, des firmwares ESP32-C6 et une application de bureau qui pilote le focuser, la monture et une caméra ZWO. Plans et code ouverts, gratuits pour un usage non commercial. Les butées de la monture ont été calculées par une simulation, puis longées par la vraie monture sans rien toucher. Testé au banc et de jour. Les parties : [matériel](https://github.com/nktrois/graviton-hardware) · [logiciel](https://github.com/nktrois/graviton-software)

<p align="center"><a href="https://github.com/nktrois/graviton"><img src="./assets/graviton-mount-limits-fr.webp" width="340" alt="La vraie monture EQ5, sa simulation, le chemin le long des butées et le ciel, au même moment"></a></p>

<p align="center"><a href="https://github.com/nktrois/graviton"><img src="https://raw.githubusercontent.com/nktrois/graviton/main/images/rendu_focuser.png" height="180" alt="Rendu CAO du focuser"></a> <a href="https://github.com/nktrois/graviton"><img src="https://raw.githubusercontent.com/nktrois/graviton/main/images/focuser_boitier.jpg" height="180" alt="Boîtier de commande du focuser, CAO"></a> <a href="https://github.com/nktrois/graviton"><img src="https://raw.githubusercontent.com/nktrois/graviton/main/images/rendu_eclate.jpg" height="180" alt="Vue éclatée d'un axe de la monture EQ5"></a></p>

<p align="center"><a href="https://github.com/nktrois/graviton"><img src="https://raw.githubusercontent.com/nktrois/graviton/main/images/graviton-software-demarrage.gif" width="480" alt="Démarrage du logiciel Graviton"></a></p>

- [muon-ciel-profond](https://github.com/nktrois/muon-ciel-profond) — simulateur de cadrage ciel profond : le champ de ton capteur sur une vraie carte du ciel · [ouvrir l'appli](https://nktrois.github.io/muon-ciel-profond/)
- [muon-planetaire](https://github.com/nktrois/muon-planetaire) — simulateur d’imagerie planétaire : taille sur capteur, tirage de Barlow et échantillonnage · [ouvrir l'appli](https://nktrois.github.io/muon-planetaire/)

## Experimental & Creative

Projets plus personnels : objets connectés, jeux, arcade.

- [crystal-boot](https://github.com/nktrois/crystal-boot) — animations de démarrage en cristal ASCII, en GIF, vidéo ou fichier ESP32 · [ouvrir l'appli](https://nktrois.github.io/crystal-boot/)
- [gluon](https://github.com/nktrois/gluon) — réveil-compagnon ESP32 avec yeux animés et boîtier imprimé en 3D
- [dionee-botanique](https://github.com/nktrois/cad-parts/tree/main/dionee-botanique) — vide-poche sculptural Dionée attrape-mouche 4 couleurs (portefeuille, clés, stylos), généré en Python paramétrique et imprimé en PLA avec Vitrous
