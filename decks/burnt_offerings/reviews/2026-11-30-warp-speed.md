# Warp Speed: re-review

- Date: 2026-11-30. Price (Scryfall, fetched 2026-11-30 18:35 UTC): USD $0.34. EDHREC rank 20201.
- Asked because the deck runs many tapped lands. The earlier rejection
  (`2026-11-30-forty-card-batch.md`) was one line: "ramp/fixing, already 17 deep."

## Verdict: still NO, but the earlier reason was wrong

## What the card does (Scryfall)

{2}{G} Enchantment: "Lands you control enter untapped." When it enters, it puts a basic
land (or Planet) from your library into your hand. Strange new worlds costs
{7}{U}{U} and sacrifices it to draw two. That cost is {X} less, where X is the
number of differently named lands you control.
Ruling: lands put onto the battlefield tapped by an effect (Cultivate, Kodama's
Reach, Risen Reef) enter untapped. For lands that say they enter tapped, you choose
the order, so you can have them enter untapped.

## Correction

Warp Speed is not ramp. It puts no extra land onto the battlefield, so the
earlier review filed it in the wrong category. It is three things:
- a tempo card: it removes the tapped-land tax;
- a land tutor: the basic goes to your hand, which replaces the card;
- late card draw: the deck has 29 differently named lands, so in a long game the
  draw costs about {U}{U}.

## The tapped-land tax it removes (script count, current list)

- Always tapped (8): Frontier Bivouac, Jungle Shrine, Sandsteppe Citadel, Opulent
  Palace, Path of Ancestry, Mystic Monastery, Savage Lands, Malakir Mire.
  That becomes 9 with the Bala Ged swap.
- Tapped unless you pay life (5): Blood Crypt, Godless Shrine, Hallowed Fountain,
  Watery Grave, Fell Mire. Warp Speed saves that life.
- Tapped unless a condition is met (5): Flamekin Village, Primal Beyond, Sundown Pass,
  Stormcarved Coast, Sodden Verdure. Most of these are untapped by midgame anyway.
- Spells that put lands onto the battlefield tapped: Cultivate, Kodama's Reach, Risen Reef.

## Why it still doesn't make the cut

- It arrives on turn 3 at the earliest, after the first two land drops, which are
  the ones where a tapped land hurts most.
- After that, with 38 lands of which 8 or 9 always enter tapped, you draw about one
  land every 2.6 cards, so it untaps roughly one tapped land every three or four
  turns. Add the Cultivate and Kodama's Reach lands, and the total is about 1 to 3
  mana over a game, arriving in the midgame.
- On turn 3, Cultivate or Kodama's Reach puts a land onto the battlefield and one
  in your hand. Warp Speed puts only one in your hand. It catches up only after it
  has untapped two later lands.
- Warp Speed competes with the deck's other 3-drops: Ashling, Cultivate, Kodama's Reach, Chromatic Lantern and Faeburrow Elder.
- Cut candidates checked and kept:
  - Gardenize: evoke sacrifices count as deaths, so it is on-theme.
  - Timeless Lotus: it pays Ashling's {W}{U}{B}{R}{G}.
  - Fertile Ground: 2 mana, and it ramps every turn.

## What would change this

If games show tapped lands repeatedly costing the turn-4 or turn-5 play, the real
fix is the mana base itself. Replace always-tapped tri-lands with untapped duals.
`2026-11-30-mana-base.md` already called eight tapped lands "a lot for a deck that
wants Ashling on turn 3", but its swaps targeted the lands with mana restrictions, and of the
tapped lands only Raging Ravine. Carrying that work on to the tri-lands would be a new mana-base review. A card that offsets the tax still
costs a spell slot.
