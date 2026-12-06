# Kindle the Inner Flame and Sunderflock: burnt_offerings review (2026-12-06)

| Card | Verdict |
|---|---|
| **Sunderflock** | **ADD, cutting Return of the Wildspeaker.** With Ashling out, it costs {1} to evoke. It bounces every non-Elemental creature, and Ashling's copy adds a 5/5 hasty flier. It does Return's finisher job better. |
| **Kindle the Inner Flame** | **NO.** A 4-mana sorcery that repeats one enters trigger. Ashling already does that, at a better rate, from your hand. It does nothing on an empty board, and there's no slot left for it. |

## Inputs

- Moxfield list synced: last updated **2026-12-06T13:28:54.14Z** (sync exit 0, 100 cards).
- Prices (Scryfall, fetched **2026-12-06 15:15 UTC**): Sunderflock $1.14, Kindle the Inner Flame $0.18, Return of the Wildspeaker $2.73. Price doesn't decide either verdict. Both would stand if all three cards were free.
- EDHREC (card pages, Ashling, the Limitless decks): Sunderflock **20,473 / 29,419 (69.6%)**. Kindle **1,505 / 29,290 (5.1%)**.
- Commander Spellbook (`combos.py --add`): Sunderflock completes 0 combos, 0 near. Kindle completes 0 combos in the deck. Its near-combos need Naru Meha or Mirror-Mad Phantasm, and neither is in the deck.
- Neither card is a Game Changer, and neither breaks a bracket-2 constraint.

## Verified text

- **Sunderflock** {7}{U}{U}, Creature — Elemental 5/5: "This spell costs {X} less to cast, where X is the greatest mana value among Elementals you control. Flying. When this creature enters, if you cast it, return all non-Elemental creatures to their owners' hands."
  - Ruling: "start with the mana cost (or an alternative cost…), add any cost increases, then apply any cost reductions."
- **Kindle the Inner Flame** {3}{R}, Kindred Sorcery — Elemental: "Create a token that's a copy of target creature you control, except it has haste and 'At the beginning of the end step, sacrifice this token.' Flashback—{1}{R}, Behold three Elementals."
- **Ashling, the Limitless** (MV 3, Elemental): "Elemental **permanent** spells you cast **from your hand** gain evoke {4}." "Whenever you sacrifice a **nontoken** Elemental, create a token that's a copy of it. The token gains haste…"
- **Return of the Wildspeaker** {4}{G}, Instant: "Draw cards equal to the greatest power among non-Human creatures you control" or "Non-Human creatures you control get +3/+3 until end of turn."

## Sunderflock: ADD

**Best case.** Evoke is an alternative cost, and the ruling applies the reduction to it. Ashling is an Elemental with MV 3, so with only the commander out, evoke {4} costs **{1}**. With Horde of Notions, Mass of Mysteries or any other MV 4+ Elemental out, it costs **{0}**. For that you get:
1. A bounce of every non-Elemental creature. Evoke is still casting, so the "if you cast it" check is met. That hits most opponents' boards and all of their tokens.
2. Then the evoke sacrifice. Sunderflock is a nontoken Elemental, so Ashling makes a **5/5 flying hasty token**. You can keep it by paying WUBRG.

**What it bounces on your own side** (non-Elemental, no changeling): Selvala (Elf Scout), Faeburrow Elder (Treefolk Druid), Jenova (Alien), Avenger's Plant tokens and Titan of Industry's Rhino token. Your changelings are Elementals and stay: Graveshifter, Omni-Changeling, and the tokens from Belonging and Springleaf Parade. So do your Elemental tokens from Omnath, Locus of Rage and Vernal Sovereign. It's close to one-sided. Cast it before you deploy Selvala or Faeburrow, or accept that you lose them for a turn.

**Interactions** (verified cards):
- **Ashling**: sets the cost to {1}, then makes the hasty 5/5 flier copy.
- **Muldrotha**: Muldrotha (MV 6) lets you hard-cast it from the graveyard for **{1}{U}{U}**, once per turn, and it's cast, so it bounces. The evoked copy sends it to the graveyard, so it comes back.
- **Horde of Notions**: "play target Elemental card from your graveyard without paying its mana cost". Playing it counts as casting it, so it bounces again.
- **Gathering Stone** (Elemental) and **Celestial Reunion** can each find it or make it cheaper.

**What it does NOT do:** the Ashling token copy isn't cast, so it doesn't bounce a second time. Twinflame and Yarok add nothing to it, and that's fine.

**Attack.**
- *Redundancy:* the deck's mass removal is Blasphemous Act and Time Wipe (symmetric), plus Fury (targeted). The 12-02 wipe-count review said not to add a third **symmetric** wipe. Sunderflock isn't one. It's close to one-sided, it costs {1}, it leaves your own board standing, and it's tempo, not destruction. Its overlap is with the finisher role, not the wipe role.
- *Worst case:* if Ashling is gone and no other Elemental is out, it's a 9-drop with no evoke. Ashling is in the command zone, so that's rare. Bounce isn't permanent either: opponents replay their creatures. That's why it's a tempo or finisher card, not a wipe replacement.
- *Games you lose:* when you're behind on board, a {1} bounce of every opponent's non-Elemental creature plus a 5/5 flier is a reset that costs you almost nothing. It helps from behind as well as ahead, so it isn't win-more.
- *Community:* 69.6% of Ashling, the Limitless decks run it. The verdict agrees with that, for an independent reason: the evoke-cost reduction.

**Cut: Return of the Wildspeaker.** It's been the standing cut since 12-02, spared twice because its "+3/+3" mode is a finisher (12-01, 12-02, and again on 12-05). That reason gets a direct answer here, because Sunderflock does the same job better. +3/+3 for 5 mana pushes damage through blockers. A {1} Sunderflock removes the blockers and adds a 5/5 hasty flier. Jubilation ("+2/+2 and gain trample") and Garruk's Uprising (trample) stay as the pump finishers.
- What you lose: Return works at instant speed, and its draw mode (cards equal to your greatest non-Human power, often 5–7) is real card draw. Your other draw sources are Mulldrifter, Shinestriker, Slithermuse, Wistfulness, Garruk's Uprising, Subterfuge, Jenova and Baxter Building, so draw isn't the last of its role.
- Delta: MV 5 → 9 printed, but the effective cost is {0}–{1} with an Elemental out. Pips: −{G}, +{U}{U}, which only matter when you hard-cast it. Elemental count +1.
- Runners-up: the 12-02 cut search found nothing else cuttable. If you'd rather keep Return, the next candidates from the current list would be Replicator or Fellwar Stone, but neither was re-examined in this review.

## Kindle the Inner Flame: NO

**Best case.** Copy a creature already on the battlefield to get its enters trigger again, for example Avenger of Zendikar (a Plant per land), Vernal Sovereign or Shinestriker (draw by colours). Yarok and Twinflame double the copy's trigger. Then flash it back for {1}{R} by beholding three Elementals, which a deck with about 37 Elementals and changelings usually can.

**What kills it.**
- **Redundant with the commander, at a worse rate.** Ashling already turns every Elemental in your hand into two enters triggers for {4}. Kindle pays {4} for one extra trigger, and only from something that already stuck on the battlefield. In this deck, most Elementals are evoked and don't stick. The flashback for {1}{R} is a good rate, but it's the second half of a card whose first half you don't want.
- **Not part of the engine.** It's a Kindred **sorcery**, not a permanent spell, so it gets no evoke. Its token is a token, so Ashling's "nontoken" copy never fires on it. Its only death payoff is Omnath, Locus of Rage (3 damage if the copied creature is an Elemental).
- **Worst case:** dead on an empty board, after a wipe or in the early turns.
- **No slot.** The only cut is Return of the Wildspeaker, and Sunderflock takes it. Kindle wouldn't beat Return anyway: copying Shinestriker draws about as many cards as Return's draw mode, but Kindle needs a target already on the battlefield.
- *Community:* 5.1% of Ashling decks run it. The verdict agrees with that, for the reasons above.

No counter-proposal. Repeating enters triggers isn't a gap: Ashling, Yarok, Twinflame and Omni-Changeling already cover it.

## Speed check

Neither verdict depends on the "how fast do games end" premise. Sunderflock is an ADD on cost and effect. Kindle is a NO on redundancy and rate.

## Revision (same day): Kindle the Inner Flame aimed at Ashling's token

The user's line: evoke an Elemental, then cast Kindle on Ashling's hasty token copy.

**What this corrects.** The first pass said Kindle needs "something that already stuck on the battlefield", and that evoked Elementals don't stick. That was wrong. Ashling's token stays until "the beginning of your next end step", so after any evoke there is a target in the same main phase. The Kindle ruling says a copy of a token "copies the original characteristics of that token as stated by the effect that created that token", so the new token is the full card and its enters trigger fires. The line works: **original, Ashling token, Kindle token = 3 enters triggers**, and the flashback ({1}{R}, behold three; both tokens count) gives a fourth. The "dead on an empty board" argument is much weaker than written.

**One step in the proposed chain doesn't happen.** When Kindle's token is sacrificed at end step, Ashling does **not** make another copy. Ashling only triggers on "a **nontoken** Elemental", and the Ashling token itself is a token too. The chain stops at the Kindle token.

**Why the verdict stays NO.** The deck already runs a card that does exactly this, and does it better: **Replicator**. "{2}, {T}: Create a tapped token that's a copy of target token you control." Its ruling: "If the target token had any 'When [this token] enters' abilities, the new token also has those abilities, and they'll trigger when it's created." That's the reason it was added on 11-30 (`2026-11-30-forty-card-batch.md`).

| | Kindle the Inner Flame | Replicator |
|---|---|---|
| Cost per extra enters trigger | {3}{R}, then {1}{R} once | {2}, every turn |
| How long the copy lasts | sacrificed at end step | **permanent** (Ashling's end-step sacrifice isn't copied) |
| Uses | 2 | unlimited |
| Copy arrives | untapped, with haste | tapped |
| Targets | any creature you control | tokens only |

**Omni-Changeling** can also enter as a permanent copy of Ashling's token ("a copy of any creature on the battlefield"). That makes Kindle the third way to copy the token, and the weakest at the main job. What Kindle does that Replicator doesn't (an untapped hasty copy, copying nontoken creatures) is real but small. No slot is open after Sunderflock takes Return of the Wildspeaker.

**Verdict: still NO**, now because of Replicator, not for lack of a target.
