# Dack's Duplicate (2026-12-10): NO

**STALE SYNC.** Moxfield returned HTTP 403. The last sync is from Moxfield updated **2026-12-06T23:40:56.6Z**.

**Which deck:** none was named. Burnt Offerings (Ashling, five colours) is the only deck in this repo that can play it. Zhulodok (colorless), Aesi (G/U) and Edgar Markov (R/W/B) can't, because the card is blue-red.

## Verdict

**NO.** It's a worse Omni-Changeling in this deck because it isn't an Elemental while it's in your hand. That means it gets no evoke from Ashling and no discount from Incubator or Gathering Stone. Keeping an Ashling token permanently is already Replicator's job. The rejection would stand if the card were free.

## Verified text (Scryfall, fetched 2026-12-10 20:49 UTC)

> **Dack's Duplicate** `{2}{U}{R}` Creature — Shapeshifter, 0/0
> You may have this creature enter as a copy of any creature on the battlefield, except it has haste and dethrone.

Rulings:
- The copy doesn't target.
- If it copies a token, it copies the token's original characteristics, so copying an Ashling token makes it the Elemental the token copied.
- It isn't a token itself, even when copying one.
- The copied creature's enters abilities trigger.

## Steel-man

- **A permanent, nontoken copy of your best Ashling token.** Evoke Avenger of Zendikar or Shinestriker, then cast Dack's copying the hasty token. You get another enters trigger, Yarok doubles it, and it stays without the WUBRG keep cost.
- **It's an Elemental once on the battlefield.** When copying an Elemental, its triggers are Elemental triggers, so Twinflame Travelers doubles them. If it's ever sacrificed, Ashling makes a token copy of it.
- **It can copy an opponent's best creature, with haste.** That works against any of the pod's rotating decks.

## Attack

1. **It's a Shapeshifter in your hand, not an Elemental.** Ashling's evoke applies to "Elemental permanent spells you cast from your hand", so it doesn't apply here. Incubator ("Creature spells of the chosen type") doesn't reduce it either. Omni-Changeling has **changeling**, which works in every zone, so it gets evoke {4}, the Incubator's {2} off, and convoke (12-06 and 11-30 reviews). Dack's is always a full 4-mana hard cast.
2. **Nothing sacrifices it for you.** Without evoke, the "Ashling copies it when it's sacrificed" half only happens through Descendants' Fury (after combat damage). The other cards with "sacrifice" in their text are evoke reminders, Incandescent Soulstoke (only from hand), or Food. The 12-06 batch already proposed cutting Fury for Molten Echoes.
3. **Keeping tokens is already covered.** Replicator: "{2}, {T}: Create a tapped token that's a copy of target token you control". It does that every turn for {2}, while Dack's does it once for {4}. Omni-Changeling also copies tokens.
4. **The same legend-rule limit as Omni.** It's a poor copy for Ashling, both Omnaths, Yarok, Muldrotha, Maelstrom Wanderer, Horde of Notions, Jegantha, Jenova, Selvala and Mass of Mysteries (11-30 review).
5. **Haste and dethrone add little here.** The copies Ashling makes already have haste.

**Shape:** a clone counts as a generator (Omni is listed as one in the 12-06 shape review). Generators are at 22 and set to "hold", so this card would go into a full category, not fill a gap.

## Cut

None. It doesn't get far enough to need one. Its in-kind comparison is Omni-Changeling, which beats it on every count above. The open slot (Primal Beyond) is set aside for protection for Ashling (12-07).

## Community check

- EDHREC: overall rank 11,630. It doesn't appear on Ashling, the Limitless's page.
- Commander Spellbook (`combos.py --add --near`): baseline 0, **0 new**. It would be 4 near-misses, each missing a card the deck doesn't run (for example Felidar Guardian, Mirror-Mad Phantasm). None of them is worth chasing at bracket 2.

## Price

$0.35 (Scryfall, 2026-12-10 20:49 UTC). Not a factor.

## What would change this

- If the deck gains a repeatable **free sacrifice outlet** (for example Ashnod's Altar or Phyrexian Altar), a nontoken copy that Ashling copies again when it's sacrificed becomes a loop piece. Even then, check it against Omni-Changeling first.

## Sources

- Moxfield: 403. Last sync 2026-12-06T23:40:56.6Z.
- Scryfall `card_facts.py lookup`, 2026-12-10 20:49 UTC: Dack's Duplicate (with rulings), Omni-Changeling, Urza's Incubator.
- EDHREC `ashling-the-limitless.json`, fetched 2026-12-10.
- Commander Spellbook via `combos.py`, 2026-12-10.
