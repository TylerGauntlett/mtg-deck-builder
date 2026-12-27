# Triumph of the Hordes: lander_commander review (2026-12-27)

- **Moxfield sync: STALE.** Moxfield returned HTTP 403. Graded against the last sync
  (Moxfield updated 2026-12-06T19:39:37.797Z). Confirm any card named here is still in the deck.
- **Verdict: NO.** As an extra finisher it lands in the deck's fullest role. As a swap for
  Overwhelming Stampede, the only fair cut, it is better against healthy, open opponents
  and worse against damaged ones with blockers.
- Pod premise: games run turns 9-12 (2026-08-31 audit, not re-asked).

## The card (Scryfall, fetched 2026-12-27 13:04 UTC)

> Triumph of the Hordes {2}{G}{G}. Sorcery
> Until end of turn, creatures you control get +1/+1 and gain trample and infect.

Legal, identity G, not a Game Changer. Ruling (2011-06-01): multiple instances of infect
are redundant.

**Price:** cheapest paper non-foil $10.32 (SLD 2366); the New Phyrexia printing is $11.51.
Fetched 2026-12-27 13:05 UTC, under the $40 cap. Price plays no part in the verdict; it is
still a NO if the card is free.

## Steel-man

Ten poison kills a player at any life total, so against 40 life each point of damage counts
four times. It costs one less than Stampede, and Mystical Tutor finds it. The deck makes
wide boards: Avenger of Zendikar, Scute Swarm, Rampaging Baloths, Greensleeves, Koma. It
also kills from a small board: Aesi and two 3/3 Badgers deal 14 poison, enough for one
player, where Stampede deals 26 damage and kills nobody at 40.

## Measured against Overwhelming Stampede

Twelve plausible boards for this deck, attackers split optimally across three opponents.
"Blockers" is the total toughness each opponent puts in the way. Cells are the number of
boards on which each card kills **more players**: Triumph / Stampede / tie.

| Opponents' life | No blockers | 3 toughness each | 6 toughness each |
|---|---|---|---|
| 40 | 9 / 0 / 3 | 5 / 1 / 6 | 3 / 2 / 7 |
| 35 | 8 / 0 / 4 | 4 / 1 / 7 | 2 / 2 / 8 |
| 30 | 7 / 0 / 5 | 2 / 1 / 9 | 0 / 2 / 10 |
| 25 | 3 / 2 / 7 | 1 / 3 / 8 | 0 / 3 / 9 |
| 20 | 1 / 4 / 7 | 0 / 6 / 6 | 0 / 7 / 5 |

This is a model: hand-picked boards, equal weights, all creatures able to attack, no
removal or fogs. Neither card killed all three opponents on any of the 12 boards at 40 or
25 life. (The 2026-12-10 review said Stampede kills the whole table on its own. These
boards do not support that at those totals.)

## Attack

1. **It ignores damage already dealt.** Its edge shrinks as life totals fall, and the pod's
   games end on turns 9-12.
2. **Blockers hurt it more.** A blocker with 4 toughness soaks 4 of the 10 poison needed,
   but only 4 of 40 damage.
3. **A miss is mostly wasted.** Nothing else in the 99 has infect, poison, toxic or
   proliferate (script grep). Stampede's leftover damage still counts next turn.
4. **The role is full.** Craterhoof Behemoth, Overwhelming Stampede and Finale of
   Devastation (X of 10 or more) are already mass pumps, on top of the big landfall threats.
5. **It fixes none of the audit's gaps**: instant-speed interaction, sweepers, graveyard
   hate. It needs a board, so it is dead after a wipe.
6. It has no land text (tiebreaker only).

## Community and combo check

- Not listed on EDHREC's Aesi page. That page does list Craterhoof (3992/18041, 22.1%),
  Finale (3154/18041, 17.5%) and Stampede (2263/18041, 12.5%). Triumph's homes are
  creature-swarm and poison commanders: Fynn 27.3%, High Perfect Morcant 24.1%, Lathril 13.9%.
- Commander Spellbook: 0 new combos (baseline 10).

## If you play it anyway

| Rank | Cut | Why |
|---|---|---|
| **1** | **Overwhelming Stampede** | Same role, so the deck's balance holds. Mana value 5 to 4. |
| 2 | Jin-Gitaxias, Progress Tyrant | Already assigned to Courser of Kruphix (2026-12-08). |
| 3 | Finale of Devastation | Spared: it is also a creature tutor and recursion. |

Do not run it as a fourth pump by cutting interaction.

## What would change this

If opponents are usually at 35 or more life with few blockers when you are ready to swing,
swap it for Stampede. Your last few games would settle that. Also check that the pod is
fine with infect.

## Counter-proposal

The deck is not short on finishers. The open slot is still interaction: Krosan Grip,
Reality Shift, An Offer You Can't Refuse and Aetherize from the 2026-08-31 audit are not in
the last synced list.
