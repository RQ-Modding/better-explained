# Testing Better Explained

For people and agents who test the mod in the game. Check `logs\rqmod.log` for
`Loading better-explained` first; without it, the hover has no extra line.

## What it adds

No buttons and no `rq.agent.control` ids. Do not invent controls for it. It only adds text to skill
hovers, from `rq.combat.rules(skill)` (loader 2.44.0). `rq.mod.get("better-explained").lines(skill)`
returns the lines a skill's hover gets. The last two lines do not come from the rules: `Once per
battle` is `rq.skill.get(skill).once_per_battle`, and `Fighters only` is Berserker's alone.

## How to check it

1. Hover a skill: on a status page, in the skill shop (`offer-N` rows) or in a fight, and read the
   hover text on screen.
2. **Melee Attack 1** (100) ends with `Can Crit / Can Stun / Can Poison (coat)`.
3. **Fortune** (448, Copandon Dot) ends with `Can Crit (sometimes) / Can't Stun / Can Poison (coat)`
   and `Ignores accuracy`. With Copandon Dot QoL installed it says `Can Crit / Can Stun` instead.
4. **Assassinate** (120) ends with `Can Crit (sometimes) / Can't Stun / Can't Poison`.
5. **Poison Effect** (264) and **Counter** (259) have no extra line.
6. `rq.combat.set_rules(152, { stun = true })` changes 152's hover to `Can Stun` at once;
   `{ stun = "game" }` puts it back.
7. **Vitality Smite** (490) ends with `Once per battle`, and has no such line with Healers QoL
   installed. **Brutal Attack** (148) and **Sleep** (507) get none, as their own text says it.
8. **Berserker** (273) ends with `Fighters only`.

## Tested in the game

The Test Lab's scenario `spellblade` checks the Fortune hover with this mod and Copandon Dot QoL;
`rules` checks the lines of Melee Attack, Assassinate and Poison Effect, a rule set and put back on
152, the once per battle line with the rule on and off and on skills that say it themselves, and that
Berserker alone says Fighters only. `healers-vanilla` shows both rules in a fight without the mod.
