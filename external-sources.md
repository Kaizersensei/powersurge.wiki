## **Open-Source Foundations and Third-Party Resources**

## Overview

PowerSurge builds upon the work of several established open-source projects. Each contributes specialized technologies, proven design principles, or development tools that help form a unified 2D game engine. Rather than simply combining separate applications, PowerSurge aims to integrate their strengths into a consistent runtime and authoring environment.

We acknowledge and credit the original developers and contributors whose work makes this project possible.

### Integration scope

These credits include current dependencies, adapted behavior and historical authoring/reference work. They do not imply that every upstream application, script language or editor is bundled or fully supported. See [Feature status](Feature-Status) for scoped capabilities and [Sources and licenses](Sources-and-Licenses) for the retained source/distribution notices. The exact included versions and their notices govern a particular build.

### **Primary Projects**

#### **1\. Open Surge — Core Engine**

**Original developer:** Alexandre Martins and contributors  
**License:** GNU General Public License v3.0 or later (GPL-3.0-or-later)  
**Website:** [https\://opensurge2d.org](https://opensurge2d.org)  
**Source:** [https\://github.com/alemart/opensurge](https://github.com/alemart/opensurge)

Open Surge provides PowerSurge's foundational runtime and game-development environment. Originally designed for fast-paced, Sonic-inspired platform games, its architecture offers a strong basis for responsive movement and extensible 2D gameplay.

**Functions and resources used:**

* Native C engine and rendering infrastructure  
* Platform movement and collision handling  
* Level loading, management and embedded editing  
* Entity management and object scripting  
* SurgeScript integration  
* Input, animation and resource management

PowerSurge is a direct fork of Open Surge and retains its applicable GPL licensing obligations.

#### **2\. OpenBOR — Actors and Combat**

**Original developers:** Senile Team, OpenBOR Team and contributors  
**License:** BSD 3-Clause  
**Source:** [https\://github.com/DCurrent/openbor](https://github.com/DCurrent/openbor)

OpenBOR is an established engine for side-scrolling beat 'em ups and action games. Its extensive character, animation and combat systems provide the main reference for PowerSurge's expanded action gameplay.

**Functions and resources used or being adapted:**

* Actor and character definitions  
* Finite state machines and animation states  
* Melee attacks, combinations, grabs and throws  
* Blocking, parrying and hit reactions  
* Damage, hitbox and hurtbox handling  
* Character-specific action properties  
* OpenBOR-compatible content formats and scripting architecture

PowerSurge aims to retain recognizable OpenBOR authoring conventions while adapting their execution to the Open Surge runtime. Full BORScript compatibility remains under development.

#### **3\. EasyRPG — Database and Content Authoring**

**Original developers:** EasyRPG Team and contributors  
**License:** GNU GPLv3 (Editor and Player); MIT (liblcf)  
**Website:** [https\://easyrpg.org](https://easyrpg.org)  
**Editor source:** [https\://github.com/EasyRPG/Editor](https://github.com/EasyRPG/Editor)  
**Player source:** [https\://github.com/EasyRPG/Player](https://github.com/EasyRPG/Player)  
**liblcf source:** [https\://github.com/EasyRPG/liblcf](https://github.com/EasyRPG/liblcf)

EasyRPG provides the foundation for PowerSurge's external database-authoring environment. Its familiar RPG Maker-style workflows help make structured gameplay systems accessible without requiring developers to edit source code or database files manually.

**Functions and resources used or studied:**

* Forked EasyRPG Editor application and database interface  
* Structured records, forms and reference selectors  
* Character, item, skill and attribute authoring concepts  
* Event commands, variables and conditional logic  
* Equipment, progression and inventory concepts  
* Separation of definitions from persistent game state  
* Legacy RPG data-format handling through liblcf as a reference or optional interoperability tool

The EasyRPG Editor is being adapted to PowerSurge's own data models and runtime services. EasyRPG Player serves primarily as an implementation reference rather than a replacement gameplay runtime.

#### **4\. Box2D — Rigid-Body Physics**

**Original developer:** Erin Catto and contributors  
**License:** MIT  
**Website:** [https\://box2d.org](https://box2d.org)  
**Source:** [https\://github.com/erincatto/box2d](https://github.com/erincatto/box2d)

Box2D introduces physical simulation beyond the platforming capabilities of the original engine. It supports objects that respond to forces, collisions and other physical interactions.

**Functions and resources used or being integrated:**

* Dynamic and static rigid bodies  
* Forces, impulses and velocity  
* Collision detection and contact events  
* Physics joints and constrained assemblies  
* Terrain-derived collision geometry  
* Physical props, movable obstacles and selected projectiles  
* Actor-to-object physical interactions

Box2D integration is being developed incrementally. PowerSurge retains its existing platform movement system while delegating selected physical objects and interactions to Box2D.

#### **5\. SoLoud — Audio and Digital Signal Processing**

**Original developer:** Jari Komppa and contributors  
**License:** zlib/libpng  
**Website:** [https\://solhsa.com/soloud/](https://solhsa.com/soloud/)  
**Source:** [https\://github.com/jarikomppa/soloud](https://github.com/jarikomppa/soloud)

SoLoud provides PowerSurge's advanced audio playback and processing infrastructure. It supports greater control over individual sounds, environmental audio and real-time effects.

**Functions and resources used:**

* Multi-voice audio playback and mixing  
* Music streaming and sound effect management  
* Per-voice gain, pitch and stereo control  
* Real-time filtering and digital signal processing  
* Spatial audio and environmental sound behavior  
* Audio buses and master output processing  
* Integration with miniaudio for device output

SoLoud is integrated into the documented standard native build, while additional audio-authoring and environmental processing features remain under development.

### **Supporting Libraries and Technologies**

PowerSurge also relies on several supporting projects, either inherited from Open Surge or introduced through its newer integrations.

| Resource | Function | License |
| ----- | ----- | ----- |
| [Allegro 5](https://github.com/liballeg/allegro5) | Cross-platform multimedia, graphics and input infrastructure | zlib |
| [SurgeScript](https://github.com/alemart/surgescript) | Game scripting language and runtime | Apache 2.0 |
| [PhysicsFS](https://github.com/icculus/physfs) | Virtual filesystem and resource access | zlib |
| [miniaudio](https://github.com/mackron/miniaudio) | Audio device output through the SoLoud backend | Dual-licensed: public-domain dedication / MIT No Attribution in current upstream |
| [Qt](https://www.qt.io) | GUI framework used by the EasyRPG-derived editor | LGPL/GPL/commercial options, depending on module |
| [liblcf](https://github.com/EasyRPG/liblcf) | Legacy RPG Maker database formats and conversion reference | MIT |

Additional third-party decoders, DSP components, fonts and other libraries may have their own licensing terms. The exact obligations depend on the versions and components included in a particular distribution.

### **Licensing and Attribution**

**PowerSurge's engine source is distributed under the GNU General Public License v3**, consistent with its Open Surge foundation. The applicable licensing terms, copyright notices and acknowledgments of incorporated third-party components are retained.

The licenses of individual resources remain applicable to their respective code and assets. In particular, artwork, music, fonts and other creative content may be distributed under licenses different from the engine's GPL license.

PowerSurge's open-source licensing does not imply that every game, original character, artwork or other creative work produced with the engine is automatically released under the same license. Individual projects and their content may carry separate terms, subject to the licenses of any third-party materials they include.

For further information, consult the upstream repositories linked above and the corresponding license files distributed with the respective software.


Integration-scope clarification: Wiktor · 3 December 2026.
