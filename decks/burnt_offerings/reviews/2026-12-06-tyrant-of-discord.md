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
