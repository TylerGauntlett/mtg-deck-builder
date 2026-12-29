# Bracket 3 to 4: combo and tutor package (2026-12-29)

**Adds: 6 of 7 ADD. Farewell NO, with Diabolic Intent proposed instead. Seven cuts named.**

List: pasted by the user in chat on 2026-12-29 (100 cards). Moxfield returned HTTP 403, so `cards.json` is still the 2026-12-07T04:41:38.987Z sync and differs from the real list by six cards. All counts below use the pasted list. `meta.json` still says bracket 3; it changes only if the user confirms the move.

## The bracket rules changed on 2026-12-14

Source: Wizards, "Commander Brackets Beta Update, December 14, 2026".

| | Bracket 3 | Bracket 4 |
|---|---|---|
| Two-card combos | "No two-card combos" (the "before turn six" wording is gone) | "fully allowed" |
| Game Changers | up to 3, none of them fast mana | **up to 6**, at most 3 fast mana |
| Expected setup | around seven turns | around five turns |

- **Vito or Blight-Priest alone makes this a bracket 4 deck.** Either one is a two-card combo with Bloodthirsty Conqueror, already in the list. The `meta.json` note that late-game loops are fine at bracket 3 no longer matches the rules.
- Today's list runs 2 Game Changers (Necropotence, Teferi's Protection) and Commander Spellbook finds **0** combos in it. Spellbook does not list Sorin Markov + Bloodletter, a two-card kill on one opponent (see the follow-up), so whether today's list fits the new bracket 3 wording is arguable.
- The proposed list runs **5 of 6**. With Farewell it would be 6 of 6.

## Constraints this overrides

`meta.json` vetoes early infinites and tutor-dependent win lines. The user is asking to change that, so the vetoes are not applied here. The 08-30 review rejected Exquisite Blood but said the verdict flips if the deck moves to bracket 4 to win by combo. This is that change.

## The combo (Commander Spellbook)

Any card from one column plus any from the other. All four pairs are confirmed.

| "You gain life" to loss | "Opponent loses life" to gain |
|---|---|
| Vito (3) | Bloodthirsty Conqueror (5), already in |
| Marauding Blight-Priest (3) | Exquisite Blood (5) |

It needs one life gain or loss to start. Blood Artist, Sanctum Seeker and either +1 of Sorin, Imperious Bloodlord can all provide it. Existing cards that help:

- **Sorin, Imperious Bloodlord** (3 mana, loyalty 4): "−3: You may put a Vampire creature card from your hand onto the battlefield." Conqueror the turn Sorin lands, Vito or Blight-Priest the next turn.
- **Voice of Victory**: "Your opponents can't cast spells during your turn." Protects the combo turn from spells.
- **Forerunner of the Legion**: finds Vito, Blight-Priest or Conqueror. **It was a past cut candidate; it is now a keep.** It cannot find Exquisite Blood.

Chance of having seen both halves, counting tutors (simulation, 400,000 draws per cell; ignores mana, mulligans and extra draw):

| Build | 10 cards | 12 cards | 15 cards |
|---|---|---|---|
| Vito + Blight-Priest only | 4% | 6% | 9% |
| The user's seven | 14% | 19% | 27% |
| Diabolic Intent for Farewell | 17% | 24% | 33% |
| Same, but Forerunner cut | 14% | 18% | 26% |

## Verdicts on the adds

| Card | Verdict | Reason |
|---|---|---|
| Vito | **ADD** | Combo half, a Vampire, and turns every drain's life gain into damage without the combo. 83% of optimized Edgar lists |
| Marauding Blight-Priest | **ADD** | Second copy of that half, and hits each opponent |
| Exquisite Blood | **ADD** | Second copy of the Conqueror half, which had no backup. Still does nothing by itself |
| Demonic Tutor | **ADD** | Any half, to hand |
| Vampiric Tutor | **ADD** | Any half, at instant speed. With Necropotence out there is no draw step, so the card costs 1 life and arrives at your end step |
| Smothering Tithe | **ADD**, the weakest of the six | See below |
| Farewell | **NO** | See below |

**Smothering Tithe reverses the 2026-09-03 NO.** That review found one token payoff (Mirkwood Bats) and no need for more mana. The list now has five cards that use Treasure tokens: Caretaker's Talent and Idol of Oblivion draw, Baron Bertram makes a Vampire, Mirkwood Bats drains on creation and on sacrifice, Elspeth doubles them. An 8-mana combo plus tutor costs also wants the mana. If a slot is needed, this is the first add to drop.

**Farewell: NO.** The deck wins with creatures, enchantments and artifacts, and Farewell exiles whole types. The creature mode takes your own Vampires, including Conqueror, Vito and Blight-Priest. The enchantment mode takes Exquisite Blood, Necropotence, Black Market Connections, Grave Pact and Smothering Tithe. Exile also gives no death triggers and skips Takenuma and Carmen recursion. Olivia's Wrath is already a one-sided creature wipe for one mana less. Farewell is in 10% of optimized Edgar lists; Olivia's Wrath is in 50%. The NO does not depend on price.

**Counter-proposal: Diabolic Intent** `{1}{B}`: "sacrifice a creature. Search your library for a card, put that card into your hand". Eminence tokens pay the cost, and the sacrifice triggers Blood Artist, Cruel Celebrant, Bastion and Grave Pact. Not a Game Changer. 36% of optimized Edgar lists. $16.92.

## Cuts, in order

Test: does it help assemble, protect or survive to the combo within about five turns?

| # | Cut | MV | Why it is a bad bracket 4 fit |
|---|---|---|---|
| 1 | Anowon, the Ruin Sage | 5 | Does nothing until your next upkeep, then the opponent picks their worst creature |
| 2, **moved to last** (see follow-up) | Sorin Markov | 6 | With Bloodletter, kills one opponent at 20+ life for 10 mana total; the drain combo beats all three for 8. Not a Vampire |
| 3 | High-Society Hunter | 5 | Draws only on nontoken deaths, and most deaths here are tokens |
| 4 | Patron of the Vein | 6 | One removal spell and slow counters at the top of the curve |
| 5 | Ghostly Prison | 3 | Taxes attackers only; does nothing against combo decks |
| 6 | All-Out Assault | 5 | Combat-only and needs a board. No longer the main way to win |
| 7 | Blade of the Bloodchief | 1 | Cheap, but only makes one creature bigger. Finds and protects nothing |

If only six cards go in (no Diabolic Intent), keep Blade.

**Runners-up, spared:**

- **New Blood, Oubliette**: slow removal, but Patron is already leaving. First to upgrade later.
- **Vampire Gourmand**: slow draw, but a 2-mana Vampire with a sacrifice outlet.
- **Impact Tremors**: 2 mana, and any creature entering can start the loop once Conqueror or Exquisite Blood is out.
- **Carmen**: her life gain starts the loop, and she returns dead combo pieces.
- **Olivia's Wrath**: the only wipe.
- **Elspeth**: doubles eminence and Treasure tokens.
- **Vein Ripper**: a drain on every death, and Sorin can put it in for 3 mana.

## After (6 adds + Diabolic Intent, 7 cuts)

| | Before | After |
|---|---|---|
| Cards / lands | 100 / 34 + Malakir Mire | unchanged |
| Average nonland MV | 2.95 | 2.78 |
| Nonland cards at MV 5+ (in the 99) | 10 | 6 |
| Vampire creatures (in the 99) | 32 | 31 |
| Two-card combos that beat the table (Spellbook) | 0 | 4 |
| Any-card tutors | 0 | 3 (+ Forerunner for Vampires) |
| Game Changers | 2 | 5 of 6 |

**Still thin for bracket 4:** cheap ways to stop someone else's win. The list has Rebuff the Wicked and Voice of Victory, plus creature and permanent removal. Silence ($11.46) or Grand Abolisher ($18.55) are the next cards to evaluate; neither is a Game Changer. For the sixth Game Changer slot, Enlightened Tutor ($41.02) finds Exquisite Blood. None of these three had a full review.

**Not tested:** how fast the deck actually wins. Goldfish it and note the turn the combo is ready; around turn 5 to 7 fits the bracket.

## Prices (separate from the verdicts)

Scryfall, 2026-12-29 13:37-13:38 UTC. The cap is $40 per card; three adds are over it even in their cheapest printing.

| Card | Default printing | Cheapest printing |
|---|---|---|
| Exquisite Blood | $47.82 | **$41.28** (JMP) |
| Vampiric Tutor | $53.72 | **$50.81** (DMR) |
| Smothering Tithe | $62.66 | **$56.60** (PRNA) |
| Demonic Tutor | $70.64 | $11.77 (SOS) |
| Vito | $11.21 | |
| Marauding Blight-Priest | $0.34 | |
| Diabolic Intent | $16.92 | |
| Farewell | $5.76 | |

## Data

- EDHREC all Edgar decks (n = 54,558): Vito 64.4%, Exquisite Blood 50.7%, Demonic Tutor 29.2%, Vampiric Tutor 29.2%, Blight-Priest 28.5%, Smothering Tithe 22.9%, Diabolic Intent 22.9%, Farewell 8.4%.
- EDHREC `edgar-markov/optimized`: Vito 83%, Conqueror 73%, Exquisite Blood 72%, Vampiric Tutor 54%, Demonic Tutor 53%, Smothering Tithe 39%, Blight-Priest 36%, Diabolic Intent 36%, Farewell 10%.
- Game Changer flags: live Scryfall lookup of every card in the pasted list and every add.

---

## Follow-up: "Sorin Markov is a combo piece with Bloodletter"

**Correct, and the cut table above originally left it out.** The 12-14 Sorin review had already worked it out. Sorin's -3 sets a life total to 10, which counts as life loss. Bloodletter: "If an opponent would lose life during your turn, they lose twice that much life instead." An opponent at L loses 2 x (L - 10), which kills at **L = 20 or more**, including exactly 20. At 19 they survive on 1.

What moves:

- **Sorin goes from second cut to last cut.** The new tutors find either half, so with Bloodletter out a tutor can become a kill on the most dangerous player.
- It is a backup that shares no pieces with the drain combo, so losing Conqueror or Vito does not stop it. Sorin's +2 can also start the drain loop.

What does not move: **still a cut, now a close one.** It costs 10 mana (4 + 6) and removes one opponent; the drain pairs cost 8 and beat all three. A tutor that could complete either should complete the drain pair. It also stops killing once a player is under 20.

**To keep Sorin, leave out Smothering Tithe**, already named as the first add to drop. That gives 4 of 6 Game Changers and an average nonland MV of 2.82.
