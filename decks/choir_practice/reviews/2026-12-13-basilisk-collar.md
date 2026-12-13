# Basilisk Collar (2026-12-13): NO (revised same day: still NO, narrower, for the Collar on Giada)

**STALE SYNC.** Moxfield returned HTTP 403, so this review uses the last sync (Moxfield updated **2026-11-16T22:56:16.937Z**). It also includes the changes the user pasted on 12-09 (Smile at Death, Resourceful Defense and The Book of Exalted Deeds in; Urza's Incubator out; Tome of Legends and Grasp of Fate moved to the sideboard) and the 12-10 Coat of Arms swap for Vanquisher's Banner. **Confirm any card named below is still in the deck** before acting on it.

Context: Giada · bracket 3 · 4-player pods with 10+ rotating opponent decks · **most wins come through ground attacks** (10-02) · **games run long (turn 10+) and board wipes are common** (12-08).

## Verdict

**NO.** The lifelink half repeats what Lyra Dawnbringer already gives every Angel. The deathtouch half only matters in combat, and on this deck that means one blocker at a time, in a deck that already stops ground attacks wholesale. It doesn't beat the standing next cut, Kindred Judgment. Price played no part, so the verdict would be the same if the card were free.

## Verified text (Scryfall, fetched 2026-12-13 23:05 UTC)

> **Basilisk Collar** `{1}` Artifact — Equipment
> Equipped creature has deathtouch and lifelink.
> Equip {2}

Colourless, Commander legal, not a Game Changer. No official rulings.

**Scope:** it affects only the equipped creature, which must be one you control. It's static, so it works on every turn. The equip ability targets, so it can only go on your own creatures. Nobody makes a choice.

## Steel-man

1. **Cheap, and it survives wipes.** It costs 1 to cast and 2 to equip. The pod wipes often, and the Collar stays on the battlefield to re-equip afterwards.
2. **Deathtouch plus first strike makes a strong blocker.** Gisela, the Broken Blade, Lyra Dawnbringer and Norn's Choirmaster have first strike, and The Wandering Emperor's +1 grants it. A first-strike deathtouch flyer kills any single ground attacker without taking damage. Most wins in this pod come through the ground.
3. **Vigilance means you don't give up the block.** Giada, Avacyn, Herald of the Host, Angel of Invention and Elesh Norn have vigilance. Angelic Field Marshal gives it to all your creatures while you control your commander. The Collar wearer can attack and still hold the ground.
4. **It feeds the lifegain payoffs.** Archangel of Thune, Lyra Archangel of Dawn, Exemplar of Light, Resplendent Angel and the others need lifegain to trigger.

## Attack

**1. The lifelink is redundant.** Lyra Dawnbringer: "Other Angels you control get +1/+1 and have **lifelink**." Archangel of Thune, Gisela, Sephara, Angel of Invention and Lyra herself already have lifelink. Akroma's Will can give it to the whole team. Bishop of Wings, Righteous Valkyrie, Seraph Sanctuary, Authority of the Consuls, Radiant Fountain, Angel of Destiny and Inspiring Overseer all gain life too. This is the same finding as the 11-17 Shadowspear review: one more lifelink source in a category more than 15 cards deep is additive, not multiplicative.

**2. Deathtouch only works in combat, and here that means blocking.** The deck has **no** other damage sources for deathtouch to work with: no pingers, fight spells or trample (checked against `cards.md`). The only exception is Eiganjo's channel, which deals damage itself rather than through a creature, so the Collar can't help it. On offense, the deck attacks in the air, where opponents rarely block. That leaves defense, and the steel-man's best case is still **one** attacker killed per combat. A ground race from a wide board loses one creature.

**3. The deck already handles ground attacks as a whole.** Magus of the Moat says "Creatures without flying can't attack." Ghostly Prison and Archangel of Tithes tax every attacker. The Giada, Cathars' Crusade and Thune counters usually leave your Angels bigger than what's attacking, so a normal block already wins. Deathtouch only adds something against an attacker **bigger than your best blocker**, like a voltron commander or an Eldrazi. That's a single threat, and the six targeted removal spells (Path, Swords, Generous Gift, Get Lost, Fateful Absence, Valorous Stance) plus Farewell already answer it.

**4. Dual-mode check.** In the go-wide flying mode, deathtouch does nothing on offense and the lifelink is a duplicate. In the grind/lifegain mode, the lifelink is a duplicate and deathtouch helps the defense in a small way. It doesn't connect the two modes.

**5. Mana.** Equip {2} competes with re-casting Angels after a wipe, which is the exact moment the steel-man is counting on.

## Cut

**None.** The standing next cut is **Kindred Judgment** (12-09; Vanquisher's Banner left for Coat of Arms on 12-10). Kindred Judgment reads "Choose a creature type. Destroy all creatures that aren't of the chosen type." For 7 mana it's a one-sided wipe. In a long, wipe-heavy pod whose typical loss is a ground race, that resets the race in one card, where the Collar holds back one creature. The Collar doesn't beat it. Past Kindred Judgment, every card has an earlier review defending it for a specific reason.

## Counter-proposal

None. The role isn't a gap: lifegain is the deck's deepest category, and ground defense is covered by Moat, Prison, Tithes and the six targeted removal spells.

## Community check

- EDHREC: Basilisk Collar has an overall rank of 259. Its top commanders are ping, fight and voltron decks (Ghyrson Starn 76.5%, Kelsien 89.1%, Valgavoth 57.7%, Kratos 56.7%), exactly the damage sources this deck lacks. It **isn't listed** on Giada's commander page.
- Commander Spellbook (`combos.py --add --near`): baseline 0 combos, 0 new, 0 near-combos. No bracket issue.

## Price

$3.36 (Scryfall, 2026-12-13 23:05 UTC). Within the $40 cap. Not a factor.

## What would change this

- **You add damage that isn't combat damage**, like a pinger or fight spells. Then deathtouch turns into removal and the card gets reconsidered.
- **You keep losing to one oversized ground or trample threat** that gets past Magus and your removal. Even then, a removal spell is probably the better fix. Ask again with the specific matchup.

## Sources

- Moxfield: 403. Last sync 2026-11-16T22:56:16.937Z, plus the user's pasted changes from 12-09 and the swap from 12-10.
- Scryfall `card_facts.py lookup`, 2026-12-13 23:05 UTC (Basilisk Collar, Kindred Judgment, Magus of the Moat, Lyra Dawnbringer). Other deck text is from `cards.md`, regenerated this session.
- EDHREC `basilisk-collar.json` and Giada's commander page (`--diff`), fetched 2026-12-13.
- Commander Spellbook via `combos.py`, 2026-12-13.

---

## Revision (same day): the Collar specifically on Giada. **Verdict stays NO, by a narrower margin**

The user's argument: put it on Giada. Her vigilance means she can attack every turn and still block. Lifelink then triggers every turn, and deathtouch discourages attacks against you.

**What holds. This is a new axis, and it fixes an error in the first pass.** The first pass counted lifelink *sources* and treated more sources as worth nothing. That's wrong for this deck's payoffs. Archangel of Thune ruling (2020-08-07): "Each creature with lifelink dealing combat damage causes a separate life-gaining event ... if two creatures you control with lifelink deal combat damage at the same time, the ability will trigger twice." So a Collared Giada connecting is **one more trigger every combat** for each per-event payoff:
- Archangel of Thune: "Whenever you gain life, put a +1/+1 counter on each creature you control."
- Lyra, Archangel of Dawn: "...on each Angel you control." Lyra herself has no lifelink, so with her out and no lifelinker attacking, the Collar on Giada is what turns her on.
- Exemplar of Light: a counter each time, plus a card once per turn.

It also meets Ob Nixilis's end-step condition ("if you gained life this turn"). Giada is also the one creature the deck always has access to. Deathtouch keeps opponents from blocking her, so she connects. **That argument is better than the one I rejected.**

**What still counts against it (verified 2026-12-13 23:11 UTC):**
1. **Lyra Dawnbringer already does this.** Giada is a "Legendary Creature — Angel," and Lyra gives "Other Angels you control ... lifelink." Whenever Dawnbringer is out, the Collar adds only deathtouch.
2. **It depends on a payoff being out.** Without Thune, Lyra of Dawn or Exemplar, it's 2 life a turn. When Thune is out, Thune's own lifelink already triggers it every combat, so the Collar adds the *second* trigger. That's a strong boost to a board that's already winning more than a fix for a losing one.
3. **Blocking with Giada costs you the commander.** She's a 2/2 without first strike, so a deathtouch block is a trade. Opponents know you'd rather not make it, which weakens the threat. As argued in the first pass, it only stops one attacker anyway.
4. **The wipe tax.** Wipes are common. Each time, you pay to recast Giada, plus tax, plus {2} to equip. Lightning Greaves gives shroud, so equip the Collar *before* the Greaves, or the Collar can't target her.

**Cut check: consistency with earlier reviews.** The only named cut is Kindred Judgment. The 12-08 Resourceful Defense review spared it for a specific reason: with wipes common, a one-sided wipe that moves your non-Angels' counters onto your Angels is better than it looked. That reason still holds. The Collar is a cheap card that adds triggers when you're ahead. Kindred Judgment is a card that rescues games you're losing. In a pod whose typical loss is a wipe followed by a ground race, the card that rescues those games is the one to keep.

**Verdict: NO, narrower.** The Collar is now a real candidate, not a filler card.
- **What would change it:** you find Kindred Judgment stuck in hand or never cast, or you cut it for any other reason. Then the Collar on Giada is a fair pick for that slot.

---

## List confirmed (user paste, 2026-12-13)

Moxfield still returns 403, so the user pasted the current 100-card list. Compared with the last sync (2026-11-16), it differs **exactly** by the changes this review already assumed:
- **In:** Smile at Death, Resourceful Defense, The Book of Exalted Deeds and Coat of Arms.
- **Out:** Urza's Incubator, Tome of Legends, Grasp of Fate and Vanquisher's Banner.

Emeria's Call appears under its front-face name only, which is the same card. Court of Grace and Kindred Judgment, the two cuts named in today's reviews, are both in the deck. Basilisk Collar, Angelic Accord and Ajani's Welcome are not. **No verdict changes.** `cards.json` was not hand-edited; the next successful Moxfield sync will update it.
