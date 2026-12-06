# Cloudthresher: burnt_offerings review (2026-12-06)

**Verdict: NO.** It's a symmetric sweeper that only hits fliers, and it kills your own Twinflame Travelers. It goes after a problem (opposing fliers) the deck hasn't shown it has, and there's no slot.

## Inputs

- Moxfield list: last updated **2026-12-06T16:05:26.66Z** (synced this session). Cloudthresher isn't in the list.
- Price: **$0.35**, Scryfall fetched **2026-12-06 16:15 UTC**. Price doesn't affect the verdict: it would be NO if the card were free.
- EDHREC: **302 / 29,457 Ashling, the Limitless decks (1.0%)**.
- Commander Spellbook: 0 new combos.

## Verified text

**Cloudthresher** {2}{G}{G}{G}{G}, Creature — Elemental 7/7. Flash, reach. "When this creature enters, it deals 2 damage to each creature with flying and each player." Evoke {2}{G}{G}.

## Best case

- Flash makes it the deck's only instant-speed Elemental evoke. Ashling's evoke {4} (cast from hand) or its own evoke {2}{G}{G} gives two triggers: the original's, then Ashling's hasty 7/7 reach token's. That's **4 damage to each flier and each player**, at instant speed.
- It answers a table full of fliers or flying tokens, and the 7/7 reach token can block.
- With three opponents, damage to every player hits them three times as hard as it hits you.

## Attack

- **It hurts your own board.** Its scope is "each creature with flying and **each player**", not opponents only. Your fliers are Mulldrifter (2/2), Shinestriker (3/3), **Twinflame Travelers (3/3)** and Sunderflock (5/5). Twinflame doubles "another Elemental's" triggers, so with Twinflame out, the original Cloudthresher alone deals 4 to each flier and Twinflame dies. Yarok also doubles the trigger, so Ashling + Yarok + Twinflame deal **8 damage to you** as well.
- **It's narrow.** It only hits fliers. The 12-02 wipe-count review found mass removal sufficient (Blasphemous Act, Time Wipe, Fury, Impulsivity recasting a wipe), and Sunderflock now adds a one-sided reset. No review has recorded opposing fliers as something you lose to.
- **Hard-casting it is difficult.** {G}{G}{G}{G}. The evoke routes avoid that.
- **No slot.** Return of the Wildspeaker's slot went to Sunderflock. The remaining cut candidates were each kept in earlier reviews for specific reasons (see `2026-12-06-havoc-eater.md`).
- **The community agrees.** 1.0% is about as low as it gets for an Elemental with evoke in Ashling decks, and this deck doesn't have the flier problem that would justify running it.

## What would change this

If your pod keeps beating you with fliers (Dragons, Angels, Faeries, flying tokens), it's worth revisiting. Even then, compare it with Fury, which already handles small creatures one-sidedly.

## Revision: Cloudthresher as reach ("12 damage for 4 mana")

The user's point: through Ashling, Cloudthresher deals 2 damage twice to each opponent, which is 12 damage across the table for {4}. That's an axis the first pass didn't score: **damage to players as reach**, not as a sweeper.

**The arithmetic holds,** with two corrections:
- It's **4 damage to each of three opponents**, spread out, not 12 to one player. In a 40-life format, that's a tenth of each player's starting life.
- "Each player" includes you, so **you take 4 too.** It's 12 out and 4 in. Collective Inferno (choose Elemental: "Double all damage that sources you control of the chosen type would deal") doubles the damage you take as well, so it's 24 out and 8 in. Yarok and Twinflame both add triggers (3 per enters event, 6 in total), which makes it 12 to each opponent and **12 to you**.

**Rescored on the reach axis, it loses to a card already in the deck.** Shimmercreep: "each opponent loses X life and you gain X life, where X is the number of colors among permanents you control."

| Evoked through Ashling ({4}) | Cloudthresher | Shimmercreep |
|---|---|---|
| Per trigger, each opponent | 2 damage | X life loss: at least 2 (Ashling's red plus Shimmercreep's own black), up to 5 |
| You | **lose** 2 | **gain** X |
| Your fliers | take 2 each (Twinflame dies) | unaffected |
| Gets around damage prevention | no | yes (life loss) |

Shimmercreep is at least as good on every trigger, one-sided, and it already has the slot. Cloudthresher would be a weaker second copy of that reach.

**Verdict: still NO.** This is the reach axis, scored properly, not a hold on the old reasoning. If the deck wanted more of this effect, the next card should be another Elemental with a vivid or drain trigger, not a symmetric damage trigger.
