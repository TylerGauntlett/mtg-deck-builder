# Loyal Tutor (2026-12-14): NO

**STALE SYNC.** Moxfield returned HTTP 403. The last sync is Moxfield updated **2026-12-07T04:41:38.987Z**. The user pasted the current list, so this review uses that list. It differs from the last sync as follows:

- **In the paste, not in the sync:** All-Out Assault, Bastion of Remembrance, Caretaker's Talent, Legion's Landing, Rebuff the Wicked, Sorin Markov.
- **In the sync, not in the 99:** Anowon the Ruin Sage, Clever Concealment, Shared Animosity. Bloodline Recollector, Herald's Horn and High-Society Hunter are now in the sideboard.

These changes are consistent with the 12-07 to 12-14 reviews. No cut is recommended here, so nothing depends on which list is current.

## Verified text (Scryfall, fetched 2026-12-14 04:02 UTC)

> **Loyal Tutor** `{W}` Instant
> Search your library for a planeswalker card, reveal it, then shuffle and put that card on top.

- Legal in Edgar's R/W/B identity.
- Not a Game Changer.
- No official rulings.

## What it can find

`card_facts.py` type lines show three planeswalkers in the 99:

| Target | Cost | What it does here |
|---|---|---|
| Elspeth, Storm Slayer | `{3}{W}{W}` | "twice that many of those tokens are created instead". This is the deck's only token doubler. The 11-02 review said the deck "has room for one". |
| Sorin Markov | `{3}{B}{B}{B}` | −3: "Target opponent's life total becomes 10". This is the leader-reset added today for High-Society Hunter. |
| Sorin, Imperious Bloodlord | `{2}{B}` | +1: sacrifice a Vampire to deal 3 damage and gain 3 life. −3: put a Vampire from hand onto the battlefield. |

The only other tutor in the list is **Forerunner of the Legion**. It searches for a Vampire card and puts it on top. Marsh Flats only finds lands.

## Steel-man

For one white mana, at instant speed, it acts as a second copy of whichever planeswalker the game needs:

- **Elspeth when you're going wide.** Edgar's eminence, Legion's Landing, Bloodline Keeper, Voice of Victory's mobilize and Elspeth's own +1 all make tokens, and she doubles every one of them. Duplicating a multiplier is the rubric's strongest kind of add.
- **Sorin Markov when someone is running away**, as in the reasoning from today's Sorin review.
- **Sorin, Imperious Bloodlord early.**

Forerunner can't find any of these, because none of them is a Vampire card.

Cast it at the end of an opponent's turn and you draw the planeswalker in your next draw step. Necropotence and Twilight Prophet also take the top card, so it works with them. Twilight Prophet would reveal Sorin Markov for a 6-point drain on each opponent.

The odds of all three targets still being in the library are good. Over the first 14 cards seen, you have about a 63% chance of not having drawn any of the three: 1 − (85·84·83)/(99·98·97).

`combos.py --add --near`: baseline 2 combos, **0 new**, 0 near. This clears both `meta.json` vetoes. It completes no combo, and it adds no win line that needs a tutor, because each target is a standalone card.

## Attack

1. **Loyal Tutor does nothing by itself.** It's only worth as much as the best planeswalker still in your library, and that's one of three cards. If Elspeth is already in your hand, on the battlefield or dead, it usually becomes a slow, card-short way to draw Sorin, Imperious Bloodlord. The deck's stated goal is "a string of individually useful cards", and a tutor with three targets is the opposite of that.
2. **It costs you a card.** You spend Loyal Tutor plus your next draw to get one chosen card. Forerunner is card-neutral because it leaves a 2/2 Vampire. Loyal Tutor leaves nothing.
3. **It's slow despite costing one mana.** The planeswalker arrives on your next draw, and then needs 5–6 more mana. "Elspeth, one card down and a turn later than whatever you'd otherwise have drawn" is weaker than it sounds when you're the one deciding the board.
4. **It isn't a Vampire.** You get no Edgar eminence token, no Path of Ancestry scry and no Voldaren Estate mana. The slot it takes could hold a Vampire spell that gives you all three.
5. **The card it has to beat is Forerunner of the Legion.** The 10-30 and 11-02 reviews put Forerunner at the bottom of the list. Every other low card was spared for a named job: Henrika, and the free sac outlet Grave Pact needs. Head to head:

| | Loyal Tutor | Forerunner of the Legion |
|---|---|---|
| Cost | **1, instant** | 3, creature |
| Targets | 3 planeswalkers | every Vampire card in the deck |
| What stays on the battlefield | nothing | 2/2 Vampire, plus +1/+1 to a creature whenever another Vampire enters |
| Eminence token | no | **yes** |
| Card economy | −1 | neutral |
| Can find Elspeth | **yes** | no |

Loyal Tutor wins on cost, speed and access to Elspeth. Forerunner wins on everything else. Forerunner also helps both of the deck's modes: it's a body for the go-wide plan and fodder for the aristocrats plan. Loyal Tutor helps neither until the planeswalker it finds lands. It doesn't beat the bottom card, so there is no cut for it.

**Verdict: NO.** It's a one-card-down search for three targets, and its whole case rests on finding Elspeth. That case is real but too narrow for a slot. The verdict stands even if the card were free.

## What would change it

- **More planeswalkers.** At five or six, it stops being a second Elspeth and becomes a flexible tutor.
- **Evidence that Elspeth landing decides most games.** If that's how your games go, the real fix is a **second token doubler** that does something by itself. The 09-03 review gave **Anointed Procession** an ADD IF, conditional on waiving the price cap. The cap is a price question kept separate from card quality, so it's recorded on its own line below.

## Prices (their own line)

- Loyal Tutor: **$0.72** (fetched 2026-12-14 04:02 UTC)
- Anointed Procession: **$60.26** (fetched 2026-12-14 04:03 UTC), over the $40 cap

Price was not a factor in the verdict.

## Sources

- **Moxfield:** 403. Last sync 2026-12-07T04:41:38.987Z. The list used here is the user's paste.
- **Scryfall `card_facts.py lookup`, 2026-12-14 04:02–04:03 UTC:** Loyal Tutor (with rulings), Sorin Markov, Sorin Imperious Bloodlord, Elspeth Storm Slayer, Forerunner of the Legion, Twilight Prophet, Edgar Markov, the five enchantments and instants from the paste, and Anointed Procession.
- **EDHREC `edhrec.py card "Loyal Tutor"`, 2026-12-14:**
  - Overall rank 7149.
  - Top commanders are planeswalker decks, led by Tam, the Possibility (65.4%) and Jace, Multiverse Architect (23.9%).
  - Edgar Markov is not among its listed commanders.
- **Commander Spellbook `combos.py --add "Loyal Tutor" --near`, 2026-12-14:** baseline 2, 0 new, 0 near.

---

## Follow-up: "Loyal Tutor for Sorin, Imperious Bloodlord, to put a Vampire from hand onto the battlefield for free" (still NO)

**This is a new axis, and part of it holds.** Earlier I called Sorin, Imperious Bloodlord "a slow, card-short way to draw" him once Elspeth is gone. That undersold him. His −3 lets you skip a creature's mana cost, which makes him a strong target in his own right.

**Verified (Scryfall 2026-12-14):**
- His −3 reads: "You may put a Vampire creature card from your hand onto the battlefield."
- He enters with 4 loyalty, so he can use the −3 the turn he lands.
- His official rulings don't cover the −3.

**Correction to the premise: this isn't instant speed.** Loyalty abilities can only be activated at sorcery speed, once per turn (Comprehensive Rules 606.3). That's a general rule, not something on the card. Only the Tutor half is an instant.

**What Sorin can put in from hand** (type lines, `cards.json` filtered to the pasted 99, mana value 4 or more):
- MV 6: Patron of the Vein, Vein Ripper
- MV 5: Bloodthirsty Conqueror, Carmen
- MV 4: Bloodline Keeper, Elenda, Twilight Prophet, Sanctum Seeker, Henrika, Edgar Charmed Groom, Bloodletter, Baron Bertram

Edgar Markov is MV 6 too, but he starts in the command zone, not your hand, so Sorin can't put him in.

### The best version of the line
1. Cast Loyal Tutor at the end of an opponent's turn 2.
2. Draw Sorin on turn 3.
3. Cast Sorin (3 mana) and use the −3 to put in Vein Ripper or Patron.

That's a 6-drop on turn 3, roughly 3 turns early, and Sorin may stay on the battlefield at 1 loyalty. It's a real tempo play.

### Why it still doesn't earn a slot
1. **The line needs three cards** (Tutor, Sorin, and a big Vampire already in hand), and the Tutor still costs a card. In the first 9 cards, the chance of holding one of the four 5–6 drops is about **32%**: 1 − (90·89·88·87)/(99·98·97·96). Using the −3 on a 4-drop saves 1 mana.
2. **Putting a creature onto the battlefield isn't casting it.** Edgar's eminence only triggers on "cast another Vampire spell", so the cheated Vampire makes no token. In this deck, casting a Vampire for full price comes with a bonus token that the cheat gives up.
3. **What it adds is small.** Sorin is already in the 99, so the cheat already happens whenever you draw him. Loyal Tutor only gives you a second chance at it, and only early, when you have a big Vampire in hand. It's mana savings once a game, if conditions line up. By the rubric's effect × frequency test, that's additive, not multiplicative.
4. **It still has to beat Forerunner of the Legion,** and this axis doesn't change that comparison. Forerunner can find the big Vampire that Sorin would put in. It gives you the eminence token and leaves a body behind.

Adding up the two targets: the Elspeth line was too narrow, and the Sorin cheat line is real but needs three specific cards. Together they still don't beat the cheapest card in the deck.

**Verdict: still NO.** It would move if the deck ran enough Sorin-style effects that put Vampires in from hand, so that finding Sorin is consistently worth a card. One planeswalker with that ability isn't enough.
