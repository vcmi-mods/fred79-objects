# Fred79 Object Pack • 1.2.0 RC1 • VCMI 1.8

Install the fred79-objects directory under Mods. Replace an earlier installation in a clean directory. Keep a backup of maps and saves, especially those made with MA12 or earlier. The manifest uses version 1.2.0. RC1 has the same game data as MA38.1.

Original artwork by Fred79. The source directory includes the author's readme, credits, FREDOBJ.txt, MSK and MSG files. The fred79NoFlag sprite folder contains derived variants. Original DEF files are unchanged.

## Map editor

Most appearances extend existing object types. A generic prop or creature figure does not grant a reward, start a battle or recruit a creature. For Pandora's Boxes, set the guards and rewards in the editor. Choose a spell for the Hand of Death scroll. This pack does not include ERA scripts, global creature replacements or random map generator settings.

The nine templates with keys starting with fredMap reproduce specific uses in Domination and The Dark Alliance. Their original generic counterparts remain available. FALF0102 has functional variants for School of Magic and Marletto Tower. The bank entrance for FSWF0015 is one tile above the generic entrance. FGRF0023 and FSWF0019 share monolith8 with any other portals of that subtype. Check the channel before placing more exits.

The 30 overlay sets contain eight appearances each. A battlefield background can have no magical effect. The custom visual sets reuse existing backgrounds. Favorable Winds uses the ship battlefield. Sailing effects require appropriate water terrain.

## Optional WoG content

Compatibility modules are activated by VCMI when the relevant dependencies are enabled. Six Grotto templates require wake-of-gods.creaturebanks. The 37 FTRSI and FTRST resource appearances require wake-of-gods.mithril. Enable the same dependencies when reopening maps.

The pack targets manually authored maps. This release adjusts eleven dwelling and refugee camp templates to fit the 2 by 2 footprint required by VCMI. Entrances and image dimensions are unchanged. Some outer tiles are now passable. Existing maps may store their own masks. Check adjacent paths when replacing objects in the editor.


## Compatibility reference

| Required module | Additional templates |
| --- | ---: |
| wake-of-gods.creaturebanks | 13 |
| wake-of-gods.creatures | 7 |
| wake-of-gods.mapobjects.deathchamber | 1 |
| wake-of-gods.level8units | 7 |
| wake-of-gods.messengersandemissaries | 4 |
| wake-of-gods.mithril | 37 |
| wake-of-gods.mapobjects.potionfountains | 2 |
| wake-of-gods.mapobjects.sphinxes | 6 |

## Before sharing a map

- Check that every required module is enabled on the receiving installation.
- Confirm that the selected object has the intended behavior. For example, a tower under Adventure Sites is a prop. Select Marletto Tower to give a Defense bonus.
- Recheck entrances and portal links after replacing objects. Keep a backup before editing a scenario made with an older release.
