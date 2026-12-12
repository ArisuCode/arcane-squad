# Arcane Squad: Gate Rush

**Jeu d'action mobile vertical (Bridge-Shooter / Roguelite Fantasy) développé avec Phaser 3 & Capacitor Android.**  
*Vertical mobile fantasy bridge-shooter & roguelite built with Phaser 3 & Capacitor Android.*

[![Download APK](https://img.shields.io/badge/Android-T%C3%A9l%C3%A9charger%20APK%20(v1.0)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/ArisuCode/arcane-squad/releases/latest)
![Phaser 3](https://img.shields.io/badge/Phaser-3-4B0082?style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-Android-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)

**[🇫🇷 Version Française](#-version-française)** • **[🇬🇧 English Version](#-english-version)**

---

## 🇫🇷 Version Française

### Présentation
**Arcane Squad: Gate Rush** est un jeu mobile d'action tactique dans lequel vous commandez une escouade de héros à travers des portails magiques pour multiplier vos troupes, déclencher des fusions d'unités et affronter des boss multi-phases.

### Fonctionnalités principales
* **Campagne sur 3 Mondes & Boss multi-phases :** progression équilibrée avec paliers de PV, phases d'immunité et montée en difficulté progressive.
* **Système de fusion & synergies :** conversion de portails en temps réel, fusion automatique des unités et combinaisons tactiques.
* **Commandants & Reliques :** plusieurs Commandants améliorables jusqu'au niveau 10 avec passifs uniques, Reliques lootables sur les boss (commun à légendaire) et coffres à système de pitié.
* **Endgame — Faille Éternelle & Pacte de Chaleur :** mode infini évolutif avec modificateurs de risque/récompense et défi du jour.
* **Atelier & Économie d'or :** 6 améliorations permanentes (dégâts, cadence, effectif, armure, critique, charge arcanique) et boosts d'avant-run.
* **Expérience mobile native :** HUD adaptatif respectant la safe-area Android, textes haute résolution, retours haptiques et bestiaire intégré.

### Téléchargement (Android)
1. Rendez-vous dans la section **[Releases](https://github.com/ArisuCode/arcane-squad/releases/latest)**.
2. Téléchargez **`ArcaneSquad.apk`** sur votre téléphone Android.
3. Autorisez l'installation d'applications de sources inconnues si demandé et lancez l'installation.

### Stack technique & Architecture
* **Moteur de jeu :** Phaser 3 (WebGL, rendu texte haute densité mobile, gestion des scènes `Boot`, `Menu`, `Game`, `Codex`)
* **Bundler & Langage :** Vite, JavaScript (ES6+ modulaire : `WaveDirector`, `BossController`, `RelicSystem`, `HeatSystem`, `EndlessManager`, `SaveManager`)
* **Packaging Mobile :** Capacitor Android + plugin Haptics, compilation Gradle

> **Code source :** Le code source complet est conservé en dépôt privé. Il est disponible sur demande (ou en démonstration directe) dans le cadre d'un entretien technique.

---

## 🇬🇧 English Version

### Overview
**Arcane Squad: Gate Rush** is a vertical mobile action roguelite & bridge-shooter where you lead a squad of fantasy units through magical gates, trigger unit fusions, customize builds with relics and commanders, and battle multi-phase bosses.

### Key Features
* **3-World Campaign & Multi-Phase Bosses:** structured difficulty curve with boss HP thresholds, immunity phases, and escalating wave pressure.
* **Gate Mechanics & Unit Fusion:** real-time gate conversion, automatic squad merging, and combat synergies.
* **Commanders & Relics:** unlockable commanders upgradeable up to level 10 with distinct passives, boss-dropped relics (Common to Legendary), and pity-protected relic chests.
* **Endgame — Endless Rift & Heat Pact:** infinite scaling mode with risk/reward modifiers and daily challenge runs.
* **Workshop & Gold Economy:** 6 permanent upgrades (damage, fire rate, starting squad, shield armor, crit chance, arcane charge) plus optional pre-run boosts.
* **Native Mobile Polish:** Android safe-area support, high-DPI text rendering, haptic feedback, and an in-game bestiary.

### Download (Android)
1. Open the **[Releases](https://github.com/ArisuCode/arcane-squad/releases/latest)** page.
2. Download **`ArcaneSquad.apk`** on your Android device.
3. Allow installation from unknown sources when prompted and install the APK.

### Tech Stack & Architecture
* **Game Engine:** Phaser 3 (WebGL, high-DPI mobile text rendering, multi-scene architecture)
* **Build & Core Logic:** Vite, modular ES6+ JavaScript (`WaveDirector`, `BossController`, `RelicSystem`, `HeatSystem`, `EndlessManager`, `SaveManager`)
* **Mobile Packaging:** Capacitor Android + Haptics plugin, Gradle build pipeline

> **Source Code:** The full source repository is kept private. Access or a live walkthrough can be provided upon request during technical interviews.

---

Créé par **Arisu** ([ArisuCode](https://github.com/ArisuCode))
