# burnt_offerings: Jegantha, the Wellspring (companion check, and is the tap ability enough?)

- Moxfield list synced 2026-12-01 (Moxfield updated 2026-12-01T05:00:51.683Z). 100 cards, 90 distinct.
- Jegantha is **already in the 99**. The question is whether it holds its slot on the tap ability alone.
- Price (fetched 2026-12-01 15:34 UTC): $0.32. Price plays no part in the verdict.

## Verdict: KEEP. The companion can never apply, and that doesn't matter.

## 1. The companion condition: never

Oracle text: "No card in your starting deck has more than one of the same mana symbol in its mana cost."
Ruling (2020-04-17): hybrid counts too, so {G/U}{G/U} fails, and so does {X}{X}.

I scanned every mana cost in cards.json. **17 cards fail:**

| Repeated symbol | Cards |
|---|---|
| {G} | Selvala ({1}{G}{G}), Cavalier of Thorns ({2}{G}{G}{G}), Avenger of Zendikar ({5}{G}{G}), Greenwarden of Murasa ({4}{G}{G}), Titan of Industry ({4}{G}{G}{G}), Springleaf Parade ({X}{G}{G}), Gardenize ({1}{G}{G}) |
| {R} | Fury ({3}{R}{R}), Collective Inferno ({3}{R}{R}) |
| {R} and {G} | Omnath, Locus of Rage ({3}{R}{R}{G}{G}) |
| {U} | Slithermuse ({2}{U}{U}), Shinestriker ({4}{U}{U}), Omni-Changeling ({3}{U}{U}) |
| {B} | Haunting Voyage ({4}{B}{B}), Fell the Profane ({2}{B}{B}) |
| {W} | Time Wipe ({2}{W}{W}{U}) |
| {G/U} hybrid | Wistfulness ({3}{G/U}{G/U}) |

To meet the condition you'd have to cut 17 cards, including the Incarnations, Avenger, Omnath and the Ashling engine's best evoke targets. That trade is far worse than the benefit. Also, the companion's benefit is a free 101st card from the sideboard. Jegantha is already in the main deck, so running it as companion would only add a copy you can fetch for {3}. **There's nothing to chase here.**

## 2. The tap ability on its own

"{T}: Add {W}{U}{B}{R}{G}. This mana can't be spent to pay generic mana costs."

### What it pays (verified text)

1. **Ashling's keep cost:** "sacrifice it unless you pay {W}{U}{B}{R}{G}". All of it is coloured, so Jegantha pays the whole thing by itself. The only other source in the deck that does that alone is **Timeless Lotus** ({T}: Add {W}{U}{B}{R}{G}). The prismatic-undercurrents simulation found the keep cost goes **unpaid in about 4 games in 10 on turns 6–7**. That is the deck's main structural weakness, and Jegantha fixes it outright whenever it is on the battlefield.
2. **Horde of Notions:** "{W}{U}{B}{R}{G}: You may play target Elemental card from your graveyard without paying its mana cost." Jegantha pays this activation in full too.
3. **Itself, through Ashling.** Jegantha is an Elemental Elk, so cast from hand it gets evoke {4}. Line: evoke for {4} (generic, so lands or rocks pay it). The sacrifice makes a token copy with haste "until end of turn". At your end step the keep trigger asks for WUBRG, and the hasty token taps for exactly that. Mana abilities can be activated when an effect asks for a payment (CR 605.3a), and the haste is still active in the end step. **For 4 mana you get a permanent 5/5 that makes WUBRG every turn after.** The nontoken card also goes to the graveyard, where Horde of Notions and Muldrotha can use it.

### What it can't pay

- **Ashling's evoke {4}.** It's all generic.
- **Most of a spell's cost.** The deck's nonland mana costs add up to 262, and only 100 of that is coloured pips (38%). On a normal cast, Jegantha covers 1–2 of the pips and the rest of its mana is wasted. As ordinary ramp it's poor. That isn't its job here.

### The honest weak points

- Without Ashling on the battlefield, it's a 5-mana 5/5 whose mana mostly pays pips. That's mediocre.
- It's a creature, so wipes and spot removal take it out. Timeless Lotus is the sturdier copy of the same effect.
- It pays for **one** keep cost per turn. If you keep the Jegantha token on the evoke turn, you need other WUBRG to keep a second token that turn.

## Cut check

Jegantha isn't a cut candidate. Past reviews already rate it in "Mana: synergy, hold" (shape review), and nothing here changes that. It is one of only two cards that pay the keep cost by themselves, and the keep cost is the plan's weakest link. If you ever look for a mana card to cut, take a generic rock or land-ramp piece first. Jegantha and Timeless Lotus should be the last two to go.

## Data

- EDHREC: Jegantha is in 47.8% of Ashling, the Limitless decks (13,925 of 29,162). That's high, and it agrees with the reasoning above, but it isn't the reason for the verdict.
- Spellbook: no combos involve Jegantha (`combos.py --near`).
