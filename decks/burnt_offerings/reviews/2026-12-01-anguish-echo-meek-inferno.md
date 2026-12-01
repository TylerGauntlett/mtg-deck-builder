# Ajani's Anguish, Identity Echo, Meek Attack, Collective Inferno

- Date: 2026-12-01. Moxfield last updated **2026-12-01T03:44:03.047Z** (100 cards, 90 distinct). That sync shows Ashling, Rekindled in and **Cultivate out**, so the Rekindled swap was made against Cultivate, not Kodama's Reach.
- Commander: Ashling, the Limitless. Bracket 2. No budget cap.
- "Akani's Anguish" was resolved by Scryfall to **Ajani's Anguish**.
- Prices: Scryfall, fetched **2026-12-01 03:51 UTC**.
- All four are legal, mono-red (inside WUBRG), and not Game Changers.
- Commander Spellbook: adding all four completes **0** combos and brings **0** within reach (baseline 0).
- EDHREC (Ashling, the Limitless decks): Collective Inferno 9.3% (2,715/29,067), Identity Echo 0.5% (29/6,331), Meek Attack 0.3% (87/29,105). Ajani's Anguish: the EDHREC card page returned HTTP 403, so there is no figure. None of the four is on Ashling's commander page.

## Verdicts

| Card | Verdict | Cut | Price |
|---|---|---|---|
| Collective Inferno | **ADD** | Kodama's Reach | $1.20 |
| Identity Echo | **NO** | — | $0.34 |
| Meek Attack | **NO** | — | $0.31 |
| Ajani's Anguish | **NO** | — | $1.41 |

## Collective Inferno: ADD, cut Kodama's Reach

Text: {3}{R}{R} enchantment. "Convoke. As this enchantment enters, choose a creature type. Double all damage that sources you control of the chosen type would deal."

**Name Elemental.** It then doubles three separate things the deck already does:

1. **Combat damage from the hasty Ashling tokens.** This deck's attackers are mostly these tokens. Examples: an evoked Fury token is a 3/3 with double strike, which deals 12 instead of 6. An Impulsivity token (7/5) deals 14. A Belonging token (6/6) deals 12. Encore copies of the five Incarnations are Elemental tokens too, and so are Mass of Mysteries' myriad copies and Omnath, Locus of Rage's 5/5s.
2. **Omnath, Locus of Rage**: "Whenever Omnath or another Elemental you control dies, Omnath deals 3 damage to any target." Each Ashling evoke kills two Elementals (the original, then the token at end step), so it deals 6 damage per evoke without Inferno and **12** with it. Omnath is an Elemental, so its damage counts.
3. **Removal damage.** Omnath, Locus of the Roil: "deals damage to any target equal to the number of Elementals you control", and Ashling makes this happen twice. Fury: "4 damage divided as you choose among any number of target creatures and/or planeswalkers", which becomes 8, also twice.

**It works in both of the deck's modes.** In the attack mode it doubles token combat damage. In the grind mode it doubles the Omnath pings and the removal, which happen whether or not anything connects. The deck has had few finishers since Elemental Spectacle was cut. The 2026-12-01 Mind into Matter review called Return of the Wildspeaker "one of the deck's few finishers." Inferno is a permanent finisher. Unlike Wildspeaker, it stays on the battlefield.

**Convoke helps.** The Ashling tokens, changelings (Belonging, Springleaf Parade), Avenger's Plants and Vernal Sovereign's tokens can each tap to pay {1}. The red tokens can also pay {R}.

**Costs, stated plainly:**
- It does nothing by itself and has no enters effect. It isn't an Elemental, so Ashling can't evoke or copy it.
- **Shimmercreep and similar effects are not doubled.** Shimmercreep says "loses X life", which is life loss, not damage.
- The combat half depends on the tokens connecting. The 2026-11-30 three-cuts review already flagged that as unverified for this pod. If opponents usually keep blockers back, half of this card's value is the Omnath and removal damage.
- MV 5 competes with evoke {4}.

**Cut: Kodama's Reach.** It has been the named next cut in four earlier reviews (three-cuts, ghost/Omni-Changeling, white board wipes, ECL red Elementals), every time because "ramp is 17 deep". Earlier reviews spared it only for that count, never for an interaction. **The real risk is bigger than before:** Cultivate is already gone, so this removes the deck's last land-search spell. Land ramp would then come only from Cavalier of Thorns, Risen Reef and Celestial Reunion. Ramp drops from 17 to 16.

**Runner-up cut: Abundant Growth.** It fixes colour without adding mana, and Chromatic Lantern, Arcane Signet and Fellwar Stone also fix. It is spared only because it costs 1 and replaces itself. **Not used: Return of the Wildspeaker.** Cutting it would swap one finisher for another, which defeats the point of this add.

Price is not part of this reasoning; the verdict would be the same if the card were free.

## Identity Echo: NO

Text: {2}{R} enchantment. "{3}{R}: Exile target creature or planeswalker you control. Reveal cards from the top of your library until you reveal a creature or planeswalker card. Put that card onto the battlefield … Activate only as a sorcery."

**Best case:** exile an Ashling token before its end-step sacrifice. In exchange you get a random creature from the library that stays, and its enters ability fires. You don't lose a card for it.

**Why it fails:**
- **Descendants' Fury already does this for {0} per turn.** It sacrifices an attacking token and puts a library Elemental onto the battlefield. Earlier reviews kept it for exactly this. Echo charges {3}{R} every time.
- **That {3}{R} is the same {4} as an evoke from hand.** An evoke from hand gives two enter triggers and a hasty attacker. Echo gives one enter trigger.
- **It exiles, so Ashling gets nothing.** Ashling triggers on "Whenever you sacrifice a nontoken Elemental", and exile isn't a sacrifice.
- **The deck already has plenty of mana sinks:** Horde of Notions ({W}{U}{B}{R}{G}), five encore Incarnations, Replicator, and Ashling's own keep cost.

## Meek Attack: NO

Text: {2}{R} enchantment. "{1}{R}: You may put a creature card with total power and toughness 5 or less from your hand onto the battlefield. That creature gains haste. At the beginning of the next end step, sacrifice that creature."

**Best case:** the end-step sacrifice triggers Ashling. That token is created *during* the end step, so "your next end step" is next turn's, and the token stays for a full turn cycle. That really is better than a native evoke.

**Why it fails:**
- **Incandescent Soulstoke already does this** ("{1}{R}, {T}: You may put an Elemental creature card from your hand onto the battlefield … Sacrifice it at the beginning of the next end step") with **no size cap**, so it can put Incarnations, Avenger or Titan into play.
- **The cap of 5 total power and toughness excludes every payoff.** The eligible Elementals are Mulldrifter (2/2), Shriekmaw (3/2), Foundation Breaker (2/2), Risen Reef, Smokebraider (1/1 each), Flamebraider, Soulstoke and Graveshifter (2/2 each), Realmwalker (2/3), Ashling, Rekindled (1/3) and Omni-Changeling (0/0). Of these, the three with enters value that you'd want sacrificed already have native evoke for 2 to 3 mana. The rest are mana creatures or support pieces that you want to keep on the battlefield.

## Ajani's Anguish: NO

Text: {X}{R} enchantment. "When this enchantment enters, it deals X damage to any target. Creatures you control have trample."

- **Team trample is already covered** by Garruk's Uprising, which gives permanent team trample and draws cards. Jubilation also gives trample, and Horde and Mass of Mysteries have it.
- **X burn is weaker than the deck's own:** Omnath, Locus of the Roil deals X damage twice through Ashling and leaves a body. Targeted removal is already 7+ deep.
- It isn't an Elemental, so it gets no Ashling doubling. Even with Collective Inferno, the enchantment's damage isn't doubled.
