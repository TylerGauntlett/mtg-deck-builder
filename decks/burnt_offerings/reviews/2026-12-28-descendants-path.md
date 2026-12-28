# burnt_offerings: Descendants' Path (NO)

**STALE SYNC:** Moxfield returned HTTP 403 on 2026-12-28. The last synced list is from 2026-12-06T23:40:56.6Z.
This review treats the list the owner pasted on 2026-12-15 as the deck (differences are in the 2026-12-15 Hallowed Fountain review). The key cards to confirm are **Herald's Horn** and **Gathering Stone**.

**Request:** "burnt offerings / Descents' path", read as this deck plus the card Descendants' Path.

Context: Ashling, the Limitless · bracket 2 · no budget cap · unknown rotating 4-player pod.

## Verdict

**NO.** Its free creatures skip Ashling's evoke and copy, it misses about 65% of the time, and no card in the list is clearly worse. The answer would be the same if it were free.

## Verified text (Scryfall, fetched 2026-12-28 17:09-17:11 UTC)

> **Descendants' Path** `{2}{G}` Enchantment
> At the beginning of your upkeep, reveal the top card of your library. If it's a creature card that shares a creature type with a creature you control, you may cast it without paying its mana cost. If you don't cast it, put it on the bottom of your library.
> Ruling: "If you cast a card 'without paying its mana cost,' you can't pay any alternative costs."

> **Ashling, the Limitless**: "Elemental permanent spells you cast **from your hand** gain evoke {4}… Whenever you **sacrifice** a nontoken Elemental, create a token that's a copy of it."

> **Herald's Horn** `{3}`: chosen creature spells cost {1} less; each upkeep, look at the top card and you may put a chosen-type creature into your **hand**.

> **Gathering Stone** `{4}`: chosen-type spells cost {1} less; on entering and each upkeep, look at the top card and you may put a chosen-type card into your **hand**, or put it into your graveyard.

Legal, identity G, not a Game Changer. **Scope:** your upkeep only; needs a creature **you control**; no targets; you choose whether to cast.

## The numbers

- **Hits:** 35 Elementals and changelings in the 99 (37 in the sync, less Ashling and Subterfuge), so about **35% per upkeep**. Their average mana value is 5.1.
- **Over time, with an Elemental always in play:** 3 upkeeps give a 73% chance of at least one hit (1.1 expected); 5 upkeeps give 89% (1.8 expected).

## Steel-man

Three mana for about 1.8 free five-drops over five turns is a good rate. Those creatures are nontoken and **stay** without the {W}{U}{B}{R}{G} keep cost. The 11-30 "three cuts" review also warned against dismissing library casts just because they miss evoke: they are still card advantage. That is counted here.

It also works alongside Horn and Stone. Resolve Path first; if it misses, the card goes to the bottom and the others see a new one. Cavalier of Thorns can put an Elemental on top for it.

## What sinks it

1. **It bypasses the commander.** A free cast from the library gets no evoke, sacrifice or Ashling copy, so its enters trigger fires once instead of twice. Two cards are poor hits: **Wistfulness** does nothing on entering because no mana was spent, and **Slithermuse** only draws when it leaves.
2. **Two cards already look at the top card each upkeep.** Horn and Stone hit at about the same rate, but put the Elemental in hand, where Ashling works. They also discount every Elemental spell, evokes included, even when the look misses. A Path miss does nothing.
3. **It needs an Elemental in play at your upkeep, and this deck's leave.** Evoked originals are sacrificed, and the copies go at end step unless you pay WUBRG. Often that leaves only Ashling. After a wipe, or with an empty board, Path does nothing until you rebuild.
4. **It costs tempo at the wrong time.** Turn 3 is Ashling and turn 4 is the first evoke. Path delays one of them and can't hit until the next upkeep.

**Game length:** this deck's `meta.json` doesn't record it. The same owner reported long games (turn 10+) and common wipes for choir_practice on 12-08. Long games help Path, wipes hurt it, and points 1 and 2 hold either way.

**Consistency:** on 12-02, Gathering Stone replaced Realmwalker for the same reason as point 2.

## Cuts considered

| Card | Why it stays |
|---|---|
| Gathering Stone | Closest in role. Costs {1} more, but it discounts every Elemental, needs no board, looks at once and sends hits to hand |
| Herald's Horn | Same cost as Path, same advantages as Stone |
| Replicator | Reliably keeps an Ashling token for {2} a turn; Path hits about one turn in three |
| Primal Beyond | Its slot belongs to Great Divide Guide (12-22) |

## Community and combos

- EDHREC, 2026-12-28: Path isn't in the lists on Ashling's page, whose enchantment list goes down to 1,556 decks (about 5%). Horn is in 28.8% (8,903/30,934) and Gathering Stone in 13.0% (4,027/30,896).
- Path's own page is led by Pantlaza (47.4%), The First Sliver (32.2%) and Gishath (22.5%). Ashling isn't among its top 24 commanders.
- Commander Spellbook: baseline 0, 0 new, 0 near.

## Price

$1.19 (Scryfall, 2026-12-28 17:10 UTC). Not a factor.

## Better candidate for the role

**Kindred Discovery** `{3}{U}{U}`: "Whenever a creature you control of the chosen type enters or attacks, draw a card." With Ashling, each evoke draws **two** cards (original and copy), so it multiplies the engine. It is in 16.1% of Ashling decks (4,995/30,934). $7.62 (2026-12-28 17:11 UTC). **Not fully reviewed:** it costs 5 mana and no cut has been named.

## What would change this

- Horn and Stone have both left the deck.
- You usually have a board of Elementals that stay in play at your upkeep, rather than evoking and losing them.
