# burnt_offerings: Hallowed Fountain (KEEP: it's already in the list)

**STALE SYNC:** Moxfield returned HTTP 403 on 2026-12-15. The last synced list is from 2026-12-06T23:40:56.6Z.
This review uses the 100-card list the owner pasted on 2026-12-15 as the current deck.

## What the pasted list changes vs. the 2026-12-06 sync

| Out (in the sync, not in the paste) | In (in the paste, not in the sync) |
|---|---|
| Abundant Growth | Annie Joins Up |
| Descendants' Fury | Clever Concealment |
| Gardenize | Herald's Horn |
| Subterfuge | Lightning Greaves |
| Forest (7 down to 6) | Cori Mountain Monastery |
| Mountain (2 down to 1) | Kishla Village |

Lands: still 37. Every card in the paste was already in the sync data except these new ones: Cori Mountain Monastery, Kishla Village, Annie Joins Up, Clever Concealment, Herald's Horn and Lightning Greaves. I looked those up live.

## The question

Hallowed Fountain was named as the candidate, but **it is already in the deck**. It is in both the sync and the paste, and the 2026-11-30 forty-card-batch review added it. So the real question is whether it should stay, or whether it is the land to cut.

## Verified text (card_facts.py, fetched 2026-12-15 17:39 UTC)

- **Hallowed Fountain**: Land, Plains Island. "({T}: Add {W} or {U}.) As this land enters, you may pay 2 life. If you don't, it enters tapped." Price: $5.84.
- **Cori Mountain Monastery**: "This land enters tapped unless you control a Plains or an Island." {T}: Add {R}.
- **Kishla Village**: "This land enters tapped unless you control an Island or a Swamp." {T}: Add {G}.

## Why it stays

1. **It is an untapped W/U source with no spending restriction.** W and U are the deck's thinnest colours. Lands that make W for any spell:
   - Untapped: Plains ×2, Godless Shrine, Hallowed Fountain, Sundown Pass (conditional), Command Tower.
   - Tapped: Jungle Shrine, Mystic Monastery, Sandsteppe Citadel, Path of Ancestry.
   - Exotic Orchard depends on opponents' lands. Abundant Countryside, Primal Beyond, Secluded Courtyard and Unclaimed Territory are restricted to creature spells.
   - Clever Concealment ({2}{W}{W}) and Annie Joins Up ({1}{R}{G}{W}) both arrive in this list. The W pip count rises from 9 to 12, so this is the wrong moment to remove a W source.
2. **It switches on both of the newly added "village" lands.** Cori Mountain Monastery checks for "a Plains or an Island." Kishla Village checks for "an Island or a Swamp." Hallowed Fountain counts for both because it is a Plains and an Island.
   - Cori enablers: Plains ×2, Island ×2, Hallowed Fountain, Godless Shrine, Watery Grave, Sodden Verdure (Forest Island). That is 8.
   - Kishla enablers: Island ×2, Swamp ×2, Hallowed Fountain, Watery Grave, Godless Shrine, Blood Crypt, Sodden Verdure. That is 9.
   - Only Hallowed Fountain, Watery Grave, Godless Shrine and Sodden Verdure are on both lists. Hallowed Fountain is one of those four.
3. **Path to Exile fetches basics, not this.** No card in the deck searches for Plains or Island, so its land types matter only through the two villages above.

## Steel-man for cutting it

The 2 life is a real cost in a deck that drains with Shimmercreep and gains life with Lamentation and Yarok. But the life is optional: if you skip the payment it enters tapped, which makes it no worse than the five tapped tri-lands. If a land has to go, a G-only land is a better cut: G is the surplus colour (31+ pips and the most sources). Kishla Village is the obvious one, since it makes only {G}.

## Verdict

**KEEP.** It is not a cut candidate, and it would be among the last lands to go.

Price: $5.84 (Scryfall, 2026-12-15 17:39 UTC). This played no part in the verdict.
