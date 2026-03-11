# ORBORIA: LIVING WORLDS
## Game Design Document

**Studio:** SATYRONIX  
**Version:** 1.0 (Final Polish Phase)  
**Status:** 90% Complete - Final Documentation

---

## TABLE OF CONTENTS

1. [Executive Summary](#1-executive-summary)
2. [Core Concept](#2-core-concept)
3. [Gameplay Loop](#3-gameplay-loop)
4. [World Architecture](#4-world-architecture)
5. [Civilization Evolution System](#5-civilization-evolution-system)
6. [Player Systems](#6-player-systems)
7. [Creature Ecosystem](#7-creature-ecosystem)
8. [Equipment & Tools](#8-equipment--tools)
9. [Progression Systems](#9-progression-systems)
10. [User Interface](#10-user-interface)
11. [Visual Feedback](#11-visual-feedback)
12. [Control Systems](#12-control-systems)
13. [Menu Architecture](#13-menu-architecture)
14. [Branding & Identity](#14-branding--identity)
15. [Onboarding Experience](#15-onboarding-experience)
16. [Performance Standards](#16-performance-standards)
17. [Player Archetypes](#17-player-archetypes)

---

## 1. EXECUTIVE SUMMARY

**ORBORIA: LIVING WORLDS** is a sandbox voxel exploration and civilization-building game set on a tiny spherical planet. Players mine resources, craft tools, build structures, combat creatures, and influence the evolution of their world. Every planet evolves uniquely based on player actions, creating emergent gameplay experiences.

**Core Pillars:**
- **Sandbox Freedom** - Unrestricted creativity and experimentation
- **Living World** - Dynamic ecosystem that responds to player influence
- **Emergent Narrative** - No two planets evolve the same way

---

## 2. CORE CONCEPT

### 2.1 Vision Statement

Orboria places players on a living, breathing spherical world where every action ripples through the ecosystem. The planet is not static—it evolves, transforms, and reacts to the civilization path chosen by the player.

### 2.2 Unique Selling Points

| Feature | Description |
|---------|-------------|
| Spherical Voxel World | Seamless exploration on a compact planetoid |
| Dynamic Evolution | Three distinct civilization paths with visual transformation |
| Emergent Gameplay | No scripted narrative; player actions drive world state |
| Skill-Based Progression | Abilities unlock through usage, not arbitrary points |

### 2.3 Target Experience

> *"Build. Explore. Fight. Shape a Living Planet."*

---

## 3. GAMEPLAY LOOP

### 3.1 Primary Loop

```
┌─────────────────┐
│   SPAWN WORLD   │
└────────┬────────┘
         ▼
┌─────────────────┐     ┌─────────────────┐
│  MINE RESOURCES │────▶│   CRAFT TOOLS   │
└─────────────────┘     └────────┬────────┘
         ▲                       │
         │                       ▼
┌────────┴───────────────────────┐
│      UPGRADE EQUIPMENT         │
└────────┬───────────────────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│ BUILD STRUCTURES│◀────│ EXPLORE WORLD   │
└─────────────────┘     └────────┬────────┘
         ▲                       │
         │                       ▼
┌────────┴───────────────────────┐
│   INFLUENCE CIVILIZATION PATH  │
└────────────────────────────────┘
```

### 3.2 Loop Breakdown

| Phase | Activity | Reward |
|-------|----------|--------|
| **Gather** | Mine blocks, harvest resources | Raw materials |
| **Craft** | Create tools, weapons, machines | Enhanced capabilities |
| **Build** | Construct structures, cities | Permanent world changes |
| **Explore** | Discover caves, ruins, sky islands | Rare resources, lore |
| **Combat** | Fight creatures, bosses | Loot, progression |
| **Evolve** | Influence civilization path | World transformation |

---

## 4. WORLD ARCHITECTURE

### 4.1 Spherical Planet Structure

The entire game takes place on a compact spherical voxel planet. Players can circumnavigate the world seamlessly without loading screens.

### 4.2 Biome Distribution

| Biome | Features | Resources |
|-------|----------|-----------|
| **Forests** | Dense vegetation, wildlife | Wood, berries, seeds |
| **Mountains** | High elevation, exposed stone | Ores, gems, stone |
| **Rivers** | Waterways, aquatic life | Clay, fish, water |
| **Caves** | Underground tunnels, darkness | Rare ores, crystals |
| **Ancient Ruins** | Crumbling structures, puzzles | Artifacts, lore items |
| **Sky Islands** | Floating landmasses | Cloudstone, rare plants |
| **Lava Caverns** | Extreme heat, hazards | Magma crystals, obsidian |

### 4.3 World Scale

- **Circumference:** ~5 minutes walking time
- **Vertical Depth:** Multiple cave layers + sky layer
- **Seamless:** No boundaries or invisible walls

---

## 5. CIVILIZATION EVOLUTION SYSTEM

### 5.1 Overview

The planet evolves visually and mechanically based on accumulated player influence across three distinct paths. The dominant path determines the world's appearance, available technologies, and creature behaviors.

### 5.2 Evolution Paths

#### NATURE CIVILIZATION

| Aspect | Effect |
|--------|--------|
| **Visual** | Lush forests expand, wildlife flourishes, natural growth overtakes structures |
| **Mechanics** | Enhanced farming, animal taming, natural resource regeneration |
| **Structures** | Treehouses, groves, animal sanctuaries |
| **Tools** | Living tools that grow and repair themselves |

#### INDUSTRIAL CIVILIZATION

| Aspect | Effect |
|--------|--------|
| **Visual** | Factories emerge, smokestacks appear, mechanical infrastructure spreads |
| **Mechanics** | Automated mining, machine crafting, resource processing |
| **Structures** | Factories, conveyor systems, power plants |
| **Tools** | Mechanical drills, automated harvesters, vehicles |

#### MAGICAL CIVILIZATION

| Aspect | Effect |
|--------|--------|
| **Visual** | Crystal towers rise, portals shimmer, arcane energy flows |
| **Mechanics** | Spell crafting, teleportation, energy manipulation |
| **Structures** | Crystal spires, portal nexuses, arcane laboratories |
| **Tools** | Enchanted staves, energy crystals, dimensional storage |

### 5.3 Influence Mechanics

- **Actions Generate Influence:** Mining, building, crafting all contribute to path scores
- **Dominant Path:** The highest-scoring path determines primary world state
- **Hybrid States:** Balanced influence creates unique hybrid environments
- **Visual Feedback:** World transformation occurs gradually and visibly

---

## 6. PLAYER SYSTEMS

### 6.1 Movement System

| Action | Input | Notes |
|--------|-------|-------|
| **Walk** | Joystick / WASD | Standard locomotion |
| **Jump** | Jump Button / Space | Variable height based on hold |
| **Climb** | Approach vertical surface | Automatic on valid surfaces |
| **Sprint** | Sprint Button / Shift | Consumes stamina |

### 6.2 Interaction Systems

#### MINING
- Break blocks to collect resources
- Tool type affects mining speed
- Block hardness varies by material
- Particle effects on block damage

#### BUILDING
- Place blocks from inventory
- Grid-aligned placement with snapping
- Preview ghost before placement
- Rotation support for oriented blocks

#### CRAFTING
- Access recipes via crafting interface
- Material requirements displayed
- Batch crafting supported
- Recipe discovery through exploration

#### COMBAT
- **Melee:** Close-range weapon attacks
- **Ranged:** Projectile weapons (bows, thrown)
- **Magic:** Spell abilities (Magical path)
- **Dodge:** Invulnerability frames on dodge roll

#### EXPLORATION
- Cave diving with torch/light mechanics
- Ancient temple puzzle solving
- Dungeon crawling with combat encounters
- Sky island navigation challenges

---

## 7. CREATURE ECOSYSTEM

### 7.1 Creature Categories

#### WILDLIFE (Passive)
- Non-aggressive animals
- Can be hunted for resources
- Some species tamable
- Population affected by Nature influence

#### HOSTILE ENEMIES
- **Cave Monsters:** Subterranean predators
- **Corrupted Creatures:** Twisted by world imbalance
- Spawn based on player proximity and difficulty

#### BOSS CREATURES
- **Ancient Guardians:** Protectors of ruins and temples
- **Dungeon Bosses:** End-of-dungeon encounters
- Unique mechanics and reward drops

### 7.2 Creature Behaviors

| Behavior | Description |
|----------|-------------|
| **Day/Night Cycle** | Different creatures active at different times |
| **Territorial** | Some creatures defend specific areas |
| **Pack Behavior** | Certain enemies hunt in groups |
| **Taming System** | Select creatures can become companions |

---

## 8. EQUIPMENT & TOOLS

### 8.1 Tool Tiers

#### BASIC TOOLS
| Tool | Function | Materials |
|------|----------|-----------|
| **Pickaxe** | Mine stone, ore | Wood + Stone |
| **Axe** | Chop trees, wood | Wood + Stone |
| **Shovel** | Dig soil, sand | Wood + Stone |

#### ADVANCED TOOLS
| Tool | Function | Unlock Condition |
|------|----------|------------------|
| **Mining Drill** | Rapid excavation | Industrial influence |
| **Grappling Hook** | Rapid vertical traversal | Exploration skill |
| **Glider Wings** | Controlled descent | Sky island discovery |

#### MAGICAL TOOLS
| Tool | Function | Unlock Condition |
|------|----------|------------------|
| **Arcane Staff** | Ranged magic attacks | Magical influence |
| **Energy Crystals** | Tool empowerment | Crystal tower construction |

### 8.2 Equipment Slots

- **Primary Hand:** Weapons, tools
- **Secondary Hand:** Shields, torches, off-hand tools
- **Armor:** Head, chest, legs, feet
- **Accessories:** Amulets, rings (Magical path)

---

## 9. PROGRESSION SYSTEMS

### 9.1 Skill System

Skills increase through usage, unlocking passive bonuses and active abilities.

| Skill | Activities | High-Level Unlocks |
|-------|------------|-------------------|
| **Mining** | Breaking blocks | Auto-smelt, vein miner, drill unlock |
| **Building** | Placing blocks | Larger placement radius, copy/paste |
| **Combat** | Defeating enemies | Special attacks, combo system |
| **Crafting** | Creating items | Recipe efficiency, quality crafting |
| **Exploration** | Discovering new areas | Map reveal, fast travel points |

### 9.2 Planet Level

- Represents overall world development
- Increases as civilization advances
- Unlocks new challenges and rewards
- Displayed in HUD

---

## 10. USER INTERFACE

### 10.1 HUD Layout

```
┌─────────────────────────────────────────────────────────────┐
│  [HEALTH] [STAMINA]        [PLANET LVL: 12]    [RESOURCES]  │  ← TOP HUD
│                                                             │
│                                                             │
│                                                             │
│                                                             │
│                                                             │
│                                                             │
│                                                             │
│                      [ + ]                                  │  ← CENTER
│                   CROSSHAIR                                 │
│                                                             │
│                                                             │
│                                                             │
│                                                             │
│                                                             │
│                                                             │
│                                                             │
│  [STONEx64] [WOODx32] [SWORD] [TORCH] [EMPTY] [EMPTY]       │  ← BOTTOM HUD
│                                                             │
│         [JOYSTICK]                    [ACTION BTNS]         │
└─────────────────────────────────────────────────────────────┘
```

### 10.2 HUD Zones

#### TOP ZONE
| Element | Function |
|---------|----------|
| Health Bar | Player vitality (0 = death) |
| Stamina Bar | Sprint, dodge, heavy attack resource |
| Planet Level | Current world evolution stage |
| Resource Counters | Key material tallies |

#### CENTER ZONE
| Element | Function |
|---------|----------|
| Crosshair | Aim indicator |
| Block Highlight | Targeted block outline |

#### BOTTOM ZONE
| Element | Function |
|---------|----------|
| Hotbar | Quick-access inventory slots |
| Action Buttons | Context-sensitive actions |
| Movement Joystick | Directional input (mobile) |

### 10.3 Hotbar System

- **9 Slots** for quick access
- **Stack Counts** displayed on items
- **Selection Highlight** shows active slot
- **Quick Swap** via number keys or tap

### 10.4 Inventory System

| Feature | Implementation |
|---------|----------------|
| **Grid Layout** | Variable slots based on progression |
| **Item Stacking** | Up to 99 per stack (standard items) |
| **Drag & Drop** | Touch/mouse item manipulation |
| **Tooltips** | Hover for item details |
| **Recipe Preview** | Crafting requirements shown |

---

## 11. VISUAL FEEDBACK

### 11.1 Core Polish Effects

| Effect | Trigger | Implementation |
|--------|---------|----------------|
| **Block Breaking Particles** | Block destroyed | Debris physics, color-matched |
| **Block Placement Animation** | Block placed | Scale-in effect, sound cue |
| **Item Pickup Sparkle** | Item collected | Brief glow, attraction animation |
| **Damage Feedback Flash** | Player hit | Red vignette, screen shake |
| **Crafting Completion Glow** | Item crafted | Pulse effect on result |

### 11.2 Performance Constraints

- All effects use object pooling
- Particle counts capped per effect
- No post-processing on mobile
- Effects respect quality settings

---

## 12. CONTROL SYSTEMS

### 12.1 Input Polish

| Feature | Implementation |
|---------|----------------|
| **Joystick Smoothing** | Dead zone + acceleration curve |
| **Button Animations** | Scale 1.0 → 0.9 → 1.0 on press |
| **Mining Feedback** | Vibration + visual crack overlay |
| **Placement Snapping** | Grid alignment with soft snap |

### 12.2 Responsiveness Targets

- **Input Latency:** < 50ms
- **Action Feedback:** Immediate visual response
- **Mining Loop:** Consistent timing, no stutter
- **Camera Motion:** Smooth interpolation

---

## 13. MENU ARCHITECTURE

### 13.1 Menu Hierarchy

```
BOOT SEQUENCE
    │
    ▼
SATYRONIX LOGO ──▶ TITLE SCREEN
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
      PLAY           SETTINGS          EXIT
        │
        ▼
   GAME WORLD
        │
        ▼
   PAUSE MENU
        │
    ┌───┴───┐
    ▼       ▼
RESUME   SETTINGS
```

### 13.2 Screen Specifications

| Screen | Function | Elements |
|--------|----------|----------|
| **Main Menu** | Game entry | Logo, Play, Settings, Exit |
| **Pause Menu** | Session management | Resume, Settings, Save & Quit |
| **Inventory** | Item management | Grid, hotbar, character |
| **Crafting** | Item creation | Recipe list, requirements, output |
| **Settings** | Configuration | Graphics, audio, controls |

### 13.3 Design Standards

- Consistent color palette across all menus
- Unified typography hierarchy
- Smooth transitions between screens
- Back navigation always available

---

## 14. BRANDING & IDENTITY

### 14.1 Startup Sequence

```
[BLACK SCREEN]
      │
      ▼ (2 seconds)
[SATYRONIX LOGO FADE IN]
      │
      ▼ (1 second hold)
"A SATYRONIX Interactive Experience"
      │
      ▼ (fade transition)
[ORBORIA TITLE SCREEN]
```

### 14.2 Title Screen Layout

```
┌─────────────────────────────────────┐
│                                     │
│                                     │
│         [ORBORIA LOGO]              │
│      LIVING WORLDS subtitle         │
│                                     │
│                                     │
│                                     │
│           [PLAY]                    │
│          [SETTINGS]                 │
│                                     │
│                                     │
│                                     │
│    A SATYRONIX Game                 │
└─────────────────────────────────────┘
```

### 14.3 Brand Elements

| Element | Specification |
|---------|---------------|
| **Primary Font** | Bold, futuristic sans-serif |
| **Color Scheme** | Deep space blue, vibrant cyan accents |
| **Logo Treatment** | Centered, prominent on all key screens |
| **Footer Text** | "A SATYRONIX Game" on all menu screens |

---

## 15. ONBOARDING EXPERIENCE

### 15.1 First Five Minutes

The opening experience teaches core mechanics through natural discovery, not explicit tutorials.

| Minute | Experience | Lesson Taught |
|--------|------------|---------------|
| **0:00-1:00** | Spawn on planet surface, observe surroundings | World context, scale |
| **1:00-2:00** | Mine first resource block | Core gathering loop |
| **2:00-3:00** | Craft basic tool from resources | Crafting system |
| **3:00-4:00** | Place first structure | Building mechanics |
| **4:00-5:00** | Encounter first creature | Combat or avoidance |

### 15.2 Discovery Principles

- No forced tutorial pop-ups
- Contextual hints for new mechanics
- Player learns through experimentation
- Rewards curiosity with discoveries

---

## 16. PERFORMANCE STANDARDS

### 16.1 Target Specifications

| Platform | Target FPS | Resolution |
|----------|------------|------------|
| **PC (High)** | 60+ FPS | 1920x1080+ |
| **PC (Low)** | 30+ FPS | 1280x720 |
| **Mobile** | 30 FPS | Device native |

### 16.2 Optimization Systems

| System | Implementation |
|--------|----------------|
| **Chunk Loading** | Frustum culling, LOD system |
| **Frame Rate** | V-sync options, frame limiter |
| **Particles** | Pool-based, distance culling |
| **Camera** | Interpolated movement, no jitter |

### 16.3 Constraints

- No heavy post-processing effects
- Conservative physics simulation
- Efficient culling algorithms
- Memory-conscious asset streaming

---

## 17. PLAYER ARCHETYPES

### 17.1 Supported Playstyles

Orboria accommodates diverse player preferences through systemic design.

| Archetype | Focus | Preferred Path |
|-----------|-------|----------------|
| **Builder** | Architecture, aesthetics | Nature or Industrial |
| **Explorer** | Discovery, mapping | Any (balanced) |
| **Fighter** | Combat, boss hunting | Industrial or Magical |
| **Engineer** | Automation, systems | Industrial |
| **Collector** | Completion, rare items | Any |

### 17.2 Design Philosophy

- No single "correct" way to play
- Systems support cross-archetype experimentation
- Progression valid regardless of focus
- World evolves to reflect player choices

---

## APPENDIX A: QUICK REFERENCE

### Controls (PC)

| Action | Key |
|--------|-----|
| Move | WASD |
| Jump | Space |
| Sprint | Shift |
| Mine/Attack | Left Click |
| Place/Use | Right Click |
| Inventory | E |
| Hotbar | 1-9 |
| Dodge | Ctrl |

### Controls (Mobile)

| Action | Input |
|--------|-------|
| Move | Left Joystick |
| Look | Right Joystick |
| Actions | Context Buttons |
| Inventory | Tap Icon |

---

## DOCUMENT INFORMATION

**Document Version:** 1.0  
**Last Updated:** Final Polish Phase  
**Author:** SATYRONIX Design Team  
**Status:** Complete

---

> *"Every world tells a story. What will yours become?"*
>
> **ORBORIA: LIVING WORLDS**
> A SATYRONIX Interactive Experience
