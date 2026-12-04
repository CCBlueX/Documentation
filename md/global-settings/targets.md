## Targets

Chooses which players and mobs count as targets. Combat modules like KillAura only attack targets from the Combat list, and visual modules like ESP only show targets from the Visual list.

You can also switch a target on or off with the [`.targets`](/docs/commands/client) command, for example `.targets combat Passive`.

### Settings

| Setting | Type | Default | Range | Description |
|---|---|---|---|---|
| Combat | Setting Group | | | What combat modules attack. |
| Combat → Entities | Registry List | Players, Hostile, Angerable, WaterCreature | Players, Hostile, Angerable, WaterCreature, Passive, ArmorStand | Which kinds of entities combat modules attack. |
| Combat → Allow | Multi-Select | Invisible | Invisible, Dead, Sleeping, Friends | Extra cases that still count as targets. |
| Visual | Setting Group | | | What visual modules show. |
| Visual → Entities | Registry List | Players, Hostile, Angerable, WaterCreature | Players, Hostile, Angerable, WaterCreature, Passive, ArmorStand | Which kinds of entities visual modules show. |
| Visual → Allow | Multi-Select | Invisible, Teammates | Self, Invisible, Dead, Sleeping, Friends, Teammates | Extra cases that still count as targets. |

In **Entities**, each category opens up into a list of its entity types, each with a picture. Tick the category to pick every entity type in it, including new mobs added later. Tick single entity types to pick only those, for example every hostile mob except zombified piglins.

### Custom targets

Modules that pick targets have a **CustomTargets** setting. It is off by default, and the module then uses the Combat or Visual selection above. Turn it on to give that module its own **Entities** and **Allow** selection, for example to let ESP show villagers while KillAura leaves them alone.

### What each target means

| Target | Meaning |
|---|---|
| Self | You. Only shown when you look at yourself in third person, FreeCam or FreeLook. Visual only. |
| Players | Other players. |
| Hostile | Mobs that attack you, like zombies and skeletons. |
| Angerable | Mobs that only attack when you make them angry, like wolves and endermen. |
| WaterCreature | Water animals, like fish, squids and dolphins. |
| Passive | Friendly animals and villagers, like cows, pigs and sheep. |
| ArmorStand | Armor stands. |
| Invisible | Lets players and mobs count even while they are invisible. |
| Dead | Lets players and mobs count while they are dying. |
| Sleeping | Lets players count while they sleep in a bed. |
| Friends | Lets players on your friend list count. Without it, your friends are always left alone. |
| Teammates | Lets players on your team count. [Teams](/docs/modules/misc/teams) decides who is on your team. Visual only. |

Combat modules never attack anything outside the world border, because the server would not allow it.

---

*Last updated: 2026-11-11, based on [source code](https://github.com/CCBlueX/LiquidBounce/blob/d0486b17c/src/main/kotlin/net/ccbluex/liquidbounce/features/global/GlobalSettingsTarget.kt)*
