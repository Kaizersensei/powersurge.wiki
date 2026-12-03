# Presentation and UI

## Overview

The native application includes an intro/title/menu path, spatial editor interface, database and a focused shared-widget pilot. Not every game menu uses the pilot. Presentation reads gameplay services and sends validated intentions instead of owning inventory, rewards or conversations.

## Shared-widget pilot

Open **Test > Laboratories > Shared UI pilot**. Its conversation windows separate message text, choices and selected-choice information. Keyboard/gamepad actions and pointer selection reach the same owned conversation controller. A first click selects; confirmation uses the supported second click, double-click or visible Confirm control. The wheel browses a scrolling choice list.

The displayed HP value reads the controlled actor's actual resource. The MP slider is a demonstration control with no authoritative gameplay MP binding. It must not be interpreted as a completed MP system.

The pilot can compare its renderer with the preceding presentation when a conversation is closed. Leaving the lab clears pilot activation. The editor keeps its own neutral appearance and interface scale.

## Inventory and controls

Inventory retains the existing authored presentation with pointer actions for supported slots, categories, Use/Equip, assignment, Back and Resume. Commands carry current menu ownership and stable item identities; stale requests and held clicks crossing a replaced surface are refused.

Menu and dialogue cleanup release only their own input/time requests. UI animation uses the existing UI clock and reduced-motion setting; it does not advance another world calendar.

## Icons and readability

Editor/database controls retain text labels with helper icons. Missing mappings fall back to text. **Help > UI icon legend** explains meanings; **Help > Reload UI icons** refreshes mappings/art at a safe frame boundary. Placeholder helper markers do not replace object identities or imply completed behavior.

Physical-device accessibility, gamepad/hotplug feel, additional viewports, broad menu migration and soundboard authoring remain separate review or development work. See [Editor basics](Editor-Basics) and [Roadmap](Roadmap).

Documentation: Wiktor · 3 December 2026.
