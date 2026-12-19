# Arcane Squad: Gate Rush

**Jeu d'action mobile vertical (Bridge-Shooter / Roguelite Dark Fantasy) développé avec Phaser 3 & Capacitor Android.**  
*Vertical mobile dark fantasy bridge-shooter & roguelite built with Phaser 3 & Capacitor Android.*

[![Download APK](https://img.shields.io/badge/Android-T%C3%A9l%C3%A9charger%20APK%20(v2.0.0)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/ArisuCode/arcane-squad/releases/latest)
![Phaser 3](https://img.shields.io/badge/Phaser-3-4B0082?style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-Android-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)

**[🇫🇷 Version Française](#-version-française)** • **[🇬🇧 English Version](#-english-version)**

---

## 🇫🇷 Version Française

### Présentation
**Arcane Squad: Gate Rush** est un jeu mobile d'action tactique dark fantasy dans lequel vous commandez une escouade de héros à travers des portails magiques pour multiplier vos troupes, purifier les malus en plein combat, déclencher des fusions d'unités et affronter des boss multi-phases.

### Nouveautés de la v2.0.0
* **Refonte visuelle complète « Cozy Dark Fantasy » :** toute l'interface (accueil, Atelier, Commandants, Grimoire, Bénédictions et modales) abandonne les cadres plats pour un habillage peint à la main en pierre sombre, fer forgé, bronze riveté et lueurs runiques subtiles.
* **Nouvel accueil repensé :** hiérarchie claire autour de l'îlot de stage avec accès direct à `JOUER`, `MODES` et à la barre sobre des `SCEAUX ACTIFS`.
* **Effets visuels & finitions :** nouvelle aura arcanique animée à l'ouverture des coffres de reliques, retours tactiles unifiés et grammaire claire entre boutons actifs, états inactifs et plaques d'information.
* **Grimoire & équilibrage :** suivi unifié des Maîtrises et Clés Arcaniques sur tous les onglets, équilibrage des vagues/portails (Mondes 1 et 2) et suppression du malus passif de la Pyromancienne.

### Fonctionnalités principales
* **Campagne sur 3 Mondes & Mécaniques de terrain :** progression structurée avec boss multi-phases, paliers de PV, **Zones de Chaleur** (Monde 2) et **Zones d'Éclipse** ralentissant l'escouade tout en accélérant les ennemis (Monde 3).
* **4 Commandants spécialisés (Niv. 1 → 10) :**
  * **Le Capitaine :** économie d'or globale et formation équilibrée.
  * **La Pyromancienne :** Mage de départ + brûlures et résistance aux zones de feu/lave.
  * **Le Chronomancien :** résistance aux Zones d'Éclipse et aura permanente de cadence de tir.
  * **L'Arpenteur des Failles :** purification accélérée des portails rouges, dégâts accrus aux boss et bonus d'or en Mode Faille.
* **Portails tactiques, Fusions & Reliques :** purification des portails rouges en temps réel, portails destructibles, fusion automatique d'unités, Reliques lootables sur les boss (Commun à Légendaire) et coffres à système de pitié.
* **Endgame — Faille Éternelle, Sceaux Maudits & Défi du Jour :** cycles infinis à difficulté progressive, modificateurs risque/récompense activables à la carte et défis quotidiens.
* **Atelier, Synergies & Grimoire :** 6 améliorations permanentes (dégâts, cadence, effectif, armure, critique, frénésie arcanique), bénédictions roguelite en run, synergies d'armes et Grimoire complet avec paliers de Maîtrise.
* **Expérience mobile native :** HUD dark fantasy texturé respectant la safe-area Android, rendu haute résolution et retours haptiques.

### Téléchargement (Android)
1. Rendez-vous dans la section **[Releases](https://github.com/ArisuCode/arcane-squad/releases/latest)**.
2. Téléchargez **`Arcane-Squad-v2.0.0.apk`** sur votre téléphone Android.
3. Autorisez l'installation d'applications de sources inconnues si demandé et lancez l'installation.

### Stack technique & Architecture
* **Moteur de jeu :** Phaser 3 (WebGL, rendu haute densité mobile, NineSlice UI, scènes `Boot`, `Menu`, `Game`, `Blessing`, `Codex`)
* **Bundler & Architecture modulaire :** Vite, JavaScript ES6+ (`SquadManager`, `PortalGate`, `WaveDirector`, `BossController`, `FinaleController`, `CommandersData`, `RelicSystem`, `HeatSystem`, `SynergySystem`, `ObjectPools`, `SaveManager`)
* **Packaging Mobile :** Capacitor Android + plugin Haptics, compilation Gradle

> **Code source :** Le code source complet est conservé en dépôt privé. Il est disponible sur demande (ou en démonstration directe) dans le cadre d'un entretien technique.

---

## 🇬🇧 English Version

### Overview
**Arcane Squad: Gate Rush** is a vertical mobile dark fantasy action roguelite & bridge-shooter where you lead a squad of heroes through magical gates, purify cursed red gates mid-fight, trigger unit fusions, customize builds with commanders and relics, and battle multi-phase bosses.

### What's New in v2.0.0
* **Complete "Cozy Dark Fantasy" UI Overhaul:** every screen (Home, Workshop, Commanders, Grimoire, Blessings, and modals) transitions to hand-painted dark stone, forged iron, riveted bronze, and subtle runic accents.
* **Redesigned Lobby Layout:** cleaner visual hierarchy around the floating stage island with quick access to `PLAY`, `MODES`, and a restrained `ACTIVE SEALS` bar.
* **VFX & Polish:** hand-painted animated arcane aura for relic chest openings, consistent tactile feedback, and clear visual distinction between active buttons, inactive states, and info plaques.
* **Grimoire & Balancing:** unified Mastery and Arcane Key tracking across all tabs, wave/portal balance tuning (Worlds 1 & 2), and removal of the Pyromancer's passive penalty.

### Key Features
* **3-World Campaign & Environmental Hazards:** structured difficulty curve with multi-phase bosses, HP thresholds, **Heat Zones** (World 2), and **Eclipse Zones** that slow your squad's movement and fire rate while accelerating enemies (World 3).
* **4 Specialized Commanders (Lv. 1 → 10):**
  * **The Captain:** global gold multiplier and balanced squad formation.
  * **The Pyromancer:** starting Mage + burn damage and fire/lava zone resistance.
  * **The Chronomancer:** Eclipse Zone resistance and permanent squad fire-rate aura.
  * **The Rift Walker:** accelerated red gate purification, bonus boss damage, and extra gold in Endless Rift.
* **Tactical Gates, Unit Fusion & Relics:** real-time red gate purification, destructible gates, automatic squad merging, boss-dropped relics (Common to Legendary), and pity-protected relic chests.
* **Endgame — Endless Rift, Cursed Seals & Daily Challenge:** infinitely scaling cycles, toggleable risk/reward seal modifiers, and daily challenge runs.
* **Workshop, Synergies & Grimoire:** 6 permanent upgrades (damage, fire rate, starting squad, shield armor, crit chance, arcane frenzy), in-run roguelite blessings, weapon synergies, and a full Grimoire with Mastery tiers.
* **Native Mobile Polish:** textured dark fantasy UI with Android safe-area support, high-DPI rendering, and haptic feedback.

### Download (Android)
1. Open the **[Releases](https://github.com/ArisuCode/arcane-squad/releases/latest)** page.
2. Download **`Arcane-Squad-v2.0.0.apk`** on your Android device.
3. Allow installation from unknown sources when prompted and install the APK.

### Tech Stack & Architecture
* **Game Engine:** Phaser 3 (WebGL, high-DPI mobile rendering, NineSlice UI, multi-scene architecture: `Boot`, `Menu`, `Game`, `Blessing`, `Codex`)
* **Build & Core Logic:** Vite, modular ES6+ JavaScript (`SquadManager`, `PortalGate`, `WaveDirector`, `BossController`, `FinaleController`, `CommandersData`, `RelicSystem`, `HeatSystem`, `SynergySystem`, `ObjectPools`, `SaveManager`)
* **Mobile Packaging:** Capacitor Android + Haptics plugin, Gradle build pipeline

> **Source Code:** The full source repository is kept private. Access or a live walkthrough can be provided upon request during technical interviews.

---

Créé par **Arisu** ([ArisuCode](https://github.com/ArisuCode))
