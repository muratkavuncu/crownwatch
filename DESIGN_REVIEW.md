# Crownwatch design review

## Keep
The single silhouette on the left makes the battlefield instantly readable. Keep the changing weapons, gold feedback, three speeds, quick starts and one-file offline play. Preserve the option to watch the tower fight on its own.

## Playing through the campaign
Waves 1–5 teach purchasing gently, then a slow march leaves little to do. Wolves, archers and shields offer good tactical variety through wave 10, but their arrival is a surprise. The ogre, dragon and king mostly test sustained damage. By wave 20 the strongest loop is to buy more projectiles, piercing and income. After wave 25 health growth accelerates sharply, and a player who missed a tier can lose without knowing what went wrong. At 3× speed the shopping break lasts only four real seconds. The distant forest is attractive but changes little across runs.

## Edge cases
A parseable partial save can crash the title or restoration. Burn strength survives expiration, letting a later weak shot inherit an old critical hit. The fixed-step loop retains elapsed time when switching screens, and frozen screens can keep shaking. A long tier name can exceed its button.

## Priorities
1. Validate saves and fix combat edge cases so an interrupted run stays playable.
2. Add Rally and Frost Bell with separate cooldowns so timing matters during a wave.
3. Offer a choice of relics at milestones so each campaign can develop a different specialty.
4. Give each boss a visible second phase so players can anticipate and counter its strongest move.
5. Show scouting reports and a tier preview so players can plan purchases before a threat arrives.
6. Add a Veteran campaign with a separate record so experienced players have a reason to return.
7. Enrich the landscape and tower lighting with weather and moving wildlife to mark campaign chapters.
8. Tune the full campaign against several builds so good decisions matter through the final siege.
