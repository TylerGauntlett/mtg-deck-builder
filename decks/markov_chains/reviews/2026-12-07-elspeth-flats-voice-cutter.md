# markov_chains: Elspeth Storm Slayer, Marsh Flats, Voice of Victory, Cori-Steel Cutter (2026-12-07)

- Moxfield list last updated **2026-12-07T01:37:36.4Z** (sync exit 0, 100 cards, 90 distinct).
- All oracle text and prices fetched live from Scryfall at **2026-12-07 04:25–04:27 UTC**.
- None of the four is a Game Changer. The deck stays at 2 of 3 (Necropotence, Teferi's Protection).
- Commander Spellbook, all four added together: **0 new combos**. 2 near-misses, both need cards the deck doesn't run: Elspeth + Tooth and Claw, Elspeth + Spawnsire of Ulamog.

## Verdicts

| Card | Price | Verdict |
|---|---|---|
| **Elspeth, Storm Slayer** | $55.03, **over the $40 cap** | **ADD IF** you waive the cap. Cut **Bastion of Remembrance**. If you only break the cap for one doubler, make it this one, not Anointed Procession. |
| **Voice of Victory** | $20.10 | **ADD**. Cut **Carrion Feeder** (revised from Charismatic Conqueror; see follow-up). |
| **Marsh Flats** | $32.66 | **ADD**. Cut **Nomad Outpost**. This is the smallest upgrade in the batch. |
| **Cori-Steel Cutter** | $4.98 | **NO**. Adds one conditional 1/1 to the deck's deepest category, and it isn't a Vampire. |

Batch delta if all three adds go in: lands 34 → 34, 1-drops −1 / 2-drops +1 (Voice for Carrion Feeder), 3 → 5 for Elspeth (Bastion out), Vampire spells for eminence unchanged (neither Feeder nor Voice is a Vampire). White pips: +2 for Elspeth, 0 for Voice.

---

## 1. Elspeth, Storm Slayer: ADD IF the cap is waived

> `{3}{W}{W}` Planeswalker, loyalty 5. *If one or more tokens would be created under your control, twice that many of those tokens are created instead.*
> +1: create a 1/1 Soldier. 0: put a +1/+1 counter on each creature you control; they gain flying until your next turn. −3: destroy target creature an opponent controls with MV 3 or greater.

**Best case.** This is the Anointed Procession effect (ADD IF on 2026-09-03 and 2026-11-02), plus three abilities. The 11-02 review counted **10 token sources** in the 99 that a doubler doubles, Edgar's eminence on 30+ Vampire spells first among them. The deck still has no token doubler.

**Why it beats Procession, the card already queued for this slot:**
1. **It survives a creature wipe and rebuilds.** The audit's Finding 1 (the deck can't rebuild after a wipe) is still the deck's structural gap. After a wipe, +1 makes **two** 1/1s a turn, because she doubles her own token.
2. **The 0 is a finisher for both modes.** For the aggro plan it's a permanent counter on every body plus flying, which is how a wide board of 1/1s gets through. For the aristocrats plan the counters stay, and flying "until your next turn" means the tokens also block.
3. **The −3 is removal.** It's targeted, so it's weak against hexproof and ward, but the deck's interaction is mostly edicts, so this covers a different case.
4. It's $8.43 cheaper than Procession today ($55.03 vs $63.46).

**Attacks on it:**
- **5 MV and `{W}{W}`.** This would be the deck's only hard `WW` card. Clever Concealment has convoke. White land sources: 16 in `cards.json`, but Voldaren Estate (Vampire-only mana) and Exotic Orchard (depends on opponents) don't reliably pay for her, so it's about 14 lands + Arcane Signet and two Talismans. That's enough at 5 MV, but not comfortable.
- **Not a Vampire.** No eminence token when you cast her, and Herald's Horn won't discount her.
- **It can be attacked.** Procession is an enchantment and harder to remove. She starts at 5 loyalty, goes to 6 on the +1, and the +1 makes two blockers. That's the trade for the extra text.
- **Anowon makes you sacrifice non-Vampires.** Her Soldiers are non-Vampires. In practice that means Anowon has fodder that isn't one of your Vampires, which is more upside than cost.

**Cut: Bastion of Remembrance.** That's the 11-02 revised cut for a doubler. This morning's Caretaker's Talent review defended Bastion. Its reasons were that Bastion is "one of two each-opponent death drains, the only one that survives a wipe", and that Talent only added a third copy of draw-on-token. Those reasons beat an *additive* draw card. They don't beat a *multiplier*. Cruel Celebrant, Blood Artist, Vein Ripper and Mirkwood Bats are still there to turn the doubled bodies into drain, and Elspeth herself covers the wipe-survival job better than Bastion's single trigger does. **Runners-up:** Anowon (spared on 11-02 and 11-16, and nothing has changed), Olivia's Wrath (the only one-sided wipe).

**Price, on its own line:** $55.03 (foil $56.89), 2026-12-07 04:25 UTC. That's over the $40 cap, so this is your call. The verdict would be a plain ADD if the card were free.

---

## 2. Voice of Victory: ADD (cut Carrion Feeder, revised; see follow-up)

> `{1}{W}` Human Bard 1/3. *Mobilize 2 (whenever this attacks, create two tapped and attacking 1/1 red Warrior tokens; sacrifice them at the beginning of the next end step). Your opponents can't cast spells during your turn.*

**Best case.** Each attack is **two token creations and two sacrifices of creatures you control**, with no sac outlet and no mana spent, every turn. Plus a static effect nothing else in the 99 has. The verified payoffs, grouped by trigger scope:

- **"a creature you control dies"** (the Warriors count): **Grave Pact** ("each other player sacrifices a creature", so two edicts per attack), Cruel Celebrant, Bastion of Remembrance, Edgar Ancient Bloodlord (lifegain, which feeds Vito and Marauding Blight-Priest).
- **"a creature dies"** (any): Blood Artist, Vein Ripper (2 each), Cordial Vampire, Elenda, Blade of the Bloodchief. Two Warriors plus one more death prepares Bloodline Recollector.
- **"a player sacrifices a permanent"**: Carmen, twice.
- **Token / enters**: Impact Tremors (each Warrior is "a creature you control enters"), Idol of Oblivion, Baron Bertram (once per turn), Welcoming Vampire (power ≤ 2, once per turn), Mirkwood Bats (on creation *and* on sacrifice; there's no official ruling on whether two tokens created at once is one trigger or two).
- **Bloodletter of Aclazotz** doubles life loss "during your turn", and the end-step sacrifice happens during your turn.
- **Skullclamp:** equip a Warrior in your second main phase (`{1}`) and it draws 2 when it's sacrificed at end step.
- With Elspeth, mobilize makes **four** tokens.

The static, "your opponents can't cast spells during your turn", protects every turn you go for it: the Akroma's Will alpha strike, a Grave Pact chain, an Olivia's Wrath turn. That matters against any deck in the rotation that holds instant-speed interaction. The deck's existing protection (Teferi's Protection, Clever Concealment, Malakir Rebirth) is reactive and gets used up. This is proactive and stays.

**Attacks on it:**
- **It has to attack to mobilize, and it's a 1/3 with no evasion.** It isn't a Vampire, so the lords and Edgar's attack counters don't grow it. It will sometimes get blocked and die. It only costs 2, though, and the Warriors and the static do their work whether Voice survives combat or not.
- **Not a Vampire.** You lose one eminence trigger compared with the cut, and Olivia's Wrath kills it.
- **Redundancy check, effect × rate × duration.** "Free fodder" is deep in this deck (Edgar's eminence, Coffin, Bloodline Keeper, Baron). But none of those *kill themselves*. Voice's tokens convert to death triggers with no outlet and no mana, two a turn, for as long as it's on the battlefield. And the spell lock has no equivalent in the 99.
- **EDHREC disagreement:** Edgar isn't among Voice's top-24 commanders. The difference is this list. It's further down the aristocrats axis than the typical Edgar tribal build (Grave Pact, Bastion, Cruel Celebrant, Carmen, Vein Ripper, Bloodletter, Mirkwood Bats). A non-Vampire that dies on schedule is worth more here than in a lords-and-swing list.

**Cut: Charismatic Conqueror.** Same 2-drop slot, same colour. Its token is **the opponent's choice** ("they may tap that permanent. If they don't, you create..."), so it's a tax half the time and a token the other half. Voice's tokens are guaranteed and arrive two at a time. **Runners-up:** Carrion Feeder (one of the four free sac outlets Skullclamp leans on when a lord is out, per this morning's review); Bartolomé del Presidio (the outlet that makes Grave Pact work, per 11-02). Both were kept for a named job, and Conqueror has none.

**Price, on its own line:** $20.10, 2026-12-07 04:25 UTC. Under the cap. Charismatic Conqueror is $28.33, so this swap is close to a wash. Price doesn't decide it either way.

---

## 3. Marsh Flats: ADD (cut Nomad Outpost)

> *`{T}`, Pay 1 life, Sacrifice this land: Search your library for a Plains or Swamp card, put it onto the battlefield, then shuffle.*

**What it can fetch in this list:** Plains ×4, Swamp ×8, **Godless Shrine** (W/B), **Blood Crypt** (B/R), **Sacred Foundry** (R/W), Smoldering Marsh (B/R). So it's an **untapped three-colour land**. It costs 1 life for a basic, or 3 for a shockland.

**Consistency with 2026-09-03.** That review rejected the fetches because "a fetch does not *add* a black source, it finds one", in a deck short on source *count*. That's still true if the cut is a single-colour land. The cut proposed here is **Nomad Outpost**, which is itself a three-colour source and "This land enters tapped." So the colour count stays flat for W, B and R, and the land enters untapped. The same 09-03 review named Outpost as its runner-up cut for tapped lands. The tapped lands left after this swap: Bojuka Bog and Path of Ancestry (Path's scry on Vampire spells earns its tap).

**Three verified interactions beyond the mana:**
- **Bloodghast**: two landfall triggers, and the second is at instant speed whenever you choose, after you've sacrificed Bloodghast.
- **Carmen**: cracking the fetch is "a player sacrifices a permanent" (a counter and 1 life), and Carmen's attack trigger returns "a permanent card with mana value less than or equal to Carmen's power", which includes a used MV-0 Flats.
- **The check lands**: fetching a basic or a typed shock turns on Isolated Chapel and Dragonskull Summit, and a basic counts toward Smoldering Marsh.

**Against it:** the life adds up. The deck already runs six painlands or talismans, three shocks, Necropotence and Black Market Connections. The deck gains a lot of life, so it's tolerable. Shuffling also undoes Forerunner of the Legion's top-deck setup, so crack the fetch before Forerunner's ETB, not after. **This is the smallest change of the three.** It makes the deck better without changing which games it wins.

**Price, on its own line:** $32.66, 2026-12-07 04:25 UTC. Under the cap. The price for this much improvement is high, so if you'd rather spend that money elsewhere, skipping it is reasonable. The verdict itself doesn't depend on price.

---

## 4. Cori-Steel Cutter: NO

> `{1}{R}` Equipment. *Equipped creature gets +1/+1 and has trample and haste. Flurry — whenever you cast your second spell each turn, create a 1/1 Monk with prowess; you may attach this to it. Equip `{1}{R}`.*

**Best case.** Edgar decks cast a lot of cheap creatures, so a second spell in a turn is common from the midgame on, and each one makes a body.

**Why not:** it's **one** conditional 1/1 per turn, in the deck's deepest category (10 token sources counted 11-02). The Monk is not a Vampire, so the lords skip it, and prowess does little in a deck with 8 instants and 2 sorceries. The equipment half gives haste and trample to one creature. Edgar already has haste, and the equip cost has a red pip in a deck with 12 red land sources. It's additive, not multiplicative. Edgar isn't among its top commanders on EDHREC either, and I see no reason to disagree. **The NO holds even if the card were free.**

**Price, on its own line:** $4.98, 2026-12-07 04:25 UTC.

---

## Figures used

| Item | Value | Source / time |
|---|---|---|
| Moxfield last updated | 2026-12-07T01:37:36.4Z | `build_card_details.py` |
| Candidate prices | Elspeth $55.03 · Marsh Flats $32.66 · Voice $20.10 · Cori-Steel Cutter $4.98 | Scryfall 2026-12-07 04:25 UTC |
| Comparison / cut prices | Anointed Procession $63.46 · Charismatic Conqueror $28.33 · Nomad Outpost $0.27 · Mirkwood Bats $1.92 | Scryfall 2026-12-07 04:26–04:27 UTC |
| EDHREC | Edgar is not in the top-24 commanders for Elspeth, Voice or Cutter. Marsh Flats: 33.4% of Edgar decks (17,870 / 53,461) | EDHREC card pages |
| Combos | 0 new; 2 near (Tooth and Claw, Spawnsire, both with Elspeth) | Commander Spellbook via `combos.py` |
| Land sources | W 16 · B 27 · R 12 (from `produced_mana`, including conditional sources) | `cards.json` |

## Open question

**Will you break the $40 cap for one doubler?** If yes, take Elspeth instead of Procession. This replaces the open Procession ADD IF from 11-02, and the cut is still Bastion.

---

## Follow-up: "Conqueror's tap is the real value, not the token" (cut revised)

**You're right, and it changes the cut.** Re-synced first: the list is unchanged (Moxfield still 2026-12-07T01:37:36.4Z).

Verified text (Scryfall 2026-12-07 04:35 UTC): *"Whenever an artifact or creature an opponent controls enters untapped, they may tap that permanent. If they don't, you create a 1/1 white Vampire creature token with lifelink."* Official ruling: if the permanent is already tapped or gone when the trigger resolves, you get the token anyway.

I read that as "a token, or nothing, at the opponent's choice", and that was the error. **Both outcomes are good for you.** A creature an opponent casts on their own turn and taps stays tapped through your next turn, because it only untaps in their untap step. So it can't block your attack. A tapped artifact (a mana rock, say) can't be used until their next turn. Conqueror is a punisher with two good outcomes, not a coin flip. The tap branch helps the aggro plan directly, since fewer untapped blockers face the go-wide swing. It also leaves that player looking like the open target to the rest of the table. Add vigilance and a Vampire body that triggers eminence, and it's not a weak 2-drop.

**New cut: Carrion Feeder.** It was the first runner-up above. My spare reason was that it's "one of the four free sac outlets Skullclamp leans on when a lord is out". That reason is weaker with Voice in. The other three free outlets stay (Viscera Seer, Bartolomé del Presidio, Phyrexian Tower), along with Master of Dark Rites, Vampire Gourmand, High-Society Hunter, Baron, Indulgent Aristocrat and Edgar Ancient Bloodlord. Voice's Warriors die on their own with no outlet at all. The 11-03 Phyrexian Altar review had already named Feeder as the first outlet to go. Feeder is a Zombie: no eminence token, no lord pump, and "can't block".

**This cut is better than the first one:**
- Eminence Vampire count is unchanged (Feeder and Voice are both non-Vampires). With Conqueror as the cut, it went down by one.
- Anowon's non-Vampire math is unchanged, for the same reason.
- Curve: one 1-drop becomes one 2-drop.

**Runner-up, still spared:** Bartolomé del Presidio (the outlet that makes Grave Pact work, per 11-02). Legion Lieutenant was also considered and stays. It's the cheapest of the five anthems, and recent reviews have used it as the benchmark the alternatives lose to.

**Revised verdict: ADD Voice of Victory, cut Carrion Feeder. Keep Charismatic Conqueror.**

Price, on its own line: Carrion Feeder $3.08, Charismatic Conqueror $28.33, Legion Lieutenant $0.50 (Scryfall 2026-12-07 04:35 UTC). Price played no part in the revision.
