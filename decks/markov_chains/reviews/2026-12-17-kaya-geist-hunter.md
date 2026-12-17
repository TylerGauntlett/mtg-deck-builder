# Kaya, Geist Hunter (2026-12-17): NO (re-check of the 12-07 NO, on the +1)

**STALE SYNC.** Moxfield returned HTTP 403. The script fell back to the last sync, Moxfield updated **2026-12-07T04:41:38.987Z**. The user pasted a newer list in chat, and this review uses that list. Compared with the 12-07 sync, the pasted list:

- **adds** All-Out Assault, Bastion of Remembrance, Caretaker's Talent, Legion's Landing, Rebuff the Wicked, Sorin Markov
- **drops** Clever Concealment, Edgar Ancient Bloodlord, Herald's Horn, Marauding Blight-Priest, Shared Animosity, Vito, Thorn of the Dusk Rose

Anowon, the Ruin Sage is still in. No cut is recommended, so nothing below depends on which list is current.

## The card (Scryfall, fetched 2026-12-17 17:35 UTC)

> **Kaya, Geist Hunter** `{1}{W}{B}` Legendary Planeswalker — Kaya, loyalty 3
> +1: Creatures you control gain deathtouch until end of turn. Put a +1/+1 counter on up to one target creature token you control.
> −2: Until end of turn, if one or more tokens would be created under your control, twice that many of those tokens are created instead.
> −6: Exile all cards from all graveyards, then create a 1/1 white Spirit creature token with flying for each card exiled this way.

The card is legal here (W/B inside R/W/B) and isn't a Game Changer.

## Why this is a re-check

On 12-07 the deck rejected Kaya in one line: *"the doubling is a −2 that lasts until end of turn … It's a one-shot, not an engine."* That only judged the −2. The user's note ("the deathtouch and token doubling") points at the **+1**, which can be used every turn. That's a new axis, so I've re-run the evaluation on it.

## Steel-man

- It costs 3 mana and the +1 can be used every turn. Each turn your whole team gets deathtouch and one token gets a counter. Opponents can't block a wide swing of 1/1s profitably.
- Its abilities work with at least three cards the deck already runs:
  - **Elspeth, Storm Slayer** (her static ability: "twice that many of those tokens are created instead"). Kaya's −2 on top of Elspeth makes **four times** the tokens for that turn.
  - **Henrika, Infernal Seer** ("Each creature you control with flying, deathtouch, and/or lifelink gets +1/+0"). After Kaya's +1, that pump reaches the whole team.
  - **Caretaker's Talent** level 2 ("create a token that's a copy of target token") and **Edgar's eminence** token: the −2 doubles both.
  - **Bastion / Blood Artist / Cruel Celebrant:** twice as many tokens means twice as many death triggers. So the −2 helps the aristocrats plan as well as the go-wide plan.
- It's a non-creature permanent, so it survives Olivia's Wrath and other creature wipes.
- The −6 is in reach: +1 for three turns takes it to 6. It's graveyard hate, and it makes an army of fliers.

## Attack

1. **The deathtouch is already in the deck, and in a better form.** The deck already has two team-wide deathtouch sources and one single-creature source:
   - **All-Out Assault:** "Creatures you control get +1/+1 and have deathtouch." It's always on, so it works on opponents' turns too. It was added on 12-06 for exactly that defensive effect.
   - **Vault of the Archangel:** `{2}{W}{B}, {T}`. It works at instant speed, so it can also make your blockers deadly.
   - **Qarsi Revenant:** its renew gives a deathtouch counter to one creature.

   Kaya's is "until end of turn" and you activate it as a sorcery, so it **only works on your turn**. Opponents can attack into your board freely on their turns. Kaya would be the weakest of the team-deathtouch sources, and only the first two above are team-wide.
2. **The doubling is the 12-07 problem, and the user's note doesn't change it.** The −2 takes Kaya from 3 loyalty to 1, and it only lasts that one turn. It only pays off if you spend a lot of mana on tokens that same turn, after paying 3 for Kaya. Elspeth already doubles tokens **permanently**. Stacking Kaya on Elspeth for one 4x turn is win-more, because by then the deck is already winning.
3. **Once you take out the redundant parts, what's left is small.** That's a +1/+1 counter on one token per turn for 3 mana, plus deathtouch when you attack. Five anthems, Edgar's attack counters and Caretaker's Talent level 3 already do that job better.
4. **The −6 hurts your own graveyard.** It exiles Bloodghast and Qarsi Revenant (which needs its renew), and Bloodline Recollector cares about what's there too. It's mainly useful as graveyard hate against an opponent.
5. **It's not a Vampire.** No eminence token, no Path of Ancestry scry, and Voldaren Estate's mana can't pay for it.

## Combos and community

- `combos.py --add --near`: **0 new combos.** Two near-misses need Tooth and Claw or Spawnsire of Ulamog, which aren't in the deck and aren't on-plan.
- EDHREC: Kaya is in **1.1% of Edgar Markov decks (595/54,055)**. That's a niche pick, consistent with the verdict.

## The cut it would need

The obvious slot is **Anowon, the Ruin Sage**, named as the cut on 12-07 and still in the deck. Kaya doesn't win that slot. Anowon is recurring removal that hits every opponent. Kaya's unique contribution is one counter a turn. If you want Anowon's slot freed, it should go to a card that fills a gap. Team deathtouch and token doubling are both already covered.

## Verdict: **NO**

The +1 makes Kaya an engine, not a one-shot, so the 12-07 reasoning was incomplete. Even so, both halves of the user's note are already in the deck in stronger forms: All-Out Assault and Vault of the Archangel for deathtouch, and Elspeth for doubling. This rejection doesn't depend on price, and it would stand if the card were free.

**What would change it:** All-Out Assault leaving the deck. Kaya would then be the cheapest repeatable team deathtouch, and worth re-evaluating against Anowon.

## Data used

| Item | Value | Source |
|---|---|---|
| Price | Kaya $0.40 | Scryfall 2026-12-17 17:35 UTC |
| Reference prices | All-Out Assault $3.65 · Elspeth $54.87 · Anowon $2.36 | Scryfall 2026-12-17 17:36 UTC |
| EDHREC | 1.1% of Edgar decks (595/54,055) | EDHREC card page, 2026-12-17 |
| Spellbook | 0 new combos, 2 near-misses (Tooth and Claw, Spawnsire) | `combos.py --add --near`, 2026-12-17 |
| Moxfield | last sync 2026-12-07T04:41:38.987Z (403 today); list from user paste | `build_card_details.py` |
