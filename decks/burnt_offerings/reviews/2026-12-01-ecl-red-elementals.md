# Five red Elementals: Explosive Prodigy, Ashling Rekindled, Squawkroaster, Kulrath Zealot, Soulbright Seeker

- Date: 2026-12-01. Moxfield last updated **2026-12-01T01:15:51.32Z** (100 cards, 37 lands + 3 MDFC land backs, avg non-land MV 4.14).
- Commander: Ashling, the Limitless. Bracket 2. No budget cap.
- Prices: Scryfall, fetched **2026-12-01 03:33 UTC** (Ashling, Rekindled refetched 03:35).
- All five are legal, inside WUBRG, and not Game Changers.
- Commander Spellbook: adding all five completes **0** combos and brings **0** within reach (baseline 0).
- Earlier verdicts: `2026-11-30-forty-card-batch.md` rejected Ashling, Rekindled ("ramp is already 17 pieces. Additive.") and Kulrath Zealot ("fine evoke-{4} bodies but additive").

## Verdicts

| Card | Verdict | Cut | EDHREC (Ashling decks) | Price |
|---|---|---|---|---|
| Ashling, Rekindled | **ADD** | Kodama's Reach | 26.2% (7,626/29,105) | $0.64 |
| Kulrath Zealot | **NO** | — | 1.9% (555/28,804) | $0.10 |
| Explosive Prodigy | **NO** | — | 1.7% (501/29,105) | $0.10 |
| Squawkroaster | **NO** | — | 0.4% (117/28,938) | $0.04 |
| Soulbright Seeker | **NO** | — | 2.4% (680/28,804) | $0.17 |

## Ashling, Rekindled: ADD, cut Kodama's Reach (reverses the 2026-11-30 NO)

Text: front "Whenever this creature enters or transforms into Ashling, Rekindled, you may discard a card. If you do, draw a card. At the beginning of your first main phase, you may pay {U}. If you do, transform Ashling." Back (Rimebound): "Whenever this creature transforms into Ashling, Rimebound and at the beginning of your first main phase, add two mana of any one color. Spend this mana only to cast spells with mana value 4 or greater." Flipping back costs {R}.

**Why the earlier NO was wrong.** It filed the card as "one more ramp piece" and rejected it on the count. That compared effect, not rate. Once you pay {U} one time, Rimebound adds **two** mana every turn for the rest of the game, from a 2-drop. Every other 2-mana ramp piece here makes one (Arcane Signet, Fellwar Stone), or makes two only for Elementals and needs to tap (Smokebraider, Flamebraider). So it isn't an extra ramp card on top of 17. It replaces a weaker one, and the ramp count stays at 17.

**The MV 4+ restriction barely binds here.** 38 of the deck's non-land spells have MV 4 or more. Ashling's evoke {4} is an alternative cost, and alternative costs don't change mana value, so Rimebound mana pays to evoke any of them. The spend window is the first main phase, which is when the deck evokes anyway.

**Three verified interactions:**
- **Twinflame Travelers**: "If a triggered ability of **another Elemental you control** triggers, it triggers an additional time." Rimebound is an Elemental Wizard, and its mana is a triggered ability. With Twinflame out it makes **four** mana a turn, and the loot on flipping back fires twice.
- **Ashling, the Limitless**: the MV 4+ mana pays evoke {4}. If the card is ever sacrificed (Descendants' Fury, the Ashling copy rules), the token copy keeps the face it was copied from (ruling) and enters again.
- **Risen Reef**: "Whenever this creature or another Elemental you control enters", so casting it on turn 2 is also a look at the top card.

**Curve.** Turn 2 Rekindled with a loot, turn 3 Ashling, turn 4 pay {U} and evoke with 3 lands + 2. Kodama's Reach is a 3-drop that competes with Ashling on turn 3, which the warp-speed review already noted.

**Costs, stated plainly:**
- It can't help cast Ashling. She is MV 3, and the commander tax doesn't change MV. It also can't pay the {W}{U}{B}{R}{G} keep cost, which is paid at end step.
- It's a 1/3 creature, so it dies to wipes, including the deck's own Blasphemous Act and Time Wipe. Reach's land is permanent.
- Flipping needs {U} once. The deck has 18 U pips and its fixing, so that is not a real constraint.
- It's legendary, but its name is different from the commander, so the legend rule doesn't apply.

**Cut: Kodama's Reach.** It is one of two identical cards (Cultivate). It gives +1 land once, at 3 mana, on the turn the deck wants Ashling. It was already the named runner-up cut in `2026-11-30-reconsider-three-cuts.md` ("ramp is 17 deep").
Runners-up:
- **Cultivate**: it is the same card, so cutting it instead is fine.
- **Springleaf Parade**: spared for now. It costs X+GG, and its changeling tokens are Elementals that tap for any colour.
- **Selvala**: spared. Her symmetric draw is a cost, but her X mana scales with the deck's big bodies.

Land-based ramp goes from Cultivate + Reach to Cultivate alone (Cavalier of Thorns and Risen Reef still put lands out). That is the real risk of this swap: one more mana piece now dies to a wipe.

Price is not part of this reasoning; the verdict would be the same if the card were free.

## Kulrath Zealot: NO (earlier verdict stands)

Text: 6/5 for {5}{R}. "When this creature enters, exile the top card of your library. Until the end of your next turn, you may play that card." Basic landcycling {1}{R}.

**The best case for it:** Ashling's evoke {4} gives two impulse draws plus a hasty 6/5 for a turn, and landcycling makes it a land in a weak opening hand. No card in the deck has landcycling.

**Why it still fails:**
- Impulse draw needs mana in the next turn to cast the exiled cards, and this deck spends every turn's mana on its next evoke plus WUBRG. Mulldrifter, Shinestriker and Wistfulness put cards **in hand**, where they keep. Kulrath's cards expire.
- Card-advantage generators are already deep: Mulldrifter, Shinestriker, Slithermuse, Wistfulness, Subterfuge, Greenwarden, Graveshifter, plus Jenova and Garruk's Uprising.
- Landcycling is a real point the 11-30 review missed. But mana is the deepest category (37 lands, 3 MDFCs, 17 ramp pieces), so smoothing land draws isn't a gap.

## Explosive Prodigy: NO

Text: {1}{R} 1/1. "Vivid — When this creature enters, it deals X damage to target creature an opponent controls, where X is the number of colors among permanents you control."

- When you cast it on turn 2 X is about 1, because the Prodigy is red and lands are colourless. It only reaches 3 to 4 once several coloured permanents are out. Evoked through Ashling it deals two hits of X.
- The deck already does this better. Shriekmaw: native evoke {1}{B}, and with the Ashling copy that's two unconditional destroys. Fury: free evoke, 4 damage split, twice. Lamentation: destroy twice.
- Targeted creature removal is already 7 deep (Path, Swords, Reality Shift, Fell the Profane, Shriekmaw, Fury, Lamentation), plus damage from Omnath, Locus of the Roil and Omnath, Locus of Rage. Prodigy is weaker than all seven.

## Squawkroaster: NO

Text: {3}{R} */4, double strike. Its power equals the number of colours among permanents you control.

- It has no enters or leaves trigger, so evoking it through Ashling gives you nothing except one hasty double-striking token for a turn. It is a beater in a deck whose 24 generators each give you value when they enter. Every card it could replace does more on entry.

## Soulbright Seeker: NO

Text: {R} 2/1. Behold an Elemental or pay {2}. "{R}: Target creature you control gains trample until end of turn. If this is the third time this ability has resolved this turn, add {R}{R}{R}{R}."

- You spend {R}{R}{R} to get {R}{R}{R}{R}: net +1 red mana, once per turn. Trample is already given by Garruk's Uprising and Jubilation. Its MV of 1 does nothing with Ashling's evoke.

## Unsure

- How often Rekindled survives to the turn after you flip it. In a pod that wipes often it is just a 2-mana looter. If so, put Kodama's Reach back.
