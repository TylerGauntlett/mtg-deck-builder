# Soul's Attendant (2026-12-14): NO

**Verdict: NO.** It feeds the lifegain engine, and that engine already has plenty of feeders. Bishop of Wings, Righteous Valkyrie and Seraph Sanctuary cover your own creatures entering, and Authority of the Consuls covers opponents' creatures. Its only new coverage is your non-Angel, non-Cleric creatures entering, which is the same small gap that got Ajani's Welcome a NO on 12-13. It's also a 1/1 creature, so it dies to the wipes that are common in this pod, and the enchantment version doesn't.

**STALE SYNC.** Moxfield returned HTTP 403 again. The last sync is Moxfield updated **2026-11-16T22:56:16.937Z**. The user pasted the current 100-card list (27 Plains) with this request. Compared with that sync it is **−** Court of Grace, Grasp of Fate, Tome of Legends, Urza's Incubator, Vanquisher's Banner and **+** Coat of Arms, Resourceful Defense, Smile at Death, The Book of Exalted Deeds, Well of Lost Dreams. Those are the same changes the 12-14 Throne of Eldraine review recorded. Emeria's Call is listed under its front-face name only. Soul's Attendant is not in the list. `cards.json` was not hand-edited.

## Verified text (Scryfall, fetched 2026-12-14 18:33 UTC)

> **Soul's Attendant** `{W}` Creature — Human Cleric 1/1
> Whenever another creature enters, you may gain 1 life.

Legal, mono-white, not a Game Changer.

**Scope:** "another **creature** enters" means **any player's** creature, including tokens. It isn't limited to creatures you control (unlike Ajani's Welcome), and it triggers on every player's turn. The gain is optional ("may"). Nothing in this deck wants you to decline it.

## The deck's lifegain feeders, grouped by scope

| Triggers on | Cards (verified text) |
|---|---|
| An **Angel you control** entering | Bishop of Wings (4 life), Seraph Sanctuary (1) |
| An **Angel or Cleric you control** entering | Righteous Valkyrie (life equal to its toughness) |
| A creature an **opponent controls** entering | Authority of the Consuls (1) |
| Combat damage and other gains | lifelink (Archangel of Thune, Valkyrie Harbinger), Angel of Destiny ("you and that player each gain that much life"), Radiant Fountain, Ob Nixilis's enter trigger |
| Amplifier | Angel of Vitality (+1 to every gain) |

**Lifegain payoffs:** Archangel of Thune (a counter on each creature you control per gain), Lyra, Archangel of Dawn (a counter on each Angel), Exemplar of Light (a counter, and a draw once a turn), Well of Lost Dreams (pay X, draw X), Ob Nixilis (any gain this turn, then a 4/4 Angel at **each** end step), Resplendent Angel (5+ life in a turn), Valkyrie Harbinger (4+ life in a turn), Righteous Valkyrie (+7 life), Angel of Destiny (+15 life).

## Steel-man

1. **A separate trigger for every creature, on both sides.** With Thune out, every creature that enters puts a counter on your whole team. That includes your Spirits, Servos, Samurai and Castle Ardenvale Humans, which Bishop and Sanctuary ignore, and every creature an opponent plays.
2. **It's new since the Ajani's Welcome review: Well of Lost Dreams is now in the deck.** Each 1-life trigger becomes "pay {1}, draw a card" (2 with Angel of Vitality out). It triggers on opponents' turns, when you may have mana open.
3. **Ob Nixilis triggers at each end step** on any lifegain that turn. With Attendant out, an opponent playing a creature, or you flashing one in, gives you a 4/4 Angel at their end step.
4. **It works with the rest of the list.** It's a Cleric, so Righteous Valkyrie gains 1 when it enters. It has power 1, so Smile at Death can return it after a wipe.

## Attack

1. **Opponents' side: Authority of the Consuls already does this.** Authority gains 1 for every creature an opponent controls, with the same Thune, Well and Ob Nixilis value from points 1–3. It also makes those creatures enter tapped, which matters in a pod where most wins come through ground attacks (12-10). It's an enchantment, so it survives creature wipes. On the opponents' side, Attendant only doubles a trigger the deck already has, and it's the weaker card of the two.
2. **Your side: the same gap Ajani's Welcome covered, which got a NO on 12-13.** Every Angel that enters already triggers Bishop (4), Sanctuary (1) and Valkyrie (its toughness). Attendant adds a 4th trigger to those, and its only new coverage is non-Angel, non-Cleric tokens. The 12-13 reasoning ("a 12th feeder, and each extra trigger adds less than the one before") applies unchanged.
3. **Well doesn't change this.** Well's X is capped by the life gained, but in practice mana limits it. One Angel entering with Bishop out already lets you draw 4. A 1-life trigger only adds a card on a turn with **no other gain**, and on opponents' turns Authority already provides that gain. Ob Nixilis needs only one gain per turn, and Authority already supplies it.
4. **It's a creature, and creatures die to the wipes this pod plays.** Welcome lost on 12-13 even though it survives wipes. Attendant is a 1/1 that dies in the same wipe as every payoff it feeds. Smile at Death can bring it back, but then it uses one of Smile's two slots per upkeep, which you'd rather spend on Angel of Destiny, Bishop of Wings or Righteous Valkyrie.
5. **It's a bad topdeck.** On turn 10 or later, which is how long this pod's games go (12-08), it's a 1/1 for 1 that does nothing on that turn.
6. **Combos:** `combos.py --add --near`: baseline 0, 0 new, 0 near.

This verdict doesn't depend on game speed. The 12-08 pod report (turn 10+) only makes point 5 stronger.

## The cut test

- **Standing next cut: Kindred Judgment** (`{5}{W}{W}` Sorcery: "Choose a creature type. Destroy all creatures that aren't of the chosen type."). It has been kept since 12-13 because, naming Angel, it resets a ground board in one card while your fliers survive. Attendant does nothing about the ground, and it would trade interaction for a feeder in a section that's already full. **It doesn't beat Kindred Judgment.**
- **Same role: Authority of the Consuls.** Same mana value and same 1-life trigger on opponents' creatures. Authority also slows opponents' creatures and survives wipes. Attendant doesn't beat it.
- **Seraph Sanctuary:** it's a land. Don't cut a land for a spell.

No card in the list is worse than Attendant at Attendant's job, which confirms the NO.

## Price

$13.06 (Scryfall, fetched 2026-12-14 18:33 UTC), under the $40 cap. Soul Warden, the same effect without "may", is $5.94 (same fetch). **Price played no part in the verdict. It would be NO if the card were free, and the NO applies equally to Soul Warden.**

## What would change it

- **Authority of the Consuls or Bishop of Wings leaves the list.** Then Attendant's coverage stops duplicating cards already in the deck.
- **The deck starts making many non-Angel tokens** while Thune or Lyra, Archangel of Dawn is out. Then the your-side gap matters. If that happens, Ajani's Welcome is still the better card for it (12-13 review), because it survives wipes.

## Sources

- Moxfield: 403. Last sync 2026-11-16T22:56:16.937Z, plus the list the user pasted on 2026-12-14.
- Scryfall `card_facts.py lookup`, 2026-12-14 18:33 UTC: Soul's Attendant, Soul Warden, Bishop of Wings, Righteous Valkyrie, Archangel of Thune, Lyra, Archangel of Dawn, Exemplar of Light, Well of Lost Dreams, Angel of Vitality, Seraph Sanctuary, Authority of the Consuls, Radiant Fountain, Kindred Judgment, Smile at Death, Resplendent Angel, Valkyrie Harbinger, Ob Nixilis, the Ascended, Angel of Destiny.
- EDHREC: card endpoint returned **HTTP 403**. Soul's Attendant isn't on Giada's commander page (the lists there come from 41,000 decks). No inclusion figure was used.
- Commander Spellbook via `combos.py`, 2026-12-14: 0 combos with or without the card.
