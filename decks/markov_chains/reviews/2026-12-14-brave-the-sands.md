# markov_chains — Brave the Sands (2026-12-14)

**Verdict: NO.** The synergy is real here, more than in choir_practice (see `decks/choir_practice/reviews/2026-12-14-brave-the-sands.md`), but there's no slot for it. The only card past reviews have seriously considered cutting is **Ghostly Prison**. Prison covers the deck's recorded weak spot, the empty board after a wipe, and Brave doesn't.

**STALE SYNC.** Moxfield returned HTTP 403. The last sync is Moxfield updated **2026-12-07T04:41:38.987Z**. This review uses the list the user pasted on 12-14, as recorded in `2026-12-14-loyal-tutor.md`. Compared with the sync, it adds All-Out Assault, Bastion of Remembrance, Caretaker's Talent, Legion's Landing, Rebuff the Wicked and Sorin Markov, and drops Anowon, Clever Concealment and Shared Animosity. Bloodline Recollector, Herald's Horn and High-Society Hunter are in the sideboard. **Confirm Ghostly Prison is still in the deck.**

## The card (Scryfall, fetched 2026-12-14 17:33 UTC)

> **Brave the Sands** `{1}{W}` Enchantment
> Creatures you control have vigilance.
> Each creature you control can block an additional creature each combat.

Legal in Edgar's R/W/B identity. Not a Game Changer. Commander Spellbook: 2 combos already in the deck, 0 new with Brave.

## Steel-man: the synergies are there (verified text)

The deck has no permanent vigilance source. Its only one is Akroma's Will ("flying, vigilance, and double strike", until end of turn). In a go-wide deck, Brave turns "attack or hold back blockers" into "do both". These cards use that directly:

| Card | Clause | What vigilance adds |
|---|---|---|
| **Sanctum Seeker** | "Whenever a Vampire you control attacks, each opponent loses 1 life and you gain 1 life." | Every Vampire can attack every turn at no defensive cost. A blocked token that dies also triggers Blood Artist and Bastion. |
| **Captivating Vampire** | "Tap five untapped Vampires you control: Gain control of target creature." | Attack with the team and still have five untapped for the steal, including on opponents' turns. |
| **Edgar Markov** | "Whenever Edgar attacks, put a +1/+1 counter on each Vampire you control." | Edgar attacks every turn and still stays back as a first-strike blocker. |
| **Legion's Landing** | "When you attack with three or more creatures, transform Legion's Landing." | Flipping it no longer costs you your blockers. |
| **New Blood** | "As an additional cost … tap an untapped Vampire you control." | Small, but real. |
| **All-Out Assault** | "Creatures you control get +1/+1 and have deathtouch." | With Brave's extra block, each deathtouch creature can block and kill two attackers. |

That's six named interactions, well past the threshold of three. Brave also survives creature wipes and costs 2.

## Attack

**1. It doesn't help with what the deck loses to.** Every review since the 10-02 shape review has named **board wipes and running out of cards** as the weak spots. Brave does nothing for either. After a wipe it's an enchantment with nothing to give vigilance to. It doesn't draw.

**2. It's an amplifier on the attack plan, which is already the deepest category.** Akroma's Will, the anthems, Edgar's counters and All-Out Assault already make the winning swing. Brave makes attacks *cheaper* every turn rather than *bigger* on one turn. That difference is real. Shared Animosity, the last attack-only card, was cut for the same kind of reason: it "only helps when you're already attacking with a wide board" (12-13).

**3. Whether it matters depends on something I don't have: do you hold Vampires back to block?** If crack-back is what stops your all-in attacks, Brave fixes that in one card. If you attack freely anyway, or the drain plan (Blood Artist, Bastion, Grave Pact, Bloodletter) closes games without combat, Brave adds little. Nothing in `meta.json` or past reviews records this.

## The cut: why it fails here

The 10-30, 11-02, 12-02, 12-06 and 12-13 reviews each looked for a cuttable card. The only one found was Shared Animosity, and it's gone. The 12-13 re-check spared Charismatic Conqueror, Olivia's Wrath, Stromkirk Captain, Captivating Vampire, Legion Lieutenant, Rebuff the Wicked and the lands, each for a stated reason. Those reasons still hold, and Captivating Vampire is one of Brave's payoffs.

**Ghostly Prison** is the one card flagged as worth a serious look (12-13). Compared on effect × frequency × duration:
- **Prison:** {2} tax on every creature attacking **you**. Always on, and it works with **zero** creatures, so it protects you right after a wipe.
- **Brave:** vigilance plus an extra block. Always on, but it works **only while you have a board**.

Both are permanent enchantments, but they cover opposite board states. The deck's recorded weak spot is the empty board, so Prison wins. All-Out Assault's deathtouch already deters attacks while your board is up, which is the state Brave covers.

## Community check
EDHREC: Brave isn't listed on Edgar Markov's commander page (`edhrec.py commander --diff`, 2026-12-14), so it's below that page's threshold. Its home is go-wide defender decks: Arcades, the Strategist 56.6% (13,404 / 23,675), Doran 42.0%. The low rate for Edgar fits the reasoning here: Vampire lists spend their slots on drain and anthems.

## Price
$5.84 (Scryfall, fetched 2026-12-14 17:33 UTC), under the $40 cap. Price played no part in the verdict. It would be NO if the card were free.

## Bracket
Game Changers stay at 2/3 (Necropotence, Teferi's Protection). No tutors, 0 new combos.

## What would change this
You can answer both open questions from your own games:
1. **Do you hold back Vampires to block** on turns you'd otherwise swing with everything? If that happens regularly, Brave fixes it.
2. **Does Ghostly Prison send attacks away from you?** This is still open from the 10-02 shape review. If it doesn't, Prison is the weaker card.

If both turn out the way that favours Brave, swap −Ghostly Prison, +Brave the Sands. If only (2) does, Legion's Landing was already named as the replacement for Prison on 12-13. Since Landing is now in the deck, Brave becomes the next card in line for that slot.
