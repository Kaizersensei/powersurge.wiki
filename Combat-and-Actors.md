# Combat and actors

## Overview

The native BOR adapter supplies bounded actor/action, animation, attack and reaction behavior inside PowerSurge's platform world. It is not complete OpenBOR engine, script-VM or AI compatibility.

## Actions and authority

Actor definitions and frame timing drive action commitment. Native states cover ordinary actions, damage reactions, falls, grabs, guarding, evasion and supported traversal. Attack and hurt volumes follow the authored frames. Input requests an allowed transition rather than becoming another movement controller.

The platform controller remains the normal actor-motion authority. Box2D currently serves an experimental prop lab; it does not automatically take over the actor. A sound, effect or interface response must consume the action's result without becoming a second owner of damage or motion.

## Characters and abilities

Reusable character definitions, live actor bodies and player ownership are distinct identities. Several characters may share model resources while retaining their own health, learning and progression state.

Current learning services support registered abilities, character eligibility, earned grants and explicit revocations. A gated traversal example connects ability state to a second jump. Existing base moves have not thereby become a complete generalized ability authoring system. Richer input/combo/conditional activation and broader actor/animation editor surfaces remain developing work.

Non-roster actor templates have native groundwork and historical proofs. The bundled template registry is currently empty, so a visible spawn-template command cannot be treated as an immediately usable catalog of NPCs.

## Development boundaries

General projectile recipes, complete defense/equipment integration, actor physics switching and comprehensive BOR editing remain separate integration work. Historical projectile cores and contact proofs are research milestones, not a public claim of a finished projectile system.

Ordered families, inherited defaults and family interaction rules are planned. Full multiplayer gameplay, shared damage-credit distribution and ownership transfers are not established by single-player character services or selection screens.

See [Movement and input](Movement-and-Input), [RPG systems](RPG-Systems), and [Roadmap](Roadmap).

Documentation: Wiktor · 3 December 2026.

## Planned traversal

Climbable walls are planned as an optional object and actor interaction. An eligible actor can stick while pressing against a climbable wall and let go by moving away. Climbing controls, eligibility and interaction with the movement controller remain to be designed; this is not yet a runtime feature.

Signed: President.
