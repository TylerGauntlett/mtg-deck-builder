# markov_chains — Susur Secundi, Void Altar (2026-12-10)

> **STALE LIST.** Moxfield returned HTTP 403 on sync. This review uses the last
> synced list (Moxfield updated **2026-12-07T04:41:38Z**). Any card named as a cut
> or as "already in the deck": confirm it is still in the deck.

**Verdict: NO.** It's a tapped land whose draw ceiling needs 12 power of tapped
creatures first. The deck already gets the same thing (sac a token, draw cards)
more cheaply from Skullclamp and Baron Bertram Graywater, and its card-draw
category is already about a dozen cards deep.

Deck context (`deck_meta.py show`): Edgar Markov · bracket 3 · $40/card cap ·
4-player casual pods, opponents rotate across 10+ decks. Vetoes: no early
infinite combo, no tutor-dependent win line.

## Verified text (Scryfall, fetched 2026-12-10 15:39 UTC)

> Land — Planet
> This land enters tapped.
> {T}: Add {B}.
> Station (Tap another creature you control: Put charge counters equal to its
> power on this Planet. Station only as a sorcery.)
> 12+ | {1}{B}, {T}, Pay 2 life, Sacrifice a creature: Draw cards equal to the
> sacrificed creature's power. Activate only as a sorcery.

Colour identity B, legal. No official rulings.

**Price:** $6.47 (foil $7.58), fetched 2026-12-10 15:39 UTC. This is under the cap,
and price played no part in the verdict. The answer is still no if the card is free.

## Steel-man

- **The engine survives wipes.** Charge counters sit on a land, so the engine
  outlives a board wipe, and so does a Farewell that exiles Skullclamp.
- **Pumped bodies draw a lot.** Lords stack on tokens: Captivating Vampire (+1/+1),
  Legion Lieutenant (+1/+1), Stromkirk Captain (+1/+1), Lord of Lineage (+2/+2),
  and Edgar Markov's attack trigger adds a +1/+1 counter to each Vampire. A token
  pumped to 3–4 power gives 3–4 cards for {1}{B} and 2 life.
- **Station can use new tokens.** Station taps another creature as a cost, not
  with {T}, so summoning-sick creatures should be able to pay it, the same way
  they can crew. This follows from the rules, not from an official ruling (there
  are none). Edgar's eminence tokens made that turn can feed it.
- **It fits the aristocrats plan.** It's also a sac outlet that feeds Blood Artist,
  Vein Ripper and Cruel Celebrant.
- **It costs a land slot, not a spell slot.** Its floor is a Swamp that enters
  tapped.

## Why the case fails

1. **Setup cost.** It needs 12 power of creatures tapped at sorcery speed before
   the ability works at all. With the deck's 1/1 tokens that's up to 12 tap
   actions. Each creature tapped for station can't attack that turn and can't
   block on opponents' turns. In the go-wide aggro mode, every creature tapped for
   station is an attacker you lose, so the station cost works directly against
   that plan.
2. **The deck already does this, cheaper and faster:**
   - **Skullclamp:** "Equipped creature gets +1/-1 … Whenever equipped creature
     dies, draw two cards. Equip {1}." A 1/1 token gives 2 cards for {1} with no
     setup. Susur matches that only by sacrificing a creature with 2+ power, at
     2 mana plus 2 life.
   - **Baron Bertram Graywater:** "{1}{B}, Sacrifice another creature or
     artifact: Draw a card." Same mana, works at instant speed, no setup.
   - **War Room** already fills the "card draw from a land slot" role, with no
     setup and no tapped land.
3. **The draw category is deep.** Draw and card-advantage sources in the synced
   list: Skullclamp, Necropotence, Black Market Connections, Welcoming Vampire,
   High-Society Hunter, Baron Bertram Graywater, Vampire Gourmand, Henrika
   Domnathi, Bloodline Recollector, Twilight Prophet, Idol of Oblivion, War
   Room. That's 12. Susur would be a 13th that only adds to a category the deck
   is already deep in. It doesn't multiply what the deck does.
4. **The sac outlet is the wrong kind.** It works only at sorcery speed, once per
   turn, so it can't save a creature from removal. Phyrexian Tower, Viscera Seer,
   Bartolomé del Presidio and Indulgent Aristocrat all can.
5. **Tapped-land cost.** The land review set a ceiling on unconditional tapped
   lands; Bojuka Bog and Path of Ancestry are already there. Replacing a Swamp
   with Susur also costs a basic Swamp, which Isolated Chapel, Dragonskull Summit
   and Smoldering Marsh check for.
6. **Big creatures aren't spare.** The creatures that would draw 5 (Bloodthirsty
   Conqueror, Vein Ripper) are the deck's bombs. Sacrificing one to draw cards is
   rarely right.

**Wipe resilience doesn't save it.** After a wipe the board is a few fresh 1/1s:
each sacrifice draws 1 card, and station can't add counters without creatures to
tap. War Room already gives post-wipe draw with no creature needed.

## Calibration

- EDHREC: overall rank 1671. Its top-commander list is led by Sephiroth,
  Xu-Ifit, Infinite Guideline Station and Dina, and Edgar Markov isn't among the
  15 shown.
- Commander Spellbook (`combos.py --add --near`): 0 new combos, 0 near. No veto
  issue.

## What would change this

The verdict doesn't rest on the deck's speed, so it holds even if games run
long. It would move if the deck lost Skullclamp **and** Baron Bertram Graywater,
so that no cheap "sac a token, draw" effect remained. Even then, a non-land
replacement would be the better first look.

No counter-proposal: card draw isn't a gap in this deck.
