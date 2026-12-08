# Resourceful Defense (2026-12-08): ADD, cut Tome of Legends

**STALE LIST.** Moxfield returned HTTP 403 when syncing. This review uses the last synced list (Moxfield updated **2026-11-16T22:56:16.937Z**), which is from before the 12-06 Incubator → Smile at Death swap. **Confirm Tome of Legends is still in the deck** before you cut it.

## Verdict

**ADD. Cut Tome of Legends.**

This verdict rests on a new pod report (below). Under the old, unconfirmed speed premise it would have been a close NO.

## New pod fact (recorded in `meta.json`)

User, 2026-12-08: **games usually run long (turn 10+) and board wipes are common.** This is the first time game length has been confirmed. Several earlier conditional verdicts were waiting on it. See "Knock-on" at the end.

## Verified text

> Resourceful Defense {2}{W}, Enchantment
> Whenever a permanent you control leaves the battlefield, if it had counters on it, put those counters on target permanent you control.
> {4}{W}: Move any number of counters from target permanent you control onto a second target permanent you control.

Colour identity W. Commander legal. Not a Game Changer. Official rulings: none. Price **$0.46** (Scryfall, fetched 2026-12-08 17:22 UTC). Price is not a factor, and the verdict would be the same if the card were free.

**Trigger scope:**
- **Whose permanents:** only permanents **you control**. Opponents' creatures never trigger it.
- **What counts:** any way of leaving the battlefield, including dying, exile, bounce, sacrifice and tokens being exiled.
- **Targeted:** yes, but only your own permanents. A land always counts, so the trigger always has a target.
- **Who chooses:** you.
- **Turn:** any.

## Best case

Nearly every creature in this deck ends up carrying +1/+1 counters:
- **Giada** gives every other Angel counters as it enters. The list has 24 Angels including Giada (`cards.json`).
- **Cathars' Crusade** and **Archangel of Thune** add counters to every creature you control. **Lyra, Archangel of Dawn** adds them to every Angel.

Resourceful Defense turns those counters into a resource that outlasts the creatures holding them. Verified interactions:

1. **Myriad copies (Herald of the Host, Battle Angels of Tyr).** The copies enter as Angels, so Giada gives each one a counter for every Angel already on the battlefield, and Cathars' Crusade adds more. Herald's text says "Exile the tokens at end of combat." Normally those counters disappear with the copies. With this card, each copy leaving triggers it, and the counters move onto a creature that stays. With 5 Angels out, one Herald attack against three opponents puts about 10 or more counters on your board for good. It is the only card reviewed so far that multiplies the deck's main engine (see 12-06, revision 2).
2. **Board wipes, yours and theirs.** Every creature with counters triggers it as it leaves. If the creatures are gone, the counters go onto a land, an artifact or Resourceful Defense itself. Later, {4}{W} moves the whole pile onto the next creature you cast. This covers what Avacyn, Sephara and Flawless Maneuver can't: **exile, bounce, -X/-X and sacrifice** wipes. It also works with your own **Farewell**: choose creatures but not enchantments, and you keep your counters while opponents lose everything.
3. **Kindred Judgment (naming Angel).** Your non-Angels die: Bishop, Giver, Magistrate, Aspirant, and Servo, Spirit and Samurai tokens. Their counters move onto your Angels.
4. **Spot removal keeps failing.** When the creature carrying the pile is removed, the counters move again. Only removing the enchantment itself ends the cycle.
5. **Exemplar of Light:** "Whenever you put one or more +1/+1 counters on this creature, draw a card." Moving counters puts counters on it, so pointing a trigger or the activation at Exemplar draws a card (once per turn).
6. **Giada as a commander-damage threat.** A banked pile moved onto Giada (2/2 flying, vigilance) gives a second way to win: 21 commander damage, with Norn's Choirmaster proliferating each time Giada attacks.

There are more than three named, verified pieces, so the synergy is real.

## Tests

**Redundancy (effect × frequency × duration).** The deck's wipe-related cards either *prevent* losses or *rebuild* from scratch:

| Card | What it does | How often |
|---|---|---|
| Clever Concealment, Flawless Maneuver, Akroma's Will | stop one wipe | once |
| Avacyn, Sephara | stop destroy effects while they survive | static |
| Emeria the Sky Ruin, Smile at Death (12-06, if applied) | return creature cards | each upkeep |
| Bishop of Wings | Spirit per Angel death | each death |

None of them keeps the *counters*, which hold most of the deck's power once Thune, Crusade or Lyra AoD has been running. Resourceful Defense is a permanent that triggers every time, and it does something different from all of these. Not redundant.

**Density.** Any permanent you control that has counters turns it on, so almost every creature by midgame. Two cards (Herald of the Host, Battle Angels) trigger it every turn, with no help from opponents. Farewell and Kindred Judgment trigger it on demand. Everything else relies on opponents removing your stuff, which the pod now reports is common.

**Marginal impact (games you lose).** In long games with frequent wipes, the deck's typical loss is having its board wiped and then getting out-grown. This card keeps the most valuable part of the board across a wipe. That is the reason it gets in. The myriad half grows a board that is already winning, so on its own it would be win-more. It is the second reason, not the main one.

**Cost of entry.** A 3-mana non-Angel enchantment: only Pearl Medallion reduces it, and Giada's mana can't pay for it. Average non-land MV is 3.59, so 3 is cheap. The activation is {4}{W}, which is expensive, but the deck has 37 lands, Land Tax and 7 rocks or reducers. Single {W} pip.

**Anti-synergy.**
- An enchantment wipe that also hits this card still makes it trigger, because leaves-the-battlefield triggers look back. The counters must land on a land, though, and with this card gone they stay there for good. Choose Farewell's modes carefully.
- Putting the whole pile on one creature makes that creature a removal target, but point 4 above covers that.
- No nonbos with Smile at Death (it adds counters) or Clever Concealment (phasing doesn't count as leaving the battlefield).

**Worst-case draw.** In your opening hand it is a turn-3 play that does nothing yet. Drawn on turn 12 into an empty board, it does nothing until a creature with counters exists. It is weak at both ends. In this pod, though, the middle of the game is the part that matters, and that is when it should be on the battlefield.

**Bracket.** Not a Game Changer. Commander Spellbook completes **0** combos with it. One near-combo: **Resourceful Defense + Delaying Shield** (lock, `1761-4153`). Delaying Shield isn't in the deck and isn't recommended. Bracket 3 is unaffected.

**Disagreement check.** Giada does not appear among the card's 24 top commanders on EDHREC. Its main homes are counters decks: Tidus 69.4%, Kilo 59.6%, Inspirit 69.8%. So the community says no for Giada. Why this deck is different:
1. The user reports long games with frequent wipes, which is the situation the card is built for.
2. This list runs both myriad Angels.

The usual Giada list has neither. If the pod report turns out wrong, this verdict should be checked again.

**Price per improvement:** $0.46, fetched 2026-12-08 17:22 UTC.

## Cut: Tome of Legends

Tome has been the agreed weakest card since 2026-10-30 ($0.34, fetched 2026-12-08 17:23 UTC). It needs Giada to enter or attack and costs {1} per draw. It is a non-Angel artifact.

**The cut conflict, stated honestly.** Two earlier ADD IFs also named Tome as their cut:
- **Starnheim Unleashed** (11-04): if losses come from being out-rebuilt after wipes.
- **Firemane Commando** (11-08): if combat aimed at you is still the problem.

The 11-08 review said "if neither is true, keep Tome". Neither condition was ever confirmed, so Tome stayed.

Resourceful Defense takes Tome's slot ahead of both, because it is the only one that does work in **both** of the deck's modes. It builds a lasting board through myriad every turn, and it protects the grind plan against wipes. Starnheim only does the second. Firemane is defensive only.

**Runners-up for this card's cut, and why each was spared:**
- **Vanquisher's Banner**, a finisher slot (12-01): it's an anthem plus draw on each Angel cast. In long games the draw matters more, so it is spared.
- **Kindred Judgment**, a finisher slot (12-01, 12-06): with wipes common and this card in the deck, a one-sided wipe that moves your non-Angels' counters onto your Angels is better now than when it was ranked. Spared.
- **Wojek Investigator, Thraben Watcher**: spared for specific reasons in earlier reviews, and nothing here changes those reasons.

## Knock-on: verdicts that were waiting on game length

These verdicts were conditioned on game length, which has now been confirmed. Each needs its own re-review. Their verdicts are **not** changed here:
- **Starnheim Unleashed** (11-04, ADD IF). "Wipes are common" is close to its condition but not the same thing: it asks whether your *losses* come from being out-rebuilt. If yes, it needs a cut other than Tome. The finisher slots (Vanquisher's Banner, Kindred Judgment) are next.
- **True Conviction** (12-06) and **Bruna, the Fading Light** (11-08): both said "if games regularly reach turn 10+, ask again".
- **Legion Loyalty** (12-01): rejected as "does nothing after a wipe". Frequent wipes make that rejection *stronger*, not weaker.

## Sources

- Moxfield: last updated 2026-11-16T22:56:16.937Z (**stale: sync got 403**)
- Scryfall prices fetched 2026-12-08 17:22–17:24 UTC
- EDHREC card page `resourceful-defense`, overall rank 1511. Giada not in its top commanders.
- Commander Spellbook (`combos.py --add --near`): 0 new combos, 1 near-combo (Delaying Shield)

## Revision (same day): compared with The Ozolith

The user asked how this compares with The Ozolith.

> The Ozolith {1}, Legendary Artifact
> Whenever a creature you control leaves the battlefield, if it had counters on it, put those counters on The Ozolith.
> At the beginning of combat on your turn, if The Ozolith has counters on it, you may move all counters from The Ozolith onto target creature.

Colourless. Commander legal. Not flagged as a Game Changer. Commander Spellbook: 0 new combos, 0 near-combos. EDHREC overall rank 310, but Giada is not among its top commanders. **Price $56.81** (Scryfall, fetched 2026-12-08 18:30 UTC).

**Hard veto: over the $40 per-card cap.** The comparison on merit below is for the record, and so you can decide whether to break the cap.

### Head to head

| | Resourceful Defense | The Ozolith |
|---|---|---|
| Cost to cast | {2}{W} | {1} |
| What triggers it | any **permanent** you control with counters | only **creatures** you control |
| Where counters go | target permanent you control, right away | onto The Ozolith |
| Putting them back on a creature | free if the trigger can target a creature that's still there. Otherwise {4}{W}, any time, any split | **free**, at the start of combat on your turn, all or nothing, onto one target creature |
| Removed by | enchantment removal | artifact removal (keep Farewell's artifact mode off) |

**Where The Ozolith is better.** It costs 2 less, and **re-deploying is free.** That matters most after a wipe, which is now confirmed to be this pod's normal game. Resourceful Defense has to put the counters on a land and then pay {4}{W} to get them onto your next creature. The Ozolith moves them onto that creature at your next combat for nothing.

**Where Resourceful Defense is better:**
- **Timing.** If a creature survives, counters move immediately and at instant speed. A blocker dying mid-combat can make another creature bigger in the same combat. Myriad copies exiled at end of combat put their counters on a creature before opponents' turns, so it can block bigger. The Ozolith only pays out at your next combat.
- **Splitting.** It can split the pile across creatures, while The Ozolith puts everything on one creature. Both get the counters back if the big creature is removed (The Ozolith ruling: it receives the same counters again).
- **Non-creatures.** It also covers planeswalkers (Serra, The Wandering Emperor). That is minor.

**On merit, The Ozolith is the better card in this slot.** The free re-deploy beats instant timing in a pod where the board gets wiped. The edge is mana efficiency, not a new effect: both cards do the same job with the same supporting cards.

**Both together?** No. The rulings say each card *puts* the same number of counters rather than moving them, so running both doubles every pile. But that spends two slots on one role, and Tome of Legends is the only agreed cut.

### Verdict

- **The Ozolith: NO (over budget).** If you own it, or choose to break the $40 cap for it, **play The Ozolith instead of Resourceful Defense** with the same cut (Tome of Legends). This is the budget veto at work, not a judgement that it's weaker.
- **Resourceful Defense: still ADD, cut Tome of Legends.** It does about 80% of The Ozolith's job for under 1% of the price.
