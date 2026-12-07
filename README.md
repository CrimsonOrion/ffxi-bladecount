# bladecount

An [Ashita v4](https://www.ashitaxi.com/) addon for Final Fantasy XI that tracks the counter the game keeps on a weapon:

- **Chaosbringer** kills for the Dark Knight quests **Blade of Darkness** and **Blade of Death**.
- **Trial points** on the weapons of trials (Dagger of Trials, Sapara of Trials and the other twelve) for the weapon skill quests such as **Cloak and Dagger**.

The window shows whichever of these you have equipped, or the first one it finds in your inventory or wardrobes.

## Chaosbringer

The sword's kill count carries on between the two quests: Blade of Darkness needs 100 kills, and Blade of Death needs 100 more, so the count reaches 200. The window shows Blade of Darkness up to 100, then switches to Blade of Death up to 200, and says what to do when each is done. If you drop the sword and get a new one, its count starts again from zero.

## Weapons of trials

A weapon of trials needs 300 trial points to break its latent effect. With it equipped, on monsters that give experience:

| Weapon skill | Points |
|---|---|
| No skillchain | 5 |
| Closes a level 1 skillchain | 7 |
| Closes a level 2 skillchain | 9 |
| Closes a level 3 skillchain | 11 |

Each weapon keeps its own count, so you can work on more than one.

## How it works

The game stores the count on the weapon itself, but the copy your client holds never updates. **Refresh** moves the weapon into your Satchel (or Sack or Case) and back. When it moves, the server's update for the inventory slot the weapon left carries the current count, which is the same value Windower's LatentChecker reads.

Between refreshes, a **live counter** adds what should have counted:

- Chaosbringer: "You defeat ..." where your last action on that monster was a regular melee swing with Chaosbringer in your main hand. Weapon skill, spell and ability kills, and kills landed by Trusts or party members, are not counted, matching the quest's rules.
- Weapons of trials: each weapon skill of yours that lands with the weapon equipped, at the points above. It can't tell whether the monster gives experience, so it can run ahead of the real count.

## Install

Copy the `bladecount` folder into `Ashita/addons`, then:

```
/addon load bladecount
```

## Commands

`/bladecount` or `/bod`

| Command | What it does |
|---|---|
| `/bod` | Show or hide the window |
| `/bod refresh` | Read the current count from the server (resets your TP; the weapon is re-equipped afterwards) |
| `/bod fetch` | Bring the weapon back from your Satchel, Sack or Case and equip it (use this if a refresh stops partway) |
| `/bod status` | Print the counts in chat |
| `/bod opacity <0-100>` | Set the window's background opacity (also a slider under Settings in the window; 0 is fully clear) |
| `/bod reset` | Zero the live counter |

The window appears only while you have a Chaosbringer or a weapon of trials in your inventory or wardrobes. Refresh needs a free slot in your Satchel, Sack or Case, plus a free inventory slot if the weapon is in a wardrobe; a weapon taken from a wardrobe ends up in your inventory.

The live counter is an estimate. Refresh now and then to get back to the real number.
