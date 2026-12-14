# Sorin Markov (2026-12-14): NO

**STALE SYNC.** Moxfield returned HTTP 403. This uses the last sync, Moxfield updated **2026-12-07T04:41:38.987Z**. No cut is named, so nothing here depends on the list being current.

## Verified text (Scryfall, fetched 2026-12-14 01:54 UTC)

> **Sorin Markov** `{3}{B}{B}{B}` Legendary Planeswalker — Sorin, loyalty 4
> +2: Sorin Markov deals 2 damage to any target and you gain 2 life.
> −3: Target opponent's life total becomes 10.
> −7: You control target player during that player's next turn.

Legal here (mono-B in Edgar's R/W/B). Not a Game Changer. **$8.52** (foil $38.49), under the $40 cap. Price isn't a factor in the verdict.

Official ruling on the −3: "the player gains or loses the appropriate amount of life … Other cards that interact with life gain or life loss will interact with this effect accordingly." So the −3 is **life loss**, and the deck's life-loss cards see it.

## Steel-man

The −3 is the whole case. Sorin enters with 4 loyalty, so you can use it the turn he lands.

- **With Bloodletter of Aclazotz** ("If an opponent would lose life during your turn, they lose twice that much life instead"): an opponent at L life loses 2×(L−10). That kills anyone at **20 or more**. Someone at 40 would lose 60.
- **With Bloodthirsty Conqueror** ("Whenever an opponent loses life, you gain that much life"): you gain whatever they lost. Usually 20–30.
- **Without either**, it's still a 20–30 point hit to one player, about an alpha strike's worth, delivered at sorcery speed and around blockers.
- The +2 is a repeatable ping that can kill x/2 creatures, and it climbs toward a −7 in a game where nobody attacks Sorin.
- **Combos:** `combos.py --add --near`: baseline 2 combos, **0 new**, 1 near (Hidetsugu's Second Rite, which isn't in the deck).

## Attack

1. **It hits one opponent out of three.** The deck closes by draining *every* opponent at once. Its combos already do that: Bloodthirsty Conqueror + Vito, Thorn of the Dusk Rose, and Bloodthirsty Conqueror + Marauding Blight-Priest, both infinite. So do the wide death and ETB drains. The −3 takes one player to 10 and doesn't touch the other two. At 6 mana it uses most of a turn to do a third of the job.
2. **The kill needs a specific second card.** Bloodletter is a single creature, and Sorin needs it on the battlefield on *your* turn. Without it, the −3 leaves Sorin at 1 loyalty, facing two untouched opponents, and he usually dies the next turn. The deck already has a 2-card kill that wins against everyone: Conqueror + Vito. Sorin + Bloodletter is a 2-card kill against one player.
3. **It loses value as the game goes on, whatever the pod's speed.** "Becomes 10" is worth L−10. At 6 mana, opponents have usually taken damage already. At 18 life the −3 is worth 8, or 16 with Bloodletter, which no longer kills. This doesn't rest on the deck being fast. In long games opponents are lower by the time Sorin comes down, which makes the −3 *worse*. The +2 ping is too small to justify a 6-drop in a grind game. The verdict holds under either premise, so it doesn't depend on `meta.json`'s speed line.
4. **The +2 is an additive effect in a category the deck already fills.** It's 2 damage plus 2 life per turn. The deck already has Sorin, Imperious Bloodlord at 3 mana, whose +1 sac mode does 3 damage and gains 3 life, and the deck is deep in drain.
5. **It doesn't bridge the deck's two modes.** It doesn't make tokens, doesn't cause deaths and doesn't grow the board. It doesn't help the go-wide plan or the aristocrats plan. It's a standalone burn spell.
6. **Curve cost.** Nonland 6-drops in the 99 are Patron of the Vein and Vein Ripper. Sorin would be the third, and a `BBB` 6-drop. The 5–6 band already holds nine cards counting Edgar. To make the list, Sorin would have to beat one of them, and every one of them affects the whole table or the whole board.

**Verdict: NO.** It's a one-opponent finisher whose kill depends on Bloodletter, in a deck that already has two infinite drains against everyone. The rejection doesn't depend on price, and it would stand if the card were free.

**What would change it:** a pod where one opponent regularly runs away with the game, so that "set that player to 10" is the play you need most turns. That's a meta-tuning argument, which `meta.json` says not to make for this pod.

## EDHREC

Sorin Markov appears in 7.4% of Edgar Markov decks (4001/53795) and in 21.1% of Vito decks. That's a niche pick for this commander, and it matches the verdict.

## Sources

- Moxfield: 403. Last sync 2026-12-07T04:41:38.987Z.
- Scryfall `card_facts.py lookup`, 2026-12-14 01:54–01:55 UTC: Sorin Markov (with rulings), Bloodletter of Aclazotz, Vito, Bloodthirsty Conqueror, Marauding Blight-Priest, Sorin, Imperious Bloodlord.
- EDHREC `edhrec.py card "Sorin Markov"`, 2026-12-14.
- Commander Spellbook via `combos.py --add "Sorin Markov" --near`, 2026-12-14: baseline 2, 0 new, 1 near.

---

## Follow-up: "as a replacement for High-Society Hunter" (still NO)

The user named a cut, which is new information. It answers attack point 6 ("there's no room at the top of the curve") and nothing else. Hunter is a fair card to name. It was third runner-up for the cut on 12-07 ("draws on nontoken deaths, and is part of the 13-card draw category"). So the question is now only Sorin vs. Hunter, head to head.

> **High-Society Hunter** `{3}{B}{B}` Creature — Vampire Noble 5/3 (Scryfall 2026-12-14 02:04 UTC)
> Flying. Whenever this creature attacks, you may sacrifice another creature. If you do, put a +1/+1 counter on this creature. Whenever another nontoken creature dies, draw a card.

Scope check: the draw trigger is "another **nontoken** creature", and it has no "you control". So it also draws when an **opponent's** nontoken creatures die. **Olivia's Wrath** ("Each non-Vampire creature gets -X/-X…") with Hunter out draws a card for each nontoken non-Vampire creature it kills, on any side of the table.

| | Sorin Markov | High-Society Hunter |
|---|---|---|
| Cost | 6, `BBB` | 5, `BB` |
| Vampire spell? | **No.** No Edgar eminence token, and Voldaren Estate's coloured mana can't pay for it | **Yes.** Eminence token, and Estate mana can pay |
| Card advantage | none | a card for each nontoken creature that dies, any player's; the draw category goes from 13 to 12 if it leaves |
| Sac outlet | no | yes, on attack |
| Aggro mode | none (the −3 is reach against one player) | 5-power evasive attacker that grows from Edgar's attack trigger and its own sacrifice |
| Aristocrats mode | none | turns deaths into cards, supplies a death |
| Survives a creature wipe | **yes** | no (but draws off everything that dies with it, when it dies at the same time, per its ruling) |
| Kill line | −3 + Bloodletter on your turn kills one opponent at ≥ 20 | none |

Sorin wins two rows: it survives wipes, and it has the one-opponent kill with Bloodletter. Hunter wins on cost, on tribal payoffs, on card draw, and by serving **both** of the deck's modes. Sorin serves neither. Swapping them takes a creature that bridges the two plans and turns it into a one-opponent burn spell. Attack points 1–3 above are about Sorin himself, and a named cut doesn't touch them.

**Verdict: still NO.** If Hunter is underperforming in your games, cutting it is a reasonable call. But fill the slot with a card that beats Hunter on the rows above, not one that loses most of them.

Price, on its own line: Sorin Markov $8.52 (2026-12-14 01:54 UTC), High-Society Hunter $0.35 (2026-12-14 02:04 UTC). Price isn't a factor.

Extra sources: `card_facts.py lookup` 2026-12-14 02:04 UTC: High-Society Hunter (with rulings), Edgar Markov, Herald's Horn, Voldaren Estate, Olivia's Wrath.
