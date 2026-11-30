# Ghost of Illyria and Omni-Changeling

- Date: 2026-11-30. Moxfield last updated **2026-11-30T22:46:37.047Z**. Realmwalker, Descendants' Fury and Haunting Voyage are now in. Eclipsed Flamekin, Elemental Spectacle and Kindred Summons are out.
- Prices: Scryfall, fetched 2026-11-30 22:57 UTC. EDHREC and Commander Spellbook were queried in the same session.

## Verdicts

| Card | Verdict | Cut |
|---|---|---|
| **Omni-Changeling** ($0.33) | **ADD** | Endurance |
| Ghost of Illyria ($0.09) | **NO** | — |

## Omni-Changeling: ADD, cut Endurance

Text: {3}{U}{U}, changeling, convoke. "You may have this creature enter as a copy of any creature on the battlefield, except it has changeling."

### Why it works with Ashling (rulings checked)

- **It gets Ashling's evoke {4}.** Changeling works in every zone, so from hand it is an "Elemental permanent spell".
- **Convoke can pay that evoke.** Ruling: total cost includes alternative costs, then convoke applies. Tapping four creatures pays the whole {4}: Avenger's Plants, Springleaf Parade's changelings, Ashling tokens.
- **The Ashling copy repeats the copy.** Omni is a nontoken Elemental whatever it copies, so evoking it triggers Ashling. Ashling's ruling: "If the copied permanent was copying something else, then the token enters as whatever that permanent copied". The token is the same creature again, so its enters trigger fires a second time.
- **It can copy a token.** Ruling: "If the copied creature is a token, Omni-Changeling copies the original characteristics of that token." So after evoking X, Omni can copy Ashling's hasty X token on the same turn.

### Lines

1. **Replay your best evoke.** Evoke Avenger, Shinestriker or Fury, then evoke Omni copying the hasty token.
   - That is two more enters triggers of your best Elemental, for {4} or less after convoke. With Twinflame Travelers, four more.
   - The deck's other Elementals each do one fixed thing. Omni is whichever of them is best right now.
2. **Second Twinflame Travelers.** Hard-cast Omni copying Twinflame and keep it. Twinflame isn't legendary.
   - Each instance adds one more trigger, so every Elemental trigger fires three times.
   - The deck's strongest amplifier, doubled up.
3. **Copy an opponent's best creature.** With changeling it is an Elemental, so evoking it gets you Ashling's copy too.
   - This works against any deck, which matters because the pod's decks change every game.

### Against it

- **The legend rule makes 11 creatures poor targets:** Ashling, both Omnaths, Yarok, Muldrotha, Maelstrom Wanderer, Horde of Notions, Jegantha, Jenova, Selvala and Mass of Mysteries.
  - Copying one while the original is out forces you to keep only one of them.
  - The non-legendary Elementals are still the good targets.
- **It needs something worth copying.** On an empty board it is a 0/0 and dies. With Ashling down there is always her token after an evoke, so that turn is the floor.
- **Per mana, line 1 roughly matches evoking another Elemental from hand.** The gain is choosing the best target and the convoke discount. Line 2 is the ceiling.
- EDHREC: 4.6% of Ashling decks (1,351/29,067). It is newer and rarely played, so the low figure doesn't settle much. Spellbook: 0 new combos.

### The cut: Endurance

- The shape review already made it the top cut: "its doubled trigger is worth nothing here".
- Haunting Voyage now makes it worse. Endurance's "up to one target player puts all the cards from their graveyard on the bottom" works against the deck's own graveyard plan if aimed at yourself, so it is never a card you want to copy.
- **Effect on the shape plan:** the shape review had given Endurance's slot to Shroudstomper. If you still want Shroudstomper, its next cut is **Kodama's Reach** (ramp is 17 deep). Shatter the Sky and Primal Beyond stay earmarked for Heroic Intervention and Lightning Greaves.

## Ghost of Illyria: NO

Text: {3}{W} Elemental Spirit, flying, 3/3. "When this creature enters, exile up to one other target nonland permanent you control. Return that card to the battlefield under its owner's control at the beginning of the next end step."

### Steel-man

- Evoked through Ashling for {4}, it flickers twice (once from the original, once from the token), and Twinflame makes that four. You also get a hasty 3/3 flier.
- Real targets in the list:
  - Avenger of Zendikar ("a 0/1 green Plant for each land you control")
  - Titan of Industry ("choose two")
  - Omnath, Locus of the Roil
  - Greenwarden of Murasa
  - Garruk's Uprising (draws if you control power 4+)
  - Abundant Growth ("When this Aura enters, draw a card")
  - Replicator (a Food)

### Why it fails

- **It can only flicker what stays.** Its targets have to be permanents still on the battlefield. In this deck most Elementals are evoked and already gone, and Ashling's tokens can't be flickered either (ruling: an exiled token "will cease to exist").
- **The good targets show up late.** Avenger, Titan and Greenwarden are kept only when hard-cast or returned by Haunting Voyage, Descendants' Fury or Celestial Reunion. On a typical turn the best target is Abundant Growth or Garruk's Uprising, which is one card drawn per flicker.
- **The return is delayed.** Flickered cards come back at end step, so the value never lands on the turn you cast it.
- **Omni-Changeling does the same job better.** It replays an Elemental's enters trigger without needing the creature to have stayed on the battlefield, and it can copy creatures from the turn's evoke.
- EDHREC: 0.1% (4/2,703). Spellbook: 0 new combos.
- **What would change this:** a list where Avenger, Titan or Greenwarden are kept on the battlefield most games.
- The verdict holds even if the card is free.
