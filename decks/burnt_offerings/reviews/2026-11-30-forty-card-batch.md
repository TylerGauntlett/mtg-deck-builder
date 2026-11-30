# Burnt Offerings — 40-card candidate batch (2026-11-30)

- Deck synced from Moxfield, last updated **2026-11-30T03:57:02.153Z** (100 cards, 40 lands, avg MV 4.25 non-land).
- Commander: Ashling, the Limitless. Bracket 2 (no Game Changers, no 2-card infinites). No budget cap.
- Prices: Scryfall, fetched **2026-11-30 04:11–04:14 UTC**.
- EDHREC: Ashling, the Limitless commander page (~29,035 decks).
- Commander Spellbook: `combos.py --add` found **0** new combos for Twinflame Travelers, Replicator, Jenova, Grave Sifter, Flickering Hound. Baseline is also 0, so the bracket 2 no-infinite rule holds.
- No candidate is a Game Changer. All are legal and inside the colour identity.

## The engine everything is judged against

Ashling: "Elemental permanent spells you cast **from your hand** gain evoke {4}." Also: "Whenever you **sacrifice a nontoken Elemental**, create a token that's a copy of it… gains haste… At the beginning of your **next end step, sacrifice it** unless you pay {W}{U}{B}{R}{G}."

So the best candidates either (a) multiply that trigger, (b) turn the temporary hasty token into something lasting, or (c) are Elementals with a strong enters ability for 4 mana, cast twice.

Scope notes that decided verdicts:
- A token copy is **not cast**. So "if {G}{G} was spent" Incarnations (Wistfulness, Emptiness) do **not** fire on the Ashling token.
- Ashling's evoke applies to cards cast **from hand** only. Cards cast from the library top (Realmwalker) or put onto the battlefield (Celestial Reunion, Kindred Summons) don't get it.
- Ashling only copies **nontoken** Elementals, so a token-copying loop can't go infinite.

## Recommended adds (spells), each with its cut

| Add | Cut | Why |
|---|---|---|
| **Twinflame Travelers** ($0.23) | Hoofprints of the Stag | "If a triggered ability of **another Elemental you control** triggers, it triggers an additional time." Ashling is an Elemental Sorcerer, so each evoke makes **two** token copies, and every Elemental enters ability fires twice per instance: Mulldrifter, Shriekmaw, Fury, Risen Reef, Omnath ×2. It stacks with Yarok. This is the deck's best multiplier. 74.7% EDHREC inclusion (21,467/28,734). Hoofprints is the slowest card-advantage piece in the list and isn't copied by anything. |
| **Wistfulness** ($2.73) | Bane of Progress | Same job (artifact/enchantment removal), but **one-sided**. Bane says "destroy **all** artifacts and enchantments", which here means your own Sol Ring, Arcane Signet, Fellwar Stone, Chromatic Lantern, Timeless Lotus, Abundant Growth, Fertile Ground, Garruk's Uprising, Springleaf Parade, Descendants' Fury, Cream of the Crop and Hoofprints (12 cards). A ruling says Wistfulness checks mana spent on the **total cost**, so paying Ashling's evoke {4} with GGUU gets **both** modes (exile + draw 2, discard 1). The token copy gets neither, but it is a hasty 6/5. 16.6% inclusion. |
| **Swords to Plowshares** ($1.27) | Crib Swap | Same role: instant creature exile. 1 mana instead of 3. Removal count is unchanged. 28.5% inclusion. |
| **Replicator** ($1.65) | Realmwalker | "{2}, {T}: Create a tapped token that's a copy of target token you control." Rulings: if the target token is a copy, the new token is a copy of that card, and its enters abilities trigger. Ashling's end-step sacrifice is tied to the original token, so **the Replicator copy is permanent**. Every turn the deck evokes, you keep a permanent copy and get another enters trigger. Other token makers it can copy: Vernal Sovereign, Elemental Spectacle, Omnath (Rage) 5/5s, Titan's Rhino, changelings. Realmwalker casts Elementals from the **library top**, where Ashling's evoke doesn't apply. That makes it the weakest Elemental-support card in the list. |
| **Shinestriker** ($0.22) | Distant Melody | Vivid: "draw cards equal to the number of colors among permanents you control." Evoked through Ashling for {4} generic (so the UU doesn't matter), it draws X twice: once for the original, once for the token. With Twinflame, four times. Distant Melody also costs 4 and draws a similar amount once, and it isn't an Elemental. 31.4% inclusion. |
| **Jenova, Ancient Calamity** ($1.12) | Cream of the Crop | At beginning of combat, put counters on another creature and it becomes a Mutant. "Whenever a Mutant you control **dies during your turn**, you draw cards equal to its power." The Ashling token is sacrificed at **your** end step. Make the token precombat, target it with Jenova, and it draws cards equal to its power +1 at end step, e.g. Titan 8, Impulsivity 8, Maelstrom Wanderer 8, Belonging 7. That turns the commander's built-in cost into a draw engine. It's not on EDHREC's Ashling list, so this is a deck-specific read: nobody plays it here because it's an off-type Alien, not because the interaction fails. Cream of the Crop only orders cards and gives no card advantage. |
| **Graveshifter** ($0.26) | Haunting Voyage | Changeling makes it an Elemental, so it gets evoke {4} through Ashling. The original returns a creature you sacrificed earlier. The token copy returns Graveshifter itself, so it repeats every turn for 4 mana (Twinflame: up to 5 creatures). Haunting Voyage is a one-time, non-Elemental {B}{B} 6-drop. *(Added in revision.)* |
| **Gardenize** ($0.81) | Fellwar Stone | Counts deaths of creatures **you control** and keeps the counters permanently. Each evoke is +2 {G} every turn from then on (original + end-step token). Board wipes also add counters. The only ramp piece that grows with the commander. Fellwar Stone is a flat +1, and the new duals cover its fixing. *(Added in revision.)* |

Net curve: adds MV 4+5+1+2+6+4+4+3 = 29, cuts 2+6+3+3+4+2+6+2 = 28. Removal stays the same (Swords↔Crib, Wistfulness↔Bane). Recursion stays the same (Graveshifter↔Haunting Voyage). Ramp stays at 17 pieces (Gardenize↔Fellwar Stone). That's 8 spell swaps and 6 land swaps in total.

**Cut runners-up** (cut these instead if you disagree): Selvala, Heart of the Wilds (symmetric draw, but huge mana; spared because ramp would drop), Kindred Summons (7 mana, but its creatures stay and their enters abilities fire), Descendants' Fury (spared: it **sacrifices** a nontoken Elemental, which triggers Ashling). Also spared: Ingot Chewer (evoke {R} through Ashling = two artifact kills for 1 mana).

## Recommended land swaps (land for land; count stays 40)

There are 14 always-tapped lands: Frontier Bivouac, Jungle Shrine, Opulent Palace, Path of Ancestry, Raging Ravine, Rain-Slicked Copse, Sandsteppe Citadel, Savage Lands, Seaside Citadel, and five Thriving lands.

| Add | Price | Cut |
|---|---|---|
| **Godless Shrine** (W/B: the deck's two thinnest colours) | $7.46 | Thriving Heath |
| **Blood Crypt** | $7.45 | Thriving Moor |
| **Hallowed Fountain** | $7.39 | Thriving Isle |
| **Watery Grave** | $8.41 | Rain-Slicked Copse |
| **Sundown Pass** (R/W; untapped once you have 2 other lands) | $2.59 | Thriving Bluff |
| **Stormcarved Coast** (U/R) | $3.06 | Thriving Grove |

Shocks: 33.8% / 31.6% / 25.2% / 21.0% inclusion. Each colour gets roughly +3 sources, minus the Thriving land's main colour and its chosen colour, so colour counts stay about the same and six lands stop entering tapped. Paying WUBRG to keep tokens rewards untapped duals. Small bonus: Crypt, Grave and Fountain are Mountain/Island, which Eclipsed Flamekin can reveal.

## NO

- **Eclipsed Flamekin**, **Shimmercreep**: already in the deck.
- **Grave Sifter** ($9.44, 28.5%): "**each player** chooses a creature type and returns any number…". Ashling's token copy makes it happen twice, so 3 opponents each get two refunds. Recursion is already deep (Greenwarden, Muldrotha, Horde of Notions, Haunting Voyage), and Haunting Voyage is one-sided. Still NO if it were free.
- **Leyline of the Guildpact** ($4.63): turns every land into a source of every colour, but Chromatic Lantern already does exactly that, and the new duals fix the rest. Only 3 vivid payoffs (Faeburrow Elder, Shimmercreep, Elemental Spectacle, plus Shinestriker). Closest miss among the fixers.
- **Ashling, Rekindled** (26.2%): 2-mana ramp/rummage, but ramp is already 17 pieces. Additive.
- **Tanufel Rimespeaker**: draw on MV4+ casts (35 spells qualify), but it has no enters trigger, so evoking does nothing, and draw is covered better by Shinestriker and Jenova.
- **Counterspell / Negate**: the deck taps out for its own plan every turn. Counterspell's UU is hard on a Green-heavy base (31 G sources).
- **Generous Gift**: catch-all removal, but artifact/enchantment removal is already 4 deep (5 with Wistfulness), and creature removal is 7 deep.
- **Emptiness**: W/B hybrid on the thinnest colours. The token copy gets neither mode, and the MV ≤3 reanimation targets are weak.
- **Flickering Hound**: flickering an Ashling token exiles it for good, and evoked Elementals are already gone. Too few targets that stay on board. Non-Elemental 4-mana 2/2.
- **Simulacrum Shaper, Tender Wildguide, Mutable Explorer, Yasharn, Warp Speed**: ramp/fixing, already 17 deep.
- **Celestial Reunion**: puts the card onto the battlefield, so no evoke and no Ashling copy. Pays full mana.
- **Kulrath Zealot, Molimo, Phylath**: fine evoke-{4} bodies but additive. Phylath counts **basics** (16 in the deck).
- **Mirror Universe Intrusion, Peel from Reality, The Destruction of Praxis**: off-plan. Praxis is a third, symmetric wipe that kills your own board.
- **Botanical Sanctum** (GU is already the deepest pair), **Elegant Parlor** (tapped, same as the lands it would replace), **Terramorphic Expanse** (tapped basic fetch, a sideways move from Thriving), **Room of Refuge** (tapped, one colour), **Temporal Anomaly** (colourless).

## Unsure

- Jenova is a deck-specific read with no EDHREC backing. Play-test it. If you usually pay WUBRG to keep your tokens, it draws less.
- Six land swaps plus six spell swaps is a big change at once. If you phase it, start with Twinflame and Replicator (the multipliers), then the shocks.

## Revision: Graveshifter (not Grave Sifter)

The user meant **Graveshifter** ({3}{B} Shapeshifter, changeling. "When this creature enters, you may return target creature card from your graveyard to your hand." $0.26, fetched 2026-11-30 04:21 UTC. 11.9% EDHREC inclusion, 3,460/29,035 Ashling decks. Spellbook: 0 new combos.) The Grave Sifter NO above still stands for Grave Sifter.

**Verdict: ADD, cut Haunting Voyage.**

- Changeling makes it an Elemental, so Ashling gives it evoke {4} when cast from hand, and Ashling copies it when it's sacrificed.
- **The loop:** evoke it for {4}. The original's enters trigger returns a creature you sacrificed earlier (e.g. an evoked Mulldrifter or Shriekmaw). Ashling's rulings let you order the evoke sacrifice before the enters trigger resolves. The original goes to the graveyard, and the token copy's enters trigger can **return the original Graveshifter itself**. Net result for 4 mana: a sacrificed creature back, plus Graveshifter back in hand to do it again next turn. It's limited by mana and only copies nontoken creatures, so it isn't infinite and stays bracket-2 legal.
- With Twinflame Travelers the original and both tokens trigger twice: up to 5 creatures back plus Graveshifter itself.
- Redundancy: Greenwarden of Murasa can run the same loop (returns any card, but it's a GG 6-drop with the same evoke {4}). That makes two copies of the deck's best repeatable recursion, not five. Muldrotha and Horde of Notions are separate engines.
- The cut: Haunting Voyage is the same role, but a one-shot, non-Elemental 6-drop with {B}{B} that Ashling can't touch. It was spared earlier only in comparison with the symmetric Grave Sifter. Against a repeatable engine at 4 mana, it loses.

## Revision: Gardenize

Gardenize {1}{G}{G} enchantment: "Whenever a creature **you control** dies, put a charge counter on this enchantment. At the beginning of your first main phase, add {G} for each charge counter." $0.81, fetched 2026-11-30 04:50 UTC. 5.1% inclusion (308/6,016; a new card, small sample). Spellbook: 0 new combos.

**Verdict: ADD, cut Fellwar Stone** (runner-up cut: Fertile Ground).

- The counters are permanent, and the trigger covers your own creatures. Each Ashling evoke kills two of your creatures: the evoked original, and the token at your end step unless you pay WUBRG. That's +2 {G} every turn **for the rest of the game**, from one evoke. Board wipes also feed it, so it helps you recover from Blasphemous Act or Shatter the Sky.
- It's a growing engine, not +1 mana. The deck already has 17 ramp pieces, but every one is a flat +1 or +2. This is the only ramp piece that grows with the commander's main action.
- Limits: the mana is green only and arrives only in your first main phase, so it can't pay the WUBRG end-step keep cost or be held up. It can pay Ashling's evoke {4} (generic) and everything else the deck casts on its own turn. That's exactly when the deck wants to spend.
- Worst case: drawn turn 12 on an empty board, it does nothing until something dies. In this deck, things die every turn.
- The cut: Fellwar Stone is a flat +1 whose colours depend on opponents' lands. The six dual-land swaps cover most of its fixing role.

## Revision: Avacyn, Angel of Horror

{5}{B}{B}{B} legendary 8/8 Angel with flying and deathtouch: "Whenever Avacyn or another **nontoken** creature you control dies, return that card to the battlefield under your control at the beginning of the next end step." $12.64, fetched 2026-11-30 05:10 UTC. Not in EDHREC's top cards for Ashling. Spellbook: 0 combos completed, 0 near-misses.

**Verdict: ADD, cut Kindred Summons.**

- **Every evoke becomes permanent.** Evoke an Elemental: its enter trigger fires, the sacrifice makes the Ashling token (fires again), and Avacyn returns the original at end step (fires a third time). The original then stays, because it wasn't cast and evoke doesn't apply. Examples: Shriekmaw kills 3 creatures, Mulldrifter draws 6, Fury deals 12 damage split across targets. Twinflame doubles each of those. Ashling turns evoke into temporary value, and Avacyn makes the original stay.
- **It makes the deck's two wipes one-sided.** Blasphemous Act and Shatter the Sky kill your nontoken creatures too, and Avacyn returns all of them, including herself ("Avacyn or another").
- **Feeds Gardenize:** every death still adds a counter.
- **No loop:** the creature returns at the *next* end step and Ashling only copies nontoken creatures, so there's no infinite. Confirmed by Spellbook. Bracket 2 is fine.
- **Costs:** 8 mana with {B}{B}{B}, and she's not an Elemental, so she can't be evoked or copied. You have to hard-cast her. Black has about 22 land sources after the shock swaps, plus Lantern, Signet and Jegantha, and 17 ramp pieces plus Gardenize. Still, this is the top of the curve, and she'll draw removal. If she's answered, the deck goes back to normal; it doesn't lose anything it had before.
- **The cut:** Kindred Summons is also a 7-mana top-end card. It was spared earlier because "its creatures stay and their enter abilities fire". Avacyn does that same job every turn instead of once, so that reason now favours the swap.
- Price: $12.64. That's the most expensive single add in this review. The verdict doesn't rest on price, and there is no budget cap.

### Avacyn: revised to NO (keep Kindred Summons)

The user expects she would be exiled right away. I under-weighted this point the first time: **Avacyn has no enter or cast trigger, so she gives no value until she survives a turn cycle.** You spend 8 mana, which is the whole turn, and get nothing back if she's answered. She only answers to exile and bounce, but every pod deck brings those, and an 8/8 legendary flier is the obvious target.
- Her resilience is narrower than it first looks. She returns **herself** if she dies ("Avacyn or another nontoken creature"), so destroy effects, damage, sacrifice effects and wipes don't stop her. Only exile (Swords, Path), bounce, and tuck effects (putting her into the library) work.
- Kindred Summons, the card she would replace, is an instant that pays out on resolution and can't be removed after it resolves. Kindred Summons is a sure one-time payoff; Avacyn is a bigger repeating payoff that needs to survive. Against a pod that is expected to exile her, the sure one wins.
- **Would change:** if your opponents' removal turns out to be mostly destroy-based. Or a play pattern of holding her until you can cast her **and** evoke in the same turn (12+ mana), which makes her a very late card.
- None of this rests on price. It would be NO even if she were free.

## Revision: The Soul Stone

{1}{B} legendary indestructible artifact. "{T}: Add {B}." "{6}{B}, {T}, Exile a creature you control: Harness The Soul Stone." Once harnessed: "At the beginning of your upkeep, return target creature card from your graveyard to the battlefield." Not a Game Changer (Scryfall `game_changer: false`). Spellbook: 0 combos, 0 near-misses. Not in EDHREC's Ashling list. Overall EDHREC rank 797.

**Verdict: ADD, cut Fertile Ground** (Fertile Ground was already the runner-up cut for Gardenize).

- **It's useful as soon as you cast it.** At 2 mana it's a mana rock for black, one of the deck's thinnest colours. That passes the test Avacyn failed: removing it doesn't cost you a wasted turn.
- **The harness cost is close to free here.** "Exile a creature you control" can be the Ashling token, which is about to be sacrificed anyway. You can activate it in response to the end-step sacrifice trigger.
- **Once harnessed, it reanimates a creature every turn, permanently.** Every evoke puts an Elemental in the graveyard. Each upkeep one comes back to the battlefield, fires its enter trigger, and **stays** (it wasn't cast, so no evoke). With Twinflame, that trigger fires twice. Compare Haunting Voyage, which was cut: 2 creatures once, for 6 mana.
- **Indestructible**, so wipes and destroy-based artifact removal can't kill it. Only exile or bounce answer it, and opponents usually save those for creatures.
- **Worst case:** in your opening hand it's a 2-mana rock. Drawn on turn 12 with an empty board, harnessing it needs a creature to exile, and you need creature cards in the graveyard. This deck fills its graveyard every turn.
- **The cut:** ramp for ramp, so ramp stays at 17. Fertile Ground's any-colour fixing is mostly replaced by the six dual lands.
- **Price: $77.07** (fetched 2026-11-30 05:20 UTC). By far the most expensive card in this review, and almost certainly why the community doesn't run it here. The deck has no budget cap. The verdict doesn't rest on price: it's an ADD whatever it costs, and the price is your call.

## Revision: Malakir Rebirth and Unbury

Prices fetched 2026-11-30 16:18 UTC.

### Malakir Rebirth // Malakir Mire: ADD, cut Raging Ravine (land slot)

- Front face, {B} instant: "Until end of turn, that creature gains 'When this creature dies, return it to the battlefield tapped under its owner's control.'" Back face: a land that enters tapped and taps for {B}. $11.28. Not in EDHREC's Ashling list. Overall rank 232.
- **What it does with evoke:** let the enter trigger resolve, then cast Rebirth on the creature with the sacrifice trigger still on the stack. When it's sacrificed, Ashling makes the token copy (enter trigger fires again), **and** the original returns and stays: it wasn't cast, so no evoke. Its enter trigger fires a third time, and Gardenize gets a counter. That's a one-time version of what Avacyn would have done, for 1 mana, at instant speed, with nothing left on the board to remove. It also protects a key creature against removal or a wipe.
- **It's a land when you need one.** It costs a land slot, not a spell slot. Raging Ravine is the weakest remaining tapped land: two colours (R/G), and both are already deep (G has 31 sources). Malakir Mire adds a source of black, the deck's thinnest colour. Land count stays 40.
- Price: $11.28. The verdict doesn't rest on it.

### Unbury: NO

- {1}{B} instant: return one creature card, or "two target creature cards that share a creature type" from your graveyard to your hand. $0.17. 1.5% inclusion (423/28,938).
- It's good on paper here: two Elementals back for 2 mana. But it's a one-time effect in a category that's now five deep: Greenwarden, Muldrotha, Horde of Notions, Graveshifter (repeats every turn), The Soul Stone (every upkeep). It adds one more recursion piece; it doesn't fill a gap.

## Revision: Feign Death, Not Dead After All, Undying Malice

All are {B} instants with the same effect as Malakir Rebirth: the creature returns to the battlefield tapped when it dies, giving three enter triggers per evoke. Prices fetched 2026-11-30 16:26 UTC. None is in EDHREC's Ashling list.
- **Undying Malice** ($0.38) and **Feign Death** ($1.05) have identical text: return "with a +1/+1 counter on it."
- **Not Dead After All** ($1.44): "target creature you control". Returns with a Wicked Role (+1/+1; each opponent loses 1 life when it goes to the graveyard).

**Verdict: ADD one, Undying Malice, cut Return of the Wildspeaker. NO on the other two.**
- The difference from Malakir Rebirth: Rebirth costs a land slot, so it's almost free. These cost a **spell** slot. One is worth it: for 1 card and 1 mana you get an extra enter trigger, plus a creature that stays, plus protection against removal and wipes. With Twinflame, the returned creature's enter trigger fires twice.
- Diminishing returns past one: each copy needs an evoke (or a threatened creature) the same turn, and it has no effect without one. Two of these tricks plus Rebirth is enough; four would leave dead draws.
- Undying Malice over Feign Death: same card, cheaper. Over Not Dead After All: the Role's 1-point drain doesn't matter here.
- The cut: Return of the Wildspeaker is the weakest of the remaining instants. The deck's card draw has improved this session (Shinestriker, Jenova, Wistfulness). Runner-up cuts: Springleaf Parade (spared to keep ramp at 17), Elemental Spectacle (a 6-mana finisher).

## Revision: Celestial Reunion and Phylath reconsidered

The user pushed back on both earlier NOs.

### Celestial Reunion: revised to ADD, cut Descendants' Fury

- I rejected it because "puts it onto the battlefield, so no evoke and no Ashling copy." That missed two points. (1) **It's the deck's only tutor.** The list has none (Eclipsed Flamekin only digs 4 cards). (2) **Some Elementals are better staying on the battlefield than evoked:** Twinflame Travelers, Yarok, Risen Reef, Omnath ×2, Avenger, Mass of Mysteries, Horde of Notions, Muldrotha. Reunion puts the engine piece into play permanently, for its mana value + 1. Twinflame costs 5, Yarok 6.
- **You can almost always pay the behold cost** (ruling: reveal from hand, choose creatures you control, or one of each). About 35 of the 99 are Elemental creatures after the swaps, and **Ashling herself is one on the battlefield**. With Ashling out, you need only one more Elemental in hand or in play.
- Not a Game Changer. A conditional tutor is fine for bracket 2. $1.07 (fetched earlier today). 4.1% inclusion (1,188/28,868).
- **The cut:** Descendants' Fury. I spared it earlier because it "sacrifices a nontoken Elemental, which triggers Ashling". On re-reading, it sacrifices a creature that dealt combat damage. This deck's attackers are mostly the hasty Ashling **tokens**, and Ashling doesn't copy tokens. So the interaction I spared it for rarely happens. Runner-up cut: Elemental Spectacle.

### Phylath, World Sculptor: still NO

- The user's point holds: the enter trigger multiplies. Evoked through Ashling it fires twice, with Twinflame four times (Yarok doubles further), and the Plants go well with Vernal Sovereign, Jubilation and Springleaf Parade (which makes creature tokens tap for mana).
- But the effect counts **basic lands only**: "a 0/1 green Plant for each basic land you control". The deck has 16 basics in 40 lands. A realistic turn-6 board has about 3–4 basics, so 6–8 Plants per evoke.
- **Avenger of Zendikar is already in the deck** and does the same thing counting **every** land. It gets the same evoke and Twinflame multiplication, so it makes roughly twice the Plants. Phylath is a weaker second copy of an effect the deck already has. It's not a new engine.
- Phylath's own landfall (four +1/+1 counters on a Plant) needs it to stay on the battlefield, so the evoke line doesn't use it. Celestial Reunion could fetch it to stay (X=6, 7 mana), but at that point Reunion is better spent on Twinflame or Avenger.
- **Would change:** if the deck shifted toward basics (e.g. cutting taplands for basics), or if you added more go-wide payoffs that make the second Plant maker worth a slot.

## Revision: new cut for Malakir Rebirth (Raging Ravine already gone)

Re-synced from Moxfield: last updated **2026-11-30T17:15:28.89Z**. 100 cards, 39 lands. That count includes the new Fell the Profane // Fell Mire.

Lands now in the deck that weren't in the original review: Mystic Monastery (tapped U/R/W), Fell the Profane // Fell Mire (B; pay 3 life or it enters tapped), Baxter Building. Raging Ravine, Ancient Ziggurat, Opal Palace, Rain-Slicked Copse and all five Thriving lands are out. The Soul Stone and Undying Malice aren't in the list (yet).

**Malakir Rebirth now replaces Baxter Building.**
- Baxter Building: "{T}: Add {C}. {4}, {T}: Add four mana in any combination of colors. {4}, {T}: Draw a card. Activate only if you control a creature with toughness 4 or greater." It's the only land left in the deck that makes **only** colourless mana unless you pay 4 into it. Its colour ability is net zero mana, and the draw costs 5 in total. It's a sink for extra mana in a 5-colour deck whose limit is coloured mana (WUBRG to keep tokens).
- Malakir Mire adds a black source, the deck's thinnest colour, in the same slot. The front face is the triple-trigger evoke trick. Land count stays 39.
- Trade-off: Mire enters tapped, while Baxter enters untapped. Accepted, because Baxter's untapped mana is colourless.
- **Runner-up cuts** (all enter tapped, but each makes three colours, so cutting one costs more fixing): Mystic Monastery, Seaside Citadel. Basics are spared because Cultivate, Kodama's Reach and Celestial Reunion lines want them.

### Correction: Baxter Building stays; Malakir Rebirth replaces Seaside Citadel

The user pointed out that Baxter's "{4}, {T}: Add four mana in any combination of colors" is real fixing. It turns colourless mana (Sol Ring, Baxter's own {C}, Abundant Countryside) into any colours, including the WUBRG needed to keep tokens. I had judged it on net mana gained and not on fixing. It stays.

New cut: **Seaside Citadel** (tapped, G/W/U). Land colour sources from the 17:15 Moxfield sync: G 23, U 18, R 18, W 17, B 17. Seaside Citadel's colours include green, the deck's deepest. Mystic Monastery (U/R/W) has no green, so cutting it would cost more where the deck is thinner. After the swap: G 22, U 17, R 18, W 16, B 18. Black, the joint-thinnest colour, gains a source. Lands stay at 39. Both lands enter tapped, so there's no tempo change.
