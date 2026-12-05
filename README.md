
<div align="center">

# UNDERGROUND RULES

### MMA COMBAT SYSTEM

**Build Your Fighter. Master Your Style. Own The Fight.**

A modular MMA combat framework developed using Unreal Engine 5.

<br/>

![Unreal Engine](https://img.shields.io/badge/ENGINE-UNREAL%20ENGINE%205-313131?style=for-the-badge&logo=unrealengine&logoColor=white)
![Blueprint](https://img.shields.io/badge/LOGIC-BLUEPRINTS-1677FF?style=for-the-badge)
![C++](https://img.shields.io/badge/LANGUAGE-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Status](https://img.shields.io/badge/STATUS-IN%20DEVELOPMENT-orange?style=for-the-badge)

<br/>

**COMPONENT-BASED ARCHITECTURE • DATA-DRIVEN FIGHTERS • MODULAR COMBAT**

</div>

---

## 💡 About The Project

**Underground Rules — MMA Combat** is a combat system development project focused on creating a reusable and modular fighting framework in Unreal Engine 5.

The goal is to develop a flexible fighter architecture where different characters can have unique fighting styles, abilities, attributes, attack animations and combo sequences while sharing the same underlying combat systems.

The project follows a **Blueprint-first development approach**, using C++ only when necessary.

## ⚔️ Core Systems

| System | Description |
|:---|:---|
| 🥊 Fighter System | Reusable parent character architecture |
| 👊 Combat System | Light attacks, heavy attacks and hit detection |
| 🔗 Combo System | Attack chains, input buffering and combo windows |
| ❤️ Health System | Health management, damage and knockout |
| ⚡ Stamina System | Stamina consumption and regeneration |
| 🏃 Movement System | Directional movement and combat positioning |
| 🎯 Targeting System | Opponent lock-on and rotation |
| 🎭 Animation System | Animation Montages, Notifies and hit reactions |

## 🧠 System Architecture

The project uses a component-based architecture to keep gameplay systems modular and reusable.

```mermaid
flowchart TD
    A["BP_FighterBase"] --> B["BPC_Attributes"]
    A --> C["BPC_Combat"]
    A --> D["BPC_Combo"]
    A --> E["BPC_Targeting"]

    F["PDA_FighterProfile"] --> A
    C --> G["Attack Execution"]
    D --> G
    G --> H["Animation Montages"]
    H --> I["Hit Detection"]
    I --> B
    B --> J["Health & Stamina"]
    J --> K["Knockout System"]
```

## 🥋 Fighter System

One parent character. Multiple fighting styles.

All fighters share the same underlying combat architecture while using different Fighter Profiles.

| Fighter | Fighting Style |
|:---|:---|
| 🥊 Boxer | Boxing and counterattacks |
| 🦵 Kickboxer | Kicks, knees and striking |
| 🤼 Wrestler | Clinch and takedowns |
| ⚔️ MMA Fighter | Mixed martial arts |

### Fighter Architecture

```text
BP_FighterBase
│
├── BPC_Attributes
│   ├── Health
│   └── Stamina
│
├── BPC_Combat
│   ├── Light Attack
│   ├── Heavy Attack
│   └── Hit Detection
│
├── BPC_Combo
│   ├── Combo Chains
│   └── Input Buffer
│
└── BPC_Targeting
    ├── Target Lock-on
    └── Character Rotation
```

## 🎮 Planned Controls

| Input | Action |
|:---|:---|
| W / A / S / D | Movement |
| Mouse | Camera Control |
| Left Mouse Button | Light Attack |
| Right Mouse Button | Heavy Attack |

*Controls are subject to change during development.*

## 🛠️ Technology Stack

<div align="center">

![UE5](https://img.shields.io/badge/Unreal%20Engine-5-black?style=flat&logo=unrealengine)
![Blueprints](https://img.shields.io/badge/Blueprint-Visual%20Scripting-blue?style=flat)
![CPP](https://img.shields.io/badge/C%2B%2B-When%20Required-00599C?style=flat&logo=cplusplus)
![Enhanced Input](https://img.shields.io/badge/Enhanced%20Input-UE5-purple?style=flat)

</div>

- **Engine:** Unreal Engine 5
- **Primary Development:** Blueprint Visual Scripting
- **Additional Programming:** C++
- **Input:** Enhanced Input System
- **Animation:** Animation Blueprints and Montages
- **Architecture:** Actor Components and Primary Data Assets
- **UI:** Unreal Motion Graphics (UMG)

## 🗺️ Development Roadmap

- [ ] Parent Fighter Character
- [ ] Fighter Movement System
- [ ] Enhanced Input Integration
- [ ] Health and Stamina System
- [ ] Basic Combat System
- [ ] Light and Heavy Attacks
- [ ] Hit Detection and Damage
- [ ] Basic Combo System
- [ ] Target Lock-on
- [ ] Fighter Profiles
- [ ] Different Fighting Styles
- [ ] Opponent AI
- [ ] Blocking and Dodging
- [ ] Grappling and Ground Combat

## 📁 Project Structure

```text
UndergroundRules/
│
├── Content/
│   ├── Characters/
│   ├── Blueprints/
│   │   └── Components/
│   ├── Data/
│   │   └── FighterProfiles/
│   ├── Input/
│   ├── Animations/
│   ├── UI/
│   └── Maps/
│
└── README.md
```

## 🎯 Project Objective

Build a reusable MMA combat framework that supports multiple fighters, distinct fighting styles, customizable attacks, combo systems and scalable gameplay mechanics.

<br/>

<div align="center">

### ONE COMBAT FRAMEWORK.
### MULTIPLE FIGHTERS.
### DIFFERENT FIGHTING STYLES.

**Developed with ❤️ using Unreal Engine 5**

</div>
