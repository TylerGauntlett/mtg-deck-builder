# burnt_offerings: Prismatic Undercurrents

- Date: 2026-11-30
- Moxfield list last updated 2026-11-30T17:19:23.777Z (synced this session; 100 cards, 38 lands)
- Price (Scryfall, fetched 2026-11-30 17:21 UTC): USD $0.27, foil $0.39
- EDHREC: 3.5% of Ashling, the Limitless decks (1013/28804)
- Commander Spellbook: completes 0 new combos (baseline 0)

## Verdict: NO

It's a 4-mana land-ramp enchantment. Ashling can't copy it. The deck's ramp is already 17 pieces deep, and this one is slower than the ramp it would replace.

## Verified text

> {3}{G} Enchantment. Vivid: When this enchantment enters, search your library for up to X basic land cards, where X is the number of colors among permanents you control. Reveal those cards, put them into your hand, then shuffle. You may play an additional land on each of your turns.

Ruling: X is counted once, when the ability resolves. Lands are colorless.

## Best case

It does two jobs at once: it puts lands in your hand and gives you an extra land drop to play them. That makes it a repeatable source of landfall. The deck has three verified landfall payoffs:
- Omnath, Locus of Rage: "Whenever a land you control enters, create a 5/5 ... Elemental".
- Avenger of Zendikar: +1/+1 counters on its Plants.
- Omnath, Locus of the Roil: a counter on an Elemental, plus a card once you control 8 lands.

Muldrotha's "play a land ... from your graveyard" also gets more use with an extra land drop.

## Why it fails

- **It doesn't work with the commander.** It's an enchantment, not an Elemental. Ashling's evoke {4} and copy-on-sacrifice don't apply to it. The meta.json preference (on-theme Elementals that Ashling copies) counts against it.
- **The ramp would be redundant.** The deck runs 17 ramp pieces, the count verified in the 2026-11-30 forty-card review. That review turned down Ashling, Rekindled, Tender Wildguide and four other ramp cards with the reason "additive, ramp already 17 deep". Adding this one would contradict that call.
- **It's slow.** Compare effect × frequency × duration: Cultivate and Kodama's Reach cost 3 and put a land onto the battlefield right away. Undercurrents costs 4 and gives no mana on the turn you cast it. At best it matches them a turn later. After that, it only keeps ramping while you have lands in hand to play. The turn you spend 4 mana on it is also the 4 mana you could have spent evoking an Elemental, which is the deck's main play.
- **X will be small.** Colors are counted among *permanents*, not lands. Evoked Elementals leave the battlefield right away, and the mana rocks are colorless. On turn 4 you'll often control Ashling plus a green enchantment or creature, so X is 2–3. That's Kodama's Reach for one more mana and without the land on the battlefield.
- **There aren't many payoffs.** Three landfall cards plus Muldrotha is well short of the roughly one-third of the deck that a support card needs.
- **The community agrees.** 3.5% inclusion. Nothing about this deck explains why it should be higher here.

Would the verdict hold if the card were free? Yes. Price played no part in it.

## Counter-proposal

None. Ramp is the deck's deepest category, so there's no gap for this card to fill. If you want to push the landfall angle, that's a separate question. It would need more payoffs than the current three, not another enabler.
