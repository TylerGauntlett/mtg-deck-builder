# choir_practice — Brave the Sands (2026-12-14)

**Verdict: NO.** It covers two roles the deck already fills: team vigilance (two cards) and ground defence (about eight cards). It only does something while you have a board, and in this pod wipes are common, which is exactly when the ground attacks land.

**STALE SYNC.** Moxfield returned HTTP 403 again. This review uses the last sync (Moxfield updated **2026-11-16T22:56:16.937Z**) plus the changes in the 12-14 pasted list recorded in `2026-12-14-throne-of-eldraine.md`: −Court of Grace, Grasp of Fate, Tome of Legends, Urza's Incubator, Vanquisher's Banner; +Coat of Arms, Resourceful Defense, Smile at Death, The Book of Exalted Deeds, Well of Lost Dreams. Brave the Sands is not in either list. **Confirm the cited cards are still in the deck.**

Context: Giada, bracket 3, $40/card. 4-player pods, 10+ opponent decks rotating. Most wins come through ground attacks (10-02). Games run turn 10+ and wipes are common (12-08).

## The card (Scryfall, fetched 2026-12-14 17:31 UTC)

> **Brave the Sands** `{1}{W}` Enchantment
> Creatures you control have vigilance.
> Each creature you control can block an additional creature each combat.

Legal, mono-white, not a Game Changer. One ruling (2014-09-20): the blocking ability stacks across copies.

## Steel-man

Most of the pod's wins come from ground attacks, and this deck's board is mostly fliers, which can block ground creatures. Brave makes that board both an offence and a defence: every Angel attacks in the air and still stays back to block, and each one can block two attackers. With Giada's counters, most Angels are bigger than a typical ground attacker, so double-blocking is usually safe. It's an enchantment, so it survives creature wipes, and it costs 2. It also helps both of Archangel of Tithes' abilities at once. Tithes taxes attackers "as long as this creature is untapped" and taxes blockers "as long as this creature is attacking", and vigilance lets it do both in the same turn cycle.

## Attack

**1. Vigilance is already covered** (effect × frequency × duration, verified text):
- **Angelic Field Marshal:** "As long as you control your commander, … creatures you control have vigilance." Giada is a 2-mana commander, so this is on in nearly every game where Marshal is out.
- **Thraben Watcher:** "Other nontoken creatures you control get +1/+1 and have vigilance." This doesn't cover tokens.
- **Vigilance on the card itself:** Giada, Angel of Invention, Avacyn, Herald of the Host, Thraben Watcher and Wojek Investigator. Resplendent Angel, Valkyrie Harbinger and Serra the Benevolent make 4/4 Angel tokens with flying and vigilance.
- **One-shot:** Akroma's Will.

Brave would be the **third team-wide vigilance source** and the only one that survives a wipe. Field Marshal and Watcher are creatures and die in wipes, so that difference is real. But vigilance only matters once you have rebuilt a board worth attacking with. In the games where neither Marshal nor Watcher is out, Brave is a 2-mana card that lets your attackers block.

**2. Ground defence is the deck's deepest suppress role** (all in the current list):
| Card | What it does to ground attacks | Survives a creature wipe? |
|---|---|---|
| Magus of the Moat | "Creatures without flying can't attack." Total lockout | No |
| Ghostly Prison | {2} per attacker against you | **Yes** |
| Archangel of Tithes | {1} per attacker while untapped | No |
| Kindred Judgment (naming Angel) | Removes the ground board | — |
| Elesh Norn | −2/−2 to opposing creatures | No |
| Ob Nixilis, the Ascended | One-sided removal (12-13 shape review: tapped creatures only) | No |
| The Wandering Emperor | Exiles a tapped attacker at flash speed | Yes (planeswalker) |
| Herald of Eternal Dawn | You can't lose the game | No |

Brave adds a ninth, and its kind is **"your creatures block better."** That is the weakest kind for this pod's loss pattern. A ground alpha strike kills you when your board is small or gone, usually right after a wipe. That is exactly when Brave does nothing. Ghostly Prison is the comparison that matters. It's an enchantment in the same role, and it works with **zero** creatures on board. Brave needs a board, Prison doesn't.

**3. It does little to change games you lose.** When you have several big untapped Angels, opponents with ground creatures were already attacking someone else. In multiplayer, a board of big fliers already deters attacks, and Brave mostly makes a defence that was already working stronger. Look at the recorded loss modes: Giada removed (10-05), wipes (10-02), and ground alpha strikes. Brave does nothing about the first two. Against the third it only helps when you still have the board that alpha strikes usually catch you without.

**4. Synergy count.** The skill asks for at least three named, verified interactions. There is one real one: Archangel of Tithes' two abilities. Field Marshal and Watcher overlap with Brave rather than combo with it. Lifelink double-blocks (Lyra Dawnbringer gives Angels lifelink) are one combat damage event, so they gain life once, not twice. That isn't three.

**5. Worst-case draws.** In your opening hand it's a 2-drop with no board to affect. On turn 12 after a wipe it's blank until you rebuild. Ghostly Prison works in both of those spots.

## Community check
- **Giada EDHREC:** not listed on Giada's commander page (`edhrec.py commander --diff`, 2026-12-14), so it's below the page's inclusion threshold. Its EDHREC home is go-wide defender and blocking decks: Arcades, the Strategist at 56.6% (13,404 / 23,675) and Doran, Besieged by Time at 42.0% (6,460 / 15,382). In those decks "can block an additional creature" is the plan. Here it's a side effect. I agree with the community's near-zero rate for independent reasons: role depth and the wipe timing.
- **Commander Spellbook:** 0 combos in the deck at baseline, 0 new with Brave added.

## The cut
None qualifies. The standing next cut is **Kindred Judgment**, and it was kept on 12-13 because it **removes** a ground board in one card while your fliers survive. Brave is a weaker answer to the same problem, so it can't take that slot. The closest same-role card is **Ghostly Prison**. Brave is worse than Prison at Prison's job, because Prison works with an empty board. No card in the suppress role is worse than Brave, which confirms the NO.

## Price
$5.84 (Scryfall, fetched 2026-12-14 17:31 UTC), under the $40 cap. **Price played no part in the verdict. It would be NO if the card were free.**

## Bracket
Game Changers stay at 2/3 (Farewell, Drannith Magistrate). No tutors, 0 combos.

## What would change this
**Not a slower pod.** The verdict doesn't depend on game speed. It would change if this happens: you keep losing to ground attacks **while you have 3+ Angels untapped**, and Field Marshal and Watcher aren't out. That would mean the board isn't deterring attackers and the losses aren't just post-wipe. If you see that, note it and re-run the review.
