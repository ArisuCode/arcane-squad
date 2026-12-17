# Arcane Squad: Gate Rush

**Jeu d'action mobile vertical (Bridge-Shooter / Roguelite Dark Fantasy) développé avec Phaser 3 & Capacitor Android.**  
*Vertical mobile dark fantasy bridge-shooter & roguelite built with Phaser 3 & Capacitor Android.*

[![Download APK](https://img.shields.io/badge/Android-T%C3%A9l%C3%A9charger%20APK%20(v1.4.0)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/ArisuCode/arcane-squad/releases/latest)
![Phaser 3](https://img.shields.io/badge/Phaser-3-4B0082?style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-Android-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)

**[🇫🇷 Version Française](#-version-française)** • **[🇬🇧 English Version](#-english-version)**

---

## 🇫🇷 Version Française

### Présentation
**Arcane Squad: Gate Rush** est un jeu mobile d'action tactique dark fantasy dans lequel vous commandez une escouade de héros à travers des portails magiques pour multiplier vos troupes, purifier les malus en plein combat, déclencher des fusions d'unités et affronter des boss multi-phases.

### Fonctionnalités principales
* **Campagne sur 3 Mondes & Mécaniques de terrain :** progression structurée avec boss multi-phases, paliers de PV, **Zones de Chaleur** (Monde 2) et **Zones d'Éclipse** ralentissant l'escouade tout en accélérant les ennemis (Monde 3).
* **4 Commandants spécialisés (Niv. 1 → 10) :**
  * **Le Capitaine :** économie d'or globale et formation équilibrée.
  * **La Pyromancienne :** Mage de départ + brûlures et résistance aux zones de feu/lave.
  * **Le Chronomancien :** résistance aux Zones d'Éclipse et aura permanente de cadence de tir.
  * **L'Arpenteur des Failles :** purification accélérée des portails rouges, dégâts accrus aux boss et bonus d'or en Mode Faille.
* **Portails tactiques, Fusions & Reliques :** purification des portails rouges en temps réel, portails destructibles, fusion automatique d'unités, Reliques lootables sur les boss (Commun à Légendaire) et coffres à système de pitié.
* **Endgame — Faille Éternelle & Pacte de Chaleur :** cycles infinis à difficulté progressive, modificateurs risque/récompense et défi du jour.
* **Atelier, Quêtes & Grimoire :** 6 améliorations permanentes (dégâts, cadence, effectif, armure, critique, charge arcanique), boosts d'avant-run et bestiaire/Grimoire complet.
* **Expérience mobile native :** HUD dark fantasy texturé respectant la safe-area Android, rendu haute résolution et retours haptiques.

### Téléchargement (Android)
1. Rendez-vous dans la section **[Releases](https://github.com/ArisuCode/arcane-squad/releases/latest)**.
2. Téléchargez **`ArcaneSquad-v1.4.0.apk`** sur votre téléphone Android.
3. Autorisez l'installation d'applications de sources inconnues si demandé et lancez l'installation.

### Stack technique & Architecture
* **Moteur de jeu :** Phaser 3 (WebGL, rendu haute densité mobile, scènes `Boot`, `Menu`, `Game`, `Blessing`, `Codex`)
* **Bundler & Architecture modulaire :** Vite, JavaScript ES6+ (`SquadManager`, `PortalGate`, `WaveDirector`, `BossController`, `FinaleController`, `CommandersData`, `RelicSystem`, `HeatSystem`, `SaveManager`)
* **Packaging Mobile :** Capacitor Android + plugin Haptics, compilation Gradle

> **Code source :** Le code source complet est conservé en dépôt privé. Il est disponible sur demande (ou en démonstration directe) dans le cadre d'un entretien technique.

---

## 🇬🇧 English Version

### Overview
**Arcane Squad: Gate Rush** is a vertical mobile dark fantasy action roguelite & bridge-shooter where you lead a squad of heroes through magical gates, purify cursed red gates mid-fight, trigger unit fusions, customize builds with commanders and relics, and battle multi-phase bosses.

### Key Features
* **3-World Campaign & Environmental Hazards:** structured difficulty curve with multi-phase bosses, HP thresholds, **Heat Zones** (World 2), and **Eclipse Zones** that slow your squad's movement and fire rate while accelerating enemies (World 3).
* **4 Specialized Commanders (Lv. 1 → 10):**
  * **The Captain:** global gold multiplier and balanced squad formation.
  * **The Pyromancer:** starting Mage + burn damage and fire/lava zone resistance.
  * **The Chronomancer:** Eclipse Zone resistance and permanent squad fire-rate aura.
  * **The Rift Walker:** accelerated red gate purification, bonus boss damage, and extra gold in Endless Rift.
* **Tactical Gates, Unit Fusion & Relics:** real-time red gate purification, destructible gates, automatic squad merging, boss-dropped relics (Common to Legendary), and pity-protected relic chests.
* **Endgame — Endless Rift & Heat Pact:** infinitely scaling cycles with risk/reward modifiers and daily challenge runs.
* **Workshop, Quests & Grimoire:** 6 permanent upgrades (damage, fire rate, starting squad, shield armor, crit chance, arcane charge), pre-run boosts, quests, and an in-game Grimoire/bestiary.
* **Native Mobile Polish:** textured dark fantasy UI with Android safe-area support, high-DPI rendering, and haptic feedback.

### Download (Android)
1. Open the **[Releases](https://github.com/ArisuCode/arcane-squad/releases/latest)** page.
2. Download **`ArcaneSquad-v1.4.0.apk`** on your Android device.
3. Allow installation from unknown sources when prompted and install the APK.

### Tech Stack & Architecture
* **Game Engine:** Phaser 3 (WebGL, high-DPI mobile rendering, multi-scene architecture: `Boot`, `Menu`, `Game`, `Blessing`, `Codex`)
* **Build & Core Logic:** Vite, modular ES6+ JavaScript (`SquadManager`, `PortalGate`, `WaveDirector`, `BossController`, `FinaleController`, `CommandersData`, `RelicSystem`, `HeatSystem`, `SaveManager`)
* **Mobile Packaging:** Capacitor Android + Haptics plugin, Gradle build pipeline

> **Source Code:** The full source repository is kept private. Access or a live walkthrough can be provided upon request during technical interviews.

---

Créé par **Arisu** ([ArisuCode](https://github.com/ArisuCode))
