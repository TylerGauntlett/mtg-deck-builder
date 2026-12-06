# Tyrant of Discord: burnt_offerings review (2026-12-06)

**Verdict: NO.** Each trigger takes one land for certain, plus a random nonland permanent less than one time in two on average. With Ashling and the doublers, that makes it a land-destruction card in a bracket-2 deck. It's also less reliable removal than the seven Elemental removal cards the deck already runs, and there's no slot for it.

## Inputs

- Moxfield list: last updated **2026-12-06T13:28:54.14Z** (synced this session, exit 0).
- Price: **$1.69**, Scryfall fetched **2026-12-06 16:02 UTC**. Price doesn't affect the verdict: it would be NO if the card were free.
- EDHREC: **3,552 / 29,457 Ashling, the Limitless decks (12.1%)**.
- Commander Spellbook: 0 new combos.

## Verified text

**Tyrant of Discord** {4}{R}{R}{R}, Creature — Elemental 7/7: "When this creature enters, target opponent chooses a permanent they control at random and sacrifices it. If a nonland permanent is sacrificed this way, repeat this process."
Ruling: "the opponent will keep sacrificing permanents until they sacrifice a land." Only one opponent is affected per trigger.

## Best case

- Evoke it for {4} through Ashling. That's two triggers (the original, then the token copy), plus a hasty 7/7 token. Yarok and Twinflame Travelers each double the trigger, for up to 4–8 triggers.
- The sacrifice doesn't target the permanent, so it gets around hexproof, ward and protection.
- Spot removal is one of the deck's thin roles.
- Muldrotha and Horde of Notions can recast it from the graveyard.

## Attack

- **Each trigger is mostly a land.** The process ends on the first land sacrificed. If an opponent has L lands and N nonland permanents, each trigger takes about N/(L+1) nonland permanents on average, then one land. A typical mid-game board with 7 lands and 6 nonland permanents gives **about 0.75 random nonland permanents and 1 land per trigger**. Opponents' tokens, Treasures and mana rocks make it more likely that the random pick misses the real threat.
- **The house rule.** `meta.json` says "No mass land denial (bracket 2)." One trigger takes one land, which isn't mass land denial. But the deck's best line is Ashling + Yarok + Twinflame, which takes 4–8 lands, all spread over at most 3 opponents and possibly focused on one. That's mass land denial by repetition, it can happen every game, and it's the kind of play a bracket-2 table objects to. That's the reason I'm not treating the Ashling copy as an upside here.
- **The removal role is already covered.** The deck runs seven Elemental removal cards that each choose their target: Shriekmaw ("destroy target nonartifact, nonblack creature", evoke {1}{B}), Lamentation, Fury, Wistfulness, Titan of Industry, Foundation Breaker and Ingot Chewer. On top of those are Path to Exile, Swords to Plowshares and Fell the Profane. Tyrant's random pick is worse at the job those cards do, and the hexproof edge doesn't make up for picking at random.
- **No slot.** Sunderflock takes Return of the Wildspeaker's slot. The other cut candidates were each kept in earlier reviews for specific reasons (see `2026-12-06-havoc-eater.md`).
- **Speed check:** none of this depends on how fast games go.

## Counter-proposal

None. The Elemental-removal search (`t:elemental (o:"destroy target" or o:"exile target") o:enters`) shows the deck already runs the strong options. If spot removal ever gets a slot, the standing pointer is Infernal Grasp from `2026-12-02-ecl-four.md`.

## Revision (2026-12-06, later): what "mass land denial" actually means

The owner asked how mass land denial is defined. The official definition is in WotC's "Introducing Commander Brackets (beta)" article, 2025-02-11 (https://magic.wizards.com/en/news/announcements/introducing-commander-brackets-beta). The 2025-04-22 update leaves it unchanged:

> "These cards regularly destroy, exile, and bounce other lands, keep lands tapped, or change what mana is produced by four or more lands per player without replacing them."

The article's examples are Armageddon, Ruination, Sunder, Winter Orb and Blood Moon. Its closing gloss is broader: "any cards and common game plans that mess with several of people's lands or the mana they produce should not be in your deck if you're seeking to play in Brackets 1–3."

**Tyrant measured against that definition:**
- **Each trigger takes exactly one land** from one targeted opponent, because the process stops at the first land sacrificed. Sacrifice isn't one of the listed verbs, but it's the same outcome as destroy.
- **The threshold is four or more lands per player.**
  - Base case through Ashling: 2 triggers, so at most 2 lands. **Not mass land denial.**
  - With Yarok or Twinflame: 4 triggers. Spread across three opponents, that's still under the threshold for each of them. Aimed at one opponent, it's 4 lands from that player, which meets the threshold for that one player.
  - With both doublers: up to 8 triggers.
- **"Regularly" and intent.** The article says intent matters. Tyrant only reaches the threshold when you have a doubler out *and* choose to aim every trigger at one player.

**Correction.** The original review said the Ashling + Yarok + Twinflame line is "mass land denial by repetition". That treated the worst case as the normal case. By the written definition, Tyrant is **not** a mass land denial card. It can be *played* as targeted land destruction on one player, and that's a choice you make in the game, not a deck-building violation. **The house-rule veto is withdrawn.**

**The verdict stays NO, for the reasons that never depended on the veto.**
- **The random pick.** About 0.75 nonland permanents and 1 land per trigger on a typical board. That's worse removal than the seven Elemental removal cards the deck already runs, which choose their own targets.
- **No slot.** The four swaps from today's batch take every slot that can be cut.

**What would change it:** if you want land pressure as a deliberate sub-plan, it becomes a taste call. But the "it's illegal for this bracket" argument doesn't hold.
