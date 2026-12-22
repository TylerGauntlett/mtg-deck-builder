# Secret Tunnel (2026-12-22): NO

**STALE SYNC.** Moxfield returned HTTP 403, so counts come from the last sync (Moxfield updated **2026-12-07T04:41:38.987Z**). The 12-17 review records a newer pasted list: it adds All-Out Assault, Bastion of Remembrance, Caretaker's Talent, Legion's Landing, Rebuff the Wicked and Sorin Markov, and drops Clever Concealment, Edgar Ancient Bloodlord, Herald's Horn, Marauding Blight-Priest, Shared Animosity and Vito. Confirm any card named as a cut is still in the deck.

## Verified text (Scryfall, fetched 2026-12-22 02:57 UTC)

> **Secret Tunnel**: Land — Cave
> This land can't be blocked.
> {T}: Add {C}.
> {4}, {T}: Two target creatures you control that share a creature type can't be blocked this turn.

Colourless identity, legal in Commander. The first line does nothing here unless something animates the land.

## Best case

A finisher in a land slot. It survives creature wipes, and the shared-type condition is nearly free in a Vampire deck. It is Rogue's Passage ("Target creature can't be blocked this turn", same cost) with a second target. The best uses:

- **Elenda, the Dusk Rose** ("Whenever another creature dies, put a +1/+1 counter on Elenda") or a Vampire wearing **Blade of the Bloodchief** (two counters per death): one huge body that chump blocks would otherwise stop.
- **Bloodletter of Aclazotz** ("If an opponent would lose life during your turn, they lose twice that much life instead"): doubles whatever connects.
- **Sorin Markov** (-3: "Target opponent's life total becomes 10"): two unblocked attackers can finish that player. Sorin came in after the 09-03 land review, so this use is new.

## Why it fails

1. **Colourless.** It competes with coloured lands in a deck with 18 cards costing `{B}{B}` or more, four of them `{B}{B}{B}` (Necropotence, Grave Pact, Bloodletter, Vein Ripper). Of 34 lands, 25 make black. War Room and Vault of the Archangel already make only `{C}`, and Phyrexian Tower makes only `{C}` without a sacrifice.
2. **Nothing pays extra for connecting.** Zero cards in the synced list trigger on combat damage to a player. The attack payoffs trigger on **attacking**, blocked or not: Sanctum Seeker ("Whenever a Vampire you control attacks, each opponent loses 1 life") and Edgar ("Whenever Edgar attacks"). The death drains prefer that creatures get blocked and die.
3. **Two creatures is the wrong scale for a wide board.** It costs five mana's worth of lands (`{4}` plus its own tap) each turn. Akroma's Will gives the **whole team** flying and double strike for four. All-Out Assault's team deathtouch makes every block a bad trade.
4. **The big bodies mostly fly already.** The synced list has 12 creatures with flying, including Vein Ripper, Bloodthirsty Conqueror, Bloodletter and Patron of the Vein.
5. **It helps least when the deck is losing.** After a wipe there is nothing worth making unblockable, and it is a colourless land.

The 09-03 land review rejected Rogue's Passage because the deck "wins by draining rather than connecting". The second target and Sorin make this a better card than Passage here, but not by enough to pay for another colourless land.

## The cut it would need

- **Vault of the Archangel**: the closest swap, since it is also colourless and All-Out Assault now overlaps its deathtouch. Spared because it affects the **whole team**, also works on defence, and gives lifelink.
- **War Room**: spared because it draws cards with an empty board.
- **Any coloured land**: spared because black is where the mana is tight.

If you want to run it anyway, swap it for Vault, not a coloured land.

## Verdict: **NO**

It doesn't beat either colourless utility land already here. The NO doesn't depend on price or on how fast the pod plays.

**What would change it:** adding several creatures that trigger on combat damage to a player, or finding that your games regularly stall with one huge Elenda or Blade carrier being chump-blocked. In the second case, try it over Vault.

No counter-proposal: evasion isn't a gap in this deck.

## Data used

| Item | Value | Source |
|---|---|---|
| Price | Secret Tunnel $1.74 (foil $2.43) | Scryfall 2026-12-22 02:57 UTC |
| Reference prices | Rogue's Passage $2.09 · War Room $4.02 · Vault of the Archangel $1.74 | Scryfall 2026-12-22 02:58 UTC |
| EDHREC, Edgar Markov | Secret Tunnel is not among the lands listed. Rogue's Passage 13.2%, synergy -0.11 (7,163/54,269). Vault 32.6%, synergy +0.10 (17,715/54,269) | commander page, 2026-12-22 |
| EDHREC, card page | Edgar is not among its 24 top commanders | 2026-12-22 |
| Spellbook | 0 new combos, 0 near (baseline 2) | `combos.py --add --near` |
| Moxfield | last sync 2026-12-07T04:41:38.987Z (403 today) | `build_card_details.py` |
