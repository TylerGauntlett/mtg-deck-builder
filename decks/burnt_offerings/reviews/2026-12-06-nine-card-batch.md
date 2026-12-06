# Nine-card batch: burnt_offerings review (2026-12-06)

Candidates: Havoc Eater, Kindle the Inner Flame, Living Death, Molten Echoes, Panharmonicon, Promise of Loyalty, Rumbleweed, Tyrant of Discord, Urza's Incubator.

Judged against `2026-12-06-shape.md` (written in the same session). Five of the nine already have rulings from earlier reviews. Each of those was re-examined against the current list and the new shape, not just carried forward.

## Inputs

- Moxfield list: last updated **2026-12-06T16:29:09.223Z** (sync exit 0, 100 cards, 90 distinct).
- Prices (Scryfall, fetched **2026-12-06 16:31 UTC**): Urza's Incubator $20.13, Living Death $5.90, Panharmonicon $6.28, Molten Echoes $5.85, Rumbleweed $2.55, Tyrant of Discord $1.69, Havoc Eater $1.53, Promise of Loyalty $0.25, Kindle the Inner Flame $0.18. Cuts: Fellwar Stone $3.26, Time Wipe $0.26, Primal Beyond $0.20 (16:36 UTC). **No verdict below rests on price.** Each would stand with every card free.
- Game Changers: none of the nine.
- EDHREC, share of Ashling, the Limitless decks (of ~29,457): Panharmonicon 30.1%, Rumbleweed 18.6%, Tyrant 12.1%, Molten Echoes 11.1%, Havoc Eater 7.7%, Kindle 5.1%. Living Death and Promise of Loyalty don't appear among Ashling's top commanders on their card pages. The Urza's Incubator card page returned **HTTP 403**, so there's no figure for it.
- Commander Spellbook (`combos.py --add`, baseline 0):
  - **Molten Echoes completes a combo: Horde of Notions + Jegantha + Molten Echoes** (infinite ETB/LTB/death triggers). Details below.
  - Panharmonicon: near-miss with Palinchron (two-card infinite, not in the deck).
  - Urza's Incubator: 0 new. Four near-misses need **Catalyst Elemental** or **Dark Ritual** with Ashling + Incubator + Greenwarden/Graveshifter.
  - Kindle: near-misses need Naru Meha or Mirror-Mad Phantasm.
  - All others: 0, with no near-misses.

## Verdicts

| Card | Verdict | Prior ruling |
|---|---|---|
| **Urza's Incubator** | **ADD, cut Fellwar Stone** | new |
| **Promise of Loyalty** | **ADD, cut Time Wipe** | ADD on 12-01, then shelved on 12-02 when Time Wipe took the slot. Reaffirmed |
| **Living Death** | **ADD, cut Primal Beyond** | new |
| Molten Echoes | **NO** (bracket: it completes a 3-card infinite already in the deck) | new |
| Panharmonicon | **NO** | NO on 12-05. Re-examined: holds |
| Kindle the Inner Flame | **NO** | NO on 12-06. Re-examined: holds |
| Rumbleweed | **NO** (taste swap with Jubilation at most) | NO on 12-06. Re-examined: holds |
| Havoc Eater | **NO** | NO on 12-06. Re-examined: holds |
| Tyrant of Discord | **NO** | NO on 12-06. Re-examined: holds |

The batch, modelled as a whole: 9 adds would need 9 cuts. The shape review finds exactly **three** genuinely cuttable slots, and each one is replaced in kind: a flat rock for a cost reducer, a restricted land for a capitalization spell, and a destroy wipe for a sacrifice wipe. Past those three, every cut candidate (Jenova, Descendants' Fury, Ingot Chewer, Replicator, Counterspell, Abundant Growth) has a specific defence in an earlier review that still holds. That cap is the main finding for the batch.

---

## Urza's Incubator: ADD, cut Fellwar Stone

**Verified text:** {3} Artifact. "As this artifact enters, choose a creature type. Creature spells of the chosen type cost {2} less to cast." Ruling: "Multiple Incubators are cumulative."

**The rule that makes it work:** Ashling's ruling says: "To determine the total cost of a spell, start with the mana cost or alternative cost you're paying (such as an evoke cost), add any cost increases, then apply any cost reductions." Evoke {4} is all generic, so with Elemental chosen, **every evoke costs {2}**. Gathering Stone (on Elemental, "cost {1} less") stacks, which makes it **{1}**.

**What that does, by card (verified):**
- **Greenwarden of Murasa / Graveshifter loop:** evoke, then the token's enters trigger returns the original to hand, then evoke again. That's {2} per loop ({1} with Gathering Stone) instead of {4}. Each loop is two Elemental deaths, so 6 damage with Omnath, Locus of Rage, 12 with Twinflame, and doubled again with Collective Inferno.
- **Hard casts:** Twinflame Travelers costs {U}{R}, Yarok {B}{G}{U}, Risen Reef {G}{U}, Smokebraider and Flamebraider {R}. Avenger of Zendikar and Omnath, Locus of Rage drop by 2.
- **Sunderflock:** already {0}–{1}. No change there, but the mana Incubator saves goes into the WUBRG keep cost.
- 37 of 63 non-land cards are Elemental creatures or changelings.

**Attack.**
- *Not an Elemental:* no evoke, and no Ashling copy. Celestial Reunion can't find it. It's a non-creature 3-drop that does nothing the turn it lands. On turn 3 it competes with Ashling herself.
- *Worst case:* drawn late with no Elementals in hand. Then it's a dead 3-mana artifact. With 37 targets, that's rare.
- *Bracket pressure:* this is the real risk. It roughly doubles how many evokes a turn allows, and it brings the deck within one card of four Spellbook infinites. Those two cards (Catalyst Elemental, Dark Ritual) must stay out. Within the written rules, it's legal and not a Game Changer.
- *Disagreement check:* EDHREC wouldn't load for it, so I can't say how many Ashling decks run it. The verdict rests on the ruling, not popularity.

**Cut: Fellwar Stone.** Mana for mana. Fellwar is "+1 of a colour an opponent's land could produce", once per turn. Incubator saves {2} on *every* Elemental spell, several times a turn on evoke turns. Fellwar's 12-01 defence was that it beat Fertile Ground as a +1 rock. That's still true, but this isn't a rock-versus-rock comparison.
- Runner-up cut: Abundant Growth (fixes, but adds no mana; spared before because it costs 1 and replaces itself).

## Promise of Loyalty: ADD, cut Time Wipe

**Verified text:** {4}{W} Sorcery. "Each player puts a vow counter on a creature they control and sacrifices the rest. Each of those creatures can't attack you or planeswalkers you control for as long as it has a vow counter on it."

**Why it beats Time Wipe here** (Time Wipe: {2}{W}{W}{U}, "Return a creature you control to its owner's hand, then destroy all creatures."):

| | Promise of Loyalty | Time Wipe |
|---|---|---|
| Ashling | stays on the battlefield (vow counter) | back to hand; recast for 3 |
| Your other nontoken Elementals | **sacrificed**, so Ashling makes a hasty copy of each and its enters trigger fires again | destroyed, with no Ashling trigger |
| Omnath Rage / Gardenize | each sacrifice is a death | each destroy is a death |
| Opponents | keep one creature each, which can't attack you | lose everything |
| Indestructible | gets around it (sacrifice) | doesn't |
| Pips | {W} | {W}{W}{U} |

- *Loss:* opponents keep their best creature. Without Ashling on the battlefield, Promise is a symmetric wipe that leaves you one creature. Time Wipe is cleaner against a single big board.
- *Unsettled (from 12-01, still unsettled):* whether Twinflame doubles Ashling's triggers when Twinflame is sacrificed in the same event. The case doesn't count on it.
- Mass-removal count is unchanged: Blasphemous Act + one sweeper. The 12-02 wipe-count review ("two is enough") holds.

## Living Death: ADD, cut Primal Beyond

**Verified text:** {3}{B}{B} Sorcery. "Each player exiles all creature cards from their graveyard, then sacrifices all creatures they control, then puts all cards they exiled this way onto the battlefield." Rulings: all players do each step at the same time; only cards exiled by the first instruction come back.

**Best case.** The deck puts an Elemental in its graveyard every time it evokes. Cavalier of Thorns mills the cards it doesn't take ("the rest into your graveyard"). On turns 6–8 a graveyard of 5–8 Elementals is normal. Living Death returns them all, and:
1. **They weren't cast, so there's no evoke sacrifice.** They stay as permanent bodies, which fixes the 11-30 shape review's complaint that "combat needs the board to have accumulated".
2. **Every enters trigger fires:** Mulldrifter draws 2, Shinestriker draws by colours, Shriekmaw and Lamentation kill, Fury deals 4 divided, Avenger makes Plants, Belonging makes changelings, Titan picks two modes, Shimmercreep drains, Greenwarden rebuys. Whether a Yarok returned at the same time doubles the other returned cards' triggers isn't covered by any ruling I fetched, so it isn't counted.
3. **Opponents' boards are sacrificed**, so it's also a sweeper that ignores indestructible.
4. **Haunting Voyage** stays as the one-sided version. This gives the capitalization layer two copies instead of one.

That's at least 10 verified cards it interacts with (the eight enters triggers above, plus Cavalier and Haunting Voyage).

**Attack.**
- *Symmetric:* opponents get their graveyard creatures back. Against a reanimator or self-mill opponent, it can be the worst card in the deck. That's the main risk, and it depends on the pod. The pod rotates 10+ decks, so expect it to be bad in roughly one game in several.
- *It sacrifices your own engines:* Yarok, Twinflame, the mana creatures, Ashling (to the command zone). That makes it best when your board is weak and your graveyard is full, as a reset from behind or after a big evoke turn. It isn't something to cast onto a strong board.
- *Unverified, and not counted:* Ashling's trigger is a leaves-the-battlefield trigger. My reading of the rules is that it should see every nontoken Elemental sacrificed alongside her and copy each one. I have no ruling that confirms this, so the case above doesn't rely on it. If it holds, it's a large bonus.
- *Redundancy:* it overlaps Haunting Voyage. But Voyage is a 6-mana two-creature return, or a 9-mana return of all your Elementals across two turns (foretell). Living Death costs 5 and also returns the non-Elementals. Two copies of the deck's capitalization is in line with the shape. The payoff count goes 6 → 7.

**Cut: Primal Beyond.** It's been the named land cut in the 11-30 shape, mana-base and owned-lands reviews. Its coloured mana is Elemental-only, so it can't cast Living Death, Haunting Voyage or Blasphemous Act, and it can't pay the WUBRG keep. The cost reduction above makes 36 + 3 MDFC (39 land slots) enough. That's the level the 11-30 review set as the floor. Black sources: 15 unrestricted lands remain for the {B}{B}.
- Runner-up cut, if you'd rather stay at 37 lands: Haunting Voyage. It would be a straight swap of capitalization for capitalization, trading one-sidedness for 1 mana less and a wipe. I prefer keeping both.

## Molten Echoes: NO

**Verified text:** {2}{R}{R} Enchantment. "As this enchantment enters, choose a creature type. Whenever a nontoken creature you control of the chosen type enters, create a token that's a copy of that creature. That token gains haste. Exile it at the beginning of the next end step." Rulings: if the creature has already left, the token uses last-known information, and the copy's enters abilities trigger.

**Steel-man.** It's the strongest card in the batch on raw power. An evoked Elemental becomes **3** enters triggers (original, Echoes token, Ashling token) instead of 2. Yarok doubles the Echoes trigger too. It also copies every Elemental that Ashling *misses*: hard-casts, Haunting Voyage, Living Death returns, Celestial Reunion, Descendants' Fury hits, and Horde and Muldrotha casts.

**Why it's NO.**
1. **It completes a combo already in the deck** (Commander Spellbook 339-677-2506), using verified text:
   - Horde of Notions: "{W}{U}{B}{R}{G}: You may play target Elemental card from your graveyard without paying its mana cost."
   - Jegantha (legendary Elemental): "{T}: Add {W}{U}{B}{R}{G}."
   - Play Jegantha from the graveyard. Echoes makes a hasty token copy. The legend rule sends the nontoken Jegantha back to the graveyard. The token taps for WUBRG, which pays Horde again. That's infinite enters triggers and infinite Elemental deaths.
   - **Omnath, Locus of Rage turns it into infinite damage.** Risen Reef turns it into your whole library.
   - That's 3 cards plus a payoff that's already in the deck, and Celestial Reunion can tutor Jegantha or Horde (X=5). `meta.json` only bans *two*-card infinites, so this is legal by the letter. But a deterministic kill doesn't fit "precon level".
2. **Shape:** it's an amplifier in a deck that already has 11, with a commander that is the main amplifier.
3. It's red-heavy ({R}{R}), non-Elemental, and does nothing the turn it lands.

*What would change this:* if your pod is fine with three-card infinites (in practice, bracket 3), it becomes an ADD. In that case, the first cut is Replicator, the weakest token-copy amplifier next to it.

## Panharmonicon: NO (holds from 12-05)

Re-examined against the new shape, it's worse than before. It's a third enters-trigger doubler and a 12th amplifier. Yarok covers all of its scope, and Twinflame covers the Elementals plus Ashling's own copy trigger. Living Death would make it look better, but Yarok returning from the graveyard does the same job. The 12-05 escape hatch still applies: if you're losing Yarok and Twinflame to wipes, it's the one doubler that survives them.

## Kindle the Inner Flame: NO (holds from 12-06)

Re-examined. Replicator still does the same job (copying Ashling's token) permanently, every turn, for {2}. Incubator doesn't help Kindle, because it's a sorcery, not a creature spell. It's another amplifier. No change.

## Rumbleweed: NO (holds from 12-06)

Re-examined. Incubator cuts its evoke from {4} to {2}, but it does the same for Jubilation, so the head-to-head doesn't change. Living Death doesn't change it either: Rumbleweed would come back and pump a board that Living Death just put onto the battlefield, but so would Jubilation. It's still a taste swap for Jubilation (more power through Ashling, against Jubilation's encore and its playability without Ashling), not an add.

## Havoc Eater: NO (holds from 12-06)

Re-examined. It's still a large hasty finisher in a category the shape review holds at 6. Its goad is not the protection the deck lacks. The only slots that open in this review are a rock, a land and a sweeper, and it doesn't compete for any of them.

## Tyrant of Discord: NO (holds from 12-06)

Re-examined. With Incubator its evoke costs {2}, which makes the land-destruction problem **worse**. Each trigger ends on a land, and Ashling + Yarok + Twinflame make 4–8 triggers. That's mass land denial by repetition under bracket-2 rules.

---

## Net change

| Out | In |
|---|---|
| Fellwar Stone | Urza's Incubator |
| Primal Beyond | Living Death |
| Time Wipe | Promise of Loyalty |

100 cards. 36 lands + 3 MDFC. Bracket 2 by the written rules, with the speed warning in the shape review. Apply on Moxfield; the next sync picks it up.

---

## Revision (same day): Molten Echoes moves to ADD, cut Replicator

**What changed.** The owner pointed out that the bracket system bans only two-card infinites. Three-card infinites are acceptable, and some precons ship with them. That matches `meta.json`'s written rule, which is now updated to say so explicitly. The NO above rested on the *spirit* of "precon level", not on any rule, and the owner has settled that question. The combo is no longer a veto. It is now the card's **upside**: a second, deterministic win line (Horde of Notions + Jegantha + Molten Echoes, with Omnath, Locus of Rage or Risen Reef as the outlet). That line doesn't depend on keeping tokens or on combat.

**Re-run on the remaining objection (shape).** Molten Echoes would be a 12th amplifier, so it needs to replace one, not add to the count. The condition stated above named the cut: **Replicator**.

| | Molten Echoes | Replicator |
|---|---|---|
| Extra enters triggers | one for every nontoken Elemental that enters, with no activation cost. Covers evoke, hard casts, Living Death, Haunting Voyage, Horde, Muldrotha, Celestial Reunion and Descendants' Fury | one per turn, {2} + tap, tokens only |
| Copies last | until end step (exiled, which isn't a sacrifice, so no Ashling chain) | **permanent** |
| Doubled by Yarok | yes (2 copies per entry) | yes (a token entering) |
| Win line | completes the Horde/Jegantha infinite | none |

Replicator's one edge is that its copies are permanent. Living Death (added above) now gives the deck a better way to end up with a lasting board. On every other row, Echoes does more for less.

**Unchanged:** Panharmonicon is still NO. The combo point doesn't affect it, and with Echoes in it would be a 13th amplifier or would need a cut. Tyrant is still NO: its problem is the land-denial rule, not combos.

**Combo check, re-run with all four adds:** Commander Spellbook finds exactly 1 new combo (339-677-2506, the Echoes line) and no two-card combos. Urza's Incubator's four-card near-misses (Catalyst Elemental, Dark Ritual) are now information, not a veto.

### Net change (revised)

| Out | In |
|---|---|
| Fellwar Stone | Urza's Incubator |
| Primal Beyond | Living Death |
| Time Wipe | Promise of Loyalty |
| Replicator | Molten Echoes ($5.85, fetched 2026-12-06 16:31 UTC) |

Still 100 cards, 36 lands + 3 MDFC. Amplifiers stay at 11. Molten Echoes adds {R}{R}, and the deck has 18 red land sources.

---

## Revision 2 (same day): Replicator stays; Molten Echoes cuts Descendants' Fury

**The owner's point.** Replicator ({2}, {T}: "Create a tapped token that's a copy of target token you control") turns an Ashling token into a permanent one for {2}, where Ashling's keep cost is {W}{U}{B}{R}{G}. **This holds, and my first revision answered it badly.**
- Replicator's ruling (fetched 2026-12-06 17:02 UTC): the copy takes "the original characteristics of the target token as stated by the effect that created it". Ashling's "gains haste" and end-step sacrifice aren't characteristics, so the copy has neither and stays. Molten Echoes' "gains haste" and "Exile it" work the same way.
- The ruling also says the copy's "When [this token] enters" abilities trigger. So each activation is a permanent body *and* another enters trigger.
- Limits: once per turn (it taps), the copy enters tapped, and the copy is a token, so Ashling won't copy it when it dies.

**Where the first revision went wrong.** It said "Living Death now gives the deck a better way to end up with a lasting board". Living Death is a one-shot 5-mana sorcery. Replicator works every turn for {2}. They aren't substitutes. Replicator was kept over Kindle on this same "permanent, every turn" reason, and I dropped that reason without answering it.

**Echoes and Replicator work together, they don't compete.** Molten Echoes makes extra hasty tokens that are exiled at end step, and every one of them is a Replicator target. The combo (Horde + Jegantha + Echoes) doesn't involve Replicator at all.

**New cut for Molten Echoes: Descendants' Fury.** This keeps amplifiers at 11, as the shape requires.
- Fury was defended on 11-30 because it turns a token about to die into a permanent Elemental from the library. That's "about 5 mana of permanent body per turn, with no WUBRG keep cost."
- Replicator now does that job more reliably. It needs no combat damage to a player, gets past blockers, and gives a chosen copy instead of a random hit, for {2}. That answers the reason Fury was kept, rather than ignoring it.
- What you lose: Fury's hit comes untapped and from the library, so it's card advantage. Replicator's copy comes tapped and only duplicates what's already on the battlefield.
- Runner-up cut: Ingot Chewer. Artifact and enchantment answers would drop from 4 to 3 (Foundation Breaker, Wistfulness, Titan of Industry), and each one is doubled by Ashling.

### Net change (revision 2)

| Out | In |
|---|---|
| Fellwar Stone | Urza's Incubator |
| Primal Beyond | Living Death |
| Time Wipe | Promise of Loyalty |
| Descendants' Fury | Molten Echoes |

100 cards, 36 lands + 3 MDFC. Amplifiers stay at 11.
