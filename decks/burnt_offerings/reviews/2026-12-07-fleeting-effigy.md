# burnt_offerings: Fleeting Effigy

- Date: 2026-12-07
- Moxfield list last updated 2026-12-06T23:40:56.6Z (sync OK, 100 cards / 90 distinct)
- Price (`card_facts.py lookup`, fetched 2026-12-07 15:22 UTC): Fleeting Effigy **$0.22** (foil $0.33)
- Commander Spellbook (`combos.py --add "Fleeting Effigy" --near`): 0 new combos, 0 near-misses (baseline 0)
- EDHREC: Effigy doesn't appear on Ashling, the Limitless's commander page. Its top commanders are aggro decks: Eshki Dragonclaw (879/7178 decks), Neriv (511/8763), Goro-Goro and Satoru (478/7686).

## Verdict: **NO**

It's a 1-mana attacker with no enters or sacrifice trigger. Ashling's whole engine gets nothing from it.

## What the card does (verified)

> Fleeting Effigy {R}. Creature — Elemental. 2/2. Haste.
> At the beginning of your end step, return this creature to its owner's hand.
> {2}{R}: This creature gets +2/+0 until end of turn.

## Best case

The card comes back to your hand every turn. So for {R} a turn, it's a new "an Elemental you control enters" event every turn. That event is what turns on:

- **Risen Reef**: "Whenever this creature or another Elemental you control enters, look at the top card of your library. If it's a land card, you may put it onto the battlefield tapped. If you don't, put it into your hand."
- **Yarok, the Desecrated** doubles that trigger: "If a permanent entering causes a triggered ability of a permanent you control to trigger, that ability triggers an additional time."
- **Twinflame Travelers** doubles it too: Risen Reef is "another Elemental you control".

With Reef plus a doubler out, that's {R} per turn for two cards or lands. And because Effigy sits in your hand during opponents' turns, their sorcery-speed wipes never hit it.

## Why the case fails

**1. Density: one payoff.** I grepped the 99 for triggers that fire on *another* Elemental you control entering. **Risen Reef is the only one.** Omnath, Locus of the Roil and Shimmercreep only trigger on themselves entering. Yarok and Twinflame only double a trigger that's already there. So the engine needs a 3-mana 1/1 to be alive. Without Reef, Effigy is a 2/2 for one.

**2. The commander adds nothing.**
- Ashling gives evoke {4}. That's worse than Effigy's own {R} cost.
- Ashling copies a sacrificed nontoken Elemental. For Effigy that means a second 2/2 haste token with no enters trigger.
- Yarok and Twinflame have none of Effigy's own triggers to double. Its only trigger is the end-step bounce.

The deck's preference is for evoke or enters/sacrifice-trigger Elementals that Ashling copies. Effigy is an Elemental by type only. The tiebreaker doesn't help it.

**3. Other synergies I checked:**
- **Incandescent Soulstoke**: makes it a 3/3. That's just a small anthem bonus.
- **Mass of Mysteries** and **Collective Inferno**: more 2-power attackers, or double damage. Both only help when you're already ahead.
- **Descendants' Fury**: the most interesting one. Effigy connects, you sacrifice it, and the first Elemental you reveal goes onto the battlefield (Ashling also gives you a token Effigy). But Effigy has to deal combat damage first. A 2/2 rarely gets through after the early turns, and the sacrifice ends the repeat value.

You only get to three real synergies by counting the anthem and the win-more payoffs. **The real list is Reef, plus two doublers that only work through Reef.**

**4. Marginal impact and worst-case draws.**
- **In the opening hand:** 2 hasty damage a turn at a 40-life table. It never blocks, because it's back in your hand on opponents' turns.
- **On turn twelve:** a 2/2, or a 4/2 for {2}{R} more.

It doesn't fix the deck's losses: Ashling dying, wipes, or slow starts. The deck already has 1–2 mana plays in Sol Ring, Arcane Signet, Abundant Growth, Smokebraider, Flamebraider and Ashling, Rekindled.

**5. Community check.** I say no and EDHREC says no: 0 Ashling decks register it. Effigy's home is aggro decks that count casts or attacks, and this deck isn't one.

**Speed premise:** none of this depends on game length. Effigy is too weak for a fast game, and too small to matter in a long one.

**If it were free:** still no. Price isn't part of the reasoning.

## Cut

None: the card didn't get this far. The 2026-12-07 reviews named Primal Beyond (land slot) and Jenova, Ancient Calamity (non-Elemental 3-drop) as the softest slots. Effigy doesn't beat either one in a way that matters.

## Counter-proposal (not reviewed)

If the goal is a cheap Elemental that does something on turn 1, **Flamekin Harbinger** is closer. It's {R}, a 1/1 Elemental Shaman, and its text reads: "When this creature enters, you may search your library for an Elemental card, reveal it, then shuffle and put that card on top." It has a real enters trigger:
- Yarok doubles it.
- Twinflame doubles it.
- Ashling copies it if you sacrifice it.

Price: **$8.44**, fetched 2026-12-07 15:23 UTC. It hasn't had a full review. Earlier reviews found the deck's open gap is **protection for Ashling**, not early plays. A free slot should still go there first: Heroic Intervention or Lightning Greaves, per `2026-12-07-omni-changeling-to-caretakers-talent.md`.
