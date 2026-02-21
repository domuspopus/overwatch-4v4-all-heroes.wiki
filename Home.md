### Hero balancing notes
- Main idea is for every hero to be somewhat viable or at least fun. Given low cooldowns best to keep an eye on hard to kill characters (Zarya with near infinite bubbles was a big reason this mode even exists). Heroes that barely work in this mode sometime require more drastic tweaks or extra abilities yet should still feel same as base game. 
- The balancing is done via hero settings instead of workshop rules whenever possible as it's less prone to bugs and quirks. However settings only allow base % changes (opposed to exact numbers) which means we need to be careful about breakpoints sometimes.
- Global role passives can be a big annoyance balance wise as they don't help this mode. Wherever applies I try to negate their effect (disabling them outright is not completely viable - see v1.8.2 changelog).
- Some archived [balancing thoughts](https://github.com/domuspopus/overwatch-4v4-all-heroes/issues/5).

### Implementation details
- Several unique features rely on spawning temporary dummy bots into the match. Doing that unfortunately causes considerable performance spikes so any new additions should keep that in mind.
- Most of the extra features and effects are disabled during the in between rounds slow-mo stage. This is due to what we consider round "end" which is where we do all the cleanup and resets. This however can be confusing (and lame) for the player so it might be good in the future to consider reworking it (not an easy task).
- `Temp` variables (GTemp, PTemp, GTempArray*...) are used for short lived, disposable variables within their context (player or global). This is future-proofing to avoid running into variable limit.
- We currently do not check for Sombra hack status effect when executing certain faux abilities as it's too troublesome given we need to detect only the initial phase of it (silenced - when it disables abilities) and it's not straightforward to do. See https://github.com/domuspopus/overwatch-4v4-all-heroes/commit/4568175704f6bb8ed586de94cc738ab0b38ea247.

### Round boundaries
- Avoid default `Is Game In Progress` as it turns true only several seconds after round actually starts, prefer `Global.IsRoundActive`.
- Avoid default `Is Between Rounds` as it turns false far too early in the start of the round, sometimes even when player is still indicated to have previous round hero.

### Playerbase data and moving players 
- Be **acutely** aware of the fact that dummy bots count towards playerbase data, so whichever rules use `Number Of Players`,`All Players`, etc. have to filter out bots or ensure it's not an issue.
- When using `Move Player to Team` the **playerbase data does not update** for the remainder of the rule execution unless a long wait (e.g. a second) is executed and even then, the timing of when the data gets updated is not deterministic.
- It seems to be preferable to put player in the spectator first and then immediately move to the team as direct `Move Player to Team` is riddled with buggy side effects ([link](https://us.forums.blizzard.com/en/overwatch/t/swap-offense-defense-teams/607449/9), [link](https://us.forums.blizzard.com/en/overwatch/t/high-server-load-when-moving-players-to-a-different-team/591497), [link](https://us.forums.blizzard.com/en/overwatch/t/issues-when-moving-player-to-another-team-directly/594016), [link](https://us.forums.blizzard.com/en/overwatch/t/fx-arent-appearing-after-swapping-teams-in-elimination-mode/595852/6)), I also encountered players being stuck in queue when moved.
    - Moving players to spectators is done via providing empty array as a team argument to `Move Player to Team`. This is an undocumented hack.

### General workshop findings
- Known [workshop bugs](https://workshop.codes/wiki/articles/ow2-workshop-changesbugs).
- The general Ultimate Generation setting multiplies with specific ones (combat/passive). So when you set combat generation to say 300% and general to 200%, your combat generation will result in 600%. Hero specific settings override these.
- Match time is not editable in Elimination, using `Set Match Time` or Pause / Unpause simply resets it.
- There can only be one instance of a unique global rule running at a time (same rule wont execute if conditions went false->true while it is still running), so there typically is no need to worry about reentrancy.
    - For event rules it also _somewhat_ applies but uniqueness depends also on event subject and type.
- All HUDs of a dead player is replaced with HUD of teammate that dead player is spectating through. However HUD shown to `local player` will NOT be visible to dead team spectators.
- Ultimates wont start generating for a few seconds in the start of match (when `Is Game In Progress` is still false). This is an issue for characters that don't start with ult ready.
- If player is saved to a variable (or array element), on team switch that variable will still refer to the same valid player (however all player sub-variables will reset). On match leave or if moved to spectators and back into game the variable will no longer refer to same player - it'll refer to some residual dead identifier with all sub-variables reset.
- No player object or any player variables are preserved during the `Player Left Match` event.
- On player death, all effects and texts created inside rules **in the context of that player** are automatically removed, so there is no need to manually clean those on their leave. [so is it on death or on leave? clarify]
- Keyword `continue` is somewhat broken, if you put it under an `if` block it will not skip to the start of the loop but to the start of the `if` block essentially turning it into an endless loop crashing the game. Use `Skip If` with `Continue` if needed instead (e.g. `Skip If(condition, 1); Continue;`).
- For adding anything that might require knowing trajectory / target of a projectile see the following modes: https://workshop.codes/2VCTC, https://workshop.codes/XWAGN.
- `Small Message` can be quite unreliable as its mechanics are vague, especially with string evaluation (it will only eval at the end of rule and not always with freshest values). Be careful using dynamic strings with it. For debugging prefer `Log To Inspector`.
- Do not store arrays inside arrays anywhere at all, support for multidimensional arrays is very limited and a source of bugs and inconsistencies.
- Player position can be below 0 despite being on the island. For instance Mercy will be at -0.5 vertically if she's on the ground during ultimate.
- Invoking `Damage` with a null damager argument does not initiate `Player Received Damage` event (possibly same story with `Player Received Healing`). `Player Received Healing` does not fire on global heal passive IF the damage done was self damage.