# Annie Joins Up (2026-12-10): ADD IF Molten Echoes isn't going in (cut Descendants' Fury), otherwise NO

**STALE SYNC.** Moxfield returned HTTP 403. The last sync is from Moxfield updated **2026-12-06T23:40:56.6Z**. **Confirm that Descendants' Fury and Primal Beyond are still in the deck, and that Molten Echoes isn't,** before you act on this.

Context: Ashling, the Limitless · bracket 2 (no Game Changers, no two-card infinites; 3+ card infinites are allowed) · no budget cap · unknown rotating pod.

## Verdict

- **If Molten Echoes isn't going in:** **ADD, cut Descendants' Fury.** It's an amplifier swapped for an amplifier, so the count stays at 11 as the 12-06 shape review requires. Annie is clearly the stronger card in that slot.
- **If Molten Echoes is going in (the 12-06 ADD, revision 2, which also cuts Descendants' Fury):** **NO.** Echoes gets that slot, and the only other open slot, Primal Beyond, belongs to protection for Ashling.

## Verified text (Scryfall, fetched 2026-12-10 20:35 UTC)

> **Annie Joins Up** `{1}{R}{G}{W}` Legendary Enchantment
> When Annie Joins Up enters, it deals 5 damage to target creature or planeswalker an opponent controls.
> If a triggered ability of a legendary creature you control triggers, that ability triggers an additional time.

Colour identity GRW, legal in the deck. Not a Game Changer. Rulings: the extra instance is a separate trigger with its own targets and choices, not a copy. Replacement effects and "as … enters" abilities are unaffected.

**Scope:**
- **Whose permanents:** only **legendary creatures you control**. Annie is not a creature, so she doesn't double her own enters trigger.
- **Turn:** any.
- **Targeted:** the enters trigger targets an opponent's creature or planeswalker.
- **Who chooses:** you.

## What it doubles in this list (verified text from `cards.json`)

| Legendary creature | Trigger doubled | Also doubled by Twinflame Travelers? |
|---|---|---|
| **Ashling, the Limitless** | "Whenever you sacrifice a nontoken Elemental, create a token that's a copy of it": **2 hasty copies per evoke** | yes ("another Elemental") |
| Omnath, Locus of Rage | landfall 5/5 Elemental; "Omnath deals 3 damage" per Elemental death | yes |
| Omnath, Locus of the Roil | enters damage; landfall counter/draw | yes |
| Ashling, Rekindled // Rimebound | loot; two mana | yes |
| Mass of Mysteries | myriad grant (two targets) | yes |
| Selvala, Heart of the Wilds | draw on bigger creature entering (symmetric) | **no**, not an Elemental |
| Jenova, Ancient Calamity | combat counters; Mutant death draw | **no**, not an Elemental |

Yarok's doubling only applies to triggers caused by a permanent entering, so it doesn't double Ashling's sacrifice trigger (see the 12-05 Panharmonicon review). The doublers stack: with Twinflame and Annie both out, Ashling triggers **three** times per sacrifice.

## Steel-man

1. **It doubles the commander's own engine.** Without it, each evoked Elemental gives one Ashling copy. With it, each gives two, so that's one more enters trigger per evoke. Yarok doubles each copy's enters trigger as well. With Yarok out, an evoked Shriekmaw gives 2 + 2 + 2 = 6 kills instead of 4. Each extra copy also dies at end step unless you pay to keep it, and with Omnath, Locus of Rage out that's another 3 damage, doubled again because Omnath is legendary.
2. **It's the only Ashling doubler that survives a creature wipe.** Twinflame Travelers is a 3/3 creature. Annie is an enchantment, so she's still there after Blasphemous Act or Time Wipe. In the deck's "Blasphemous Act + Omnath Rage" line (12-06 shape: overwhelming), she doubles Omnath's death damage on her own.
3. **It comes with removal.** 5 damage to a creature or planeswalker kills most threats at bracket 2.
4. **It's multiplicative.** The rubric's closing filter favours cards that multiply what the deck already does, and this one does.

## Attack

1. **Amplifiers are capped.** The 12-06 shape review: "Amplifiers are already 11 deep… Any new card whose only job is 'more triggers' or 'more copies' goes against the shape." Annie is an amplifier. So it can only come in **in kind**, for another amplifier, not into a free slot.
2. **It isn't an Elemental.** Ashling doesn't give it evoke and doesn't copy it. Urza's Incubator and Gathering Stone don't reduce its cost, and Celestial Reunion doesn't find it. In this deck that's a real cost: its enters trigger fires once, while the Elemental removal (Shriekmaw, Fury, Lamentation) fires two to four times.
3. **It doubles down on Ashling instead of protecting her.** Protection for Ashling is the deck's one open gap: 1 card (Malakir Rebirth), per the 12-06 shape review and both 12-07 reviews. When Ashling is removed, Annie only doubles the Omnaths, Selvala and Jenova. **Molten Echoes** ("Whenever a nontoken creature you control of the chosen type enters, create a token that's a copy…") keeps working without her, and it also copies hard casts, Living Death, Horde and Muldrotha casts, and Celestial Reunion hits.
4. **Pips.** {R}{G}{W}: white is the deck's thinnest colour (9 pips in the list). The 5-colour base handles it, but it's not a free cast on turn 4.

## Head to head for the Descendants' Fury slot

| | Annie Joins Up | Molten Echoes | Descendants' Fury |
|---|---|---|---|
| Extra triggers per evoke | +1 Ashling copy (3 total) | +1 Echoes copy (3 total) | 0 |
| Works without Ashling | barely (Omnaths, Selvala, Jenova) | **yes** | yes |
| Copies hard casts and reanimation | no | **yes** | — |
| Survives a creature wipe | yes | yes | yes |
| Removal attached | **5 damage** | no | no |
| Doubles Omnath Rage's death damage | **yes** | no (Echoes tokens are exiled, they don't die) | no |
| Combo | none (`combos.py`: 0 new, 0 near) | completes Horde + Jegantha + Echoes (3 cards, allowed) | none |

Both beat Descendants' Fury, which the 12-06 batch (revision 2) already judged cuttable in kind because Replicator answers its old defence. Echoes beats Annie for that slot because it doesn't depend on the commander the deck still can't protect. Annie's removal is a real edge but a one-shot one. If you've decided against Echoes, Annie is the better card in that slot.

## The other open slot: Primal Beyond

Not for this card. The 12-07 reviews put Primal Beyond's slot toward protection (**Heroic Intervention**, alternatively Lightning Greaves; neither reviewed yet). Putting a 12th amplifier there would break the shape cap and leave the gap open.

## Community check

- EDHREC: Annie Joins Up **isn't listed** on Ashling, the Limitless's page. Its homes are legend-matters commanders (Jodah, Toph, Aragorn, Rocco). For comparison on Ashling's page, Yarok is in 25,963/29,714 decks and Twinflame Travelers in 22,000/29,413. The community doubles Ashling through Twinflame, not Annie. That's expected, because Annie is off-tribe, but it means the case here rests on the analysis above, not on the community's numbers.
- Commander Spellbook (`combos.py --add --near`): baseline 0, 0 new, 0 near. No bracket issue. Tokens aren't "nontoken", so the extra copies can't loop.

## Price

$3.72 (Scryfall, 2026-12-10 20:35 UTC). Not a factor. Each half of the verdict would be the same if the card were free.

## What would change this

- **Molten Echoes:** whether you're putting it in decides which half of the verdict applies.
- **If protection for Ashling reaches 3+ cards,** "Annie only works when Ashling lives" carries less weight, and Annie would close the gap on Echoes.

## Sources

- Moxfield: 403. Last sync 2026-12-06T23:40:56.6Z.
- Scryfall `card_facts.py lookup`, 2026-12-10 20:35–20:36 UTC: Annie Joins Up (with rulings), Twinflame Travelers, Ashling, Omnath Locus of Rage, Descendants' Fury, Replicator, Collective Inferno, Mass of Mysteries, Selvala, Molten Echoes.
- EDHREC `annie-joins-up.json` and `ashling-the-limitless.json`, fetched 2026-12-10.
- Commander Spellbook via `combos.py`, 2026-12-10.
