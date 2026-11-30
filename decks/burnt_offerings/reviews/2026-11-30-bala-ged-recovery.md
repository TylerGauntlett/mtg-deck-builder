# Bala Ged Recovery // Bala Ged Sanctuary for a basic Forest

- Date: 2026-11-30
- Moxfield list last updated: 2026-11-30T17:19:23.777Z (sync succeeded, not stale)
- Price (Scryfall, fetched 2026-11-30 18:25 UTC): USD $6.58, foil $7.71
- EDHREC overall rank 318. Commander Spellbook: completes 0 new combos.

## Verdict: ADD, replacing one Forest (8 → 7)

## What the card does (Scryfall)

- **Bala Ged Recovery** {2}{G} Sorcery: "Return target card from your graveyard to your hand."
- **Bala Ged Sanctuary** Land: "This land enters tapped. {T}: Add {G}."
- Colour identity G, legal.

## Why this differs from the earlier NO

`2026-11-30-owned-lands.md` rejected Bala Ged Sanctuary as "not worth a fixing slot".
That verdict still holds against the *fixing* slots. This proposal is a different
trade: a basic Forest, the deck's surplus colour, which fixes nothing. The cut is
easier and the axis is new: the spell face as recursion for evoke.

## The case

- Ashling: "Elemental permanent spells you cast **from your hand** gain evoke {4}".
  Getting a card back *to hand* is what turns it on again. Getting it back to the
  battlefield or the library does not.
- An evoked nontoken Elemental ends up in the graveyard as a card, and its Ashling
  token goes at end step unless you pay WUBRG. Recovery returns that card, and
  recasting it for {4} gives two more ETBs (the original plus the copy).
- The deck has 36 Elementals or changelings (script count), so nearly any target works.
  The best ones are verified ETB Elementals such as Shriekmaw, Mulldrifter and Greenwarden of Murasa.
- Hand recursion already in the deck (verified text):
  - Greenwarden of Murasa: ETB and death, any card to hand. It is an Elemental too.
  - Graveshifter: ETB, **creature** card only, to hand.
  - Muldrotha: casts from the graveyard, so no evoke {4} (that is from hand only).
  - Cavalier of Thorns: puts a card on **top of library**, not in hand.
  - Malakir Rebirth: protects a creature from death and is not graveyard recursion.
  So there are two real hand-recursion pieces, both creatures. Recovery is a third,
  and it can also return noncreature cards (Swords, Path, a wrath, a land).

## The cost

- One untapped G source becomes a tapped one. The deck already runs about ten
  lands that always enter tapped. One more is a real but small cost, and Forest is
  the colour the deck can best spare.
- Basics go 16 → 15. Sodden Verdure needs two basics, so it is unaffected.
  Cultivate and Kodama's Reach still have 7 Forests and 15 basics to fetch.
- The land count stays at 38, because an MDFC is still a land drop.

## The limit

It costs 7 mana in total to get two more ETBs from one card. Greenwarden evoked
through Ashling does better. This is a flexible extra, not a new engine.

## Cut

1. **Forest** (one of 8). It is the surplus colour, has no text and fixes nothing.
2. Runner-ups rejected: an Island, Mountain, Plains or Swamp (only 2 of each, and
   those colours are the deck's fixing pressure). No nonland card should be cut for this.
