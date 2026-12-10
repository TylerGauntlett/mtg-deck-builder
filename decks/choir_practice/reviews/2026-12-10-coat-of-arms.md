# Coat of Arms (2026-12-10): NO, revised the same day to ADD, cut Vanquisher's Banner

**STALE SYNC.** Moxfield returned HTTP 403. The last sync is from Moxfield updated **2026-11-16T22:56:16.937Z**. This review also uses the changes the user pasted on 2026-12-09: Smile at Death, Resourceful Defense and The Book of Exalted Deeds are in; Urza's Incubator is out; Tome of Legends and Grasp of Fate are in the sideboard. The cut named below is hypothetical, but **confirm it is still in the deck** before you act on it.

Context: Giada · bracket 3 · Game Changers 2/3 · 4-player pods, 10+ rotating opponent decks, **most wins come through ground attacks** (10-02), **games run long (turn 10+), board wipes common** (12-08).

## Verdict

**NO.** It's a symmetric anthem in a pod of unknown decks whose wins mostly come through ground attacks. It's also the 9th board-wide pump in a deck that is already deep in them. The rejection doesn't depend on price, so it would stand if the card were free.

## Verified text (Scryfall, fetched 2026-12-10 20:22 UTC)

> **Coat of Arms** `{5}` Artifact
> Each creature gets +1/+1 for each other creature on the battlefield that shares at least one creature type with it.

Colourless, Commander legal, not a Game Changer. Rulings: it counts creatures, not types. Sharing several types gives no extra bonus, and one shared type is enough.

**Scope, on the four axes:**
- **Whose permanents:** "**Each** creature" and "**on the battlefield**." It affects every player's creatures, so opponents' creatures get bigger, and your creatures and theirs count each other.
- **Turn:** static, so it always applies.
- **Targeted:** no.
- **Who chooses:** nobody. Creature types decide it.

## Steel-man

1. **Quadratic, not additive.** With N Angels out, each Angel gets +(N−1)/+(N−1), which adds N(N−1) power in total. With 5 Angels that's +20 power, compared with +5 from Vanquisher's Banner. The rubric's closing filter favours multiplicative cards, and this one is.
2. **It survives creature wipes.** It's an artifact, so Wrath effects leave it in place. The pod reports frequent wipes. Several of the deck's anthems are creatures and die in the wipe: Angel of Invention, Thraben Watcher, Lyra Dawnbringer, Elesh Norn, Righteous Valkyrie.
3. **The Angel network is large.** Twenty-four Angels in the list, including Giada. Myriad copies (Herald of the Host, Battle Angels of Tyr) and the Angel tokens (Court of Grace, Luminarch Ascension, Valkyrie Harbinger, Resplendent Angel, Ob Nixilis, Emeria's Call, Serra, The Book of Exalted Deeds) all count. Angel Clerics (Angel of Destiny, Inspiring Overseer, Righteous Valkyrie, Valkyrie Harbinger) also connect the Cleric support creatures (Bishop of Wings, Giver of Runes, Metastatic Evangel, Starnheim Aspirant) to the network.
4. **Long games.** The 12-08 pod report removes the "too slow" objection. This rejection doesn't rely on speed.

## Attack

**1. The symmetry falls on the axis this pod wins on.** Coat gives every tribal or token board at the table the same quadratic pump. Ten opponents' Goblins, Soldiers, Zombies or Saprolings each get +9/+9, which is more than your Angels get. The pod rotates 10+ unknown decks, so `meta.json` says to judge cards on general usefulness, not on the hope that no opponent goes wide. And the pod's wins come mainly through **ground** attacks, which is exactly what a wide token or tribal board does. Your flyers don't block that better than they did before, and Magus of the Moat and Ghostly Prison are the only things that hold it back. Smaller leaks:
- Each Angel you control pumps every opposing Angel, and the reverse.
- Your 5 Humans (Bishop of Wings, Drannith Magistrate, Magus of the Moat, Metastatic Evangel, Starnheim Aspirant), plus Human tokens from Castle Ardenvale, pump opposing Humans. Human is the most common creature type in the game.
- Spirit tokens from Bishop and Court pump opposing Spirits.

Compare Vanquisher's Banner and Patchwork Banner, which say "Creatures **you control** of the chosen type," so they are one-sided.

**2. The category is already deep.** Board-wide pumps in the list today (verified text):

| Survives a creature wipe | Dies with the board |
|---|---|
| Cathars' Crusade (counters on each creature you control) | Angel of Invention (+1/+1 others) |
| Patchwork Banner (+1/+1 chosen type, you control) | Thraben Watcher (+1/+1 other nontoken) |
| Vanquisher's Banner (+1/+1 chosen type, you control, plus a card draw) | Lyra Dawnbringer (+1/+1 other Angels) |
| Serra the Benevolent +2 (one turn, flyers) | Elesh Norn (+2/+2, and −2/−2 to theirs) |
| | Righteous Valkyrie (+2/+2 at +7 life) |
| | Archangel of Thune, Lyra Archangel of Dawn (counter engines) |

Coat would be the 9th card with a board-wide pump effect, and the 4th that survives a wipe. It's additive in this list even though the card itself is multiplicative.

**3. Marginal impact (games you lose).** The pod's typical loss is a board wipe followed by a ground race. After a wipe, Coat does almost nothing until 3–4 Angels are back: 2 Angels each get +1/+1. When you're already rebuilt, it's win-more on a board that the Crusade, Thune and Giada counters already make large. It does nothing to stop the wipe and nothing to stop the ground attack. The cards that address those losses are Clever Concealment, Resourceful Defense and Smile at Death, and they're already in.

**4. Dual-mode check.** In the go-wide flying mode it's a big anthem, but the deck already has eight. In the lifegain/grind mode it does nothing, because it has no lifegain and no counters. It isn't a bridge between the two modes. Resourceful Defense was, which is why it got in.

## Cut (hypothetical)

If it got in, it would replace **Vanquisher's Banner**, the same 5-mana colourless slot and the agreed next cut along with Kindred Judgment. Coat loses that comparison: the Banner is one-sided, and it draws a card on every Angel cast, which matters more in turn-10+ games. Coat's only edge is size, and size is what the deck has most of.

## Counter-proposal

None. The role it would fill, a non-creature anthem that survives wipes, isn't a gap in this list. Crusade and two Banners already fill it.

## Community check

- EDHREC: Coat of Arms is **not listed** on Giada's commander page, which is below the page's display threshold. Its homes are single-tribe token commanders such as Krenko (26.6%), Lathril (17.6%) and Rendmaw (42.0%). Giada isn't among its 24 top commanders.
- For comparison on Giada's page: Vanquisher's Banner 15,677/40,760 (38.5%), Kindred Judgment 2,859/11,524.
- Commander Spellbook (`combos.py --add --near`): baseline 0, 0 new combos, 0 near-combos. No bracket issue.

## Price

$18.33 (Scryfall, 2026-12-10 20:22 UTC). Within the $40 cap. Not a factor in the verdict.

## What would change this

- If you know **none of the pod's 10+ decks** goes wide on a single creature type or tokens of one type, the symmetry cost drops sharply. It would then be a close call against Vanquisher's Banner, and probably still a no because of the Banner's card draw.
- If the deck moves to a much heavier Angel-token plan (several more mass-Angel-token makers), the size gap over the Banner grows. Ask again then.

## Sources

- Moxfield: 403. Last sync 2026-11-16T22:56:16.937Z, plus the user's pasted changes from 2026-12-09.
- Scryfall `card_facts.py lookup`, 2026-12-10 20:22–20:23 UTC (Coat of Arms, Book of Exalted Deeds, Smile at Death, Kindred Judgment, Vanquisher's Banner).
- EDHREC `coat-of-arms.json` and `giada-font-of-hope.json`, fetched 2026-12-10.
- Commander Spellbook via `combos.py`, 2026-12-10.

---

## Revision (same day): swap for Vanquisher's Banner. **Verdict changes to ADD, cut Vanquisher's Banner**

The user proposed this swap, arguing the deck already has plenty of card draw. That challenged the one reason this review gave for keeping the Banner. I checked it and it holds. Then one new pod fact removed the main objection.

**1. The Banner's draw is mostly redundant (verified 2026-12-10 22:41 UTC).** The draw sources in the list:
- Folk Hero: "Whenever you cast a spell that shares a creature type with this creature, draw a card. This ability triggers only once each turn." This goes on Giada, so it draws on Angel casts, which is the **same trigger as the Banner's**.
- Exemplar of Light: draws when it gets counters, once per turn.
- Wojek Investigator: Clues each upkeep.
- Inspiring Overseer: draws when it enters.
- Herald's Horn: an Angel to hand each upkeep.
- Battle Angels of Tyr: conditional draw.
- Court of Grace: the monarch.
- Three draw lands: Minas Tirith, War Room, Bonders' Enclave.

Vanquisher's Banner ("Whenever you cast a creature spell of the chosen type, draw a card") only adds a card beyond Folk Hero on turns when you cast a second Angel, or when Giada isn't on the battlefield. The reason I gave for sparing the Banner, both here and in the 12-08 Resourceful Defense review ("In long games the draw matters more"), was overstated. The user was right about this.

**2. New pod fact (recorded in `meta.json`).** The user reports that the opponents' decks **rarely or never** go wide with one creature type, one-type tokens or changelings. That was attack point 1, the main reason for the NO. With it gone, Coat's symmetry is mostly a cost on paper.

**Re-scored head to head:**

| | Coat of Arms | Vanquisher's Banner |
|---|---|---|
| Cost | {5} colourless artifact | {5} colourless artifact |
| Pump with 3 / 5 / 7 Angels | +2 / +4 / +6 each | +1 each |
| One-sided | no (small leaks remain: see below) | yes |
| Survives a creature wipe | yes | yes |
| Draw | none | mostly overlaps Folk Hero |
| Lost to your own Farewell's artifact mode | yes | yes |

Both are equally weak right after a wipe: with 2 Angels back, each gives +1/+1. From 3 Angels up, Coat is strictly bigger, and in turn-10+ games the board usually gets there. This is a like-for-like swap, so the shape's board-wide pump count stays at 8.

**Leaks that remain (minor):**
- Your Angels pump any opposing Angel.
- Your Humans (Bishop, Drannith Magistrate, Magus of the Moat, Metastatic Evangel, Starnheim Aspirant, Castle Ardenvale tokens) pump opposing Humans. Human is the most common creature type, so any opponent's incidental pair of Humans each get +1 or more.
- Spirits pump opposing Spirits.

None of these scales the way an opponent's tribal board would.

**Steel-man of keeping the Banner:** it's one-sided, so it can never backfire, and it does draw a little extra on two-Angel turns. That isn't enough to beat a +3 to +5 difference per Angel on the boards this deck actually builds.

**Verdict: ADD Coat of Arms, cut Vanquisher's Banner.**
- **Reverts if** an opponent starts playing a tribal, token or changeling deck regularly. Coat is then the first thing to come out.
- Vanquisher's Banner was also one of the two "finisher slots" named as next cuts (12-01, 12-06, 12-08, 12-09). **Kindred Judgment is now the standing next cut.**

**Price:** Coat of Arms $18.33, Vanquisher's Banner $5.21 (Scryfall, 2026-12-10 22:41 UTC). Coat is within the $40 single-card cap. Price played no part in either verdict.
