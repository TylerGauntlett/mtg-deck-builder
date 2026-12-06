# Replacing Urza's Incubator (moved to Burnt Offerings) (2026-12-06)

- Moxfield last updated **2026-11-16T22:56:16.937Z** (100 cards, 74 distinct). Commander Giada, Font of Hope. Bracket 3. $40 per-card cap.
- **What changes:** Urza's Incubator moves to `burnt_offerings` (already reviewed there as ADD, cut Fellwar Stone, in `decks/burnt_offerings/reviews/2026-12-06-nine-card-batch.md`). That leaves one open slot here, so no cut is needed. The question is which card fills it.
- Candidates: Blade of Selves, True Conviction, Archivist of Oghma, Smile at Death, Loyal Tutor. All are legal and white or colourless, and none is a Game Changer.
- Prices from Scryfall, fetched **2026-12-06 17:14 UTC**: Archivist of Oghma $6.36, True Conviction $4.58, Smile at Death $3.33, Blade of Selves $3.30, Loyal Tutor $0.87. Urza's Incubator $20.13. All are under the cap, and no verdict below depends on price.
- Commander Spellbook (`combos.py --add`): Smile at Death, True Conviction and Blade of Selves each complete 0 combos (baseline 0).
- EDHREC, Giada decks: True Conviction 12.5% (5,067/40,519), Archivist 9.0% (3,638/40,519). Smile at Death, Blade of Selves and Loyal Tutor don't appear among Giada's top commanders on their card pages.

| Card | Verdict |
|---|---|
| **Smile at Death** | **ADD**, into Incubator's slot |
| Blade of Selves | **NO**: runner-up. It has a better case than it first looks, but it loses the slot to Smile |
| True Conviction | **NO**: Akroma's Will already gives this turn for 4. This is the same verdict as 2026-10-02 |
| Archivist of Oghma | **NO**: it was cut on 2026-10-05 because it rarely triggers in this pod, and nothing has changed |
| Loyal Tutor | **NO**: it costs a card to set up a draw of one of two 4-drops |

## Smile at Death: ADD

Text: `{3}{W}{W}` Enchantment. "At the beginning of your upkeep, return up to two target creature cards with power 2 or less from your graveyard to the battlefield. Put a +1/+1 counter on each of those creatures."

**Targets.** It checks printed power in the graveyard, so counters don't matter. Thirteen creatures qualify (from `cards.json`):
- **Angels:** Giada, Angel of Vitality, Angel of Invention, Angel of Destiny, Righteous Valkyrie, Thraben Watcher, Inspiring Overseer, Wojek Investigator.
- **Non-Angels:** Bishop of Wings, Giver of Runes, Drannith Magistrate, Starnheim Aspirant, Magus of the Moat.

**What each return does.** Every returned creature *enters*, so the deck's enters-triggers fire again:
- Giada's "enters with an additional +1/+1 counter for each Angel you already control"
- Cathars' Crusade: a counter on every creature, per creature returned
- Bishop of Wings: 4 life per Angel. Righteous Valkyrie: life equal to toughness per Angel or Cleric. Each of those then triggers Archangel of Thune and Lyra, Archangel of Dawn
- Metastatic Evangel: proliferate, because returned creatures are nontoken
- Inspiring Overseer: draw a card and gain 1 life, every upkeep it dies. Angel of Invention: Fabricate 2 again

**Why it wins the slot:**
1. **It fills a thin role.** Creature recursion in the list is one card, Emeria, the Sky Ruin (one creature per upkeep, and only with seven Plains). Card draw is already well covered: 13 cards mention drawing. Smile adds to the thin category, not the deep one.
2. **It serves both of the deck's modes.** Wide fliers: it rebuilds the board after spot removal or a destroy-wipe. Lifegain: every Angel it returns is another Bishop and Valkyrie trigger, which feeds Angel of Destiny's 15-life clock. Bishop of Wings also turns dying Angels into Spirit tokens.
3. **It does most in the games the deck loses.** The 12-01 review rejected Legion Loyalty because it "does nothing after a wipe". Smile is the opposite: it is at its best after a wipe.
4. **Your commander line works.** When Giada dies you may leave it in the graveyard, because moving a commander to the command zone is optional. Giada is a 2-power creature card, so Smile returns it at your next upkeep with a +1/+1 counter and no commander tax. The cost is that Giada is gone until your upkeep. The line fails if Giada is **exiled** (Swords, Path, your own Farewell), and the command-zone choice is made when it dies, before you know whether Smile will survive to your upkeep.

**Limits:**
- It's a 5-mana non-Angel, so only Pearl Medallion reduces it. Losing Incubator makes that slightly worse.
- It does nothing against exile removal, and Farewell (the deck's own wipe) exiles both creatures and graveyards.
- It is one enchantment, and enchantment removal stops it.
- Your biggest Angels (Lyra, Avacyn, Sephara, the Heralds) aren't targets.

## Blade of Selves: NO (runner-up)

Text: `{2}` Equipment. "Equipped creature has myriad." Equip {4}.

**Best case (stronger than "single target becomes AoE"):** the myriad copies *enter* the battlefield, so enters-triggers fire on every attack:
- **Angel of Invention:** each copy's Fabricate 2 can make Servos, and the Servos are separate tokens that **stay** after the copies are exiled. That's 4 permanent Servos per attack, plus Crusade triggers.
- **Inspiring Overseer:** two extra draws and 2 life per attack.
- **Bishop of Wings / Righteous Valkyrie:** a lifegain trigger per Angel copy.

Unlike Legion Loyalty, it also survives a creature wipe.

**Why it still loses:**
- It needs 6 mana before the first attack, then {4} at sorcery speed every time the creature dies.
- It needs a creature that can attack safely, so it is at its best on turns you're already ahead.
- The deck already has myriad on two bodies: Herald of the Host and Battle Angels of Tyr.
- Against Smile, it does nothing on the turns after a wipe until you have a body again, and then costs {4} more.

It is the clear second choice. If you want it in, cut Vanquisher's Banner or Kindred Judgment (the finisher slots named on 12-01), not interaction.

## True Conviction: NO

Text: `{3}{W}{W}{W}` Enchantment. "Creatures you control have double strike and lifelink."

**Best case:** lifelink on every creature, with double strike, is two rounds of separate lifegain events per attacker. Each one triggers Thune and Lyra AoD, so first-strike damage grows the board before regular damage. Angel of Destiny's 15-life clock arrives fast.

**Why it fails:** this is the 2026-10-02 rejection, and nothing has changed since. Akroma's Will is a 4-mana instant that gives both double strike and lifelink with Giada out, and Lyra Dawnbringer already gives Angels lifelink. It's a 6-mana non-Angel (only Pearl reduces it) that does nothing on an empty board, the same win-more shape as Legion Loyalty (12-01).

**What would change this:** if your games regularly reach turn 10 or later with stalled boards, it's worth asking again, as with Legion Loyalty. It would then come out of a finisher slot.

## Archivist of Oghma: NO

Text: `{1}{W}` 2/2 flash. "Whenever an opponent searches their library, you gain 1 life and draw a card."

It was cut for Lightning Greaves on 2026-10-05 because it "doesn't seem to trigger much" in your pod. As you say, the deck already has plenty of draw: Folk Hero, Tome of Legends, Vanquisher's Banner, Exemplar of Light, Inspiring Overseer, Wojek Investigator, Battle Angels of Tyr, plus Minas Tirith, War Room and Bonders' Enclave. Nothing has changed about the table since then.

## Loyal Tutor: NO

Text: `{W}` Instant. "Search your library for a planeswalker card, reveal it, then shuffle and put that card on top."

There are two targets, Serra the Benevolent and The Wandering Emperor. Both are good 4-drops, but neither wins the game, so this is 1 mana and a card to choose your next draw from two cards. Once both are on the battlefield or in the graveyard, it's a dead card. It also doesn't draw the card, so you wait a turn.

## Mana check after Incubator leaves

The 2026-10-02 shape review called mana **over-supplied** with 9 rocks/reducers. The list now has 7 (Sol Ring, Arcane Signet, Patchwork Banner, Pearl Medallion, Herald's Horn, Starnheim Aspirant, and Giada's own mana) plus 37 lands and Land Tax. Incubator was the strongest reducer. The 2026-10-02 build-out rejected **Herald of War** (77.7% on Giada) partly *because* Incubator was coming in, so that reason is now weaker.

**Goldfish check:** if the 5–8 drops start getting stuck in hand, the next swap should be a mana card. Re-review Herald of War for the weakest finisher slot. Don't change the Smile verdict for this.

## Net change

| Out | In |
|---|---|
| Urza's Incubator (to Burnt Offerings) | Smile at Death |

## Revision (same day): Herald of War instead of Smile at Death?

The user owns Herald of War and asked whether it should fill the slot instead. Price is not a factor either way (Scryfall $1.83, fetched 2026-12-06 17:27 UTC).

Text: `{3}{W}{W}` 3/3 Angel, flying. "Whenever this creature attacks, put a +1/+1 counter on it. Angel spells and Human spells you cast cost {1} less to cast for each +1/+1 counter on this creature."

**What's new since its three rejections (10-02, 10-28, 11-08):** each one rested partly on "the reducer category is already deep", and that list included Urza's Incubator. Without Incubator, the reducers are Starnheim Aspirant (−2), Herald's Horn (−1), Pearl Medallion (−1) and Giada's mana. That part of the case against it is genuinely weaker now. It is also a like-for-like replacement for Incubator's role, which Smile is not.

**What hasn't changed:**
- **Timing.** Incubator discounted every Angel from turn 3. Herald is a 5-drop, so its discount starts on turn 5 or later, after most of the curve is cast. With Giada plus two Angels it enters with 3 counters, so it can discount a lot at once, but only for whatever is left in hand.
- **It dies to removal.** A 5-mana creature whose value depends on surviving. The 10-28 review already said being targeted makes it worse, not better. Smile does the most in exactly the games where your creatures die.
- **Smile fills the thinner gap.** Recursion is 1 card (Emeria, the Sky Ruin). Reducers drop to 3 plus Giada, which is still more than Ashling-style decks run, with 37 lands and Land Tax.

**Verdict: Smile at Death keeps the slot. Herald of War: NO for now**, but this NO is narrower than before. If the goldfish check above comes back with 5–8 drops getting stuck in hand, Herald of War is the first card to re-review, cutting Kindred Judgment (7-mana, symmetric apart from the chosen type, and the finisher slot named on 12-01).

## Revision 2 (same day): Herald of War for Herald of the Host?

The user's idea: both cost {3}{W}{W}, and Herald of War always enters with Giada's counters, so its discount is live the moment it lands.

**Verdict: NO. Keep Herald of the Host.**

**The entry counters aren't an advantage over Host.** Herald of the Host is also an Angel, so it gets the same Giada counters as it enters. Both Heralds land as big fliers. The only difference is what each one *does*, and the 10-28 steel-man for Herald of War already counted the Giada counters ("Herald enters with 3 counters, so Angels cost 3 less right away").

**The discount is capped by generic mana.** "Cost {1} less" only removes generic mana, never {W}. Counting from `cards.json`, the deck's other Angels have this much generic mana:
- 3-drops: 1–2
- 4-drops: 1–2
- 5-drops: 3
- 6–7-drops: 4–5
- Avacyn: 5

Starnheim Aspirant already takes off 2 and Pearl Medallion 1. With either out, Herald of War's counters past the second or third do nothing for most of the deck. And the counters that Thune, Crusade and Lyra AoD keep adding grow the discount past the point where it can apply. Each counter is still +1/+1 on a flier, but Host's copies get those same Giada counters too.

**What you would give up.** Every attack with Herald of the Host makes two Angel tokens that *enter* (10-28 review). Each one gets Giada counters, triggers Cathars' Crusade (a counter on the whole team), gives 4 life from Bishop of Wings and toughness-worth from Righteous Valkyrie, and each gain triggers Thune, Lyra AoD and Exemplar again. That is the deck's main engine, multiplied every turn. Herald of War's attack trigger is one counter on itself. Host also has **vigilance**, so it is home to block after attacking, which matters for a player who gets targeted. It is also 4/4 against War's 3/3.

**Engine against mana.** Host turns a board into a winning board. War makes the rest of your hand cheaper on turn 5 or later. If mana does turn out short after Incubator leaves, the right cut for War is still Kindred Judgment (see revision 1), not an engine piece.
