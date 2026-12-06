# Zendikar's Roil — burnt_offerings review (2026-12-06)

**Verdict: NO.** Zendikar's Roil isn't an Elemental card, so Ashling does nothing with it. It pays off land drops in a deck that has only two ways to put extra lands onto the battlefield. And Omnath, Locus of Rage already does the same thing with 5/5s.

## Inputs

- Moxfield list synced: last updated **2026-12-06T13:28:54.14Z** (100 cards, 37 lands + 3 MDFCs). The sync succeeded (exit 0).
- Price: Zendikar's Roil **$0.91**, fetched 2026-12-06 15:05 UTC. Price doesn't affect the verdict: it would be NO even if the card were free.
- EDHREC: the `card` endpoint returned HTTP 403. Zendikar's Roil doesn't appear in the Ashling, the Limitless commander lists or in the Elementals, Tokens or Ramp theme lists that loaded.
- Commander Spellbook (`combos.py --add`): 0 new combos and 0 near-combos. The deck's baseline is 0.

## Verified text

- **Zendikar's Roil** {3}{G}{G}, Enchantment: "Landfall — Whenever a land you control enters, create a 2/2 green Elemental creature token."
- **Ashling, the Limitless**: "*Elemental permanent spells* you cast from your hand gain evoke {4}". "Whenever you sacrifice a *nontoken* Elemental, create a token that's a copy of it."
- **Twinflame Travelers**: "If a triggered ability of *another Elemental* you control triggers, it triggers an additional time."
- **Yarok, the Desecrated**: "If a permanent entering causes a triggered ability of a permanent you control to trigger, that ability triggers an additional time."
- **Risen Reef**: "Whenever this creature or another Elemental you control enters, look at the top card of your library. If it's a land card, you may put it onto the battlefield tapped…"
- **Omnath, Locus of Rage** {3}{R}{R}{G}{G}: "Landfall — … create a 5/5 red and green Elemental creature token." "Whenever Omnath or another Elemental you control dies, Omnath deals 3 damage to any target."
- **Descendants' Fury**: when your creatures deal combat damage to a player, you may sacrifice one of them, then "reveal cards … until you reveal a creature card that shares a creature type with the sacrificed creature. Put that card onto the battlefield".

## Steel-man

The tokens are **Elementals**, so they connect to several cards the deck already runs:

1. **Risen Reef** triggers on each token, because the token is "another Elemental you control" entering. A land Reef finds is a new landfall, which makes another token and triggers Reef again. Each card Reef doesn't put onto the battlefield goes to your hand.
2. **Yarok** doubles Roil's trigger, because a land entering causes it. Yarok also doubles Reef's trigger on each token. With Roil, Reef and Yarok all out, one land drop chains into several tokens and cards.
3. **Omnath, Locus of Rage**: each 2/2 that dies deals 3 damage.
4. **Descendants' Fury**: a token that connects can be sacrificed to put an Elemental creature card from your library onto the battlefield.
5. Smaller synergies: Incandescent Soulstoke makes the tokens 3/3. Springleaf Parade turns them into mana ("Creature tokens you control have '{T}: Add one mana of any color.'"). They pay convoke for Collective Inferno and Omni-Changeling, and they're bodies for Jubilation and Return of the Wildspeaker.

That's more than three verified interactions, so the synergy is real.

## Attack

1. **It's outside the commander's engine.** Roil is an Enchantment, so it gets no evoke {4}, and Ashling has nothing of its to copy. Ashling's copy also says "nontoken", so the 2/2s never become copies. Twinflame doubles only triggers of "another Elemental", and Roil isn't an Elemental, so Twinflame does nothing for it. Of the deck's two trigger doublers, only Yarok helps Roil.
2. **Few extra land drops.** The landfall payoffs it would join are Avenger of Zendikar, Omnath, Locus of Rage and Omnath, Locus of the Roil. The only cards in the list that put extra lands onto the battlefield are **Cavalier of Thorns** and **Risen Reef**. (Muldrotha replaces your land drop rather than adding one. Path to Exile gives the *opponent* a land.) There's no Cultivate or Kodama's Reach effect in the current list. So in most games Roil makes about one 2/2 per land you draw after turn 5. With about 40 of 100 cards being lands, that's a few tokens over the rest of the game, and nothing on the turn you spend 5 mana on it.
3. **Omnath, Locus of Rage does the same job better.** Its trigger is the same, but its tokens are 5/5s rather than 2/2s, and it has the death-damage clause that turns tokens into reach. Roil is a smaller second copy of a payoff whose limit is how many lands enter, not how many payoffs you have. Adding it adds payoffs, not land drops.
4. **The best case needs three cards.** The Reef + Yarok chain is the reason to play Roil. It needs two specific creatures plus a 5-mana enchantment (13 mana in total), and both creatures are already good without Roil.

**Speed check:** this verdict doesn't depend on the "games end by turn N" premise. Longer games give Roil more turns, but late in the game you have fewer lands left to play. Points 1–3 hold however long games run.

## Cut

None needed. For the record, the standing cut from `2026-12-05-panharmonicon.md` is Return of the Wildspeaker, which has been kept twice as a finisher. Roil doesn't beat it: the Wildspeaker's "+3/+3" mode wins combat, and a few 2/2s don't.

## What would change this

- **If the deck added 3–4 extra land-entry effects** (for example Cultivate or Kodama's Reach effects, or Elemental ramp that puts lands onto the battlefield), the landfall group would become a real sub-plan. Even then, check Elemental landfall cards first, because Ashling copies those. `card_facts.py search 't:elemental o:landfall'` lists 24 of them, including Geode Rager, Embodiment of Insight and Greensleeves, Maro-Sorcerer. None was evaluated here.
- No counter-proposal: a landfall payoff isn't a gap. If anything is thin, it's the extra land drops, not the payoffs.
