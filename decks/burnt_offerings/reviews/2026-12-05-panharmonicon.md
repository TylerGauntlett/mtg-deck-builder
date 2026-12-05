# Panharmonicon (burnt_offerings)

- Date: 2026-12-05. Moxfield last updated **2026-12-02T16:21:36.283Z** (sync exit 0; 100 cards, 90 distinct, 37 lands, average non-land MV 4.17).
- Commander: Ashling, the Limitless. Bracket 2. No budget cap.
- Price (Scryfall, fetched 2026-12-05 21:33 UTC): Panharmonicon $6.35 (foil $8.40). Return of the Wildspeaker $2.76, Yarok $0.39, Twinflame Travelers $0.28. The verdict would be the same if Panharmonicon were free.
- Legal (colourless, Commander legal), not a Game Changer.
- Commander Spellbook: completes **0** new combos (baseline 0). Near-miss: **Palinchron + Panharmonicon** is a two-card infinite. Palinchron is not in the deck, but adding both would break the bracket 2 rule.
- EDHREC: in 30.1% of Ashling, the Limitless decks (8,851/29,396). Yarok is in 87.4% of them (25,692/29,396).

**Verdict: NO.** It would be the deck's third enters-trigger doubler. Yarok already covers everything it covers and more. Twinflame covers 22 of its 26 targets and also doubles Ashling's own token trigger. The only standing cut is a card that has been spared twice.

## Verified text

- **Panharmonicon** {4} Artifact: "If an **artifact or creature** entering causes a triggered ability of a permanent you control to trigger, that ability triggers an additional time."
- **Yarok, the Desecrated** {2}{B}{G}{U}, Elemental: "If a **permanent** entering causes a triggered ability of a permanent you control to trigger, that ability triggers an additional time."
- **Twinflame Travelers** {2}{U}{R}, Elemental: "If a triggered ability of **another Elemental you control** triggers, it triggers an additional time." This covers any trigger, not only enters triggers.
- Rulings (Panharmonicon, and Yarok's identical wording): additional copies add one more trigger each (two give three triggers, not four). Replacement effects and "as ... enters" abilities aren't affected. The entering permanent can be an opponent's.

## Scope, by axis

| | Panharmonicon | Yarok | Twinflame |
|---|---|---|---|
| What has to enter | artifact or creature | any permanent | (any event) |
| Whose trigger | any permanent you control | any permanent you control | another Elemental you control |
| Doubles Ashling's "Whenever you sacrifice a nontoken Elemental" (more tokens) | no (it's a sacrifice trigger) | no | **yes** |
| Doubles death/leave triggers (Slithermuse, Omnath Rage, Cavalier, Greenwarden) | no | no | **yes** |
| Survives a creature wipe | **yes** | no | no |
| Gets Ashling's evoke and copy, found by Celestial Reunion and Gathering Stone | no | yes | yes |

**What Panharmonicon would double (26 cards, from `cards.md`):**
- **Elemental creatures with their own enters trigger (21):** Ashling, Rekindled, Avenger of Zendikar, Belonging, Cavalier of Thorns, Foundation Breaker, Fury, Graveshifter (changeling), Greenwarden of Murasa, Impulsivity, Ingot Chewer, Jubilation, Lamentation, Mulldrifter, Omnath, Locus of the Roil, Shimmercreep, Shinestriker, Shriekmaw, Subterfuge, Titan of Industry, Vernal Sovereign, Wistfulness. Omni-Changeling inherits whatever it copies.
- **Elemental watching for other creatures (1):** Risen Reef.
- **Not Elementals (4):** Replicator ("When this artifact enters"), Gathering Stone ("When this artifact enters"), Selvala ("Whenever another creature enters" — **any** controller, and the draw goes to that creature's controller), Garruk's Uprising ("Whenever a creature you control with power 4 or greater enters").

Density passes: 26 of 63 non-land cards, about 41%. Redundancy is the problem. **Yarok doubles all 26.** Twinflame doubles the 22 Elementals, and those four non-Elementals are the deck's weakest enters triggers.

## Best case

The deck is built on doubled enters triggers, and it has only two cards that do the doubling, plus Celestial Reunion to fetch one. A third doubler raises the chance of having one out. Seeing at least one of Yarok, Twinflame and Reunion in about 15 cards is about 39%. Adding Panharmonicon makes it about 49%. It's also multiplicative rather than additive.
- **Alone:** an evoked Mulldrifter through Ashling draws 8 instead of 4 (two enters triggers each for the original and the token).
- **With Twinflame:** 9 enters triggers instead of 6 (the original and two tokens, three triggers each), so it adds 50%.
- **It's the only doubler that survives a creature wipe**, the deck's own Blasphemous Act and Time Wipe included. It costs 4 and needs no coloured mana.

## Why it fails

- **Redundancy.** It's a third copy of the deck's engine multiplier, and each existing copy is better at the job. Yarok covers all of Panharmonicon's scope. Twinflame covers every Elemental and also doubles the token-making trigger, which Panharmonicon can't touch. Stacked, it adds 50% to Twinflame where Twinflame adds 100% to it, and every further copy is worth less.
- **It sits outside the engine.** It isn't an Elemental, so it gets no evoke {4}, no token copy, no Twinflame doubling, and no Celestial Reunion or Gathering Stone hits. Every other amplifier in the deck either is an Elemental or produces them.
- **Worst-case draw.** A 4-mana artifact that does nothing on the turn you cast it. With a slow hand, it's a turn spent not developing. Drawn late with an empty board, it's acceptable but slow.
- **Small anti-synergy.** With Selvala it also doubles draws that opponents' big creatures give *their* controllers.
- **The cut.** `2026-12-02-ecl-four.md` left Return of the Wildspeaker as the only remaining cut. It has been spared twice as a finisher ("+3/+3" mode; `2026-12-01-mind-into-matter-time-wipe-spitting-image.md`, `2026-12-02-wipe-count.md`). That reason still holds. I didn't re-run a full cut search for this review. If the best cut is a card I'd still defend, the addition isn't worth it.

This verdict does not rest on the deck's speed premise. It rests on redundancy, so the pod-speed question doesn't move it.

## Disagreement check

30.1% of Ashling decks run it, and 87.4% run Yarok. So most decks that already have Yarok decline Panharmonicon, and this deck has Twinflame on top. The minority that adds it is probably the Ashling decks without Twinflame. I can't confirm that without overlap data.

## What would change this

If board wipes are what's costing you games, and you keep losing Yarok and Twinflame to them, Panharmonicon is the one doubler that stays. That's a real axis, and I'd re-run the review on it.

## Role check (counter-proposal)

No counter-proposal. The shape review counts 8 amplifiers ("hold"), and doubling isn't a gap. Celestial Reunion already fetches Twinflame (X=4) or Yarok (X=5) when the multiplier is missing.
